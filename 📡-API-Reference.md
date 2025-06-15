완성 후 삭제 - 백엔드(또는 AI 서버) 주요 REST/GraphQL 엔드포인트 정리

요청·응답 예시, 인증 방식, 에러 코드 표

# API Reference

## Base URL
- http://<server-address>:<port>/api/v1

---

## 주요 REST 엔드포인트

| 메서드 | 경로                       | 설명                                       |
| ------ | -------------------------- | ------------------------------------------ |
| POST   | `/analyze`                 | PDF 파일 업로드·분석                       |
| GET    | `/documents`               | 분석된 문서 목록 조회                      |
| GET    | `/documents/{id}`          | 특정 문서의 메타데이터 및 페이지 정보 조회 |
| GET    | `/documents/{id}/figures`  | 특정 문서의 Figure 목록 조회               |
| POST   | `/auth/login`              | API Key 발급용 로그인 (옵션)               |
| POST   | `/graphql`                 | GraphQL 쿼리 실행                          |

---

## GraphQL 엔드포인트

- **URL**: `/graphql`
- **예시 쿼리**:  
  ```graphql
  query GetDocument($id: ID!) {
    document(id: $id) {
      id
      metadata { title, author, pages }
      figures { figure_id, page_idx, confidence }
    }
  }
  ```

- **예시 응답**:  
  ```json
  {
  "data": {
    "document": {
      "id": "123",
      "metadata": { "title": "Sample", "author": "Lee", "pages": 5 },
      "figures": [
        { "figure_id": "1", "page_idx": 0, "confidence": 0.92 }
      ]
     }
   }
  }
  ```
---
## 인증 방식
### API Key:
- 발급: POST /auth/login (이메일/비밀번호) 또는 운영자 수동 등록
- 전송: 모든 요청 헤더에 x-api-key: <your_api_key> 포함

### 예시:
  ```bash
  curl -H "x-api-key: YOUR_API_KEY" \
     -F "file=@doc.pdf" \
     http://localhost:5000/api/v1/analyze
  ```

---

## 요청/응답 예시

### PDF 분석 요청
  ```bash
  curl -X POST http://localhost:5000/api/v1/analyze \
  -H "x-api-key: YOUR_API_KEY" \
  -F "file=@document.pdf"
  ```
- 응답 (200 OK)
  ```json
  {
  "metadata": { "title": "Doc", "author": "Kim", "pages": 10 },
  "pages": [ /* ... */ ],
  "figures": [ /* ... */ ],
  "mapping_statistics": { "total_references": 12, "matched_references": 10, "match_rate": 0.83 }
  }
  ```

### 문서 목록 조회
  ```bash
  curl http://localhost:5000/api/v1/documents \
  -H "x-api-key: YOUR_API_KEY"

  ```

- 응답 (200 OK)
  ```json
  [
  { "id": "123", "title": "Doc1", "created_at": "2025-06-01T12:00:00Z" },
  { "id": "124", "title": "Doc2", "created_at": "2025-06-02T09:30:00Z" }
  ]
  ```
---

## 에러코드
| HTTP 상태 | 에러 코드           | 설명                                 |
|-----------|--------------------|--------------------------------------|
| 400       | `BAD_REQUEST`       | 잘못된 요청 (파일 누락, 형식 오류)      |
| 401       | `UNAUTHORIZED`      | 인증 실패 (API Key 미전달/유효하지 않음) |
| 403       | `FORBIDDEN`         | 권한 없음                             |
| 404       | `NOT_FOUND`         | 리소스를 찾을 수 없음                 |
| 413       | `PAYLOAD_TOO_LARGE`  | 업로드 파일 크기 초과                  |
| 500       | `INTERNAL_ERROR`    | 서버 처리 중 오류 발생                |

---