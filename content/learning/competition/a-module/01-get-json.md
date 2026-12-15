---
title: 1. GET + JSON
description: 서버에서 글 하나 받아와서 화면에 띄우기
date: 2026-12-15
tags:
  - flutter
  - learning
---

제일 처음 한 거. 서버한테 "1번 글 줘" 하고 받아서 제목이랑 내용 띄우기.

주소창에 https://jsonplaceholder.typicode.com/posts/1 치면 이런 게 나온다.

```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat ...",
  "body": "quia et suscipit ..."
}
```

처음에 앱이 "title"이 뭔지 어떻게 아는 건지 궁금했는데, 그냥 서버가 이 이름표를 붙여서 보내주는 거였다. 내가 정하는 게 아니라 서버가 정한 이름 그대로 써야 됨.

## 배달 시키는 거라고 생각하기

이 순서로 외웠다.

1. **주문하기**: `http.get(...)`
2. **스티커 확인**: `statusCode == 200`이면 제대로 온 거
3. **포장 뜯기**: `jsonDecode(res.body)`
4. **상에 차리기**: `setState`로 화면에 넣기

그리고

- `res` = 배달 온 상자
- `res.body` = 상자 안에 든 음식 (아직 그냥 글자 덩어리)
- `data["title"]` = 그중에 반찬 하나

## 코드

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

class PostPage extends StatefulWidget {
  const PostPage({super.key});

  @override
  State<PostPage> createState() => _PostPageState();
}

class _PostPageState extends State<PostPage> {
  String title = "Loading...";
  String body = "";

  @override
  void initState() {
    super.initState();
    loadPost();
  }

  Future<void> loadPost() async {
    // 1. 주문
    final res = await http.get(Uri.parse("https://jsonplaceholder.typicode.com/posts/1"));
    // 2. 스티커 확인
    if (res.statusCode == 200) {
      // 3. 포장 뜯기
      final data = jsonDecode(res.body);
      // 4. 상에 차리기
      setState(() {
        title = data["title"];
        body = data["body"];
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Post 1")),
      body: Padding(
        padding: EdgeInsets.all(20),
        child: Column(
          children: [
            Text(title, style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
            SizedBox(height: 12),
            Text(body),
          ],
        ),
      ),
    );
  }
}
```

`loadPost()`는 `initState`에서 부른다. 화면 켜지자마자 주문 넣는 거.

## 내가 한 실수

- 주소에 typicode를 typicade로 씀. 에러도 이상하게 나서 한참 찾았다. 주소는 복붙하자.
- `posts/1`을 `post1`로 씀. 슬래시 빠지면 다른 주소다.
- `jsonDecode(res.body)` 해야 되는데 `jsonDecode(title)` 함. 상자도 안 뜯고 반찬부터 꺼내려고 한 거 ㅋㅋ
- 처음에 Column 없이 Text 두 개 넣으려고 했음. 여러 개 넣을 땐 Column.

다음: [[learning/competition/a-module/02-listview|2. 리스트를 ListView로]]
