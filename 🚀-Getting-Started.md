# Getting Started

## 사전 요구사항
- Flutter SDK 3.7.2 이상
- Dart SDK 3.0 이상
- Android Studio 또는 VS Code (Flutter 플러그인 설치)
- Xcode (iOS 디바이스 빌드를 위한 경우)

## 저장소 클론
```bash
git clone https://github.com/CommitBang/Frontend.git
cd Frontend

# 의존성 패키지 설치
flutter pub get

# 코드 생성 (Isar 데이터베이스)
flutter packages pub run build_runner build

# 환경 변수 설정
   프로젝트 루트에 `.env` 파일 생성:
OCR_BASE_URL=your_ocr_server_url

# 앱 실행
flutter run



