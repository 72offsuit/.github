<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/72offsuit-logo-white.svg">
    <img src="./assets/72offsuit-logo.svg" alt="72offsuit" height="56">
  </picture>
</p>

<h2 align="center">AI ROI — 쿠폰, 누구에게 보내야 남을까</h2>

<p align="center">
가상 쇼핑몰과 가상 고객을 직접 만들고,<br>
떠날 것 같은 고객 중 <b>누구에게 쿠폰을 써야 이익이 남는지</b>를 예측한 뒤,<br>
채점 기준을 먼저 공개해 두고 검증한 프로젝트입니다.
</p>

<p align="center">
<sub>코디세이 AI 응용 경진대회 · 과제 「AI 기반 고객 이탈 예측 및 리텐션 ROI 최적화 시스템 구축」 · 2026년 9월 ~ 12월 · 팀 72offsuit(4명)</sub>
</p>

> ⚠️ **이 페이지의 고객과 금액은 모두 시뮬레이션으로 만든 가상 값입니다.** 실제 쇼핑몰의 데이터가 아니고, 실제 서비스에서
> 같은 금액이 난다는 뜻도 아닙니다.

<p align="center">
  <img src="./assets/demo-flow.gif" alt="시연 장면 — 쇼핑몰에서 행동이 기록되고, 버튼 한 번으로 가상 고객을 만들어 보내는 방법 일곱 가지를 실험한 뒤 결론이 나오는 화면" width="860">
</p>

<p align="center">
<sub>▲ 쇼핑몰에서 고객의 행동이 기록되고 → 버튼 한 번으로 가상 고객을 만들고 → 보내는 방법 일곱 가지를 같은 고객으로 실험해 → 결론이 먼저 나옵니다(13초 · 빨리 감기 · 탐색용 실행 화면).</sub>
</p>

## 한눈에

<table>
<tr><td width="140"><b>문제</b></td><td>떠날 것 같은 고객 모두에게 쿠폰을 보내면 손해입니다. 쿠폰이 없어도 살 사람, 받아도 안 살 사람이 섞여 있기 때문입니다</td></tr>
<tr><td width="140"><b>만든 것</b></td><td>가상 장보기 쇼핑몰 · 가상 고객을 만드는 시뮬레이터 · 떠날 확률 / 쿠폰 효과 / 고객 가치 예측 · 예산 안에서 대상 선정 · 결과 화면</td></tr>
<tr><td width="140"><b>전략 비교</b></td><td>모델과 채점 기준을 먼저 잠그고, 처음 보는 가상 세계(가상 고객 5만 명)에서 한 번 실행했습니다. 같은 예산 상한으로 AI 전략이 기존 규칙보다 <b>+3,105만 원</b> 더 남겼습니다(95% 구간 +2,727만 ~ +3,494만 원). 정식 판정은 보류했고 <b>관찰 결과</b>로 기록했습니다</td></tr>
<tr><td width="140"><b>이탈 예측</b></td><td>위와 별도로 한 과제 공식 시험(1회)입니다. 개발에 쓰지 않은 가상 고객 1,611명에서 이탈 예측 점수(ROC-AUC) <b>0.871</b> — 과제 기준 0.78 이상</td></tr>
<tr><td width="140"><b>바로 돌려 보기</b></td><td><a href="https://github.com/72offsuit/AI_ROI"><code>AI_ROI</code></a> 저장소에서 명령 두 줄 — <a href="#실행-방법">실행 방법</a></td></tr>
<tr><td width="140"><b>쇼핑몰 미리보기</b></td><td><a href="https://72offsuit.github.io/Ecommerce_Service/">72offsuit.github.io/Ecommerce_Service</a> — 설치 없이 쇼핑몰 화면만 볼 수 있습니다(상품 둘러보기 · 장바구니). 주문 · 쿠폰 · 알림 · 행동 기록은 서버로 띄운 쇼핑몰에서만 동작합니다</td></tr>
</table>

## 프로젝트 소개

온라인 쇼핑몰은 떠날 것 같은 고객에게 쿠폰을 보내 붙잡습니다. 그런데 쿠폰은 공짜가 아닙니다.

