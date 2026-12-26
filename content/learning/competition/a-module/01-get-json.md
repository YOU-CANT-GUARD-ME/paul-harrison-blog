---
title: 1. GET + JSON
description: 서버에서 글 하나 받아와서 화면에 띄우기
date: 2026-12-15
tags:
  - flutter
  - learning
---

> 서버한테 "1번 글 줘" 하고 받아서 화면에 띄우기.

## 핵심 개념

배달 4단계로 외우기.

1. **주문**: `http.get(...)`
2. **스티커 확인**: `statusCode == 200`
3. **포장 뜯기**: `jsonDecode(res.body)`
4. **상에 차리기**: `setState`

- `res` = 상자, `res.body` = 음식(글자 덩어리), `data["title"]` = 반찬 하나
- `"title"` 같은 이름은 서버가 정한 거. 그대로 써야 된다.
- `loadPost()`는 `initState`에서 부른다 (화면 켜지자마자 주문).

## 코드

```dart
String title = "Loading...";

@override
void initState() {
  super.initState();
  loadPost();
}

Future<void> loadPost() async {
  final res = await http.get(Uri.parse("https://jsonplaceholder.typicode.com/posts/1"));
  if (res.statusCode == 200) {
    final data = jsonDecode(res.body);
    setState(() {
      title = data["title"];
    });
  }
}
```

## 조심

- 주소는 복붙 (typicade, `post1` 같은 오타 많이 냄)
- `jsonDecode(res.body)`. 다른 거 넣지 말기

다음: [[learning/competition/a-module/02-listview|2. 리스트를 ListView로]]
