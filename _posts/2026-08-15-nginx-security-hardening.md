---
title: 운영 Nginx 보안 설정 — 스캐너를 백엔드까지 보내지 않기
date: 2026-08-15 21:30:00 +09:00
categories: [Infra, Nginx]
tags: [nginx, security, tls, deploy]
description: SPA fallback 때문에 스캐너가 전부 200을 받아가던 문제에서 출발해, 경로 단위 차단·비표준 메서드·TLS·관리 엔드포인트 격리까지 운영 Nginx에 올린 보안 레이어와 그 한계를 정리했다.
---

[SPA 배포 설정 글](/posts/spa-nginx-docker-deploy/)에도 IP·User-Agent 차단과 레이트 리밋을 짧게 적어 뒀다. 이 글은 거기에 얹은 **경로 단위 차단과 TLS 설정**, 그리고 각각이 실제로 어디까지 막아주는지에 대한 이야기다.

출발점은 액세스 로그를 들여다보다 발견한 것이었다.

## 문제: SPA fallback이 스캐너에게 200을 준다

SPA를 서빙하면 보통 이 설정이 들어간다.

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

클라이언트 라우팅 경로에서 새로고침해도 404가 안 뜨게 하는 처리다. 그런데 이건 **존재하지 않는 모든 경로에 index.html을 200으로 돌려준다**는 뜻이기도 하다.

로그에 이런 게 잔뜩 쌓여 있었다.

```
GET /.env                          200
GET /production/.env               200
GET /wp-login.php                  200
GET /phpmyadmin/                   200
GET /service-account.json          200
GET /info.php.bak                  200
```

전부 자동 스캐너다. 그리고 전부 **200을 받아갔다.** 내용은 그냥 SPA의 HTML이라 비밀이 새진 않았지만, 스캐너 입장에서는 이게 중요한 신호다.

404를 받으면 "없는 서버"로 분류하고 넘어간다. 200을 받으면 **"뭔가 응답하는 서버"로 기록되고 더 집요한 스캔 대상이 된다.** 실제로 같은 IP 대역에서 들어오는 요청 수가 시간이 갈수록 늘고 있었다.

여기에 두 번째 문제가 붙는다. `/api/` 하위로 들어오는 프로브는 SPA가 아니라 **백엔드까지 전달된다.** 애플리케이션이 매 요청마다 라우팅을 시도하고, 로깅 AOP가 돌고, 예외를 만들어 핸들러까지 간다. 공격이 성공하지 않아도 **자원은 이미 쓴다.**

그래서 방향을 이렇게 잡았다.

> **쓸모없는 요청일수록 가능한 한 앞에서, 가능한 한 싸게 끊는다.**

## 1. 스캐너 경로를 Nginx에서 끊는다

```nginx
# 취약점 스캔 / 웹쉘 / 레거시 CMS 프로브
location ~* ^/(\.env|\.git|wp-admin|wp-login\.php|phpmyadmin|pma|administrator|xmlrpc\.php) {
    access_log off;
    return 403;
}

# 경로 어디서든 .env  (예: /production/.env, /config/app/.env)
location ~* (?:^|/)\.env(?:$|[/?]) {
    access_log off;
    return 403;
}

# phpinfo·백업본 (phpinfo.php.bak, info.php.old 등)
location ~* phpinfo {
    access_log off;
    return 403;
}
location ~* /info\.php {
    access_log off;
    return 403;
}

# 실행 스크립트 확장자 — 이 서버에는 애초에 없다
location ~* \.(php|asp|aspx|jsp|cgi)$ {
    access_log off;
    return 403;
}
```

몇 가지 선택에 이유가 있다.

**`.env`를 두 번 막는 이유.** 첫 블록은 루트의 `/.env`만 잡는다. 그런데 스캐너는 `/production/.env`, `/uat/.env`, `/config/app/.env`처럼 **하위 경로를 전부 훑는다.** 그래서 "경로 어디서든 `.env`로 끝나는 세그먼트"를 따로 잡았다. `(?:^|/)`로 세그먼트 시작을 고정하고 `(?:$|[/?])`로 끝을 고정해서, `/myenvfile` 같은 멀쩡한 경로가 걸리지 않게 했다.

