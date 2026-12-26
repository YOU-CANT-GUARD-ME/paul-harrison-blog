---
title: 5. 로딩 / 에러 / 빈 화면
description: 인터넷 끊겨도 앱이 안 멈추게 만들기
date: 2026-12-17
tags:
  - flutter
  - learning
---

> 화면이 비어있는 이유 세 개(로딩 중, 실패, 진짜 0개)를 따로 보여주기.

## 핵심 개념

- 변수 세 개부터 깔기: `isLoading`, `error`, `posts`
- 인터넷이 아예 없으면 statusCode가 아니라 에러를 던진다 → **try / catch**
- 200 / 200 아님 / catch **세 군데 다** `isLoading = false`
- `child:` 안엔 if 못 씀 → `buildBody()` 함수 만들어서 if로 순서대로 return
- 순서: 로딩 → 에러 → 빈 목록 → 목록
- 다시 시도 = `error = null, isLoading = true` (setState) + `loadPost()`

## 코드

```dart
List<Post> posts = [];
bool isLoading = true;
String? error;

Future<void> loadPost() async {
  try {
    final res = await http.get(Uri.parse("https://jsonplaceholder.typicode.com/posts"));
    if (res.statusCode == 200) {
      final List data = jsonDecode(res.body);
      setState(() {
        posts = data.map((e) => Post.fromJson(e)).toList();
        isLoading = false;
      });
    } else {
      setState(() {
        error = "서버에 문제가 있어요.";
        isLoading = false;
      });
    }
  } catch (e) {
    setState(() {
      error = "인터넷 연결을 확인해 주세요.";
      isLoading = false;
    });
  }
}

Widget buildBody() {
  if (isLoading) return Center(child: CircularProgressIndicator());
  if (error != null) {
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Text(error!),
          ElevatedButton(
            onPressed: () {
              setState(() {
                error = null;
                isLoading = true;
              });
              loadPost();
            },
            child: Text("다시 시도"),
          ),
        ],
      ),
    );
  }
  if (posts.isEmpty) return Center(child: Text("글이 없어요."));
  return ListView.builder(...);
}
```

## 테스트

에뮬레이터에서 비행기 모드 켜기 → 에러 메시지 → 끄고 다시 시도 → 목록.

## 조심

- 성공했을 때 `isLoading = false` 빼먹으면 동그라미가 영원히 돈다
- `Text("Error")` 말고 `Text(error!)`
- `Center(` 앞에 `return`

이전: [[learning/competition/a-module/04-model|4. 모델 클래스 (fromJson)]] · 다음: [[learning/competition/a-module/06-search|6. 검색]]
