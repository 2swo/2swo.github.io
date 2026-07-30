---
title: PDF 리포트에서 OOM을 하루에 다섯 번 다른 이유로 만났다
date: 2026-07-30 22:30:00 +09:00
categories: [Backend, Spring]
tags: [java, jvm, troubleshooting, docker]
description: 보고서 출력이 OutOfMemoryError로 죽었다. 힙을 올려서 끝날 줄 알았는데 이미지 해상도, 서브리포트 병렬 fill, 쿼리 행 중복, 리포트 병합 방식까지 원인이 계속 나왔다. 되돌린 수정까지 포함한 하루 기록.
---

점검 보고서를 PDF로 출력하는 기능이 `OutOfMemoryError`로 죽었다. 설비가 많은 현장일수록 잘 죽었고, 죽으면 컨테이너가 통째로 재시작됐다.

하루 동안 커밋을 일곱 개 넣었다. 그중 하나는 revert다. **같은 OOM을 다섯 가지 다른 이유로 만났기** 때문인데, 이런 경험은 정리해두지 않으면 다음에 또 처음부터 쫓게 된다.

리포트 엔진은 JasperReports지만, **메모리를 많이 쓰는 문서 생성 전반에 공통되는 이야기**다.

## 들어가기 전에 — OOM은 증상이다

제일 먼저 적어둘 것. `OutOfMemoryError`는 **"메모리가 모자랐다"는 사실만** 알려준다. 왜 모자랐는지는 안 알려준다. 가능한 원인이 최소 셋이다.

1. 애초에 할당된 힙이 작다
2. 한 번에 올리는 데이터가 크다
3. 들고 있지 않아도 될 걸 들고 있다

힙을 올려서 넘어가면 1번만 해결된다. 2·3번이 섞여 있으면 **더 큰 입력에서 똑같이 죽는다.** 우리가 하루를 쓴 이유가 그거였다.

## 원인 1 — 힙이 512MB였다

서버 RAM은 30GB인데 컨테이너 JVM 힙은 512MB로 묶여 있었다.

```yaml
    environment:
      JAVA_OPTS: "-Xms512m -Xmx512m"
```

리포트 엔진은 보통 **완성된 문서 전체를 메모리에 들고** 있다가 내보낸다. 페이지 수가 수백 장이면 그 자체로 수백 MB다.

```yaml
      JAVA_OPTS: "-Xms512m -Xmx2048m"
```

여기서 두 가지를 같이 했다.

**이미지에도 기본값을 박았다.** compose의 환경변수가 누락되거나 옛 compose 파일로 배포되는 경우를 대비해서다.

```dockerfile
# compose 미반영 시에도 OOM 방지 (서버 RAM 은 넉넉하므로 Java 힙만 별도 제한)
ENV JAVA_OPTS="-Xms512m -Xmx2048m"
```

**기동 시 실제 힙을 로그로 찍게 했다.**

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

이게 필요했던 건, **환경변수를 넣었는데 적용이 안 되는 함정**을 이미 겪었기 때문이다. exec 형식 `ENTRYPOINT`는 셸을 거치지 않아서 `$JAVA_OPTS`가 펼쳐지지 않는다.

```dockerfile
ENTRYPOINT ["java", "-jar", "app.jar"]                       # ❌ 변수 치환 안 됨
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar app.jar"] # ✅
```

`JAVA_OPTS`에 들어온 값과 JVM이 **실제로 인식한 힙**을 같이 찍으면 둘이 어긋날 때 바로 보인다.

### 배포가 환경변수 변경을 반영하지 않았다

힙을 올리고 배포했는데 로그에는 여전히 512MB가 찍혔다. `docker compose up -d`가 **환경변수만 바뀐 경우 컨테이너를 재생성하지 않을 때**가 있다.

```yaml
      - name: Deploy
        run: |
          docker compose pull
          docker compose up -d --force-recreate backend   # ← 강제 재생성
          docker compose up -d
```

이런 "설정은 바꿨는데 안 먹는" 상황이 하루에 두 번 나왔다. 그래서 **기동 로그에 실제 값을 찍는 습관**이 더 중요해졌다.

> 설정을 바꿨으면 그 설정이 적용됐는지 확인할 방법을 같이 만든다. 로그 한 줄이면 된다. 없으면 "분명히 바꿨는데"에서 한 시간을 쓴다.
{: .prompt-tip }

