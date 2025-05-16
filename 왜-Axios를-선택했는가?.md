# 📘 Axios vs Fetch: 왜 Axios를 선택했는가?

IMHR 프론트엔드 프로젝트에서는 백엔드 API 통신을 위해 **Axios**를 채택하였습니다.  
Axios는 fetch보다 편리한 API와 기능을 제공하며, 비동기 작업을 **더 직관적이고 효율적으로 처리할 수 있는 도구**입니다.

---

## ✅ 1. GET 요청 비교

### 📌 Axios 예시

```js
axios.get('/api/users')
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error(error);
  });
```

### 📌 Fetch 예시

```js
fetch('/api/users')
  .then(response => response.json())
  .then(data => {
    console.log(data);
  })
  .catch(error => {
    console.error(error);
  });
```

➡ Axios는 `response.data`로 바로 데이터에 접근 가능  
➡ Fetch는 `.json()` 호출로 별도 파싱 필요

---

## ✅ 2. POST 요청 비교

### 📌 Axios 예시

```js
axios.post('/api/users', { name: 'John', age: 25 })
  .then(response => {
    console.log(response.data);
  })
  .catch(error => {
    console.error(error);
  });
```

### 📌 Fetch 예시

```js
fetch('/api/users', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({ name: 'John', age: 25 })
})
  .then(response => response.json())
  .then(data => {
    console.log(data);
  })
  .catch(error => {
    console.error(error);
  });
```

➡ Axios는 두 번째 인자로 JSON 객체 전달만으로 간단히 POST 요청 가능  
➡ Fetch는 headers 설정, JSON.stringify 등 **수동 구성 필요**

---

## 📝 요약

| 항목 | Axios | Fetch |
|------|--------|--------|
| 기본 응답 파싱 | 자동(JSON) | 수동 (`.json()` 필요) |
| 요청 구성 | 간단 | 복잡 (headers, stringify 등) |
| 에러 처리 | 간결함 | 약간 복잡 |
| 업로드 처리 | FormData 처리 간편 | 상대적으로 불편 |
| Vue 생태계 연동 | 풍부한 예제 & 사례 | fetch는 vanilla에 가깝고 설정 많음 |

---

## 🎯 결론

**Axios는 코드가 더 간결하고 직관적이며, 에러 처리와 요청 설정이 fetch보다 훨씬 쉬움**.  
IMHR 프로젝트와 같은 실무 환경에서는 Axios가 유지보수성과 확장성 측면에서 훨씬 유리한 선택입니다.