---
title: AOP로 멀티테넌트 데이터 접근을 한 곳에서 막기
date: 2026-09-14 21:00:00 +09:00
categories: [Backend, Spring]
tags: [spring, java, security, api-design]
description: 모든 컨트롤러가 받는 테넌트 식별자를 서비스마다 검증하는 대신, Around 어드바이스로 파라미터를 가로채 한 곳에서 치환·검증한 이야기. 배치 저장에서 났던 IDOR과 그 교훈까지.
---

여러 조직이 한 시스템을 같이 쓰는 B2B 업무 시스템에서는, 거의 모든 API가 **"어느 조직의 데이터인가"**를 나타내는 식별자를 받는다. 이 글에서는 그 값을 `tenantCd`라고 부르겠다.

```http
GET /api/equipment?tenantCd=A001
POST /api/inspection    { "tenantCd": "A001", ... }
```

문제는 이 값이 **클라이언트가 보내는 값**이라는 점이다. 로그인 사용자가 A001 소속인데 요청에 `tenantCd=B002`를 넣으면? 서버가 아무 검사도 안 하면 남의 조직 데이터가 그대로 넘어간다. 전형적인 **IDOR(Insecure Direct Object Reference)**이다.

## 처음 방식: 서비스마다 검증

처음엔 당연하게도 각 서비스에서 검증했다.

```java
@Service
public class EquipmentService {
    public List<EquipmentDto> list(String tenantCd) {
        LoginUser user = SecurityUtils.getCurrentUser();
        if (!tenantAccessMapper.belongsToCompany(tenantCd, user.getCompCd())) {
            throw new BusinessException(ErrorCode.ACCESS_DENIED);
        }
        return equipmentMapper.selectList(tenantCd);
    }
}
```

도메인이 10개쯤 되고 각 도메인에 조회·등록·수정·삭제·엑셀업로드가 붙으니, 이 네 줄이 수십 군데로 복제됐다. 복제된 코드의 문제는 양이 아니라 **빠뜨려도 티가 안 난다는 것**이다. 검증을 안 한 메서드도 테스트는 통과한다. 자기 조직 데이터로 테스트하면 멀쩡히 동작하니까.

실제로 새 화면을 추가하면서 한 메서드에서 검증이 누락됐고, 리뷰에서도 못 잡았다. "빠뜨리면 보안 구멍이 뚫리는데, 빠뜨렸는지 알 방법이 없는" 구조 자체가 문제라고 판단했다.

## 바꾼 방식: 컨트롤러 진입 지점에서 일괄 처리

접근 방향을 뒤집었다. **"각자 검증한다"에서 "검증을 거치지 않고는 컨트롤러에 들어올 수 없다"로.**

```java
@Aspect
@Component
@Order(1)
@RequiredArgsConstructor
public class TenantAccessAspect {

    private final TenantAccessValidator validator;

    @Around("execution(* com.example.api.domain..controller..*(..)) "
          + "&& !execution(* com.example.api.domain.controller.auth..*(..))")
    public Object enforceTenant(ProceedingJoinPoint joinPoint) throws Throwable {

        // 인증 전 요청은 통과 (로그인·공개 API)
        if (SecurityUtils.getCurrentUserOrNull() == null) {
            return joinPoint.proceed();
        }

        MethodSignature signature = (MethodSignature) joinPoint.getSignature();
        Method method = signature.getMethod();
        Object[] args = joinPoint.getArgs();
        String[] paramNames = signature.getParameterNames();

        if (method.isAnnotationPresent(SkipTenantAccess.class)) {
            return joinPoint.proceed(args);
        }

        for (int i = 0; i < args.length; i++) {
            args[i] = resolveArgument(args[i], paramNames[i], signature.getMethod().getParameters()[i]);
        }

        return joinPoint.proceed(args);   // ← 치환된 인자로 진행
    }
}
```

핵심은 마지막 줄의 `joinPoint.proceed(args)`다. `@Around`는 **인자를 바꿔서 원래 메서드를 호출할 수 있다.** 그래서 이 어드바이스는 "검사하고 통과/차단"이 아니라 **"검사하고 정규화한 값으로 바꿔치기"**를 한다.

`@Before`로는 안 되는 이유가 이것이다. `@Before`는 인자를 읽을 수만 있고 바꿀 수 없다. 단순 차단만 할 거면 충분하지만, 값을 보정하려면 `@Around`여야 한다.

## 값을 "검증"이 아니라 "해석"한다

검증기는 `boolean`을 돌려주지 않는다. **최종적으로 쓸 값을 돌려준다.**

```java
public String resolveTenantCd(String requested) {
    LoginUser user = SecurityUtils.getCurrentUser();

    if (user.isAdmin()) {
        if (!StringUtils.hasText(requested)) {
            throw new BusinessException(ErrorCode.INVALID_INPUT_VALUE, "테넌트 코드가 필요합니다.");
        }
        return requested.trim();
    }

    // 일반 사용자: 본인 회사 소속 테넌트인지 확인하고 돌려준다
    return resolveUserTenantCd(requested, user.getCompCd());
}
```

