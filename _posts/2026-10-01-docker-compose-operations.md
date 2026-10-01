---
title: Docker Compose로 운영하며 바꾼 것 6가지
date: 2026-10-01 21:30:00 +09:00
categories: [Infra, Docker]
tags: [docker, docker-compose, nginx, deploy, ci-cd]
description: 처음 올린 compose 파일과 지금 쓰는 compose 파일을 나란히 놓고, 그 사이에 무엇이 왜 바뀌었는지 정리했다. 호스트 포트 제거, 로그 로테이션, profiles로 상태 보존 서비스 분리 등.
---

단일 서버에 Docker Compose로 백엔드·프론트·Nginx를 띄워 운영하고 있다. 처음 올린 compose 파일과 지금 쓰는 파일을 나란히 놓고 보니 꽤 많이 달라져 있어서, **무엇이 왜 바뀌었는지** 정리해 뒀다.

전부 "운영하다 한 번씩 데여서" 바뀐 것들이다.

## 처음 모습

```yaml
services:
  backend:
    image: myorg/backend-app:latest
    container_name: backend
    restart: always
    ports:
      - "8080:8080"
    env_file:
      - .env

  frontend:
    image: myorg/frontend-app:latest
    container_name: frontend
    restart: always
    ports:
      - "80:80"
    depends_on:
      - backend
```

이 상태로도 돌아가긴 한다. 문제는 하나씩 드러났다.

## 1. 모든 서비스가 호스트 포트를 잡고 있었다

`ports: "8080:8080"`은 **호스트의 8080을 외부에 연다.** 방화벽으로 막지 않으면 백엔드 API가 Nginx를 거치지 않고 직접 노출된다. 레이트 리밋도, 보안 헤더도, 봇 차단도 전부 Nginx에 걸어뒀는데 그걸 전부 우회하는 뒷문이 열려 있는 셈이다.

`expose`로 바꿨다.

```yaml
services:
  backend:
    expose:
      - "8080"        # 같은 네트워크의 컨테이너만 접근
    networks: [app-net]

  frontend:
    expose:
      - "80"
    networks: [app-net]

  nginx:
    image: nginx:1.27-alpine
    ports:
      - "443:443"     # 외부로 열리는 유일한 포트
    volumes:
      - ./deploy/nginx/conf.d:/etc/nginx/conf.d:ro
      - ./deploy/nginx/snippets:/etc/nginx/snippets:ro
      - ./deploy/nginx/certs:/etc/nginx/certs:ro
    networks: [app-net]

networks:
  app-net:
    driver: bridge
```

`expose`와 `ports`의 차이는 **호스트 포트 바인딩 여부**다. `expose`는 호스트에 아무것도 열지 않고, 같은 Docker 네트워크에 붙은 컨테이너끼리만 서비스명으로 접근한다. Nginx는 `backend:8080`으로 붙고, 바깥에서는 `backend` 이름 자체가 해석되지 않는다.

설정 볼륨을 전부 `:ro`로 마운트한 것도 같은 맥락이다. Nginx 컨테이너가 침해당해도 호스트의 설정 파일과 인증서를 고쳐 쓸 수는 없게 한다.

> 리버스 프록시를 세워두고 정작 애플리케이션 컨테이너가 호스트 포트를 잡고 있으면, 프록시에 건 보안 설정이 전부 선택사항이 된다. 공격자는 더 쉬운 길로 간다.
{: .prompt-warning }

## 2. 로그가 디스크를 채웠다

Docker 기본 로깅 드라이버 `json-file`은 **로테이션이 없다.** 컨테이너가 뱉는 stdout이 `/var/lib/docker/containers/<id>/<id>-json.log`에 무한히 쌓인다.

요청 로깅 AOP를 붙여둔 백엔드라 로그가 꾸준히 나왔고, 몇 달 지나니 디스크 경고가 떴다. 컨테이너를 지우기 전에는 그 파일도 안 지워진다.

모든 서비스에 같은 블록을 넣었다.

