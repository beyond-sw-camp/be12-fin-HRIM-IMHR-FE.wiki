##  1. Pinia 사용 이유

### 📌 왜 Pinia를 선택했는가?

- Vue 3에 공식적으로 통합된 최신 상태 관리 라이브러리
- Composition API와의 자연스러운 통합
- 코드 양이 간결하며 선언이 직관적
- 도메인 단위로 상태를 분리할 수 있어 유지보수에 용이

###  특징 요약

- 보일러플레이트 코드가 적고, TypeScript 자동 추론 지원
- 여러 컴포넌트 간 전역 상태 공유가 쉬움
- actions, state, getters를 하나의 `defineStore`에서 모두 정의 가능
- SSR, DevTools, HMR(Hot Module Replacement) 완벽 지원

###  적용 예시

```js
export const useProductStore = defineStore('product', {
  state: () => ({
    productList: [] // 전체 제품 리스트
  }),
  actions: {
    //  제품 등록
    async regist(formData) {
      try {
        const res = await axios.post('/api/product/regist', formData, {
          headers: { 'Content-Type': 'multipart/form-data' },
          withCredentials: true
        })
        return res.data
      } catch (err) {
        console.error('제품 등록 실패', err)
        throw err
      }
    },
```
##  결론

- `Pinia`는 상태 관리를 간결하고 유연하게 구성할 수 있어, **Vue 3 프로젝트에서 표준적인 선택지**입니다.
- `Axios`는 Vue 생태계에 적합한 API 통신 도구로, **유지보수성과 확장성** 모두를 만족시킵니다.