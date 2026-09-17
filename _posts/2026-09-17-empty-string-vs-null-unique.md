---
title: 빈 문자열과 NULL — UNIQUE 제약이 두 번째 사용자를 거부했다
date: 2026-09-17 21:30:00 +09:00
categories: [Backend, Database]
tags: [mysql, sql, mybatis, spring]
description: 이메일이 선택 입력인데 두 번째 계정부터 중복 키 오류가 났다. 프론트 폼의 기본값 빈 문자열이 UNIQUE 컬럼에 그대로 들어가고 있었던 이야기.
---

사용자 계정을 등록하거나 수정할 때 **두 번째 계정부터 중복 키 오류**가 났다.

```
java.sql.SQLIntegrityConstraintViolationException:
  Duplicate entry '' for key 'USER_ACCOUNT.EMAIL'
```

중복된 값이 `''`, 즉 **빈 문자열**이다. 짧지만 몇 번이고 다시 만나는 종류의 문제라 정리해 둔다.

## 왜 생기나

이메일은 선택 입력이었다. 테이블은 이렇게 생겼다.

```sql
CREATE TABLE USER_ACCOUNT (
  USER_ID   VARCHAR(50)  NOT NULL,
  EMAIL     VARCHAR(200) NULL,
  ...
  PRIMARY KEY (USER_ID),
  UNIQUE KEY (EMAIL)
);
```

`EMAIL`은 `NULL` 허용이고 UNIQUE다. 의도는 **"이메일을 안 적어도 되지만, 적는다면 중복은 안 된다"**였다. 스키마만 보면 맞다.

문제는 들어오는 값이었다. 프론트 폼의 입력 상태 기본값은 보통 빈 문자열이다.

```ts
const [formState, setFormState] = useState({
  userId: '',
  userName: '',
  email: '',      // ← 사용자가 안 건드리면 이 값 그대로 전송된다
})
```

사용자가 이메일 칸을 비워두면 `null`이 아니라 `''`이 간다. 그리고 **MySQL의 UNIQUE 제약은 `NULL`과 `''`을 전혀 다르게 취급한다.**

| 값 | UNIQUE 컬럼에 중복 저장 |
|---|---|
| `NULL` | **여러 건 가능** |
| `''` (빈 문자열) | **한 건만 가능** |

SQL 표준에서 `NULL`은 "값이 없음"이고, `NULL = NULL`은 참이 아니라 **UNKNOWN**이다. 그래서 UNIQUE 인덱스는 NULL끼리는 중복으로 보지 않는다. 반면 `''`은 **길이 0인 멀쩡한 값**이다. 다른 값과 똑같이 중복 검사를 받는다.

그래서 이메일을 비워둔 첫 번째 사용자는 저장되고, 두 번째 사용자부터 "`''`이 이미 있다"며 거부당한다.

> 이건 DBMS마다 다르다. Oracle은 전통적으로 빈 문자열을 `NULL`로 취급해서 이 문제가 안 난다. PostgreSQL과 MySQL은 `''`과 `NULL`을 구분한다. SQL Server도 구분한다. "전에 쓰던 DB에서는 괜찮았는데" 하는 이유가 대개 이것이다.
{: .prompt-info }

## 서버에서 정규화한다

입력값을 저장 전에 `NULL`로 통일했다.

```java
/**
 * 빈 이메일 문자열을 NULL 로 통일한다.
 *
 * Why: 프론트 폼 기본값 '' 이 DB EMAIL UNIQUE 에 걸리면 DUPLICATE_KEY 가 난다.
 *      MySQL UNIQUE 는 NULL 은 여러 건 허용하고 '' 는 한 건만 허용한다.
 */
private void normalizeEmail(UserAccountRequestDto requestDto) {
    if (!StringUtils.hasText(requestDto.getEmail())) {
        requestDto.setEmail(null);
    } else {
        requestDto.setEmail(requestDto.getEmail().trim());
    }
}
```

`StringUtils.hasText`를 쓴 이유가 있다. 이건 **null, 빈 문자열, 공백만 있는 문자열을 전부 "없음"으로** 본다. `isEmpty()`만 쓰면 `"   "`(스페이스 세 칸)가 통과해서 또 저장된다. 그리고 실제로 공백이 섞여 들어온다. 모바일 키보드가 자동으로 붙이거나, 복사-붙여넣기에 딸려 온다.

값이 있을 때 `trim()`을 하는 것도 같은 맥락이다. `"a@b.com "`과 `"a@b.com"`은 **DB 입장에서 다른 값**이라 UNIQUE에 안 걸린다. 같은 이메일로 두 계정이 생길 수 있다.

등록과 수정 양쪽에서 호출했다.

```java
public void createUser(UserAccountRequestDto requestDto) {
    if (userAccountMapper.existsByUserId(requestDto.getUserId())) {
        throw new BusinessException(ErrorCode.DUPLICATE_USER_ID);
    }
    normalizeEmail(requestDto);                      // ← 중복 검사 전에

    if (StringUtils.hasText(requestDto.getEmail())
            && userAccountMapper.existsByEmail(requestDto.getEmail(), null)) {
        throw new BusinessException(ErrorCode.DUPLICATE_USER_EMAIL);
    }
    ...
}
```

