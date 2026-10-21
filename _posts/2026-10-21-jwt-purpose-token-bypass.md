---
title: 같은 키로 서명한 토큰은 전부 같은 열쇠다 — purpose 토큰이 API 인증을 통과한 건
date: 2026-10-21 22:00:00 +09:00
mermaid: true
categories: [Backend, Auth]
tags: [jwt, auth, security, spring]
description: 소셜 로그인 state 토큰을 Bearer 헤더에 넣으면 인증을 통과했다. 같은 비밀키로 서명했는데 용도를 확인하지 않았기 때문. 같은 날 같이 고친 목록 조회 범위 누락과 사진 소유권 검증 누락까지.
---

소셜 로그인을 붙이면서 **용도가 다른 JWT를 여러 개** 발급하게 됐다. 로그인 토큰, OAuth state 토큰, 가입 진행용 토큰.

전부 같은 비밀키로 서명했다. 편했다. 그리고 그게 구멍이었다.

> **비로그인 사용자가 `authorize-url` 응답의 state 값을 `Authorization: Bearer`에 그대로 넣으면 API 인증을 통과했다.**

하루에 보안 수정 세 건을 넣었다. 성격이 다 다른데 뿌리는 비슷했다.

## 어쩌다 그렇게 됐나

JWT를 발급하는 자리가 늘어난 과정이 이랬다.

1. 로그인하면 access 토큰을 발급한다 — `JwtTokenProvider.createToken(userId, roles)`
2. 소셜 로그인에 CSRF 방지용 state가 필요하다 → **같은 provider로 짧은 수명 토큰을 발급**
3. 소셜 가입이 여러 단계라 중간 상태를 들고 가야 한다 → **또 토큰으로**

2·3번이 자연스러워 보였다. 서명 키가 이미 있고, 만료 처리도 공짜고, 서버에 상태를 안 둬도 된다. JWT를 "서명된 임시 데이터 봉투"로 쓴 셈이다.

문제는 **검증 쪽이 그대로였다**는 것이다.

```java
public Claims parseClaims(String token) {
    return Jwts.parser()
            .verifyWith(secretKey)
            .build()
            .parseSignedClaims(token)
            .getPayload();
}
```

이 메서드가 확인하는 건 **서명이 유효한가**와 **만료되지 않았는가** 둘뿐이다. **"이 토큰이 무엇을 위해 발급됐는가"는 안 본다.**

인증 필터는 이렇게 생겼다.

```java
Claims claims = jwtTokenProvider.parseClaims(token);
if (!jwtTokenProvider.isAccessToken(claims)) {
    return;
}
```

`isAccessToken`이 있긴 했다. 그런데 이건 **refresh 토큰을 막으려고** 만든 것이었고, refresh에만 붙은 특정 claim이 있는지 보는 식이었다. state 토큰과 가입 토큰에는 그 claim이 없다. 그래서 **access 토큰으로 간주**됐다.

공격 경로는 이렇게 단순하다.

```mermaid
flowchart TD
    A["비로그인 사용자"] --> B["GET /auth/oauth2/authorize-url<br/>인증 없이 호출 가능"]
    B --> C["응답 안의 state 토큰<br/>로그인 토큰과 같은 키로 서명됨"]
    C --> D["Authorization: Bearer 에 그대로 넣기"]
    D --> E["parseClaims — 서명·만료만 검사"]
    E --> F["isAccessToken — refresh 가 아니므로 통과"]
    F --> G["인증 통과"]
    G --> H["보호된 API 응답"]
```

```bash
# 1) 로그인 없이 호출 가능한 엔드포인트에서 state 를 받는다
curl https://example.com/api/auth/oauth2/authorize-url
# → { "data": { "authorizeUrl": "https://.../authorize?...&state=eyJhbGciOi..." } }

# 2) 그 state 를 Bearer 로 넣는다
curl https://example.com/api/v1/users \
  -H "Authorization: Bearer eyJhbGciOi..."
# → 200 OK
```

