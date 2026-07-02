---
title: HTTP Basic에서 JWT로, 그리고 사내 AD·Entra ID 로그인 붙이기
date: 2026-07-02 22:00:00 +09:00
categories: [Backend, Auth]
tags: [jwt, auth, spring, security]
description: 인메모리 계정 HTTP Basic으로 시작한 인증을 JWT로 바꾸고, 같은 로그인 창에서 로컬·AD·Entra ID 세 가지를 받도록 전략 패턴으로 정리한 기록. LDAP bind 함정과 SPA에서 OIDC 리다이렉트를 다루는 방법까지.
---

초기 인증은 Spring Security 기본값에 가까웠다. 인메모리 관리자 계정 하나에 HTTP Basic. 개발용으로는 충분했지만 실제 사용자를 받으려면 바꿔야 했다.

요구사항이 셋이었다.

1. **상태 없는 인증** — 컨테이너를 갈아끼워도 로그인이 유지돼야 한다
2. **사내 계정으로 로그인** — 별도 비밀번호를 또 만들게 하고 싶지 않다 (AD, Entra ID)
3. **로컬 계정도 유지** — 사내 계정이 없는 협력업체 사용자가 있다

이 글은 그 전환 과정과, 거기서 밟은 함정들이다.

## 왜 세션이 아니라 JWT인가

세션은 서버가 상태를 쥔다. 컨테이너를 재배포하면 메모리 세션은 날아가고, 모든 사용자가 로그아웃된다. 인스턴스를 늘리면 세션 공유(sticky session이나 Redis)를 또 붙여야 한다.

업무 시스템이라 **배포를 자주 한다.** 배포할 때마다 현장에서 다시 로그인하는 건 받아들이기 어려웠다. 그래서 상태 없는 쪽으로 갔다.

토큰은 둘로 나눴다.

| 토큰 | 저장 위치 | 수명 | 역할 |
|---|---|---|---|
| access | 응답 본문 → **메모리** | 짧게 | API 호출 시 `Authorization: Bearer` |
| refresh | **httpOnly 쿠키** | 길게 | access 재발급 전용 |

access를 `localStorage`에 두지 않은 게 의도적이다. XSS가 한 번 터지면 `localStorage`는 스크립트가 그대로 읽어간다. 메모리(자바스크립트 변수)에 두면 새로고침 때 사라지지만, **httpOnly 쿠키의 refresh로 다시 받아오면** 된다. httpOnly 쿠키는 자바스크립트가 못 읽는다.

대신 쿠키를 쓰면 CSRF를 신경 써야 한다. refresh 엔드포인트 하나만 쿠키를 쓰고, `SameSite` 속성을 걸고, 나머지 API는 전부 Bearer 헤더로 받는다. 헤더 기반 인증은 브라우저가 자동으로 안 붙이므로 CSRF 표면이 아니다.

## 필터 하나로 토큰을 인증으로 바꾼다

```java
/**
 * 요청 헤더의 Bearer access 토큰을 검증해 SecurityContext 인증 주체를 세팅하는 필터.
 *
 * Why: stateless 인증에서 컨트롤러·감사로그·공지 컨텍스트가 SecurityContext 를
 *      단일 소스로 읽도록, Security 필터 체인 안에서 토큰→Authentication 변환을 담당한다.
 */
@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private static final String AUTHORIZATION_HEADER = "Authorization";
    private static final String BEARER_PREFIX = "Bearer ";

    private final JwtTokenProvider jwtTokenProvider;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        String token = resolveBearerToken(request);
        if (token != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            authenticate(token, request);
        }
        filterChain.doFilter(request, response);
    }

    private void authenticate(String token, HttpServletRequest request) {
        try {
            Claims claims = jwtTokenProvider.parseClaims(token);

            // Why: refresh 토큰으로는 일반 API 를 호출할 수 없게 access 타입만 인증으로 승격한다.
            if (!jwtTokenProvider.isAccessToken(claims)) {
                return;
            }

            List<SimpleGrantedAuthority> authorities = jwtTokenProvider.getRoles(claims).stream()
                    .map(SimpleGrantedAuthority::new)
                    .toList();

            var authentication = new UsernamePasswordAuthenticationToken(
                    claims.getSubject(), null, authorities);
            authentication.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
            SecurityContextHolder.getContext().setAuthentication(authentication);

        } catch (JwtException | IllegalArgumentException exception) {
            // 토큰이 잘못됐으면 인증을 세팅하지 않고 넘어간다 → 보호 자원에서 401
        }
    }
}
```

