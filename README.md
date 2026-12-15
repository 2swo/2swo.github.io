# 2swo의 개발일지

백엔드와 인프라를 다루며 부딪힌 문제와 그 해결 과정을 기록하는 기술 블로그입니다.

> <https://2swo.github.io>

## 무엇을 쓰나

개념 정리글보다 **실제로 겪은 문제**를 씁니다. 원인을 찾는 데 오래 걸렸던 것, 처음 택했다가
되돌린 선택, 그리고 각 선택이 치른 대가를 같이 적습니다.

| 분류 | 다루는 것 |
|---|---|
| `Infra` | Nginx, Docker, 배포 파이프라인, TLS·인증서, 리눅스 서버 |
| `Backend` | Spring Boot, 인증·인가, 데이터베이스, API 설계 |
| `Frontend` | React, 상태 관리 |
| `Architecture` | 레거시 이관, 구조 설계, 기술 선택의 근거 |

## 로컬에서 실행

```bash
bundle install
bundle exec jekyll serve      # http://127.0.0.1:4000
```

## 글 추가

`_posts/YYYY-MM-DD-slug.md` 로 만듭니다.

```yaml
---
title: 제목
date: 2026-12-22 21:00:00 +09:00
categories: [Infra, Nginx]     # 상위, 하위 2단계
tags: [nginx, tls, deploy]     # 소문자, 기존 태그 재사용
description: 검색 결과와 공유 카드에 쓰이는 한두 문장.
mermaid: true                  # 다이어그램을 쓸 때만
pin: true                      # 상단 고정할 때만
---
```

- 미래 날짜는 빌드에서 제외됩니다
- 카테고리는 2단계까지만 씁니다. 새 분류를 만들기 전에 기존 것으로 되는지 먼저 봅니다
- 태그는 기존 목록에서 고릅니다. 한 번만 쓸 태그는 만들지 않습니다

## 빌드 / 배포

`main` 에 푸시하면 GitHub Actions 가 빌드하고 `html-proofer` 로 링크를 검사한 뒤 배포합니다.

## 테마

[Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) (MIT) 를 포크해 사용합니다.
