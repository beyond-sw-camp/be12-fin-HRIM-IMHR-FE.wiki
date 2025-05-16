# 📊 ESG 대시보드 시각화 구조

## 1. Grafana 연동 방식
- iframe을 통해 Grafana 대시보드 삽입
- URL 파라미터로 연도(year), 회사(company_idx) 등의 필터 적용

## 2. 시각화 항목 예시
- 연도별 ESG 점수 추이
- 파트너사 ESG 점수 Top 3
- 활동 참여율 변화
- 제품 등급 분포 및 판매 추이

## 3. iframe 예시

```html
<iframe
  :src="`https://grafana-url/d-solo/uuid/dashboard?orgId=1&var-year=${year}&var-company_idx=${companyIdx}&panelId=2`"
  width="100%" height="300" frameborder="0">
</iframe>
```