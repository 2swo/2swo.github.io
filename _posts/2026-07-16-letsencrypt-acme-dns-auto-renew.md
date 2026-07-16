---
title: 포트 80 없이 HTTPS 붙이기 — acme-dns로 DNS-01 위임하고 자동 갱신까지
date: 2026-07-16 22:00:00 +09:00
mermaid: true
categories: [Infra, Deploy]
tags: [certbot, tls, linux, nginx, deploy]
description: 공유기 뒤 Rocky Linux 서버에 443만 열려 있고 DNS 업체는 API를 주지 않는 환경에서, acme-dns에 CNAME을 위임해 DNS-01 인증을 자동화하고 systemd timer로 갱신까지 무인화한 기록.
---

사무실 회선 공유기 뒤에 Rocky Linux 서버를 두고 서비스를 운영하고 있다. 여기에 Let's Encrypt 인증서를 붙이는데 평범한 방법이 전부 막혀서, 결국 `acme-dns`로 돌아갔다. 그 과정과 자동 갱신까지 붙인 설정을 정리했다.

## 제약 조건

1. **포트 80을 열 수 없다.** 공유기에서 443만 서버로 포워딩한다. 80은 정책상 열지 않기로 했다.
2. **DNS 호스팅 업체가 API를 제공하지 않는다.** 국내 호스팅 업체를 쓰는데 certbot 플러그인이 없고, 레코드는 웹 콘솔에서 손으로 넣어야 한다.
3. **갱신은 무인으로 돌아야 한다.** 90일마다 사람이 콘솔에 들어가 TXT를 바꾸는 건 언젠가 반드시 잊는다.

이 세 개가 겹치면 선택지가 확 줄어든다.

예전 프로젝트에서는 [컨테이너 안에 nginx와 certbot을 같이 넣어 HTTP-01로 받았다](/posts/nginx-certbot-in-container/). 이번엔 그 방법을 쓸 수 없었다.

## 왜 HTTP-01이 안 되는가

가장 흔한 방식인 HTTP-01 챌린지는 Let's Encrypt가 `http://도메인/.well-known/acme-challenge/<토큰>`에 **직접 접속해서** 파일을 읽는다. 즉 **포트 80이 외부에 열려 있어야 한다.**

여기서 흔한 오해가 하나 있다. "HTTPS 인증서인데 왜 80이 필요하냐"는 것. 챌린지 검증 자체는 평문 HTTP로 이뤄지기 때문이다. 아직 인증서가 없는 상태에서 검증하는 거니 당연하다. 443으로 챌린지를 받는 옵션(TLS-ALPN-01)도 있지만, Nginx에서 쓰려면 별도 모듈이나 standalone 모드로 443을 잠깐 비워줘야 해서 운영 중인 서비스에는 부담스럽다.

그래서 **DNS-01**로 간다. 도메인의 `_acme-challenge` TXT 레코드에 값을 넣어 소유권을 증명하는 방식이라, 서버에 포트를 열 필요가 아예 없다. 와일드카드 인증서를 받을 수 있는 유일한 방식이기도 하다.

## DNS-01인데 DNS API가 없다면

DNS-01의 전제는 **TXT 레코드를 자동으로 넣을 수 있어야** 한다는 것이다. 갱신할 때마다 값이 바뀌니까. 그런데 업체가 API를 안 주면 자동화할 방법이 없다.

여기서 쓰는 우회가 `acme-dns`다. 발상이 깔끔하다.

> **`_acme-challenge`만 API가 있는 다른 DNS 서버로 위임한다.**

CNAME은 "이 이름에 대한 질의는 저쪽에 물어보라"는 레코드다. 그러니 `_acme-challenge.example.com`을 acme-dns가 관리하는 이름으로 CNAME 걸어두면, Let's Encrypt가 TXT를 물으러 올 때 **CNAME을 따라 acme-dns 쪽으로 간다.** acme-dns는 TXT 레코드 하나만 쓰고 읽는 전용 API를 제공한다.

```
_acme-challenge.example.com.      CNAME  <랜덤>.auth.acme-dns.io.
_acme-challenge.www.example.com.  CNAME  <랜덤>.auth.acme-dns.io.
```

이 구조의 장점이 분명하다.

- **콘솔 작업은 딱 한 번이다.** CNAME은 한 번 걸면 영영 안 바뀐다. 매번 바뀌는 TXT 값은 acme-dns가 API로 받는다.
- **DNS 전체 권한을 서버에 두지 않는다.** acme-dns 자격증명으로 할 수 있는 일은 그 서브도메인의 TXT 레코드를 바꾸는 것뿐이다. 서버가 털려도 MX나 A 레코드를 건드릴 수는 없다. DNS 업체 API 키를 서버에 두는 것보다 **훨씬 좁은 권한**이다.

