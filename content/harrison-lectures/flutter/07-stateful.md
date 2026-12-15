---
title: 7강. StatefulWidget과 setState
description: 버튼을 누르면 화면이 바뀌게 만드는 법.
date: 2026-12-15
tags:
  - flutter
  - 강의
---

## 화면이 안 바뀌어요

지난 강의에서 버튼을 누르면 콘솔에 글자는 찍혔지만, 화면은 그대로였어요. 화면을 바꾸려면 두 가지가 필요해요.

1. 바뀌는 값을 기억하는 위젯: **StatefulWidget**
2. "값이 바뀌었으니 다시 그려 줘"라는 신호: **setState**

## StatelessWidget과 StatefulWidget

- `StatelessWidget`: 한 번 그리면 **안 바뀌는** 화면. 글자, 그림만 있는 화면.
- `StatefulWidget`: 값이 바뀌면 **다시 그려지는** 화면. 숫자 세기, 좋아요 버튼, 입력창 등.

여기서 State(상태)는 "지금 화면이 기억하고 있는 값"이라고 생각하면 돼요.

## 숫자 세기 앱

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MaterialApp(home: CounterPage()));
}

class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int count = 0;   // 기억할 값

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Text('$count', style: TextStyle(fontSize: 60)),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          setState(() {
            count++;
          });
        },
        child: Icon(Icons.add),
      ),
    );
  }
}
```

`StatefulWidget`은 클래스가 **두 개**예요.

- `CounterPage`: 겉모양 (이름표 역할). 여기에는 거의 아무것도 안 써요.
- `_CounterPageState`: 실제 내용. **값(`count`)과 `build`는 여기에** 써요.

Android Studio에서 `stful`이라고 치고 Enter를 누르면 이 뼈대를 자동으로 만들어 줘요.

## setState가 하는 일

```dart
setState(() {
  count++;
});
```

`setState` 안에서 값을 바꾸면 Flutter가 `build`를 **다시 실행**해서 화면을 새로 그려요.

`setState` 없이 `count++`만 하면, 값은 바뀌지만 Flutter는 그걸 몰라서 화면이 그대로예요. "값 바꾸기"와 "다시 그려 달라고 알리기"를 한 번에 해 주는 게 `setState`예요.

## 좋아요 버튼 만들기

`bool` 값 하나로 켜고 끄는 것도 똑같아요.

```dart
class _LikePageState extends State<LikePage> {
  bool isLiked = false;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: IconButton(
          iconSize: 60,
          onPressed: () {
            setState(() {
              isLiked = !isLiked;   // true면 false로, false면 true로
            });
          },
          icon: Icon(
            isLiked ? Icons.favorite : Icons.favorite_border,
            color: isLiked ? Colors.red : Colors.grey,
          ),
        ),
      ),
    );
  }
}
```

`조건 ? A : B`는 "조건이 참이면 A, 아니면 B"예요. 화면에서 정말 많이 써요.

## 연습 문제

숫자 세기 앱에 버튼을 두 개 더 만들어 보세요.

- `-` 버튼: 1씩 줄이기. 단, 0보다 작아지면 안 돼요.
- `초기화` 버튼: 0으로 되돌리기

> [!example]- 정답 보기
> ```dart
> body: Center(
>   child: Column(
>     mainAxisAlignment: MainAxisAlignment.center,
>     children: [
>       Text('$count', style: TextStyle(fontSize: 60)),
>       Row(
>         mainAxisAlignment: MainAxisAlignment.center,
>         children: [
>           IconButton(
>             onPressed: () {
>               setState(() {
>                 if (count > 0) count--;
>               });
>             },
>             icon: Icon(Icons.remove),
>           ),
>           TextButton(
>             onPressed: () {
>               setState(() {
>                 count = 0;
>               });
>             },
>             child: Text('초기화'),
>           ),
>         ],
>       ),
>     ],
>   ),
> ),
> ```

---

[[harrison-lectures/flutter/06-buttons|← 6강]] · 다음 강의: [[harrison-lectures/flutter/08-stack|8강. Stack →]]
