---
title: 6. 검색
description: 글 제목으로 검색해서 목록 걸러내기
date: 2026-12-17
tags:
  - flutter
  - learning
---

> 이미 받아온 글 중에서 내 앱이 걸러낸다. 서버한테 다시 안 물어봄.

## 핵심 개념

- 리스트 두 개: `posts` = **선반** (원본, 안 건드림), `shown` = **식탁** (화면에 보여줄 것)
- 받아온 직후 `shown = posts;`
- `map` = 하나하나 **바꾸기**, `where` = 하나하나 **거르기**
- 대소문자 무시하려면 둘 다 `toLowerCase()`
- `onChanged: search` (괄호 없이 이름만)
- Column 안의 ListView는 `Expanded`로 감싸기

## 코드

```dart
List<Post> posts = [];
List<Post> shown = [];

void search(String text) {
  setState(() {
    shown = posts.where((p) => p.title.toLowerCase().contains(text.toLowerCase())).toList();
  });
}

Column(
  children: [
    TextFormField(onChanged: search),
    Expanded(
      child: shown.isEmpty
          ? Center(child: Text("검색 결과가 없어요."))
          : ListView.builder(
              itemCount: shown.length,
              itemBuilder: (context, index) {
                final post = shown[index];
                return ListTile(title: Text(post.title));
              },
            ),
    ),
  ],
)
```

## 조심

- ListView는 이제 `posts`가 아니라 `shown` (itemCount, [index] 둘 다)

이전: [[learning/competition/a-module/05-loading-error|5. 로딩 / 에러 / 빈 화면]] · 다음: [[learning/competition/a-module/07-login|7. 로그인 + 토큰]]
