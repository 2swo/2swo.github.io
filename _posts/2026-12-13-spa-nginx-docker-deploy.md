---
title: SPA를 Nginx 컨테이너로 배포하며 밟은 지뢰 5가지
date: 2026-12-13 21:00:00 +09:00
pin: true
mermaid: true
categories: [Infra, Nginx]
tags: [nginx, docker, deploy, ci-cd, troubleshooting]
description: React SPA를 멀티스테이지 Docker 이미지로 만들어 Nginx로 서빙할 때, 로컬 dev 서버에서는 멀쩡했지만 운영 컨테이너에서만 터졌던 문제들과 그 해결 방법.
---

업무용 React SPA를 Docker 이미지로 말아서 Nginx로 서빙하는 구성을 운영하면서, **로컬 Vite dev 서버에서는 전혀 보이지 않다가 컨테이너에서만 터지는** 문제를 여러 번 만났다. 대부분 "SPA니까 정적 파일만 잘 내려주면 되겠지"라는 가정이 깨지는 지점이었다.

이 글은 그 중 재발 가능성이 높았던 다섯 가지와, 각각을 어떻게 구조적으로 막았는지에 대한 기록이다.

한 요청이 컨테이너 Nginx 를 지나는 길을 먼저 그려 두면 뒤의 이야기가 따라가기 쉽다.

```mermaid
flowchart LR
    B["브라우저"] --> N["컨테이너 Nginx :80"]
    N -->|"/api/*"| U["변수 upstream<br/>런타임 DNS 해석"]
    U --> K["백엔드"]
    N -->|"js · css · woff2 · png"| S["1년 immutable 캐시"]
    N -->|"mjs"| M["text/javascript<br/>+ 1년 캐시"]
    N -->|"/index.html"| I["no-store"]
    N -->|"그 외 모든 경로"| F["try_files → index.html<br/>SPA fallback"]
```

## 기본 구성

빌드와 런타임을 분리한 멀티스테이지 Dockerfile이다. 빌드 단계는 Node, 런타임은 Nginx alpine만 남긴다.