`subject`에 사용자 ID가 없으니 "사용자 없음"으로 동작할 것 같지만, 실제로는 **인증은 통과하고** 그 뒤 로직이 사용자 ID를 요구하지 않는 엔드포인트에서는 그대로 돌았다. 인증 여부만 보는 가드는 전부 열린 셈이다.

## 고친 방법 — 토큰에 종류를 박는다

허용 목록 방식으로 뒤집었다. **"access라고 명시된 토큰만 통과."**

```java
/** 토큰 종류 클레임. 로그인(액세스) 토큰만 API 인증에 쓸 수 있다. */
private static final String CLAIM_TOKEN_TYPE = "typ";
private static final String TOKEN_TYPE_ACCESS = "access";
private static final String CLAIM_PURPOSE = "purpose";
```

발급할 때 종류를 넣고,

```java
public String createAccessToken(String userId, List<String> roles) {
    return Jwts.builder()
            .subject(userId)
            .claim(CLAIM_TOKEN_TYPE, TOKEN_TYPE_ACCESS)     // ← 추가
            .claim("roles", roles)
            .issuedAt(now)
            .expiration(expiry)
            .signWith(secretKey)
            .compact();
}
```

검증할 때 거른다.

```java
public Claims parseAccessClaims(String token) {
    Claims claims = parseClaims(token);

    // purpose 토큰(소셜 state·가입 진행)은 API 인증에 쓸 수 없다
    if (claims.get(CLAIM_PURPOSE) != null) {
        throw new JwtException("purpose token cannot be used for API authentication");
    }

    // typ 이 있는데 access 가 아니면 거부
    Object type = claims.get(CLAIM_TOKEN_TYPE);
    if (type != null && !TOKEN_TYPE_ACCESS.equals(type)) {
        throw new JwtException("not an access token");
    }

    // 주체 없는 토큰은 사용자 인증이 될 수 없다
    if (!StringUtils.hasText(claims.getSubject())) {
        throw new JwtException("token has no subject");
    }

    return claims;
}
```

세 겹으로 막았다.

1. `purpose` claim이 있으면 거부 — 용도 토큰은 이걸 달고 나간다
2. `typ`이 access가 아니면 거부
3. `subject`가 없으면 거부 — 누구인지 없는 토큰은 인증이 될 수 없다

### 왜 "typ이 없으면 통과"로 뒀나

가장 깨끗한 건 `typ`이 **정확히 access일 때만** 통과시키는 것이다. 그런데 그렇게 배포하면 **이미 발급된 모든 로그인 토큰이 즉시 무효**가 된다. 현장에서 작업 중이던 사용자가 전부 튕긴다.

```java
// typ 없는 기존 토큰은 만료까지 허용 (무중단 전환)
Object type = claims.get(CLAIM_TOKEN_TYPE);
if (type != null && !TOKEN_TYPE_ACCESS.equals(type)) {
    throw new JwtException("not an access token");
}
```

그래서 과도기를 뒀다. `typ`이 없는 토큰은 통과시키되, **1·3번 검사는 그대로 적용**된다. state 토큰에는 `purpose`가 붙고 `subject`가 없으므로 그 둘에 걸린다. **구멍은 당장 막히고, 기존 세션은 유지된다.**

중요한 건 이게 **영구 상태가 아니라는 것**이다. access 토큰 수명이 짧으니 하루면 전부 새 토큰으로 돈다. 그 뒤에는 조건을 엄격하게 바꿔야 한다.

```java
// TODO(2026-10-22 이후): typ 미존재 허용 제거 → TOKEN_TYPE_ACCESS.equals(type) 만 통과
```

> 보안 수정에 하위호환을 둘 때는 **언제 걷을지와 그때 뭘 바꿀지**를 같이 적어둬야 한다. 안 적으면 "임시 허용"이 영구 허용이 된다.
{: .prompt-warning }

### 더 나은 구조

지금 와서 보면 이게 정답은 아니다. 제대로 하려면 **용도별로 서명 키를 분리**하는 게 맞다.

```
access  → ACCESS_SIGNING_KEY
refresh → REFRESH_SIGNING_KEY
purpose → PURPOSE_SIGNING_KEY
```

