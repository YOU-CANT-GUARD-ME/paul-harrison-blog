---
title: 3강. Container, Padding, SizedBox
description: 상자를 만들고 여백을 주는 법. 화면을 예쁘게 만드는 기본.
date: 2026-12-15
tags:
  - flutter
  - 강의
---

## Container: 만능 상자

`Container`는 크기, 색, 여백, 둥근 모서리를 줄 수 있는 **상자**예요. 디자인에서 박스처럼 생긴 건 대부분 `Container`로 만들어요.

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: Center(
          child: Container(
            width: 200,
            height: 120,
            padding: EdgeInsets.all(16),      // 상자 안쪽 여백
            decoration: BoxDecoration(
              color: Colors.deepPurple,
              borderRadius: BorderRadius.circular(16),  // 둥근 모서리
            ),
            child: Text(
              '나는 상자 안에 있어요',
              style: TextStyle(color: Colors.white, fontSize: 18),
            ),
          ),
        ),
      ),
    );
  }
}
```

> [!warning] color는 한 군데에만
> `decoration`을 쓸 때는 `color`를 **`BoxDecoration` 안에** 넣어야 해요. `Container`에도 `color`, `decoration` 안에도 `color`를 넣으면 에러가 나요.

## BoxDecoration으로 꾸미기

```dart
decoration: BoxDecoration(
  color: Colors.white,
  borderRadius: BorderRadius.circular(20),   // 모서리 둥글게
  border: Border.all(color: Colors.grey, width: 1),  // 테두리
  boxShadow: [                                // 그림자
    BoxShadow(
      color: Colors.black12,
      blurRadius: 10,
      offset: Offset(0, 4),   // 아래로 4만큼
    ),
  ],
),
```

`shape: BoxShape.circle`을 넣으면 동그라미가 돼요. 이때는 `borderRadius`를 같이 쓰면 안 돼요.

## padding과 margin

- `padding`: 상자 **안쪽** 여백 (상자 테두리와 내용 사이)
- `margin`: 상자 **바깥쪽** 여백 (상자와 다른 위젯 사이)

여백 값은 `EdgeInsets`로 줘요.

```dart
EdgeInsets.all(16)                              // 네 방향 모두 16
EdgeInsets.symmetric(horizontal: 20, vertical: 10) // 좌우 20, 위아래 10
EdgeInsets.only(top: 30, left: 8)               // 원하는 방향만
```

## Padding: 여백만 필요할 때

색이나 크기는 필요 없고 여백만 주고 싶을 때는 `Padding` 위젯이 더 간단해요.

```dart
Padding(
  padding: EdgeInsets.all(20),
  child: Text('여백이 생겼어요'),
)
```

## SizedBox: 빈칸 만들기

`SizedBox`는 정해진 크기의 **빈 공간**이에요. 위젯 사이를 띄울 때 제일 많이 써요. 다음 강의의 `Column`, `Row`와 같이 쓰면 정말 편해요.

```dart
SizedBox(height: 20)   // 세로로 20만큼 띄우기
SizedBox(width: 12)    // 가로로 12만큼 띄우기
```

## 연습 문제

아래 카드를 만들어 보세요.

- 가로 300, 세로 150, 흰색, 모서리 둥글기 20
- 연한 그림자
- 안쪽 여백 20, 안에 `오늘의 카드: 태양` 글자 (크기 20, 굵게)
- `Scaffold` 배경은 `Colors.grey.shade200`

> [!example]- 정답 보기
> ```dart
> home: Scaffold(
>   backgroundColor: Colors.grey.shade200,
>   body: Center(
>     child: Container(
>       width: 300,
>       height: 150,
>       padding: EdgeInsets.all(20),
>       decoration: BoxDecoration(
>         color: Colors.white,
>         borderRadius: BorderRadius.circular(20),
>         boxShadow: [
>           BoxShadow(color: Colors.black12, blurRadius: 10, offset: Offset(0, 4)),
>         ],
>       ),
>       child: Text(
>         '오늘의 카드: 태양',
>         style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
>       ),
>     ),
>   ),
> ),
> ```

---

[[harrison-lectures/flutter/02-text|← 2강]] · 다음 강의: [[harrison-lectures/flutter/04-row-column|4강. Row와 Column →]]
