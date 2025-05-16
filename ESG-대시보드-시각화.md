# 📊 ESG 대시보드 시각화 구조

## 🌏 ESG 시각화: Grafana 연동 방식 및 설정

IMHR 프로젝트에서는 기업별 ESG 점수 및 활동 데이터를 시각화하기 위해 **Grafana**를 도입했습니다. 프론트엔드에서는 `iframe`을 통해 Grafana 패널을 삽입하고, 동적 필터링을 위해 URL 파라미터를 활용합니다.

---

## 1. 🧮 Grafana 연동 방식

### 🌧️ 기본 구성
- Vue 페이지 내 `iframe` 태그를 사용하여 Grafana 패널을 임베딩
- `d-solo` 모드를 활용하여 개별 패널만 출력 가능
- `var-year`, `var-company_idx` 등 필터 파라미터를 URL에 동적으로 삽입

```vue
<iframe
  :src="`https://your-grafana.com/d-solo/uuid/dashboard?orgId=1&var-year=${year}&var-company_idx=${companyIdx}&panelId=2`"
  width="100%"
  height="300"
  frameborder="0"
  class="rounded border"
/>
```

---

## 2. 🔧 Grafana 설정 (ini 파일 기준)

Grafana의 설정 파일 (`grafana.ini`)을 수정하여 외부 임베딩과 인증 정책을 완화해야 합니다. 기본적으로 HTTPS 환경에서 iframe 삽입은 보안 정책에 의해 차단될 수 있기 때문에 아래 설정이 필요합니다.

### 🌧️ 필수 설정 항목

```ini
[auth.anonymous]
enabled = true         ; 익명 사용자 접근 허용 (readonly로 제한)
org_role = Viewer      ; 기본 권한 설정

[security]
allow_embedding = true ; iframe 임베딩 허용
cookie_secure = false  ; 개발환경에서 HTTP로 접근할 경우 false

[server]
protocol = http
http_port = 3000
domain = your-grafana.com
```

> 🌧️ *주의*: 운영 환경에서는 `auth.anonymous` 사용 대신 JWT 연동 또는 OAuth 인증으로 대체할 것을 권장합니다.

---

## 3. 🎯 iframe 필터 파라미터 예시

| 파라미터명 | 설명 |
|------------|------|
| `var-year` | 연도별 필터 (e.g. 2025) |
| `var-company_idx` | 회사 고유 ID |
| `from`, `to` | 시작/종료 시간 (timestamp 또는 now-30d 형식) |
| `panelId` | 표시할 개별 패널 번호 |
| `orgId` | 조직 ID (기본 1) |

---

## 4. 📌 예시 URL 구성

```
https://your-grafana.com/d-solo/uuid/dashboard
?orgId=1
&var-year=2025
&var-company_idx=10
&from=now-1y
&to=now
&panelId=3
```

---

## 🔒 보안 고려사항

- 외부 공개 시 anonymous 사용은 **readonly 뷰어 권한**만 허용하도록 제한
- 운영 환경에서는 OAuth2, LDAP, JWT 등의 인증 시스템 연동 검토
- iframe 삽입 도메인을 CORS 및 CSP 헤더에서 허용해야 함

---

## 👉 결론

Grafana는 ESG 시각화에 최적화된 도구로, Vue 프로젝트에서 iframe 방식으로 유연하게 연동할 수 있습니다.  
`grafana.ini` 설정을 적절히 조정하면 **권한 있는 사용자에게만 안전하게 데이터 시각화를 제공**할 수 있습니다.

## 2.👀 시각화 항목 예시
- 연도별 ESG 점수 추이
- 파트너사 ESG 점수 Top 3
- 활동 참여율 변화
- 제품 등급 분포 및 판매 추이

## 3.🧩 iframe 예시

```html
<iframe
  :src="`https://grafana-url/d-solo/uuid/dashboard?orgId=1&var-year=${year}&var-company_idx=${companyIdx}&panelId=2`"
  width="100%" height="300" frameborder="0">
</iframe>
```