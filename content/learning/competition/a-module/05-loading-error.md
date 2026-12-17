---
title: 5. 로딩 / 에러 / 빈 화면
description: 인터넷 끊겨도 앱이 안 멈추게 만들기
date: 2026-12-17
tags:
  - flutter
  - learning
---

4번까지 만든 앱은 인터넷이 잘 될 때만 괜찮다. 와이파이 끄고 켜보면 로딩 동그라미가 끝도 없이 돈다. 사용자 입장에선 기다려야 되는지 고장난 건지 모른다.

규칙에 "앱이 정해진 입력만이 아니라 안정적으로 동작해야 한다"는 말이 있어서 이건 꼭 해야 된다.

화면이 비어있는 이유는 사실 세 가지다.

- 아직 받아오는 중 (로딩)
- 받아오다가 실패함 (에러)
- 다 받았는데 진짜 글이 0개임 (빈 목록)

전에는 `posts.isEmpty`면 무조건 로딩 동그라미 보여줬다. 그러니까 셋을 구분을 못 했던 거다. 그래서 변수를 두 개 더 만들었다.

```dart
List<Post> posts = [];
bool isLoading = true;
String? error;
```

`isLoading`은 처음엔 true. 받아오는 중이니까. `error`는 처음엔 null이고, 실패하면 여기에 메시지를 넣는다.

## try / catch

인터넷이 아예 없으면 `http.get`이 statusCode를 주는 게 아니라 그냥 에러를 던져버린다. 그래서 `if (res.statusCode == 200)`만으로는 못 잡는다. 앱이 거기서 멈춘다.

그래서 `try`로 감쌌다. try 안에서 터지면 catch로 넘어간다.

```dart
Future<void> loadPost() async {
  try {
    final res = await http.get(Uri.parse("https://jsonplaceholder.typicode.com/posts"));
    if (res.statusCode == 200) {
      final List data = jsonDecode(res.body);
      setState(() {
        posts = data.map((e) => Post.fromJson(e)).toList();
        isLoading = false;
      });
    } else {
      setState(() {
        error = "서버에 문제가 있어요. 잠시 후 다시 시도해 주세요.";
        isLoading = false;
      });
    }
  } catch (e) {
    setState(() {
      error = "인터넷 연결을 확인해 주세요.";
      isLoading = false;
    });
  }
}
```

정리하면 이렇다.

- 200 → 글 넣고 로딩 끝
- 200 아님 → 서버 문제 메시지
- 아예 터짐 → 인터넷 문제 메시지

세 군데 다 `isLoading = false` 넣어야 된다. 하나라도 빼먹으면 동그라미가 영원히 돈다. (내가 그랬다. 아래 참고)

## buildBody()

처음엔 `child:` 안에 바로 `if` 쓰려고 했는데 안 된다. `child:`에는 위젯 하나만 들어갈 수 있고 if는 위젯이 아니라서.

`? :`를 여러 개 이어서 쓰면 되긴 하는데 세 개 넘어가니까 읽을 수가 없었다. 그래서 위젯을 돌려주는 함수를 따로 만들었다. 함수 안에서는 if 마음대로 쓸 수 있다.

```dart
body: Padding(
  padding: EdgeInsets.all(20),
  child: buildBody(),
)
```

```dart
Widget buildBody() {
  if (isLoading) return Center(child: CircularProgressIndicator());
  if (error != null) {
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Text(error!, style: TextStyle(fontSize: 20)),
          SizedBox(height: 12),
          ElevatedButton(
            onPressed: () {
              setState(() {
                error = null;
                isLoading = true;
              });
              loadPost();
            },
            child: Text("다시 시도"),
          ),
        ],
      ),
    );
  }
  if (posts.isEmpty) return Center(child: Text("글이 없어요."));
  return ListView.builder(...);
}
```

위에서부터 순서대로 확인하고 맞으면 바로 return 해서 끝난다. 로딩 → 에러 → 빈 목록 → 진짜 목록.

