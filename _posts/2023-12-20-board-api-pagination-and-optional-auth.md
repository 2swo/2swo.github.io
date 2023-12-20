---
title: 게시판 API를 만들며 정한 것들 — 페이지네이션, 선택적 인증, 그리고 관계를 네 군데 빠뜨린 날
date: 2023-12-20 20:00:00 +09:00
categories: [Backend, API]
tags: [nestjs, typeorm, api-design, troubleshooting]
description: 게시판 CRUD를 만들면서 페이지네이션 응답 모양과 비로그인 조회를 정했다. 한 달 뒤 카테고리 필터가 붙자 쿼리 메서드가 전부 두 벌이 됐고, 관계 하나를 네 군데에서 빠뜨려 이미지가 통째로 안 나갔다.
---

팀 프로젝트에서 게시판 두 종류의 API를 맡았다. CRUD 자체는 금방이었다. 시간을 쓴 건 **응답 모양을 정하는 쪽**이었고, 비용을 치른 건 **나중에 필터가 붙었을 때**였다.

## 목록 응답에 total을 같이 넣었다

목록은 페이지네이션이 필요했다. 응답을 이렇게 정했다.

```ts
@Get('')
@ApiGetPageBoards()
findPageMentorBoards(
  @Query('page') page = 1,
  @Query('limit') limit = 30,
): Promise<{ data: PageByMentorBoardResponseDTO[]; total: number }> {
  return this.mentorBoardService.findPagedMentorBoards(page, limit);
}
```

정한 것 세 가지다.

**기본값을 서버가 들고 있는다.** `page = 1`, `limit = 30`. 쿼리를 안 보내도 동작한다. 프론트에서 첫 요청을 짤 때 파라미터를 몰라도 되고, 나중에 기본 개수를 바꿀 때 서버만 고치면 된다.

**`data`와 `total`을 같이 돌려준다.** 목록만 주면 프론트가 전체 개수를 알 수 없어 페이지 버튼을 그릴 수 없다. 개수를 따로 요청하게 만들면 왕복이 두 번이 되고 그 사이에 데이터가 바뀔 수 있다.

**배열을 그대로 최상위에 두지 않는다.** `[...]` 로 응답하면 나중에 메타데이터를 붙일 자리가 없다. 객체로 감싸두면 필드를 추가해도 기존 클라이언트가 안 깨진다.

## 상세 조회는 로그인을 선택으로

상세 조회에서 고민이 생겼다. 비로그인 사용자도 글을 볼 수 있어야 하는데, 로그인한 사용자에게는 추가 정보를 줘야 했다.

가드를 걸면 비로그인이 막히고, 안 걸면 로그인 정보를 알 수 없다. 그래서 통과는 시키되 토큰이 있으면 해석하는 가드를 따로 썼다.

```ts
@Get('/unit')
@UseGuards(JwtOptionalGuard)
@ApiGetOneMentorBoard()
```

경로도 `/:id` 대신 `/unit`에 쿼리로 받았다. 이건 그때 프론트와 맞춰 정한 것인데, 지금 다시 하면 `/:id`로 갈 것 같다. REST 관례를 벗어나면 문서를 읽는 사람이 한 번 더 생각해야 한다.

당시 컨트롤러에는 이런 주석이 남아 있다.

```ts
@Get('') // 이부분은 아직 프론트랑 상의중입니다
```

합의 안 된 걸 합의 안 됐다고 적어둔 건 잘한 일이라고 생각한다. 코드에 적어두면 리뷰에서 걸린다.

## 한 달 뒤, 카테고리 필터가 붙었다

카테고리별로 게시판과 멘토 목록을 가져오는 요구가 들어왔다. 세 군데에 똑같이 붙여야 했다. 멘토 게시판 목록, 도움요청 게시판 목록, 멘토 유저 목록.

`find` 옵션으로 짜 두었던 레포지토리는 이렇게 됐다.

```ts
async findPageByMentors(skip, limit): Promise<User[]> {
  return await this.entityManager.find(User, {
    relations: ['userImage', 'userIntro'],
    skip, take: limit,
  });
}

async findCategoryIdByMentors(skip, limit, activityCategoryId): Promise<User[]> {
  return await this.entityManager.find(User, {
    relations: ['userImage', 'userIntro'],
    where: { activityCategoryId },
    skip, take: limit,
  });
}
```

개수 세는 메서드도 똑같이 두 벌이 됐다.

```ts
async findIsMentors(): Promise<number> { ... }
async findCategoryIdByIsMentors(categoryId): Promise<number> { ... }
```

**조건 하나가 늘 때마다 메서드가 두 배가 되는 구조**였다. 필터가 두 개가 되면 네 벌이다. `where`를 인자로 받거나 쿼리 빌더로 조건을 쌓았어야 했는데, `find` 옵션이 간단해서 그대로 밀고 간 결과다.

이 작업 하나에 파일 15개를 건드렸다.

## 그리고 관계를 네 군데에서 빠뜨렸다

다음 날 핫픽스를 올렸다. 바꾼 건 네 줄이다.

```diff
-      relations: ['user', 'user.userImage'],
+      relations: ['user', 'user.userImage', 'helpMeBoardImages'],
-      relations: ['user', 'user.userImage'],
+      relations: ['user', 'user.userImage', 'mentorBoardImages'],
-      relations: ['user', 'user.userImage'],
+      relations: ['user', 'user.userImage', 'mentorBoardImages'],
-      relations: ['user', 'user.userImage'],
+      relations: ['user', 'user.userImage', 'mentorBoardImages'],
```

게시글에 이미지가 하나도 안 실려 나갔다. 에러는 없었다. **`relations`에 안 적으면 TypeORM은 그 관계를 조용히 비워서 돌려준다.** 응답은 200이고, 필드가 그냥 없거나 빈 배열이다.

네 군데에서 똑같이 빠진 이유는 분명하다. 비슷한 쿼리 메서드를 복사해서 늘려왔기 때문이다. 위에서 적은 "조건마다 메서드가 두 배" 구조가 그대로 사고로 이어졌다. **복사해서 만든 코드는 복사해서 틀린다.**

같은 PR에서 `console.log`도 하나 지웠다. 디버깅하다 남긴 것이다.

## 남은 것

- 목록 응답은 `{ data, total }`처럼 객체로 감싸고 기본값은 서버가 들고 있는다.
- 공개 조회에 로그인 정보가 필요하면 막는 가드 대신 **통과시키되 해석하는 가드**를 쓴다.
- **`find` 옵션은 조건이 하나일 때만 편하다.** 조건이 늘 전망이 있으면 처음부터 조건을 조립할 수 있게 짠다. 메서드가 조합마다 생기기 시작하면 이미 늦었다.
- **관계 누락은 500이 아니라 200으로 나타난다.** 빈 배열이 정상인지 누락인지 응답만 봐서는 모른다. 목록 응답에 관계가 들어가는 엔드포인트는 테스트에서 "비어 있지 않음"을 확인해야 한다.