```yaml
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

서비스당 최대 30MB에서 멈춘다. 서비스가 다섯이면 150MB. 디버깅에 필요한 최근 로그는 남으면서 디스크는 예측 가능해진다.

지난 로그를 길게 봐야 한다면 로테이션을 늘리는 것보다 **로그를 밖으로 내보내는 편**이 맞다. 컨테이너 로컬 파일은 컨테이너가 사라지면 같이 사라지니까, 애초에 장기 보관용이 아니다.

## 3. 컨테이너에서 호스트에 설치된 DB에 붙어야 했다

DB를 컨테이너로 올리지 않고 호스트에 직접 설치해서 쓰고 있었다. 그러면 컨테이너 안에서 `localhost`는 **컨테이너 자신**이라 DB에 닿지 않는다.

```yaml
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

`host-gateway`는 Docker가 호스트의 게이트웨이 IP로 치환해주는 특수 값이다. 이렇게 두면 접속 URL에 `host.docker.internal`을 쓸 수 있다.

```
SPRING_DATASOURCE_URL=jdbc:mysql://host.docker.internal:3306/appdb
```

편하긴 한데, 보안 관점에서 **같이 확인해야 할 게 두 가지** 있다.

1. 호스트 DB가 `0.0.0.0`에 바인딩돼 있으면 외부에서도 3306이 열린다. `bind-address`를 확인하고 방화벽에서 3306을 막아야 한다.
2. 컨테이너가 호스트 네트워크에 한 발을 걸치게 되는 셈이라, 컨테이너 침해 시 공격 범위가 호스트의 다른 서비스까지 넓어진다.

DB를 컨테이너로 옮기면 이 통로 자체가 필요 없어진다. 데이터 볼륨 관리와 백업 절차를 바꿔야 해서 미뤄두고 있는데, 정리한다면 여기가 먼저다.

## 4. 배포가 스토리지 컨테이너를 지울 뻔했다

파일 스토리지로 S3 호환 오브젝트 스토리지를 같은 compose에 올려 썼다. 문제는 **배포 파이프라인이 `docker compose up -d --remove-orphans`를 돌린다**는 것이었다.

`--remove-orphans`는 현재 compose 파일에 정의되지 않은 컨테이너를 지운다. 스토리지를 수동으로 띄워뒀거나 compose 파일이 갈라져 있으면, **배포 한 번에 스토리지 컨테이너가 사라진다.** 볼륨까지 날아가면 업로드된 파일이 전부 없어진다.

`profiles`로 분리했다.

```yaml
  storage:
    image: quay.io/minio/minio:RELEASE.2025-03-12T18-04-18Z
    profiles: ["storage"]        # 기본 up 대상에서 제외
    restart: always
    command: server /data --console-address ":9001"
    volumes:
      - storage-data:/data
    networks: [app-net]

volumes:
  storage-data:
```

`profiles`가 붙은 서비스는 `--profile storage`를 명시해야만 뜬다. 그래서 배포 스크립트에서는 **서비스를 이름으로 지정**한다.

```bash
docker compose pull backend frontend nginx
docker compose up -d backend frontend nginx
# --remove-orphans 금지: 수동 기동 중인 storage 가 지워질 수 있음
docker image prune -f
```

`depends_on`도 떼어냈다. 백엔드가 스토리지에 `depends_on`으로 묶여 있으면 백엔드만 올리려 해도 스토리지가 같이 딸려 오기 때문이다.

여기서 얻은 규칙은 이것이다.

> **상태를 가진 서비스와 상태가 없는 서비스는 배포 단위를 분리한다.** 앱 컨테이너는 하루에 몇 번이고 갈아끼워도 되지만, 데이터를 쥔 컨테이너는 사람이 의도를 갖고 손대야 한다.

이미지 태그를 날짜 릴리스로 못 박은 것도 같은 이유다. 스토리지는 `latest`로 두면 안 된다. 어느 날 `docker compose pull` 한 번에 메이저 버전이 올라가고, 데이터 포맷이나 라이선스 정책이 바뀌어 있을 수 있다. 실제로 이 이미지는 배포 채널이 바뀌어 레지스트리를 옮겨야 했고, 상위 제품 라인은 라이선스 없이는 API가 403을 뱉어서 쓸 수 없었다.

## 5. 버킷 초기화를 사람이 하고 있었다

스토리지를 새로 띄울 때마다 콘솔에 들어가 버킷을 만들고 있었다. 서버를 재구축하면 또 해야 하고, 빠뜨리면 업로드가 전부 실패한다.