`mainAxisSize: MainAxisSize.min`은 Column이 화면 전체 높이 차지하지 말고 내용만큼만 되라는 거. 이거 없으면 Center 해도 글자가 위에 붙어 있다.

## 다시 시도 버튼

에러 났을 때 앱 껐다 켜라고 할 수는 없으니까 버튼을 넣었다.

누르면 하는 일은 딱 두 개다.

1. `error = null`, `isLoading = true`로 되돌리기 (다시 처음 상태로)
2. `loadPost()` 다시 부르기

1번을 setState 안에서 해야 화면이 동그라미로 바뀐다. 그 다음에 loadPost가 알아서 성공이든 실패든 다시 채워준다.

## 상세 페이지

상세 페이지도 똑같이 했다. 다른 건 `posts.isEmpty` 대신 `post == null` 확인하는 거 하나.

```dart
Post? post;
String? error;
bool isLoading = true;

Future<void> loadPost() async {
  try {
    final res = await http.get(Uri.parse("https://jsonplaceholder.typicode.com/posts/${widget.id}"));
    if (res.statusCode == 200) {
      setState(() {
        final data = jsonDecode(res.body);
        post = Post.fromJson(data);
        isLoading = false;
      });
    } else {
      setState(() {
        error = "서버에 문제가 있어요. 잠시 후 다시 시도해 주세요.";
        isLoading = false;
      });
    }
  } catch (e) {
    setState(() {
      error = "인터넷 연결을 확인해 주세요.";
      isLoading = false;
    });
  }
}
```

buildBody는 목록 페이지랑 거의 같고 마지막만 `if (post == null) return Center(child: Text("글이 없음"));` 하고 Column으로 제목, 본문 보여준다.

## 테스트한 방법

에러 화면은 일부러 실패를 만들어야 볼 수 있다. 두 가지 해봤다.

- **에뮬레이터** 비행기 모드 켜기 → "인터넷 연결을 확인해 주세요." 나옴. 그 상태로 비행기 모드 끄고 다시 시도 누르면 목록 뜬다.
- 주소를 `typicode.comxx` 이런 식으로 일부러 틀리게 쓰기 → 이것도 catch로 간다.

처음에 맥북 와이파이를 끄려고 했는데 그럴 필요 없다. 에뮬레이터 안에서 비행기 모드 켜면 된다. 맥북 끄면 다른 것도 다 끊긴다.

## 내가 한 실수

- `posts["index"]` 이렇게 따옴표 넣음. `posts[index]`가 맞다. 따옴표 넣으면 "index"라는 글자를 찾는 거라서 리스트에선 안 된다.
- 에러 화면에 `Text("Error")` 이렇게 그냥 Error라는 글자를 띄움. 메시지를 애써 넣어놓고 안 보여준 거다. `Text(error!)`가 맞다.
- 비행기 모드를 맥북에서 켜려고 함. 에뮬레이터에서 켜야 됨.
- `if (isLoading) return ...` 같은 거에서 `{ }` 빼먹었다고 노란 줄 뜸. 한 줄짜리는 괜찮은데 여러 줄이면 `{ }` 넣는 게 낫다.
- 상세 페이지에서 성공했을 때 `isLoading = false` 빼먹음. 데이터는 다 왔는데 동그라미가 계속 돌았다. 맨 위에 `if (isLoading)`이 먼저 걸리니까 아래까지 가지도 못 한 거.
- 상세 페이지 에러 부분에서 `Center(` 앞에 `return` 빼먹음. 위젯을 만들기만 하고 돌려주질 않았다.
- 메시지에 "서비에 문제가 있어요" 오타. 서버다 ㅋㅋ

이번 거는 새로운 위젯은 거의 없고 "언제 뭘 보여줄지" 순서 정하는 게 전부였다. 근데 이거 안 하면 앱이 진짜 쉽게 멈춰 보인다. 다음부터 서버 통신하는 페이지는 무조건 이 세 개(isLoading, error, buildBody)부터 깔고 시작하려고 한다.

이전: [[learning/competition/a-module/04-model|4. 모델 클래스 (fromJson)]] · 다음: [[learning/competition/a-module/06-search|6. 검색]]