마지막 항목이 생각보다 중요하다. DNS 업체 API 키는 보통 계정 전체 권한이라, 그게 유출되면 도메인을 통째로 탈취당할 수 있다.

> acme-dns 공용 인스턴스(`auth.acme-dns.io`)는 제3자 서비스다. 거기서 TXT를 관리한다는 건 챌린지 응답을 그쪽에 맡긴다는 뜻이고, 그 서버가 침해되면 내 도메인 인증서를 발급받을 수 있는 경로가 열린다. 중요한 도메인이라면 acme-dns를 직접 띄워 쓰는 쪽이 맞다. 여기서는 내부 업무용이라 공용 인스턴스로 갔다.
{: .prompt-warning }

## 1회 셋업

### 등록

acme-dns의 `/register`에 빈 POST를 보내면 계정과 서브도메인을 발급해준다. 도메인별로 하나씩 필요하다.

```python
def register(api_url):
    req = urllib.request.Request(
        f"{api_url}/register",
        data=b"{}",
        headers={"Content-Type": "application/json"},
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=30) as resp:
        return json.loads(resp.read().decode())

store = {}
for name in (domain, f"www.{domain}"):
    data = register(api_url)
    store[name] = {
        "username":   data["username"],
        "password":   data["password"],
        "subdomain":  data["subdomain"],
        "fulldomain": data["fulldomain"],   # ← CNAME 대상
        "api_url":    api_url,
    }

with open("/etc/letsencrypt/acme-dns.json", "w") as f:
    json.dump(store, f, indent=2)
```

```bash
chmod 600 /etc/letsencrypt/acme-dns.json
```

`600`은 꼭 해야 한다. 이 파일이 있으면 그 서브도메인의 TXT를 바꿀 수 있고, 그건 인증서 발급 권한과 같다.

여기서 하나 신경 쓴 게 **자격증명을 도메인별로 나눈 것**이다. `example.com`과 `www.example.com`에 각각 다른 acme-dns 계정을 발급받았다. 하나로 돌려 써도 동작은 하지만, 나중에 도메인을 뺄 때 그 항목만 지우면 되고 권한 범위도 도메인 하나로 좁혀진다.

스크립트는 CNAME 등록 안내를 출력하고 끝낸다. 여기만 사람이 콘솔에서 한다.

```
===================================================================
 DNS 콘솔 — CNAME 2개 (기존 _acme-challenge TXT 가 있으면 삭제)
===================================================================
  CNAME  _acme-challenge      →  abc123....auth.acme-dns.io
  CNAME  _acme-challenge.www  →  def456....auth.acme-dns.io
```

### renewal 설정에 훅 꽂기

certbot은 도메인별 갱신 설정을 `/etc/letsencrypt/renewal/<도메인>.conf`에 들고 있다. 훅을 여기 박아둬야 **갱신할 때 자동으로** 불린다.

```bash
_set_renewal_kv() {
  local key="$1" value="$2"
  if grep -q "^${key} = " "${RENEWAL_CONF}"; then
    sed -i "s|^${key} = .*|${key} = ${value}|" "${RENEWAL_CONF}"
  else
    sed -i "/^\[renewalparams\]/a ${key} = ${value}" "${RENEWAL_CONF}"
  fi
}

_set_renewal_kv "manual_auth_hook"    "${CERT_DIR}/dns-auth.sh"
_set_renewal_kv "manual_cleanup_hook" "${CERT_DIR}/dns-cleanup.sh"
_set_renewal_kv "deploy_hook"         "${CERT_DIR}/deploy.sh"
```

있으면 치환, 없으면 `[renewalparams]` 아래에 삽입하는 멱등 함수로 짰다. 스크립트를 여러 번 돌려도 같은 결과가 되게.

## auth hook — TXT 올리고 전파를 확인한다

certbot이 갱신할 때 환경변수 `CERTBOT_DOMAIN`, `CERTBOT_VALIDATION`을 채워서 이 훅을 부른다. 할 일은 acme-dns에 TXT 값을 밀어 넣는 것이다.

```python
entry = store[domain]
payload = json.dumps({
    "subdomain": entry["subdomain"],
    "txt": validation,
}).encode()

req = urllib.request.Request(
    f"{api_url}/update",
    data=payload,
    headers={
        "Content-Type": "application/json",
        "X-Api-User": entry["username"],
        "X-Api-Key":  entry["password"],
    },
    method="POST",
)
urllib.request.urlopen(req, timeout=30)
```

