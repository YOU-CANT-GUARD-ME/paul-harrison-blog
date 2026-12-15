---
title: 2. 리스트를 ListView로
description: 글 100개 받아와서 목록으로 보여주기
date: 2026-12-15
tags:
  - flutter
  - learning
---

1번에서는 글 하나만 받았는데 이번엔 `/posts`로 전부 받는다. 그럼 글이 100개 온다.

모양이 좀 다르다. 1번은 `{ }` 하나였는데 이번엔 `[ ]` 안에 `{ }`가 100개 들어있다.

```json
[
  { "id": 1, "title": "...", "body": "..." },
  { "id": 2, "title": "...", "body": "..." },
  ...
]
```

## 도시락 선반

이게 제일 헷갈렸다. 나는 처음에 받아온 거에 바로 `data["title"]` 했는데 에러 났다.

생각해보면 당연하다. 받아온 건 도시락이 100개 놓인 **선반**이다. 선반한테 "반찬 줘" 하면 안 되고, 먼저 도시락 하나를 집어야 된다.

- `posts` = 선반 (전체 목록)
- `posts[index]` = 도시락 하나 (`post`)
- `post["title"]` = 그 도시락 안에 반찬

ListView.builder가 index를 0, 1, 2... 이렇게 하나씩 줘서 도시락을 하나씩 꺼내는 거다.

## 코드

```dart
class _PostPageState extends State<PostPage> {
  List posts = [];

  @override
  void initState() {
    super.initState();
    loadPost();
  }

  Future<void> loadPost() async {
    final res = await http.get(Uri.parse("https://jsonplaceholder.typicode.com/posts"));
    if (res.statusCode == 200) {
      setState(() {
        posts = jsonDecode(res.body);
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Posts")),
      body: posts.isEmpty
          ? Center(child: CircularProgressIndicator())
          : ListView.builder(
              itemCount: posts.length,
              itemBuilder: (context, index) {
                final post = posts[index];
                return ListTile(
                  title: Text(post["title"], overflow: TextOverflow.ellipsis),
                  subtitle: Text(post["body"], maxLines: 1, overflow: TextOverflow.ellipsis),
                );
              },
            ),
    );
  }
}
```

## 로딩 동그라미

데이터 오기 전에는 `posts`가 비어있다. 그때 그냥 빈 화면 나오면 고장난 줄 아니까 `posts.isEmpty`면 `CircularProgressIndicator` 보여주고, 차면 목록 보여준다.

`조건 ? A : B` 는 "조건이 맞으면 A, 아니면 B".

## 내가 한 실수

- 또 typicade... 그리고 https를 http로 씀.
- 선반에 대고 `data["title"]` 함 (위에 쓴 거).
- `itemCount` 안 넣으면 목록 끝을 몰라서 에러 난다.

이전: [[learning/competition/a-module/01-get-json|1. GET + JSON]] · 다음: [[learning/competition/a-module/03-detail|3. 상세 화면]]
