---
title: 2강. Text
description: 화면에 글자를 쓰고 크기, 색, 굵기를 바꾸는 법.
date: 2026-12-15
tags:
  - flutter
  - 강의
---

## 글자 쓰기

화면에 글자를 쓸 때는 `Text` 위젯을 써요. 괄호 안에 쓸 글자를 넣으면 끝이에요.

```dart
Text('안녕하세요')
```

## 글자 꾸미기: style

크기, 색, 굵기는 `style:`에 `TextStyle`을 넣어서 바꿔요.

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
          child: Text(
            '오늘의 운세',
            style: TextStyle(
              fontSize: 32,                 // 글자 크기
              color: Colors.deepPurple,     // 글자 색
              fontWeight: FontWeight.bold,  // 굵기
              letterSpacing: 2,             // 글자 사이 간격
            ),
          ),
        ),
      ),
    );
  }
}
```

자주 쓰는 것만 정리해 볼게요.

| 속성 | 하는 일 | 예시 |
| --- | --- | --- |
| `fontSize` | 글자 크기 | `fontSize: 20` |
| `color` | 글자 색 | `color: Colors.red` |
| `fontWeight` | 굵기 | `FontWeight.bold`, `FontWeight.w300` |
| `fontStyle` | 기울임 | `FontStyle.italic` |
| `height` | 줄 간격 | `height: 1.5` |

## 색 쓰는 두 가지 방법

```dart
color: Colors.blue          // 1. 미리 정해진 색
color: Color(0xFF92A3FD)    // 2. 디자인에 나온 색 코드 그대로
```

디자인 시안에 `#92A3FD`라고 적혀 있으면, `#`을 빼고 앞에 `0xFF`를 붙여서 `Color(0xFF92A3FD)`라고 쓰면 돼요. `FF`는 "투명하지 않게"라는 뜻이에요.

## 글자가 너무 길 때

```dart
Text(
  '아주아주 긴 글자가 들어가서 한 줄에 다 안 들어가는 경우',
  maxLines: 1,                        // 최대 1줄까지만
  overflow: TextOverflow.ellipsis,    // 넘치면 ... 으로 표시
  textAlign: TextAlign.center,        // 가운데 정렬
)
```

목록에서 제목이 길 때 정말 자주 쓰니까 꼭 기억해 두세요.

## 연습 문제

화면 가운데에 아래처럼 나오게 만들어 보세요.

- 글자: `Flutter 재밌다`
- 크기 28, 색은 `#FF6B8A`, 굵게

> [!example]- 정답 보기
> ```dart
> body: Center(
>   child: Text(
>     'Flutter 재밌다',
>     style: TextStyle(
>       fontSize: 28,
>       color: Color(0xFFFF6B8A),
>       fontWeight: FontWeight.bold,
>     ),
>   ),
> ),
> ```

---

[[harrison-lectures/flutter/01-getting-started|← 1강]] · 다음 강의: [[harrison-lectures/flutter/03-container|3강. Container, Padding, SizedBox →]]
