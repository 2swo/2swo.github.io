---
title: 현장 태블릿에서 사진이 안 올라간다 — 한 증상, 다섯 레이어
date: 2026-05-07 21:00:00 +09:00
categories: [Backend, API]
tags: [nginx, jvm, api-design, troubleshooting, docker]
description: 사진 등록이 안 된다는 한 줄짜리 제보를 쫓아 axios 기본 헤더, Nginx 본문 크기 제한, 프론트 검증, 에러 안내, JVM 힙까지 다섯 레이어를 차례로 넘은 하루의 기록.
---

현장에서 태블릿으로 점검 사진을 올리는 기능이 있다. 어느 날 **"사진 등록이 안 돼요"** 한 줄짜리 제보가 들어왔다.

하루 동안 다섯 군데를 고쳤다. 전부 다른 레이어였고, 앞의 것을 고쳐야 뒤의 것이 보였다. 이런 종류의 디버깅을 기록으로 남겨두면 다음에 비슷한 증상에서 어디부터 볼지 순서가 생긴다.

## 레이어 1 — axios 기본 헤더가 FormData를 깨뜨린다

가장 먼저 본 건 브라우저 콘솔이었다. 서버가 415나 400을 뱉고 있었고, 메시지는 Content-Type이 지원되지 않는다는 쪽이었다.

범인은 axios 인스턴스 설정이었다.

```ts
export const axiosInstance = axios.create({
  baseURL: '/api',
  headers: { 'Content-Type': 'application/json' },   // ← 모든 요청에 붙는다
})
```

JSON API가 대부분이라 기본값으로 박아둔 건데, **FormData 업로드에도 그대로 붙는다.**

multipart 요청의 Content-Type은 이렇게 생겼다.

```
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
```

`boundary`는 각 파트를 구분하는 랜덤 문자열이고, **브라우저가 FormData를 직렬화하면서 직접 생성한다.** 여기에 `application/json`을 덮어쓰면 서버는 본문을 JSON으로 파싱하려 들고, boundary가 없으니 파트를 나눌 수도 없다.

인터셉터에서 FormData일 때만 헤더를 지웠다.

```ts
axiosInstance.interceptors.request.use((config) => {
  // 인스턴스 기본값이 application/json 이라 FormData 업로드에도 그대로 붙는다.
  // 그러면 서버 multipart 처리에서 Content-Type 미지원 오류가 난다.
  if (config.data instanceof FormData) {
    config.headers.delete('Content-Type')
  }
  return config
})
```

**지우는 게 핵심이지, 올바른 값으로 바꾸는 게 아니다.** `multipart/form-data`라고 직접 써넣으면 boundary가 빠져서 더 나빠진다. 비워두면 브라우저가 알아서 boundary까지 포함해 채운다.

> 업로드가 안 될 때 요청 헤더의 Content-Type부터 보자. `application/json`이 붙어 있으면 거기가 범인이다.
{: .prompt-tip }

이 문제는 나중에 HTTP 클라이언트를 `fetch` 기반으로 통일할 때도 똑같이 나왔다. 같은 조건을 넣어서 막았다.

```ts
if (init.body != null
    && !headers.has('Content-Type')
    && !(init.body instanceof FormData)
    && !(init.body instanceof Blob)) {
  headers.set('Content-Type', 'application/json')
}
```

## 레이어 2 — Nginx가 1MB에서 끊는다

헤더를 고치니 작은 사진은 올라갔다. 그런데 **태블릿으로 찍은 사진은 여전히 실패**했다.

이번엔 응답 코드가 달랐다. **413 Content Too Large.**

Nginx의 `client_max_body_size` 기본값은 **1MB**다. 요즘 태블릿 카메라 사진은 한 장에 3~5MB가 예사고, 점검 결과 화면은 여러 장을 한 번에 올린다. 1MB를 넘는 건 당연했다.

```nginx
# 기본 client_max_body_size 는 1m — 멀티파트(점검 결과 사진 등)는
# 여기서 반드시 넉넉히 올려야 413 방지
client_max_body_size 50m;
```

몇 가지 알아둘 점이 있다.

**413은 애플리케이션 로그에 안 남는다.** Nginx가 본문을 다 받기도 전에 끊어버리므로 백엔드까지 요청이 가지 않는다. 그래서 서버 로그만 보면 "요청이 아예 안 들어왔다"로 보인다. 로그를 아무리 뒤져도 안 나오면 프록시 단에서 끊긴 건 아닌지 의심해야 한다.

**리버스 프록시가 여러 겹이면 전부 올려야 한다.** 우리는 Edge Nginx → 애플리케이션 Nginx 구조라 양쪽 다 필요했다. 하나만 올리면 그다음 겹에서 또 413이 난다.

**백엔드 쪽 제한도 따로 있다.** Spring Boot는 기본 멀티파트 제한이 파일당 1MB, 요청당 10MB다.

