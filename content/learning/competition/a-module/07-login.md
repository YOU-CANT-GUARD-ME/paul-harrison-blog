---
title: 7. 로그인 + 토큰
description: POST로 아이디 비번 보내고 토큰 받아서 내 정보 가져오기
date: 2026-12-17
tags:
  - flutter
  - learning
---

이번엔 로그인. jsonplaceholder는 로그인이 없어서 dummyjson(https://dummyjson.com) 썼다. 테스트 계정은 `emilys` / `emilyspass`.

지금까지는 전부 GET이었다. 서버한테 "이거 줘" 하고 **물어보는** 거. 로그인은 내가 아이디랑 비번을 **보내야** 되니까 POST를 쓴다.

- GET = 물어보기
- POST = 보내기

## 토큰이 뭐냐

놀이공원 손목 밴드라고 생각하면 된다.

입구(로그인)에서 아이디 비번 보여주면 밴드(토큰)를 채워준다. 그 다음부터는 놀이기구 탈 때마다 아이디 비번 다시 말할 필요 없이 밴드만 보여주면 된다.

처음엔 토큰이 한 번 쓰고 끝나는 건 줄 알았는데 아니다. 계속 보여주는 거다.

## 로그인 페이지

아이디랑 비번 칸에 뭐 쳤는지 알아야 되니까 `TextEditingController`를 두 개 만든다. 칸 옆에 붙어서 지켜보는 감시자 같은 거다. `.text` 하면 지금까지 본 글자를 알려준다.

```dart
final idController = TextEditingController();
final pwController = TextEditingController();

String? token;
String? error;

@override
void dispose() {
  idController.dispose();
  pwController.dispose();
  super.dispose();
}
```

컨트롤러는 애니메이션 컨트롤러처럼 dispose 해줘야 된다.

## login 함수

```dart
Future<void> login() async {
  final res = await http.post(
    Uri.parse("https://dummyjson.com/auth/login"),
    headers: {"Content-Type": "application/json"},
    body: jsonEncode({"username": idController.text, "password": pwController.text}),
  );
  if (res.statusCode == 200) {
    setState(() {
      final data = jsonDecode(res.body);
      token = data["accessToken"];
      error = null;
    });
    Navigator.push(context, MaterialPageRoute(builder: (context) => MyPage(token: token!)));
  } else {
    setState(() {
      error = "아이디 또는 비밀번호가 틀렸어요";
    });
  }
}
```

GET이랑 다른 게 두 개 있다.

`headers`는 택배 상자에 붙이는 스티커다. "이 안에 JSON 들어있어요" 라고 서버한테 알려주는 거. 이거 없으면 서버가 상자 안에 뭐가 있는지 모른다.

`body`는 상자 안에 넣는 내용물. 근데 Dart의 Map을 그대로 보내면 안 되고 `jsonEncode`로 JSON 글자로 바꿔서 보내야 된다.

- `jsonEncode` = 보낼 때 **포장**
- `jsonDecode` = 받을 때 **포장 풀기**

성공하면 서버가 준 것 중에 `accessToken`이 밴드다. 그걸 `token`에 넣고 MyPage로 넘겨준다. 실패하면 빨간 글씨로 에러 보여준다.

화면에서는 에러 있을 때만 글자 보여주게 Column 안에 if 썼다. children 리스트 안에서는 if 바로 쓸 수 있다. (child: 에서는 안 되는데 children: 에서는 됨)

```dart
ElevatedButton(onPressed: login, child: Text("로그인")),
if (error != null)
  Text(error!, style: TextStyle(color: Colors.red, fontSize: 20)),
```

비번 칸은 `obscureText: true` 넣어서 점으로 가렸다.

## 마이페이지

로그인 페이지에서 받은 토큰으로 내 정보를 가져온다. 여기서 밴드를 보여주는 거다.

```dart
Future<void> loadMe() async {
  final res = await http.get(
    Uri.parse("https://dummyjson.com/auth/me"),
    headers: {"Authorization": "Bearer ${widget.token}"},
  );
  if (res.statusCode == 200) {
    final data = jsonDecode(res.body);
    setState(() {
      name = data["firstName"];
    });
  }
}
```

`Bearer`는 "이거 들고 있는 사람"이라는 뜻이다. 그러니까 "이 밴드 찬 사람이에요" 하고 보여주는 거. 띄어쓰기 하나까지 정확해야 된다.

`firstName`은 내가 정한 이름이 아니라 서버가 정한 라벨이다. 서버가 주는 JSON 보고 맞춰 써야 된다.

화면엔 `안녕하세요, Emily님` 이 뜬다. 이거 뜨는 순간 좀 신기했다.

## 내가 한 실수

처음 할 때:

- if랑 `? :`를 섞어 썼다.
- token이랑 error 둘 다 null인데 `error!` 해서 터짐.
- setState 없이 error만 바꿔서 화면이 안 바뀜.
- 로그인 성공했는데 전에 떴던 에러가 그대로 남아있었다. 그래서 성공할 때 `error = null` 넣음.
- push를 버튼 안으로 옮겨버려서 login()이 아예 안 불렸다. 로그인도 안 하고 페이지만 넘어간 거.
- my_page import 빼먹음. 다시 넣을 때 `mY_page`라고 오타냄.
- `https://` 대신 `http://` 씀.

너무 빨리 지나간 느낌이라 처음부터 기억으로 다시 써봤다. 처음엔 준비하는 부분만 기억나고 `http.get`이라고 썼다. 로그인은 보내는 거니까 post다. 빈칸 채우기로 다시 하니까 됐는데 그때도:

- `dummyjson` 뒤에 `.com` 빼먹음
- `application./json` 점 하나 더 들어감
- jsonEncode랑 jsonDecode를 반대로 씀
- `accessToken` 대신 `"Application"` 이라고 씀
- body에 jsonEncode 안 씀
- `pwController.text` 대신 `pwController`만 씀

마지막에 내 말로 정리해봤다. header는 body가 뭔지 서버한테 알려주는 거고, jsonEncode는 Map을 JSON으로 바꾸는 거다. 토큰은 한 번 쓰고 버리는 게 아니라 계속 보여주는 밴드고, Bearer는 그 밴드 들고 있는 사람이라는 뜻.

아직 손에 안 익었다. 내일 한 번 더 기억으로 써볼 거다.

이전: [[learning/competition/a-module/06-search|6. 검색]] · 다음: [[learning/competition/a-module/08-crud|8. 추가 / 삭제 / 수정 (CRUD)]]