```dockerfile
# ===== Build Stage =====
FROM node:24.15.0-alpine AS builder
WORKDIR /app

RUN corepack enable && corepack prepare pnpm@10.33.0 --activate

COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

COPY . .
RUN pnpm build

# ===== Runtime Stage =====
FROM nginx:1.27-alpine AS runtime
ARG NGINX_API_UPSTREAM

COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /tmp/default.conf
RUN sed -e "s|__NGINX_API_UPSTREAM__|${NGINX_API_UPSTREAM}|g" /tmp/default.conf > /etc/nginx/conf.d/default.conf \
    && rm /tmp/default.conf \
    && nginx -t

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

의존성 설치 레이어를 소스 복사보다 **먼저** 두는 건 흔한 패턴이지만, 여기서 중요한 건 `pnpm install --frozen-lockfile`이다. 락파일과 어긋나면 그 자리에서 실패한다. CI에서 조용히 다른 버전이 깔려 "내 로컬에선 되는데"가 생기는 경로를 하나 줄인다.

빌드 단계의 Node 버전도 로컬 개발 버전과 같은 계열로 고정했다. 재현성은 "같은 커밋이면 같은 산출물"이 보장될 때만 의미가 있다.

## 1. `/api` 요청이 index.html로 떨어진다

SPA 설정의 기본은 이것이다.

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

클라이언트 라우팅 경로에서 새로고침해도 404가 아니라 index.html을 받게 하는 처리다. 그런데 이것만 있으면 **`/api/...` 요청도 index.html로 떨어진다.**

로컬에서는 안 보인다. Vite dev 서버가 프록시 설정으로 `/api`를 백엔드에 넘겨주기 때문이다.

```ts
// vite.config.ts — 개발에서만 동작하는 프록시
server: {
  proxy: {
    '/api': { target: process.env.DEV_API_PROXY_TARGET ?? 'http://localhost:8090' }
  }
}
```

컨테이너 Nginx에는 이 프록시가 없다. 그래서 운영 설정에 같은 역할을 명시적으로 써줘야 한다.

```nginx
location /api {
    proxy_pass $api_upstream;
    proxy_http_version 1.1;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

증상이 고약한 이유는 **에러가 안 나기 때문**이다. 요청은 200으로 성공하고, 응답 본문이 HTML이다. 프론트에서는 `response.json()`이 `Unexpected token '<'`로 터진다. 네트워크 탭의 상태 코드만 보면 정상이라 원인까지 가는 데 시간이 걸린다.

> API 요청이 200인데 JSON 파싱에서 터지면, 응답 본문이 HTML인지부터 확인하자. 거의 SPA fallback이다.
{: .prompt-tip }

## 2. `proxy_pass`에 호스트명을 직접 쓰면 빌드가 깨진다

위 설정을 처음엔 이렇게 썼다.

```nginx
proxy_pass http://backend:8080;
```

그러자 **이미지 빌드 단계**에서 실패했다. Dockerfile 마지막의 `nginx -t` 때문이다.

Nginx는 `proxy_pass`에 리터럴 호스트명을 쓰면 **설정 로드 시점에** DNS를 해석하려 한다. 빌드 중인 컨테이너는 Compose 네트워크에 붙어 있지 않으니 `backend`라는 이름이 해석될 리 없다. 설정 문법은 맞는데 검증에서 떨어진다.

해결은 `proxy_pass`에 변수를 쓰는 것이다. 변수를 쓰면 Nginx가 upstream 해석을 **요청 시점(런타임)으로 미룬다.**

```nginx
location /api {
    # 변수를 쓰면 DNS 조회가 런타임으로 미뤄진다.
    # 127.0.0.11 은 Docker 내장 DNS 리졸버.
    resolver 127.0.0.11 valid=30s ipv6=off;
    set $api_upstream __NGINX_API_UPSTREAM__;
    proxy_pass $api_upstream;
    ...
}
```

단, 변수를 쓰면 `resolver` 지시어가 **필수**다. 없으면 런타임에 `no resolver defined to resolve ...`로 502가 난다. `127.0.0.11`은 Docker가 컨테이너에 꽂아주는 내장 DNS다. `valid=30s`로 캐시를 짧게 잡아두면 백엔드 컨테이너가 재생성되며 IP가 바뀌어도 30초 안에 따라간다.

리터럴 호스트명을 쓸 때는 반대로, 백엔드 컨테이너가 재시작되어 IP가 바뀌어도 Nginx는 **시작할 때 해석한 옛 IP를 계속 쓴다.** 배포 후에 간헐적으로 502가 나다가 Nginx를 재시작하면 낫는다면 이쪽을 의심해야 한다.

## 3. 백엔드 주소를 번들에 박지 않기

프론트는 **항상 상대경로 `/api`로만 호출한다.** 절대 URL을 번들에 넣지 않는 걸 규칙으로 뒀다.

예전에는 [설정 파일에서 주석으로 dev와 prod를 전환](/posts/comment-toggled-environments/)하고 있었다. 그게 왜 한계였는지는 따로 적었다.

```ts
// 환경에 따라 달라지는 값이 번들에 들어간다 → 환경마다 다른 번들이 필요해진다
const BASE = import.meta.env.VITE_API_BASE_URL   // ❌

// 어느 환경이든 같은 코드. 환경 차이는 Nginx가 흡수한다
const response = await fetch(`/api${path}`, init) // ✅
```

이렇게 해두면 환경별 차이가 **빌드 산출물이 아니라 Nginx 설정 한 줄**로 좁혀진다. 그 한 줄은 build-arg로 주입한다.

```yaml
# CI — 브랜치에 따라 다른 upstream을 주입
docker build \
  --build-arg NGINX_API_UPSTREAM="${NGINX_API_UPSTREAM_DEV}" \
  -t "${IMAGE_TAG}" .
```

여기에 작은 안전장치가 하나 더 있다. build-arg를 **빠뜨리면** `sed` 치환 결과가 빈 문자열이 되고, `proxy_pass ;`는 문법 오류라 `nginx -t`가 거기서 멈춘다. 즉 설정 실수가 **배포 후 502가 아니라 빌드 실패로** 드러난다.

> 잘못된 설정은 가능한 한 이른 단계에서, 가능한 한 시끄럽게 실패하는 쪽이 낫다. 운영에서 조용히 502로 만나는 것보다 CI에서 빨간불로 만나는 게 훨씬 싸다.
{: .prompt-info }

## 4. `.mjs`가 `octet-stream`으로 내려가서 동적 import가 거부된다

이게 가장 찾기 어려웠다.

PDF 미리보기 기능이 **로컬과 데스크톱 웹에서는 멀쩡한데 모바일 웹과 앱에서만** 열리지 않았다. 콘솔에는 이 메시지가 떴다.

```
Failed to fetch dynamically imported module: https://.../assets/pdf.worker.min-abc123.mjs
```

파일이 없을 때와 **문구가 똑같다.** 그래서 처음엔 빌드 산출물에 워커가 안 들어갔거나 경로가 틀렸다고 보고 그쪽을 한참 팠다. 실제로는 파일이 멀쩡히 있었고, `curl`로 받아보면 200이 떨어졌다.

범인은 응답 헤더였다.

```
Content-Type: application/octet-stream
```

Nginx 1.27의 기본 `mime.types`에는 **`.mjs` 매핑이 없다.** 자바스크립트 관련 줄이 `application/javascript js;` 하나뿐이다. 그래서 `.mjs`는 기본값인 `application/octet-stream`으로 내려간다. 브라우저는 ES 모듈의 MIME 타입을 엄격하게 검사하기 때문에, 파일을 멀쩡히 받고도 모듈로 실행하길 거부한다.

```nginx
location ~* \.mjs$ {
    default_type text/javascript;
    expires 1y;
    add_header Cache-Control "public, immutable";
    access_log off;
}
```

정적 자원 캐시 규칙을 `\.(?:js|css|woff2?|...)$`로 잡아뒀는데 `\.js$`는 `.mjs`에 걸리지 않으니, 캐시 헤더도 이 블록에서 같이 준다.

교훈 둘:

1. **"모듈을 못 가져왔다"는 메시지는 파일이 없다는 뜻이 아니다.** 네트워크 탭에서 상태 코드와 `Content-Type`을 같이 보자.
2. 번들러가 새로운 확장자를 내보내기 시작하면(워커, WASM 등) **웹서버의 MIME 테이블이 따라오는지** 확인해야 한다.

## 5. 캐시 전략: 정적 자원과 index.html을 다르게 다룬다

해시가 붙은 산출물과 진입점은 캐시 정책이 정반대여야 한다.

```nginx
# 해시 파일명 → 내용이 바뀌면 이름이 바뀐다. 1년 immutable.
location ~* \.(?:js|css|woff2?|ttf|otf|eot|svg|png|jpg|jpeg|gif|webp|ico)$ {
    expires 1y;
    add_header Cache-Control "public, immutable";
    access_log off;
}

# 진입점 → 항상 최신을 받아야 새 번들을 가리킨다.
location = /index.html {
    add_header Cache-Control "no-store";
}
```

`index.html`을 캐시하면 배포 후에도 브라우저가 **옛 index.html을 들고 옛 번들 해시를 요청한다.** 그 번들은 이미 지워졌으니 흰 화면이 뜬다. `no-store`가 이 조합을 끊는다.

반대로 해시 파일은 내용이 바뀌면 파일명 자체가 바뀌므로 무효화를 걱정할 필요가 없다. `immutable`을 붙이면 브라우저가 재검증(304 왕복)조차 생략한다.

여기에 gzip을 켜서 전송량을 줄인다.

```nginx
gzip on;
gzip_comp_level 6;
gzip_min_length 1024;
gzip_types text/plain text/css application/json application/javascript
           text/xml application/xml application/xml+rss text/javascript image/svg+xml;
```

`gzip_min_length`를 둔 이유는 작은 응답은 압축 이득보다 CPU 비용이 커서다. `gzip_types`에 `text/html`이 없는 건 Nginx가 기본으로 포함하기 때문이다.

## 배포 파이프라인: 브랜치를 환경에 매핑한다

CI는 `lint → package → deploy` 3단계이고, **브랜치가 곧 환경**이다.

| 브랜치 | 이미지 태그 | 배포 대상 | 외부 노출 |
|---|---|---|---|
| `dev` | `dev-<short-sha>` | 개발 컨테이너 | 호스트 포트 직접 바인딩 |
| `main` | `prod-<short-sha>` | 운영 컨테이너 | Edge Nginx 경유, 포트 미바인딩 |

태그에 커밋 SHA를 박아두는 게 핵심이다. `latest`만 쓰면 롤백할 과거가 남지 않는다. SHA 태그가 남아 있으면 **롤백은 이전 SHA로 재배포하는 것**이 전부다.

운영 컨테이너는 호스트 포트를 아예 잡지 않고 공용 네트워크에 합류시킨 뒤 Edge Nginx가 라우팅한다. 이러면 TLS 종료와 보안 헤더를 Edge 한 곳에서 처리할 수 있고, 애플리케이션 컨테이너를 호스트 포트로 직접 찌를 수 없게 된다.

배포 대상 Docker 데몬은 `DOCKER_HOST` 환경변수로만 정한다.

```bash
# 미설정 → 로컬 소켓(/var/run/docker.sock)
# ssh://deploy@service-host → 원격 데몬
```

YAML을 고치지 않고 CI 변수만 바꿔서 단일 호스트 → 분리 호스트로 넘어갈 수 있게 길을 열어둔 것이다.

빌드 쪽에는 레지스트리 호환 때문에 넣은 플래그가 하나 있다.

```bash
docker build --provenance=false --sbom=false ...
```

Docker 24+ BuildKit은 기본으로 provenance/SBOM attestation을 붙이는데, 그러면 결과가 단일 이미지 매니페스트가 아니라 매니페스트 리스트(OCI index)가 된다. 일부 레지스트리 UI가 이걸 제대로 못 보여줘서 껐다.

## 운영 Nginx에 올린 보안 레이어

내부 업무용 시스템이라 검색 노출이 필요 없어서, Edge 쪽에 차단 레이어를 따로 뒀다.

```nginx
# IP 차단 — 목록 파일만 고치고 reload
geo $bad_ip {
    default 0;
    include /etc/nginx/conf.d/bot-ips.list;
}

# 스캐너 UA 차단. 빈 UA("")도 포함
map $http_user_agent $bad_bot {
    default 0;
    ""      1;
    ~*(?:sqlmap|nikto|zgrab|masscan|nuclei|dirbuster|gobuster|acunetix) 1;
}

limit_req_zone  $binary_remote_addr zone=app_general:10m rate=15r/s;
limit_req_zone  $binary_remote_addr zone=app_api:10m     rate=30r/s;
limit_conn_zone $binary_remote_addr zone=app_conn:10m;
```

`geo`와 `map`을 쓰는 이유는 **차단 목록이 늘어나도 `server` 블록을 안 건드려도 되기** 때문이다. IP를 추가할 땐 `bot-ips.list`에 한 줄 넣고 reload하면 끝이다.

빈 User-Agent를 차단 대상에 넣은 건 정상 브라우저는 UA를 항상 보내기 때문이다. 다만 헬스체크나 사내 모니터링 도구가 UA 없이 찌르는 경우가 있으니 켜기 전에 로그를 먼저 확인하는 게 좋다.

레이트 리밋 존을 일반과 API로 나눈 건 성격이 달라서다. 화면 하나 여는 데 정적 자원 요청이 여러 개 날아가므로 일반 쪽은 넉넉해야 하고, API는 그리드 조회처럼 묶어서 날아오는 패턴을 감안해야 한다.

Swagger나 actuator 같은 관리 엔드포인트는 스니펫으로 분리해 내부망에서만 열었다.

```nginx
# internal-only.conf
allow 127.0.0.1;
allow 10.0.0.0/8;
allow 172.16.0.0/12;
allow 192.168.0.0/24;
deny  all;
```

응답 보안 헤더도 스니펫으로 빼서 `server` 블록마다 `include`한다.

```nginx
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
```

`always`를 빼면 **4xx/5xx 응답에는 헤더가 안 붙는다.** 에러 페이지에서 헤더가 빠지는 게 더 위험하므로 항상 붙이는 게 맞다.

## 정리

다섯 가지 모두 공통점이 있다. **개발 서버가 조용히 대신 해주던 일**이 운영 컨테이너에는 없어서 생긴 문제들이다.

- `/api` 프록시 → Vite dev 서버가 해주던 것
- MIME 타입 → dev 서버가 알아서 붙여주던 것
- 캐시 정책 → dev 서버에는 아예 없던 개념

그래서 체크리스트를 이렇게 정리해 두었다.

- [ ] SPA fallback(`try_files`)보다 `/api` 블록이 먼저 매칭되는가
- [ ] `proxy_pass`에 변수를 쓰고 `resolver`를 선언했는가
- [ ] 환경별 값이 번들이 아니라 build-arg로 들어가는가
- [ ] 빠뜨렸을 때 빌드가 실패하는가 (조용히 넘어가지 않는가)
- [ ] 번들러가 내보내는 모든 확장자가 MIME 테이블에 있는가
- [ ] `index.html`은 `no-store`, 해시 자원은 `immutable`인가
- [ ] 이미지 태그에 커밋 SHA가 들어가 롤백 경로가 남는가

운영에서 만나는 버그의 상당수는 "코드가 틀려서"가 아니라 **"로컬과 운영의 환경 차이를 코드가 모르고 있어서"** 생긴다. 그 차이를 설정 파일에 명시적으로 적어두는 것이, 결국 가장 싼 디버깅이었다.
