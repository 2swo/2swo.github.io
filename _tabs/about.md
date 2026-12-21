---
# the default layout is 'page'
icon: fas fa-info-circle
order: 4
---

## 안녕하세요, 2swo입니다

백엔드와 인프라를 주로 다룹니다. 이 블로그에는 **실제로 부딪힌 문제와 그걸 해결한 과정**을 남깁니다.
개념 정리글보다는, "로컬에서는 됐는데 운영에서만 터진 이유"처럼 **찾는 데 오래 걸렸던 것**을 주로 씁니다.

## 어디부터 읽으면 좋을까

글이 서로 이어져 있어서, 관심 가는 쪽으로 들어오시면 됩니다.

**처음이라면 이 세 편**

- [SPA를 Nginx 컨테이너로 배포하며 밟은 지뢰 5가지](/posts/spa-nginx-docker-deploy/) — 로컬에서는 멀쩡한데 운영에서만 터지는 것들
- [PDF 리포트에서 OOM을 하루에 다섯 번 다른 이유로 만났다](/posts/jasper-report-oom-five-causes/) — 되돌린 수정까지 포함한 하루
- [레거시 프레임워크를 포크해서 새 프로젝트를 시작했을 때](/posts/legacy-migration-strategy/) — 멈추지 않고 바꾸는 방법

**주제로 고르기**

| 관심사 | 글 |
|---|---|
| 배포·컨테이너 | [Docker Compose로 운영하며 바꾼 것 6가지](/posts/docker-compose-operations/) · [의존하던 컨테이너 이미지가 사라졌다](/posts/base-image-disappeared/) · [주석으로 dev와 prod를 전환하던 시절](/posts/comment-toggled-environments/) |
| HTTPS·인증서 | [포트 80 없이 HTTPS 붙이기](/posts/letsencrypt-acme-dns-auto-renew/) · [컨테이너 안에서 nginx와 certbot으로](/posts/nginx-certbot-in-container/) |
| 보안 | [운영 Nginx 보안 설정](/posts/nginx-security-hardening/) · [같은 키로 서명한 토큰은 전부 같은 열쇠다](/posts/jwt-purpose-token-bypass/) · [AOP로 멀티테넌트 접근 막기](/posts/spring-aop-tenant-access-guard/) |
| 인증 | [HTTP Basic에서 JWT로, 그리고 사내 AD·Entra ID](/posts/jwt-ad-ldap-oidc-login/) |
| 데이터베이스 | [빈 문자열과 NULL](/posts/empty-string-vs-null-unique/) · [끌어올리기를 updated_at으로 할까](/posts/pulling-up-column-vs-updated-at/) |
| 프론트엔드 | [React 무한 렌더를 두 번 만났다](/posts/react-infinite-render-twice/) · [현장 태블릿에서 사진이 안 올라간다](/posts/tablet-photo-upload-five-layers/) |
| 삽질 기록 | [.gitignore가 소스 파일을 삼켜서 CI만 깨졌다](/posts/gitignore-swallowed-sources/) · [랭크 점수를 하루에 네 번 바꿨다](/posts/designing-a-rank-score/) |

**한 프로젝트를 시간순으로 따라가기**

한 업무 시스템을 1년 가까이 만들면서 쓴 글들입니다. 순서대로 읽으면 프로젝트가 어떻게 변해갔는지 보입니다.

[첫 두 달](/posts/first-two-months-folder-structure/) →
[현장 업로드 디버깅](/posts/tablet-photo-upload-five-layers/) →
[JWT·SSO 전환](/posts/jwt-ad-ldap-oidc-login/) →
[HTTPS 자동화](/posts/letsencrypt-acme-dns-auto-renew/) →
[리포트 OOM](/posts/jasper-report-oom-five-causes/) →
[Nginx 보안](/posts/nginx-security-hardening/) →
[저장소를 새로 판 결정](/posts/why-we-started-a-new-repository/) →
[점진적 이관 전략](/posts/legacy-migration-strategy/) →
[멀티테넌트 가드](/posts/spring-aop-tenant-access-guard/) →
[Compose 운영](/posts/docker-compose-operations/) →
[토큰 우회 취약점](/posts/jwt-purpose-token-bypass/) →
[배포 지뢰 5가지](/posts/spa-nginx-docker-deploy/)

## 다루는 것들

| 영역 | 사용하는 기술 |
|---|---|
| **Backend** | Java 17, Spring Boot 3, MyBatis, Spring Security(JWT), MySQL |
| **Backend (Node)** | NestJS, TypeScript, TypeORM, Swagger |
| **Frontend** | React 19, TypeScript, Vite, TanStack Query, AG Grid, Tailwind CSS |
| **Infra / DevOps** | Docker, Docker Compose, Nginx, GitLab CI, GitHub Actions, AWS(EC2 · S3 · Route 53) |
| **Mobile** | Capacitor (Android / iOS 웹뷰 패키징) |

## 요즘 관심사

- **운영과 개발의 환경 차이를 설정으로 명시하기** — dev 서버가 조용히 대신 해주던 일을 운영에서 다시 만나지 않게 만드는 것
- **빠뜨리면 조용히 틀리는 일을 빌드가 잡게 하기** — 체크리스트 대신 실패하는 파이프라인
- **레거시를 멈추지 않고 바꾸기** — 일괄 전환 대신 리뷰 가능한 단위로 쪼개는 이관 전략

## 글을 쓰는 기준

1. **원인까지 적는다.** 해결 방법만 적으면 다음에 비슷한 문제를 또 처음부터 디버깅하게 된다.
2. **틀렸던 것도 적는다.** 처음 택했다가 되돌린 선택이 종종 더 쓸모 있다.
3. **트레이드오프를 숨기지 않는다.** 모든 선택에는 대가가 있고, 그걸 적어야 남이 판단할 수 있다.

## 연락

- GitHub — [@2swo](https://github.com/2swo)
- Email — [swlee14520@gmail.com](mailto:swlee14520@gmail.com)

글 내용 중 틀린 부분이나 더 나은 방법이 있다면 댓글이나 메일로 알려주시면 반영하겠습니다.
