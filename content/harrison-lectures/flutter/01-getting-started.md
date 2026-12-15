---
title: 1강. Flutter 시작하기
description: 모든 Flutter 앱의 기본 뼈대. runApp, MaterialApp, Scaffold.
date: 2026-12-15
tags:
  - flutter
  - 강의
---

## 위젯이 뭐예요?

Flutter에서는 화면에 보이는 모든 것이 **위젯**이에요. 그리고 위젯 안에 위젯을 넣을 수 있어요. 예를 들면 이런 식이에요.

- 화면 전체 (`Scaffold`)
  - 위쪽 제목 줄 (`AppBar`)
    - 제목 글자 (`Text`)
  - 가운데 정렬 (`Center`)
    - 본문 글자 (`Text`)

이렇게 위젯이 나무처럼 가지를 뻗어 있는 모양을 **위젯 트리**라고 불러요.

## 첫 번째 앱

아래 코드를 DartPad에 붙여넣고 실행해 보세요.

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
        appBar: AppBar(title: const Text('내 첫 앱')),
        body: const Center(
          child: Text('안녕하세요!'),
        ),
      ),
    );
  }
}
```

한 줄씩 볼게요.

- `import 'package:flutter/material.dart';`: Flutter의 기본 위젯들을 쓰겠다는 뜻이에요. 거의 모든 파일 맨 위에 들어가요.
- `runApp(const MyApp())`: "이 위젯을 화면에 띄워라"라는 명령이에요. 앱의 시작점이에요.
- `class MyApp extends StatelessWidget`: Dart강의 6강에서 배운 **상속**이에요. `build` 메서드 안에서 "내 화면은 이렇게 생겼어"라고 return해 주면 돼요.
- `MaterialApp`: 앱 전체를 감싸는 위젯이에요. 앱의 기본 설정을 담당해요. 보통 맨 바깥에 딱 한 번 써요.
- `Scaffold`: 화면 한 장의 기본 틀이에요. 위쪽 `appBar`, 가운데 `body` 같은 자리가 미리 정해져 있어요.
- `Center`: 안에 있는 위젯을 가운데로 보내요.

## child와 children

위젯 안에 위젯을 넣을 때는 두 가지 이름을 써요.

- `child`: 위젯을 **하나**만 넣을 때
- `children`: 위젯을 **여러 개** 넣을 때 (리스트 `[ ]`로 넣어요)

`Center`는 하나만 받으니까 `child`, 4강에서 배울 `Column`은 여러 개를 받으니까 `children`이에요.

## const는 왜 붙여요?

`const`는 "이 위젯은 절대 안 바뀐다"는 표시예요. 붙이면 Flutter가 다시 그릴 필요가 없다는 걸 알아서 조금 더 빨라져요. 안 붙여도 앱은 돌아가요. Android Studio가 파란 줄로 "const 붙이세요"라고 알려 주면 그때 붙이면 돼요.

## 연습 문제

1. 제목을 `해리슨의 앱`으로 바꿔 보세요.
2. 가운데 글자를 여러분 이름으로 바꿔 보세요.
3. `Scaffold`에 `backgroundColor: Colors.yellow,`를 넣어 보세요. 어떻게 되나요?

> [!example]- 정답 보기
> ```dart
> home: Scaffold(
>   backgroundColor: Colors.yellow,   // 화면 배경이 노란색이 돼요
>   appBar: AppBar(title: const Text('해리슨의 앱')),
>   body: const Center(
>     child: Text('김민수'),
>   ),
> ),
> ```

---

[[harrison-lectures/flutter/index|강의 목록으로]] · 다음 강의: [[harrison-lectures/flutter/02-text|2강. Text →]]