이 모양이 좋았던 점은 **역할별 규칙 차이를 한 군데로 모을 수 있다**는 것이다.

- 관리자는 모든 테넌트에 접근 가능하되, **값을 반드시 명시해야 한다.** 비워두면 "전체"가 아니라 에러다. 운영 중 실수로 전 조직 데이터를 긁는 사고를 막기 위해서다.
- 일반 사용자는 본인 회사 소속 테넌트만 허용한다.

필수가 아닌 파라미터용으로는 별도 메서드를 뒀다.

```java
public String resolveOptionalTenantCd(String requested) {
    LoginUser user = SecurityUtils.getCurrentUser();

    if (user.isAdmin()) {
        return StringUtils.hasText(requested) ? requested.trim() : null;  // null = 전체
    }
    if (!StringUtils.hasText(requested)) {
        return null;   // 서비스에서 회사 기준으로 필터
    }
    return resolveUserTenantCd(requested, user.getCompCd());
}
```

필수/선택 구분은 컨트롤러 시그니처에서 읽는다.

```java
private boolean isOptionalParameter(Parameter parameter) {
    RequestParam requestParam = parameter.getAnnotation(RequestParam.class);
    return requestParam != null && !requestParam.required();
}
```

`@RequestParam(required = false)`로 선언된 파라미터는 선택으로 간주한다. **컨트롤러가 이미 선언해둔 정보를 재사용**하므로 어드바이스용 어노테이션을 따로 붙일 필요가 없다.

## 인자 모양별로 다르게 처리한다

컨트롤러가 테넌트 코드를 받는 경로가 한 가지가 아니라서, 인자 타입별로 분기가 필요했다.

```java
// 1) 쿼리 파라미터 — 이름이 tenantCd인 String
if (arg instanceof String && "tenantCd".equals(paramNames[i])) {
    args[i] = optional ? validator.resolveOptionalTenantCd((String) arg)
                       : validator.resolveTenantCd((String) arg);
}

// 2) Map 바디 (레거시 화면이 쓰는 형태)
else if (arg instanceof Map<?, ?> map && map.containsKey("tenantCd")) {
    Map<String, Object> body = (Map<String, Object>) map;
    body.put("tenantCd", validator.resolveTenantCd((String) body.get("tenantCd")));
}

// 3) List 바디 — 배치 저장
else if (arg instanceof Iterable<?> iterable) {
    for (Object item : iterable) {
        TenantFieldSupport.applyTenantCd(item, validator::resolveTenantCd);
    }
}

// 4) 일반 DTO
else {
    TenantFieldSupport.applyTenantCd(arg, validator::resolveOptionalTenantCd);
}
```

### 3번이 뚫려 있었다

처음 구현에는 `Iterable` 분기가 **없었다.** 단일 DTO와 쿼리 파라미터만 처리하고, 컬렉션은 조용히 넘어갔다.

그 사이에 엑셀 업로드 기능이 들어왔다. 수백 행을 한 번에 저장하려고 API를 `List<AssetDto>`를 받는 일괄 저장으로 바꿨는데,

```java
@PostMapping("/assets/save-all")
public ApiResponse<Void> saveAll(@RequestBody List<AssetDto> assets) { ... }
```

이 순간 **그 엔드포인트만 테넌트 검증을 건너뛰게 됐다.** 리스트 안의 각 항목에 담긴 `tenantCd`는 아무도 안 봤다. 즉, 요청 본문을 손보면 남의 조직에 데이터를 쓸 수 있는 상태였다.

고친 건 위 코드의 3번 분기 한 블록이지만, 문제의 본질은 다른 데 있었다. **어드바이스가 "모르는 모양은 조용히 통과"시키도록 짜여 있었다는 것.** 기본값이 "통과"였다.

### 그래서 바꾼 것

지금은 처리되지 않은 모양이 있으면 알 수 있게 해두는 쪽으로 기울었다.

- 컨트롤러 파라미터 타입 목록을 테스트에서 훑어, **어드바이스가 다룰 줄 모르는 타입이 새로 들어오면 실패**시킨다
- 새 엔드포인트를 추가할 때 "이 API의 테넌트 식별자는 어느 인자에 실려 오는가"를 리뷰 체크리스트에 넣었다

> 보안 가드를 쓸 때 기본값은 "통과"가 아니라 "차단" 또는 "최소한 시끄럽게"여야 한다. 기본값이 통과면, 가드가 모르는 새 코드 모양이 들어오는 순간 조용히 구멍이 된다.
{: .prompt-warning }

## 숨은 전제: `-parameters` 컴파일 옵션

이 구조에는 쉽게 간과되는 전제가 하나 있다. `signature.getParameterNames()`로 **파라미터 이름을 읽는다**는 것.

자바는 기본적으로 컴파일하면서 파라미터 이름을 버린다. 바이트코드에는 `arg0`, `arg1`만 남는다. 그래서 `"tenantCd".equals(paramNames[i])` 비교가 영영 거짓이 된다. 보안 가드가 **아무 에러 없이 전부 통과**시키는 상태가 된다.

