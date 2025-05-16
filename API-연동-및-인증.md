# 🔐 API 연동 및 인증 구조

## 📡 Axios 사용 이유 (IMHR 프로젝트 기준)

IMHR 프론트엔드 프로젝트에서는 백엔드 API 통신을 위해 **Axios**를 단일 HTTP 클라이언트로 채택하였습니다. 그 이유는 다음과 같습니다:

## 🌧️ 1) 표준화된 API 요청 처리
- 모든 HTTP 요청을 `Axios`로 통일함으로써 **코드 일관성** 유지
- RESTful API 설계에 맞춘 `GET`, `POST`, `PUT`, `DELETE` 요청을 명확하게 작성 가능

## 🌧️ 2) 글로벌 설정이 편리함
- `baseURL`, `headers`, `timeout` 등을 Axios 인스턴스 수준에서 전역으로 설정 가능
- 환경별(`dev`, `prod`) API 주소 자동 분기 가능 (`process.env` 활용)

```js
const api = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 5000,
  headers: {
    'Content-Type': 'application/json',
  }
});
```

## 🌧️ 3) Interceptor를 통한 요청/응답 가공
- 요청(Request) 시 자동으로 **JWT 토큰 삽입** 가능
- 응답(Response)에서 **401(Unauthorized)** 등의 오류를 가로채 사용자 경험 개선
- 공통 에러 처리 로직을 전역에서 정의할 수 있어 **중복 코드 최소화**

```js
api.interceptors.request.use(config => {
  const token = localStorage.getItem('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});
```

## 🌧️ 4) 응답 데이터 구조 일관화
- Axios는 `response.data`, `response.status` 등 명확한 구조 제공
- 기본적으로 JSON 응답 파싱 처리 → `fetch` 대비 파싱 로직 필요 없음

## 🌧️ 5) 폼 전송 및 파일 업로드에 유리
- `multipart/form-data` 요청을 `FormData`와 함께 간단히 처리 가능
- 이미지, 사업자등록증, 첨부파일 등의 업로드 기능과 궁합이 좋음

```js
const formData = new FormData();
formData.append('image', file);
await axios.post('/api/upload', formData);
```

## 🌧️ 6) Vue 생태계와의 높은 호환성
- Vue, Nuxt 등과 함께 자주 사용되며, **관련 예제/문서/StackOverflow 자료가 풍부**
- 전역 플러그인 또는 Composition API와 함께 쉽게 통합 가능

---

## 🚩 결론

Axios는 단순히 HTTP 요청 도구가 아니라,  
**프로젝트의 구조화, 인증 흐름, 공통 처리, 유지보수성 향상**까지 고려했을 때  
Vue 기반 SPA 프로젝트에서 가장 안정적이고 실용적인 선택입니다.

## 2. JWT 기반 인증 흐름
1. 로그인 시 ID/PW를 전송
2. 서버에서 JWT 토큰을 발급 → 프론트에서 LocalStorage 저장
3. Axios가 모든 요청에 자동으로 토큰을 포함
4. 401 응답 발생 시 로그인 페이지로 이동

## 3. 이미지 업로드 처리
- FormData 객체를 통해 이미지 및 기타 데이터를 함께 전송
- Content-Type은 multipart/form-data로 설정