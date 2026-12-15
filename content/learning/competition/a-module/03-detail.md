---
title: 3. 상세 화면
description: 목록에서 글 누르면 그 글만 따로 보여주기
date: 2026-12-15
tags:
  - flutter
  - learning
---

목록에서 글 하나 누르면 새 화면 열고 그 글 제목이랑 내용 전체 보여주기.

## 어떻게 하냐면

새 화면한테 글 전체를 넘겨줄 수도 있는데, 나는 **id만** 넘겨줬다. 그리고 새 화면이 그 id로 서버한테 다시 주문한다.

1. 목록에서 누르면 `DetailPage(id: post["id"])`로 이동
2. DetailPage는 받은 id를 `widget.id`로 꺼내 씀
3. `posts/${widget.id}`로 주문 → 1번이랑 완전 똑같이 받아서 띄우기

그러니까 3번은 사실 1번 + 2번 합친 거다. 1번에서 `posts/1`로 고정했던 걸 `posts/${widget.id}`로 바꾼 것뿐.

## 목록 쪽 (누르면 이동)

```dart
itemBuilder: (context, index) {
  final post = posts[index];
  return InkWell(
    onTap: () => Navigator.push(
      context,
      MaterialPageRoute(builder: (context) => DetailPage(id: post["id"])),
    ),
    child: ListTile(
      title: Text(post["title"], overflow: TextOverflow.ellipsis),
      subtitle: Text(post["body"], maxLines: 1, overflow: TextOverflow.ellipsis),
    ),
  );
},
```

## 상세 화면

```dart
class DetailPage extends StatefulWidget {
  final int id;
  const DetailPage({super.key, required this.id});

  @override
  State<DetailPage> createState() => _DetailPageState();
}

class _DetailPageState extends State<DetailPage> {
  String title = "Loading...";
  String body = "";

  @override
  void initState() {
    super.initState();
    loadPost();
  }

  Future<void> loadPost() async {
    final res = await http.get(Uri.parse("https://jsonplaceholder.typicode.com/posts/${widget.id}"));
    if (res.statusCode == 200) {
      setState(() {
        final data = jsonDecode(res.body);
        title = data["title"];
        body = data["body"];
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Post ${widget.id}")),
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

`final int id;` 랑 `required this.id` 가 "이 화면 열 때 id 꼭 줘야 됨"이라는 뜻이다. State 안에서는 그냥 `id` 말고 `widget.id`로 꺼내야 된다.

## 내가 한 실수

- 주소에 `post`랑 `posts` 헷갈림. 서버 주소는 `posts/3` 이고 `post`는 내가 만든 변수 이름이다. 완전 다른 거.

## 그 다음

지금은 `post["title"]` 이렇게 글자로 꺼내는 대신 `Post`라는 클래스 만들어서 `Post.fromJson`으로 바꾸는 거 하는 중. 그러면 `post.title`로 쓸 수 있고 오타 나면 바로 빨간 줄 뜬다. 이것도 이해되면 4번으로 올릴 예정.

이전: [[learning/competition/a-module/02-listview|2. 리스트를 ListView로]]