일회성 init 컨테이너로 바꿨다.

```yaml
  storage-init:
    image: quay.io/minio/mc:RELEASE.2025-03-12T17-29-24Z
    profiles: ["storage"]
    depends_on:
      - storage
    environment:
      ACCESS_KEY: ${ACCESS_KEY}
      SECRET_KEY: ${SECRET_KEY}
      BUCKET: ${BUCKET}
    entrypoint:
      - /bin/sh
      - -c
      - |
        until mc alias set local http://storage:9000 "$$ACCESS_KEY" "$$SECRET_KEY"; do
          echo "waiting for storage..."
          sleep 2
        done
        mc mb "local/$$BUCKET" --ignore-existing
        echo "bucket ready: $$BUCKET"
    networks: [app-net]
    restart: "no"
```

여기 함정이 두 개 있다.

**`$$`로 이스케이프해야 한다.** Compose는 `${VAR}`와 `$VAR`를 **자기가 먼저 치환한다.** 컨테이너 안 셸이 해석하길 원하는 변수는 `$$VAR`로 써야 `$VAR`로 전달된다. 안 그러면 compose가 호스트 환경변수로 치환해버려서 빈 문자열이 들어간다.

**`restart: "no"`가 필요하다.** init 컨테이너는 할 일을 끝내고 정상 종료하는 게 맞는데, `restart: always`가 걸려 있으면 종료할 때마다 Docker가 다시 띄워서 무한 재시작 루프가 된다.

`depends_on`은 **컨테이너가 떴는지만** 보지 서비스가 요청을 받을 준비가 됐는지는 모른다. 그래서 `until ... do sleep 2`로 직접 기다린다. `mc mb --ignore-existing`은 멱등이라 몇 번 돌아도 안전하다.

## 6. `latest`만 밀면 롤백할 과거가 없다

CI에서 이미지를 두 태그로 동시에 푸시한다.

```yaml
      - name: Build and Push
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/backend-app:latest
            ${{ secrets.DOCKERHUB_USERNAME }}/backend-app:${{ github.sha }}
```

`latest`만 쓰면 "어제 버전으로 되돌려 주세요"에 답할 방법이 없다. 커밋 SHA 태그가 남아 있으면 **롤백은 그 태그로 다시 올리는 것**이 전부다.

여기에 빌드와 배포를 **다른 러너로 나눴다.**

```yaml
jobs:
  build-and-push:
    runs-on: ubuntu-latest          # GitHub 제공 러너 — 서버 부담 없음

  deploy:
    needs: build-and-push
    runs-on: [self-hosted, rocky]   # 서버에 올려둔 self-hosted 러너
```

이미지 빌드는 CPU를 많이 먹는다. 그걸 서비스가 돌고 있는 서버에서 하면 배포할 때마다 응답이 느려진다. 빌드는 GitHub 러너에서 하고 레지스트리에 올린 뒤, 서버의 self-hosted 러너는 **pull과 up만** 한다. 서버가 하는 일이 네트워크 I/O로 줄어든다.

self-hosted 러너를 쓰는 이유는 단순하다. 이 서버는 공유기 뒤에 있어서 **바깥에서 SSH로 들어올 수 없다.** 러너가 서버 안에서 GitHub로 나가는 방향으로 연결하니 인바운드 포트를 열 필요가 없다. 배포용 SSH 키를 CI에 보관하지 않아도 된다는 것도 덤이다.

## 보너스: `cp -a`는 삭제를 하지 않는다

배포 스텝은 저장소의 `deploy/` 디렉터리를 서버 경로에 동기화한다.

```bash
cp -f docker-compose.prod.yml "$DEPLOY/docker-compose.yml"
cp -a deploy "$DEPLOY/"
```

설정 파일 하나를 `conf.d/`에서 `snippets/`로 옮긴 적이 있다. 저장소에서는 옮겼는데 **서버의 `conf.d/`에는 옛 파일이 그대로 남았다.** `cp -a`는 복사만 하지 원본에 없는 파일을 지우지 않기 때문이다.

Nginx는 `conf.d/*.conf`를 전부 `http {}` 컨텍스트에서 읽는다. 그런데 그 파일에는 `server {}` 안에서만 쓸 수 있는 지시어가 들어 있었다. 결과는 설정 로드 실패였다.

