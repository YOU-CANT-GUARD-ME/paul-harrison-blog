---
title: 5강. Icon과 Image
description: 기본 아이콘을 쓰는 법과 인터넷, 내 프로젝트의 그림을 띄우는 법.
date: 2026-12-15
tags:
  - flutter
  - 강의
---

## Icon

Flutter에는 자주 쓰는 아이콘이 미리 들어 있어요. `Icons.` 까지 치면 자동 완성으로 목록이 나와요.

```dart
Icon(Icons.favorite, color: Colors.red, size: 40)
Icon(Icons.home)
Icon(Icons.settings)
Icon(Icons.search)
```

아이콘 이름을 모르겠으면 [Material Icons 목록](https://fonts.google.com/icons)에서 검색해서 찾을 수 있어요.

## Image.network: 인터넷 그림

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
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Icon(Icons.favorite, color: Colors.red, size: 40),
              SizedBox(height: 20),
              Image.network(
                'https://picsum.photos/300/200',
                width: 300,
                height: 200,
                fit: BoxFit.cover,
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

## fit: 그림을 상자에 맞추는 방법

그림 비율과 상자 비율이 다를 때 어떻게 맞출지 정해요.

| 값 | 모양 |
| --- | --- |
| `BoxFit.cover` | 상자를 꽉 채워요. 넘치는 부분은 잘려요. (제일 많이 써요) |
| `BoxFit.contain` | 그림 전체가 다 보이게 넣어요. 빈 곳이 생길 수 있어요. |
| `BoxFit.fill` | 비율을 무시하고 늘려서 채워요. 그림이 찌그러져요. |

## Image.asset: 내 프로젝트의 그림

대회나 실제 앱에서는 받은 그림 파일을 프로젝트 안에 넣어서 써요. 순서는 세 단계예요.

1. 프로젝트에 `assets` 폴더를 만들고 그림을 넣어요. 예: `assets/images/logo.png`
2. `pubspec.yaml`에 폴더를 등록해요. **띄어쓰기(들여쓰기)가 정확해야 해요.**

```yaml
flutter:
  assets:
    - assets/images/
```

3. 코드에서 불러요.

```dart
Image.asset('assets/images/logo.png', width: 120)
```

> [!warning] 그림이 안 나와요!
> 그림 파일을 새로 넣거나 `pubspec.yaml`을 고쳤다면 **Hot Reload로는 안 돼요.** 앱을 완전히 멈췄다가(Stop) 다시 실행(Run)해야 해요. 그리고 파일 이름은 띄어쓰기, 대소문자까지 똑같아야 해요.

## 그림 모서리 둥글게: ClipRRect

`Image`에는 `borderRadius`가 없어요. 그래서 `ClipRRect`로 감싸서 잘라 줘요.

```dart
ClipRRect(
  borderRadius: BorderRadius.circular(16),
  child: Image.network('https://picsum.photos/300/200', fit: BoxFit.cover),
)
```

## 연습 문제

가로 한 줄에 아이콘 3개(`Icons.home`, `Icons.search`, `Icons.person`)를 크기 32로 놓고, 간격이 똑같이 벌어지게 만들어 보세요. 그 아래에 모서리가 20만큼 둥근 사진을 넣어 보세요.

> [!example]- 정답 보기
> ```dart
> body: Column(
>   mainAxisAlignment: MainAxisAlignment.center,
>   children: [
>     Row(
>       mainAxisAlignment: MainAxisAlignment.spaceEvenly,
>       children: [
>         Icon(Icons.home, size: 32),
>         Icon(Icons.search, size: 32),
>         Icon(Icons.person, size: 32),
>       ],
>     ),
>     SizedBox(height: 24),
>     ClipRRect(
>       borderRadius: BorderRadius.circular(20),
>       child: Image.network('https://picsum.photos/300/200', width: 300, height: 200, fit: BoxFit.cover),
>     ),
>   ],
> ),
> ```

---

[[harrison-lectures/flutter/04-row-column|← 4강]] · 다음 강의: [[harrison-lectures/flutter/06-buttons|6강. 버튼 →]]
