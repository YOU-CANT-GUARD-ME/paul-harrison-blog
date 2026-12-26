---
title: 9. 로그인 저장 (SharedPreferences)
description: 앱 껐다 켜도 로그인 안 풀리게 토큰 저장하기, 로그아웃
date: 2026-12-21
tags:
  - flutter
  - learning
---

> 토큰을 폰 안 작은 공책(SharedPreferences)에 적어둬서 앱 꺼도 로그인 유지.

## 핵심 개념

- **저장 setString, 읽기 getString, 지우기 remove**. 셋 다 `getInstance()`(공책 펴기) 먼저
- 패키지 추가 후엔 핫 리로드 말고 **멈추고 다시 Run**
- 로그인 순서: 뜯기 → 저장 → setState → 이동
- `await`는 setState **밖에서**
- 앱 켤 때: main에 `async` + `ensureInitialized()` → 토큰 있으면 마이페이지, 없으면 로그인
- 로그아웃은 `pushReplacement` (뒤로가기로 못 돌아가게)

## 코드

```yaml
shared_preferences: ^2.3.0
```

로그인 성공했을 때:

```dart
final data = jsonDecode(res.body);
final token = data["accessToken"];
final prefs = await SharedPreferences.getInstance();
await prefs.setString("token", token);
Navigator.pushReplacement(context, MaterialPageRoute(builder: (context) => MyPage(token: token)));
```

앱 켤 때:

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final prefs = await SharedPreferences.getInstance();
  final token = prefs.getString("token");
  runApp(MyApp(token: token));
}

// MyApp
home: token == null ? LoginPage() : MyPage(token: token!),
```

로그아웃:

```dart
onPressed: () async {
  final prefs = await SharedPreferences.getInstance();
  await prefs.remove("token");
  Navigator.pushReplacement(context, MaterialPageRoute(builder: (context) => LoginPage()));
},
```

## 조심

- 토큰은 글자 → `setInt` 아니고 `setString`
- 저장은 push **전에**
- 고칠 때 블록 통째로 바꾸기 (일부만 고치다 꼬임)

이전: [[learning/competition/a-module/08-crud|8. 추가 / 삭제 / 수정 (CRUD)]] · 다음: [[learning/competition/a-module/10-vinyl-login-signup|10. 실전 과제: Vinyl Groove 로그인 / 회원가입]]
