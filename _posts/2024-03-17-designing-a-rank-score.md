---
title: 랭크 점수를 하루에 네 번 바꿨다
date: 2024-03-17 22:00:00 +09:00
categories: [Backend, API]
tags: [nestjs, typeorm, api-design, troubleshooting]
description: 멘토 평판 점수를 만드는 데 코드보다 가중치를 정하는 일이 어려웠다. 하루 동안 공식을 네 번 바꾸고 활동량 지표를 넣었다 뺀 기록, 그리고 그 사이에 밟은 NestJS 주입 실수.
---

멘토에게 랭크 점수를 매기는 기능을 맡았다. 리뷰 체크리스트(친절했다, 정확했다, 답답했다 같은 항목)가 이미 카운터 테이블로 집계되고 있었고, **그 카운트를 점수로 환산하는 부분**이 내 몫이었다.

코드는 금방 나왔다. 그런데 **가중치를 정하는 데 하루를 썼다.** 커밋 로그를 보면 그날 공식이 네 번 바뀌었다.

## 시작: 긍정 1점, 부정 -5점

처음 공식은 이랬다.

```ts
const score =
  mentorReviewCount.isGoodWorkCount * 1 +
  mentorReviewCount.isClearCount * 1 +
  mentorReviewCount.isQuickCount * 1 +
  mentorReviewCount.isAccurateCount * 1 +
  mentorReviewCount.isKindnessCount * 1 +
  mentorReviewCount.isInformativeCount * 1 +
  mentorReviewCount.isUnderstandWellCount * 1 -
  mentorReviewCount.isBadCount * 5 -
  mentorReviewCount.isStuffyCount * 5;
```

긍정 항목 일곱 개는 각 1점, 부정 항목 둘은 각 -5점.

**부정에 가중치를 크게 둔 건 의도적이었다.** 서비스 성격상 "나쁜 경험"의 신호가 더 중요하다고 봤다. 긍정 리뷰는 관성적으로 눌리기 쉽고, 부정은 실제로 불편했을 때 눌린다는 가정이었다.

문제는 **이 공식이 음수로 쉽게 떨어진다**는 것이다. 리뷰 10개 중 긍정 9개에 부정 1개면 `9 - 5 = 4`. 부정이 둘이면 `8 - 10 = -2`. 랭크가 음수인 멘토를 어떻게 보여줄 것인가에 답이 없었다.

## 1차 변경: 활동량을 더했다

리뷰만으로는 신규 멘토의 점수가 0에 머문다. 리뷰를 받으려면 활동을 해야 하는데, 활동 자체는 점수에 반영되지 않으니 **처음 들어온 사람이 영영 아래에 머무는** 구조였다.

그래서 활동량 지표를 더했다.

```ts
const score =
  /* ... 리뷰 항목 ... */ +
  totalCount.badgeCount * 2 +
  totalCount.mentorBoardCount * 2 +
  totalCount.helpYouCommentCount * 1;
```

배지, 작성한 멘토 게시글, 남긴 답변 댓글을 각각 더했다.

## 2차 변경: 활동량을 뺐다

같은 날 이걸 되돌렸다. 커밋 메시지가 `modify(#349) delete totalcount`다.

```ts
// const totalCount =
//   await this.totalCountService.getMentorBoardAndReviewAndBadgeCount(userId);
```

이유는 **지표의 성격이 달랐기 때문**이다.

리뷰 카운트는 **남이 평가한 것**이다. 게시글 수와 댓글 수는 **내가 한 것**이다. 둘을 한 점수에 더하면 이런 일이 생긴다.

- 글만 많이 쓰면 점수가 오른다. 글의 질과 무관하게
- 리뷰가 나쁜 멘토도 활동량으로 그걸 상쇄할 수 있다
- **"좋은 멘토"가 "부지런한 멘토"로 바뀐다**

랭크의 목적은 "이 사람에게 도움을 받아도 되는가"를 보여주는 것이었다. 활동량은 그 질문에 답하지 않는다. 심지어 **점수를 올리려고 의미 없는 글을 양산하는 유인**을 만든다.

그래서 평판 점수에서는 뺐다. 활동량은 "이번 주 활발한 멘토" 같은 **다른 지표**로 보여주는 게 맞다고 정리했다.

> 하나의 점수에 **성격이 다른 지표를 섞으면** 그 점수가 무엇을 뜻하는지 아무도 설명할 수 없게 된다. 특히 "남이 평가한 것"과 "내가 한 것"은 섞으면 안 된다. 후자는 사용자가 직접 늘릴 수 있기 때문이다.
{: .prompt-warning }

## 3차 변경: 기본 점수와 스케일

마지막으로 점수 체계를 다시 짰다.