설계에서 신경 쓴 점 셋.

**`OncePerRequestFilter`를 쓴다.** forward나 include가 일어나면 필터가 여러 번 탈 수 있는데, 이 클래스를 상속하면 요청당 한 번만 보장된다.

**토큰이 잘못됐을 때 예외를 던지지 않는다.** 인증을 세팅하지 않고 체인을 계속 진행시킨다. 그러면 보호된 자원에 도달했을 때 Spring Security가 알아서 401을 낸다. 필터에서 직접 응답을 쓰면 **공개 엔드포인트까지 막히는** 부작용이 생긴다. 토큰이 있든 없든 공개 API는 통과해야 한다.

**`isAccessToken(claims)` 검사.** refresh 토큰과 access 토큰이 같은 키로 서명되니, 종류를 안 보면 refresh 토큰으로도 API를 호출할 수 있다. 이 검사가 나중에 **더 넓은 문제의 출발점**이 되는데, 그 이야기는 [별도 글](/posts/jwt-purpose-token-bypass/)로 적었다.

인증 주체를 `SecurityContext`에 넣는 게 중요한 이유는, 그래야 **감사 로그·AOP·컨트롤러가 전부 한 군데서 "지금 누구인가"를 읽기** 때문이다. 각자 헤더를 다시 파싱하면 해석이 갈린다.

## 로그인 방식 세 가지를 전략으로

로컬·AD·Entra ID를 한 로그인 창에서 받아야 했다. `if (type == ...)` 분기로 시작했다가 금방 전략 패턴으로 뺐다.

```java
public interface PasswordAuthenticator {
    /** 자격증명을 검증하고, 성공 시 로컬 사용자 ID를 반환한다. */
    String authenticate(String userId, String rawPassword);

    AuthType supportedType();
}
```

```java
public enum AuthType {
    LOCAL,   // 로컬 DB 비밀번호 해시
    AD,      // 사내 Active Directory LDAP bind
    M365     // Microsoft Entra ID (OIDC 인가코드)
}
```

핵심은 **인증 방식과 권한을 분리한 것**이다.

```
인증(누구인가)    → LOCAL / AD / Entra ID 중 하나가 담당
인가(뭘 할 수 있나) → 항상 로컬 사용자 테이블의 역할·권한 그룹
```

AD로 로그인하든 로컬로 로그인하든, **사용자는 로컬 테이블에 미리 등록돼 있어야 한다.** AD bind가 성공해도 로컬에 계정이 없으면 로그인은 실패한다.

이게 번거로워 보이지만 의도적이다. 사내 AD에는 이 시스템과 무관한 전 직원이 들어 있다. 인증만으로 접근을 허용하면 **전 직원이 업무 시스템에 들어온다.** "사내 계정이 맞는가"와 "이 시스템을 쓸 사람인가"는 다른 질문이다.

로그인 서버 접속 정보는 DB로 뺐다. AD 호스트나 Entra 테넌트가 바뀔 때 재배포하지 않아도 되게.

## AD LDAP bind에서 밟은 것들

LDAP 인증 자체는 간단하다. 사용자가 준 자격증명으로 **bind를 시도해보고 성공하면 유효한 계정**이다. 직접 비밀번호를 비교하지 않는다.

```java
Hashtable<String, String> environment = new Hashtable<>();
environment.put(Context.INITIAL_CONTEXT_FACTORY, "com.sun.jndi.ldap.LdapCtxFactory");
environment.put(Context.PROVIDER_URL, adProperties.url());
environment.put(Context.SECURITY_AUTHENTICATION, "simple");
environment.put(Context.SECURITY_PRINCIPAL, principal);
environment.put(Context.SECURITY_CREDENTIALS, rawPassword);
```

