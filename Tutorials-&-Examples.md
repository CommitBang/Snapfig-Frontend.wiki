# Tutorials & Examples

## 튜토리얼 목록
1. **첫 PDF 업로드부터 주석 팝업까지**
   - PDF 선택 → OCR 처리 → 주석–Figure 팝업 확인
2. **AI Figure Q&A 기능 구현**
   - OpenAI/Gemini API 연동 → Figure 분석 요청 → 응답 처리
3. **새 OCR 엔진 연동하기**
   - 설정 → API 호출 예시 → 결과 매핑

## 코드 스니펫 예시
```dart
// Figure 팝업 호출
void showFigureDialog(BuildContext context, FigureInfo info) {
  showDialog(
    context: context,
    builder: (_) => FigurePopup(info: info),
  );
}