| 고객 | 쿠폰을 보내면 | 해야 할 일 |
|---|---|---|
| 쿠폰을 받아야 사는 고객 | 쿠폰이 구매를 만듭니다 | **보낸다** |
| 안 받아도 사는 고객 | 쿠폰값만 나갑니다 | 보내지 않는다 |
| 받아도 안 사는 고객 | 효과가 없습니다 | 보내지 않는다 |
| 받으면 오히려 떠나는 고객 | 역효과가 납니다 | 절대 보내지 않는다 |

그래서 "누가 떠날까"를 맞히는 것만으로는 부족합니다. **"누구에게 써야 남는가"** 를 맞혀야 합니다.

실제 고객 데이터가 없어서 **가상 쇼핑몰을 직접 만들었습니다.** 가상 고객을 만드는 팀과 예측하는 팀을 나누고, 예측하는 팀은
구매 · 방문 기록만 보게 했습니다. 고객의 속마음(쿠폰에 얼마나 반응하는지)은 만든 팀만 압니다.

| ① 기록 | ② 예측 | ③ 결정 | ④ 실험 | ⑤ 화면 |
|:---:|:---:|:---:|:---:|:---:|
| 가상 고객이 쇼핑몰과 같은 형식으로 구매 · 방문 기록을 남깁니다 | AI 가 떠날 확률 · 쿠폰 효과 · 고객 가치를 예측합니다 | 예산 안에서 누구에게 어떤 쿠폰을 보낼지 정합니다 | 같은 고객을 일곱 세계로 복제해 전략만 바꿔 비교합니다 | 무엇을 고를지 결론부터 보여 줍니다 |

## 주요 기능

<table>
<tr><th width="210">기능</th><th>하는 일</th></tr>
<tr><td width="210"><b>가상 장보기 쇼핑몰</b></td><td>상품 탐색 · 장바구니 · 쿠폰 · 주문 · 알림함이 실제로 동작하고, 고객의 행동을 기록으로 남깁니다(모바일 화면 포함)</td></tr>
<tr><td width="210"><b>가상 고객 시뮬레이터</b></td><td>성격이 다른 가상 고객 5만 명의 13개월 쇼핑 기록과 쿠폰 반응을, 쇼핑몰과 같은 형식으로 만듭니다</td></tr>
<tr><td width="210"><b>떠날 고객 예측</b></td><td>고객마다 떠날 확률을 계산합니다. 후보 6종을 시간 순서 검증으로 비교해 고릅니다</td></tr>
<tr><td width="210"><b>쿠폰 효과 예측(Uplift)</b></td><td>쿠폰을 받았을 때와 안 받았을 때의 차이를 예측해 고객을 네 종류로 나눕니다</td></tr>
<tr><td width="210"><b>고객 가치 예측(CLV)</b></td><td>앞으로의 구매 금액을 예측합니다</td></tr>
<tr><td width="210"><b>예산 최적화</b></td><td>예상 순이익이 0 보다 큰 고객만 남기고, 예산 상한 안에서 효율이 높은 순서로 대상과 쿠폰 종류를 정합니다</td></tr>
<tr><td width="210"><b>전략 비교 실험</b></td><td>같은 고객을 한 시점에서 일곱 세계로 복제해, 쿠폰 전략만 바꿔 비교합니다</td></tr>
<tr><td width="210"><b>대시보드 · 실험실</b></td><td>이탈 예측 · 고객 분류 · 실험 · 전략별 결과를 보여 줍니다. 실험실에서는 버튼 한 번으로 고객 생성부터 전략 실험까지 돌리고, 무엇을 고를지 결론부터 보여 줍니다</td></tr>
</table>

## 결과 화면