여기서 네 가지를 배웠다.

### 1. bind principal 형식

AD는 여러 형식을 받지만, 실무에서 가장 안전한 건 **UPN(User Principal Name)**이다.

```java
String principal = userId + "@" + adProperties.domain();   // 10001234@corp.example.com
```

`DOMAIN\user` 형식도 되고 전체 DN(`CN=...,OU=...,DC=...`)도 되지만, DN은 사용자가 OU를 옮기면 깨진다. UPN은 사용자 속성이라 조직 변경에 영향을 덜 받는다.

### 2. read timeout이 없으면 스레드가 묶인다

```java
environment.put("com.sun.jndi.ldap.connect.timeout", String.valueOf(connectTimeoutMillis));
// Why: connect 만으로는 서버가 연결 후 응답을 안 주면 스레드가 무한 대기하므로 read 타임아웃도 건다.
environment.put("com.sun.jndi.ldap.read.timeout", String.valueOf(readTimeoutMillis));
```

`connect.timeout`만 걸면 **TCP 연결은 됐는데 응답이 안 오는 상황**을 못 막는다. AD가 과부하거나 방화벽이 패킷을 드롭하면 그렇게 된다. 그러면 요청 스레드가 영영 묶이고, 로그인 시도가 몇 개 쌓이면 톰캣 스레드 풀이 말라붙어 **서비스 전체가 멈춘다.**

JNDI 기본값은 두 타임아웃 모두 **무한**이다. 외부 시스템을 호출하면서 타임아웃을 안 거는 건 사실상 장애를 기다리는 것이다.

### 3. referral을 따라가야 한다

```java
// Why: AD DC 가 다른 파티션으로 referral 을 돌려줄 때 무시하면 bind 가 실패한다.
environment.put(Context.REFERRAL, "follow");
```

도메인이 여러 개거나 포리스트가 나뉘어 있으면, 접속한 DC가 "그 사용자는 저쪽에 있다"며 referral을 돌려준다. 기본값은 이걸 무시(`ignore`)라서 **특정 도메인 사용자만 로그인 실패**하는 현상이 난다. 전사 중 일부만 안 되면 이쪽을 의심한다.

### 4. 실패 사유를 구분한다 — 단, 가려야 할 것은 가린다

AD bind 실패는 전부 `LDAP error code 49`로 온다. 실제 사유는 메시지 안의 `data {코드}`에 들어 있다.

```java
private IllegalArgumentException toAuthException(String message) {
    if (message != null) {
        if (message.contains("data 775")) {
            return new IllegalArgumentException("계정이 잠겼습니다. 잠시 후 다시 시도하거나 관리자에게 문의해 주세요.");
        }
        if (message.contains("data 532") || message.contains("data 773")) {
            return new IllegalArgumentException("비밀번호가 만료되었습니다. 비밀번호를 변경한 후 로그인해 주세요.");
        }
        if (message.contains("data 533") || message.contains("data 701")) {
            return new IllegalArgumentException("사용할 수 없는 계정입니다. 관리자에게 문의해 주세요.");
        }
    }
    // 그 외(자격증명 오류·사용자 없음)는 동일 메시지
    return new IllegalArgumentException("사용자 ID 또는 비밀번호가 올바르지 않습니다.");
}
```

주요 코드는 이렇다.

| `data` 코드 | 의미 |
|---|---|
| `525` | 사용자 없음 |
| `52e` | 자격증명 불일치 |
| `530` | 허용 시간대 외 로그인 |
| `531` | 허용 워크스테이션 외 로그인 |
| `532` | 비밀번호 만료 |
| `533` | 계정 비활성 |
| `701` | 계정 만료 |
| `773` | 비밀번호 변경 필요 |
| `775` | 계정 잠김 |

여기 **보안과 사용성의 균형**이 있다.

