<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/72offsuit-logo-white.svg">
    <img src="./assets/72offsuit-logo.svg" alt="72offsuit" height="56">
  </picture>
</p>

<h3 align="center">AI 기반 고객 이탈 예측 · 리텐션 ROI 최적화</h3>

<p align="center">
반복구매형 온라인 장보기 커머스에서<br>
<b>누가 떠날지</b>, 그리고 <b>누구에게 무엇을 줘야 이익이 남는지</b>를 데이터로 정합니다.
</p>

---

## 무엇을 만드나요

- **장보기 커머스 서비스** — 상품 탐색 · 장바구니 · 쿠폰 · 주문 · 재구매 알림까지 실제로 동작하는 서비스
- **가상 고객 시뮬레이터** — 그 서비스와 같은 구조로 고객의 구매 · 이탈 · 마케팅 반응을 만들어 냅니다
- **예측 · 최적화 AI** — 행동 기록만 보고 이탈을 예측하고(Churn), 처치 효과를 추정하고(Uplift), 고객 가치를 예측해(CLV) 리텐션 전략과 예산을 고릅니다
- **대시보드** — 측정 결과와 모델 · 전략 · 실험 결과를 근거와 함께 보여줍니다

```mermaid
flowchart LR
  E["장보기 커머스<br/>Ecommerce_Service"] -- 실측 이벤트 --> M["측정 계층"]
  S["가상 고객 시뮬레이터<br/>(출제자)"] -- 생성 이벤트 --> M
  M --> A["예측 · 최적화 AI<br/>(수험생)"]
  A --> D["대시보드"]
  S -. 숨겨진 정답 .-> G["사후 채점"]
  A -. 예측 .-> G
```

## 설계 원칙 — 출제자와 수험생

- 가상 고객을 **만드는 쪽(출제자)** 과 **맞히는 쪽(수험생)** 을 두 팀으로 나누고, 서로의 코드 · 정답 · 결과를 보지 못하게 격리합니다.
- 가장 위험한 누수는 AI 성능을 본 뒤 시뮬레이터를 고치는 것입니다. 그래서 시뮬레이터 기준은 결과를 보기 전에 **봉인(GATE)** 합니다.
- 값이 없으면 0으로 채우지 않고 **"계산 불가"** 로 표시합니다. 측정하지 않은 것을 통과로 적지 않습니다.

## 저장소

| 저장소 | 내용 | 스택 |
|---|---|---|
| `Ecommerce_Service` | 장보기 커머스 서비스 | Next.js · SQLite |
| `AI_ROI` | 시뮬레이터 · 측정 계층 · 예측/최적화 AI · 대시보드 | Python · Next.js |
| `Plan` | 기획 문서(PRD · SRS) · 공통 git 규약 | Markdown |

> 저장소는 모두 비공개이며 팀원만 접근할 수 있습니다.

## 팀

| 팀 | 맡은 일 | 멤버 |
|---|---|---|
| 시뮬레이터 (출제자) | 가상 고객 · 행동 규칙 · 처치 반응 · 정답 기반 채점 | [@limtjdghks](https://github.com/limtjdghks) · [@1anminJ](https://github.com/1anminJ) |
| 시스템 (수험생) | Feature · Churn · Uplift · CLV · 전략 최적화 · 대시보드 | [@Danto7632](https://github.com/Danto7632) · [@kwung0206](https://github.com/kwung0206) |
