---
title: 컨테이너 안에서 nginx와 certbot으로 HTTPS 붙이기
date: 2024-03-06 21:00:00 +09:00
categories: [Infra, Nginx]
tags: [nginx, certbot, tls, docker, aws]
description: 팀 프로젝트 백엔드에 HTTPS를 붙이면서 nginx와 certbot을 한 컨테이너에 넣었다. 그때 쓴 entrypoint 구조와, 지금 다시 보면 문제가 되는 지점들.
---

팀 프로젝트 백엔드에 HTTPS를 붙여야 했다. 프론트는 호스팅 플랫폼에 올려서 HTTPS가 기본으로 적용돼 있었는데, **백엔드가 평문이라 브라우저가 mixed content로 요청을 막았다.**

AWS EC2 위에 Docker로 돌리고 있었고, nginx와 certbot을 한 컨테이너에 넣는 방식으로 풀었다. 이 글은 그 구성과, 지금 와서 보이는 문제들에 대한 기록이다.

## 구성

nginx와 certbot을 같은 이미지에 넣었다.

```dockerfile
FROM nginx:latest

# nginx 와 certbot 설치 (+ 인증서 갱신용 cron)
RUN apt-get update && apt-get install -y certbot python3-certbot-nginx cron

COPY nginx.conf /etc/nginx/nginx.conf

# SSL 인증서 갱신 스크립트
COPY renew_ssl_cert.sh /renew_ssl_cert.sh
RUN chmod +x /renew_ssl_cert.sh

# cron 작업 추가
RUN echo "0 0 1 * * root /renew_ssl_cert.sh" >> /etc/crontab

EXPOSE 80
EXPOSE 443

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

CMD ["/entrypoint.sh"]
```

진입점은 세 줄이었다.

```bash
#!/bin/bash

# Start Nginx
nginx

# certbot 으로 ssl 인증서 발급 (초기)
certbot --nginx -n -d $CERTBOT_DOMAINS --agree-tos --email $CERTBOT_EMAIL --redirect

# Keep container running
tail -f /dev/null
```

## 왜 이 순서인가

이 세 줄에 **닭과 달걀 문제**가 들어 있다.

Let's Encrypt의 HTTP-01 챌린지는 인증 기관이 `http://도메인/.well-known/acme-challenge/<토큰>`에 **직접 접속해서** 파일을 읽는 방식이다. 즉 **인증서를 받으려면 웹서버가 이미 떠 있어야 한다.** 그런데 HTTPS 설정이 들어간 nginx는 **인증서 파일이 없으면 시작하지 못한다.**

- 인증서가 있어야 nginx가 뜬다
- nginx가 떠 있어야 인증서를 받는다

위 순서가 이 고리를 끊는다.

1. `nginx` — 아직 80만 듣는 설정으로 띄운다. 인증서가 필요 없으니 뜬다
2. `certbot --nginx` — 떠 있는 nginx로 챌린지를 통과하고 인증서를 받는다
3. `--nginx` 플러그인이 **설정 파일을 직접 고친다.** 443 server 블록과 `ssl_certificate` 경로를 써넣고 nginx를 reload한다
4. `--redirect`는 80 → 443 리다이렉트까지 추가해준다
5. `tail -f /dev/null` — 컨테이너를 살려둔다

`-n`(`--non-interactive`)과 `--agree-tos`, `--email`은 대화형 프롬프트 없이 자동 실행되게 하는 옵션이다. 컨테이너 진입점에서는 필수다.

`--nginx` 플러그인이 설정을 자동으로 고쳐준다는 게 당시엔 편했다. 인증서 경로를 외울 필요도, 443 블록을 직접 쓸 필요도 없었다.

## nginx 설정

```nginx
events {
    worker_connections  1024;
}

http {
    server {
        listen 80;
        server_name api.example.com;

        location / {
            proxy_pass http://10.0.0.10:3000;
        }

        location /socket.io/ {
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $host;
            proxy_pass http://10.0.0.10:3000;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }
    }
}
```

`location /socket.io/`가 따로 있는 이유가 있다. 채팅 기능 때문에 WebSocket을 쓰는데, **일반 프록시 설정으로는 WebSocket이 연결되지 않는다.**

WebSocket은 HTTP 요청으로 시작해서 `101 Switching Protocols`로 **프로토콜을 바꾸는** 방식이다. 그 협상에 세 가지가 필요하다.

```nginx
proxy_http_version 1.1;                        # HTTP/1.0 에는 업그레이드 개념이 없다
proxy_set_header Upgrade $http_upgrade;        # 클라이언트의 Upgrade 헤더를 넘긴다
proxy_set_header Connection "upgrade";         # 커넥션을 업그레이드로 표시한다
```

