---
title: 이미지 업로드를 붙이고 수정 API를 빠뜨렸다 — S3 키 설계와 교체 로직
date: 2024-03-18 21:00:00 +09:00
categories: [Backend, API]
tags: [nestjs, aws, api-design, troubleshooting]
description: S3 버킷과 IAM을 세팅하고 게시판에 이미지를 붙였는데, 한쪽 게시판의 이미지 수정 API가 통째로 빠져 있었다. 키 설계, 교체 로직, 그리고 쿼리로 받던 걸 경로로 바꾼 이유.
---

팀 프로젝트에서 게시판에 이미지를 붙이는 일을 맡았다. 저장은 S3를 쓰기로 했다.

## 설정이 먼저였다

코드보다 먼저 끝내야 할 체크리스트가 있었다.

```
- [x] 버킷 생성
- [x] IAM 계정 생성
- [x] IAM 권한 부여
- [x] 경로 설정
- [x] .env 수정
```

다섯 줄이지만 여기서 시간이 꽤 걸렸다. 특히 **IAM 권한**이다. 처음에는 넓은 권한을 붙여 두고 "되는지부터 보자"로 갔는데, 되고 나서 좁히는 일을 잊기 쉽다. 업로드와 삭제만 필요하면 그 버킷에 대해 그 동작만 허용하는 게 맞다.

그리고 **자격증명은 전부 `.env`로 뺐다.** 당연한 이야기 같지만, 되는지 확인하려고 코드에 잠깐 박아두는 순간이 실제로 생긴다. 그 상태로 커밋되면 키를 폐기하고 다시 발급해야 한다. 처음부터 환경변수로 읽게 짜두는 편이 결국 빠르다.

## 키를 어떻게 지을 것인가

S3에 올릴 때 객체 키를 정해야 한다. 이렇게 지었다.

```
{폴더}/{유저ID}_{업로드시각}.jpeg
```

의도는 셋이었다.

**폴더로 용도를 나눈다.** 프로필 이미지와 게시판 이미지가 같은 공간에 섞이면 나중에 수명 주기 정책을 따로 걸 수 없다.

**유저 ID를 넣는다.** 문제가 생겼을 때 누구 파일인지 바로 보인다.

**시각을 붙여 충돌을 막는다.** 같은 사용자가 같은 이름의 파일을 여러 번 올려도 덮어쓰지 않는다.

지금 보면 아쉬운 게 있다. **확장자를 `.jpeg`로 고정했다.** PNG를 올려도 `.jpeg`로 저장된다. 브라우저는 내용으로 판단하니 당장 깨지지는 않지만, 파일을 내려받으면 확장자가 틀려 있다. 원본의 타입을 보고 정했어야 했다.

## 이미지 교체는 지우고 올리는 일이다

게시글 수정에서 이미지는 단순 덮어쓰기가 아니다. 사용자는 **기존 이미지 중 일부만 지우고 새 이미지를 몇 장 추가**한다. 그래서 요청에 "지울 이미지 URL 목록"과 "새로 올릴 파일들"이 같이 들어온다.

```ts
async updateMentorBoardImages(
  boardId: number,
  files: Express.Multer.File[] | undefined,
  userId: number,
  deleteImageUrl: string[],
): Promise<any> {
  // boardId 에 해당하는 이미지 URL 을 DB 에서 불러온다
  const existingImages =
    await this.boardImageRepository.getMentorBoardImages(boardId);

  const imagesToDelete = existingImages.filter(
    (image) => deleteImageUrl.includes(image.imageUrl),
  );

  await this.deleteMentorBoardImages(imagesToDelete);

  const newImagesArray: CreateMentorBoardImageDto[] = [];
  // files 가 없으면 추가 단계는 건너뛴다
  if (files && files.length > 0) {
    for (const file of files) {
      const uploadedImage = await this.s3Service.uploadImage(
        file, userId, 'BoardImages',
      );
      ...
    }
  }
}
```

여기서 신경 쓴 두 가지가 있다.

**클라이언트가 보낸 URL을 그대로 믿지 않는다.** 지울 목록을 받되, 실제로 지우는 건 **DB에서 조회한 그 게시글의 이미지 중 목록에 포함된 것**이다. 남의 게시글 이미지 URL을 넣어 보내도 `existingImages`에 없으니 걸러진다. `filter`가 하는 일이 그거다.

**파일이 없는 경우를 분기한다.** 이미지를 지우기만 하는 수정 요청이 있다. `files`가 `undefined`로 들어오는데 바로 순회하면 터진다.

## 수정 API가 통째로 빠져 있었다

문제는 이 로직을 **한쪽 게시판에만 만들어 뒀다**는 것이다. 도움요청 게시판에는 이미지 수정이 있고 멘토 게시판에는 없었다. 이슈에 이렇게 적었다.

> 멘토게시판 이미지 수정 API가 빠져있었습니다. 추가하겠습니다

두 게시판을 각각 구현하다 보니 한쪽에서 하나가 빠졌고, 생성과 삭제가 되니 아무도 눈치채지 못했다. **전체 CRUD 중 하나만 없으면 없는 줄 모른다.**

그래서 같은 모양의 메서드를 하나 더 만들었다. 공용으로 쓰던 조회 메서드도 둘로 나눴다.

```diff
-  await this.boardImageRepository.getBoardImages(boardId);
+  await this.boardImageRepository.getHelpMeBoardImages(boardId);
```

게시판마다 이미지 테이블이 달랐으니 당연한 분리였는데, 처음에 이름을 `getBoardImages`로 지어둬서 한쪽만 가리키고 있는 걸 몰랐다.

이 작업도 PR을 두 번 올렸다. 처음 올린 뒤 리팩터링하면서 한 번 더 갈아엎었다.

## 쿼리를 경로로 바꿨다

같이 고친 게 하나 더 있다.

```
- [x] PATCH - 멘토 게시판 이미지
- [x] Query → Param
```

게시글 ID를 쿼리스트링으로 받고 있었다. `?boardId=12` 같은 식이다. 이걸 경로 변수로 바꿨다.

쿼리는 **무엇을 어떻게 걸러낼지**를 담는 자리다. 정렬, 페이지, 필터 같은 것들. 반면 **어느 자원인지**는 경로에 있어야 한다. 게시글 12번의 이미지를 수정하는 요청이면 그 12는 자원의 주소지 필터가 아니다.

실질적인 차이도 있다. 경로 변수는 빠지면 라우트 자체가 안 맞아 404가 난다. 쿼리는 빠져도 핸들러까지 들어와서 `undefined`로 진행된다. **필수 값은 빠졌을 때 일찍 실패하는 자리에 두는 게 낫다.**

## 남은 것

- IAM은 **되게 만든 다음 좁히는 게 아니라 처음부터 좁게** 준다. 좁히는 일은 잊는다.
- S3 키에 용도 폴더·소유자·시각을 넣으면 나중에 추적과 정리가 쉽다. **확장자는 원본 타입을 보고 정할 것.**
- 삭제 대상은 클라이언트가 준 목록이 아니라 **서버가 조회한 목록과 교집합**으로 정한다.
- **CRUD 중 하나가 빠지면 티가 안 난다.** 비슷한 도메인을 둘 만들었다면 엔드포인트 표를 나란히 놓고 대조할 것.
- 자원 식별자는 경로에, 거르는 조건은 쿼리에. 필수 값은 일찍 실패하는 자리에 둔다.
