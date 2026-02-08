---
title: 프로젝트 첫 두 달 — 폴더 구조를 두 번 짜고, 지뢰 두 개를 심었다
date: 2026-02-08 21:00:00 +09:00
categories: [Architecture, Design]
tags: [react, typescript, convention, refactoring]
description: 새 프로젝트를 맨바닥에서 시작한 첫 두 달. 83개 파일을 한 커밋에 올린 초기 셋팅부터 종류별로 나눴던 폴더를 도메인별로 다시 짜기까지, 그리고 그때 무심히 넣은 두 줄이 반년 뒤 어떻게 터졌는지.
---

새 업무 시스템을 맨바닥에서 시작했다. 이 글은 그 첫 두 달의 기록이다.

당시에 내린 선택 중에는 잘한 것도 있고, **반년 뒤에 버그로 돌아온 것도 있다.** 후자를 적어두는 게 이 글의 목적에 가깝다.

## 초기 셋팅: 83개 파일, 15,858줄, 한 커밋

프로젝트 시작 닷새 만의 커밋이 이랬다.

```
83 files changed, 15858 insertions(+)
```

스택은 이랬다.

```json
{
  "dependencies": {
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "react-router-dom": "^7.10.1",
    "@tanstack/react-query": "^5.90.12",
    "zustand": "^5.0.9",
    "axios": "^1.13.2",
    "lucide-react": "^0.575.0"
  },
  "devDependencies": {
    "vite": "^6.0.0",
    "tailwindcss": "^4.0.0",
    "typescript": "~5.9.3"
  }
}
```

당시 최신으로 깔았다. React 19, Vite 6, Tailwind v4, Router v7, TanStack Query v5.

화면도 같은 커밋에 들어갔다. 거래처 관리, 담당자 관리를 비롯해 기준정보 화면 다섯 개. 각 화면이 세 파일씩이었다.

```
src/pages/System/Company/
  index.tsx                      ← 컨테이너
  CompanyList.tsx                ← 목록
  CompanyRegistrationForm.tsx    ← 등록 폼
```

이 "index + List + Form" 삼단 구성을 모든 화면에 똑같이 깔았다. 여섯 화면이 같은 모양이면 일곱 번째 화면을 만드는 사람이 고민할 게 없다. **일관성은 초기에 확보하는 게 제일 싸다.**

다만 지금 보면 아쉬운 것도 있다. 각 `index.tsx`가 40줄짜리였는데, 하는 일이 "List와 Form을 나란히 렌더하고 선택 상태를 들고 있는 것"뿐이었다. 화면이 늘면서 이 40줄도 여섯 벌 복제됐다. **공통 셸로 뺄 수 있는 구조였는데, 그걸 알아챈 건 한참 뒤였다.**

## 지뢰 ①: 기본 Content-Type

시작 열흘 뒤, `fetch`를 axios로 바꿨다.

처음엔 이랬다.

```ts
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL

export const getCompanyList = async (): Promise<CompanyInfo[]> => {
  const res = await fetch(`${API_BASE_URL}/api/v1/company`, {})
  if (!res.ok) {
    throw new Error('API 호출 실패')
  }
  const result: ApiResponse<CompanyInfo[]> = await res.json()
  return result.data
}
```

호출마다 `!res.ok` 검사와 `.json()`이 반복됐다. 에러 메시지도 "API 호출 실패" 한 줄이라 어디서 뭐가 틀렸는지 알 수 없었다. 그래서 axios로 옮겼다.

```ts
import axios from 'axios'

const API_BASE_URL = import.meta.env.VITE_API_BASE_URL

export const axiosInstance = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
})
```

```ts
export const getCompanyList = async (): Promise<CompanyInfo[]> => {
  const res = await axiosInstance.get<ApiResponse<CompanyInfo[]>>('/api/v1/company')
  return res.data.data
}
```

열 줄짜리 파일이고, 당시엔 의심할 게 없었다. API가 전부 JSON이니 기본 헤더를 박아두는 게 합리적으로 보였다.

**반년 뒤, 이 세 줄 때문에 현장에서 사진이 안 올라갔다.**

`FormData`로 파일을 보내면 브라우저가 `multipart/form-data; boundary=...`를 직접 만들어야 하는데, 인스턴스 기본값이 그걸 `application/json`으로 덮어썼다. boundary가 없으니 서버가 파트를 나눌 수 없다. [그 디버깅에 하루가 들었다](/posts/tablet-photo-upload-five-layers/).

지금 썼다면 이렇게 했을 것 같다.

```ts
export const axiosInstance = axios.create({
  baseURL: API_BASE_URL,
  // Content-Type 은 기본값으로 박지 않는다.
  // axios 는 body 가 객체면 JSON, FormData 면 multipart 를 알아서 붙인다.
})
```

사실 axios는 **body 타입을 보고 알아서 결정**한다. 기본값을 박는 건 그 판단을 막는 것이다. "어차피 다 JSON이니까"라는 가정이 1년도 못 갔다.