**`access_log off`.** 하루에 수천 건씩 들어오는 요청이라 로그에 남겨도 읽을 게 없고 디스크만 먹는다. 진짜 문제를 찾을 때 로그가 이걸로 가득 차 있으면 오히려 방해가 된다. 다만 **차단 추이를 보려면 별도 로그 파일로 분리**하는 쪽이 낫다. 지금은 끄고 있는데, 공격 패턴 변화를 못 본다는 대가가 있다.

**403 vs 404.** 대부분 403으로 돌려주는데, 자격증명 파일류만 404로 했다.

```nginx
# 시크릿·자격증명 JSON 스캔
location ~* ^/(secrets?|key|account|config|firebase(-adminsdk)?|gcp-credentials|service-account|google-credentials)\.json$ {
    access_log off;
    return 404;
}
```

이유는 정보 노출 차이다. 403은 "있지만 못 준다"로 읽힐 수 있고, 404는 "없다"다. 자격증명 파일에 대해서는 **존재 여부 자체를 흘리지 않는 쪽**이 낫다고 봤다.

솔직히 말하면 이건 보안상 큰 차이는 아니다. 경로 패턴 하나로 403/404를 고정했으니 실제로 그 파일이 있든 없든 같은 응답이라, 공격자가 얻는 정보는 어차피 없다. 그래도 응답 코드가 의미와 맞는 편이 로그를 읽을 때 낫다.

## 2. 소스맵과 빌드 산출물

```nginx
location ~* \.map$ {
    access_log off;
    return 404;
}
location ^~ /.vite/ {
    access_log off;
    return 404;
}
```

이건 스캐너 대응이 아니라 **우리가 흘리는 것**을 막는 쪽이다.

소스맵(`.map`)은 번들된 코드를 원본으로 되돌려준다. 프로덕션에 올라가 있으면 브라우저 개발자 도구로 **원본 소스 트리를 그대로 읽을 수 있다.** 변수명, 주석, 폴더 구조, 가끔은 주석에 적어둔 내부 엔드포인트까지.

제일 깔끔한 해결은 빌드에서 소스맵을 안 만드는 것이다(Vite는 `build.sourcemap: false`가 기본). 그래도 서버에서 한 번 더 막아둔 건, 빌드 설정은 누군가 디버깅하려고 켰다가 그대로 커밋할 수 있기 때문이다. **한 겹으로 막은 것과 두 겹으로 막은 것의 차이**는 설정이 실수로 바뀌었을 때 드러난다.

`^~`를 쓴 이유도 있다. `^~`는 **접두어 매칭이 성공하면 정규식 location을 더 보지 않는다.** 확실하게 먼저 끊고 싶은 경로에 쓴다.

## 3. 비표준 메서드

```nginx
if ($request_method ~ ^(PROPFIND|TRACE|TRACK|CONNECT)$) {
    return 405;
}
```

`PROPFIND`는 WebDAV 메서드다. 이 서버는 WebDAV를 안 쓰는데 스캔은 꾸준히 들어온다. `TRACE`/`TRACK`은 Cross-Site Tracing에 쓰일 수 있고, `CONNECT`는 프록시 터널링 시도다.

GET/POST/PUT/DELETE/PATCH/OPTIONS 외에는 쓸 일이 없으니, 허용 목록 방식으로 뒤집는 게 더 안전하긴 하다. 지금은 차단 목록이라 **새로운 메서드가 나오면 통과**한다는 약점이 있다. 다시 짠다면 `limit_except`나 허용 목록으로 갈 것 같다.

## 4. `if`를 쓸 수 있는 곳과 없는 곳

차단 조건들은 스니펫으로 분리해 `server {}` 블록마다 `include`한다.