여기까지는 쉽다. 문제는 **그다음**이다.

### DNS 전파를 기다려야 한다

TXT를 올리자마자 certbot이 Let's Encrypt에 "확인해주세요"라고 하면, Let's Encrypt의 리졸버는 아직 옛 값(또는 없음)을 볼 수 있다. 그러면 챌린지가 실패한다.

certbot의 `--manual` 모드에는 기본 대기가 없다. 그래서 훅 안에서 직접 확인한다.

```python
challenge = f"_acme-challenge.{domain}"

deadline = time.time() + 300
while time.time() < deadline:
    out = query_txt(challenge) or ""
    if validation in out:
        print(f"DNS 확인됨: {challenge}")
        sys.exit(0)
    time.sleep(10)

print(f"WARN: 5분 내 DNS 미확인 — certbot 이 재시도할 수 있음", file=sys.stderr)
sys.exit(0)
```

10초 간격으로 최대 5분. 확인되면 즉시 빠져나온다. 고정 `sleep 120` 같은 걸 넣는 것보다 **보통은 빠르고 느릴 땐 기다리는** 쪽이 낫다.

조회는 `dig` → `host` → `nslookup` 순으로 있는 걸 쓴다.

```python
def query_txt(name):
    for cmd in (
        ["dig", "+short", "TXT", name],
        ["host", "-t", "TXT", name],
        ["nslookup", "-type=TXT", name],
    ):
        exe = shutil.which(cmd[0])
        if exe:
            proc = subprocess.run([exe, *cmd[1:]], capture_output=True, text=True, check=False)
            return proc.stdout.replace('"', "")
    return None
```

최소 설치 리눅스에는 `bind-utils`가 없어서 `dig`가 없는 경우가 흔하다. 셋 다 없으면 포기하지 않고 고정 대기로 떨어뜨린다.

```python
if query_txt(challenge) is None:
    print("WARN: dig/host/nslookup 없음 — 90초 대기 후 certbot 에 위임", file=sys.stderr)
    time.sleep(90)
    sys.exit(0)
```

확인 실패일 때도 **`exit 0`으로 끝낸다**는 게 중요하다. 훅이 0이 아닌 값을 반환하면 certbot은 거기서 즉시 멈춘다. 실제로는 TXT가 올라갔고 조금 더 기다리면 보일 가능성이 높으므로, certbot에게 넘겨서 재시도하게 두는 편이 성공 확률이 높다.

> 자동화 스크립트에서 "확인 못 했다"와 "실패했다"는 구분해야 한다. 전자까지 실패로 처리하면 될 일도 안 된다.
{: .prompt-tip }

### cleanup hook은 한 줄이다

```bash
#!/bin/bash
# certbot manual DNS cleanup — acme-dns rolling TXT, 별도 삭제 불필요
exit 0
```

acme-dns는 TXT를 **롤링으로 덮어쓴다.** 최근 두 개만 유지하고 오래된 건 알아서 밀려난다. 그래서 지울 게 없다.

`exit 0` 한 줄짜리 파일이라도 **왜 비어 있는지 주석을 남기는 게** 낫다. 안 그러면 다음에 보는 사람이 "구현이 안 된 건가" 하고 채워 넣는다.

## deploy hook — 컨테이너로 옮기고 reload

인증서는 `/etc/letsencrypt/live/<도메인>/`에 생긴다. 그런데 Nginx가 컨테이너로 돌고 있어서, 컨테이너가 보는 볼륨 경로로 복사해야 한다.

```bash
LE_DIR="/etc/letsencrypt/live/${DOMAIN}"

if [[ ! -f "${LE_DIR}/fullchain.pem" || ! -f "${LE_DIR}/privkey.pem" ]]; then
  echo "인증서 없음: ${LE_DIR}" >&2
  exit 1
fi

install -d -m 755 "${DEPLOY}/deploy/nginx/certs"
cp "${LE_DIR}/fullchain.pem" "${DEPLOY}/deploy/nginx/certs/"
cp "${LE_DIR}/privkey.pem"   "${DEPLOY}/deploy/nginx/certs/"
chmod 644 "${DEPLOY}/deploy/nginx/certs/fullchain.pem"
chmod 600 "${DEPLOY}/deploy/nginx/certs/privkey.pem"

cd "${DEPLOY}"
docker compose exec -T nginx nginx -t
docker compose exec -T nginx nginx -s reload
```

포인트가 셋 있다.