nginx는 기본적으로 업스트림에 HTTP/1.0으로 붙고 **hop-by-hop 헤더인 `Upgrade`와 `Connection`을 전달하지 않는다.** 그래서 명시적으로 다시 써줘야 한다. 이게 빠지면 폴링은 되는데 WebSocket 업그레이드만 실패해서, **"채팅이 되긴 하는데 느리다"** 같은 애매한 증상이 난다.

## 그 과정에서 겪은 것: 인스턴스를 재시작했더니 끊겼다

`proxy_pass`에 IP를 직접 써뒀다. EC2를 재시작하자 **IP가 바뀌어서** 프록시가 전부 끊겼다.

AWS EC2의 퍼블릭 IP는 **중지했다가 다시 시작하면 바뀐다.** 탄력적 IP(Elastic IP)를 할당해야 고정된다. 그래서 탄력적 IP를 붙였다.

당시엔 "IP를 고정하면 해결"로 끝냈는데, 지금 보면 **문제는 IP가 바뀐 게 아니라 주소를 설정 파일에 박아둔 것**이었다. 고정 IP는 증상을 없앴지 원인을 없애지 않았다. 더 나은 방법이 몇 가지 있다.

- 같은 Docker 네트워크에 두고 **서비스 이름으로 접근**한다 (`proxy_pass http://backend:3000`)
- 그게 안 되면 **DNS 이름**을 쓰고, nginx가 런타임에 해석하도록 `resolver`와 변수를 쓴다

지금 같으면 첫 번째로 갔을 것 같다. nginx 컨테이너와 백엔드 컨테이너가 같은 호스트에 있었으니, 굳이 IP로 나갔다 들어올 이유가 없었다.

## 지금 보면 문제인 것들

이 구성은 동작했다. HTTPS가 붙었고 서비스가 돌았다. 그런데 지금 다시 보면 짚이는 게 몇 개 있다. 당시에 몰랐던 것들이라 적어둔다.

### ① 인증서를 저장할 볼륨이 없다

compose에 이렇게 올려뒀다.

```yaml
  api-nginx-certbot:
    image: myaccount/api-back-nginx-certbot
    ports:
      - '80:80'
      - '443:443'
    env_file:
      - .env.nginx-certbot
```

**볼륨이 없다.** 인증서는 컨테이너 안 `/etc/letsencrypt`에 생기는데, 컨테이너를 재생성하면 그 파일시스템이 통째로 사라진다. 그래서 컨테이너를 새로 만들 때마다 `entrypoint.sh`가 **인증서를 처음부터 다시 발급**받는다.

이게 왜 위험하냐면, **Let's Encrypt에 발급 한도가 있다.** 같은 도메인 조합에 대해 주당 5회. 배포하면서 컨테이너를 몇 번 갈아끼우면 그 주에 더 못 받는다. 인증서가 만료되는 시점에 이걸 만나면 손쓸 방법이 없다.

고치려면 볼륨을 붙이면 된다.

```yaml
    volumes:
      - letsencrypt:/etc/letsencrypt
      - certbot-www:/var/www/certbot

volumes:
  letsencrypt:
  certbot-www:
```

이러면 두 번째 기동부터는 certbot이 **이미 유효한 인증서가 있다고 보고 발급을 건너뛴다.**

### ② cron을 등록했는데 cron 데몬을 안 띄웠다

자동 갱신을 넣는다고 이렇게 했다.

```dockerfile
RUN echo "0 0 1 * * root /renew_ssl_cert.sh" >> /etc/crontab
```

```bash
#!/bin/bash
certbot renew --quiet --nginx
```

그런데 `entrypoint.sh`에는 **cron 데몬을 시작하는 줄이 없다.**

```bash
nginx
certbot --nginx -n -d ... --redirect
tail -f /dev/null
```

컨테이너는 호스트의 init 시스템을 쓰지 않는다. **`/etc/crontab`에 적어둬도 `cron`을 실행하지 않으면 아무 일도 일어나지 않는다.** 등록만 하고 동작은 안 하는 상태였다.

실제로 이 저장소에서 SSL 자동 갱신 이슈는 **끝까지 닫히지 않았다.** 설정은 해뒀는데 돌지 않았으니 당연한 결과다.

고치려면 데몬을 띄워야 한다.

```bash
cron            # 또는 crond (alpine 계열)
nginx
certbot --nginx -n -d "$CERTBOT_DOMAINS" --agree-tos --email "$CERTBOT_EMAIL" --redirect
tail -f /dev/null
```

더 나은 방법은 **컨테이너 안에서 cron을 돌리지 않는 것**이다. 컨테이너는 프로세스 하나를 돌리는 단위로 보는 게 맞고, 스케줄링은 바깥(호스트의 cron이나 systemd timer, 혹은 오케스트레이터의 CronJob)에 두는 쪽이 낫다.

```bash
# 호스트 crontab
0 3 * * 1 docker exec api-nginx-certbot certbot renew --quiet --nginx
```

