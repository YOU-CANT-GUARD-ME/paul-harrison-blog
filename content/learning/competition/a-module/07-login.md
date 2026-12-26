---
title: 7. 로그인 + 토큰
description: POST로 아이디 비번 보내고 토큰 받아서 내 정보 가져오기
date: 2026-12-17
tags:
  - flutter
  - learning
---

> 아이디 비번을 POST로 보내고, 받은 토큰으로 내 정보 가져오기. (연습 서버: dummyjson, `emilys` / `emilyspass`)

## 핵심 개념

- GET = 물어보기, **POST = 보내기**
- 토큰 = 놀이공원 **손목 밴드**. 한 번 받으면 계속 보여준다
- `headers` = 상자 스티커 ("안에 JSON 있어요")
- `jsonEncode` = 보낼 때 포장, `jsonDecode` = 받을 때 풀기
- 칸 글자는 `controller.text` (컨트롤러는 dispose)
- 토큰 보여주기: `"Authorization": "Bearer 토큰"`
- `children:` 안에서는 `if` 바로 써도 됨

## 코드

```dart
Future<void> login() async {
  final res = await http.post(
    Uri.parse("https://dummyjson.com/auth/login"),
    headers: {"Content-Type": "application/json"},
    body: jsonEncode({"username": idController.text, "password": pwController.text}),
  );
  if (res.statusCode == 200) {
    final data = jsonDecode(res.body);
    final token = data["accessToken"];
    Navigator.push(context, MaterialPageRoute(builder: (context) => MyPage(token: token)));
  } else {
    setState(() {
      error = "아이디 또는 비밀번호가 틀렸어요";
    });
  }
}
```

토큰으로 내 정보:

```dart
final res = await http.get(
  Uri.parse("https://dummyjson.com/auth/me"),
  headers: {"Authorization": "Bearer ${widget.token}"},
);
```

## 조심

- 로그인은 `get` 아니고 `post`
- body에 `jsonEncode` 빼먹지 말기
- `pwController` 말고 `pwController.text`
- error 바꿀 땐 setState 안에서

이전: [[learning/competition/a-module/06-search|6. 검색]] · 다음: [[learning/competition/a-module/08-crud|8. 추가 / 삭제 / 수정 (CRUD)]]