```nginx
# snippets/security-server.conf
# server {} 안에서만 include (conf.d 에 두면 http {} 로드되어 if 불가)
if ($bad_ip)          { return 403; }
if ($bad_bot)         { return 403; }
if ($ai_bot)          { return 403; }

limit_conn app_conn 40;
include /etc/nginx/snippets/security-headers.conf;
# ... 위의 location 블록들
```

여기서 한 번 데였다. 이 파일을 처음에 `conf.d/`에 뒀는데, **Nginx는 `conf.d/*.conf`를 `http {}` 컨텍스트에서 읽는다.** `if`와 `location`은 `server {}` 안에서만 쓸 수 있어서 설정 로드 자체가 실패했다.

`snippets/`로 옮기고 `server {}` 안에서 `include`하도록 바꿨다. 디렉터리를 나눈 게 취향 문제가 아니라 **로드 컨텍스트가 달라서**라는 걸 그때 알았다.

변수 자체는 반대로 `http {}`에서 정의해야 한다.

```nginx
# conf.d/00-security.conf — http {} 컨텍스트
geo $bad_ip {
    default 0;
    include /etc/nginx/conf.d/bot-ips.list;    # "1.2.3.4 1;" 한 줄씩
}

map $http_user_agent $bad_bot {
    default 0;
    ""      1;
    ~*(?:sqlmap|nikto|zgrab|masscan|nuclei|dirbuster|gobuster|acunetix) 1;
}

limit_req_zone  $binary_remote_addr zone=app_general:10m rate=15r/s;
limit_req_zone  $binary_remote_addr zone=app_api:10m     rate=30r/s;
limit_conn_zone $binary_remote_addr zone=app_conn:10m;
```

파일명을 `00-`으로 시작한 건 **로드 순서** 때문이다. `conf.d` 안의 파일은 이름순으로 읽히는데, 변수가 쓰이는 곳보다 먼저 정의돼야 한다.

`geo`와 `map`으로 뺀 이유는 **차단 목록이 늘어나도 `server` 블록을 안 건드려도 되기** 때문이다. IP를 추가할 땐 `bot-ips.list`에 한 줄 넣고 reload하면 끝이다. 설정 구조를 바꾸지 않고 데이터만 늘릴 수 있는 형태로 만들어 두면, 운영 중에 손대기가 훨씬 편하다.

### `if is evil`에 대해

Nginx 공식 위키에 "If Is Evil"이라는 문서가 있을 만큼 `if`는 평이 나쁘다. 정확히는 **`location` 안의 `if`에서 `return`이나 `rewrite` 외의 지시어를 쓸 때** 예측 못 할 동작이 나온다는 이야기다.

여기서 쓰는 건 `server` 레벨의 `if` + `return`뿐이라 그 함정에는 해당하지 않는다. 그래도 조건이 늘어나면 `map`으로 한 변수에 합쳐서 `if` 하나로 줄이는 편이 낫다. 지금 `if`가 네 개 연속인데, 하나로 합칠 수 있다.

```nginx
# 이렇게 합칠 수 있다
map "$bad_ip$bad_bot$ai_bot" $blocked {
    default 1;
    "000"   0;
}
```

## 5. AI 크롤러 차단 — 그리고 그 한계

내부 업무용 시스템이라 검색 노출도 AI 학습도 필요 없어서 크롤러를 막았다.

```nginx
map $http_user_agent $ai_bot {
    default 0;
    ~*(?:GPTBot|ChatGPT-User|ClaudeBot|anthropic-ai|Google-Extended|
        PerplexityBot|Amazonbot|Applebot-Extended|CCBot|Bytespider|
        Meta-ExternalAgent|cohere-ai|Diffbot|YouBot|Scrapy) 1;
}
```

`robots.txt`가 아니라 403으로 막은 건, `robots.txt`는 **요청이고 강제가 아니기** 때문이다. 지키는 쪽은 지키고 안 지키는 쪽은 안 지킨다.

그런데 솔직히 적어야 할 한계가 있다. **User-Agent는 자기 신고다.** 바꾸면 그만이다. 그래서 이 차단이 실제로 막는 대상은 "규칙을 지키려는 크롤러"에 가깝다. 정말 숨기려는 쪽은 평범한 브라우저 UA를 쓴다.