> 인스턴스나 클라이언트에 기본값을 박을 때는 **"이 가정이 깨지는 경우가 뭔가"**를 한 번 생각해보는 게 좋다. 기본값은 예외를 만났을 때 조용히 틀린 동작을 한다.
{: .prompt-warning }

## 지뢰 ②: 번들에 들어간 절대 URL

같은 파일의 다른 한 줄.

```ts
baseURL: import.meta.env.VITE_API_BASE_URL
```

`VITE_` 접두 환경변수는 **빌드 시점에 번들에 박힌다.** 런타임에 읽는 게 아니라 문자열로 치환된다.

즉 개발/스테이징/운영마다 **다른 번들을 빌드해야 한다.** 같은 커밋에서 나온 이미지가 환경마다 달라진다.

나중에는 **상대경로 `/api`만 쓰고 환경 차이는 웹서버가 흡수**하는 쪽으로 바꿨다.

```ts
const response = await fetch(`/api${path}`, init)   // 어느 환경이든 같은 코드
```

```nginx
location /api {
    resolver 127.0.0.11 valid=30s ipv6=off;
    set $api_upstream __NGINX_API_UPSTREAM__;   # 빌드 시 build-arg 로 치환
    proxy_pass $api_upstream;
}
```

이러면 환경 차이가 **빌드 산출물이 아니라 Nginx 설정 한 줄**로 좁혀진다. 롤백도 쉽고, 같은 이미지를 스테이징에서 검증하고 운영에 올릴 수 있다. [배포 쪽 이야기는 따로 적었다](/posts/spa-nginx-docker-deploy/).

시작할 때 이걸 알았다면 `VITE_API_BASE_URL`을 안 만들었을 것 같다. 당시엔 "환경변수로 빼는 게 좋은 습관"이라고만 생각했는데, **빼야 할 곳이 번들이 아니라 서버였다.**

## 검색 버튼을 누를 때만 조회하기

TanStack Query를 쓰면 기본적으로 **마운트되는 순간 조회가 나간다.** 그런데 업무 목록 화면은 보통 필터를 고르고 조회 버튼을 눌러야 한다. 데이터가 수만 건이라 전체 조회가 의미 없을 때도 있다.

이렇게 했다.

```ts
export function useCompanyList() {
  return useQuery({
    queryKey: ['companyList'],
    queryFn: getCompanyList,
    enabled: false,          // ← 자동 조회 끄기
  })
}
```

```tsx
const { data: companies, isLoading, refetch } = useCompanyList()

<button onClick={() => refetch()}>조회</button>
```

`enabled: false`로 자동 실행을 끄고 `refetch()`로 수동 실행한다. 동작한다. 그런데 지금 보면 **TanStack Query의 설계와 어긋나는 사용법**이다.

문제가 몇 가지 있다.

- `queryKey`에 필터가 안 들어가니 **필터가 바뀌어도 같은 캐시**를 본다
- `enabled: false`인 쿼리는 캐시 무효화나 백그라운드 재검증이 안 먹는다
- `refetch()`는 "지금 당장 다시 가져오라"는 명령이라, 캐시가 있어도 매번 네트워크를 탄다

더 맞는 방식은 **필터를 상태로 두고 queryKey에 넣는 것**이다.

```ts
// 조회 버튼을 누를 때 "확정된 필터"를 커밋한다
const [draft, setDraft] = useState(initialFilters)       // 입력 중인 값
const [applied, setApplied] = useState<Filters | null>(null)  // 조회 버튼으로 확정된 값

const { data } = useQuery({
  queryKey: ['companyList', applied],
  queryFn: () => getCompanyList(applied!),
  enabled: applied !== null,        // 확정 전에는 조회하지 않는다
})

<button onClick={() => setApplied(draft)}>조회</button>
```

`enabled`를 **"아직 조건이 안 정해졌다"는 의미로** 쓰는 것과 "자동 실행을 끄는 스위치로" 쓰는 것은 다르다. 전자는 같은 조건으로 다시 누르면 캐시가 먹고, 필터마다 캐시가 따로 쌓이고, 무효화도 정상 동작한다.

이건 당시에 몰라서 그런 것만은 아니다. **"동작하면 됐다"로 넘어간 것**이 컸다. 비슷한 패턴이 화면마다 복제되면서, 나중에 캐시 전략을 손볼 때 고칠 데가 서른 곳이 됐다.

## 폴더 구조를 두 달 만에 다시 짰다

처음에는 API 레이어를 **종류별로** 나눴다.

```
src/api/
  axiosInstance.ts
  companyServices.ts
  mgmtServices.ts
  hooks/
    companyHooks.ts
    mgmtHooks.ts
  services/
    standard/
      ManagementEntityService.ts
```

`hooks/`와 `services/`가 따로 있고, 그 아래에 또 도메인이 있고, 루트에도 서비스 파일이 흩어져 있다. 규칙이 셋 섞여 있었다.

두 달 뒤 **도메인별로** 다시 짰다. 커밋 메시지는 "폴더구조 확립", 28개 파일이 움직였다.

```
src/api/
  axiosInstance.ts
  system/
    companyServices.ts
    companyHooks.ts
  standard/
    ManagementEntityService.ts
  shared/
    sharedServices.ts
    sharedHooks.ts
```