키가 다르면 **검증 단계에서 서명부터 깨진다.** claim을 확인하는 걸 잊어도 안전하다. 지금 방식은 "검증 코드가 claim을 반드시 확인한다"는 규율에 기대고 있고, 그 규율이 깨진 게 이번 사건이었다.

표준 claim인 `aud`(audience)를 쓰는 방법도 있다. 라이브러리가 `requireAudience()`로 검증해준다.

**더 근본적으로는, state에 JWT를 쓰지 말았어야 했다.** state는 그냥 난수면 된다. 서명도 만료도 필요 없고, 쿠키에 심어두고 콜백에서 비교하면 끝이다. **JWT가 편해서 아무 데나 쓴 것**이 문제의 출발점이었다.

## 같은 날, 두 번째 — 목록 조회에 범위가 없었다

위 토큰 문제를 쫓다가 발견했다. `GET /api/v1/users`가 **인증만 되면 전체 사용자**를 돌려주고 있었다.

```java
public List<OrgUserResponseDto> getUserList(String useYn, String compCd) {
    return orgUserMapper.getOrgUserList(useYn, compCd);   // compCd 를 클라이언트가 준다
}
```

`compCd`(사업체 코드)는 **클라이언트가 보내는 값**이다. 안 보내면 전체, 남의 코드를 보내면 남의 사업체. 사용자 목록에는 이름·이메일·전화번호가 들어 있다.

서버가 강제하도록 바꿨다.

```java
/**
 * 사용자 목록.
 * Why: ADMIN 외에는 본인 사업체 사용자만 조회한다. 범위 제한이 없으면 인증된 누구나
 *      전 사업체 사용자의 이메일·전화를 받을 수 있었다. (2026-10-21)
 */
public List<OrgUserResponseDto> getUserList(String useYn, String compCd) {
    String scopedCompCd = accessValidator.resolveForcedCompCd(compCd);
    return orgUserMapper.getOrgUserList(useYn, scopedCompCd);
}
```

단건 조회도 막혀 있지 않았다.

```java
/** ADMIN 외에는 같은 사업체 사용자만 단건 조회한다. */
private void assertSameCompany(OrgUserResponseDto target) {
    LoginUser current = SecurityUtils.getCurrentUser();
    if (current.isAdmin()) {
        return;
    }
    if (!StringUtils.hasText(current.getCompCd())
            || !current.getCompCd().equals(target.getCompCd())) {
        throw new BusinessException(ErrorCode.ACCESS_DENIED);
    }
}
```

여기서 짚을 점. 우리는 테넌트 접근 검증을 [AOP로 일괄 처리](/posts/spring-aop-tenant-access-guard/)하고 있었다. 그런데 이 엔드포인트는 **테넌트 코드가 아니라 사업체 코드로 걸러야 하는 조회**였다. 어드바이스가 보는 파라미터 이름과 달라서 그물에 안 걸렸다.

**가드를 만들어 두면 "가드가 있으니 안전하다"고 생각하게 된다.** 가드가 무엇을 보는지와, 그 조건에 맞지 않는 엔드포인트가 무엇인지를 같이 알고 있어야 한다.

## 같은 날, 세 번째 — 번호만으로 남의 사진을 지울 수 있었다

사진 수정·삭제 API에 소유권 검증이 없었다.

**삭제**는 이랬다.

```java
public void deletePhoto(Long photoSeq) {
    var existing = photoMapper.selectPhotoBySeq(photoSeq);
    if (existing == null) return;
    photoMapper.deletePhoto(photoSeq);
    // 스토리지 원본도 삭제
}
```

파라미터가 `photoSeq` 하나다. 테넌트 코드가 인자에 없으니 **AOP 어드바이스가 검증할 대상 자체가 없다.** 번호만 바꿔가며 호출하면 남의 사진이 지워진다. 원본 파일까지.

**수정**은 더 미묘했다.

```java
String existingKey = photoMapper.selectPhotoFileBySeq(dto.getPhotoSeq());
photoMapper.updatePhoto(dto);
```

```xml
<update id="updatePhoto">
    UPDATE INSPECT_PHOTO
       SET PHOTO_FILE = #{photoFile}, MOD_DT = NOW()
     WHERE PHOTO_SEQ = #{photoSeq}
</update>
```