```groovy
tasks.withType(JavaCompile).configureEach {
    options.compilerArgs.add('-parameters')
    options.encoding = 'UTF-8'
}
```

이 한 줄이 빠지면 조용히 무력화된다. 빌드 설정이 보안 동작의 전제가 되는 구조라, 지금 생각하면 **파라미터 이름 대신 어노테이션(`@TenantCd`)으로 표시하는 쪽**이 더 나았을 것 같다. 어노테이션은 컴파일 옵션과 무관하게 살아남고, 컨트롤러를 읽을 때 의도도 더 분명하게 드러난다.

## 같은 자리에서 감사 필드도 채운다

어차피 모든 요청의 인자를 훑고 있으니, 등록자 필드도 여기서 채웠다.

```java
private void injectRegUser(Object arg) {
    if (arg == null) return;
    var user = SecurityUtils.getCurrentUserOrNull();
    if (user == null) return;
    try {
        Method setter = arg.getClass().getMethod("setRegUser", String.class);
        setter.invoke(arg, user.getUserId());
    } catch (ReflectiveOperationException ignored) {
        // regUser 필드가 없는 DTO는 그냥 넘어간다
    }
}
```

덕분에 **클라이언트가 보낸 등록자 값은 항상 서버 값으로 덮인다.** 남의 이름으로 데이터를 넣는 경로가 닫히고, 각 서비스에서 `dto.setRegUser(...)`를 호출하던 코드도 사라졌다.

리플렉션으로 세터를 찾는 방식은 깔끔하진 않다. 공통 인터페이스(`interface Auditable { void setRegUser(String id); }`)를 두고 `instanceof`로 거르는 게 정석이다. DTO 수십 개에 인터페이스를 다는 비용 때문에 리플렉션으로 갔는데, 메서드명을 오타 내면 **조용히 안 채워진다**는 대가가 있다. 다시 한다면 인터페이스 쪽을 택할 것 같다.

## 역할 체크는 `@Before`로 분리

테넌트 치환과 달리, 역할 검사는 인자를 바꿀 필요가 없어서 `@Before`로 뒀다.

```java
@Before("@within(com.example.api.auth.AdminOnly) || @annotation(com.example.api.auth.AdminOnly)")
public void requireAdmin() {
    validator.requireAdmin();
}
```

`@within`과 `@annotation`을 둘 다 쓴 게 포인트다. `@within`은 **클래스에 붙은** 어노테이션, `@annotation`은 **메서드에 붙은** 어노테이션에 매칭된다. 둘 중 하나만 쓰면 "컨트롤러 전체를 관리자 전용으로" 또는 "이 메서드만 관리자 전용으로" 중 한쪽이 안 먹는다.

## 트레이드오프

솔직히 적자면, 이 구조에는 분명한 단점이 있다.

**좋았던 것**

- 새 엔드포인트가 테넌트 검증을 **자동으로** 받는다. 빠뜨릴 수가 없다
- 역할별 규칙이 한 파일에 모여서, 정책이 바뀌어도 고칠 데가 한 곳이다
- 컨트롤러·서비스에서 보일러플레이트가 사라졌다

**대가**

- **동작이 코드에 안 보인다.** 컨트롤러만 읽으면 `tenantCd`가 중간에 바뀐다는 걸 알 수 없다. 처음 합류한 사람이 디버거로 값이 달라지는 걸 보고 당황하는 일이 실제로 있었다
- `@Order(1)`로 순서를 못 박았지만, 다른 어드바이스가 늘어나면 **순서 의존이 깨지기 쉽다**
- 파라미터 이름·세터 이름 같은 **문자열 규약에 기대는** 부분이 남아 있다. 컴파일러가 안 잡아준다
- `@SkipTenantAccess`가 탈출구인데, 이게 늘어나면 가드가 유명무실해진다. 지금은 쓸 때 사유를 주석으로 남기도록 했다

그래서 "AOP를 쓰자"가 교훈은 아니라고 생각한다. 정확히는 **빠뜨리면 보안 구멍이 되는 일은 사람이 매번 기억하게 두면 안 된다**는 쪽이다. AOP는 그걸 구조로 바꾸는 한 가지 방법이고, 대신 "마법처럼 동작하는 코드"라는 비용을 치른다. 그 비용을 감당할 만한 건 **누락의 결과가 보안 사고일 때** 정도다. 단순 편의를 위해서라면 이렇게까지 안 할 것 같다.

## 정리

- 클라이언트가 보내는 식별자는 **전부 신뢰하지 않는다.** 서버에서 해석해 덮어쓴다
- 검증기는 `boolean`보다 **쓸 값을 돌려주는 편**이 역할별 분기를 모으기 좋다
- `@Around`로 `proceed(args)`를 쓰면 인자 자체를 정규화할 수 있다
- 컬렉션 바디(`List<T>`)는 **별도 분기가 필요하다.** 단일 DTO만 처리하면 배치 API에서 뚫린다
- 가드의 기본값은 "통과"가 아니라 "차단"이나 "실패"여야 한다
- 파라미터 이름에 의존한다면 `-parameters`가 전제다. 어노테이션 표시가 더 안전하다