**`live/`의 심볼릭 링크를 그대로 마운트하지 않았다.** `live/`에 있는 건 `archive/`를 가리키는 심링크라, 컨테이너에 `live/`만 마운트하면 링크가 깨진다. `/etc/letsencrypt` 전체를 마운트하면 되긴 하는데, 그러면 모든 도메인의 개인키가 Nginx 컨테이너에 노출된다. 필요한 두 파일만 복사하는 쪽이 좁다.

**개인키는 `600`.** 공개 체인은 `644`여도 되지만 `privkey.pem`은 아니다.

**`nginx -t`를 먼저 돌린다.** 검사를 건너뛰고 reload 했다가 설정이 깨져 있으면 Nginx가 죽고 사이트 전체가 내려간다. 인증서 갱신은 **새벽에 사람 없을 때** 도는 작업이라 더 그렇다.

`deploy_hook`은 **실제로 갱신이 일어났을 때만** 불린다는 것도 알아두면 좋다. 매주 `certbot renew`가 돌아도 만료 30일 전이 아니면 확인만 하고 끝나므로, Nginx reload가 매주 일어나지는 않는다.

## 자동 갱신 — systemd timer 드롭인

Rocky에 certbot을 패키지로 설치하면 `certbot-renew.timer`가 같이 온다. 기본 스케줄은 하루 두 번, UTC 기준에 랜덤 지연이 붙어 있다.

이걸 그대로 두지 않고 드롭인으로 덮었다.

```bash
install -d -m 755 /etc/systemd/system/certbot-renew.timer.d
cat > /etc/systemd/system/certbot-renew.timer.d/custom.conf <<EOF
[Timer]
# certbot 기본 스케줄 대체 — Asia/Seoul 매주 Sat 02:00
OnCalendar=
OnCalendar=Sat *-*-* 02:00:00 Asia/Seoul
RandomizedDelaySec=0
Persistent=true
EOF

systemctl daemon-reload
systemctl enable --now certbot-renew.timer
```

여기 **반드시 알아야 할 문법**이 하나 있다.

```ini
OnCalendar=
OnCalendar=Sat *-*-* 02:00:00 Asia/Seoul
```

첫 줄의 빈 `OnCalendar=`가 **기존 값을 전부 지운다.** systemd에서 리스트형 설정은 드롭인에 값을 추가하면 **누적**된다. 빈 값으로 초기화하지 않으면 원래 스케줄(하루 두 번)이 그대로 남아서 **두 스케줄이 다 돈다.** 이걸 모르면 "왜 내가 설정한 시간 말고도 돌지" 하면서 한참 헤맨다.

나머지도 의도가 있다.

- **`Asia/Seoul`** — systemd 타이머는 기본이 UTC다. 시간대를 명시하면 "새벽 2시에 돈다"가 실제로 한국 새벽 2시가 된다. 로그를 볼 때 머릿속 시차 계산을 안 해도 된다.
- **`RandomizedDelaySec=0`** — certbot 기본값은 서버 부하 분산을 위해 랜덤 지연을 준다. 단일 서버라 필요 없고, 지연이 있으면 갱신 시각이 매번 달라져서 로그 대조가 번거롭다.
- **`Persistent=true`** — 서버가 꺼져 있어서 실행 시각을 놓쳤으면 **부팅 직후에 한 번 돌린다.** 주 1회 스케줄에서는 이게 없으면 한 주를 통째로 건너뛸 수 있다.
- **주 1회로 충분한 이유** — `certbot renew`는 만료 30일 전부터만 실제 갱신한다. 90일 인증서에 30일 여유면 주 1회로도 네 번 넘게 기회가 있다.

### timer가 없으면 cron으로

certbot을 pip으로 설치했거나 배포판이 달라서 timer 유닛이 없을 수 있다. 그 경우로 폴백한다.

```bash
if systemctl list-unit-files certbot-renew.timer &>/dev/null; then
  # ... 위의 드롭인 설치
  exit 0
fi

cat > /etc/cron.d/app-certbot-renew <<EOF
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
CRON_TZ=Asia/Seoul
0 2 * * 6 root CERT_DOMAIN=${DOMAIN} DEPLOY_DIR=${DEPLOY} ${RENEW_SCRIPT} --quiet >> ${LOG} 2>&1
EOF
chmod 644 /etc/cron.d/app-certbot-renew
```

`/etc/cron.d`에 쓸 때 빠뜨리기 쉬운 두 가지. **사용자 필드가 있다** (`* * * * * root <명령>`). crontab과 형식이 달라서 `root`를 빼면 조용히 안 돈다. 그리고 **`PATH`를 직접 선언해야 한다.** cron의 기본 PATH는 매우 짧아서 `/usr/local/bin`에 있는 certbot을 못 찾는 일이 흔하다.