## 원인 2 — 원본 해상도 사진을 그대로 올리고 있었다

힙을 2GB로 올려도 사진이 많은 현장에서는 여전히 죽었다.

리포트에 현장 사진이 들어간다. 태블릿으로 찍은 원본이 스토리지에 그대로 올라가 있고, 리포트는 그걸 받아 그린다. 기존 코드는 이랬다.

```java
public static URL toImageUrl(String objectKey) {
    String signed = presignedUrl(objectKey);
    return signed == null ? null : new URL(signed);
}
```

URL을 넘기면 리포트 엔진이 알아서 받아 그린다. 편하지만, **엔진은 원본을 그대로 디코딩한다.**

여기서 중요한 산수가 있다. JPEG는 압축 포맷이라 파일은 3MB여도, **메모리에 펼쳐진 비트맵은 가로×세로×4바이트**다.

```
4000 × 3000 픽셀 × 4바이트 = 약 48MB   (파일은 3MB짜리였는데)
```

사진 10장이면 480MB. 2GB 힙이 사진 몇 십 장에 날아간다. 그런데 **PDF에서 실제로 표시되는 크기는 가로 500px 남짓**이다. 48MB를 디코딩해서 500px로 축소해 그리고 버리는 셈이었다.

받는 시점에 줄였다.

```java
/** PDF 표시 크기(최대 ~520px) 대비 여유를 둔 상한 — 원본 고해상도 사진 OOM 방지 */
private static final int MAX_REPORT_IMAGE_EDGE = 640;

/**
 * 원본을 presigned URL 로 받아 리포트 표시에 맞게 축소한 Image 를 반환한다.
 * (메서드명은 기존 리포트 템플릿 호환을 위해 유지)
 */
public static Image toImageUrl(String objectKey) {
    String signed = presignedUrl(objectKey);
    if (signed == null) {
        return null;
    }
    try (InputStream inputStream = new URL(signed).openStream()) {
        var original = ImageIO.read(inputStream);
        if (original == null) {
            return null;
        }
        if (original.getWidth() <= MAX_REPORT_IMAGE_EDGE
                && original.getHeight() <= MAX_REPORT_IMAGE_EDGE) {
            return original;
        }
        return Thumbnails.of(original)
                .size(MAX_REPORT_IMAGE_EDGE, MAX_REPORT_IMAGE_EDGE)
                .keepAspectRatio(true)
                .asBufferedImage();
    } catch (IOException | IllegalArgumentException e) {
        return null;
    }
}
```

몇 가지 선택.

**반환 타입을 `URL`에서 `Image`로 바꿨다.** 리포트 템플릿의 image expression은 둘 다 받는다. 우리가 직접 로드하면 **무엇을 메모리에 올릴지 통제**할 수 있다.

**메서드 이름은 그대로 뒀다.** 템플릿 수십 개가 `toImageUrl(...)`로 호출하고 있어서다. 이름과 실제 동작이 어긋나는 건 좋지 않지만, 바이너리로 컴파일된 템플릿을 전부 다시 만드는 비용과 저울질했다. 주석에 이유를 남겨뒀다.

**이미 작으면 그대로 반환한다.** 작은 이미지를 굳이 재인코딩할 이유가 없다.

**실패 시 null을 반환한다.** 사진 하나가 깨졌다고 보고서 전체 출력이 실패하면 안 된다. 그 자리만 비고 나머지는 나온다.

솔직히 적자면 이것도 **완전한 해법은 아니다.** `ImageIO.read()`가 이미 원본 전체를 디코딩하므로, 축소 전 한순간은 48MB를 들고 있다. 제대로 하려면 `ImageReader`의 `setSourceSubsampling()`으로 **디코딩 단계에서 솎아 읽어야** 한다. 더 나은 건 **업로드 시점에 리포트용 썸네일을 만들어 두는 것**이다. 지금 구조는 보고서를 뽑을 때마다 매번 원본을 받아 줄인다.

## 원인 3 — 서브리포트가 병렬로 채워지고 있었다

사진을 줄였는데도 특정 보고서만 죽었다. 그 보고서는 서브리포트가 두 개였다.

JasperReports는 기본적으로 **서브리포트를 별도 스레드에서 채운다.** 메인이 서브의 완료를 기다리는 동안 다른 서브를 진행시키려는 설계다. 문제는 **서브리포트 여럿이 동시에 이미지를 메모리에 올린다**는 것이다. 각각이 피크를 찍는 시점이 겹치면 합산 피크가 두 배가 된다.