**무엇인가(hook/service)가 아니라 무엇에 관한 것인가(도메인)로 묶었다.**

왜 이게 나았나. 기능 하나를 고칠 때 **열어야 할 폴더가 하나**가 된다. 거래처 관리 화면의 API를 고치려면 `api/system/`만 보면 되고, 거기에 서비스와 훅이 나란히 있다. 종류별로 나누면 같은 기능의 두 파일이 서로 다른 폴더에 있어서 왕복해야 한다.

파일이 적을 땐 종류별이 깔끔해 보인다. **도메인이 늘어나면 역전된다.** 임계점은 생각보다 빨리 왔다. 두 달, 화면 열 개쯤.

### 다시 짜는 비용

28개 파일을 옮기는 건 import 경로 수정이 대부분이라 금방 끝났다. 진짜 비용은 다른 데 있었다.

- 다른 사람의 작업 브랜치가 전부 충돌했다. 파일을 옮기면 git이 거의 모든 변경을 충돌로 본다
- 이 시기에 사람별 브랜치(`feature_` 접두)로 나란히 개발하고 있어서, 머지할 때 수작업이 꽤 들었다

그래서 이후로는 **구조 변경을 다른 작업과 섞지 않는 것**을 규칙으로 뒀다. 구조만 바꾸는 커밋을 먼저 넣고, 모두가 리베이스한 다음 기능을 얹는다.

나중에 레거시 프레임워크 위에서 일할 때 **"일괄 전환하지 않고 손대는 김에 이관"**이라는 전략을 쓰게 되는데, 그 판단의 뿌리가 여기 있다. 두 달 치 파일 28개를 옮기는 데 그만큼 들었으니, 200개를 한 번에 옮기면 어떻게 될지 짐작이 갔다.

## 그 시기의 협업 방식

커밋 로그를 보면 두 달간 PR이 아홉 개다. 브랜치는 사람 이니셜 기반이었다.

```
feature_a  →  develop  (PR #2, #3, #4, #6, #7)
feature_b  →  develop  (PR #5, #8, #9)
```

**사람당 브랜치 하나**를 길게 들고 가는 방식이다. 초기에는 편했다. 각자 자기 영역(화면)을 맡고 있었고 충돌이 거의 없었다.

문제는 브랜치가 길어지면서 드러났다. PR 하나에 **여러 기능이 섞여** 들어왔다. 한 줄에 기능 두세 개를 쉼표로 나열한 커밋 메시지가 그 증거다. 리뷰 단위가 "이 사람이 이번 주에 한 일" 전체가 된다.

나중에는 **작업 단위 브랜치**(`feature/equipasset-save-all`, `fix/pdfjs-worker-url`)로 바꿨다. PR 하나에 변경 하나. 리뷰가 가능해지고, 문제가 생겼을 때 되돌릴 단위도 명확해졌다.

커밋 메시지도 이때는 거칠었다. `test`, `i don't know`, `파일명 수정` 같은 게 섞여 있다. 나중에 한국어 Conventional Commits로 정리했는데, **초기에 정해두는 편이 좋았다.** git 이력은 지워지지 않고, 6개월 뒤에 "이 코드가 왜 이렇게 됐지"를 찾을 때 읽게 되는 게 그 메시지다.

## 두 달 뒤 남은 것

잘한 것부터.

- **화면 구조를 처음부터 통일한 것.** 일곱 번째 화면을 만드는 사람이 고민할 게 없었다
- **TanStack Query를 처음부터 쓴 것.** 로딩·에러·캐시를 직접 짜지 않아도 됐다
- **두 달 만에 폴더 구조를 고친 것.** 늦었다고 느꼈지만, 1년 뒤에 고치는 것보다 백 배 쌌다

아쉬운 것.

- **클라이언트 기본값을 박았다.** `Content-Type: application/json` 세 줄이 반년 뒤 하루를 먹었다
- **환경 차이를 번들에 넣었다.** 서버가 흡수해야 할 것을 빌드 시점으로 끌어왔다
- **라이브러리 설계와 어긋나게 썼다.** `enabled: false` + `refetch()`가 서른 곳에 복제됐다
- **커밋 컨벤션을 늦게 정했다.** 초기 이력이 읽히지 않는다
- **사람별 브랜치를 오래 썼다.** PR이 리뷰 단위가 아니라 주간 보고가 됐다

관통하는 게 하나 있다. 아쉬운 네 가지 모두 **그때는 아무 문제가 없었다.** 기본 헤더도, 환경변수도, `enabled: false`도 전부 멀쩡히 동작했다. 문제는 **전제가 바뀔 때** 나타났다. 파일 업로드가 생기고, 환경이 셋으로 늘고, 화면이 서른 개가 되면서.

그래서 요즘은 결정할 때 "지금 동작하는가"보다 **"이 선택이 전제하는 게 뭔가"**를 적어두려고 한다. 전제가 적혀 있으면, 전제가 바뀌는 순간 거기부터 보면 된다. 적혀 있지 않으면 증상부터 거꾸로 올라와야 하고, 그게 하루씩 걸린다.