```bash
# snippets 로 옮긴 파일 — cp -a 는 삭제를 안 하므로
# conf.d 에 잔존 시 nginx http{} 로드 오류
rm -f "$DEPLOY/deploy/nginx/conf.d/security-server.conf"
```

제대로 고치려면 `rsync --delete`를 쓰는 게 맞다. 당장은 `rm -f` 한 줄로 막아뒀는데, **"파일을 옮기면 옛 위치의 흔적을 지우는 단계가 배포에 있는가"**는 한 번 점검해 볼 만하다. 파일을 추가하는 배포는 잘 되지만 파일을 옮기거나 지우는 배포는 자주 깨진다.

배포 직후 검증도 넣었다.

```bash
docker compose exec -T nginx nginx -t
docker compose exec -T nginx nginx -s reload || true
```

`nginx -t`가 먼저다. 설정이 깨졌는데 reload부터 하면 **Nginx가 죽어서 사이트 전체가 내려간다.** 문법 검사를 통과한 다음에만 reload한다.

## 지금 모습

```yaml
services:
  backend:
    image: myorg/backend-app:latest
    container_name: backend
    restart: always
    expose: ["8080"]
    env_file: [.env]
    extra_hosts:
      - "host.docker.internal:host-gateway"
    networks: [app-net]
    logging:
      driver: "json-file"
      options: { max-size: "10m", max-file: "3" }

  frontend:
    image: myorg/frontend-app:latest
    restart: always
    expose: ["80"]
    depends_on: [backend]
    networks: [app-net]
    logging:
      driver: "json-file"
      options: { max-size: "10m", max-file: "3" }

  nginx:
    image: nginx:1.27-alpine
    restart: always
    ports: ["443:443"]
    volumes:
      - ./deploy/nginx/conf.d:/etc/nginx/conf.d:ro
      - ./deploy/nginx/snippets:/etc/nginx/snippets:ro
      - ./deploy/nginx/certs:/etc/nginx/certs:ro
    depends_on: [frontend, backend]
    networks: [app-net]
    logging:
      driver: "json-file"
      options: { max-size: "10m", max-file: "3" }

  storage:
    image: quay.io/minio/minio:RELEASE.2025-03-12T18-04-18Z
    profiles: ["storage"]
    restart: always
    command: server /data --console-address ":9001"
    expose: ["9000"]
    ports: ["9001:9001"]          # 콘솔 — 방화벽으로 제한
    volumes: [storage-data:/data]
    networks: [app-net]

networks:
  app-net: { driver: bridge }

volumes:
  storage-data:
```

`version: '3.8'`도 뺐다. Compose V2부터는 무시되고 경고만 뜬다.

## 정리

여섯 가지를 관통하는 질문은 두 개였다.

**"이게 밖에서 보이나?"** — `ports`를 `expose`로 바꾸고, 볼륨을 `:ro`로 걸고, 관리 콘솔 포트를 방화벽으로 제한한 것 전부. 리버스 프록시를 세워뒀다고 안전한 게 아니라, **프록시를 우회하는 경로가 없어야** 안전하다.

**"배포가 지우면 안 되는 걸 지우나?"** — `profiles` 분리, `--remove-orphans` 금지, `depends_on` 제거, 볼륨 보존 전부. 배포는 하루에 몇 번씩 돌아가는 자동화된 절차라서, **한 번 잘못 설정하면 사람이 알아차리기 전에 되돌릴 수 없는 일을 저지른다.**

체크리스트로 남기면 이렇다.

- [ ] 호스트 포트를 잡는 서비스가 리버스 프록시 하나뿐인가
- [ ] 모든 서비스에 로그 로테이션이 걸려 있는가
- [ ] 상태를 가진 서비스가 배포 자동화 대상에서 빠져 있는가
- [ ] 볼륨이 named volume인가 (익명 볼륨은 조용히 버려진다)
- [ ] 이미지 태그에 커밋 SHA가 있어 롤백 경로가 남는가
- [ ] init 컨테이너에 `restart: "no"`가 있는가
- [ ] 컨테이너 안에서 해석할 변수를 `$$`로 썼는가
- [ ] 파일을 옮기는 배포에서 옛 위치가 정리되는가
- [ ] reload 전에 설정 문법 검사가 있는가
