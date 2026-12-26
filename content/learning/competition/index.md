---
title: "요즘 공부하는 거 (기능대회 준비)"
description: 기능경기대회 모바일 앱 개발 준비. 까먹었을 때 다시 보는 곳
date: 2026-12-15
tags:
  - flutter
  - learning
---

기능경기대회 모바일 앱 개발 직종 준비 중. 대회는 2027년 4월 초, 목표는 금메달.

까먹었을 때 와서 핵심만 빨리 보려고 정리해 둔 곳이다.

## 과제 세 개 (다 따로 나옴)

- **A**: 서버랑 통신하는 앱 (서버는 주어짐, 내 앱이 말 거는 거) → [[learning/competition/a-module/index|A 모듈 준비]]
- **B**: 디자인 사진 보고 똑같이 + 애니메이션 → [[learning/competition/b-module/index|B 모듈 준비]]
- **C**: 로봇이 앱 눌러보는 테스트 코드 (integration_test) → [[learning/competition/c-module/index|C 모듈 준비]]

## 애니메이션 기본 패턴

- 순서대로 나오기: 컨트롤러 하나 + `Interval`
- 페이지 넘길 때 슬라이드: `SlideTransition` + `Tween<Offset>`
- 통통 튀기: `ScaleTransition` + `await forward()` → `reverse()`
- 계속 떠다니기: `repeat(reverse: true)`
- 카드 뒤집기: `Matrix4.rotationY`, 0.5 넘으면 앞면으로 바꾸기
- **dispose 꼭!** (자꾸 까먹음)
