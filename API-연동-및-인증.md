# 🔐 API 연동 및 인증 구조

## 1. Axios 사용 이유
- 모든 HTTP 요청을 Axios로 통일하여 일관성 유지
- Interceptor를 통해 공통 헤더 및 오류 응답 처리

## 2. JWT 기반 인증 흐름
1. 로그인 시 ID/PW를 전송
2. 서버에서 JWT 토큰을 발급 → 프론트에서 LocalStorage 저장
3. Axios가 모든 요청에 자동으로 토큰을 포함
4. 401 응답 발생 시 로그인 페이지로 이동

## 3. 이미지 업로드 처리
- FormData 객체를 통해 이미지 및 기타 데이터를 함께 전송
- Content-Type은 multipart/form-data로 설정