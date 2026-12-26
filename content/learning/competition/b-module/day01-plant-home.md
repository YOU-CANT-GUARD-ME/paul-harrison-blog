---
title: Day 1. 초록일기 홈 화면
description: 식물 물주기 앱 홈 화면 따라 만들기. 디자인이랑 내 거 비교
date: 2026-12-21
tags:
  - flutter
  - learning
---

> 식물 물주기 앱 홈 화면. 1주차라 시간 안 잼.

| 디자인 | 내가 만든 거 |
| --- | --- |
| ![디자인](./images/day01-design.png) | ![내가 만든 거](./images/day01-mine.png) |

## 핵심 개념

- 아이콘 위 작은 점 = **Stack + Positioned**
- 진행 바 = Stack (연한 바 위에 짧은 진한 바)
- 똑같은 카드 여러 개 = 위젯 하나 만들고 글자만 바꿔서
- Column 안 ListView = **Expanded**로 감싸기. Column이 겹쳐 있으면 **겹친 만큼 다** Expanded
- Expanded랑 `mainAxisSize: MainAxisSize.min`은 같이 쓰면 싸운다
- ListView 위에 이상한 빈칸 = `padding: EdgeInsets.zero`
- 아래 바는 Scaffold의 `bottomNavigationBar:`
- 변수 이름은 소문자 (`Icon Icon` 하면 위젯 Icon이랑 헷갈림)
- `Icons.eco` = 모양(IconData), `Icon(Icons.eco)` = 위젯
- 가운뎃점 `·` 은 복붙 (마침표 아님)

## 코드

```dart
Stack(
  children: [
    Icon(CupertinoIcons.bell),
    Positioned(
      right: 2,
      top: 1,
      child: Container(
        width: 8,
        height: 8,
        decoration: BoxDecoration(shape: BoxShape.circle, color: Color(0xffff7a59)),
      ),
    ),
  ],
)
```

```dart
Expanded(
  child: Column(
    children: [
      // 내 식물 / 전체보기
      Expanded(
        child: ListView(padding: EdgeInsets.zero, children: [ ... ]),
      ),
    ],
  ),
)
```

## 남은 거

- 스투키 카드 "참실" → "침실"
- 애니메이션: 인사말 → 초록 카드 → 식물 카드 순서대로 (컨트롤러 하나 + Interval)

[[learning/competition/b-module/index|B 모듈 준비]]로 돌아가기