요청에 담긴 테넌트 코드는 AOP가 검증한다. 그래서 **"내 테넌트 코드"는 맞다.** 그런데 `UPDATE`의 `WHERE`에는 **`PHOTO_SEQ`만** 있다. 남의 사진 번호를 넣으면 내 테넌트 코드로 요청하면서 남의 행을 덮어쓴다.

두 곳 다 **기존 행의 소유자를 먼저 확인**하게 고쳤다.

```java
// Why: AOP 는 요청 테넌트 코드(내 소속)만 검증한다. photoSeq 가 다른 테넌트 사진이면
//      그 행을 덮어쓰고 원본 파일까지 지울 수 있어, 기존 행 소유권을 먼저 확인한다.
var existing = requireAccessiblePhoto(dto.getPhotoSeq());
if (!tenantCd.equals(existing.getTenantCd())) {
    throw new BusinessException(ErrorCode.ACCESS_DENIED);
}
```

```java
// Why: 삭제는 photoSeq 만 받아 AOP 검증이 걸리지 않는다. 다른 테넌트 사진을 번호만으로
//      지울 수 없도록 소유 테넌트를 확인한다.
accessValidator.validateTenantCd(existing.getTenantCd());
```

그리고 **SQL에도 조건을 더했다.**

```xml
     WHERE PHOTO_SEQ = #{photoSeq}
       AND TENANT_CD = #{tenantCd}
```

애플리케이션 검증이 있는데 SQL에도 거는 게 중복 같지만, **이게 마지막 방어선**이다. 서비스 코드의 검증은 다음 사람이 리팩터링하다 빠뜨릴 수 있다. `WHERE`절은 그 쿼리를 쓰는 모든 경로에 붙어 있다.

## 세 건의 공통점

성격이 다 다른데, 물어야 했던 질문은 같았다.

> **"이 값을 누가 정하는가?"**

| 건 | 클라이언트가 정하던 것 | 서버가 정해야 할 것 |
|---|---|---|
| purpose 토큰 | 어떤 토큰을 Bearer로 쓸지 | 어떤 종류의 토큰이 인증에 쓰일 수 있는지 |
| 목록 범위 | 어느 사업체를 조회할지 | 로그인 사용자의 소속 |
| 사진 수정·삭제 | 어느 레코드를 건드릴지 | 그 레코드의 소유자 |

전부 **클라이언트가 보낸 값을 그대로 믿은** 것이다. 서명됐든, 인증을 통과했든, 숫자 하나든.

실무적으로 쓸 만한 체크리스트로 남기면 이렇다.

- [ ] 토큰을 여러 용도로 발급하는가 → **키를 나누거나, 검증에서 용도를 확인하는가**
- [ ] 목록 조회에 **서버가 강제하는 범위**가 있는가 (클라이언트 파라미터가 아니라)
- [ ] 식별자 하나만 받는 수정·삭제 API가 있는가 → **기존 레코드의 소유자를 확인하는가**
- [ ] `UPDATE`/`DELETE`의 `WHERE`에 **테넌트·소유자 조건**이 들어 있는가
- [ ] 공통 가드가 있다면, **그 가드가 보지 못하는 엔드포인트**가 무엇인지 아는가
- [ ] 보안 수정의 하위호환에 **언제 걷을지**가 적혀 있는가

마지막 하나. 이 세 건은 전부 **기능이 늘어나면서** 생겼다. 소셜 로그인이 붙으며 토큰 종류가 늘었고, 사진 기능이 붙으며 식별자만 받는 엔드포인트가 생겼다. 처음 설계가 틀린 게 아니라, **설계의 전제가 조용히 바뀐 것**이다.

"토큰은 로그인 토큰 하나뿐"이라는 전제 위에 세운 검증은, 토큰이 셋이 되는 순간 틀린 검증이 된다. 그런데 그 전제는 코드 어디에도 안 적혀 있었다. 그래서 요즘은 **검증 코드에 "무엇을 전제하는지"를 주석으로 남기려** 한다. 전제가 바뀔 때 거기가 같이 바뀌어야 할 자리니까.
