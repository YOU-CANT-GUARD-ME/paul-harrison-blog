---
title: 4강. Row와 Column
description: 위젯을 가로, 세로로 늘어놓는 법. 거의 모든 화면이 이걸로 만들어져요.
date: 2026-12-15
tags:
  - flutter
  - 강의
---

## 가로는 Row, 세로는 Column

지금까지는 화면에 위젯을 하나만 놓았어요. 여러 개를 놓으려면 `Row`나 `Column`을 써요.

- `Column`: 위에서 아래로 **세로**로 쌓아요
- `Row`: 왼쪽에서 오른쪽으로 **가로**로 늘어놓아요

둘 다 여러 개를 받으니까 `children: [ ]`를 써요.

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
        body: Column(
          children: [
            Text('첫 번째 줄'),
            Text('두 번째 줄'),
            Row(
              children: [
                Text('왼쪽'),
                Text('가운데'),
                Text('오른쪽'),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

`Column` 안에 `Row`를 넣을 수도 있어요. 실제 앱 화면은 대부분 이렇게 `Column`과 `Row`를 겹겹이 넣어서 만들어요.

## 정렬하기: mainAxis와 crossAxis

처음에 제일 헷갈리는 부분이에요. 천천히 보세요.

- **main축**: 위젯이 늘어서는 방향
  - `Column`이면 세로, `Row`면 가로
- **cross축**: 그 반대 방향
  - `Column`이면 가로, `Row`면 세로

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,     // 세로로 가운데
  crossAxisAlignment: CrossAxisAlignment.start,    // 가로로 왼쪽 정렬
  children: [ ... ],
)
```

`mainAxisAlignment`에 자주 쓰는 값이에요.

| 값 | 모양 |
| --- | --- |
| `start` | 앞쪽에 모으기 (기본값) |
| `center` | 가운데 모으기 |
| `end` | 뒤쪽에 모으기 |
| `spaceBetween` | 양 끝에 붙이고 사이를 똑같이 벌리기 |
| `spaceEvenly` | 양 끝까지 포함해서 간격을 똑같이 |

## 간격 띄우기

위젯 사이를 띄울 때는 3강에서 배운 `SizedBox`를 넣어요.

```dart
Column(
  children: [
    Text('제목'),
    SizedBox(height: 12),
    Text('내용'),
  ],
)
```

## Expanded: 남은 자리 채우기

`Row`나 `Column` 안에서 `Expanded`로 감싼 위젯은 **남은 공간을 전부** 차지해요.

```dart
Row(
  children: [
    Icon(Icons.person),
    SizedBox(width: 8),
    Expanded(
      child: Text('이름이 길어도 남은 자리 안에서만 보여요', overflow: TextOverflow.ellipsis),
    ),
    Icon(Icons.chevron_right),
  ],
)
```

> [!warning] 노란 검은 줄무늬 에러
> 화면에 노란색과 검은색 줄무늬가 나오면 **공간이 부족해서 넘쳤다**는 뜻이에요. `Row` 안의 긴 `Text`는 `Expanded`로 감싸면 대부분 해결돼요.

## 연습 문제

프로필 줄을 만들어 보세요.

- 가로로: 동그란 보라색 상자(지름 50) → 간격 12 → 세로로 이름(굵게, 18)과 `2학년`(회색) → 맨 오른쪽 끝에 `Icons.chevron_right`
- 화면 가장자리에서 20만큼 여백

> [!example]- 정답 보기
> ```dart
> body: Padding(
>   padding: EdgeInsets.all(20),
>   child: Row(
>     children: [
>       Container(
>         width: 50,
>         height: 50,
>         decoration: BoxDecoration(color: Colors.deepPurple, shape: BoxShape.circle),
>       ),
>       SizedBox(width: 12),
>       Expanded(
>         child: Column(
>           crossAxisAlignment: CrossAxisAlignment.start,
>           children: [
>             Text('김민수', style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
>             Text('2학년', style: TextStyle(color: Colors.grey)),
>           ],
>         ),
>       ),
>       Icon(Icons.chevron_right),
>     ],
>   ),
> ),
> ```
> `Expanded`가 가운데를 꽉 채워 줘서 화살표가 맨 오른쪽으로 밀려나요.

---

[[harrison-lectures/flutter/03-container|← 3강]] · 다음 강의: [[harrison-lectures/flutter/05-icon-image|5강. Icon과 Image →]]
