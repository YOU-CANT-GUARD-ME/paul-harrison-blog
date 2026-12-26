---
title: 8. 추가 / 삭제 / 수정 (CRUD)
description: POST로 글 추가, DELETE로 삭제, PUT으로 수정하기
date: 2026-12-19
tags:
  - flutter
  - learning
---

> 글 추가, 삭제, 수정. 공책으로 생각하기: GET 읽기, POST 쓰기, PUT 고치기, DELETE 찢기.

## 핵심 개념

| 하는 거 | 메서드 | 성공 숫자 | 내 리스트 |
| --- | --- | --- | --- |
| 추가 | `http.post` | **201** | `posts.insert(0, ...)` |
| 삭제 | `http.delete` | 200 | `posts.removeAt(index)` |
| 수정 | `http.put` | 200 | `posts[index] = ...` |

- jsonplaceholder는 가짜 서버라 진짜 저장 안 함 → OK 오면 **내 리스트도 직접** 바꾸기
- 성공 숫자는 서버가 정한다. 문서 보고 맞추기
- `id` = 서버한테 말할 번호, `index` = 내 리스트 몇 번째
- 팝업은 `showDialog`
- 인자 있는 함수는 `() => deletePost(post.id, index)`로 감싸기

## 코드

```dart
// 추가
final res = await http.post(
  Uri.parse("https://jsonplaceholder.typicode.com/posts"),
  headers: {"Content-Type": "application/json"},
  body: jsonEncode({"title": titleController.text, "body": bodyController.text}),
);
if (res.statusCode == 201) {
  setState(() {
    posts.insert(0, Post.fromJson(jsonDecode(res.body)));
  });
}

// 삭제
final res = await http.delete(Uri.parse("https://jsonplaceholder.typicode.com/posts/$id"));
if (res.statusCode == 200) {
  setState(() {
    posts.removeAt(index);
  });
}

// 수정 (팝업 열 때 controller.text = post.title 로 미리 채우기)
final res = await http.put(
  Uri.parse("https://jsonplaceholder.typicode.com/posts/$id"),
  headers: {"Content-Type": "application/json"},
  body: jsonEncode({"id": id, "title": titleController.text, "body": bodyController.text}),
);
if (res.statusCode == 200) {
  setState(() {
    posts[index] = Post.fromJson(jsonDecode(res.body));
  });
  titleController.clear();
  bodyController.clear();
}
```

팝업:

```dart
void openAdd() {
  showDialog(context: context, builder: (context) => Dialog(child: typingScreen()));
}
```

## 조심

- FAB은 Scaffold의 `floatingActionButton:` 자리에
- `==` (`=` 아님)
- 수정은 `posts =` 아니고 `posts[index] =`
- 버튼 안에서 `addPost;` 말고 `addPost()`

이전: [[learning/competition/a-module/07-login|7. 로그인 + 토큰]] · 다음: [[learning/competition/a-module/09-save-login|9. 로그인 저장 (SharedPreferences)]]