`CRON_TZ`도 명시한다. cron도 기본은 시스템 시간대라 환경에 따라 달라진다.

## 밟은 함정: 훅 없는 manual 인증서는 자동 갱신이 안 된다

처음에 certbot을 `--manual`로 돌려 인증서를 받았다. 프롬프트가 "이 TXT를 넣고 엔터를 치세요" 하길래 콘솔에서 넣고 발급받았다.

여기서 생기는 문제가 있다. renewal 설정에 `authenticator = manual`은 적히는데 **`manual_auth_hook`이 없다.** 그러면 갱신 시에도 똑같이 사람에게 물어보려 하고, 무인 실행에서는 그냥 실패한다. 타이머는 멀쩡히 돌고, 실패도 조용하고, **90일 뒤에 사이트가 인증서 만료로 죽는다.**

그래서 셋업 스크립트에 경고를 넣었다.

```bash
if grep -q '^authenticator = manual' "${RENEWAL_CONF}" \
  && ! grep -q '^manual_auth_hook' "${RENEWAL_CONF}"; then
  echo ""
  echo "WARN: manual DNS 인증서 — auth hook 없으면 자동 갱신 불가"
  echo "  해결: sudo DEPLOY_DIR=${DEPLOY} ${CERT_DIR}/setup-acme-dns.sh"
  echo ""
fi
```

**"설정은 됐는데 90일 뒤에 조용히 죽는" 종류의 문제**가 제일 위험하다. 설정 직후에는 아무 증상이 없어서 성공한 줄 안다.

## 반드시 `--dry-run` 먼저

```bash
sudo DEPLOY_DIR=/home/admin/app ./deploy/cert/renew.sh --dry-run
```

`--dry-run`은 Let's Encrypt **스테이징 환경**에 실제 챌린지를 던진다. 훅이 불리는지, TXT가 올라가는지, 전파 확인이 되는지를 **레이트 리밋 걱정 없이** 전부 검증할 수 있다.

운영 환경 레이트 리밋은 생각보다 빡빡하다. 같은 도메인 조합으로 **주당 5회**. 훅을 고치면서 서너 번 실패하면 그 주는 더 못 받는다. 인증서가 곧 만료되는 상황에서 이걸 만나면 손쓸 방법이 없다.

`--dry-run`에서는 `deploy_hook`이 불리지 **않는다**는 점만 기억하면 된다. 복사와 reload는 따로 확인해야 한다.

```bash
# 실제 상태 확인
systemctl list-timers certbot-renew.timer
certbot certificates
openssl x509 -in /etc/letsencrypt/live/example.com/fullchain.pem -noout -dates
```

## 정리

구조를 요약하면 이렇다.

```mermaid
flowchart TD
    T["systemd timer<br/>주 1회 KST 02:00"] --> R["certbot renew"]
    R -->|"만료 30일 전이 아니면"| S["확인만 하고 종료"]
    R -->|"갱신 필요"| A["manual_auth_hook"]
    A --> U["acme-dns /update 로 TXT 등록"]
    U --> W["전파 확인<br/>dig / host / nslookup, 최대 5분"]
    W --> V["Let's Encrypt 검증<br/>CNAME 을 따라 acme-dns 에 질의"]
    V --> C["manual_cleanup_hook<br/>exit 0 — rolling TXT 라 삭제 불필요"]
    C --> D["deploy_hook<br/>실제 갱신이 일어났을 때만 호출"]
    D --> P["인증서를 컨테이너 볼륨으로 복사<br/>privkey 600"]
    P --> N["nginx -t → reload"]
```

남길 교훈 넷.

1. **포트를 못 열면 DNS-01, DNS API가 없으면 CNAME 위임.** acme-dns는 권한을 TXT 하나로 좁혀주는 덤까지 있다.
2. **자동화에서 "확인 실패"를 "실패"로 처리하지 않는다.** 훅이 비정상 종료하면 될 일도 안 된다.
3. **systemd 드롭인에서 리스트형 설정은 빈 값으로 먼저 초기화한다.** 안 그러면 누적된다.
4. **증상이 90일 뒤에 나타나는 설정은 설정 시점에 검증 장치를 같이 넣는다.** `--dry-run`과 경고 출력이 그 역할을 했다.

마지막 하나. 이 글의 스크립트는 전부 `set -euo pipefail`로 시작하고, 실행 전에 필요한 파일이 있는지 먼저 확인한다. 새벽에 무인으로 도는 스크립트일수록 **중간에 실패했을 때 어중간한 상태로 남지 않는 것**이 중요하다. 인증서 갱신은 반쯤 성공하면 그게 더 곤란하다.
