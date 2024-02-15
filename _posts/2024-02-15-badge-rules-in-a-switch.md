---
title: 배지 지급 조건을 switch에 박았다 — 데이터여야 했던 것
date: 2024-02-15 21:00:00 +09:00
categories: [Backend, API]
tags: [nestjs, typeorm, api-design, refactoring]
description: 리뷰 카운트가 5·10·25·50·100을 넘으면 배지를 준다. 조건을 switch 문에 전부 적었고, 배지 하나 추가하려면 배포를 해야 하는 구조가 됐다. 코드에 둘 것과 DB에 둘 것을 가르는 기준.
---

팀 프로젝트에서 멘토에게 배지를 주는 기능을 맡았다. 받은 리뷰 체크 항목(친절해요, 잘 가르쳐줘요, 깔끔해요 등)의 누적 개수가 **5, 10, 25, 50, 100**을 넘으면 해당 배지를 지급하는 규칙이었다.

## 먼저 정한 것: 언제 계산할 것인가

구현보다 먼저 정해야 했던 게 지급 시점이었다. 후보가 둘이었다.

**쓰기 시점에 같이 처리** — 리뷰가 등록될 때 카운트를 올리고 그 자리에서 배지 조건을 검사한다. 지급이 즉시 반영된다. 대신 리뷰 등록 요청이 배지 로직까지 책임지게 되고, 배지 쪽이 느려지거나 실패하면 리뷰 등록이 영향을 받는다.

**조회 시점에 계산** — 내 배지를 조회할 때 카운트를 보고 미획득 배지를 찾아 지급한다. 쓰기 경로가 가벼워진다. 대신 조회가 쓰기 작업을 하게 된다.

프론트와 상의해서 **게시물·댓글 등록은 먼저 처리하고 배지 로직을 뒤에 돌리는 쪽**으로 정했다. 사용자가 글을 쓰는 동작이 배지 때문에 느려지면 안 된다는 게 이유였다. 조회 쪽에서도 미획득분을 확인해 채워주는 흐름을 같이 뒀다.

이 결정 자체는 지금도 맞다고 생각한다. 문제는 그 다음이었다.

## 조건을 switch에 적었다

```ts
async checkUserBadges(userId: number): Promise<any> {
  // 1. 내 뱃지 확인
  const userBadges = await this.userBadgeRepository.findUserBadges(userId);

  // 2. 유저의 리뷰 카운트 불러오기
  const mentorReviewCount =
    await this.mentorReviewCountService.findOneMentorReviewChecklistCountOrFail(userId);

  // 3. 뱃지 리스트 DB 정보 불러오기
  const badgeList = await this.userBadgeRepository.getBadgeList();
  const newBadges = [];

  for (const badge of badgeList) {
    // 예외처리 - 이미 내 뱃지에 있는 case 건너뛰기
    if (!userBadges.some((b) => b.badgeId === badge.id)) {
      let acquisition = false;

      switch (badge.id) {
        case 1:  acquisition = mentorReviewCount.isKindnessCount >= 5;   break;
        case 2:  acquisition = mentorReviewCount.isKindnessCount >= 10;  break;
        case 3:  acquisition = mentorReviewCount.isKindnessCount >= 25;  break;
        case 4:  acquisition = mentorReviewCount.isKindnessCount >= 50;  break;
        case 5:  acquisition = mentorReviewCount.isKindnessCount >= 100; break;
        case 6:  acquisition = mentorReviewCount.isGoodWorkCount >= 5;   break;
        // ... 항목 종류 × 5단계만큼 계속
      }
      ...
    }
  }
}
```

항목이 일곱 종류쯤 됐으니 `case`가 서른 개 가까이 늘어섰다. 작성하면서 나도 이상하다고 느꼈는지, 코드에 이런 주석을 남겨 뒀다.

```ts
//아래 switch 문 각자의 역할별로 나누기
```

**"나중에 쪼개자"고 적어놓고 그대로 머지했다.** 그 주석은 결국 안 지워졌다.

## 무엇이 잘못됐나

배지 목록은 이미 DB에 있었다. `getBadgeList()`로 불러오고 있다. 그런데 **그 배지를 언제 주는지는 코드에 있었다.** 데이터의 절반만 DB에 있는 셈이다.

이 구조에서 배지를 하나 추가하려면 이렇게 된다.

1. `badge_list` 테이블에 행 추가
2. `switch`에 `case` 추가
3. 빌드, 배포

**기획에서 배지 하나 늘리자고 하면 배포가 필요하다.** 그리고 `case`의 숫자가 배지 테이블의 `id`에 묶여 있다. 배지 순서를 바꾸거나 중간에 하나를 지우면 `case` 번호와 어긋난다. 컴파일러는 아무 말도 안 해준다. `switch`에 없는 `id`가 오면 `acquisition`이 `false`로 남아 조용히 지급이 안 된다.

지급 조건은 **배지의 속성**이다. 이름, 아이콘과 같은 자리에 있어야 했다.

```
badge_list
  id | name | icon | target_field        | threshold
  1  | ...  | ...  | is_kindness_count   | 5
  2  | ...  | ...  | is_kindness_count   | 10
  6  | ...  | ...  | is_good_work_count  | 5
```

그러면 서비스는 이렇게 줄어든다.

```ts
for (const badge of badgeList) {
  if (userBadges.some((b) => b.badgeId === badge.id)) continue;
  if (mentorReviewCount[badge.targetField] >= badge.threshold) {
    newBadges.push(badge);
  }
}
```

배지 추가는 행 하나 넣는 일이 되고, `case` 번호와 `id`가 어긋날 일도 없다.

## 잘한 것 하나

이미 가진 배지를 건너뛰는 처리는 처음부터 넣었다.

```ts
if (!userBadges.some((b) => b.badgeId === badge.id)) { ... }
```

이게 없으면 조회할 때마다 같은 배지가 다시 지급되거나, 유니크 제약에 걸려 에러가 난다. 지급 로직은 **여러 번 돌아도 결과가 같아야 한다.** 조회 시점에 지급을 겸하는 구조에서는 특히 그렇다.

## 남은 것

- **규칙의 일부만 DB에 두면 가장 나쁘다.** 목록은 DB, 조건은 코드. 이러면 둘을 같이 봐야 전체가 보이는데 같이 볼 방법이 없다.
- **`case`가 DB의 `id`를 가리키면 그건 숨은 외래키다.** 컴파일러가 못 지켜주고, 어긋나도 에러 없이 조용히 틀린다.
- **"나중에 쪼개자"는 주석은 쪼개지지 않는다.** 그 주석을 쓰고 있다면 지금이 쪼갤 때다.
- 지급·적립처럼 여러 번 호출될 수 있는 로직은 중복 지급을 막는 조건을 처음부터 넣는다.
- 반대로 **기능 자체가 맞는지 먼저 정한 건 잘한 일이었다.** 쓰기 경로를 가볍게 두기로 한 결정은 구현을 어떻게 짜든 유효했다.