구분해서 알려주는 쪽: **잠김·만료·비활성.** 이걸 "비밀번호가 틀렸습니다"로 뭉개면 사용자가 계속 재시도하고, 그러면 **잠금이 더 심해진다.** 실제로 그런 문의가 들어왔다. 게다가 이 세 가지는 "계정이 존재한다"는 정보를 이미 전제하지 않는다 — 공격자가 유용하게 쓸 정보가 아니다.

가리는 쪽: **`525`(사용자 없음)와 `52e`(비밀번호 불일치).** 이 둘을 구분해서 알려주면 **계정 존재 여부를 확인하는 도구**가 된다. ID만 바꿔가며 때려보면 유효한 계정 목록을 만들 수 있다. 그래서 둘 다 같은 문구로 응답한다.

### 비밀번호 로깅은 절대 금지, 대신 진단 정보만

bind 실패 원인을 찾을 때 "비밀번호가 제대로 전달됐는지"가 궁금해진다. 그렇다고 찍으면 안 된다.

```java
if (log.isDebugEnabled()) {
    boolean hasEdgeWhitespace = !rawPassword.equals(rawPassword.strip());
    log.debug("AD bind 시도 (url={}, principal={}, localUserId={}, pwLength={}, pwHasEdgeWhitespace={})",
            adProperties.url(), principal, localUserId, rawPassword.length(), hasEdgeWhitespace);
}
```

**길이와 앞뒤 공백 혼입 여부만** 남긴다. 실제로 이 로그로 잡은 게 있다. 모바일 키보드가 붙인 **끝의 공백 한 칸** 때문에 bind가 실패하고 있었다. 길이가 예상보다 1 크고 `hasEdgeWhitespace`가 true로 찍혀서 바로 보였다.

이 정도도 민감하긴 하다. `isDebugEnabled()`로 감싸서 평소에는 안 남게 하고, 진단이 끝나면 레벨을 되돌린다.

### 사번 체계가 시스템마다 다르다

사내 AD는 접두가 붙은 전체 사번을, 로컬 테이블은 접두를 뗀 사번을 쓰고 있었다.

```java
/** 전사 공통 사번 접두. AD 인증은 전체 사번으로, 로컬 계정은 접두를 뗀 사번으로 관리한다. */
private static final String LOCAL_USER_ID_PREFIX = "10001";

private String toLocalUserId(String adUserId) {
    return adUserId.startsWith(LOCAL_USER_ID_PREFIX)
            ? adUserId.substring(LOCAL_USER_ID_PREFIX.length())
            : adUserId;
}
```

**bind는 전체 사번으로, 반환은 로컬 사번으로** 한다. 하드코딩된 접두가 마음에 들진 않지만, 조직 전체의 식별자 체계를 바꿀 수는 없으니 경계면에서 변환하는 게 현실적인 답이었다. 중요한 건 **그 변환이 한 군데에만 있는 것**이다. 여기저기서 `substring(5)`를 하기 시작하면 수습이 안 된다.

## OIDC 리다이렉트를 SPA에서 다루기

Entra ID 로그인은 OAuth 2.0 인가 코드 흐름이다. 브라우저를 Microsoft 로그인 페이지로 보냈다가, 인증이 끝나면 우리 콜백으로 코드를 들고 돌아온다.

처음엔 교과서대로 서버가 리다이렉트를 보내게 했다.

```java
@GetMapping("/oauth2/m365/authorize")
public void authorize(HttpServletResponse response) throws IOException {
    response.sendRedirect(oidcService.buildAuthorizeUrl(state));
}
```

**두 가지로 깨졌다.**

**하나.** 설정이 잘못됐거나 오류가 나면, 이 엔드포인트는 리다이렉트 대신 **JSON 에러 응답**을 돌려준다. 그런데 브라우저는 전체 페이지 이동으로 이 URL에 와 있다. 그래서 사용자는 흰 화면에 **JSON이 날것으로 찍힌 것**을 본다. 최악의 에러 화면이다.

