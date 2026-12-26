---
title: 4. 모델 클래스 (fromJson)
description: post["title"] 대신 post.title로 쓰게 바꾸기
date: 2026-12-15
tags:
  - flutter
  - learning
---

> `post["title"]` 대신 `post.title`. 오타 내면 바로 빨간 줄이 떠서 실행 전에 잡힌다.

## 핵심 개념

- `fromJson` = **통역사**. Map 하나 → Post 하나
- `factory`는 꼭 `return Post(...)`
- 여러 개 → `map` → `fromJson` → `toList`
- 하나 → 그냥 `fromJson`
- `Post? post` = 처음엔 비어있을 수 있음. `post!` = "지금은 안 비었다고 약속". null 체크 먼저!

## 코드

```dart
class Post {
  final int id;
  final String title;
  final String body;
  Post({required this.id, required this.title, required this.body});

  factory Post.fromJson(Map<String, dynamic> json) {
    return Post(id: json["id"], title: json["title"], body: json["body"]);
  }
}
```

목록 (여러 개):

```dart
List<Post> posts = [];
final List data = jsonDecode(res.body);
posts = data.map((e) => Post.fromJson(e)).toList();
```

상세 (하나):

```dart
Post? post;
post = Post.fromJson(jsonDecode(res.body));

body: post == null
    ? Center(child: CircularProgressIndicator())
    : Text(post!.title),
```

## 조심

- `Post.fromJson(e)` (`Post().fromJson` 아님)
- factory에 `return` 빼먹지 말기
- null 체크 없이 `!` 쓰면 `Null check operator` 에러

이전: [[learning/competition/a-module/03-detail|3. 상세 화면]] · 다음: [[learning/competition/a-module/05-loading-error|5. 로딩 / 에러 / 빈 화면]]
