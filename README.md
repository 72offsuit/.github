<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/assets/72offsuit-logo-white.svg">
    <img src="./profile/assets/72offsuit-logo.svg" alt="72offsuit" height="56">
  </picture>
</p>

<h2 align="center">AI ROI — 쿠폰, 누구에게 보내야 남을까</h2>

<p align="center">
가상 쇼핑몰과 가상 고객을 직접 만들고,<br>
떠날 것 같은 고객 중 <b>누구에게 쿠폰을 써야 이익이 남는지</b>를 예측한 뒤,<br>
채점 기준을 먼저 공개해 두고 검증한 프로젝트입니다.
</p>

<p align="center">
<sub>코디세이 AI 응용 경진대회 · 과제 「AI 기반 고객 이탈 예측 및 리텐션 ROI 최적화 시스템 구축」 · 2026년 8월 27일 ~ 12월 10일 · 팀 72offsuit(4명)</sub>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=OCNFrLh9E7c">시연 영상</a> ·
  <a href="https://72offsuit.github.io/Ecommerce_Service/">쇼핑몰 미리보기</a> ·
  <a href="https://github.com/72offsuit/AI_ROI"><code>AI_ROI</code></a> ·
  <a href="https://github.com/72offsuit/Ecommerce_Service"><code>Ecommerce_Service</code></a> ·
  <a href="https://github.com/72offsuit/Plan"><code>Plan</code></a>
</p>

> ⚠️ **이 페이지의 고객과 금액은 모두 시뮬레이션으로 만든 가상 값입니다.** 실제 쇼핑몰의 데이터가 아니고, 실제 서비스에서
> 같은 금액이 난다는 뜻도 아닙니다.

<p align="center">
  <a href="https://www.youtube.com/watch?v=OCNFrLh9E7c">
    <img src="./profile/assets/demo-video.jpg" alt="시연 영상 보기(YouTube) — 쇼핑몰의 행동 기록에서 가상 고객 생성, 일곱 가지 방법 실험, 결정 화면까지" width="860">
  </a>
</p>

<p align="center">
<sub>▲ <b>시연 영상</b>(2분 14초 · 소리 없음 · 그림을 누르면 YouTube 로 이동합니다) — 쇼핑몰에서 고객의 행동이 기록되고 → 버튼 한 번으로 가상 고객을 만들고 → 보내는 방법 일곱 가지를 같은 고객으로 실험해 → 결론이 먼저 나옵니다. 영상 속 금액은 탐색용 실행의 값이라 아래 <a href="#핵심-결과">핵심 결과</a>와 다른 실행이고, 끝의 「서비스에 붙이면」 장면은 가정입니다.</sub>
</p>

이 페이지는 프로젝트 **전체**를 소개합니다 — 무엇을 왜 만들었고, 저장소 세 개가 어떻게 맞물리고, 누가 어떻게 일했는지입니다.
기능 · 실행 방법 · 결과의 근거는 각 저장소의 README 에 있습니다.

## 한눈에

<table>
<tr><td width="140"><b>문제</b></td><td>떠날 것 같은 고객 모두에게 쿠폰을 보내면 손해입니다. 쿠폰이 없어도 살 사람, 받아도 안 살 사람이 섞여 있기 때문입니다</td></tr>
<tr><td width="140"><b>접근</b></td><td>실제 고객 데이터가 없어 가상 쇼핑몰과 가상 고객을 직접 만들었습니다. 고객을 만드는 팀과 예측하는 팀을 나눠, 예측하는 쪽이 정답을 볼 수 없게 했습니다</td></tr>
<tr><td width="140"><b>만든 것</b></td><td>저장소 세 개 — 예측 · 결정 · 실험 시스템(<a href="https://github.com/72offsuit/AI_ROI"><code>AI_ROI</code></a>) · 가상 장보기 쇼핑몰(<a href="https://github.com/72offsuit/Ecommerce_Service"><code>Ecommerce_Service</code></a>) · 기획 문서와 공통 규칙(<a href="https://github.com/72offsuit/Plan"><code>Plan</code></a>)</td></tr>
<tr><td width="140"><b>결과</b></td><td>같은 예산 상한으로 AI 전략이 기존 규칙보다 <b>+3,105만 원</b> 더 남겼습니다(가상 고객 5만 명 · 1회 실행 · 정식 판정이 아닌 <b>관찰 결과</b>). 별도로 한 과제 공식 시험에서 이탈 예측 점수(ROC-AUC)는 <b>0.871</b> 입니다 — <a href="#핵심-결과">핵심 결과</a></td></tr>
<tr><td width="140"><b>일한 방식</b></td><td>스프린트 6번 · 병합한 PR 223건 · 결정 기록 85건. AI 에이전트가 쓰고, 사람이 승인해야만 반영됩니다 — <a href="#팀과-일한-방식">팀과 일한 방식</a></td></tr>
</table>

