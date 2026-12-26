---
title: 1. integration_test 기초
description: 로봇이 앱 대신 눌러보기. 카운터 테스트, 실패 읽기, enterText
date: 2026-12-21
tags:
  - flutter
  - learning
---

> 테스트 코드 = 로봇한테 주는 쪽지. 로봇이 앱을 대신 눌러보고 확인한다.

## 핵심 개념

로봇이 하는 건 다섯 개.

| 하는 거 | 코드 |
| --- | --- |
| 켜기 | `tester.pumpWidget(MyApp())` |
| 찾기 | `find.byKey(Key("plus"))` |
| 하기 | `tester.tap(...)`, `tester.enterText(..., "Paul")` |
| 기다리기 | `tester.pumpAndSettle()` |
| 확인 | `expect(find.text("3"), findsOneWidget)` |

- 로봇은 눈이 없어서 **Key**로 찾는다 → 앱 쪽 위젯에 `key: Key("plus")` 붙이기
- 파일은 `integration_test/app_test.dart`, 실행은 `flutter test integration_test/app_test.dart` (에뮬레이터 켜고)
- 실패하면 **Expected**(기대), **Actual**(실제), **line**(몇 번째 줄) 세 개만 보기
- **expect 없으면** 확인을 안 해서 무조건 통과. 꼭 넣기

## 준비

```yaml
dev_dependencies:
  integration_test:
    sdk: flutter
  flutter_test:
    sdk: flutter
```

## 코드

```dart
import 'package:c_module_practice/main.dart';
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets("tap three times", (tester) async {
    await tester.pumpWidget(MyApp());
    for (int i = 0; i < 3; i++) {
      await tester.tap(find.byKey(Key("plus")));
      await tester.pumpAndSettle();
    }
    expect(find.text("3"), findsOneWidget);
  });

  testWidgets("say hello", (tester) async {
    await tester.pumpWidget(MyApp());
    await tester.enterText(find.byKey(Key("name")), "Paul");
    await tester.tap(find.byKey(Key("hello")));
    await tester.pumpAndSettle();
    expect(find.text("Hello, Paul"), findsOneWidget);
  });
}
```

- `ensureInitialized()`는 맨 위에 한 번
- pumpAndSettle은 누를 때마다 해주는 게 안전

다음: 로그인 화면 테스트 (칸 두 개 채우고, 틀리면 에러 글자 / 맞으면 다음 화면)

[[learning/competition/c-module/index|C 모듈 준비]]로 돌아가기