```properties
spring.servlet.multipart.max-file-size=20MB
spring.servlet.multipart.max-request-size=50MB
```

즉 **같은 "용량 제한"이 최소 세 군데** 있다. Nginx, 애플리케이션 서버, 그리고 프론트. 하나라도 낮으면 거기서 걸린다.

## 레이어 3 — 프론트에서 먼저 거른다

서버 한도를 올리긴 했지만, **한도를 넘는 파일을 끝까지 업로드했다가 413을 받는 건 낭비**다. 현장 태블릿은 LTE 테더링으로 붙는 경우가 많아서, 20MB를 몇 분에 걸쳐 올리고 나서 실패하면 사용자 경험이 최악이다.

선택 시점에 거르도록 했다.

```ts
export const MAX_IMAGE_PDF_BYTES = 20 * 1024 * 1024

export function checkImagePdfFileSize(file: File, input: HTMLInputElement): boolean {
  if (file.size <= MAX_IMAGE_PDF_BYTES) return true
  alert('20MB 이하의 파일만 가능합니다.')
  input.value = ''          // ← 선택을 취소시킨다
  return false
}
```

확장자도 같이 제한했다. 점검 결과 사진은 이미지만 받는다.

```ts
const ALLOWED_IMAGE_TYPES = new Set(['image/jpeg', 'image/png'])

export function checkInspectionResultImageFile(file: File, input: HTMLInputElement): boolean {
  if (file.type === 'application/pdf') {
    alert('PDF는 등록할 수 없습니다. JPG 또는 PNG 이미지만 등록해 주세요.')
    input.value = ''
    return false
  }
  if (!ALLOWED_IMAGE_TYPES.has(file.type)) {
    alert('JPG 또는 PNG 이미지만 등록할 수 있습니다.')
    input.value = ''
    return false
  }
  return checkImagePdfFileSize(file, input)
}
```

`input.value = ''`가 생각보다 중요하다. 이걸 안 하면 **input에 거부된 파일이 그대로 선택된 상태로 남는다.** 사용자가 같은 파일을 다시 고르면 `change` 이벤트가 안 떠서 "아무 반응이 없는" 상태가 된다.

여기 **반드시 짚어야 할 한계**가 있다. `file.type`은 브라우저가 확장자를 보고 추측한 값이라 **신뢰할 수 없다.** `.jpg`로 이름만 바꾼 실행 파일도 `image/jpeg`로 나온다. 프론트 검증은 **사용자 실수를 빨리 알려주기 위한 것**이지 보안 장치가 아니다. 서버에서 실제 바이트(매직 넘버)를 확인하는 게 맞고, 우리는 아직 그걸 안 넣었다.

## 레이어 4 — 413을 사용자가 이해할 수 있게

한도를 넘겨도 올라가는 경로가 남아 있었다. 여러 장을 한 번에 올리면 **개별 파일은 20MB 이하인데 합계가 서버 한도를 넘는다.** 그러면 여전히 413이다.

기존 에러 핸들러는 서버 메시지를 그대로 보여줬는데, 413에는 **응답 본문이 없다.** Nginx가 돌려주는 HTML 에러 페이지라 `error.response.data.message`가 없다. 결과적으로 사용자는 아무 설명 없는 빈 알림을 봤다.

상태 코드로 분기했다.

```ts
/** 점검결과(FormData) 저장 실패 시 alert — 413 업로드 한도 등 분기 */
export function alertInspectionSaveHttpError(error: unknown): void {
  if (axios.isAxiosError(error) && error.response?.status === 413) {
    alert('업로드 용량이 서버 허용 한도를 넘었습니다(413).')
    return
  }

  const serverMsg = axios.isAxiosError(error)
    ? (error.response?.data as { message?: string } | undefined)?.message
    : undefined
  const fallback = error instanceof Error ? error.message : ''
  alert(serverMsg || fallback || '점검 결과 저장 중 오류가 발생했습니다.')
}
```

이 함수를 만들면서 같은 처리가 화면마다 복붙돼 있던 것도 같이 정리했다. 유지보수 결과 화면과 성능 점검 결과 화면이 각자 비슷한 `onError` 블록을 들고 있었는데, 하나로 모으니 **다음에 에러 분기를 추가할 때 고칠 데가 한 곳**이 됐다.

지금 보면 `alert()`를 쓴 게 아쉽다. 나중에 컨벤션에서 `alert()`를 금지하고 화면 안에서 피드백을 보여주는 쪽으로 바꿨는데, 이때는 아직 그 규칙이 없었다.

## 레이어 5 — 컨테이너가 JVM 옵션을 안 읽고 있었다

여기까지 고치고 나니 업로드는 됐다. 그런데 사진을 여러 장 올린 점검 결과를 **저장할 때** 백엔드가 간헐적으로 죽었다.

힙이 부족해 보여서 compose에 옵션을 넣었다.

