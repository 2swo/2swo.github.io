---
title: 주석으로 dev와 prod를 전환하던 시절
date: 2024-03-19 21:30:00 +09:00
categories: [Infra, Deploy]
tags: [docker, docker-compose, deploy, ci-cd, aws]
description: 같은 설정 파일에서 운영용 줄을 살리고 개발용 줄을 주석 처리하며 환경을 바꿨다. 개발 서버에 별도 도메인을 붙이면서 그 방식이 왜 한계에 부딪혔는지, 환경을 어떻게 나눠야 했는지.
---

프론트가 개발 서버를 따로 띄우면서 **백엔드 개발 서버에도 도메인과 HTTPS가 필요해졌다.** 프론트는 호스팅 플랫폼에서 HTTPS가 기본인데 백엔드 개발 서버가 평문이라, 브라우저가 요청을 막았기 때문이다.

그래서 개발용 서브도메인을 붙이는 작업을 했고, 그 과정에서 **그때까지 쓰던 환경 전환 방식이 한계에 부딪혔다.** 이 글은 그 기록이다.

## 그때 쓰던 방식

환경을 **주석으로 전환**하고 있었다.

nginx 설정이 이랬다.

```nginx
server {
    listen 80;
    server_name api.example.com;        # 배포 백서버
    # server_name dev.example.com;      # 개발 백서버

    location / {
        proxy_pass http://10.0.0.10:3000;     # 배포 백서버 IP
        # proxy_pass http://10.0.0.20:3000;   # 개발 백서버 IP
    }
}
```

compose도 마찬가지였다.

```yaml
services:
  main:
    image: myaccount/backend
    ports: ['3000:3000']
    env_file:
      - .env.development
      # - .env.production (배포 EC2 에서의 설정입니다)
    restart: always

  api-nginx-certbot:
    image: myaccount/api-back-nginx-certbot
    ports: ['80:80', '443:443']
    env_file: ['.env.nginx-certbot']

  # dev-nginx-certbot:            # dev 서버 nginx
  #   image: myaccount/dev-back-nginx-certbot
  #   ports: ['80:80', '443:443']
  #   env_file: ['.env.nginx-certbot']
```

개발 서버에 배포할 땐 주석을 반대로 바꿔서 이미지를 빌드했다. 서비스 하나가 통째로 주석 처리돼 있기도 했다.

**왜 이렇게 됐나**를 생각해보면 이유는 분명하다. 처음엔 서버가 하나였다. 운영 서버만 있었고, 거기에 맞춰 설정을 썼다. 개발 서버가 생기면서 "같은 파일에서 바꿔 쓰면 되겠지"로 시작했고, 그게 쌓였다.

## 무엇이 문제였나

### ① 주석을 바꾸는 것도 커밋이다

환경을 바꾸려면 **파일을 수정해야** 한다. 즉 git에 변경이 남는다.

- 개발 서버에 배포하려고 주석을 바꾼 커밋이 이력에 들어간다
- 그 상태로 운영에 배포하면 개발 설정이 나간다
- 되돌리려면 또 커밋

실제로 커밋 로그에 `주석처리`라는 메시지가 있다. 그게 설정 변경 작업이었다는 게 기억에 남지도 않는다.

더 나쁜 건 **코드 리뷰에서 이 변경이 의미를 갖지 않는다**는 것이다. 주석 한 줄이 바뀐 diff를 보고 "이게 운영에 나가도 되는 상태인가"를 판단할 수 있는 사람은 그 작업을 한 본인뿐이다.

### ② 어느 쪽이 활성인지 파일을 열어야 안다

운영 서버에 접속해서 "지금 어느 설정이 적용돼 있지?"를 확인하려면 파일을 열어 주석 상태를 봐야 한다. **상태가 코드 안에 숨어 있다.**

이게 사고로 이어지는 경로가 있다. 주석을 반대로 바꾼 걸 깜빡하고 이미지를 빌드해서 푸시하면, **운영 컨테이너가 개발 DB를 바라보게 된다.** `.env.development`와 `.env.production`이 주석으로 전환되고 있었으니 실제로 가능한 시나리오였다.

### ③ 같은 이름의 이미지가 내용이 다르다

주석 상태에 따라 **같은 태그의 이미지가 다른 설정을 품는다.** `myaccount/api-back-nginx-certbot:latest`가 어제 빌드한 것과 오늘 빌드한 것이 다를 수 있다. 어느 쪽인지는 빌드한 사람만 안다.

CI가 `latest`만 푸시하고 있었으니 **롤백할 과거도 없었다.**

```yaml
- name: Build and package
  run: |
    npm install
    npm run build
    docker build --platform linux/amd64 -t ${{ secrets.DOCKER_IMAGE_NAME }}:latest .

- name: Push Docker image
  run: docker push ${{ secrets.DOCKER_IMAGE_NAME }}:latest
```

### ④ EC2 IP를 박아뒀다

`proxy_pass`에 사설/공인 IP를 직접 썼다. 인스턴스를 재시작하면 **퍼블릭 IP가 바뀌어서** 프록시가 끊긴다. 실제로 그걸 겪고 탄력적 IP를 할당했다.

고정 IP로 증상은 사라졌지만, **주소를 설정 파일에 박았다는 사실**은 그대로였다. 서버가 늘어날 때마다 주석 줄이 하나씩 늘어나는 구조.

## 그래서 어떻게 바꿨나

개발 서버 서브도메인 작업을 하면서 몇 가지를 정리했다.

**① 이미지를 분리했다.** `api-back-nginx-certbot`과 `dev-back-nginx-certbot`을 별도 이미지로 빌드했다. 주석으로 전환하는 대신 **환경마다 다른 이미지**를 쓴다.

**② CI에서 브랜치별로 배포 대상을 나눴다.**

