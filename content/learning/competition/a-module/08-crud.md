---
title: 8. 추가 / 삭제 / 수정 (CRUD)
description: POST로 글 추가, DELETE로 삭제, PUT으로 수정하기
date: 2026-12-19
tags:
  - flutter
  - learning
---

7번까지는 서버에서 받아오기만 했다. 이번엔 글을 추가하고, 지우고, 고친다. 이거 네 개 합쳐서 CRUD라고 부른다.

공책이라고 생각하면 쉽다.

- GET = 공책 읽기
- POST = 새 페이지에 쓰기
- PUT = 쓴 거 고치기
- DELETE = 찢어버리기

새 파일 `add_post.dart` 만들어서 했다. 처음 들어가면 `/posts`로 글 100개 받아오는 건 전이랑 똑같다.

## 가짜 서버라는 거

jsonplaceholder는 진짜로 저장을 안 한다. 추가하면 "저장했어요" 하고 id 101번을 주는데, 실제로는 그냥 버린다. 사서가 책 받는 척하고 쓰레기통에 넣는 느낌.

그래서 서버가 OK 해주면 **내 리스트에도 직접** 넣고, 빼고, 바꿔야 화면에 보인다. 다시 GET 하면 원래 100개로 돌아온다.

101번 글을 수정하려고 하면 500 에러가 뜨는 것도 이것 때문이다. 서버 입장에선 101번이 없으니까.

## 추가 (POST)

오른쪽 아래 + 버튼(FloatingActionButton) 누르면 팝업이 뜨고, 제목이랑 내용 쳐서 추가한다.

```dart
Future<void> addPost() async {
  final res = await http.post(
    Uri.parse("https://jsonplaceholder.typicode.com/posts"),
    headers: {"Content-Type": "application/json"},
    body: jsonEncode({"title": titleController.text, "body": bodyController.text}),
  );
  if (res.statusCode == 201) {
    final data = jsonDecode(res.body);
    setState(() {
      posts.insert(0, Post.fromJson(data));
    });
  }
}
```

7번 로그인이랑 거의 똑같다. headers 스티커 붙이고 jsonEncode로 포장해서 보낸다.

다른 건 성공 숫자가 200이 아니라 **201**이라는 거. 201은 "새로 만들었어요"라는 뜻이다. 몇 번을 줄지는 내가 정하는 게 아니라 서버가 정한다. 그래서 문서 보고 맞춰야 됨.

처음엔 `posts.add`로 했는데 맨 밑에 붙어서 100개 스크롤해야 보였다. `insert(0, ...)`로 바꾸니까 맨 위에 뜬다.

팝업은 `showDialog`로 띄운다. 버튼에 그냥 위젯 함수를 넣으면 아무 일도 안 일어난다.

```dart
floatingActionButton: FloatingActionButton(
  onPressed: openAdd,
  child: Icon(Icons.add),
),
```

```dart
void openAdd() {
  showDialog(
    context: context,
    builder: (context) => Dialog(child: typingScreen()),
  );
}
```

## 삭제 (DELETE)

글마다 오른쪽에 휴지통 버튼을 달았다.

```dart
Future<void> deletePost(int id, int index) async {
  final res = await http.delete(Uri.parse("https://jsonplaceholder.typicode.com/posts/$id"));
  if (res.statusCode == 200) {
    setState(() {
      posts.removeAt(index);
    });
  }
}
```

삭제는 보낼 게 없어서 headers, body 다 필요 없다. 주소에 몇 번 글인지만 넣으면 된다. 돌아오는 것도 쓸 게 없으니까 jsonDecode 안 해도 된다.

`id`는 서버한테 말할 번호, `index`는 내 리스트에서 몇 번째인지. 둘이 다르다.

```dart
trailing: IconButton(
  onPressed: () => deletePost(post.id, index),
  icon: Icon(Icons.delete),
),
```

여기서 `onPressed: deletePost` 이렇게 쓰면 안 된다. 숫자 두 개를 줘야 되는 함수라서 `() => deletePost(post.id, index)` 이렇게 감싸야 된다.

## 수정 (PUT)

글을 누르면 팝업이 뜨는데, 칸에 원래 제목이랑 내용이 미리 들어가 있다. 고치고 저장 누르면 PUT으로 보낸다.

```dart
void openEdit(Post post, int index) {
  titleController.text = post.title;
  bodyController.text = post.body;
  showDialog(...);
}
```

```dart
Future<void> editPost(int id, int index) async {
  final res = await http.put(
    Uri.parse("https://jsonplaceholder.typicode.com/posts/$id"),
    headers: {"Content-Type": "application/json"},
    body: jsonEncode({"id": id, "title": titleController.text, "body": bodyController.text}),
  );
  if (res.statusCode == 200) {
    final data = jsonDecode(res.body);
    setState(() {
      posts[index] = Post.fromJson(data);
    });
    titleController.clear();
    bodyController.clear();
  }
}
```

PUT은 POST랑 거의 같은데 주소에 몇 번 글인지 들어간다. 그리고 리스트에 추가하는 게 아니라 `posts[index] =` 로 그 자리에 있는 걸 바꿔치기한다.

끝나고 `clear()` 안 하면 다음에 + 눌렀을 때 아까 고친 글자가 그대로 남아있다.

## 외운 거

- 추가 → post, 201, `insert(0, ...)`
- 삭제 → delete, 200, `removeAt(index)`
- 수정 → put, 200, `posts[index] = ...`

## 내가 한 실수

처음 배울 때:

- FAB을 ListView 아이템 안에 넣어서 글마다 + 버튼이 생김. 그 다음엔 FAB이 body 전체를 감싸게 넣음. Scaffold의 `floatingActionButton:` 자리에 넣어야 된다.
- 버튼에 위젯 함수를 그대로 넣고 showDialog를 안 씀. 아무것도 안 뜸.
- 고쳐야 되는 곳이 여러 군데인데 한 군데만 고침. (이거 진짜 자주 한다)
- `if (res.statusCode = 200)` 처럼 `==` 대신 `=` 씀.
- ListTile을 Row 안에 넣음. 그냥 `trailing:`에 버튼 넣으면 된다.
- `onPressed: deletePost` 숫자 안 넘겨줌.
- 주소 오타가 두 번 연속 그대로 남아있었다. 그 다음부터는 잘 되는 함수에서 주소를 복붙했다.

기억으로 다시 쓸 때:

- 추가에서 `titleController` 뒤에 `.text` 빼먹음.
- 로그인 코드 기억이 섞여서 setState 안에 token 줄을 넣음.
- 삭제를 괄호 없이 `deletePost()`로 만들고, 함수 부르는 괄호 안에 `;` 넣고, 쓸 데도 없는 jsonDecode까지 함.
- 수정에서 index 빼먹고, `posts[index] =` 대신 `posts =` 써서 리스트 전체를 글 하나로 바꿔버림.
- 버튼 안에서 `addPost;` 이렇게 괄호 없이 씀. 그러면 부르는 게 아니라 그냥 이름만 써놓은 거라 아무 일도 안 일어난다.
- 팝업 함수 이름을 editPost로 하려다가 PUT 함수랑 이름이 겹침. 그래서 팝업은 openEdit.

12월 18일에 배우고 19일에 화면 전체를 기억으로 다시 만들었다. 수정 부분은 빈칸 채우기 도움 받았는데 나머지는 혼자 했다.

이전: [[learning/competition/a-module/07-login|7. 로그인 + 토큰]] · 다음: [[learning/competition/a-module/09-save-login|9. 로그인 저장 (SharedPreferences)]]