```ts
const baseRank = 15;   // 기본 점수

const rank =
  mentorReviewCount.isGoodWorkCount * 8 +
  mentorReviewCount.isClearCount * 8 +
  mentorReviewCount.isQuickCount * 8 +
  mentorReviewCount.isAccurateCount * 8 +
  /* ... */
```

두 가지가 바뀌었다.

**기본 점수 15점을 줬다.** 리뷰가 하나도 없는 신규 멘토가 0점이 아니라 15점에서 시작한다. 활동량을 더하는 대신 **출발선을 올려서** 신규 진입 문제를 풀었다. 활동량과 달리 기본 점수는 **사용자가 조작할 수 없다.**

**가중치를 1에서 8로 올렸다.** 긍정 8점, 부정은 그대로 -5점. 이러면 긍정과 부정의 관계가 뒤집힌다. 이전에는 부정 하나가 긍정 다섯을 지웠는데, 이제는 긍정 하나가 부정 하나보다 크다.

이건 **정책을 바꾼 것**이다. "나쁜 신호를 강하게 반영한다"에서 "좋은 경험을 쌓으면 회복할 수 있다"로. 당시 팀에서 "한 번의 나쁜 리뷰로 멘토가 영구히 낮은 랭크에 갇히는 건 과하다"는 이야기가 있었다.

지금 보면 **1에서 8로 간 폭이 좀 거칠다.** 긍정 항목이 일곱 개나 되니 리뷰 하나에 여러 항목이 체크되면 한 번에 수십 점이 오른다. 정규화(예: 리뷰 개수로 나눈 평균)를 고려하지 않아서, **리뷰를 많이 받은 사람이 무조건 위**인 구조다. 그러면 신규 진입 문제가 다시 생긴다. 기본 점수로 부분적으로만 막은 셈이다.

## 그 사이에 밟은 것들

### 엔티티를 서비스처럼 주입했다

첫 커밋에서 이렇게 썼다.

```ts
import { MentorReviewChecklistCount } from '@src/entities/MentorReviewChecklistCount';

@Injectable()
export class UserRankingService {
  constructor(
    private readonly userRankingRepository: UserRankingRepository,
    private readonly mentorReviewCountService: MentorReviewChecklistCount,  // ❌
  ) {}
```

**엔티티 클래스를 DI로 주입했다.** 변수명은 `...Service`인데 타입은 엔티티다.

TypeScript 입장에서는 멀쩡해 보인다. 클래스니까 타입으로 쓸 수 있고, 컴파일도 된다. 런타임에 NestJS가 그 프로바이더를 찾지 못해 터진다.

```
Nest can't resolve dependencies of the UserRankingService (..., ?).
Please make sure that the argument MentorReviewChecklistCount at index [1]
is available in the UserRankingService context.
```

바로 다음 커밋에서 서비스로 교체했다.

```ts
import { MentorReviewChecklistCountsService } from '@src/total-count/services/mentor-review-checklist-counts.service';
// ...
    private readonly mentorReviewCountService: MentorReviewChecklistCountsService,  // ✅
    private readonly totalCountService: TotalCountService,
```

왜 이런 실수가 나왔냐면, **엔티티와 서비스의 이름이 거의 같았기** 때문이다. `MentorReviewChecklistCount`(엔티티)와 `MentorReviewChecklistCountsService`(서비스). IDE 자동완성에서 앞의 것이 먼저 떴다.

지금이라면 엔티티 import 경로(`@src/entities/...`)와 서비스 경로(`@src/*/services/...`)가 다르다는 걸 단서로 삼을 것 같다. **DI 생성자에 `entities/` 경로가 import 돼 있으면 거의 확실히 틀린 것**이다.

### 오타가 메서드 이름에 박혀 있었다

```ts
getMentorBoardAndReivewAndBadgeCount(userId: number)   // Reivew
```

`Review`가 `Reivew`로 적혀 있었다. 처음엔 오타 그대로 호출해 쓰다가, 같은 날 리포지토리와 서비스 양쪽을 함께 고쳤다.

**오타를 발견했을 때 바로 고치는 게 맞다.** 두 군데뿐일 때는 2분이지만, 다른 사람이 그 이름으로 코드를 쓰기 시작하면 고치는 비용이 급격히 는다. 그리고 이런 이름은 검색이 안 돼서 **"분명 있는데 못 찾는"** 상황을 만든다.

### 조회인데 POST로 만들었다

```ts
@Post(':userId/rank')
getUserRank(@Param('userId') userId: number) {
  return this.userRankingService.checkUserRank(userId);
}
```

**메서드는 `POST`, 이름은 `getUserRank`.** 어긋나 보이지만 실제 동작은 조회가 아니다. 점수를 계산하고 **그 결과를 저장한다.**