```yaml
  deploy-develop:
    if: github.ref == 'refs/heads/develop'
    needs: build
    runs-on: [self-hosted, development]      # 개발 서버의 self-hosted 러너

  deploy-main:
    if: github.ref == 'refs/heads/main'
    needs: build
    runs-on: self-hosted                      # 운영 서버의 러너
```

**브랜치가 곧 환경**이 된다. `develop`에 머지하면 개발 서버로, `main`에 머지하면 운영 서버로 간다. 사람이 주석을 바꿀 일이 없다.

self-hosted 러너를 쓴 건 **EC2가 공인 IP로 SSH를 열어두지 않아도 되기** 때문이다. 러너가 서버 안에서 GitHub로 나가는 방향으로 붙으니 인바운드를 열 필요가 없고, 배포용 SSH 키를 CI에 보관하지 않아도 된다.

**③ 로컬·개발·운영의 docker 설정을 맞췄다.** compose 파일과 환경변수 처리를 세 환경에서 같은 모양으로 정리하고, 주석으로 "이건 배포 EC2 설정입니다" 같은 안내를 달았다.

이 세 번째가 **절반만 맞는 해법**이었다. 주석을 설명으로 쓰는 것과 스위치로 쓰는 것은 다른데, 당시엔 둘이 섞여 있었다. 지금 보면 환경별 파일을 완전히 나누는 쪽으로 더 갔어야 했다.

## 지금이라면 어떻게 할까

핵심 원칙은 하나다.

> **환경 차이를 "코드를 고쳐서" 표현하지 않는다.**

구체적으로는 이렇게 할 것 같다.

### 설정 파일을 환경별로 분리한다

```
deploy/
  docker-compose.base.yml       # 공통
  docker-compose.dev.yml        # 개발 전용 (override)
  docker-compose.prod.yml       # 운영 전용 (override)
```

```bash
docker compose -f deploy/docker-compose.base.yml -f deploy/docker-compose.dev.yml up -d
```

주석을 바꾸는 대신 **어느 파일을 쓸지 고른다.** 명령에 드러나니 숨지 않는다.

### 이미지는 환경 중립으로 만들고, 차이는 주입한다

이게 제일 중요하다. 같은 이미지가 어느 환경에서나 돌고, 환경 차이는 **빌드 인자나 환경변수로 들어온다.**

```nginx
# 템플릿에 자리표시자를 두고
location / {
    proxy_pass __BACKEND_UPSTREAM__;
}
```

```dockerfile
ARG BACKEND_UPSTREAM
RUN sed -e "s|__BACKEND_UPSTREAM__|${BACKEND_UPSTREAM}|g" /tmp/default.conf \
      > /etc/nginx/conf.d/default.conf \
    && nginx -t
```

```bash
docker build --build-arg BACKEND_UPSTREAM="http://backend:3000" -t myapp:dev .
```

마지막의 `nginx -t`가 작은 안전장치다. 인자를 **빠뜨리면 치환 결과가 비어서 문법 오류**가 나고, 빌드가 거기서 멈춘다. 설정 실수가 배포 후 502가 아니라 **CI 빨간불로** 드러난다.

### 주소는 서비스 이름으로

```nginx
proxy_pass http://backend:3000;     # 같은 네트워크의 컨테이너
```

IP도, 탄력적 IP도 필요 없다. 컨테이너가 재생성되며 IP가 바뀌어도 이름은 그대로다.

주의할 점이 하나 있다. nginx는 `proxy_pass`에 리터럴 호스트명을 쓰면 **시작할 때 한 번만 DNS를 해석하고 그 결과를 계속 쓴다.** 백엔드 컨테이너를 재생성하면 IP가 바뀌는데 nginx는 옛 IP로 계속 보내서 502가 난다. 변수와 `resolver`를 쓰면 해석을 요청 시점으로 미룰 수 있다.

```nginx
resolver 127.0.0.11 valid=30s ipv6=off;    # Docker 내장 DNS
set $upstream http://backend:3000;
proxy_pass $upstream;
```

### 이미지 태그에 커밋 SHA를 넣는다

```yaml
tags: |
  ${{ secrets.DOCKER_IMAGE_NAME }}:latest
  ${{ secrets.DOCKER_IMAGE_NAME }}:${{ github.sha }}
```

`latest`만 있으면 "어제 걸로 되돌려주세요"에 답할 수 없다. SHA 태그가 남아 있으면 **롤백은 그 태그로 다시 올리는 것**이 전부다.

## 정리

- **환경을 주석으로 전환하면 상태가 코드 안에 숨는다.** 어느 쪽이 활성인지 파일을 열어야 알고, 바꾸는 것 자체가 커밋이 된다
- **같은 태그의 이미지가 다른 내용을 품게 된다.** 빌드한 사람만 아는 상태가 생긴다
- **IP를 설정에 박으면 고정 IP를 붙여도 원인은 남는다.** 서비스 이름이나 DNS로 가는 쪽이 맞다
- **브랜치를 환경에 매핑하면** 사람이 설정을 바꿀 일이 없어진다
- **환경 차이는 이미지 바깥(빌드 인자·환경변수·override 파일)에 둔다.** 이미지는 어느 환경에서나 같아야 한다
- 잘못된 설정은 **배포 후가 아니라 빌드 때 실패**하는 쪽이 싸다

돌아보면 "주석으로 전환"은 서버가 하나일 때 생긴 습관이 둘이 되면서 그대로 남은 것이었다. **환경이 하나에서 둘이 되는 순간이 설정 구조를 다시 볼 시점**인데, 그때는 "하나 더 추가하면 되겠지"로 넘어갔다. 셋이 됐을 때 비로소 한계가 보였고, 그때는 고칠 데가 훨씬 많아져 있었다.