## 프로젝트 소개

온라인 쇼핑몰은 떠날 것 같은 고객에게 쿠폰을 보내 붙잡습니다. 그런데 쿠폰은 공짜가 아닙니다. 쿠폰을 받아야 사는 고객에게는
쿠폰이 구매를 만들지만, 안 받아도 사는 고객에게는 쿠폰값만 나가고, 받아도 안 사는 고객에게는 효과가 없고, 받으면 오히려 떠나는
고객도 있습니다.

그래서 "누가 떠날까"를 맞히는 것만으로는 부족합니다. **"누구에게 써야 남는가"** 를 맞혀야 합니다.

실제 고객 데이터가 없어서 **가상 쇼핑몰을 직접 만들었습니다.** 가상 고객을 만드는 팀과 예측하는 팀을 나누고, 예측하는 팀은
구매 · 방문 기록만 보게 했습니다. 고객의 속마음(쿠폰에 얼마나 반응하는지)은 만든 팀만 압니다.

| ① 기록 | ② 예측 | ③ 결정 | ④ 실험 | ⑤ 화면 |
|:---:|:---:|:---:|:---:|:---:|
| 가상 고객이 쇼핑몰과 같은 형식으로 구매 · 방문 기록을 남깁니다 | AI 가 떠날 확률 · 쿠폰 효과 · 고객 가치를 예측합니다 | 예산 안에서 누구에게 어떤 쿠폰을 보낼지 정합니다 | 같은 고객을 일곱 세계로 복제해 전략만 바꿔 비교합니다 | 무엇을 고를지 결론부터 보여 줍니다 |

## 저장소 세 개가 맞물리는 방식

```mermaid
flowchart LR
    PL["Plan<br/>기획 문서 · 공통 규칙 · 디자인 기준"]
    EC["Ecommerce_Service<br/>가상 장보기 쇼핑몰<br/>고객의 행동을 기록으로 남깁니다"]
    AI["AI_ROI<br/>가상 고객 생성 → 예측 → 예산 결정<br/>→ 전략 비교 실험 → 결과 화면"]
    PL -->|서브모듈| EC
    PL -->|서브모듈| AI
    EC -.-|"같은 기록 형식<br/>(실시간 연결 없음)"| AI
```

<table>
<tr><th width="190">저장소</th><th>맡은 일</th><th width="200">먼저 볼 것</th></tr>
<tr><td width="190"><a href="https://github.com/72offsuit/AI_ROI"><code>AI_ROI</code></a></td><td><b>과제 본체.</b> 가상 고객 시뮬레이터 · 예측 / 최적화 AI · 전략 비교 실험 · 대시보드 · 실험실. 위 다섯 단계가 모두 이 저장소 안에서 돕니다<br><sub>Python · scikit-learn · XGBoost · LightGBM · Next.js</sub></td><td width="200"><a href="https://github.com/72offsuit/AI_ROI#결과">결과</a> · <a href="https://github.com/72offsuit/AI_ROI#데이터와-결과를-어떻게-검증했나">검증 근거</a> · <a href="https://github.com/72offsuit/AI_ROI#실행-방법">실행 방법</a>(명령 두 줄)</td></tr>
<tr><td width="190"><a href="https://github.com/72offsuit/Ecommerce_Service"><code>Ecommerce_Service</code></a></td><td><b>가상 장보기 쇼핑몰.</b> 상품 탐색 · 장바구니 · 쿠폰 · 주문 · 알림함이 실제로 동작하고, 고객의 행동을 기록으로 남깁니다. <code>AI_ROI</code> 의 가상 고객도 이 쇼핑몰과 같은 형식으로 기록을 남깁니다<br><sub>Next.js · React · TypeScript · SQLite</sub></td><td width="200"><a href="https://72offsuit.github.io/Ecommerce_Service/">미리보기</a>(설치 없이 화면만) · <a href="https://github.com/72offsuit/Ecommerce_Service#실행">실행</a></td></tr>
<tr><td width="190"><a href="https://github.com/72offsuit/Plan"><code>Plan</code></a></td><td><b>기획 문서 · 공통 규칙.</b> 요구사항 정의 · 명세, 조직 공통 작업 규칙, 쇼핑몰과 대시보드가 함께 쓰는 디자인 기준. 코드는 없고, 두 저장소에 서브모듈로 들어갑니다</td><td width="200"><a href="https://github.com/72offsuit/Plan#문서">문서 목록</a></td></tr>
</table>