실제로 로그에서 **같은 IP가 여러 검색봇 UA를 번갈아 쓰는 패턴**을 봤다. UA는 계속 바뀌는데 IP는 같았다.

```nginx
# 동일 IP 가 여러 검색봇 UA 를 바꿔 쓰는 스캐너
map $http_user_agent $fake_search_bot {
    default 0;
    ~*(?:Baiduspider|YandexBot|DeepSeekBot|xAI-SearchBot) 1;
}
```

이 패턴은 UA 차단으로는 끝이 없다. **제대로 하려면 역방향 DNS 검증**을 해야 한다. 진짜 Googlebot은 역조회하면 `googlebot.com`으로 풀리고 다시 정방향 조회하면 같은 IP가 나온다. 사칭하는 쪽은 안 그렇다. 지금은 그 검증까지는 안 넣고 IP 목록에 추가하는 식으로 대응하고 있는데, 이건 **사후 대응이라 항상 한 발 늦는다.**

빈 UA(`""`)를 차단에 넣은 것도 짚어둘 만하다. 정상 브라우저는 UA를 항상 보낸다. 다만 **헬스체크나 모니터링 도구가 UA 없이 찌르는 경우**가 있으니, 켜기 전에 로그를 먼저 확인해야 한다. 실제로 켜고 나서 내부 체크 하나가 403을 먹었다.

> UA 기반 차단은 "소음 줄이기"지 "보안"이 아니다. 효과는 있지만, 이걸로 막았다고 생각하면 안 된다.
{: .prompt-warning }

## 6. 관리 엔드포인트는 내부망 한정

Swagger와 actuator는 운영에서도 켜두면 편하다. 문제는 **API 전체 명세와 내부 상태가 그대로 공개**된다는 것이다.

```nginx
# snippets/internal-only.conf
allow 127.0.0.1;
allow 10.0.0.0/8;
allow 172.16.0.0/12;
allow 192.168.0.0/24;
deny  all;
```

```nginx
location /swagger-ui {
    include /etc/nginx/snippets/internal-only.conf;
    proxy_pass http://app_backend;
    ...
}
location /api-docs  { include /etc/nginx/snippets/internal-only.conf; ... }
location /actuator  { include /etc/nginx/snippets/internal-only.conf; ... }
```

여기 **중요한 함정**이 있다. Nginx의 `allow`/`deny`는 `$remote_addr`, 즉 **직접 접속한 쪽의 IP**로 판단한다. 이 Nginx 앞에 또 다른 프록시나 CDN이 있으면 모든 요청의 `$remote_addr`이 그 프록시 IP가 되어서, **사설 대역 허용이 전부 통과**로 바뀐다.

앞단 프록시가 있다면 `real_ip` 모듈로 실제 클라이언트 IP를 복원해야 한다.

```nginx
set_real_ip_from 10.0.0.0/8;     # 신뢰할 프록시 대역만
real_ip_header   X-Forwarded-For;
real_ip_recursive on;
```

`set_real_ip_from`에 **신뢰할 대역만** 넣는 게 핵심이다. 아무 IP나 신뢰하면 공격자가 `X-Forwarded-For: 127.0.0.1`을 보내서 IP 제한을 우회한다. 이건 실제로 흔한 취약점이다.

가장 확실한 건 **운영에서 Swagger를 아예 끄는 것**이다. 프로파일로 분리해서 개발·스테이징에서만 켜는 쪽이 맞다. 지금은 편의 때문에 켜두고 IP로 막고 있는데, 이게 타협이라는 건 분명하다.

## 7. TLS 설정

```nginx
server {
    listen 443 ssl;
    http2 on;
    server_name example.com www.example.com;

    include /etc/nginx/snippets/security-server.conf;

    ssl_certificate     /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_session_cache   shared:SSL:10m;
    ssl_session_timeout 10m;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    client_max_body_size 50m;
    ...
}
```