이러면 **갱신이 돌았는지 호스트 로그에서 확인**할 수 있다. 컨테이너 안 cron은 로그가 어디로 가는지도 불분명하다.

### ③ `tail -f /dev/null`이 PID 1이다

```bash
nginx                    # 백그라운드로 떠서 자식 프로세스가 된다
tail -f /dev/null        # 이게 PID 1
```

문제가 둘이다.

**nginx가 죽어도 컨테이너는 살아 있다.** PID 1인 `tail`은 멀쩡하니 Docker가 보기엔 정상이다. `restart: always`를 걸어둬도 재시작되지 않는다. 사이트는 내려가 있는데 `docker ps`는 `Up`이다.

**종료 신호가 nginx에 전달되지 않는다.** Docker가 `SIGTERM`을 보내면 `tail`이 받고, nginx는 모른 채로 10초 뒤 `SIGKILL`로 강제 종료된다. 처리 중이던 요청이 끊긴다.

제대로 하는 방법은 **nginx를 포그라운드로 PID 1에 두는 것**이다.

```bash
#!/bin/bash
set -e

# 인증서가 없을 때만 발급 (임시로 nginx 를 띄워 챌린지를 받는다)
if [ ! -d "/etc/letsencrypt/live/$CERTBOT_DOMAIN" ]; then
  nginx
  certbot --nginx -n -d "$CERTBOT_DOMAINS" --agree-tos --email "$CERTBOT_EMAIL" --redirect
  nginx -s stop
  sleep 2
fi

# nginx 를 PID 1 로 띄운다
exec nginx -g 'daemon off;'
```

`exec`로 셸을 nginx로 **대체**하면 nginx가 PID 1이 된다. 신호를 직접 받고, 죽으면 컨테이너도 같이 죽어서 재시작 정책이 동작한다.

### ④ 발급과 서빙이 한 컨테이너에 있다

가장 구조적인 문제다. certbot은 **90일에 한 번 잠깐 도는 작업**이고 nginx는 **항상 떠 있어야 하는 프로세스**다. 둘의 수명이 전혀 다른데 한 컨테이너에 있다.

흔히 쓰는 구성은 둘을 나누고 볼륨으로 인증서를 공유하는 것이다.

```yaml
services:
  nginx:
    image: nginx:alpine
    ports: ['80:80', '443:443']
    volumes:
      - letsencrypt:/etc/letsencrypt:ro      # 읽기 전용
      - certbot-www:/var/www/certbot:ro

  certbot:
    image: certbot/certbot
    volumes:
      - letsencrypt:/etc/letsencrypt
      - certbot-www:/var/www/certbot
    entrypoint: >
      sh -c "trap exit TERM;
             while :; do certbot renew --webroot -w /var/www/certbot --quiet;
             sleep 12h & wait $${!}; done"
```

여기서 `--nginx` 대신 `--webroot`를 쓰는 게 핵심이다. certbot이 nginx 설정을 고치는 대신 **챌린지 파일만 공유 볼륨에 쓰고**, nginx가 그 경로를 서빙한다. 그러면 certbot 컨테이너에 nginx가 없어도 되고, nginx 설정을 우리가 직접 통제할 수 있다.

```nginx
location /.well-known/acme-challenge/ {
    root /var/www/certbot;
}
```

## 정리

당시 이 구성으로 HTTPS는 붙었고 서비스는 돌았다. 돌아보면 배운 게 이렇다.

- **HTTP-01 챌린지에는 닭-달걀 문제가 있다.** 웹서버를 먼저 띄우고 인증서를 받는 순서가 필요하다
- **WebSocket 프록시는 일반 프록시와 다르다.** `proxy_http_version 1.1` + `Upgrade`/`Connection` 헤더가 필수
- **컨테이너에 저장되는 것은 볼륨이 없으면 사라진다.** 특히 발급 한도가 있는 인증서는 반드시 볼륨에
- **컨테이너 안에 cron을 등록해도 데몬을 띄우지 않으면 돌지 않는다.** 스케줄은 바깥에 두는 쪽이 낫다
- **PID 1이 무엇인지가 중요하다.** `tail -f /dev/null`로 컨테이너를 살려두면 신호 전달과 헬스 판단이 전부 깨진다
- **수명이 다른 프로세스는 컨테이너를 나눈다.** 항상 도는 것과 가끔 도는 것

마지막으로 제일 크게 남은 생각. **"설정했다"와 "동작한다"는 다르다.** cron 등록 줄을 Dockerfile에 써넣은 순간 자동 갱신이 된다고 믿었는데, 확인할 방법을 안 만들어둔 게 진짜 문제였다. 90일 뒤에나 드러나는 종류의 설정일수록, **지금 돌려보고 결과를 눈으로 확인하는 절차**가 같이 있어야 한다.
