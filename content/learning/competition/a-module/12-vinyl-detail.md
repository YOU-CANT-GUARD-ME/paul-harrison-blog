---
title: 12. 실전 과제 - Vinyl Groove 상세 화면
description: 카드 누르면 상세 열기, 서버 코드를 Map으로 글자 바꾸기, 판매자 / 가격 / 구매하기
date: 2026-12-30
tags:
  - flutter
  - learning
---

> 앨범 카드 누르면 id 넘겨서 상세 화면 열고, 상세 화면이 `/products/{id}`로 직접 받아오기.

![상세](./images/vinyl-detail-small.png)

## 핵심 개념

- 3번(상세 화면)이랑 똑같다. **id만 넘기고** 상세가 `widget.id`로 다시 주문
- 카드 누르는 건 `album()` 카드 안에 넣어서 홈이랑 탐색 둘 다 됨
- 받기 전엔 `post`가 null → **로딩 먼저 확인**하고 return
- 서버는 **코드**를 준다 (`HIPHOP`, `DIRECT`, `M`). 화면엔 글자로 → **Map으로 바꾸기**: `genreNames[코드]`
- 상품 설명은 서버가 이미 문장으로 줘서 Map 필요 없음
- 라벨 이름은 서버가 준 JSON 보고 **그대로** (`albumName`, `artist`, `price`, `seller`)
- 안에 또 있는 건 한 번 더 꺼내기: `post!["seller"]["name"]`
- 가격 쉼표 = `NumberFormat("#,###").format(...)`
- 구매하기는 "준비 중" 메시지만 (SnackBar)

## 코드

카드 누르면 이동:

```dart
onTap: () {
  Navigator.push(context, MaterialPageRoute(builder: (context) => AlbumDetailScreen(id: p["id"])));
},
```

받아오기 + 로딩:

```dart
Map? post;

Future<void> loadDetail() async {
  final res = await http.get(Uri.parse("http://10.0.2.2:8080/products/${widget.id}"));
  if (!mounted) return;
  if (res.statusCode == 200) {
    final data = jsonDecode(res.body);
    setState(() {
      post = data["data"];
    });
  }
}

// build 맨 위
if (post == null) {
  return Scaffold(body: Center(child: CircularProgressIndicator()));
}
final seller = post!["seller"];
```

코드 → 글자 Map:

```dart
Map tradeNames = {"DIRECT": "직거래", "DELIVERY": "택배", "BOTH": "둘 다"};
Map gradeTexts = {
  "M": "Mint. 개봉했으나 새것과 다름없는 완벽한 상태입니다.",
  "NM": "Near Mint. 거의 새것에 가까운 상태로, 미세한 사용감만 있습니다.",
  // ...
};

Text(tradeNames[post!["tradeMethod"]]),
Text(gradeTexts[post!["condition"]]),
Text(seller["name"]),
Text("₩ ${NumberFormat("#,###").format(post!["price"])}"),
```

구매하기:

```dart
onTap: () {
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(content: Text("상품 준비 중 입니다.")),
  );
},
```

## 조심

- 라벨 틀리면 (`post!["post"]` 같은 거) `Null is not a subtype of String` 에러. 서버 JSON 보고 맞추기
- Map 만들어 놓고 `Text(post!["genre"])` 그대로 쓰면 코드가 그대로 보임. `genreNames[...]`로 감싸기
- 판매자 이름 손으로 치지 말기. 서버 값 쓰기
- 로딩 체크 없이 `post!` 쓰면 터짐
- 상태 등급 문장은 채점에서 글자 그대로 봄. 마침표까지

## 아직 남은 거

화면 스크롤, 스크롤하면 사진 작아지는 거 (SliverAppBar), 사진 아래 어두워지는 거. 그리고 M 문장 끝에 마침표 (상태입니다**.**)

이전: [[learning/competition/a-module/11-vinyl-home-explore|11. 실전 과제: Vinyl Groove 홈 / 탐색]]