**정규화가 중복 검사보다 먼저**인 게 중요하다. 순서가 반대면 `''`과 `'  '`을 서로 다른 값으로 보고 중복 검사를 통과시킨 다음, DB에서 터진다. 애플리케이션 중복 검사와 DB 제약이 **같은 값을 보게** 맞춰야 한다.

## 수정에서는 한 겹 더

수정에는 문제가 하나 더 있었다. 이메일은 **수정 화면에서 안 건드릴 수도 있는 값**이다. 그런데 폼이 항상 전체 필드를 보내다 보니, 화면에 이메일 칸이 없는 경로에서는 `''`이 와서 **기존 이메일을 지워버렸다.**

MyBatis에서 조건부로 갱신하게 했다.

```xml
<update id="updateUserAccount">
    UPDATE USER_ACCOUNT
    SET
        USER_NAME = #{dto.userName},
        <if test="dto.email != null">
        EMAIL = #{dto.email},
        </if>
        PHONE = #{dto.phone},
        ...
    WHERE USER_ID = #{dto.userId}
</update>
```

`email`이 `null`이면 `EMAIL` 컬럼을 아예 건드리지 않는다. 정규화와 맞물려서 이렇게 동작한다.

| 요청의 email | 정규화 후 | DB 동작 |
|---|---|---|
| `"a@b.com"` | `"a@b.com"` | 그 값으로 갱신 |
| `""` 또는 `"  "` | `null` | **갱신하지 않음 (기존 값 유지)** |
| 키 자체가 없음 | `null` | 갱신하지 않음 |

여기엔 분명한 대가가 있다. **"이메일을 지워 달라"를 표현할 방법이 없어졌다.** 빈 값이 "변경 없음"을 뜻하게 됐으니, 삭제하려면 별도 경로가 필요하다.

이건 PATCH 의미론의 고전적인 딜레마다. 제대로 하려면 `JsonNullable` 같은 래퍼로 **"필드 없음"과 "명시적 null"을 구분**해야 한다.

```java
// 세 상태를 구분할 수 있다
// - 필드 없음     → 변경 안 함
// - null 명시     → 값 삭제
// - 값 있음       → 그 값으로 변경
private JsonNullable<String> email = JsonNullable.undefined();
```

지금은 이메일 삭제 요구가 없어서 단순한 쪽으로 갔다. 다만 **"빈 값 = 변경 없음"은 영구 규칙이 아니라 지금의 타협**이라는 걸 주석으로 남겨뒀다.

## 더 나은 선택지들

이번엔 애플리케이션에서 정규화했지만, 다른 길도 있다.

**생성 컬럼 + 함수 기반 인덱스.** 저장은 그대로 두고 인덱스 쪽에서 정규화한다.

```sql
ALTER TABLE USER_ACCOUNT
  ADD COLUMN EMAIL_KEY VARCHAR(200)
    GENERATED ALWAYS AS (NULLIF(TRIM(EMAIL), '')) STORED,
  ADD UNIQUE KEY (EMAIL_KEY);
```

`NULLIF(x, '')`가 빈 문자열을 NULL로 바꾼다. 애플리케이션이 뭘 보내든 인덱스는 정규화된 값을 본다. **어떤 경로로 들어와도 일관**된다는 게 장점이다. 배치나 다른 서비스가 같은 테이블에 쓴다면 이쪽이 안전하다.

**CHECK 제약으로 빈 문자열 자체를 금지.**

```sql
ALTER TABLE USER_ACCOUNT
  ADD CONSTRAINT CK_EMAIL_NOT_BLANK CHECK (EMAIL IS NULL OR EMAIL <> '');
```

빈 문자열이 애초에 못 들어온다. 다만 **이미 `''`이 쌓인 테이블에는 바로 못 건다.** 먼저 기존 데이터를 치워야 한다.

```sql
UPDATE USER_ACCOUNT SET EMAIL = NULL WHERE TRIM(EMAIL) = '';
```

**프론트에서 빈 값을 안 보내기.** 가장 깔끔해 보이지만, 클라이언트가 여럿이면 전부 지켜야 한다는 문제가 있다. 그래서 프론트에서도 거르고 서버에서도 정규화하는 쪽을 택했다.

## 정리

- **`NULL`과 `''`은 다른 값이다.** UNIQUE 제약에서 NULL은 여러 건, `''`은 한 건만 허용된다 (MySQL·PostgreSQL 기준)
- 폼 기본값 `''`이 그대로 전송되는 게 전형적인 유입 경로다
- **정규화는 중복 검사보다 먼저** 해야 애플리케이션 검사와 DB 제약이 같은 값을 본다
- `isEmpty()` 말고 **공백까지 보는 검사**를 쓰고, 값이 있으면 `trim()`한다
- 수정에서 "빈 값 = 변경 없음"으로 두면 **값을 지울 방법이 사라진다.** 지금의 타협인지 영구 설계인지 적어둔다
- 여러 클라이언트가 쓰는 테이블이라면 **생성 컬럼이나 CHECK 제약**으로 DB에서 보장하는 쪽이 낫다

작은 버그인데, 선택 입력 + UNIQUE 조합이 있는 테이블마다 반복해서 나온다. 선택 입력 컬럼에 UNIQUE를 걸 때는 **"빈 값은 어떻게 저장되는가"를 한 번 확인하고 넘어가는 게** 결국 빠르다.
