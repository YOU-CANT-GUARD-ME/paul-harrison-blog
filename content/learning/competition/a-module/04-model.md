---
title: 4. 모델 클래스 (fromJson)
description: post["title"] 대신 post.title로 쓰게 바꾸기
date: 2026-12-15
tags:
  - flutter
  - learning
---

1~3번까지는 `post["title"]` 이렇게 대괄호에 글자 넣어서 꺼냈다. 잘 되긴 하는데 문제가 하나 있다.

`post["titel"]` 이렇게 오타를 내도 에디터가 아무 말도 안 한다. 그냥 앱 실행하고 나서야 터진다. 대회에서 이러면 진짜 큰일임.

그래서 `Post`라는 클래스를 만들어서 `post.title`로 쓰게 바꿨다. 이러면 `post.titel` 치는 순간 빨간 줄이 뜬다. 실행하기 전에 잡을 수 있다.

## Post 클래스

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

위에 세 줄은 그냥 글 하나에 뭐가 들어있는지 적은 거다. 서버가 주는 거 중에 내가 쓸 것만.

`fromJson`이 핵심인데, 나는 **통역사**라고 생각한다. 서버가 주는 건 Map 말(`json["title"]`)이고, 내 앱은 Post 말(`post.title`)을 쓴다. fromJson이 Map 하나 받아서 Post 하나로 바꿔준다.

`factory`라서 마지막에 꼭 `return Post(...)` 해야 된다. 나는 return 빼먹었다.

## 목록 페이지

여기가 제일 헷갈렸다.

```dart
List<Post> posts = [];

Future<void> loadPost() async {
  final res = await http.get(Uri.parse("https://jsonplaceholder.typicode.com/posts"));
  if (res.statusCode == 200) {
    setState(() {
      final List data = jsonDecode(res.body);
      posts = data.map((e) => Post.fromJson(e)).toList();
    });
  }
}
```

`data`는 2번에서 말한 도시락 선반이다. 근데 선반 위 도시락들이 아직 Map 말로 돼 있다.

`data.map((e) => Post.fromJson(e)).toList()` 이건

- 선반에 있는 도시락 `e` 하나하나를
- `Post.fromJson`으로 통역해서
- `.toList()`로 다시 선반에 올려놓기

그러면 `posts`는 Post 100개짜리 선반이 된다. 화면에서는 이렇게 쓴다.

```dart
final post = posts[index];
...
title: Text(post.title, overflow: TextOverflow.ellipsis),
subtitle: Text(post.body, maxLines: 1, overflow: TextOverflow.ellipsis),
...
DetailPage(id: post.id)
```

## 상세 페이지

상세는 글이 **하나**다. 그래서 map이랑 toList 필요 없다. 그냥 fromJson 한 번.

```dart
Post? post;

Future<void> loadPost() async {
  final res = await http.get(Uri.parse("https://jsonplaceholder.typicode.com/posts/${widget.id}"));
  if (res.statusCode == 200) {
    setState(() {
      final data = jsonDecode(res.body);
      post = Post.fromJson(data);
    });
  }
}

@override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(title: Text("Post ${widget.id}")),
    body: post == null
        ? Center(child: CircularProgressIndicator())
        : Padding(
            padding: EdgeInsets.all(20),
            child: Column(
              children: [
                Text(post!.title, style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold)),
                SizedBox(height: 12),
                Text(post!.body),
              ],
            ),
          ),
  );
}
```

`Post? post;` 에서 `?`는 "처음엔 비어있을 수 있음"이라는 뜻. 서버에서 받아오기 전엔 진짜 아무것도 없으니까.

`post!.title` 에서 `!`는 "이거 지금 비어있지 않다고 약속할게" 라는 뜻이다. 위에서 `post == null`이면 로딩 동그라미 보여주니까 그 아래에선 약속 지킬 수 있다.

근데 null 체크 안 하고 `!` 쓰면 약속 깨진 거라서 빨간 화면에 `Null check operator used on a null value` 뜬다. (릴리즈 APK에선 그냥 회색 화면 됨. 더 무섭다.)

## 외운 규칙

- 글 **여러 개** → `map` → `fromJson` → `toList`
- 글 **하나** → 그냥 `fromJson`

## 내가 한 실수

진짜 많이 했다 ㅋㅋ

- `Post().fromJson(e)` 라고 씀. `Post.fromJson(e)`이 맞다. 괄호 하나 더 들어가면 Post를 먼저 만들려고 해서 에러.
- factory에서 `return` 빼먹음.
- `List posts = Post;` 이런 이상한 거 씀. `List<Post> posts = [];` 가 맞다.
- `Post data = jsonDecode(res.body);` 함. jsonDecode는 Map을 주지 Post를 주는 게 아니다. 통역을 안 하고 바로 Post라고 우긴 거.
- 상세 페이지에서도 map, toList 씀. 글 하나인데.
- 상세 페이지에서 null 체크 안 하고 바로 `post!.title` 씀.
- 제목을 두 번 띄움. 복붙하다가 body 자리에 title 넣었다.

마지막엔 fromJson 전 코드에서 시작해서 처음부터 다시 바꿔봤다. fromJson 부분 딱 한 번만 보고 나머지는 혼자 했다. 이제 좀 알 것 같다.

이전: [[learning/competition/a-module/03-detail|3. 상세 화면]] · 다음: [[learning/competition/a-module/05-loading-error|5. 로딩 / 에러 / 빈 화면]]
