---
title: 10. 실전 과제 - Vinyl Groove 로그인 / 회원가입 화면
description: 2026 전국대회 과제 Vinyl Groove의 로그인이랑 회원가입 화면 만들어 본 거
date: 2026-12-26
tags:
  - flutter
  - learning
---

이제 연습용 서버 말고 진짜 과제로 넘어왔다. 평가전에서 2026 전국대회 과제(Vinyl Groove, 중고 LP 거래 앱)를 쓴다고 해서 A과제부터 혼자 만들어 보는 중이다. 처음 화면이 로그인이랑 회원가입.

| 로그인 | 회원가입 |
| --- | --- |
| ![로그인](./images/vinyl-login.png) | ![회원가입](./images/vinyl-signup.png) |

## 로그인

로그인은 생각보다 괜찮았다. 위에 LP 사진 깔고 흐리게(blur) 한 다음 로고 올리고, 아래에 이메일 칸, 비밀번호 칸, 금색 버튼. 아이콘은 대회에서 준 SVG 파일 그대로 썼다 (flutter_svg).

여기서 한 실수는 Row 안에 TextField 그냥 넣은 거. Row는 가로 길이를 안 정해줘서 TextField가 얼마나 길어야 되는지 몰라 터진다. 그리고 hintStyle 써야 되는데 helperStyle 써서 글자 색이 안 바뀌었다 ㅋㅋ

로그인 함수도 짜놨다. 서버가 에러 주면 그 메시지를 토스트로 띄우고, 성공하면 `data["data"]["token"]`에서 토큰 꺼내는 거. 7번에서 배운 거 그대로다.

## 회원가입

처음 디자인 봤을 땐 쉬워 보였다. 그냥 칸 여러 개 있는 거니까. 근데 막상 만드니까 은근 복잡했다. 이런 긴 폼은 처음 만들어 봐서 그런 것 같다.

### 사진 뒤에 깔고 폼은 위에서 스크롤

칸이 많아서 화면 밖으로 넘어가니까 스크롤이 돼야 된다. 처음엔 Column 안에 ListView를 넣었는데 이러면 터진다. Column이 ListView한테 높이를 안 정해줘서 ListView가 끝없이 길어지려고 하기 때문.

그래서 Stack으로 바꿨다. 맨 아래에 흐린 사진(높이 300), 그 위에 ListView로 폼 전체, 맨 위에 뒤로가기 버튼.

```dart
Stack(
  children: [
    SizedBox(
      width: double.infinity,
      height: 300,
      child: ClipRect(
        child: ImageFiltered(
          imageFilter: ImageFilter.blur(sigmaX: 3, sigmaY: 3),
          child: Image.asset("assets/img/background.png", fit: BoxFit.cover),
        ),
      ),
    ),
    Padding(
      padding: EdgeInsets.only(top: 90),
      child: ListView(
        padding: EdgeInsets.zero,
        children: [ /* 로고, 제목, 입력칸들... */ ],
      ),
    ),
    // 맨 위에 뒤로가기 버튼
  ],
)
```

Stack은 위에 쓴 게 아래 깔린다. 순서가 층이다.

### 비밀번호 눈 아이콘

눈 누르면 비밀번호 보였다 숨겼다 하는 거. bool 하나 두고 setState로 뒤집는다. 비밀번호 칸이 두 개라서 see1, see2 두 개 만들었다.

```dart
obscureText: !see1,
...
suffixIcon: InkWell(
  onTap: () {
    setState(() {
      see1 = !see1;
    });
  },
  child: SvgPicture.asset(see1 ? "assets/icons/visibility-off.svg" : "assets/icons/visibility.svg"),
),
```

### 전화번호 칸 세 개

010 - 1234 - 5678 이렇게 칸 세 개가 한 줄에 있는 거. Row 안에 Expanded로 감싸서 넣었다. 앞 칸은 3글자라 좁게, 뒤에 두 칸은 4글자라 조금 넓게 하려고 flex를 3, 4, 4로 줬다.

```dart
Row(
  children: [
    Expanded(flex: 3, child: TextFormField(/* 010 */)),
    Text("-"),
    Expanded(flex: 4, child: TextFormField(/* 1234 */)),
    Text("-"),
    Expanded(flex: 4, child: TextFormField(/* 5678 */)),
  ],
)
```

`maxLength` 쓰면 칸 아래에 0/3 같은 숫자가 뜨는데 `counterText: ""` 넣으면 없어진다.

### 약관 동의 체크박스

이것도 bool 하나랑 setState.

```dart
Checkbox(
  value: agree,
  activeColor: Color(0xffD9A84E),
  onChanged: (value) {
    setState(() {
      agree = value!;
    });
  },
),
```

## 페이지 넘어가면 화면이 깨지던 거

로그인에서 회원가입으로 넘어가면 가끔 이렇게 하얀 화면이 나왔다.

![깨진 화면](./images/vinyl-signup-broken.png)

내가 만든 거랑 색도 아이콘도 다 다르다. 아직 확실하진 않은데, 프로젝트 안에 이름이 똑같은 SignupScreen이 하나 더 있어서 import가 엉뚱한 파일로 잡힌 것 같다. 위에 import 줄을 잘 봐야 된다.

## 아직 남은 거

회원가입은 화면만 다 됐다. 입력 확인(이메일 형식, 비밀번호 규칙, 비밀번호 같은지 등)이랑 서버에 보내는 건 아직 안 했다. 그리고 스샷 보니까 "입력해주세여"라고 오타 났고, 두 번째 비밀번호 칸 이름은 "비밀번호 확인"이어야 되는데 그냥 "비밀번호"로 써놨다 ㅋㅋ 고쳐야 됨.

이전: [[learning/competition/a-module/09-save-login|9. 로그인 저장 (SharedPreferences)]]
