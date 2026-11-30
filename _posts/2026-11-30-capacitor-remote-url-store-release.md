---
title: 웹앱을 Capacitor로 감싸 스토어에 올리기 — 원격 URL 로딩의 득과 실
date: 2026-11-30 21:30:00 +09:00
categories: [Release, Store]
tags: [capacitor, android, google-play, app-store, deploy]
description: 이미 있는 반응형 웹앱을 네이티브 쉘로 감싸 Play 스토어에 올렸다. 번들을 넣지 않고 원격 URL을 띄우는 방식을 택한 이유와, 그 대가로 따라온 오프라인·외부 로그인·심사 문제. keystore와 버전 관리까지.
---

현장에서 쓰는 업무 시스템을 앱으로도 내놓아야 했다. 이미 **반응형 웹앱이 돌고 있었고**, 모바일 화면도 따로 맞춰둔 상태였다.

네이티브를 새로 짤 이유가 없어서 [Capacitor](https://capacitorjs.com/)로 감쌌다. 이 글은 그때 내린 결정 하나와, 그 결정이 끌고 온 문제들에 대한 기록이다.

## 핵심 결정: 번들을 넣지 않고 원격 URL을 띄운다

Capacitor의 기본 방식은 **웹 빌드 산출물을 앱 안에 넣는 것**이다. `dist/`를 앱 자산으로 복사해서 WebView가 로컬 파일을 연다.

우리는 반대로 갔다. 앱 안에는 거의 아무것도 넣지 않고, **배포된 웹 서버의 URL을 그대로 띄운다.**

```ts
const PROD_SERVER_URL = 'https://app.example.com'
const serverUrl = process.env.CAPACITOR_SERVER_URL || PROD_SERVER_URL

const config: CapacitorConfig = {
  appId: 'com.example.app',
  appName: 'MyApp',
  webDir: 'dist',          // 원격 로딩이어도 CLI 가 초기 폴백 번들로 요구한다
  server: {
    url: serverUrl,
    cleartext: serverUrl.startsWith('http://'),
    androidScheme: 'https',
  },
}
```

이유는 하나였다.

> **화면이 추가되어도 앱을 재빌드·재심사 없이 웹 배포만으로 반영된다.**

업무 시스템이라 화면이 계속 늘어난다. 매번 스토어 심사를 기다릴 수는 없었다. 이 방식이면 앱은 껍데기일 뿐이고, 기능 추가는 평소 하던 웹 배포로 끝난다.

프론트가 **상대경로 `/api`로만 호출**하도록 이미 돼 있었던 것도 컸다. 앱이 웹과 같은 오리진을 띄우니 CORS 설정을 건드릴 게 없다.

### 기본값을 운영 도메인으로 둔 이유

```ts
const serverUrl = process.env.CAPACITOR_SERVER_URL || PROD_SERVER_URL
```

환경변수를 **주입하지 않으면 운영 도메인**이 되게 했다. 반대로 하면, 즉 기본값을 dev로 두면 **스토어 릴리즈 빌드가 실수로 개발 서버를 가리킬 수 있다.**

이건 되돌릴 수 없는 종류의 실수다. 이미 심사를 통과해 배포된 앱이 개발 서버를 바라보고 있으면, 고치려면 새 버전을 올려 다시 심사를 받아야 한다. 그사이 사용자는 개발 DB를 쓴다.

그래서 **실수했을 때 덜 위험한 쪽을 기본값으로** 뒀다. 로컬이나 dev로 띄우는 건 명시적으로 넘긴다.

```bash
CAPACITOR_SERVER_URL=http://10.0.2.2:80 npx cap sync          # Android 에뮬레이터
CAPACITOR_SERVER_URL=https://dev.example.com npx cap sync     # 개발 서버
npx cap sync                                                   # 운영 (기본값)
```

`10.0.2.2`는 Android 에뮬레이터에서 **호스트 머신의 localhost**를 가리키는 특수 주소다. 에뮬레이터 안의 `localhost`는 에뮬레이터 자신이라 로컬 개발 서버에 닿지 않는다.

## 대가 ①: 네트워크가 끊기면 아무것도 안 뜬다

번들이 없으니 **오프라인이면 흰 화면이거나 안드로이드 기본 오류 페이지**다. 현장에서 쓰는 앱인데 지하 기계실처럼 신호가 약한 곳이 많았다.

Capacitor에 이 경우를 위한 설정이 있다.

```ts
  server: {
    url: serverUrl,
    errorPath: 'offline.html',
  },
```

`errorPath`는 **원격 로딩 모드에서도 로컬 사본으로 응답하는 유일한 경로**다. 메인 페이지 로딩이 실패하면 앱에 내장된 안내 화면을 띄운다.

여기 함정이 하나 있다. 이 파일이 앱 자산으로 복사되려면 **웹 빌드 산출물 안에 있어야** 한다.

```bash
pnpm build        # dist/offline.html 생성
npx cap sync      # android/app/src/main/assets/public 로 복사
```

순서를 바꾸면 복사가 안 된다. `cap sync`만 다시 돌려도 소용없다. 빌드부터 해야 한다.

## 대가 ②: 외부 로그인이 브라우저로 튄다

소셜 로그인을 붙여뒀는데, 앱에서 누르면 **외부 브라우저가 열리고 거기서 로그인이 끝났다.** 그러고는 앱으로 안 돌아왔다.

Android의 WebView는 **허용 목록 밖의 주소로 이동하면 외부 브라우저로 넘긴다.** 로그인 제공자 도메인이 목록에 없으니 당연한 동작이었다.

```ts
  server: {
    url: serverUrl,
    allowNavigation: ['*.kakao.com', '*.daum.net', '*.naver.com'],
  },
```

제공자 도메인을 열어주면 **WebView 안에서 로그인이 끝나고 우리 콜백으로 돌아온다.**

도메인을 세 개 넣은 이유가 있다. 로그인 과정이 한 도메인에서만 일어나지 않는다. 중간에 계정 선택이나 약관 동의가 **다른 도메인으로 넘어갔다가** 돌아온다. 하나만 열면 그 중간 단계에서 또 튄다. 실제로 로그를 보면서 하나씩 추가했다.

> `allowNavigation`은 **WebView가 열 수 있는 범위를 넓히는 것**이다. 필요한 도메인만 최소로 넣는다. 와일드카드를 넓게 쓰면 앱 안에서 임의의 사이트가 열릴 수 있다.
{: .prompt-warning }

## 대가 ③: 심사에서 "웹사이트 아니냐"는 질문을 받는다

가장 큰 리스크다. 애플의 [앱 심사 지침 4.2 (Minimum Functionality)](https://developer.apple.com/kr/app-store/review/guidelines/)는 **웹사이트를 그대로 포장한 앱**을 거부한다.

심사자가 묻는 건 "어떻게 만들었느냐"가 아니라 **"Safari로 웹사이트를 여는 것과 뭐가 다르냐"**다. 원격 URL 로딩은 구조상 이 질문에 가장 취약한 방식이다. 개발자 포럼에는 WebView 기반 앱이 4.2로 반복 반려된 사례가 꾸준히 올라온다. 푸시 알림이나 위치 같은 기능을 하나 붙이는 것만으로는 충분하지 않다는 답이 많다.

Google Play는 상대적으로 관대하다. 우리는 **Play부터 올렸고, 심사를 통과했다.**

iOS는 같은 구조로 그대로 가면 위험하다고 보고 있다. 넘기려면 "앱에서만 되는 것"이 실제로 있어야 한다. 현장 업무 앱이라면 후보가 몇 가지 있다.

- 카메라로 찍어 바로 올리기 (브라우저 파일 선택과 다른 경험)
- 오프라인에서 입력해두고 복구되면 전송
- 푸시로 점검 일정 알림
- 생체 인증으로 잠금

중요한 건 이것들을 **네이티브로 구현해서 앱의 핵심 동선에 넣는 것**이다. 메뉴 구석에 기능 하나 추가하는 식으로는 안 된다는 게 포럼 사례들의 공통된 이야기다.

**원격 URL 로딩은 "재심사 없이 배포"를 얻는 대신 "심사를 통과하기 어려워지는" 것을 내준다.** 이 교환을 알고 선택하는 것과 모르고 하는 것은 다르다.

## keystore — 그리고 내가 문서에 잘못 적었던 것

Android 릴리즈 빌드는 **릴리즈 keystore로 서명**해야 한다.

```powershell
keytool -genkeypair `
  -alias myapp `
  -keyalg RSA -keysize 2048 `
  -validity 36500 `
  -keystore keystore\myapp-release.jks `
  -storetype JKS
```

`-validity 36500`은 100년이다. 인증서가 만료되면 업데이트를 못 올리니 길게 잡는다.

keystore 파일과 비밀번호는 **저장소에 올리지 않는다.**

```
# android/keystore.properties  ← .gitignore
storeFile=keystore/myapp-release.jks
storePassword=...
keyAlias=myapp
keyPassword=...
```

```gradle
signingConfig keystoreProperties['storeFile'] ? signingConfigs.release : signingConfigs.debug
```

`keystore.properties`가 없으면 debug 키로 서명된다. 로컬 검증은 되고 스토어 업로드는 안 된다. 팀원이 체크아웃했을 때 빌드가 깨지지 않으면서도 실수로 debug 빌드를 올릴 수는 없게 되는 구조다.

### 잘못 적었던 것

내가 쓴 릴리즈 문서에 이렇게 적어뒀다.

> 분실 시 Play Store 상 같은 앱의 업데이트가 **영구적으로 불가능**해지므로...

이건 **반쯤만 맞다.** 정확히는 **어떤 키를 분실했느냐**에 따라 다르다.

AAB(Android App Bundle)로 올리면 [Play App Signing](https://developer.android.com/studio/publish/app-signing)을 쓰게 되고, 여기서 키가 **둘로 나뉜다.**

| 키 | 보관 | 용도 | 분실하면 |
|---|---|---|---|
| **업로드 키** | 내가 보관 | Play Console에 올릴 AAB 서명 | **재설정 가능** |
| **앱 서명 키** | Google이 보관 | 기기에 배포되는 APK 서명 | 해당 없음 (Google이 관리) |

즉 우리가 만든 `.jks`는 **업로드 키**이고, 이걸 잃어버려도 Play Console에서 업로드 키 재설정을 요청할 수 있다. 앱이 영원히 죽지 않는다.

"분실하면 끝"은 **Play App Signing을 쓰지 않고 APK를 직접 서명해 올리는 경우**의 이야기다. 구글 문서도 그 경우에 대해 "keystore를 잃으면 새 패키지명으로 새 앱을 내는 것 말고는 업데이트할 수 없다"고 적고 있고, 그래서 Play App Signing과 AAB를 권한다.

그래도 **백업은 해야 한다.** 재설정은 가능하지만 즉시 되는 게 아니라 요청과 처리 시간이 든다. 급히 핫픽스를 올려야 할 때 그 며칠이 치명적일 수 있다.

문서는 고쳤다. 여기서 배운 건 따로 있다. **내가 쓴 경고가 정확한지 확인하지 않고 적었다.** "키를 잃으면 끝"은 널리 퍼진 말이라 의심 없이 받아 적었는데, 우리가 쓰는 방식(AAB + Play App Signing)에는 그대로 들어맞지 않았다. 겁을 주는 문장일수록 근거를 확인해야 한다. 안 그러면 **틀린 이유로 옳은 행동(백업)을 하게 되고**, 다음 사람은 왜 그래야 하는지 모른 채 따른다.

## 버전 — 두 파일을 같이 올린다

```
versionName  1.0.0   ← 사용자에게 보이는 값, Semantic Versioning
versionCode  1       ← 스토어 내부 식별자, 단조 증가 정수
```

Play 스토어는 **같은 versionCode를 두 번 받지 않는다.** 올릴 때마다 +1 한다.

귀찮은 건 **플랫폼마다 파일이 다르다**는 것이다.

| 플랫폼 | 파일 | 키 |
|---|---|---|
| Android | `android/app/build.gradle` | `versionCode` / `versionName` |
| iOS | `ios/App/App.xcodeproj/project.pbxproj` | `CURRENT_PROJECT_VERSION` / `MARKETING_VERSION` |

한쪽만 올리면 두 스토어의 버전이 어긋난다. 지금은 손으로 관리하는데, CI를 붙인다면 `GITHUB_RUN_NUMBER`나 날짜 기반으로 `versionCode`를 주입하는 게 맞다. **사람이 매번 기억해야 하는 숫자는 언젠가 틀린다.**

## 스토어가 요구하는 '기능'들

코드를 더 써야 했던 건 기능 요구가 아니라 **스토어 정책** 때문이었다.

**계정 삭제.** 앱에서 계정을 만들 수 있으면 **앱 안에서 삭제할 수 있어야 한다.** 양 스토어 공통 요구다. Google은 웹에서도 삭제 경로를 제공하라고 한다. "고객센터에 문의하세요"로는 통과하지 않는다. 회원 탈퇴 API를 이때 열었다.

**지원 연락처.** 사용자가 문의할 수 있는 수단이 앱 안이나 스토어 등록정보에 있어야 한다. 문의하기 화면을 넣었다.

**개인정보처리방침 URL.** 공개된 주소여야 하고, 앱이 실제로 수집하는 항목과 맞아야 한다.

**데이터 보안 양식 (Play).** 어떤 데이터를 수집하고 어디에 쓰는지 신고한다. 여기 적은 내용과 앱의 실제 동작이 다르면 나중에 문제가 된다.

**대상 API 수준.** Play는 신규 앱과 업데이트에 최소 대상 API 수준을 요구하고, 매년 올라간다. Capacitor 버전을 올리면 대개 따라오지만, 출시 직전에 확인하는 게 아니라 **미리 확인해야** 한다.

> 이 다섯 가지는 전부 **"개발 다 됐다" 이후에 발견되는 것들**이다. 그리고 전부 코드를 써야 한다. 출시 일정을 잡을 때 이 몫을 따로 빼두는 게 좋다.
{: .prompt-tip }

## 모바일 쉘이라 생긴 잔일들

마지막으로, 웹에서는 없던 문제들.

**시스템 바에 화면이 가린다.** 상단 상태바와 하단 내비게이션 바 영역을 피해야 한다. `safe-area-inset-*` 환경변수로 패딩을 준다.

```css
padding-top: env(safe-area-inset-top);
padding-bottom: env(safe-area-inset-bottom);
```

**스플래시와 인트로.** 원격 URL 로딩은 **첫 화면이 뜰 때까지 네트워크를 기다린다.** 그 공백이 "앱이 안 켜지네"로 느껴진다. 인트로를 몇 초 보여주면 체감이 꽤 달라진다. 다만 **실제로 로딩이 끝났는데도 인트로를 붙잡아 두면** 그건 그냥 느린 앱이다.

**다크 모드 스플래시.** 처음엔 라이트/다크 두 벌을 만들었는데, 아이콘 배경이 어두운 단색이라 두 모드에서 똑같아 보였다. 지웠다. **설정할 수 있다고 다 설정할 필요는 없다.**

## 정리

- 이미 반응형 웹앱이 있다면 **Capacitor 쉘이 가장 빠른 길**이다
- **원격 URL 로딩**은 재심사 없이 기능을 배포할 수 있게 해준다. 대신 오프라인 화면, 외부 로그인 이탈, 그리고 **애플 4.2 심사 리스크**를 떠안는다
- 환경 기본값은 **실수했을 때 덜 위험한 쪽**으로 둔다 (dev가 아니라 prod)
- `allowNavigation`은 로그인 흐름이 거치는 **모든 도메인**이 필요하다. 하나만 빠져도 거기서 튄다
- AAB + Play App Signing을 쓰면 우리가 가진 건 **업로드 키**다. 분실해도 재설정할 수 있다. "분실하면 끝"은 APK 직접 서명 시절의 이야기
- 겁주는 경고일수록 **내 상황에 맞는지 확인하고 적는다**
- `versionCode`는 단조 증가, Android·iOS 두 파일. 사람이 기억할 일을 CI로 넘긴다
- **계정 삭제·지원 연락처·개인정보처리방침·데이터 보안 양식·대상 API**는 개발이 끝난 뒤에 발견된다. 일정에 미리 넣어둔다
