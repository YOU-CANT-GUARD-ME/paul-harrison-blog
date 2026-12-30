---
title: A 모듈 준비
description: A과제(서버 통신) 공부한 거 순서대로 정리
date: 2026-12-15
tags:
  - flutter
  - learning
---

A과제 준비하면서 공부한 거 하나씩 정리해 두는 곳. 나중에 까먹으면 여기 와서 다시 보려고 만들었다.

연습용 서버는 전부 jsonplaceholder(https://jsonplaceholder.typicode.com) 쓰고 있다.

1. [[learning/competition/a-module/01-get-json|1. GET + JSON]]: 서버에서 글 하나 받아와서 화면에 띄우기
2. [[learning/competition/a-module/02-listview|2. 리스트를 ListView로]]: 글 100개 받아와서 목록으로 보여주기
3. [[learning/competition/a-module/03-detail|3. 상세 화면]]: 목록에서 누르면 그 글만 따로 보여주기
4. [[learning/competition/a-module/04-model|4. 모델 클래스 (fromJson)]]: `post["title"]` 대신 `post.title`로 쓰기
5. [[learning/competition/a-module/05-loading-error|5. 로딩 / 에러 / 빈 화면]]: 인터넷 끊겨도 안 멈추게, 다시 시도 버튼
6. [[learning/competition/a-module/06-search|6. 검색]]: 제목으로 검색해서 목록 걸러내기
7. [[learning/competition/a-module/07-login|7. 로그인 + 토큰]]: POST로 로그인하고 토큰으로 내 정보 가져오기
8. [[learning/competition/a-module/08-crud|8. 추가 / 삭제 / 수정 (CRUD)]]: 글 추가(POST), 삭제(DELETE), 수정(PUT)
9. [[learning/competition/a-module/09-save-login|9. 로그인 저장 (SharedPreferences)]]: 앱 껐다 켜도 로그인 유지, 로그아웃
10. [[learning/competition/a-module/10-vinyl-login-signup|10. 실전 과제: Vinyl Groove 로그인 / 회원가입]]: 2026 전국대회 과제 화면 만들어 보기
11. [[learning/competition/a-module/11-vinyl-home-explore|11. 실전 과제: Vinyl Groove 홈 / 탐색]]: 아래 바, 탭 정렬, 검색 + 필터 + 그리드
12. [[learning/competition/a-module/12-vinyl-detail|12. 실전 과제: Vinyl Groove 상세]]: id로 받아오기, 코드를 Map으로 글자 바꾸기

순서대로 보는 게 좋다. 뒤에 거가 앞에 거를 그대로 쓴다.

시작하기 전에 해야 되는 거 두 개:

- `pubspec.yaml`에 http 패키지 추가 (`flutter pub add http`)
- 안드로이드는 `AndroidManifest.xml`에 인터넷 권한 넣기. 이거 안 하면 실제 폰에서 아무것도 안 온다.

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```
