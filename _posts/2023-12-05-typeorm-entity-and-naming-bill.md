---
title: 엔티티를 기능 폴더마다 흩어 놓았다가 두 달 뒤에 청구서를 받았다
date: 2023-12-05 21:00:00 +09:00
categories: [Backend, Database]
tags: [nestjs, typeorm, mysql, troubleshooting]
description: ERD를 TypeORM 엔티티로 옮기면서 엔티티를 기능 폴더마다 나눠 두었다. 당장은 깔끔했는데, 컬럼 이름 규칙이 어긋난 걸 두 달 뒤에 발견했고 마이그레이션 한 번으로 안 끝났다.
---

팀 프로젝트 초반에 ERD를 TypeORM 엔티티로 옮기는 일을 맡았다. 이슈에 적어둔 할 일은 세 줄이었다.

- [x] User 관련 엔티티
- [x] Board 관련 엔티티
- [ ] Chat 관련 엔티티

Chat은 끝내 체크하지 못했다. 나중에 아예 다른 저장소 방식으로 갔기 때문인데, 그 이야기는 여기서 할 게 아니다. 이 글은 **앞의 두 줄을 어떻게 배치했고, 그 배치가 두 달 뒤에 어떤 비용으로 돌아왔는지**에 대한 것이다.

## 엔티티를 기능 폴더 밑에 두었다

NestJS는 기능별로 모듈을 나누는 구조를 권한다. 그 결을 따라 엔티티도 각 기능 폴더 밑에 두었다.

```
src/
├─ boards/entities/     mentor-board.entity.ts
│                       help-me-board.entity.ts
│                       mentor-board-image.entity.ts
├─ users/entities/      user.entity.ts
│                       user-badge.entity.ts
│                       user-review.entity.ts
├─ comments/entities/   help-you-comment.entity.ts
└─ common/entity/       category-list.entity.ts
                        badge-list.entity.ts
```

처음 정리 작업 하나에 파일 14개를 건드렸다. 기능을 열면 그 기능이 쓰는 엔티티가 바로 옆에 있으니 당시에는 이게 맞다고 생각했다.

문제는 **엔티티가 기능의 소유물이 아니라는 것**이다. `user.entity.ts`는 users 폴더에 있지만 boards도, comments도, 리뷰 집계도 전부 참조한다. 어디에 두든 모두가 들여다보는 파일이다. 기능 폴더에 넣으면 "이건 우리 기능 거"라는 인상을 주는데, 실제로는 공용 스키마다.

그래서 경계를 넘는 수정을 할 때마다 폴더를 가로질러야 했다. 카테고리별로 게시판과 유저를 같이 가져오는 작업을 할 때는 보드 레포지토리 두 개와 유저 레포지토리를 동시에 고쳤고, 바로 다음 날 관계 설정을 네 줄 고치는 핫픽스를 또 올렸다. 한 번에 안 보였던 이유가 **고쳐야 할 것들이 세 폴더에 나뉘어 있었기 때문**이라고 지금은 생각한다.

## 두 달 뒤에 온 청구서

2월에 리뷰 카운트 테이블을 손보다가 컬럼 하나가 눈에 걸렸다.

```ts
@CreateDateColumn()
createdAt: Date;
```

TypeORM의 `@CreateDateColumn()`은 **프로퍼티 이름을 그대로 컬럼 이름으로 쓴다.** 그래서 DB에는 `createdAt`이라는 카멜케이스 컬럼이 생겨 있었다. 그런데 이 프로젝트의 다른 테이블들은 전부 `created_at` 스네이크케이스였다.

엔티티가 폴더마다 흩어져 있으니 **나란히 놓고 볼 일이 없었다.** 한 파일에 모여 있었다면 `createdAt` 하나가 튀는 게 바로 보였을 것이다.

고치는 건 엔티티 한 줄이지만, 이미 운영 DB에 컬럼이 만들어진 뒤라 마이그레이션이 필요했다.

```ts
@CreateDateColumn({ name: 'created_at', comment: '생성일자' })
createdAt: Date;
```

```ts
public async up(queryRunner: QueryRunner): Promise<void> {
  await queryRunner.changeColumn(
    'mentor_review_checklist_count',
    'createdAt',
    new TableColumn({
      name: 'created_at',
      type: 'timestamp',
      isNullable: false,
      default: 'CURRENT_TIMESTAMP',
      comment: '생성일자',
    }),
  );
}
```

`down`도 반대로 써 두었다. 되돌릴 수 있어야 마이그레이션이다.

## 그런데 한 번에 안 끝났다

같은 이슈에 PR을 두 번 올렸다. 두 번째 PR에서 고친 건 두 줄이다.

```diff
-export class ModifyMentorReviewChecklistCountCreatedAt1707368183530
+export class ModifyMentorReviewChecklistCountSchema1707370531264
```

마이그레이션 **클래스 이름 끝의 타임스탬프가 파일명의 타임스탬프와 달랐다.** 파일은 `1707370531264-...`인데 클래스는 `...1707368183530`이었다. 2초쯤 차이나는 값이다. 파일을 만들고 이름을 다시 지으면서 한쪽만 바꾼 것이다.

TypeORM은 실행한 마이그레이션을 **클래스 이름 끝의 타임스탬프로 기록하고 정렬한다.** 파일명과 어긋나면 순서가 의도와 달라질 수 있고, 무엇보다 사람이 목록을 봤을 때 어떤 파일이 어떤 기록인지 맞출 수 없게 된다. 지금 당장 터지지 않아서 더 나쁜 종류의 불일치다.

같은 PR에서 임포트 경로도 하나 고쳤다. 설정 파일을 옮기면서 참조를 하나 빠뜨린 것이었다.

```diff
-import { TypeORMconfig } from './config/type-orm/typeorm.config';
+import { TypeORMconfig } from './config/typeorm.config';
```

## 남은 것

- **엔티티는 기능의 소유물이 아니다.** 여러 기능이 공유하는 스키마라면 한 곳에 모아두는 편이 낫다. 실제로 이 프로젝트도 나중에 엔티티가 최상위 폴더로 올라갔다.
- **이름 규칙은 리뷰로 못 잡는다.** 파일이 흩어져 있으면 더 못 잡는다. 컬럼 이름 전략은 엔티티마다 적는 게 아니라 커넥션 설정에서 한 번에 정하는 쪽이 맞다. TypeORM에는 네이밍 전략을 끼우는 자리가 있는데 그때는 몰랐다.
- **마이그레이션은 파일명과 클래스 이름이 같은 타임스탬프를 가리켜야 한다.** CLI가 만들어준 걸 손으로 고칠 때 특히 조심할 것.
- 당장 안 터지는 불일치가 제일 늦게 발견된다. `createdAt` 하나 때문에 마이그레이션을 쓰고 PR을 두 번 올렸다.
