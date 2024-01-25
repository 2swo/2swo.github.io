---
title: 엔드포인트마다 토큰 헤더를 손으로 적고 있었다 — Swagger 인증을 한 곳으로
date: 2024-01-25 21:00:00 +09:00
categories: [Backend, API]
tags: [nestjs, swagger, api-design, refactoring]
description: 토큰이 필요한 모든 엔드포인트에 ApiHeaders 블록을 복사해 붙이고 있었다. ApiBearerAuth로 바꾸니 135줄이 지워지고 30줄이 남았다. 문서를 쓰는 사람과 읽는 사람 양쪽에서 무엇이 달라졌는지.
---

팀 프로젝트에서 API 문서는 Swagger로 만들고 있었다. 프론트와 같은 문서를 보며 일했으니 문서가 곧 계약서였다.

그런데 **토큰이 필요한 엔드포인트마다 이런 블록이 붙어 있었다.**

```ts
ApiHeaders([
  {
    name: 'access_token',
    description: '액세스 토큰',
    required: true,
    example: '여기에 액세스 토큰',
  },
]),
```

여덟 줄이다. 게시판 두 종류의 생성·수정·삭제·이미지 수정·끌어올리기, 댓글 생성·수정·삭제… 토큰을 쓰는 곳마다 복사해 붙였다. 파일 15개에 흩어져 있었다.

## 복사해 붙인 문서의 문제

**첫째, 읽는 쪽이 불편하다.** `ApiHeaders`는 Swagger UI에서 그냥 입력 칸 하나로 그려진다. 엔드포인트를 열 때마다 토큰을 거기에 붙여넣어야 한다. 테스트하려는 엔드포인트가 다섯 개면 다섯 번 붙여넣는다.

**둘째, 문구가 제각각이 된다.** 복사하다 보면 어디는 `access_token`, 어디는 `accessToken`, 설명이 빠진 곳도 생긴다. 실제로 그랬다. 문서가 틀린 건 코드가 틀린 것보다 늦게 발견된다. 프론트가 그걸 보고 구현한 다음에 드러나기 때문이다.

**셋째, 이게 인증이라는 걸 도구가 모른다.** Swagger에게는 그냥 "헤더 하나 받는다"일 뿐이다. 문서를 내보내도 "이 API는 Bearer 인증을 쓴다"는 정보가 어디에도 없다.

## 한 줄로 바꿨다

```diff
 import { applyDecorators } from '@nestjs/common';
 import {
-  ApiHeaders,
   ApiOperation,
   ApiResponse,
   ApiBody,
+  ApiBearerAuth,
 } from '@nestjs/swagger';
 
@@
-    ApiHeaders([
-      {
-        name: 'access_token',
-        description: '액세스 토큰',
-        required: true,
-        example: '여기에 액세스 토큰',
-      },
-    ]),
+    ApiBearerAuth('access-token'),
```

`ApiBearerAuth`는 **문서 설정에 등록해 둔 인증 방식을 가리키는 참조**다. 토큰의 생김새를 각 엔드포인트가 다시 설명하지 않는다. 설정은 앱을 띄우는 쪽에 한 번만 둔다.

결과는 파일 15개에서 **135줄이 지워지고 30줄이 남았다.** 기능은 그대로다.

읽는 쪽에서는 Swagger UI 상단에 Authorize 버튼이 생긴다. 토큰을 한 번 넣으면 인증이 필요한 모든 엔드포인트에 적용된다. 다섯 번 붙여넣던 게 한 번이 됐다.

## 데코레이터를 함수로 빼둔 게 먹혔다

이 교체가 빠르게 끝난 건 그 전에 해둔 정리 덕분이었다.

문서 데코레이터는 컨트롤러에 직접 붙이지 않고 함수로 빼서 `swagger-decorators/` 폴더에 모아두고 있었다.

```ts
export function ApiAddMentorBoard() {
  return applyDecorators(
    ApiOperation({ ... }),
    ApiResponse({ ... }),
    ApiBearerAuth('access-token'),
    ApiBody({ ... }),
  );
}
```

컨트롤러에는 이렇게만 남는다.

```ts
@Post('')
@UseGuards(JwtAccessTokenGuard)
@ApiAddMentorBoard()
async create(...) { ... }
```

덕분에 인증 방식을 바꿀 때 **컨트롤러를 한 줄도 안 건드렸다.** 데코레이터 파일 15개만 고치면 끝났다. 만약 문서 데코레이터가 컨트롤러 안에 인라인으로 있었다면 컨트롤러 전부를 열어야 했을 것이고, 그 와중에 로직 쪽을 건드릴 위험도 있었다.

문서를 함수로 빼는 건 처음엔 파일만 늘어나는 것처럼 보였다. 효과는 이렇게 **바꿔야 할 때** 나왔다.

## 문서 자체도 한 번 손봤다

몇 주 뒤에 배지 조회 API 문서를 다시 썼다. 한 파일에서 83줄을 지우고 85줄을 더했다.

응답 예시가 실제 응답과 달라져 있었다. 구현을 고치면서 문서를 안 따라 고친 것이다. **문서가 코드 옆에 있어도 자동으로 맞춰지지는 않는다.** 예시를 손으로 적는 한 어긋난다.

지금 다시 한다면 응답 DTO 클래스에 `@ApiProperty`를 달아 예시를 타입에서 끌어내는 쪽을 택할 것이다. 손으로 적은 JSON은 반드시 썩는다.

## 남은 것

- **반복되는 문서 블록은 인증 설정이 빠진 신호다.** 토큰 설명을 두 번째 복사하는 순간 멈추고 설정으로 올릴 것.
- **문서 데코레이터는 컨트롤러에서 빼둔다.** 컨트롤러가 읽히고, 문서 규칙을 바꿀 때 로직 파일을 안 건드린다.
- `ApiHeaders`로 토큰을 받는 건 동작하지만 Swagger에게 인증이라고 알려주지는 않는다. `ApiBearerAuth`는 Authorize 버튼을 만든다.
- **손으로 적은 응답 예시는 썩는다.** 타입에서 끌어낼 수 있으면 끌어낼 것.