순차 실행으로 바꿨다.

```properties
# 서브리포트 병렬 fill 시 이미지 메모리 피크 방지
net.sf.jasperreports.subreport.runner.factory=net.sf.jasperreports.engine.fill.JRImmediateSubreportRunnerFactory
```

`JRImmediateSubreportRunnerFactory`는 **서브리포트를 호출 스레드에서 즉시 실행**한다. 스레드를 안 만드니 동시 피크가 사라진다.

대가는 속도다. 병렬 이점이 없어지니 생성 시간이 늘어난다. 하지만 **리포트 출력은 사용자가 버튼을 누르고 기다리는 작업**이라, 조금 느린 것과 OOM으로 실패하는 것 중에는 선택의 여지가 없었다.

여기서 배운 일반적인 교훈. **"병렬이라 빠르다"는 메모리를 무한하다고 가정할 때만 맞다.** 동시 실행 수를 제한하지 않은 병렬화는 입력이 커지면 메모리 피크부터 터진다. 스레드 수가 아니라 **동시에 들고 있는 데이터 크기**로 생각해야 한다.

## 원인 4 — 쿼리가 행을 중복시켜 서브리포트를 중복 생성했다

여기가 제일 찾기 어려웠다.

메인 리포트가 설치 위치 목록을 뽑고, 위치마다 서브리포트를 하나씩 만드는 구조였다. 그런데 이력 테이블을 조인하면서 **같은 위치가 여러 번 나오고** 있었다. 이력이 3건이면 같은 위치가 3행이 되고, **서브리포트가 3번 생성**된다.

보고서는 눈으로 보면 좀 이상한 정도였다. 메모리는 그만큼 몇 배로 썼다.

```sql
-- 위치당 1행이어야 하는데 이력 조인으로 중복
SELECT DISTINCT EQUIP_CD, EQUIP_LO
  FROM ...
 WHERE TENANT_CD = #{tenantCd}
   AND INSPECT_YM = #{inspectYm}
 ORDER BY EQUIP_CD, EQUIP_LO
```

`DISTINCT`를 넣고 서브쿼리를 관리 단위·기간으로 좁혀서 중복을 제거했다.

이 교훈이 꽤 일반적이다. **데이터 1행당 무거운 작업이 붙는 구조에서는, 쿼리의 행 중복이 성능 문제가 아니라 메모리 문제로 나타난다.** 평범한 목록 조회라면 중복 행 몇 개는 눈에 거슬리는 수준이지만, 행마다 서브리포트나 이미지가 딸려오면 배수로 터진다.

### 그리고 이 수정을 되돌렸다

같은 날, **위치별로 리포트를 쪼개서 생성**하는 구조로 바꾸는 시도를 했다. 한 번에 들고 있는 양을 줄이려는 의도였다.

결과는 더 나빴다. 쪼갠 조각을 나중에 합쳐야 하는데, 그 병합 단계에서 **조각 전부를 동시에 들고 있게** 됐다. 쪼갠 의미가 없어졌을 뿐 아니라 관리할 코드만 늘었다.

```
Revert LOCATION_HIST query changes causing merged report OOM
- 메인 SQL 을 SELECT DISTINCT ORDER BY 로 복구
- 위치 분할 리포트 생성 코드 제거
- 영향받은 템플릿 재컴파일
```

되돌렸다. 서비스 파일 7개에서 코드가 줄었다.

**"메모리를 줄이려고 쪼갰는데 합치느라 더 썼다"**는 게 이 수정의 교훈이다. 스트리밍으로 처리할 수 없는 구조에서 분할은 피크를 줄이지 못한다. 분할이 의미가 있으려면 **조각을 처리하고 버릴 수 있어야** 한다. 그게 다음 원인으로 이어졌다.

## 원인 5 — 병합할 때 리포트 두 개를 동시에 들고 있었다

두 리포트를 이어 붙여 한 PDF로 내보내는 기능이 있다. 기존 구현은 이랬다.

```java
JasperPrint jp1 = createJasperPrint(reportName1, params1, data1);

Map<String, Object> params2WithOffset = new HashMap<>(params2);
params2WithOffset.put("PARAM_PAGE_OFFSET", jp1.getPages().size());
JasperPrint jp2 = createJasperPrint(reportName2, params2WithOffset, data2);

appendPages(jp1, jp2);                              // jp2 의 페이지를 jp1 에 붙인다

return JasperExportManager.exportReportToPdf(jp1);
```