**`ssl_protocols TLSv1.2 TLSv1.3`** — TLS 1.0/1.1은 오래전에 폐기됐다. 둘만 남기면 구형 클라이언트가 못 붙는데, 사내 업무용이라 문제되지 않았다. 불특정 다수 대상이라면 접속 로그를 먼저 확인해야 한다.

**`http2 on`** — Nginx 1.25.1부터 바뀐 문법이다. 예전 `listen 443 ssl http2;`는 deprecated 경고가 뜬다. 오래된 블로그 글을 보고 설정하면 여기서 걸린다.

**`ssl_session_cache shared:SSL:10m`** — 세션 재개로 핸드셰이크 왕복을 줄인다. `shared`는 워커 프로세스 간 공유라는 뜻이고, 10MB면 대략 4만 세션쯤 들어간다. 기본값은 세션 캐시가 꺼져 있어서 매 연결마다 전체 핸드셰이크를 한다.

**HSTS** — 브라우저에게 "이 도메인은 앞으로 1년간 HTTPS로만 접속하라"고 알린다. 한번 받으면 사용자가 `http://`를 쳐도 브라우저가 요청을 보내기 전에 HTTPS로 바꾼다. 중간자가 평문 접속으로 끌어내리는 공격(SSL stripping)을 막는다.

HSTS에는 되돌리기 어려운 성질이 있어서 주의가 필요하다.

- **`includeSubDomains`는 모든 서브도메인에 적용된다.** HTTPS가 준비 안 된 서브도메인이 하나라도 있으면 그게 접속 불가가 된다. 붙이기 전에 서브도메인 목록을 확인해야 한다.
- **`max-age`를 바로 1년으로 주지 않는 게 안전하다.** 문제가 생겨도 이미 헤더를 받은 브라우저는 1년간 HTTPS만 쓴다. `max-age=300`으로 시작해 며칠 지켜보고 올리는 쪽이 낫다.
- `preload`는 넣지 않았다. 브라우저에 하드코딩되는 목록이라 빼는 데 몇 달 걸린다.

여기에 응답 보안 헤더를 스니펫으로 붙인다.

```nginx
# snippets/security-headers.conf
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
```

**`always`가 없으면 4xx/5xx 응답에는 헤더가 안 붙는다.** 에러 페이지에서 빠지는 게 더 위험하니 항상 붙인다.

그리고 `add_header`에는 **상속 규칙 함정**이 있다. 하위 블록에서 `add_header`를 하나라도 쓰면 **상위 블록의 `add_header`가 전부 사라진다.** 위의 `.mjs` 캐시 블록처럼 `add_header Cache-Control`을 쓰는 location이 있다면, 그 location에서는 보안 헤더가 통째로 빠진다. 스니펫을 location 안에도 `include`하거나 모듈을 써서 해결해야 하는데, 이건 아직 정리 못 한 숙제다.

CSP(`Content-Security-Policy`)는 넣지 못했다. 제대로 쓰려면 인라인 스크립트와 외부 리소스를 전부 정리해야 하는데, 기존 화면이 많아서 지금 켜면 깨지는 데가 많다. 중요한 헤더인데 **"붙이면 끝"이 아니라 애플리케이션을 먼저 정리해야 하는 항목**이라 미뤄져 있다.

## 8. HTTP는 리다이렉트, 단 내부 접속은 예외

```nginx
# 도메인으로 들어온 평문 → 무조건 HTTPS
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$host$request_uri;
}

# 사무실 LAN 에서 http://192.168.0.5 로 IP 직접 접속용
server {
    listen 80 default_server;
    server_name _;

    include /etc/nginx/snippets/security-server.conf;
    ...
}
```

`server` 블록을 둘로 나눈 이유가 있다. 80을 전부 HTTPS로 넘기면 **내부에서 IP로 직접 접속할 때 깨진다.** 인증서는 도메인에 발급된 거라 `https://192.168.0.5`는 인증서 불일치 경고가 뜬다.

그래서 **도메인으로 들어온 요청만** 리다이렉트하고, IP 직접 접속(`default_server`)은 평문으로 받는다. 내부망에서 장애 확인용으로 붙을 때 쓴다.

