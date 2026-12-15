---
title: 6강. 버튼
description: 버튼을 만들고, 눌렀을 때 할 일을 정하는 법.
date: 2026-12-15
tags:
  - flutter
  - 강의
---

## 버튼 세 가지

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
              ElevatedButton(
                onPressed: () {
                  print('ElevatedButton 눌림');
                },
                child: Text('시작하기'),
              ),
              TextButton(
                onPressed: () {
                  print('TextButton 눌림');
                },
                child: Text('건너뛰기'),
              ),
              IconButton(
                onPressed: () {
                  print('하트 눌림');
                },
                icon: Icon(Icons.favorite_border),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

- `ElevatedButton`: 배경색이 있는 기본 버튼. "확인", "다음" 같은 중요한 버튼에 써요.
- `TextButton`: 글자만 있는 버튼. "취소", "건너뛰기" 같은 덜 중요한 버튼에 써요.
- `IconButton`: 아이콘 버튼. 뒤로 가기, 좋아요 같은 데 써요.

실행하고 버튼을 누르면 아래 콘솔(Console)에 글자가 찍혀요.

## onPressed: 눌렀을 때 할 일

`onPressed`에는 **함수**를 넣어요. Dart강의 4강에서 배운 "함수를 값처럼 쓰기"예요.

```dart
onPressed: () {
  print('눌림');
},
```

> [!warning] 자주 하는 실수
> 미리 만들어 둔 함수를 넣을 때는 **괄호 없이 이름만** 넣어야 해요.
> ```dart
> void start() { print('시작'); }
>
> onPressed: start,     // ✅ 눌렀을 때 실행
> onPressed: start(),   // ❌ 화면 그릴 때 바로 실행돼 버려요
> ```

`onPressed: null`로 두면 버튼이 회색으로 바뀌고 안 눌려요. "입력을 다 해야 버튼이 켜지는" 화면에서 써요.

## 버튼 꾸미기

```dart
ElevatedButton(
  onPressed: () {},
  style: ElevatedButton.styleFrom(
    backgroundColor: Colors.deepPurple,   // 버튼 색
    foregroundColor: Colors.white,        // 글자 색
    minimumSize: Size(double.infinity, 56),  // 가로 꽉 채우고 높이 56
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(16),
    ),
  ),
  child: Text('다음', style: TextStyle(fontSize: 18)),
)
```

`double.infinity`는 "가능한 만큼 최대로"라는 뜻이에요. 화면 아래에 꽉 차는 버튼을 만들 때 자주 써요.

## 아무 위젯이나 누르게 하기: GestureDetector

`Container`나 카드처럼 버튼이 아닌 위젯도 누를 수 있게 만들 수 있어요.

```dart
GestureDetector(
  onTap: () {
    print('카드 눌림');
  },
  child: Container(
    width: 150,
    height: 100,
    color: Colors.orange,
  ),
)
```

## 연습 문제

화면 아래쪽에 가로로 꽉 찬 `시작하기` 버튼(높이 56, 색 `#92A3FD`, 모서리 둥글기 30)을 만들고, 누르면 콘솔에 `시작!`이 찍히게 해 보세요.

힌트: `Column`에 `mainAxisAlignment: MainAxisAlignment.end`를 주면 아래로 내려가요.

> [!example]- 정답 보기
> ```dart
> body: Padding(
>   padding: EdgeInsets.all(20),
>   child: Column(
>     mainAxisAlignment: MainAxisAlignment.end,
>     children: [
>       ElevatedButton(
>         onPressed: () {
>           print('시작!');
>         },
>         style: ElevatedButton.styleFrom(
>           backgroundColor: Color(0xFF92A3FD),
>           foregroundColor: Colors.white,
>           minimumSize: Size(double.infinity, 56),
>           shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(30)),
>         ),
>         child: Text('시작하기'),
>       ),
>     ],
>   ),
> ),
> ```

---

[[harrison-lectures/flutter/05-icon-image|← 5강]] · 다음 강의: [[harrison-lectures/flutter/07-stateful|7강. StatefulWidget과 setState →]]