문제가 보인다. `jp1`과 `jp2`가 **동시에 메모리에 있다.** 각각이 완성된 문서 객체고, 거기에 `appendPages`로 합친 결과까지 들고 있다가 PDF로 내보낸다. 피크가 **두 문서 + 합친 것 + PDF 바이트 배열**이다.

각각을 임시 파일로 내보내고 파일 단위로 병합하게 바꿨다.

```java
Path pdf1Path = Files.createTempFile("report-", "-1.pdf");
Path pdf2Path = Files.createTempFile("report-", "-2.pdf");
try {
    JasperPrint jp1 = createJasperPrint(reportName1, params1, data1);
    int pageOffset = jp1.getPages().size();
    JasperExportManager.exportReportToPdfFile(jp1, pdf1Path.toString());
    jp1.getPages().clear();                          // ← 즉시 비운다

    Map<String, Object> params2WithOffset = new HashMap<>(params2);
    params2WithOffset.put("PARAM_PAGE_OFFSET", pageOffset);
    JasperPrint jp2 = createJasperPrint(reportName2, params2WithOffset, data2);
    JasperExportManager.exportReportToPdfFile(jp2, pdf2Path.toString());
    jp2.getPages().clear();

    return ReportPdfMergeHelper.merge(pdf1Path, pdf2Path);
} finally {
    Files.deleteIfExists(pdf1Path);
    Files.deleteIfExists(pdf2Path);
}
```

```java
public static byte[] merge(Path... pdfFiles) throws IOException {
    try (ByteArrayOutputStream outputStream = new ByteArrayOutputStream()) {
        PDFMergerUtility merger = new PDFMergerUtility();
        merger.setDestinationStream(outputStream);
        for (Path pdfFile : pdfFiles) {
            if (pdfFile != null && Files.exists(pdfFile)) {
                merger.addSource(pdfFile.toFile());   // ← 파일에서 스트리밍
            }
        }
        merger.mergeDocuments(null);
        return outputStream.toByteArray();
    }
}
```

달라진 점.

**디스크를 메모리 대신 쓴다.** 중간 산출물이 힙이 아니라 `/tmp`에 있다. 디스크는 힙보다 훨씬 넉넉하다.

**`getPages().clear()`로 즉시 놓아준다.** 내보내기가 끝난 문서 객체는 더 쓸 일이 없다. 변수 스코프가 끝날 때까지 기다리지 않고 **그 자리에서 비운다.** 원인 4에서 "쪼개도 소용없었던" 이유가 이걸 안 했기 때문이었다. **조각을 처리하고 버려야 분할이 의미가 있다.**

**페이지 오프셋은 먼저 읽어둔다.** `clear()` 전에 `getPages().size()`를 받아놔야 한다. 머리말 쪽수 표기에 쓰이는 값이다.

**`finally`에서 임시 파일을 지운다.** 안 지우면 `/tmp`가 찬다. 리포트는 하루에 수십 번 생성되므로 금방 쌓인다.

`PDFMergerUtility`는 소스를 파일로 받으면 **필요한 부분만 읽어가며** 병합한다. `addSource(InputStream)`으로 넘기면 메모리에 올라가므로, 파일 경로로 주는 게 요지였다.

## 바이너리에 빌드 가드를 걸었다

원인 4의 쿼리 수정에는 함정이 하나 더 있었다. 리포트 템플릿이 **소스(`.jrxml`)와 컴파일된 바이너리(`.jasper`)** 두 파일로 관리되는데, 운영 이미지는 바이너리만 패키징한다.

즉 **소스의 SQL만 고치고 바이너리를 다시 컴파일하지 않으면, 배포는 성공하는데 옛 쿼리가 돈다.** OOM이 안 고쳐진 채로. 에러도 없다.

빌드 단계에서 막았다.

```dockerfile
# 메인 템플릿에 문제 테이블 참조가 남아 있으면 빌드 실패 (행 중복 OOM 방지)
RUN set -e; \
    JAR=$(ls build/libs/*.jar | grep -v plain | head -1); \
    cd /tmp && jar -xf "$JAR" BOOT-INF/classes/reports/report_main.jasper; \
    if strings BOOT-INF/classes/reports/report_main.jasper | grep -q 'LOCATION_HIST'; then \
      echo "ERROR: report_main.jasper still contains LOCATION_HIST — recompile jasper"; \
      exit 1; \
    fi
```

