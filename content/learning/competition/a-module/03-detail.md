---
title: 3. 상세 화면
description: 목록에서 글 누르면 그 글만 따로 보여주기
date: 2026-12-15
tags:
  - flutter
  - learning
---

> 목록에서 누르면 id만 넘기고, 새 화면이 그 id로 다시 주문한다.

## 핵심 개념

- 1번 + 2번 합친 거. `posts/1` 대신 `posts/${widget.id}`
- `final int id;` + `required this.id` = "이 화면 열 때 id 꼭 줘"
- State 안에서는 `id` 말고 **`widget.id`**

## 코드

목록 쪽:

```dart
onTap: () => Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => DetailPage(id: post["id"])),
),
```

상세 쪽:

```dart
class DetailPage extends StatefulWidget {
  final int id;
  const DetailPage({super.key, required this.id});
  ...
}

// loadPost 안에서
http.get(Uri.parse("https://jsonplaceholder.typicode.com/posts/${widget.id}"));
```

## 조심

- 주소는 `posts`, `post`는 내 변수 이름. 헷갈리지 말기

이전: [[learning/competition/a-module/02-listview|2. 리스트를 ListView로]] · 다음: [[learning/competition/a-module/04-model|4. 모델 클래스 (fromJson)]]
