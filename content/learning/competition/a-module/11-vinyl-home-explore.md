---
title: 11. 실전 과제 - Vinyl Groove 홈 / 탐색 화면
description: 아래 바로 화면 바꾸기, 탭 정렬, 가로 목록, 검색 + 필터 + 정렬 + 그리드
date: 2026-12-28
tags:
  - flutter
  - learning
---

> Vinyl Groove 홈이랑 탐색. 아래 바로 화면 바꾸고, 서버에 조건 붙여서 상품 받아오기.

| 홈 | 탐색 |
| --- | --- |
| ![홈](./images/vinyl-home.png) | ![탐색](./images/vinyl-explore.png) |

## 핵심 개념

- **아래 바는 MainScreen 하나에만**. 화면들은 리스트에 넣고 `screens[page]`로 바꿔 끼우기
- 로그인 성공하면 HomeScreen 말고 **MainScreen**으로 이동 (회원가입 끝나면 `pop`으로 로그인에 돌아가기)
- 홈 검색창은 진짜 칸 아님. 눌리는 상자(GestureDetector)일 뿐
- 탭 밑줄: 모든 탭에 밑줄 있고, **고른 것만 색**, 나머지는 `Colors.transparent`
- 탭 바꾸면 `tab = index` + `loadProducts()` (sort를 `sorts[tab]`로)
- 가로 목록 = `SizedBox(height: ...)` 안에 `ListView.builder(scrollDirection: Axis.horizontal)`
- 카드는 `album(p, width)` 함수 하나로 홈이랑 탐색 둘 다 씀
- 조건 여러 개 = **Map으로 모으고** `Uri.replace(queryParameters: q)`. 비어있는 조건은 안 넣기
- 필터 칩 = `[보이는 글자, 서버 코드]` 짝. 고른 코드랑 같으면 금색
- 정렬 = `DropdownButton` (고른 줄 색은 `Theme`의 `focusColor`)
- 3칸 그리드 = `GridView.builder` + `SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 3)`
- 화면 나가고 나서 setState 하면 에러 → `if (!mounted) return;`

## 코드

아래 바 (MainScreen):

```dart
int page = 0;
List<Widget> screens = [HomeScreen(), SearchScreen(), Center(child: Text("마이페이지"))];

body: screens[page],
bottomNavigationBar: BottomNavigationBar(
  currentIndex: page,
  onTap: (index) => setState(() => page = index),
  items: [
    BottomNavigationBarItem(icon: navIcon("home", 0), label: "홈"),
    BottomNavigationBarItem(icon: navIcon("search", 1), label: "탐색"),
    BottomNavigationBarItem(icon: navIcon("mypage", 2), label: "마이페이지"),
  ],
),
```

홈 탭:

```dart
int tab = 0;
List sorts = ["popular", "recent", "price_asc"];

// loadProducts 안에서
http.get(Uri.parse("http://10.0.2.2:8080/products?sort=${sorts[tab]}&limit=10"));

Widget tabText(String text, int index) {
  return GestureDetector(
    onTap: () {
      setState(() => tab = index);
      loadProducts();
    },
    child: Container(
      padding: EdgeInsets.only(bottom: 8),
      decoration: BoxDecoration(
        border: Border(bottom: BorderSide(
          color: tab == index ? Color(0xffD6AE5B) : Colors.transparent,
          width: 2,
        )),
      ),
      child: Text(text),
    ),
  );
}
```

탐색 주소 만들기:

```dart
Map<String, String> q = {"sort": sort, "page": "1", "size": "12"};
if (searchController.text != "") q["keyword"] = searchController.text;
if (genre != "") q["genres"] = genre;
if (condition != "") q["conditions"] = condition;
if (trade != "") q["tradeMethod"] = trade;

final res = await http.get(
  Uri.parse("http://10.0.2.2:8080/products").replace(queryParameters: q),
);
```

필터 칩:

```dart
List genres = [["전체", ""], ["Rock", "ROCK"], ["Hip-Hop", "HIPHOP"], ["R&B/Soul", "RNB_SOUL"]];

for (var item in items)
  GestureDetector(
    onTap: () {
      setState(() => onPick(item[1]));
      loadProducts();
    },
    child: Container(
      color: picked == item[1] ? Color(0xffD6AE5B) : Color(0xff1e1e1e),
      child: Text(item[0]),
    ),
  )
```

정렬:

```dart
DropdownButton<String>(
  value: sort,
  underline: SizedBox(),
  items: [
    DropdownMenuItem(value: "recent", child: Text("최신 등록순")),
    DropdownMenuItem(value: "popular", child: Text("인기 매물순")),
    DropdownMenuItem(value: "price_asc", child: Text("최저 가격순")),
  ],
  onChanged: (v) {
    setState(() => sort = v!);
    loadProducts();
  },
)
```

그리드:

```dart
Expanded(
  child: GridView.builder(
    itemCount: products.length,
    gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
      crossAxisCount: 3,
      crossAxisSpacing: 10,
      mainAxisSpacing: 10,
      childAspectRatio: 0.55,
    ),
    itemBuilder: (context, index) => album(products[index], double.infinity),
  ),
)
```

## 조심

- 아래 바를 홈 파일에 넣지 말기 (MainScreen에)
- Column 안 Column 안 ListView/GridView → **겹친 만큼 다** Expanded
- 카드 사진 높이 고정(140)하면 그리드 칸에서 1픽셀 넘침. 높이 빼고 칸 비율(`childAspectRatio`)로 맞추기
- 너비 받는 변수는 `int` 말고 **`double`** (그래야 `double.infinity`도 넣을 수 있음)
- 컨트롤러를 만들고 칸에 `controller:` 안 붙이면 `.text`가 계속 빈칸
- 컴퓨터 바꾼 뒤엔 import 확인 (answer_a 쪽 MainScreen이 자동으로 잡힘)
- 서버 코드는 철자 그대로: `HIPHOP` (밑줄 없음), `RNB_SOUL` (밑줄 있음)

## 아직 남은 거

무한 스크롤. (가격 슬라이더, 필터 초기화, 접기/펼치기는 코드 넣음. 상세는 [[learning/competition/a-module/12-vinyl-detail|12번]])

이전: [[learning/competition/a-module/10-vinyl-login-signup|10. 실전 과제: Vinyl Groove 로그인 / 회원가입]] · 다음: [[learning/competition/a-module/12-vinyl-detail|12. 실전 과제: Vinyl Groove 상세]]
