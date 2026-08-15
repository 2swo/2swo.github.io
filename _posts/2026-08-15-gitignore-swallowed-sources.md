---
title: .gitignore가 소스 파일을 삼켜서 CI만 깨졌다
date: 2026-08-15 22:00:00 +09:00
categories: [Infra, Deploy]
tags: [git, ci-cd, troubleshooting]
description: 로컬에서는 멀쩡히 빌드되는데 CI에서만 "cannot find symbol"로 컴파일이 실패했다. 원인은 리포트 산출물을 무시하려고 넣은 .gitignore 한 줄이 DTO 소스까지 삼키고 있었던 것.
---

CI 파이프라인에서 컴파일이 깨졌다. 로컬에서는 아무 문제가 없었다.

```
error: cannot find symbol
  symbol:   class PeriodicInspection_EndRequestDto
```

클래스가 없다는 건데, 로컬에는 멀쩡히 있다. IDE에서도 잘 열리고 빌드도 통과한다. 짧지만 원인이 예상 밖이라 기록으로 남긴다.

## 확인 순서

"로컬은 되는데 CI는 안 된다"는 결국 **CI가 받은 소스가 내 로컬과 다르다**는 뜻이다. 둘 중 하나다.

1. 커밋을 안 했다
2. 커밋은 했는데 **파일이 저장소에 없다**

1번은 `git status`로 금방 확인된다. 깨끗했다. 그래서 2번을 봤다.

```bash
git ls-files | grep EndRequestDto
# (아무것도 안 나옴)
```

저장소에 없다. 로컬 디스크에는 있는데 git이 추적하지 않고 있었다. 그런데 `git status`에는 **untracked로도 안 나왔다.** 그 말은 무시되고 있다는 뜻이다.

```bash
git check-ignore -v src/main/java/com/example/api/domain/dto/result/PeriodicInspection_EndRequestDto.java
# .gitignore:53:*_*.java    src/main/java/.../PeriodicInspection_EndRequestDto.java
```

`git check-ignore -v`가 **어느 파일 몇 번째 줄의 어떤 패턴이** 이 파일을 무시하는지 정확히 알려준다. 이 명령을 알고 나면 비슷한 문제는 10초 만에 끝난다.

## 범인

```gitignore
# --- JasperReports runtime compile artifacts ---
javac.*.args
*.jrxml.java
*_*.java
```

리포트 템플릿을 런타임에 컴파일하면 중간 산출물이 생긴다. `.jrxml` 하나당 `report_1234567890.java` 같은 파일이 나와서, 그걸 무시하려고 `*_*.java`를 넣었다.

문제는 **이 패턴이 "언더스코어가 들어간 모든 .java 파일"을 의미**한다는 것이다. 그리고 우리 DTO 중에는 이런 이름이 있었다.

```
PeriodicInspection_EndRequestDto.java
PERF_EquipEntityResponseDto.java
PERF_EquipLocationResponseDto.java
```

전부 `*_*.java`에 걸린다. 리포트 산출물을 잡으려던 그물에 **멀쩡한 소스가 같이 걸렸다.**

## 왜 아무도 몰랐나

여기가 이 버그의 핵심이다. **파일을 만든 사람 로컬에서는 모든 게 정상**이기 때문이다.

- 파일은 디스크에 있다 → IDE가 읽고, 컴파일되고, 서버가 뜬다
- `git status`에 안 나온다 → **커밋할 게 없다고 보인다**
- `git add .`을 해도 추가되지 않는다 → 무시 대상이니까
- `git commit`은 다른 변경사항과 함께 성공한다

그래서 **"커밋했다"고 믿게 된다.** 실제로는 그 파일만 빠진 채 푸시됐다.

CI는 저장소를 새로 clone하니 그 파일이 없다. 그제야 드러난다. 다른 사람이 pull 받아도 똑같이 깨지는데, 보통 CI가 먼저 운다.

> `git add`가 조용히 아무 일도 안 하는 경우가 있다. 무시 대상 파일이 그렇다. 에러도 경고도 없다. 새 파일을 추가했는데 `git status`에 안 보이면 `git check-ignore -v`를 돌려보자.
{: .prompt-warning }

## 고친 방법

소스 디렉터리를 예외로 되살렸다.

