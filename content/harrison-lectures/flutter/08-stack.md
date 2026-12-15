---
title: 8강. Stack
description: 위젯을 겹쳐 놓는 법. 그림 위에 글자, 배지 같은 걸 만들 때 써요.
date: 2026-12-15
tags:
  - flutter
  - 강의
---

## 겹쳐 놓기

`Column`은 세로로, `Row`는 가로로 놓았어요. `Stack`은 **위로 겹쳐서** 놓아요. 종이를 한 장씩 쌓는 것과 같아요.

`children`에서 **먼저 쓴 위젯이 아래**, 나중에 쓴 위젯이 위에 올라가요.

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
          child: Stack(
            children: [
              Container(width: 200, height: 200, color: Colors.blue),    // 맨 아래
              Container(width: 140, height: 140, color: Colors.green),
              Container(width: 80, height: 80, color: Colors.orange),     // 맨 위
            ],
          ),
        ),
      ),
    );
  }
}
```

실행해 보면 세 상자가 전부 왼쪽 위에 겹쳐 있어요. `Stack`은 기본으로 왼쪽 위에 붙여요.

## alignment: 전체 정렬

```dart
Stack(
  alignment: Alignment.center,   // 전부 가운데로
  children: [ ... ],
)
```

`Alignment.bottomRight`, `Alignment.topCenter` 같은 값도 쓸 수 있어요.

## Positioned: 원하는 자리에 놓기

하나만 정확한 위치에 놓고 싶으면 `Positioned`로 감싸요. `top`, `bottom`, `left`, `right`로 가장자리에서 얼마나 떨어질지 정해요.

```dart
Stack(
  children: [
    Container(width: 200, height: 200, color: Colors.blue),
    Positioned(
      right: 10,
      bottom: 10,
      child: Text('오른쪽 아래', style: TextStyle(color: Colors.white)),
    ),
  ],
)
```

## 실전 예시: 사진 위에 제목 얹기

카드 앱, 쇼핑 앱에서 정말 자주 보는 모양이에요.

```dart
ClipRRect(
  borderRadius: BorderRadius.circular(16),
  child: Stack(
    children: [
      Image.network('https://picsum.photos/300/200', width: 300, height: 200, fit: BoxFit.cover),
      Positioned(
        left: 16,
        bottom: 16,
        child: Text(
          '오늘의 여행지',
          style: TextStyle(color: Colors.white, fontSize: 22, fontWeight: FontWeight.bold),
        ),
      ),
    ],
  ),
)
```

## 연습 문제

알림 아이콘에 빨간 숫자 배지를 달아 보세요.

- `Icons.notifications` 크기 48
- 오른쪽 위에 지름 20짜리 빨간 동그라미, 안에 흰 글자 `3` (크기 12)

> [!example]- 정답 보기
> ```dart
> body: Center(
>   child: Stack(
>     children: [
>       Icon(Icons.notifications, size: 48),
>       Positioned(
>         right: 0,
>         top: 0,
>         child: Container(
>           width: 20,
>           height: 20,
>           alignment: Alignment.center,
>           decoration: BoxDecoration(color: Colors.red, shape: BoxShape.circle),
>           child: Text('3', style: TextStyle(color: Colors.white, fontSize: 12)),
>         ),
>       ),
>     ],
>   ),
> ),
> ```
> `Container`의 `alignment: Alignment.center`는 안에 있는 글자를 가운데로 보내요.

---

[[harrison-lectures/flutter/07-stateful|← 7강]] · 다음 강의: [[harrison-lectures/flutter/09-listview|9강. ListView →]]