```ts
async checkUserRank(userId: number) {
  const myRank = await this.userRepository.getUserRank(userId);
  const mentorReviewCount = await this.mentorReviewCountService.findOneOrFail(userId);

  const rank = /* ... 점수 계산 ... */;

  const newRank = await this.userRepository.updateMyRank(userId, rank);   // 저장

  return [myRank, newRank];
}
```

부수효과가 있으니 `POST`는 맞다. 문제는 **이름이 `get`이라 호출하는 쪽이 조회로 착각한다**는 것이다. 프론트가 화면 진입마다 부르면 그때마다 DB 쓰기가 일어난다.

그리고 반환이 `[myRank, newRank]` 배열이다. 순서로 의미를 구분하는 형태라 쓰는 쪽에서 `result[0]`, `result[1]`이 된다.

```ts
return { previousRank: myRank, currentRank: newRank }   // 이게 나았다
```

반환 타입도 `Promise<any>`였다. 같은 날 `refactor(#349) return type` 커밋으로 정리하긴 했는데, 애초에 `any`로 시작한 게 문제였다. **`any`는 "나중에 정하자"의 다른 말**이고, 나중은 잘 오지 않는다.

## 랭크를 어디에 저장할 것인가

작업 중에 저장 위치를 한 번 바꿨다.

처음에는 랭킹 전용 테이블에서 읽었다.

```ts
const myRank = await this.userRankingRepository.getMyRank(userId);
```

이걸 사용자 테이블의 `rank` 컬럼으로 바꿨다.

```ts
const myRank = await this.userRepository.getUserRank(userId);
```

이유는 **두 테이블의 성격이 달랐기** 때문이다. 랭킹 테이블은 "상위 10명"을 담는 **랭킹 보드용**이고, 사용자의 개인 랭크는 프로필이나 목록 어디서나 함께 조회된다. 랭킹 보드에 없는 사람(상위 10명 밖)의 랭크를 랭킹 테이블에서 찾으면 없다.

즉 **"전체 순위표"와 "이 사람의 점수"는 다른 데이터**였다. 전자는 주기적으로 갱신되는 읽기 전용 스냅샷이고, 후자는 사용자의 속성이다.

다만 사용자 테이블에 점수를 비정규화해 두면 **갱신 타이밍이 문제**가 된다. 리뷰가 달릴 때마다 다시 계산할 것인가, 조회할 때 계산할 것인가, 주기적으로 돌 것인가. 우리는 "조회(라고 쓰고 계산이라고 읽는) API를 부를 때" 갱신하는 쪽으로 갔는데, 그래서 위의 `POST` 문제가 생겼다.

지금이라면 **점수 계산을 이벤트나 배치로 분리**했을 것 같다. 리뷰가 등록될 때 해당 멘토의 점수만 다시 계산하거나, 주기적으로 일괄 갱신하거나. 읽기 API는 저장된 값을 돌려주기만 하게.

## 정리

하루 동안 공식을 네 번 바꾸면서 남은 것.

- **점수 설계는 코드 문제가 아니라 제품 문제다.** 구현은 30분, 가중치 합의가 하루였다
- **성격이 다른 지표를 한 점수에 섞지 않는다.** 특히 "남이 평가한 것"과 "내가 한 것"
- **사용자가 직접 늘릴 수 있는 지표는 점수에 넣을 때 조심한다.** 그 지표를 늘리는 행동이 곧 유인이 된다
- **신규 진입 문제는 활동량이 아니라 기본 점수로 푸는 쪽이 안전하다**
- **엔티티와 서비스 이름이 비슷하면 DI에서 섞인다.** 생성자에 `entities/` import가 있으면 의심한다
- **부수효과가 있는 엔드포인트에 `get` 이름을 쓰지 않는다**
- **반환은 배열 말고 이름 있는 객체로.** `Promise<any>`로 시작하지 않는다

제일 크게 배운 건 마지막 변경에서였다. 긍정 가중치를 1에서 8로 올린 건 **버그 수정이 아니라 정책 결정**이었다. "한 번의 나쁜 리뷰로 영구히 갇히게 할 것인가"는 코드가 답할 수 있는 질문이 아니었고, 그걸 팀과 이야기해서 정한 뒤에야 숫자가 나왔다. 그런데 그 결정의 근거는 **커밋 메시지에도 코드 주석에도 안 남겼다.** `modify(#349) modify rank`라고만 적혀 있다.

숫자만 남고 이유가 안 남으면, 다음 사람은 그 숫자를 **고쳐도 되는지 알 수 없다.** 지금은 이런 상수 옆에 왜 그 값인지를 적으려고 한다.