```gitignore
# --- JasperReports runtime compile artifacts ---
javac.*.args
*.jrxml.java
*_*.java
!src/main/java/**/*.java
```

`!`는 negation 패턴이다. 앞에서 무시된 걸 다시 추적 대상으로 돌린다. 그리고 빠져 있던 세 파일을 추가했다.

```bash
git add -f src/main/java/.../PeriodicInspection_EndRequestDto.java
```

이미 무시 규칙에 걸리는 상태에서 급히 추가할 땐 `-f`(force)로도 된다. 다만 **규칙 자체를 안 고치면 다음에 또 생긴다.** 그래서 `!` 예외를 같이 넣었다.

### negation 패턴의 함정

`!`에는 알아둘 규칙이 하나 있다.

> **부모 디렉터리가 무시되면, 그 안의 파일을 `!`로 되살릴 수 없다.**

```gitignore
build/
!build/keep-me.txt     # 동작하지 않는다
```

git은 성능을 위해 무시된 디렉터리를 아예 탐색하지 않기 때문이다. 위 경우는 이렇게 써야 한다.

```gitignore
build/*
!build/keep-me.txt
```

우리 경우는 무시 대상이 디렉터리가 아니라 파일 패턴(`*_*.java`)이라 `!`가 그대로 먹혔다.

## 더 나은 규칙

사실 `!` 예외를 붙이는 것보다 **애초에 패턴을 좁게 쓰는 게** 맞았다.

```gitignore
# ❌ 언더스코어가 들어간 모든 자바 파일
*_*.java

# ✅ 산출물이 생기는 경로로 한정
/build/generated/**/*.java
src/main/resources/reports/*_*.java
```

무시 패턴은 **"무엇을 무시할지"가 아니라 "어디에 있는 무엇을 무시할지"로 쓰는 쪽**이 안전하다. 확장자나 이름 패턴만으로 전역에 거는 규칙은 언젠가 의도하지 않은 걸 삼킨다. 특히 `*`로 시작하는 패턴은 저장소 어디서든 매칭된다는 걸 잊기 쉽다.

그리고 **빌드 산출물은 애초에 소스 트리 밖에 두는 게** 가장 깔끔하다. 산출물과 소스가 같은 디렉터리에 섞여 있으면 어떤 무시 규칙을 써도 아슬아슬하다.

## 비슷한 사고를 막는 방법

이 종류의 문제는 "조심하자"로는 안 막힌다. 로컬에서 증상이 없기 때문이다. 몇 가지 장치를 생각해 볼 수 있다.

**무시된 파일을 확인하는 명령을 알아두기.**

```bash
# 무시되고 있는 파일 목록 (디스크에는 있지만 추적 안 되는 것들)
git status --ignored --short

# 특정 파일이 왜 무시되는지
git check-ignore -v <경로>

# 추적 중이 아닌 소스 파일 찾기
comm -23 <(find src -name '*.java' | sort) <(git ls-files 'src/**/*.java' | sort)
```

마지막 명령을 CI에 넣으면 **소스 디렉터리에 추적되지 않는 `.java`가 있을 때 빌드를 실패**시킬 수 있다. 우리는 아직 안 넣었는데, 이런 종류의 누락은 사람이 눈치채기 어려우니 자동화 대상이 맞다.

**새 파일을 추가한 커밋은 CI 결과를 보고 넘어가기.** 당연한데, 로컬 빌드가 통과하면 그냥 넘어가게 된다. 파일을 "추가"한 커밋은 로컬 빌드가 보장해주는 게 없다.

## 정리

- "로컬은 되는데 CI만 깨진다"면 **CI가 받은 소스가 다르다.** `git ls-files`로 저장소에 파일이 있는지부터 확인한다
- `git add`는 무시 대상 파일에 대해 **조용히 아무것도 안 한다.** 에러가 없다고 추가된 게 아니다
- `git check-ignore -v`가 어느 규칙이 범인인지 바로 알려준다
- 무시 패턴은 **경로로 한정**한다. `*_*.java` 같은 전역 패턴은 언젠가 소스를 삼킨다
- `!` negation은 **부모 디렉터리가 무시되면 동작하지 않는다**

한 줄짜리 설정이 며칠 뒤에 다른 사람의 CI를 깨뜨릴 수 있다는 게, 이 일에서 가장 오래 남은 감상이다.
