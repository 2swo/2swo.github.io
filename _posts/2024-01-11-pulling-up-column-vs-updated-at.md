---
title: 끌어올리기를 updated_at으로 할까, 컬럼을 새로 팔까
date: 2024-01-11 21:00:00 +09:00
categories: [Backend, Database]
tags: [mysql, typeorm, api-design]
description: 게시글 끌어올리기 기능을 만들면서 기존 updated_at을 쓸지 전용 컬럼을 추가할지 고민했다. 전용 컬럼으로 간 이유와, nullable timestamp로 둔 것이 나중에 어떤 이득을 줬는지.
---

중고거래 앱의 "끌어올리기" 같은 기능을 만들어야 했다. 게시글을 목록 위로 다시 올리는 것.

구현은 간단해 보였다. **정렬 기준이 될 시각을 갱신하면 된다.** 그런데 그 시각을 어디에 둘지에서 한참 고민했고, 그 고민을 이슈에 적어뒀다.

> 끌어올리기를 `update_at`으로 할까 고민을 많이 했는데, 하나 더 추가해서 그걸로 판단하는 게 훨씬 좋을 것 같다고 판단되었습니다. **각자 자신의 기능을 해야지**..라는 생각이 들어 새로 만들고, API 추가하겠습니다

짧은 글이지만, 지금도 비슷한 결정을 할 때마다 떠올리는 판단이라 정리해 둔다.

## 선택지 둘

게시글 테이블에는 이미 `updated_at`이 있었다. 정렬에 쓸 수 있는 시각이 이미 있는 셈이다.

**① `updated_at`을 갱신한다**

```ts
board.head = board.head          // 아무거나 건드려서
await repository.save(board)     // updated_at 이 자동 갱신되게
```

컬럼을 추가할 필요가 없다. 마이그레이션도 필요 없다. 목록 정렬은 이미 `updated_at` 기준이면 그대로 동작한다.

**② 전용 컬럼을 추가한다**

```ts
@Column('timestamp', {
  name: 'pulling_up',
  nullable: true,
  comment: '도와주세요 게시글 끌어올리기 일시',
})
pullingUp: Date | null;
```

마이그레이션이 필요하고, 정렬 기준도 따로 넣어야 한다.

②로 갔다.

## 왜 ②인가

### `updated_at`은 내가 쓰는 값이 아니다

가장 큰 이유. `updated_at`은 **ORM이나 DB가 자동으로 관리하는 값**이다.

```ts
@UpdateDateColumn({ type: 'timestamp', name: 'updated_at' })
updatedAt: Date;
```

이 컬럼의 의미는 "이 행이 마지막으로 바뀐 시각"이다. 그리고 **행이 바뀌는 경로는 끌어올리기 하나가 아니다.**

- 사용자가 제목의 오타를 고치면 → 갱신된다
- 카테고리를 바꾸면 → 갱신된다
- 관리자가 신고 처리로 뭔가 건드리면 → 갱신된다
- 나중에 어떤 배치가 컬럼 하나를 보정하면 → 갱신된다

`updated_at`을 끌어올리기 시각으로 쓰면, **위 전부가 "끌어올리기"가 된다.** 오타 하나 고쳤는데 글이 목록 맨 위로 올라간다. 끌어올리기에 횟수 제한이나 쿨다운을 걸고 싶어도 걸 수가 없다. 무엇이 끌어올림이고 무엇이 단순 수정인지 구분할 방법이 없기 때문이다.

반대도 문제다. 끌어올리기를 하면 `updated_at`이 바뀌니까, **"이 글이 마지막으로 수정된 게 언제인가"를 알 수 없게 된다.** 감사 정보가 오염된다.

이게 이슈에 적은 "각자 자신의 기능을 해야지"의 뜻이었다. 한 컬럼이 **"행 변경 시각"과 "사용자가 끌어올린 시각"** 두 가지 의미를 동시에 가지면, 둘 중 어느 쪽도 믿을 수 없게 된다.

### 되돌릴 수 없다

`updated_at`으로 구현했다가 나중에 분리하려면 **데이터를 복구할 방법이 없다.** 과거의 어떤 `updated_at`이 끌어올리기였고 어떤 게 수정이었는지 기록이 남아 있지 않다.

반대 방향은 쉽다. 전용 컬럼을 뒀다가 "그냥 `updated_at` 쓸걸" 싶으면 컬럼을 지우면 그만이다. **되돌리기 쉬운 쪽을 고르는 게** 확신이 없을 때의 기본값이라고 생각한다.

## `nullable timestamp`로 둔 것

타입 선택도 생각할 거리가 있었다. 떠오른 선택지는 셋이었다.

| 타입 | 표현할 수 있는 것 |
|---|---|
| `boolean is_pulled_up` | 끌어올려졌는지 여부만 |
| `timestamp NOT NULL DEFAULT now()` | 시각. 단 "끌어올린 적 없음"을 표현 못 함 |
| `timestamp NULL` | 시각 + "끌어올린 적 없음" |

세 번째로 갔다. 이게 꽤 이득이 됐다.