이게 타협이라는 건 분명하다. 평문 경로가 하나 남는다. 사설 IP라 외부에서는 라우팅되지 않고, 공유기에서 80을 포워딩하지도 않지만, **"완전히 닫혔다"가 아니라 "현재 구성에서 닿을 수 없다"**는 상태다. 내부망에 들어온 공격자에게는 열려 있다.

긴 응답이 필요한 API에는 타임아웃 스니펫을 따로 뒀다.

```nginx
# snippets/proxy-api-timeout.conf
# 리포트 생성 등 장시간 API 응답용 (기본 60s → 504 방지)
proxy_connect_timeout 60s;
proxy_send_timeout    300s;
proxy_read_timeout    300s;
```

보안 설정은 아니지만, **스니펫으로 쪼개 필요한 location에만 붙이는 구조**는 같다. 전역으로 타임아웃을 300초로 늘리면 느린 연결을 붙잡아두는 공격에 취약해진다. 긴 타임아웃이 필요한 경로에만 준다.

## 정리

구조를 요약하면 이렇다.

```
conf.d/00-security.conf     (http {})    geo·map 변수, limit_req_zone 정의
conf.d/default.conf         (http {})    upstream, server 블록
snippets/security-server.conf (server {}) 차단 if, limit_conn, 스캐너 location
snippets/security-headers.conf           응답 보안 헤더
snippets/internal-only.conf              사설 대역 allow / deny all
snippets/proxy-api-timeout.conf          장시간 API 타임아웃
```

얻은 것과 남은 것을 솔직히 나누면.

**효과가 분명했던 것**

- 스캐너 경로를 Nginx에서 끊으면서 **백엔드 로그가 조용해졌다.** 쓸데없는 예외 처리와 로깅이 사라졌다
- `access_log off`로 액세스 로그가 읽을 만해졌다. 진짜 문제를 찾기 쉬워졌다
- TLS·HSTS·보안 헤더는 비용 대비 효과가 가장 좋다. 설정 몇 줄이고 깨지는 게 없다

**한계가 분명한 것**

- **UA 기반 차단은 우회 가능하다.** 소음은 줄지만 보안은 아니다
- **IP 차단은 사후 대응이다.** 항상 한 발 늦고, 목록이 계속 늘어난다
- **메서드 차단이 허용 목록이 아니라 차단 목록이다.** 새 메서드는 통과한다
- CSP가 없고, `add_header` 상속 문제가 남아 있고, Swagger는 IP로만 막고 있다

제일 크게 남은 생각은 이거다. **보안 설정은 "했다/안 했다"가 아니라 "어디까지 막았는지"로 적어야 한다.** 설정을 넣어두고 막았다고 생각하는 게 가장 위험하다. 특히 UA 차단처럼 **우회가 쉬운데 로그에서는 잘 동작하는 것처럼 보이는** 항목이 그렇다. 403이 쌓이는 걸 보면 뭔가 막고 있는 기분이 드는데, 정작 진짜 공격자는 그 로그에 안 찍힌다.

체크리스트로 남긴다.

- [ ] SPA fallback이 스캐너에게 200을 주고 있지 않은가
- [ ] `/api` 하위 프로브가 백엔드까지 가고 있지 않은가
- [ ] 소스맵이 프로덕션에 올라가 있지 않은가
- [ ] 관리 엔드포인트(Swagger·actuator)가 외부에서 열려 있지 않은가
- [ ] 앞단 프록시가 있다면 `real_ip`로 실제 IP를 복원하는가 (안 하면 IP 제한이 무의미)
- [ ] `set_real_ip_from`에 신뢰할 대역만 들어 있는가
- [ ] 보안 헤더에 `always`가 붙어 있는가
- [ ] `add_header`를 쓰는 하위 location에서 보안 헤더가 빠지지 않았는가
- [ ] HSTS `includeSubDomains` 전에 서브도메인을 전부 확인했는가
- [ ] `conf.d`와 `snippets`의 로드 컨텍스트를 구분했는가