**컴파일된 바이너리에 `strings`를 돌려 문자열이 남아 있는지 본다.** 세련된 방법은 아니다. 바이너리 포맷에 의존하고, 테이블명이 바뀌면 이 검사도 같이 고쳐야 한다.

그래도 넣은 이유는, 이게 **"조용히 틀리는" 종류의 실수**라서다. 소스만 고치고 넘어가면 배포는 초록불이고 증상은 그대로다. 못생긴 검사라도 **빌드를 빨갛게 만드는 쪽**이 낫다.

나중에는 더 일반적인 방식으로 바꿨다. 소스에 짝이 되는 바이너리가 없거나 오래됐으면 빌드를 실패시키는 Gradle 태스크다.

```groovy
tasks.register('verifyReportsSync', JavaExec) {
    group = 'verification'
    description = 'Fail if a reports/*.jrxml has no sibling .jasper'
    mainClass = 'com.example.api.report.ReportsSyncVerifier'
}

bootJar { dependsOn verifyReportsSync }
```

## 그날의 커밋 목록

```
#197 Jasper OOM                                          ← 힙 512m → 1024m, 이미지 축소
#197 Jasper OOM HotFIX                                   ← 운영 급한 불
fix: dedupe install locations to prevent duplicate OOM   ← 쿼리 행 중복 제거
fix: enforce 2GB heap and sequential subreports          ← 힙 2GB, 서브리포트 순차화, 빌드 가드
fix: merge reports via temp PDF files                    ← 임시 파일 병합
fix: remove PdfMergeHelper to fix CI build               ← CI 깨짐 수습
Revert LOCATION_HIST query changes causing merged OOM    ← 위치 분할 되돌림
```

일곱 개 중 하나는 되돌림, 하나는 자기가 깨뜨린 CI 수습이다. 급할 때는 이렇게 된다.

## 정리

| # | 원인 | 조치 |
|---|---|---|
| 1 | 힙 512MB | 2GB + 이미지 기본값 + 기동 로그 + `--force-recreate` |
| 2 | 원본 해상도 이미지 디코딩 | 받는 시점에 640px로 축소 |
| 3 | 서브리포트 병렬 fill | 즉시 실행 러너로 순차화 |
| 4 | 쿼리 행 중복 → 서브리포트 중복 | `DISTINCT` + 서브쿼리 범위 축소 |
| 5 | 병합 시 문서 두 개 동시 보유 | 임시 PDF 파일 + `clear()` + 스트리밍 병합 |

관통하는 교훈 넷.

**첫째, OOM은 원인이 아니라 증상이다.** 힙을 올려 넘어가면 더 큰 입력에서 다시 만난다. "무엇이 메모리를 차지하는가"를 봐야 한다. 힙 덤프(`-XX:+HeapDumpOnOutOfMemoryError`)를 먼저 떠놨으면 하루가 반나절이 됐을 것 같다.

**둘째, 파일 크기와 메모리 크기는 다르다.** 3MB 사진이 48MB 비트맵이 된다. 압축된 포맷을 다룰 때는 **펼쳐진 크기로 계산**해야 한다.

**셋째, 분할은 조각을 버릴 수 있을 때만 의미가 있다.** 쪼개놓고 나중에 다 합치면 피크는 그대로다. 처리하고 `clear()`하거나 디스크로 내보내야 한다.

**넷째, 메모리 문제는 행 수에 비례해서 커진다.** 행마다 무거운 작업이 붙는 구조라면, 쿼리의 중복 행 하나가 메모리 배수가 된다. 평소엔 "좀 이상한 데이터" 정도로 보이는 게 여기서는 장애가 된다.

마지막으로, 근본적으로는 **리포트 생성을 동기 요청으로 처리하는 것 자체**가 한계다. 지금은 사용자가 버튼을 누르면 그 요청 스레드가 2GB까지 쓸 수 있는 작업을 한다. 동시에 세 명이 누르면 어떤 힙이든 모자란다. 큐에 넣고 비동기로 만들어 생성 결과를 내려받게 하는 쪽이 맞는데, 아직 못 바꿨다. 이 글의 다섯 가지는 전부 **그 구조를 유지한 채 버티는 방법**이었다.
