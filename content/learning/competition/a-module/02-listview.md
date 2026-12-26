---
title: 2. 리스트를 ListView로
description: 글 100개 받아와서 목록으로 보여주기
date: 2026-12-15
tags:
  - flutter
  - learning
---

> `/posts`로 글 전체 받아서 ListView로 보여주기.

## 핵심 개념

- 하나는 `{ }`, 여러 개는 `[ { }, { }, ... ]`
- **도시락 선반**: `posts` = 선반, `posts[index]` = 도시락 하나, `post["title"]` = 반찬
- 선반에 대고 `posts["title"]` 하면 에러. 먼저 `[index]`로 하나 집기.
- 비어있을 땐 로딩 동그라미: `조건 ? A : B`

## 코드

```dart
List posts = [];

// loadPost 안에서
setState(() {
  posts = jsonDecode(res.body);
});

// build
body: posts.isEmpty
    ? Center(child: CircularProgressIndicator())
    : ListView.builder(
        itemCount: posts.length,
        itemBuilder: (context, index) {
          final post = posts[index];
          return ListTile(title: Text(post["title"]));
        },
      ),
```

## 조심

- `itemCount` 빼먹지 말기
- `https://` (http 아님)

이전: [[learning/competition/a-module/01-get-json|1. GET + JSON]] · 다음: [[learning/competition/a-module/03-detail|3. 상세 화면]]