모두 **가상 쇼핑몰 · 가상 고객**의 화면입니다. ① ~ ③ 은 탐색용 실행(가상 고객 2만 명)이고, ④ 만 아래 [결과](#결과) 표와 같은
최종 평가 실행입니다. 그림 위쪽의 검은 띠는 시연 영상의 자막입니다.

발표에 쓴 시연 영상(2분 14초)은 같은 화면에서 **가상 고객 5만 명** 세계를 새로 만들어 한 번 돌린 탐색용 실행입니다. 그래서 영상의
숫자(첫 결정 — 15,172명에게 보낼 때 기존 규칙보다 +5,895만 원)는 여기 그림과도, 아래 [결과](#결과) 표와도 다릅니다. 결과 표는
따로 잠가 둔 다른 세계에서 한 번 실행한 최종 평가입니다.

<table>
<tr>
<td width="50%"><img src="./assets/01-mall-events.png" alt="가상 장보기 쇼핑몰의 주문 완료 화면과, 그 주문에서 기록된 행동 목록"><br><sub><b>① 쇼핑몰</b> — 고객의 행동(둘러보기 · 담기 · 쿠폰 · 구매)이 기록으로 남습니다</sub></td>
<td width="50%"><img src="./assets/03-customer-generation.png" alt="가상 고객의 365일을 만드는 화면 — 주별 기록 수 막대와 행동 종류별 건수"><br><sub><b>② 가상 고객 생성</b> — 하루씩 살게 하며 같은 형식의 기록을 쌓습니다</sub></td>
</tr>
<tr>
<td><img src="./assets/05-decision.png" alt="결정 화면 — 결론 한 문장과 일곱 가지 방법의 기존 규칙 대비 이익 막대"><br><sub><b>③ 결정 화면</b> — 결론이 먼저 나오고, 일곱 가지 방법의 차이가 그 아래에 있습니다</sub></td>
<td><img src="./assets/06-strategy-comparison.png" alt="전략 비교 화면 — 기존 규칙 대비 이익 차이 막대"><br><sub><b>④ 전략 비교</b> — 최종 평가 실행의 결과(정식 판정이 아닌 관찰 결과)</sub></td>
</tr>
</table>

장면별 설명과 나머지 화면: [`AI_ROI` — 결과 화면](https://github.com/72offsuit/AI_ROI#결과-화면)

## 결과

**먼저 읽어 주세요.** 아래는 가상 고객 5만 명으로 만든 처음 보는 가상 세계에서 **한 번** 실행해 42일을 관찰한 값입니다.
정식 판정이 아닌 **관찰 결과**입니다.

<table>
<tr><th>전략</th><th width="100" align="right">쿠폰 대상</th><th width="100" align="right">마케팅비</th><th width="175" align="right">기존 규칙 대비 이익</th><th width="140" align="right">떠난 고객 비율</th></tr>
<tr><td>아무것도 하지 않음</td><td width="100" align="right">0명</td><td width="100" align="right">0원</td><td width="175" align="right">−1,324만 원</td><td width="140" align="right">57.6%</td></tr>
<tr><td><b>기존 규칙</b> — 마지막 구매 후 28~90일 · 2회 이상 구매 고객에게 같은 쿠폰</td><td width="100" align="right">7,905명</td><td width="100" align="right">321만 원</td><td width="175" align="right">기준</td><td width="140" align="right">56.6%</td></tr>
<tr><td>AI ① 떠날 고객 예측</td><td width="100" align="right">7,905명</td><td width="100" align="right">148만 원</td><td width="175" align="right">+1,546만 원</td><td width="140" align="right">52.8%</td></tr>
<tr><td>AI ② + 쿠폰 효과 예측</td><td width="100" align="right">16,264명</td><td width="100" align="right">297만 원</td><td width="175" align="right">+3,847만 원</td><td width="140" align="right">50.2%</td></tr>
<tr><td>AI ③ + 고객 가치</td><td width="100" align="right">15,266명</td><td width="100" align="right">168만 원</td><td width="175" align="right">+3,136만 원</td><td width="140" align="right">51.2%</td></tr>
<tr><td><b>AI ④ + 예산 최적화</b> — 미리 정한 주 비교</td><td width="100" align="right">15,266명</td><td width="100" align="right">167만 원</td><td width="175" align="right"><b>+3,105만 원</b></td><td width="140" align="right">51.2%</td></tr>
<tr><td>규칙이 고른 고객 + AI 가 고른 쿠폰</td><td width="100" align="right">7,905명</td><td width="100" align="right">173만 원</td><td width="175" align="right">−465만 원</td><td width="140" align="right">56.8%</td></tr>
</table>

- **AI ④ 는 마케팅비를 기존 규칙의 약 절반만 쓰고** 더 남겼습니다. 차이의 95% 구간(+2,727만 ~ +3,494만 원)은 전부 0 보다 큽니다.
- **AI ② 의 숫자가 더 크지만**, 결과를 보기 전에 AI ④ 를 주 비교로 정했고 결과를 보고 바꾸지 않았습니다.
- **잘 안 된 것도 있습니다.** 대상은 규칙이 고르고 쿠폰만 AI 가 고른 전략은 기존 규칙보다 낮았습니다.
- **정식 판정은 보류했습니다.** 미리 정한 확인 절차 하나의 기록을 남기지 못했고, 결과가 좋았지만 관찰 결과로만 적었습니다.

정답과 대조한 사후 진단 · 실험 효과 · 한계 전체: [`AI_ROI` — 결과](https://github.com/72offsuit/AI_ROI#결과) · [한계](https://github.com/72offsuit/AI_ROI#한계)

## 결과를 어떻게 믿을 수 있게 했나

가상 데이터로 한 실험이라 「그 데이터와 실험을 믿을 수 있나」가 첫 질문입니다.

<table>
<tr><th width="150">장치</th><th>내용</th></tr>
<tr><td width="150"><b>두 팀 사이의 벽</b></td><td>가상 고객을 만드는 팀(정답을 안다)과 예측하는 팀(구매 기록만 본다)을 나눴습니다. 코드가 상대 팀 영역을 읽는지는 자동 시험이 PR 마다 검사합니다</td></tr>
<tr><td width="150"><b>평행 세계 비교</b></td><td>같은 날 · 같은 고객 · 같은 예산 상한에서 전략만 바꿉니다. 차이는 전략에서만 나옵니다</td></tr>
<tr><td width="150"><b>네 번의 봉인</b></td><td>① 가상 세계의 규칙 → ② 비교 기준(기존 규칙 · 예산 상한) → ③ 모델과 채점 기준 → ④ 처음 보는 세계에서 1회 평가. 결과를 본 뒤에는 기준을 바꾸지 않습니다</td></tr>
<tr><td width="150"><b>결정 기록</b></td><td>무엇을 왜 그렇게 정했는지 기록으로 남깁니다(82건). 근거가 없으면 결과 전에 가설과 평가 규칙을 먼저 적습니다</td></tr>
</table>

<table>
<tr><th width="170">질문</th><th>확인한 것(최종 평가 실행 기준)</th></tr>
<tr><td width="170"><b>그럴듯한가</b></td><td>공개된 실제 쇼핑 데이터와 지표 12개를 비교 — 12개 모두 기준 충족(공개판)</td></tr>
<tr><td width="170"><b>깨지지 않았나</b></td><td>원본 기록 28,226,999행 · 파일 453개를 지문으로 대조하며 읽음 — 거부 0건</td></tr>
<tr><td width="170"><b>실험이 공정했나</b></td><td>무작위 배정이 설계 비율대로인지, 무리 사이 고객 특성이 고른지(24개 점검 모두 통과)</td></tr>
<tr><td width="170"><b>정답이 새지 않았나</b></td><td>평가 묶음의 지문을 결과보다 먼저 공개하고, 결과를 연 뒤 대조</td></tr>
</table>

기준 · 근거 문서 전체: [`AI_ROI` — 검증 근거](https://github.com/72offsuit/AI_ROI#데이터와-결과를-어떻게-검증했나)

## 실행 방법

Docker 가 있으면 명령 두 줄입니다.

```bash
git clone https://github.com/72offsuit/AI_ROI.git && cd AI_ROI
docker compose up --build     # 끝나면 http://localhost:3001/sprint
```

가상 고객 2,000명으로 고객 생성부터 전략 일곱 가지 비교까지 돌고, 빌드 뒤 5~6분쯤 걸립니다. 이 화면의 숫자는 그 작은 실행의
것이라 위 [결과](#결과) 표와 다릅니다. Docker 없이 실행하는 법 · 실험실을 켜는 법은
[`AI_ROI` — 실행 방법](https://github.com/72offsuit/AI_ROI#실행-방법)에 있습니다.

## 사용 기술

<table>
<tr><th width="170">영역</th><th>기술</th></tr>
<tr><td width="170">예측 · 최적화</td><td>Python 3.12 · scikit-learn · XGBoost · LightGBM · SHAP · pandas · NumPy · PyArrow</td></tr>
<tr><td width="170">통계</td><td>SciPy · 고객 단위 부트스트랩 구간 · 무작위 배정 실험의 균형 점검</td></tr>
<tr><td width="170">대시보드 · 실험실</td><td>Next.js 16 · React 19 · TypeScript · Tailwind CSS</td></tr>
<tr><td width="170">쇼핑몰</td><td>Next.js 16 · React 19 · TypeScript · SQLite</td></tr>
<tr><td width="170">실행 · 품질</td><td>Docker Compose · unittest · Vitest · Playwright · GitHub Actions(<code>AI_ROI</code> — PR 마다 자동 검사 4종)</td></tr>
</table>

## 저장소

<table>
<tr><th width="190">저장소</th><th>어떤 저장소인가</th><th width="80">공개</th></tr>
<tr><td width="190"><a href="https://github.com/72offsuit/AI_ROI"><code>AI_ROI</code></a></td><td>과제 본체 — 가상 고객 시뮬레이터 · 예측 / 최적화 AI · 전략 비교 실험 · 대시보드 · 실험실</td><td width="80">공개</td></tr>
<tr><td width="190"><a href="https://github.com/72offsuit/Ecommerce_Service"><code>Ecommerce_Service</code></a></td><td>가상 장보기 쇼핑몰 — 고객의 행동이 기록으로 남는 곳. <code>AI_ROI</code> 와는 기록 형식만 공유합니다(실시간 연결 없음). 화면만 보는 <a href="https://72offsuit.github.io/Ecommerce_Service/">미리보기</a>가 있습니다</td><td width="80">공개</td></tr>
<tr><td width="190"><a href="https://github.com/72offsuit/Plan"><code>Plan</code></a></td><td>기획 문서(요구사항 정의 · 명세) · 공통 작업 규칙 · 두 화면이 함께 쓰는 디자인 기준</td><td width="80">공개</td></tr>
</table>

## 팀원별 역할

가상 고객을 만드는 팀(시뮬레이터)과 예측하는 팀(AI 시스템)으로 나눠 일했습니다.

| | 팀 | 역할 |
|---|---|---|
| 김인성 [@Danto7632](https://github.com/Danto7632) | AI 시스템 | 리드 · AI 시스템(예측 · 전략 · 실험 설계) · 쇼핑몰 |
| 김광진 [@kwung0206](https://github.com/kwung0206) | AI 시스템 | AI 시스템 리뷰(독립 검수) · 딥러닝 비교 |
| 임성환 [@limtjdghks](https://github.com/limtjdghks) | 시뮬레이터 | 가상 고객 생성기 · 규칙 봉인 · 쇼핑몰 |
| 한민정 [@1anminJ](https://github.com/1anminJ) | 시뮬레이터 | 가상 고객 생성기(생성 데이터 분석) · 정답 대조 채점 |

**일한 방식** — 스프린트 6번, 병합한 PR 220건(세 저장소 합 · 2026-12-10 기준), 결정 기록 82건. 개발에는 AI 에이전트를 함께
썼습니다. 에이전트가 코드와 문서를 쓰고, **사람이 승인해야만** 반영되며, 다른 AI 가 독립으로 검수합니다.

## 한계와 다음 단계

- **가상 고객의 결과입니다.** 실제 쇼핑몰에서 같은 금액이 난다는 뜻이 아닙니다.
- **새 가상 세계는 한 번만 실행했습니다.** 세계가 달라질 때 결과가 얼마나 흔들리는지는 재지 못했습니다.
- **지금 만든 것은 「누구에게 무엇을 보내면 남는가」를 정하는 데까지입니다.** 정한 목록을 쇼핑몰의 쿠폰 지급 · 알림 발송으로
  넘기는 연결은 아직 만들지 않았습니다. 쇼핑몰의 알림함과 재구매 알림은 따로 동작합니다.
- **실제 서비스에 붙이려면** 정답을 알 수 없으므로, 소규모 무작위 캠페인으로 효과를 확인하는 절차가 그 자리를 대신해야 합니다.
