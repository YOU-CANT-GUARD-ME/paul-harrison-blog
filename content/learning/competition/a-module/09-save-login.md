---
title: 9. 로그인 저장 (SharedPreferences)
description: 앱 껐다 켜도 로그인 안 풀리게 토큰 저장하기, 로그아웃
date: 2026-12-21
tags:
  - flutter
  - learning
---

7번에서 로그인은 했는데 앱 껐다 켜면 다시 로그인해야 됐다. 토큰(밴드)을 그냥 변수에만 들고 있어서 앱 끄면 같이 날아간 거다.

그래서 이번엔 폰 안에 작은 공책을 하나 두고 거기에 토큰을 적어놓는다. 이게 SharedPreferences다. 앱 꺼도 공책은 남아있다.

할 거는 세 개다.

1. 로그인 성공하면 공책에 토큰 적기
2. 앱 켤 때 공책 보고, 토큰 있으면 바로 마이페이지 / 없으면 로그인 화면
3. 로그아웃 누르면 공책에서 토큰 지우기

## 준비

`pubspec.yaml`에 패키지 넣고

```yaml
shared_preferences: ^2.3.0
```

패키지 넣으면 핫 리로드 말고 꼭 **멈추고 다시 Run** 해야 된다. 안 그러면 패키지 못 찾는다고 뜸.

## 1. 로그인할 때 저장

7번 login() 안에서 200 왔을 때 부분만 바꾼다. 순서가 중요하다.

뜯기 → 저장 → setState → 이동

```dart
if (res.statusCode == 200) {
  final data = jsonDecode(res.body);
  final token = data["accessToken"];

  final prefs = await SharedPreferences.getInstance();
  await prefs.setString("token", token);

  setState(() {
    error = null;
  });
  Navigator.pushReplacement(
    context,
    MaterialPageRoute(builder: (context) => MyPage(token: token)),
  );
}
```

`getInstance()`가 공책 펴는 거고 `setString("token", ...)`이 "token"이라는 칸에 적는 거다. 둘 다 시간이 좀 걸려서 await 붙여야 된다.

여기서 엄청 헤맸다. 처음엔 getInstance랑 setString을 setState 안에 넣었다. setState 안에는 await 쓰면 안 된다. setState는 화면 다시 그리라는 신호일 뿐이라 거기서 기다리고 있으면 안 됨. 그리고 저장을 push 뒤에 둬서, 이미 다음 화면 가버린 다음에 저장하는 꼴이었다.

그래서 고친 코드를 받았는데 그걸 또 옛날 setState 안에 통째로 감싸서 넣었다 ㅋㅋ 일부만 고치는 거 진짜 자주 한다. 결국 저 블록 전체를 그대로 바꿔치기해서 해결.

제대로 저장됐는지는 `print(prefs.getString("token"))` 찍어서 콘솔에 긴 토큰 나오는 거 보고 확인했다.

## 2. 앱 켤 때 공책 확인

main()에서 앱 띄우기 전에 공책을 먼저 본다.

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final prefs = await SharedPreferences.getInstance();
  final token = prefs.getString("token");
  runApp(MyApp(token: token));
}

class MyApp extends StatelessWidget {
  final String? token;
  const MyApp({super.key, this.token});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: token == null ? const LoginPage() : MyPage(token: token!),
    );
  }
}
```

main에 async 붙인 건 공책 펴는 걸 기다려야 돼서다.

`WidgetsFlutterBinding.ensureInitialized()`는 runApp 전에 플러터 기본 준비를 먼저 시켜놓는 거다. 원래는 runApp이 알아서 해주는데, runApp 전에 공책을 펴야 하니까 직접 불러줘야 된다. 이거 빼면 에러남.

토큰이 없으면(null) 로그인 화면, 있으면 마이페이지. `token!`은 "여기선 null 아니라고 약속할게"라는 뜻이다. 앞에서 null 아닌 거 확인했으니까 써도 됨.

## 3. 로그아웃

마이페이지 앱바 오른쪽에 버튼 달았다.

```dart
actions: [
  IconButton(
    onPressed: () async {
      final prefs = await SharedPreferences.getInstance();
      await prefs.remove("token");
      Navigator.pushReplacement(
        context,
        MaterialPageRoute(builder: (context) => LoginPage()),
      );
    },
    icon: Icon(Icons.logout),
  )
],
```

`remove("token")`이 공책에서 그 칸 지우는 거.

처음엔 push로 했는데 그러면 로그인 화면에서 뒤로가기 누르면 마이페이지로 돌아가진다. 로그아웃했는데 다시 들어가지면 안 되니까 pushReplacement로 바꿨다. 지금 화면을 아예 갈아치우는 거라 뒤로 갈 데가 없다.

## 테스트

세 개 다 직접 해봤다.

- 로그인 → 앱 완전히 끄고 다시 켜기 → 바로 "안녕하세요, Emily님" 뜸
- 로그아웃 → 다시 켜기 → 로그인 화면 뜸
- 로그아웃 후 뒤로가기 → 마이페이지로 안 돌아감

## 그 전에 로그인부터 다시 씀

9번 시작하기 전에 7번 로그인 화면을 기억으로 처음부터 다시 써봤다. try/catch랑 pushReplacement는 내가 알아서 넣었다. 이건 좀 뿌듯했음.

근데 빠진 것도 많았다.

- http.post 앞에 await 빼먹음
- `data["accessToken"]`을 꺼내기만 하고 token에 안 넣음
- `builder:` 에 `(context) =>` 없이 바로 MyPage 씀
- else 쪽에서 setState 없이 error만 바꿈. 화면 안 바뀜
- error를 만들어놓고 화면에 안 띄움

## 내가 한 실수

- getInstance / setString을 setState 안에 넣음 (await는 setState 밖에서)
- 저장을 push 뒤에 함
- 고친 블록을 옛날 setState로 또 감쌈
- 로그아웃에 push 씀 → pushReplacement
- setString 대신 setInt 씀. 토큰은 글자니까 String이다

외운 거: **저장은 setString, 읽기는 getString, 지우기는 remove**. 셋 다 공책 펴기(getInstance) 먼저.

다음엔 9번도 기억으로 다시 써볼 거다.

이전: [[learning/competition/a-module/08-crud|8. 추가 / 삭제 / 수정 (CRUD)]]

다음: [[learning/competition/a-module/10-vinyl-login-signup|10. 실전 과제: Vinyl Groove 로그인 / 회원가입]]
