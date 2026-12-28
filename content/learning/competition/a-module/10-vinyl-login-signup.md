---
title: 10. 실전 과제 - Vinyl Groove 로그인 / 회원가입 화면
description: 2026 전국대회 과제 Vinyl Groove의 로그인이랑 회원가입 화면 만들어 본 거
date: 2026-12-26
tags:
  - flutter
  - learning
---

> 2026 전국대회 과제(Vinyl Groove) 로그인 / 회원가입 화면. 평가전 연습.

| 로그인 | 회원가입 |
| --- | --- |
| ![로그인](./images/vinyl-login.png) | ![회원가입](./images/vinyl-signup.png) |

## 핵심 개념

- 사진 뒤에 깔고 폼은 위에서 스크롤 → **Stack** (사진 → ListView → 뒤로가기 버튼). Stack은 먼저 쓴 게 아래층
- Column 안에 ListView 넣으면 터짐 (높이 제한 없음)
- Row 안에 TextField도 터짐 → `Expanded`로 감싸기
- 눈 아이콘 / 체크박스 = **bool 하나 + setState**
- 칸 여러 개 한 줄 = Row + `Expanded(flex: ...)`
- 글자색은 `hintStyle` (helperStyle 아님)
- 서버 에러는 `errors[0].message` 토스트, 토큰은 `data["data"]["token"]`

## 코드

배경 + 스크롤 폼:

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
      child: ListView(padding: EdgeInsets.zero, children: [ /* 폼 */ ]),
    ),
    // 뒤로가기 버튼
  ],
)
```

비밀번호 눈:

```dart
obscureText: !see1,
suffixIcon: InkWell(
  onTap: () => setState(() => see1 = !see1),
  child: SvgPicture.asset(see1 ? "assets/icons/visibility-off.svg" : "assets/icons/visibility.svg"),
),
```

전화번호 칸 세 개 (`counterText: ""`로 0/3 숫자 숨김):

```dart
Row(
  children: [
    Expanded(flex: 3, child: TextFormField(maxLength: 3)),
    Text("-"),
    Expanded(flex: 4, child: TextFormField(maxLength: 4)),
    Text("-"),
    Expanded(flex: 4, child: TextFormField(maxLength: 4)),
  ],
)
```

체크박스:

```dart
Checkbox(
  value: agree,
  onChanged: (value) => setState(() => agree = value!),
),
```

## 조심

- 페이지 넘어가면 하얀 화면이 뜬 적 있음. 이름 같은 SignupScreen이 다른 파일에 있어서 import가 엉뚱하게 잡힌 것 같다. **import 줄 확인**
- 아직 남은 거: 회원가입 입력 확인 + 서버 보내기, 오타 "입력해주세여", 두 번째 칸 이름 "비밀번호 확인"

이전: [[learning/competition/a-module/09-save-login|9. 로그인 저장 (SharedPreferences)]] · 다음: [[learning/competition/a-module/11-vinyl-home-explore|11. 실전 과제: Vinyl Groove 홈 / 탐색]]
