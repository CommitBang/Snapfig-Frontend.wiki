# Developer Guide

## 프로젝트 구조


## 코딩 컨벤션
- 커밋 메시지: `type(scope): 설명`
- 브랜치: `feature/*`, `bugfix/*`, `hotfix/*`
- Dart 스타일: `flutter format`, `flutter analyze`

## 빌드 스크립트
- 모델 코드 생성: `build_runner`
- 린트 & 포맷: `flutter analyze` / `flutter format`

## 테스트 실행
- 단위 테스트: `flutter test test/unit`
- 위젯 테스트: `flutter test test/widget`
- 통합 테스트: `flutter test integration_test/`