- **두 서비스는 따로 실행됩니다.** `AI_ROI` 와 `Ecommerce_Service` 사이에 실시간 연결은 없고, 기록 형식과 교환 파일만 공유합니다.
- **쇼핑몰 미리보기는 화면만입니다.** 상품 둘러보기 · 장바구니까지 되고, 주문 · 쿠폰 · 알림 · 행동 기록은 서버로 띄운 쇼핑몰에서만 동작합니다.
- 세 저장소 모두 공개입니다.

## 화면

모두 **가상 쇼핑몰 · 가상 고객**의 화면입니다. ① 은 쇼핑몰(`Ecommerce_Service`), ② ~ ④ 는 `AI_ROI` 의 화면입니다.
① ~ ③ 은 탐색용 실행(가상 고객 2만 명) 때 찍은 것이고, ④ 만 아래 [핵심 결과](#핵심-결과)와 같은 최종 평가 실행입니다.
맨 위 영상(가상 고객 5만 명 세계)보다 먼저 찍은 장면이라 영상의 숫자와도 다르고, 그림 위쪽의 검은 띠는 그때 영상의 자막입니다.

<table>
<tr>
<td width="50%"><img src="./profile/assets/01-mall-events.png" alt="가상 장보기 쇼핑몰의 주문 완료 화면과, 그 주문에서 기록된 행동 목록"><br><sub><b>① 쇼핑몰</b> — 고객의 행동(둘러보기 · 담기 · 쿠폰 · 구매)이 기록으로 남습니다</sub></td>
<td width="50%"><img src="./profile/assets/03-customer-generation.png" alt="가상 고객의 365일을 만드는 화면 — 주별 기록 수 막대와 행동 종류별 건수"><br><sub><b>② 가상 고객 생성</b> — 하루씩 살게 하며 같은 형식의 기록을 쌓습니다</sub></td>
</tr>
<tr>
<td><img src="./profile/assets/05-decision.png" alt="결정 화면 — 결론 한 문장과 일곱 가지 방법의 기존 규칙 대비 이익 막대"><br><sub><b>③ 결정 화면</b> — 결론이 먼저 나오고, 일곱 가지 방법의 차이가 그 아래에 있습니다</sub></td>
<td><img src="./profile/assets/06-strategy-comparison.png" alt="전략 비교 화면 — 기존 규칙 대비 이익 차이 막대"><br><sub><b>④ 전략 비교</b> — 최종 평가 실행의 결과(정식 판정이 아닌 관찰 결과)</sub></td>
</tr>
</table>

장면별 설명과 나머지 화면: [`AI_ROI` — 결과 화면](https://github.com/72offsuit/AI_ROI#결과-화면)

## 핵심 결과

**먼저 읽어 주세요.** 모두 가상 고객의 값입니다. 전략 비교는 가상 고객 5만 명으로 만든 처음 보는 가상 세계에서 **한 번** 실행해
42일을 관찰한 값이고, 정식 판정이 아닌 **관찰 결과**입니다.

<table>
<tr><th width="140">무엇을</th><th>결과</th></tr>
<tr><td width="140"><b>전략 비교</b></td><td>모델과 채점 기준을 먼저 잠근 뒤, 같은 예산 상한으로 AI 전략(예산 최적화까지 쓴 전략 — 미리 정한 주 비교)이 기존 규칙보다 <b>+3,105만 원</b> 더 남겼습니다(95% 구간 +2,727만 ~ +3,494만 원). 마케팅비는 기존 규칙의 약 절반을 썼습니다</td></tr>
<tr><td width="140"><b>이탈 예측</b></td><td>위와 별도로 한 과제 공식 시험(1회)입니다. 개발에 쓰지 않은 가상 고객 1,611명에서 이탈 예측 점수(ROC-AUC) <b>0.871</b> — 과제 기준 0.78 이상</td></tr>
<tr><td width="140"><b>잘 안 된 것</b></td><td>대상은 규칙이 고르고 쿠폰만 AI 가 고른 전략은 기존 규칙보다 낮았습니다(−465만 원)</td></tr>
<tr><td width="140"><b>판정</b></td><td>정식 판정은 보류했습니다. 미리 정한 확인 절차 하나의 기록을 남기지 못했고, 결과가 좋았지만 관찰 결과로만 적었습니다</td></tr>
</table>

전략 일곱 가지의 표 · 정답과 대조한 사후 진단 · 실험 효과: [`AI_ROI` — 결과](https://github.com/72offsuit/AI_ROI#결과) ·
[검증 근거](https://github.com/72offsuit/AI_ROI#데이터와-결과를-어떻게-검증했나) · [한계](https://github.com/72offsuit/AI_ROI#한계)

## 팀과 일한 방식

가상 고객을 만드는 팀(시뮬레이터)과 예측하는 팀(AI 시스템)으로 나눠 일했습니다.

| | 팀 | 역할 |
|---|---|---|
| 김인성 [@Danto7632](https://github.com/Danto7632) | AI 시스템 | 리드 · AI 시스템(예측 · 전략 · 실험 설계) · 쇼핑몰 |
| 김광진 [@kwung0206](https://github.com/kwung0206) | AI 시스템 | AI 시스템 리뷰(독립 검수) · 딥러닝 비교 |
| 임성환 [@limtjdghks](https://github.com/limtjdghks) | 시뮬레이터 | 가상 고객 생성기 · 규칙 봉인 · 쇼핑몰 |
| 한민정 [@1anminJ](https://github.com/1anminJ) | 시뮬레이터 | 가상 고객 생성기(생성 데이터 분석) · 정답 대조 채점 |

가상 데이터로 한 실험이라 「그 데이터와 실험을 믿을 수 있나」가 첫 질문입니다. 그래서 일하는 방식부터 정했습니다.

<table>
<tr><th width="150">장치</th><th>내용</th></tr>
<tr><td width="150"><b>두 팀 사이의 벽</b></td><td>가상 고객을 만드는 팀(정답을 안다)과 예측하는 팀(구매 기록만 본다)을 나눴습니다. 코드가 상대 팀 영역을 읽는지는 자동 시험이 PR 마다 검사합니다</td></tr>
<tr><td width="150"><b>평행 세계 비교</b></td><td>같은 날 · 같은 고객 · 같은 예산 상한에서 전략만 바꿉니다. 차이는 전략에서만 나옵니다</td></tr>
<tr><td width="150"><b>네 번의 봉인</b></td><td>① 가상 세계의 규칙 → ② 비교 기준(기존 규칙 · 예산 상한) → ③ 모델과 채점 기준 → ④ 처음 보는 세계에서 1회 평가. 결과를 본 뒤에는 기준을 바꾸지 않습니다</td></tr>
<tr><td width="150"><b>결정 기록</b></td><td>무엇을 왜 그렇게 정했는지 기록으로 남깁니다(85건). 근거가 없으면 결과 전에 가설과 평가 규칙을 먼저 적습니다</td></tr>
<tr><td width="150"><b>사람의 승인</b></td><td>개발에는 AI 에이전트를 함께 썼습니다. 에이전트가 코드와 문서를 쓰고, <b>사람이 승인해야만</b> 반영되며, 다른 AI 가 독립으로 검수합니다</td></tr>
</table>

스프린트 6번, 병합한 PR 223건(세 저장소 합 · 2026-12-10 기준)으로 진행했습니다.

## 한계와 다음 단계

- **가상 고객의 결과입니다.** 실제 쇼핑몰에서 같은 금액이 난다는 뜻이 아닙니다.
- **새 가상 세계는 한 번만 실행했습니다.** 세계가 달라질 때 결과가 얼마나 흔들리는지는 재지 못했습니다.
- **지금 만든 것은 「누구에게 무엇을 보내면 남는가」를 정하는 데까지입니다.** 정한 목록을 쇼핑몰의 쿠폰 지급 · 알림 발송으로
  넘기는 연결은 아직 만들지 않았습니다. 쇼핑몰의 알림함과 재구매 알림은 따로 동작합니다.
- **실제 서비스에 붙이려면** 정답을 알 수 없으므로, 소규모 무작위 캠페인으로 효과를 확인하는 절차가 그 자리를 대신해야 합니다.
