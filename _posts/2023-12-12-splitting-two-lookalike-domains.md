---
title: 닮았다고 한 폴더에 넣었다가 둘로 쪼갠 이야기
date: 2023-12-12 21:30:00 +09:00
categories: [Architecture, Design]
tags: [nestjs, api-design, refactoring, swagger]
description: 게시판 두 종류가 CRUD가 똑같아 보여서 한 모듈에 넣었다. 요구사항이 갈라지기 시작하자 컨트롤러·서비스·레포지토리·DTO를 순서대로 쪼개야 했다. 언제 묶고 언제 나눌지에 대한 기록.
---

팀 프로젝트에 게시판이 두 종류 있었다. 멘토가 올리는 글과, 도움을 요청하는 글. 처음 설계할 때 둘을 비교해 보니 필요한 게 똑같았다.

- 생성, 수정, 삭제, 목록, 상세
- 작성자 연결
- 카테고리 연결
- 이미지 첨부

그래서 한 모듈에 넣었다.

```
src/boards/
├─ controllers/Boards.controller.ts
├─ services/Boards.service.ts
├─ repository/boards.repository.ts
└─ dto/  boards.response.dto.ts
         boards.one.response.dto.ts
```

이름에 `Boards`라는 복수형을 쓴 건 **두 게시판을 다 담겠다는 뜻**이었다. 지금 보면 그 복수형이 경고였다.

## 갈라지기 시작한 지점

얼마 지나지 않아 요구사항이 벌어졌다.

멘토 게시판에는 카테고리별 조회가 붙었다. 도움 요청 게시판에는 끌어올리기가 붙었다. 응답에 담아야 할 필드가 서로 달라졌고, 한쪽에만 필요한 권한 처리가 생겼다.

공유 서비스 하나에서 이걸 다 처리하려니 메서드가 이렇게 생기기 시작했다.

```ts
findPagedBoards(page, limit)        // 어느 게시판?
```

호출하는 쪽에서 게시판 종류를 넘기고, 서비스 안에서 분기하고, 응답 DTO는 두 게시판의 필드를 합집합으로 들고 있는 모양이 됐다. **합집합 DTO는 어느 쪽에서 봐도 반은 거짓말이다.** 멘토 게시판 응답을 받았는데 끌어올리기 관련 필드가 `null`로 들어 있는 식이다.

## 1차: 컨트롤러·서비스·레포지토리를 쪼갰다

먼저 입구부터 나눴다.

```
controllers/  mentor.board.controller.ts
              help.me.boards.controller.ts
services/     mentor.board.service.ts
              help.me.board.service.ts
repository/   mentor.boards.repository.ts
```

이름도 같이 바꿨다. 범용으로 지어둔 것들이 전부 한쪽을 가리키게 됐다.

```diff
-import { BoardResponseDTO } from '../dto/boards.response.dto';
+import { PageByMentorBoardResponseDTO } from '../dto/boards.response.dto';

-import { ApiAddBoard } from '../swagger-decorators/add-board-decorators';
+import { ApiAddMentorBoard } from '../swagger-decorators/add-board-decorators';

-  async findPageBoards(
+  findPageMentorBoards(
```

이 작업에서 파일 17개를 건드렸고 209줄을 더하고 144줄을 지웠다. **더한 줄과 지운 줄이 비슷하다는 게 이 작업의 성격**이다. 기능은 하나도 안 늘었다. 있던 걸 둘로 나눴을 뿐이다.

이때 같이 생긴 게 `swagger-decorators/` 폴더다. 컨트롤러마다 붙던 긴 문서 데코레이터를 함수로 빼내 별도 파일에 두었다. 컨트롤러가 다시 읽을 만해졌다.

```ts
@Post('')
@UseGuards(JwtAccessTokenGuard)
@ApiAddMentorBoard()
async create(
  @Body() createMentorBoardDto: CreateMentorBoardDto,
  @GetUserId() userId: number,
): Promise<MentorBoard> {
  return await this.mentorBoardService.create(createMentorBoardDto, userId);
}
```

## 2차: DTO를 쪼갰다

컨트롤러를 나눠도 DTO는 여전히 한 폴더에 섞여 있었다. `create.mentor.board.dto.ts`와 `creare.help.me.board.dto.ts`가 나란히 있었다. (오타도 그대로 있었다. 파일명 오타는 나중에 이름을 바꿀 때까지 아무도 눈치채지 못한다.)

다음 작업에서 하위 폴더로 내렸다.

```
dto/
├─ mentorBoard/   create.mentor.board.dto.ts
│                 update.mentor.board.dto.ts
│                 response.mentor.boards.dto.ts
│                 one.response.mentor.boards.dto.ts
└─ helpMeBoard/   creare.help.me.board.dto.ts
                  update.help.me.board.dto.ts
                  response.help.me.board.dto.ts
                  one.response.help.me.board.dto.ts
```

파일 35개를 건드렸고 419줄을 더했다. 이 시점부터는 한쪽 게시판만 고칠 때 다른 쪽 파일을 열 일이 없어졌다.

## 중복은 남겨두었다

쪼개고 나니 두 서비스의 코드가 거의 똑같아졌다. 몇 달 뒤 이미지 처리에서도 같은 모양이 나왔다.

```ts
async updateHelpMeBoardImages(boardId, files, userId, deleteImageUrl) {
  const existingImages =
    await this.boardImageRepository.getHelpMeBoardImages(boardId);
  ...
}

async updateMentorBoardImages(boardId, files, userId, deleteImageUrl) {
  const existingImages =
    await this.boardImageRepository.getMentorBoardImages(boardId);
  ...
}
```

본문이 거의 같다. 다시 합치고 싶은 충동이 들었지만 두지 않았다. **처음에 합쳤다가 쪼갠 게 바로 이 코드**였기 때문이다.

두 게시판은 "지금 같아 보이는" 것이지 "같은 것"이 아니다. 한쪽에만 붙는 규칙이 이미 몇 개 있었고 앞으로 더 붙을 참이었다. 공통 함수로 묶으면 그 규칙들이 전부 플래그 인자로 들어온다.

대신 **진짜 공통인 것만 빼냈다.** S3 업로드는 게시판 종류와 무관하므로 `S3Service`로, 이미지 레코드 입출력은 `BoardImageRepository`로 내렸다. 그 위의 조립 로직은 각자 들고 있게 뒀다.

## 남은 것

- **입력과 출력이 같다고 같은 도메인이 아니다.** CRUD 모양이 같은 건 거의 아무것도 보장하지 않는다. 갈라지는 건 규칙이지 CRUD가 아니다.
- **합집합 DTO가 나오면 이미 늦은 신호다.** 응답에 "이 경우엔 안 쓰는 필드"가 생기는 순간 둘은 다른 타입이다.
- **이름에 복수형이나 범용 단어를 쓰고 싶어지면 의심해 볼 것.** `Boards`, `BoardService`, `findPagedBoards` 같은 이름은 "아직 안 정했다"는 뜻일 때가 많다.
- 쪼개는 작업은 추가한 줄과 지운 줄이 비슷하다. 기능이 안 늘어서 티는 안 나지만, 이후 모든 작업의 비용을 내린다.
- **중복을 남기는 것도 결정이다.** 똑같아 보이는 코드 두 벌이 플래그 인자 하나보다 읽기 쉬울 때가 있다.
