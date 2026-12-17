---
title: 6. 검색
description: 글 제목으로 검색해서 목록 걸러내기
date: 2026-12-17
tags:
  - flutter
  - learning
---

5번까지 만든 목록에 검색창을 붙였다. 글자 칠 때마다 제목에 그 글자가 들어간 글만 남는다.

서버에 다시 물어보는 게 아니다. 이미 받아온 100개 중에서 내 앱이 알아서 걸러내는 거다.

## 선반이랑 식탁

리스트를 두 개 만들었다.

```dart
List<Post> posts = [];
List<Post> shown = [];
```

`posts`는 **선반**이다. 서버에서 받은 100개가 그대로 있다. 한 번 채우면 절대 안 건드린다.

`shown`은 **식탁**이다. 지금 화면에 보여줄 것만 올려놓는다. 검색할 때마다 선반에서 골라서 식탁에 다시 올린다.

처음에 왜 두 개나 필요하냐고 생각했는데, 하나로 하면 검색할 때마다 글이 지워져서 지우개로 글자 지워도 안 돌아온다. 선반은 그대로 둬야 된다.

받아오고 나서 처음엔 다 보여줘야 되니까 `shown = posts;` 를 같이 넣었다.

```dart
setState(() {
  posts = data.map((e) => Post.fromJson(e)).toList();
  shown = posts;
  isLoading = false;
});
```

## search 함수

```dart
void search(String text) {
  setState(() {
    shown = posts.where((p) => p.title.toLowerCase().contains(text.toLowerCase())).toList();
  });
}
```

이 한 줄 처음 봤을 때 뭐가 뭔지 하나도 몰랐다. 쪼개서 보면 이렇다.

- `posts.where(...)` : 선반에서 시험 통과한 것만 남기기
- `(p)` : 지금 검사하고 있는 글 하나
- `p.title.contains(text)` : 제목에 내가 친 글자가 있냐? 있으면 true, 없으면 false
- `.toList()` : 남은 것들 다시 리스트로 묶기

4번에서 쓴 `map`이랑 헷갈렸는데 차이는 이거다.

- `map` = 하나하나 **바꾸기** (Map → Post)
- `where` = 하나하나 **거르기** (통과한 것만 남김)

`toLowerCase()`는 나중에 붙였다. 처음엔 `qui` 치면 `Qui`로 시작하는 제목이 안 나왔다. 대문자 소문자를 다른 글자로 보기 때문. 그래서 제목이랑 내가 친 거 둘 다 소문자로 바꾸고 비교하게 했다.

## 화면

검색창은 목록 위에 있어야 되니까 Column으로 묶었다. ListView는 Column 안에서 높이를 모르니까 `Expanded`로 감싸야 된다. 안 그러면 에러 남.

```dart
return Column(
  children: [
    TextFormField(
      onChanged: search,
      decoration: InputDecoration(
        hintText: "제목으로 검색",
        prefixIcon: Icon(Icons.search),
      ),
    ),
    SizedBox(height: 12),
    Expanded(
      child: shown.isEmpty
          ? Center(child: Text("검색 결과가 없어요."))
          : ListView.builder(
              itemCount: shown.length,
              itemBuilder: (context, index) {
                final post = shown[index];
                return ListTile(...);
              },
            ),
    ),
  ],
);
```

`onChanged: search` 는 글자 바뀔 때마다 search를 불러달라는 거다. `search()` 이렇게 괄호 붙이면 안 된다. 이름만 넘겨줘야 됨. 그럼 TextFormField가 알아서 지금 친 글자를 `text`로 넣어서 불러준다.

ListView는 이제 `posts` 말고 `shown`을 쓴다. `itemCount`랑 `shown[index]` 둘 다 바꿔야 된다.

검색했는데 하나도 없으면 빈 목록 말고 "검색 결과가 없어요." 뜨게 했다. 5번에서 배운 거랑 같은 생각이다. 비어있는 이유를 알려주기.

## 파일 나누기

코드가 너무 길어져서 이번에 파일을 나눴다.

- `main.dart` : MyApp만
- `get.dart` : 목록, 상세, Post 클래스
- `post.dart` : 로그인 페이지 (7번)
- `my_page.dart` : 마이페이지 (7번)

다른 파일에 있는 거 쓰려면 위에 `import 'get.dart';` 이런 거 넣어야 된다.

## 내가 한 실수 / 헷갈린 거

- where 줄이 통째로 외계어 같아서 하나하나 물어봤다. 쪼개니까 이해됨.
- map이랑 where 차이를 몰랐다.
- 처음에 toLowerCase 없이 해서 `Qui`랑 `qui`가 다르게 나왔다.

이전: [[learning/competition/a-module/05-loading-error|5. 로딩 / 에러 / 빈 화면]] · 다음: [[learning/competition/a-module/07-login|7. 로그인 + 토큰]]
