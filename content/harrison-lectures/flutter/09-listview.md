---
title: 9강. ListView
description: 스크롤되는 목록 만들기. 리스트 데이터를 화면에 띄우는 법.
date: 2026-12-15
tags:
  - flutter
  - 강의
---

## 화면이 넘쳐요

`Column`에 위젯을 너무 많이 넣으면 화면 아래로 넘쳐서 노란 줄무늬 에러가 나요. `Column`은 스크롤이 안 되기 때문이에요. 스크롤이 필요하면 `ListView`를 써요.

## ListView: 몇 개 안 될 때

`Column`을 `ListView`로 바꾸기만 하면 스크롤이 돼요.

```dart
ListView(
  children: [
    ListTile(title: Text('공지사항')),
    ListTile(title: Text('설정')),
    ListTile(title: Text('로그아웃')),
  ],
)
```

`ListTile`은 목록 한 줄을 쉽게 만들어 주는 위젯이에요. 왼쪽 아이콘(`leading`), 제목(`title`), 부제목(`subtitle`), 오른쪽(`trailing`) 자리가 정해져 있어요.

## ListView.builder: 데이터가 많을 때

Dart강의 5강에서 배운 `List`를 화면에 띄울 때는 `ListView.builder`를 써요. 100개든 1000개든 화면에 보이는 것만 그려서 빨라요.

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    final fruits = ['사과', '바나나', '포도', '딸기', '수박', '귤', '복숭아', '체리', '키위', '망고'];

    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(title: Text('과일 목록')),
        body: ListView.builder(
          itemCount: fruits.length,
          itemBuilder: (context, index) {
            return ListTile(
              leading: CircleAvatar(child: Text('${index + 1}')),
              title: Text(fruits[index]),
              trailing: Icon(Icons.chevron_right),
            );
          },
        ),
      ),
    );
  }
}
```

- `itemCount`: 몇 줄을 그릴지. 보통 `리스트.length`를 넣어요. 빼먹으면 끝을 몰라서 에러가 나요.
- `itemBuilder`: 한 줄을 어떻게 그릴지 알려 주는 함수예요. Flutter가 `index`를 0, 1, 2... 순서대로 넣어서 불러 줘요.
- `fruits[index]`: 리스트에서 `index`번째 하나를 꺼내요.

## 사이에 구분선 넣기: ListView.separated

```dart
ListView.separated(
  itemCount: fruits.length,
  itemBuilder: (context, index) => ListTile(title: Text(fruits[index])),
  separatorBuilder: (context, index) => Divider(),
)
```

## 가로로 스크롤하기

`scrollDirection: Axis.horizontal`을 넣으면 가로 목록이 돼요. 이때는 `ListView`의 **높이**를 꼭 정해 줘야 해요.

```dart
SizedBox(
  height: 100,
  child: ListView.builder(
    scrollDirection: Axis.horizontal,
    itemCount: 10,
    itemBuilder: (context, index) => Container(
      width: 100,
      margin: EdgeInsets.all(8),
      color: Colors.deepPurple.shade100,
    ),
  ),
)
```

## 연습 문제

친구 목록을 만들어 보세요.

- 이름 리스트: `['민수', '지연', '하준', '서윤', '도윤']`
- 한 줄마다 왼쪽에 `Icons.person`, 가운데 이름, 오른쪽에 `Icons.call` 아이콘 버튼
- 전화 버튼을 누르면 콘솔에 `민수에게 전화` 처럼 찍히게

> [!example]- 정답 보기
> ```dart
> final friends = ['민수', '지연', '하준', '서윤', '도윤'];
>
> body: ListView.builder(
>   itemCount: friends.length,
>   itemBuilder: (context, index) {
>     final name = friends[index];
>     return ListTile(
>       leading: Icon(Icons.person),
>       title: Text(name),
>       trailing: IconButton(
>         onPressed: () {
>           print('$name에게 전화');
>         },
>         icon: Icon(Icons.call),
>       ),
>     );
>   },
> ),
> ```

## 여기까지 왔다면

1강부터 9강까지 배운 위젯만으로도 대부분의 앱 화면을 만들 수 있어요. 좋아하는 앱 화면 하나를 골라서 똑같이 따라 만들어 보세요. 그게 제일 좋은 복습이에요.

---

[[harrison-lectures/flutter/08-stack|← 8강]] · [[harrison-lectures/flutter/index|Flutter강의 목록으로]]
