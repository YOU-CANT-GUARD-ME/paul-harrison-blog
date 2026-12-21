---
title: Day 1. 초록일기 홈 화면
description: 식물 물주기 앱 홈 화면 따라 만들기. 디자인이랑 내 거 비교
date: 2026-12-21
tags:
  - flutter
  - learning
---

B 연습 첫날. 식물 물주기 앱 "초록일기" 홈 화면이다. 1주차라 시간은 안 쟀다.

왼쪽이 받은 디자인, 오른쪽이 내가 만든 거.

| 디자인 | 내가 만든 거 |
| --- | --- |
| ![디자인](./images/day01-design.png) | ![내가 만든 거](./images/day01-mine.png) |

꽤 비슷하게 나온 것 같다. 근데 나란히 놓고 보니까 다른 데가 보인다.

- 칩에 "치실", 카드에 "참실"이라고 씀. 둘 다 **침실**이다 ㅋㅋ 치실은 이 닦는 거
- 디자인은 "거실 · 3일마다"처럼 가운데 점이 있는데 나는 그냥 띄어쓰기만 함
- 아래 바가 디자인은 위쪽 모서리만 둥근데 나는 네 모서리 다 둥글게 함

## 화면 구조

위에서부터 이렇게 쌓았다.

- 인사말 + 알림 버튼 (Row)
- 초록 카드 (이번 주 물주기 5 / 8)
- 칩 4개 (전체 / 거실 / 침실 / 베란다)
- 내 식물 + 전체보기
- 식물 카드 4개
- 아래 바

알림 버튼 오른쪽 위 주황 점은 Stack으로 했다. 종 아이콘 깔고 그 위에 Positioned로 8x8짜리 동그라미 올림.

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
        decoration: BoxDecoration(
          borderRadius: BorderRadius.circular(100),
          color: Color(0xffff7a59),
        ),
      ),
    ),
  ],
),
```

진행 바도 Stack이다. 반투명 흰색 바 깔고 그 위에 흰색 바를 짧게 올렸다.

## 식물 카드는 위젯 하나로

카드 4개가 모양이 똑같고 글자랑 아이콘만 달라서 Plant라는 위젯을 따로 만들었다. 오른쪽 "오늘" 뱃지는 글자가 "오늘"이면 주황, 아니면 회색.

```dart
Plant(plant: Icon(Icons.local_florist, color: Color(0xff2f9e6e)), name: "몬스테라", detail: "거실 · 3일마다", due: "오늘"),
```

```dart
color: due == "오늘" ? Color(0xffffede7) : Color(0xfff0f2f1),
```

여기서 처음에 변수 이름을 `Icon`이라고 지었다. `final Icon Icon;` 이런 식으로. 그러니까 밑에서 `Icon(...)` 쓰려고 할 때 플러터가 위젯 Icon인지 내 변수 Icon인지 헷갈려서 에러가 났다. 변수 이름은 소문자로 (`plant`, `icon`) 짓기.

그리고 Icon이랑 IconData도 다르다. `Icons.eco`는 그냥 아이콘 모양(IconData)이고, `Icon(Icons.eco)`가 화면에 그려지는 위젯이다. 모양만 넘기고 안에서 Icon으로 감싸도 되고, 나처럼 Icon 위젯을 통째로 넘겨도 된다. 대신 타입을 맞춰야 됨.

## 제일 오래 걸린 거: ListView 높이

식물 카드를 ListView로 바꾸니까 화면이 아예 안 나왔다. 에러에 unbounded height 어쩌고.

Column은 안에 있는 애들한테 "높이 얼마든지 써도 돼"라고 한다. 근데 ListView는 끝없이 길어질 수 있는 애라서 "얼마든지"라고 하면 진짜 끝없이 늘어나버린다. 그래서 플러터가 포기함.

해결은 Expanded로 감싸서 "남은 공간만큼만 써"라고 정해주는 거다. 내 화면은 Column 안에 Column 안에 ListView라서 **두 군데 다** Expanded가 필요했다. 하나만 감쌌을 땐 여전히 안 됐음.

그리고 바깥 Column에 `mainAxisSize: MainAxisSize.min` 넣어놨던 것도 빼야 됐다. 이건 "필요한 만큼만 작게 있어"라는 뜻이라, Expanded가 "남은 공간 다 써"라고 하는 거랑 싸운다.

```dart
Expanded(
  child: Column(
    children: [
      // 내 식물 / 전체보기 Row
      Expanded(
        child: ListView(
          padding: EdgeInsets.zero,
          children: [ ... ],
        ),
      ),
    ],
  ),
),
```

`padding: EdgeInsets.zero`는 ListView가 위에 자기 맘대로 빈칸을 넣어서 뺀 거다. 왜 "내 식물" 밑에 빈 공간이 크게 생기나 했는데 ListView가 기본으로 넣는 거였다.

## 아래 바

아래 바는 Column 맨 밑에 넣는 게 아니라 Scaffold의 `bottomNavigationBar:` 자리에 넣었다. 그러면 알아서 맨 밑에 붙는다.

디자인은 높이 84인데 84로 하니까 오버플로우(노란 줄무늬)가 떴다. 위에 있는 내용이 바 때문에 줄어든 공간에 다 안 들어가서 그런 거였다. 리스트를 스크롤되게(위의 Expanded + ListView) 바꾸니까 해결. 이제 마지막 카드가 바 뒤에 조금 가려지는데 디자인도 원래 그렇다.

## 가운데 점

"거실 · 3일마다"의 점은 키보드에 없어서 뭔지 몰랐다. 가운뎃점 `·` 이라는 문자고, 그냥 복붙해서 글자 안에 넣으면 된다. 마침표(.)랑 다른 거다.

## 다음에 할 거

- 침실 오타 고치기, 가운데 점 넣기
- 아래 바 위쪽 모서리만 둥글게 (`BorderRadius.vertical(top: Radius.circular(24))`)
- 애니메이션: 컨트롤러 하나로 인사말 → 초록 카드 → 식물 카드 하나씩 순서대로 나오게 (Interval)

[[learning/competition/b-module/index|B 모듈 준비]]로 돌아가기
