---
title: 1. integration_test 기초
description: 로봇이 앱 대신 눌러보기. 카운터 테스트, 실패 읽기, enterText
date: 2026-12-21
tags:
  - flutter
  - learning
---

사실 C는 12월 11일에 한 번 시작했었는데, 그때 설정 코드를 한 번에 받아서 뭐가 뭔지 하나도 몰랐다. 그래서 오늘 처음부터 다시 했다. 이번엔 한 줄씩 설명 듣고 나서 짰다.

## 로봇이라고 생각하기

테스트 코드는 로봇한테 주는 쪽지다. 로봇이 하는 건 딱 다섯 개.

| 하는 거 | 코드 |
| --- | --- |
| 앱 켜기 | `tester.pumpWidget(MyApp())` |
| 찾기 | `find.byKey(Key("plus"))` |
| 하기 (누르기, 글자 치기) | `tester.tap(...)`, `tester.enterText(...)` |
| 기다리기 | `tester.pumpAndSettle()` |
| 확인하기 | `expect(...)` |

로봇은 눈이 없어서 버튼을 이름표(Key)로 찾는다. 그래서 앱 쪽 버튼에 미리 이름표를 붙여놔야 된다.

```dart
FloatingActionButton(
  key: Key("plus"),
  onPressed: () => setState(() => count++),
  child: Icon(Icons.add),
),
```

## 준비

`pubspec.yaml`의 dev_dependencies에 넣는다.

```yaml
dev_dependencies:
  integration_test:
    sdk: flutter
  flutter_test:
    sdk: flutter
```

테스트 파일은 프로젝트에 `integration_test` 폴더 만들고 그 안에 `app_test.dart`로 만든다. 실행은 터미널에서

```
flutter test integration_test/app_test.dart
```

에뮬레이터 켜놔야 된다. 진짜 앱이 켜지고 로봇이 누르는 게 보인다.

## 카운터 3번 누르기

+ 버튼 세 번 누르면 숫자가 3이 되는지 확인.

```dart
import 'package:c_module_practice/main.dart';
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets("tap three times", (tester) async {
    await tester.pumpWidget(MyApp());
    await tester.tap(find.byKey(Key("plus")));
    await tester.tap(find.byKey(Key("plus")));
    await tester.tap(find.byKey(Key("plus")));
    await tester.pumpAndSettle();
    expect(find.text("3"), findsOneWidget);
  });
}
```

`IntegrationTestWidgetsFlutterBinding.ensureInitialized()`는 "이거 진짜 기기에서 돌리는 테스트야"라고 준비시키는 줄이다. 맨 위에 한 번.

`expect(find.text("3"), findsOneWidget)`은 "화면에 3이라는 글자가 딱 하나 있어야 돼"라는 뜻.

통과하면 `All tests passed!` 나온다.

pumpAndSettle은 마지막에 한 번만 해도 통과는 됐는데, 누를 때마다 해주는 게 더 안전하다고 한다. 누르고 화면 바뀌는 거 기다리고, 또 누르고. 실제 앱에선 누른 다음에 애니메이션이 있을 수도 있으니까.

## 일부러 틀려보기

expect를 `"5"`로 바꿔서 일부러 실패시켜봤다. 실패할 때 뭐라고 나오는지 알아야 대회에서 당황 안 하니까. 대충 이런 식으로 나온다 (길어서 줄임).

```
Expected: exactly one matching candidate
  Actual: _TextWidgetFinder:<Found 0 widgets with text "5": []>
...
app_test.dart line 15
```

- **Expected**: 내가 기대한 거 (5가 하나 있어야 됨)
- **Actual**: 실제로 본 거 (5인 글자 0개)
- **line**: 몇 번째 줄에서 실패했는지

이 세 개만 보면 뭐가 틀렸는지 거의 다 안다.

## 글자 입력 (enterText)

두 번째는 이름 칸에 "Paul" 치고 버튼 누르면 "Hello, Paul" 나오는 화면. 앱 쪽엔 TextField에 `Key("name")`, 버튼에 `Key("hello")` 붙였다.

처음에 기억으로 쓴 거:

```dart
testWidgets("say hello", (tester) async {
  await tester.pumpWidget(MyApp());
  await tester.enterText(find.byKey(Key("name")), "Paul");
  await tester.tap(find.byKey(Key("hello")));
  await tester.pumpAndSettle();
});
```

이거 돌리면 통과는 한다. 근데 확인을 안 했으니까 Hello가 안 떠도 통과함 ㅋㅋ 로봇한테 눌러보라고만 하고 결과는 안 물어본 거다. 마지막에 expect를 넣어야 된다.

```dart
  expect(find.text("Hello, Paul"), findsOneWidget);
```

다섯 개 표(켜기, 누르기, 치기, 기다리기, 확인) 보면서 빈칸 채우기로 한 번 하고, 그 다음엔 안 보고 파일 전체를 두 번 썼다. 두 번 다 됐음.

## 내가 한 실수

- 처음 C 시작할 때 설정 코드만 복붙하고 뭔지 모르고 넘어감. 그래서 다시 함
- enterText 테스트에서 expect 빼먹음. 확인 없는 테스트는 그냥 앱 눌러보기일 뿐이다

다음은 로그인 화면 테스트. 칸 두 개 채우고, 틀리면 에러 글자 나오는지 / 맞으면 다음 화면 가는지 확인하는 거.

[[learning/competition/c-module/index|C 모듈 준비]]로 돌아가기