**`NULL`이 "끌어올린 적 없음"을 뜻한다.** 그래서 필터가 자연스럽다.

```sql
WHERE pulling_up IS NOT NULL      -- 끌어올려진 글만
ORDER BY pulling_up DESC          -- 최근에 끌어올린 순
```

`boolean`이었다면 "언제 올렸는지"를 잃는다. 그러면 끌어올려진 글들 사이의 순서를 매길 수 없고, 쿨다운("24시간에 한 번")도 계산할 수 없다.

`NOT NULL DEFAULT now()`였다면 **모든 글이 끌어올려진 상태로 태어난다.** "끌어올려진 글만 보기" 필터가 전부를 반환한다.

> 상태를 나타내는 컬럼을 만들 때 **`boolean`보다 `nullable timestamp`가 대개 낫다.** 같은 질문("그랬는가?")에 답하면서 "언제?"까지 답한다. `NULL`이 "아직 아님"이 되니 상태 하나를 공짜로 얻는다.
{: .prompt-tip }

실제로 이 패턴이 프로젝트에서 재사용됐다. 나중에 "인기 글" 기능이 생겼을 때도 `boolean`이 아니라 `popular_at` 시각 컬럼으로 들어갔고, 같은 방식으로 필터링됐다.

## API는 PATCH로

엔드포인트는 이렇게 만들었다.

```ts
@Patch(':boardId/pulling-up')
pullingUpHelpMeBoard(
  @GetUserId() userId: number,
  @Param('boardId') boardId: number,
) {
  return this.helpMeBoardService.pullingUpHelpMeBoards(userId, boardId);
}
```

```ts
async pullingUpHelpMeBoards(userId: number, boardId: number) {
  const board = await this.repository.findOneOrFail(boardId);

  if (board.userId !== userId) {
    throw new ForbiddenException('본인 게시글만 끌어올릴 수 있습니다.');
  }

  board.pullingUp = new Date();
  await this.repository.pullingUpHelpMeBoard(board);
}
```

**`PATCH`인 이유**는 리소스의 일부를 바꾸기 때문이다. `POST`는 새 리소스를 만들거나 그 외 동작에, `PUT`은 전체 교체에 쓴다. 끌어올리기는 기존 게시글의 컬럼 하나를 갱신하는 것이니 `PATCH`가 맞다.

소유권 검사가 들어간 건 당연해 보이지만, **처음 구현에는 없었다.** 커밋 로그를 보면 `refactor(#101) 예외처리`가 나흘에 걸쳐 네 번 들어가 있다.

```
2024-01-11 refactor(#101) 예외처리
2024-01-11 refactor(#101) 예외처리
2024-01-12 refactor(#101) 예외처리
```

같은 제목의 커밋이 반복된다는 건 **예외 경우를 하나씩 뒤늦게 발견했다**는 뜻이다. 남의 글을 끌어올리는 경우, 없는 글 번호를 넣는 경우, 삭제된 글인 경우.

지금이라면 **기능을 만들기 전에 "이 API가 거부해야 하는 경우"를 먼저 적을** 것 같다. 목록으로 적어두면 네 번에 나눠 발견하지 않는다.

- 본인 글이 아닌 경우 → 403
- 존재하지 않는 글 → 404
- 삭제된 글 → 404
- (나중에 필요하면) 쿨다운 중 → 429

마지막 항목이 특히 그렇다. 전용 컬럼으로 만들어뒀으니 **지금 구조에서 쿨다운을 넣는 건 조건 하나 추가하는 일**이다.

```ts
const COOLDOWN_HOURS = 24

if (board.pullingUp
    && Date.now() - board.pullingUp.getTime() < COOLDOWN_HOURS * 3600_000) {
  throw new HttpException('하루에 한 번만 끌어올릴 수 있습니다.', 429)
}
```

`updated_at`으로 구현했다면 이 코드를 쓸 수 없다. 마지막 변경이 끌어올리기였는지 오타 수정이었는지 모르니까.

## 정리

작은 결정이었지만 남은 게 분명하다.

- **시스템이 관리하는 컬럼(`created_at`, `updated_at`)에 업무 의미를 얹지 않는다.** 그 컬럼이 바뀌는 경로를 전부 통제할 수 없기 때문이다
- **한 컬럼이 두 가지를 뜻하면 둘 다 믿을 수 없게 된다**
- **되돌리기 쉬운 쪽을 고른다.** 컬럼을 추가했다 지우는 건 쉽고, 섞어 쓴 데이터를 분리하는 건 불가능하다
- **상태 컬럼은 `boolean`보다 `nullable timestamp`.** "그랬는가"와 "언제"를 같이 답하고, `NULL`이 "아직"이 된다
- **거부해야 할 경우를 먼저 목록으로 적는다.** 안 적으면 `예외처리` 커밋이 네 번 생긴다

"컬럼 하나 추가하는 게 과한가" 싶을 때가 있는데, 대개 과하지 않았다. 테이블에 컬럼 하나 더 있는 비용보다, **의미가 섞인 컬럼 하나를 나중에 풀어내는 비용**이 훨씬 컸다.