**둘.** 프론트와 API의 오리진이 다를 때, `sendRedirect`의 상대 경로가 **API 오리진 기준 절대 URL로 변환**된다. 그러면 콜백이 엉뚱한 오리진으로 돌아와 401이 났다.

URL을 JSON으로 돌려주고 이동은 프론트가 하게 바꿨다.

```java
@GetMapping("/oauth2/m365/authorize-url")
public ApiResponse<AuthorizeUrlResponse> authorizeUrl(HttpServletResponse response) {
    // Why: 예전엔 이 엔드포인트로 브라우저를 전체 페이지 이동시켜, 미설정·오류 시 JSON 오류가
    //      그대로 노출되거나 리다이렉트가 API 오리진으로 튕겨 401 이 났다. URL 을 JSON 으로 돌려주고
    //      실제 이동은 프론트가 수행해, 실패는 프론트에서 안내 팝업으로 처리한다.
    String state = issueState(response);       // state 는 httpOnly 쿠키로 심는다
    return ApiResponse.ok(new AuthorizeUrlResponse(oidcService.buildAuthorizeUrl(state)));
}
```

```ts
async function startSsoLogin() {
  try {
    const { authorizeUrl } = await apiRequest<{ authorizeUrl: string }>('/auth/oauth2/m365/authorize-url')
    window.location.href = authorizeUrl
  } catch (error) {
    showLoginError('사내 계정 로그인을 시작할 수 없습니다. 관리자에게 문의해 주세요.')
  }
}
```

이러면 **실패가 프론트의 에러 처리로 들어온다.** 사용자는 정상적인 안내 팝업을 보고, 로그인 화면에 그대로 남는다.

`state`는 여전히 **httpOnly 쿠키**로 심는다. CSRF 방지용 난수라 자바스크립트가 들고 있을 이유가 없다. 콜백에서 쿼리의 `state`와 쿠키의 값을 비교해 일치하지 않으면 거부한다.

> OIDC 흐름을 SPA에 붙일 때는 **"브라우저를 어디로 보낼지 누가 정하는가"**를 먼저 정하는 게 좋다. 서버가 302로 보내는 방식은 서버 렌더링 앱에는 맞지만, SPA에서는 에러 처리가 통째로 빠진다.
{: .prompt-tip }

## 돌아보며

**잘한 것**

- **인증과 인가를 분리한 것.** 사내 계정으로 인증하되 권한은 로컬 테이블에서 본다. AD 전 직원이 들어오는 걸 막았고, 나중에 로그인 수단이 하나 더 늘어도 인가 쪽은 안 건드린다
- **access를 메모리에, refresh를 httpOnly 쿠키에.** XSS와 CSRF를 양쪽에서 좁혔다
- **외부 시스템 호출에 타임아웃.** AD가 느려졌을 때 서비스 전체가 멈추는 걸 막았다
- **에러를 어디서 처리할지 정한 것.** OIDC URL을 JSON으로 돌린 게 그 결과다

**아쉬운 것**

- **토큰 종류 검사가 `isAccessToken` 하나뿐이었다.** refresh만 막으면 된다고 생각했는데, 나중에 다른 용도의 토큰이 늘어나면서 구멍이 됐다. 처음부터 "access가 아닌 건 전부 거부"로 짰어야 했다
- **사번 접두가 상수로 하드코딩돼 있다.** 설정으로 뺐어야 한다
- **refresh 토큰 회전(rotation)을 안 넣었다.** 유출되면 수명 내내 유효하다
- **`JwtException`을 조용히 삼킨다.** 운영에서 "로그인이 안 돼요"를 디버깅할 때 단서가 없다. 토큰 파싱 실패를 (토큰 내용은 빼고) 메트릭으로라도 남겼어야 했다

제일 크게 남은 건, **인증 코드는 "동작한다"와 "안전하다"가 다르다**는 감각이다. HTTP Basic에서 JWT로 바꾸는 작업은 한 주면 끝나는데, 그 뒤로 몇 달에 걸쳐 토큰 종류·소유권·범위 같은 구멍이 하나씩 나왔다. 동작은 첫날부터 했다.