```yaml
    environment:
      JAVA_OPTS: "-Xms512m -Xmx512m"
```

그런데 아무 변화가 없었다. 컨테이너에 들어가 `env`를 찍어보면 `JAVA_OPTS`는 멀쩡히 있었다.

Dockerfile을 보고 알았다.

```dockerfile
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**exec 형식 ENTRYPOINT는 셸을 거치지 않는다.** `["java", "-jar", "app.jar"]`는 `java` 실행 파일을 그대로 호출하는 것이고, `$JAVA_OPTS` 같은 변수 치환은 **셸이 하는 일**이라 아예 일어나지 않는다. 환경변수는 프로세스에 전달되지만, 아무도 그걸 읽어서 인자로 넘겨주지 않는다.

```dockerfile
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar app.jar"]
```

`sh -c`로 감싸면 셸이 변수를 펼쳐서 인자로 넘긴다. `exec`를 붙인 건 **셸이 자바의 부모로 남지 않게** 하기 위해서다. `exec` 없이 쓰면 PID 1이 셸이 되고, Docker가 보내는 `SIGTERM`을 셸이 받아 자바에 전달하지 않아서 **graceful shutdown이 안 되고 10초 뒤 강제 종료**된다.

이 함정의 고약한 점은 **아무 에러도 안 난다**는 것이다. 애플리케이션은 멀쩡히 뜨고, 환경변수도 보이고, 다만 옵션이 적용되지 않을 뿐이다. 확인 방법이 없으면 "설정했는데 왜 안 먹지"에서 멈춘다.

그래서 기동 시 실제 힙을 찍게 했다.

```java
@Bean
ApplicationRunner logJvmHeapOnStartup() {
    return args -> {
        long maxMb = Runtime.getRuntime().maxMemory() / (1024 * 1024);
        String javaOpts = System.getenv("JAVA_OPTS");
        System.out.println("[JVM] max heap: " + maxMb + " MB"
                + (javaOpts != null ? " | JAVA_OPTS=" + javaOpts : ""));
    };
}
```

`JAVA_OPTS`에 뭐가 들어왔는지와 **JVM이 실제로 인식한 최대 힙**을 같이 찍는다. 둘이 어긋나면 그 자리에서 드러난다. 로그 한 줄이지만 이후에 힙 관련 문제를 볼 때마다 이 줄을 먼저 확인했다.

참고로 `JAVA_OPTS`는 **표준 환경변수가 아니다.** Tomcat 같은 데서 관례적으로 쓰던 이름이라 자바가 자동으로 읽어주지 않는다. (`JAVA_TOOL_OPTIONS`는 JVM이 자동으로 읽지만, 모든 자바 프로세스에 적용돼서 빌드 도구에까지 영향을 준다.)

## 정리

한 증상을 쫓아 다섯 레이어를 지났다.

| 레이어 | 증상 | 원인 |
|---|---|---|
| axios | 415 / 400 | 기본 `Content-Type: application/json`이 FormData를 덮어씀 |
| Nginx | 413, 서버 로그에 없음 | `client_max_body_size` 기본 1MB |
| 프론트 | 큰 파일을 끝까지 올리고 실패 | 선택 시점 검증 없음 |
| 에러 처리 | 빈 알림창 | 413에는 응답 본문이 없음 |
| JVM | 간헐적 종료, 설정이 안 먹음 | exec 형식 ENTRYPOINT가 `$JAVA_OPTS`를 펼치지 않음 |

남은 교훈 셋.

**첫째, "업로드가 안 된다"는 증상 하나가 아니다.** 레이어마다 다른 실패가 같은 문장으로 보고된다. 그래서 응답 코드를 먼저 확인하는 게 빠르다. 415/400이면 헤더, 413이면 프록시나 서버 한도, 500이면 애플리케이션, 아무것도 안 돌아오면 커넥션이나 타임아웃.

**둘째, 같은 제한이 여러 군데 있다.** 용량 제한만 해도 프론트·Nginx·애플리케이션 서버 세 곳이고, 리버스 프록시가 겹치면 더 늘어난다. 하나를 올릴 땐 나머지도 같이 확인해야 한다.

**셋째, 설정이 적용됐는지 확인할 방법을 같이 넣는다.** 레이어 5가 특히 그랬다. 조용히 무시되는 설정은 영원히 안 먹는다. 기동 로그 한 줄이 그걸 막는다.

마지막으로, 지금 다시 한다면 **사진을 업로드 전에 브라우저에서 리사이즈**할 것 같다. 점검 보고서에 들어가는 사진은 어차피 가로 1000px이면 충분한데, 태블릿은 4000px짜리를 올린다. 클라이언트에서 줄이면 위 다섯 레이어 중 세 개가 애초에 문제되지 않는다. 한도를 올리는 것보다 **올릴 양을 줄이는 쪽**이 근본적이었다.
