---
title: "요즘 공부하는 거 (기능대회 준비)"
description: 서버에서 데이터 받아오는 거 공부 중. 생각보다 어려웠는데 이제 좀 알 것 같음.
date: 2026-12-15
tags:
  - flutter
  - learning
---

요즘 기능경기대회 모바일 앱 개발 직종 준비하고 있다. 대회는 내년 4월 초. 목표는 금메달이다. 써놓으니까 좀 부끄럽긴 한데 그래도 목표는 크게 잡는 게 맞는 것 같아서 그냥 적음.

올해부터 규칙이 좀 바뀌어서 A, B, C 과제가 다 따로 나온다. B는 디자인 보고 그대로 만드는 거라 그나마 익숙한데 A는 서버랑 통신하는 거고 C는 테스트 코드 짜는 거다. 둘 다 거의 처음 해보는 거라 12월은 이거 위주로 하고 있다.

## A과제: 서버에서 데이터 받아오기

(하나씩 따로 정리한 건 여기: [[learning/competition/a-module/index|A 모듈 준비]])

B랑 C도 따로 모아두기 시작했다: [[learning/competition/b-module/index|B 모듈 준비]], [[learning/competition/c-module/index|C 모듈 준비]]

처음엔 A가 백엔드 만드는 건 줄 알았다. 근데 아니었음. 서버는 이미 있고, 내 앱이 그 서버한테 말 거는 걸 만드는 거였다.

연습은 jsonplaceholder라는 연습용 서버로 하고 있다. http 패키지로 `posts/1` 같은 주소에 요청하면 글 하나가 JSON으로 온다.

처음에 코드 보고 솔직히 뭔 소린지 하나도 몰랐다. 그래서 그냥 배달 시키는 거라고 생각하기로 했는데 이게 진짜 도움이 됐다.

1. 주문하기 (http.get)
2. 스티커 확인 (statusCode가 200이면 제대로 온 거)
3. 포장 뜯기 (jsonDecode(res.body))
4. 상에 차리기 (setState)

`res`는 배달 온 상자고, `res.body`는 그 안에 든 음식, `data["title"]`은 그중에 반찬 하나. 이렇게 외우니까 안 헷갈림.

```dart
final res = await http.get(Uri.parse('https://jsonplaceholder.typicode.com/posts/1'));
if (res.statusCode == 200) {
  final data = jsonDecode(res.body);
  setState(() {
    title = data["title"];
  });
}
```

근데 실수는 엄청 했다 ㅋㅋ 주소에 typicode를 typicade로 써서 한참 안 되고, `jsonDecode(res.body)` 해야 되는데 `jsonDecode(title)` 이러고 있었다. 상자도 안 뜯고 반찬부터 꺼내려고 한 셈.

그 다음엔 글 하나 말고 `/posts`로 글 목록 전체를 받아서 ListView.builder로 띄웠다. 여기서도 목록 전체에 대고 `data["title"]` 했다가 에러 났음. 목록은 도시락이 여러 개 놓인 선반 같은 거라서, 먼저 `data[index]`로 도시락 하나를 집고 나서 title을 꺼내야 한다. 데이터 오기 전에는 빈 화면 대신 로딩 동그라미(CircularProgressIndicator) 돌게 해놨다.

그리고 목록에서 글 누르면 상세 화면으로 가는 것도 했다. 누른 글의 id만 넘겨주고, 상세 화면에서 `posts/${widget.id}`로 다시 요청하는 방식. post랑 posts 헷갈려서 또 한 번 막힘.

그리고 오늘(12/15) 모델 클래스까지 했다. `data["title"]` 이렇게 문자열로 꺼내는 대신 Post라는 클래스 만들어서 fromJson으로 바꾸는 거. 처음엔 실수 엄청 했는데 마지막엔 거의 혼자 다시 짰다.

중간에 새로운 거 계속 배우는 거 잠깐 멈추고 처음부터 다시 안 보고 짜봤다. 다시 해보니까 확실히 머리에 남는 게 다르다. 빨리 나가는 것보다 이게 맞는 것 같음.

## 애니메이션 연습

B과제에서 제일 걱정되는 게 애니메이션이라 매일 짧게 연습도 하고 있다. 지금까지 한 거:

- 화면 처음 켤 때 하나씩 순서대로 나오는 거 (컨트롤러 하나에 Interval)
- 페이지 넘어갈 때 슬라이드
- 하트 누르면 통통 튀는 거
- 카드 뒤집기

카드 뒤집기가 제일 어려웠다. 한 번에 다 하려니까 뭐가 뭔지 몰라서 세 단계로 쪼개서 했더니 됐다. dispose는 아직도 자꾸 까먹는다... 이건 진짜 고쳐야 됨.

## 다음에 할 거

C과제 테스트 코드(integration_test)도 시작은 했는데 아직 숙제가 남아있다. 1월부터는 실제 대회처럼 3시간 재고 과제 하나씩 풀어볼 계획.

천천히 하나씩. 4월까지 화이팅.
