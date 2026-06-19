# 최대 엔트로피 원리 — 통계역학은 추론이다

## 🎯 핵심 질문

**정준분포 $p_i \propto e^{-\beta E_i}$ 는 왜 그 형태인가? 미시 동역학을 쓰지 않고도 유도할 수 있는가?**

표준 통계역학 교과서는 에르고딕 가설, 동역학적 이완, 리우빌 정리를 거쳐 정준분포를 도출한다. 하지만 E. T. Jaynes (1957) 는 전혀 다른 길을 제시했다:

> "아는 것만 제약으로 걸고, 나머지는 **가장 편향 없는** 분포를 고르라."

"가장 편향 없다"를 수학으로 표현하면 "섀넌 엔트로피를 최대화하라"이다. 이 단 두 줄에서 정준분포가 나온다 — 라그랑주 승수법으로, 에너지 평균 $\langle E\rangle = U$ 라는 제약 하나만으로.

이것은 통계역학을 **추론의 문제**로 재해석한다: 분배함수 $Z$, 역온도 $\beta$, 자유 에너지 $F$ — 모두 "에너지 평균을 알 때 가장 정직한 분포를 구하는" 베이즈 추론의 결과다.

---

## 🌍 어디서 나타나나

**통계물리학.** 정준분포 $p_i = e^{-\beta E_i}/Z$, 대정준분포 $p_{Ni} \propto e^{-\beta(E_i - \mu N_i)}$ — 모두 최대 엔트로피 원리(MaxEnt)의 결과다. 제약을 바꾸면 다른 앙상블이 나온다.

**통계학과 기계학습.** 로지스틱 회귀, 최대 엔트로피 마르코프 모형(MEMM), 에너지 기반 모형(EBM) — 모두 MaxEnt 의 응용이다. 주어진 피처 기댓값을 만족하는 최대 엔트로피 분포가 소프트맥스(softmax) 형태로 나온다.

**자연어 처리.** 품사 태깅, 문장 분류 — 피처 제약을 걸고 MaxEnt 분류기를 훈련한다.

**이미지 복원.** 측정값의 제약 하에 픽셀 분포의 엔트로피를 최대화해 인공물 없는 이미지를 복원한다.

**블랙홀 열역학 (→ Ch5-05, L4).** Hawking 복사의 온도 $T_H = \hbar c^3 / 8\pi G M k_B$ 는 질량을 에너지 제약으로 갖는 MaxEnt 분포에서 나타난다.

---

## 🔍 직관의 함정

**함정 1: "최대 엔트로피 = 균등분포"**

제약이 없을 때만 그렇다. 에너지 평균 $\langle E \rangle = U$ 를 제약으로 걸면 정준분포, 에너지·입자 수 평균을 걸면 대정준 분포, 에너지의 분산도 제약하면 다른 분포가 나온다. MaxEnt 는 "아는 것만 써라"이지 "아무것도 쓰지 마라"가 아니다.

**함정 2: "MaxEnt 는 새로운 가정이다"**

MaxEnt 는 가정을 **추가하지 않는** 원리다. 주어진 제약 외에 추가 정보를 넣지 않는 것이 바로 편향 없음의 정의다. 추가 가정 없이 제약에 일관된 가장 일반적인 분포를 구하면 그게 MaxEnt 분포다. 편향된 분포를 고르는 것이 오히려 근거 없는 추가 가정이다.

**함정 3: "라그랑주 승수 $\beta$ 는 수학적 도구다"**

$\beta$ 는 에너지 제약을 제어하는 라그랑주 승수이고, $\beta = 1/k_BT$ 임이 열역학과의 일치에서 나온다. $\beta$ 가 온도의 역수라는 사실은 MaxEnt 추론의 결론이지 가정이 아니다 — 에너지 제약과 열역학 제2법칙이 동치임을 보여준다.

**함정 4: "통계역학 = 추론"은 철학적 주장이다"**

아니다. 예측 가능한 차이가 있다. Jaynes 의 접근은 (i) 모든 앙상블을 동일한 틀에서 유도하고, (ii) 비평형 추론(불충분한 데이터에서 분포 추정)에 직접 적용되며, (iii) 란다우어 원리처럼 정보와 에너지의 등가를 실험적으로 검증 가능한 예측으로 만든다.

---

## ⚙️ 제1원리 유도

### 유도 1: 라그랑주 승수법으로 정준분포 도출

**문제 설정.** 에너지 준위 $\{E_i\}$ 를 가진 계에 대해 확률 분포 $\{p_i\}$ 를 결정한다. 아는 것:
- (C0) 정규화: $\sum_i p_i = 1$
- (C1) 에너지 평균: $\sum_i p_i E_i = U$

"아는 것만 쓴다" 원리: **섀넌 엔트로피를 최대화하는 분포**를 구한다.

$$\text{최대화:} \quad H = -\sum_i p_i \ln p_i$$
$$\text{제약:} \quad \sum_i p_i = 1, \quad \sum_i p_i E_i = U$$

**라그랑주 함수:**
$$\mathcal{L}[\{p_i\}, \lambda_0, \beta] = -\sum_i p_i \ln p_i - \lambda_0\left(\sum_i p_i - 1\right) - \beta\left(\sum_i p_i E_i - U\right)$$

**정류 조건** ($\partial\mathcal{L}/\partial p_j = 0$):
$$-\ln p_j - 1 - \lambda_0 - \beta E_j = 0$$
$$\ln p_j = -1 - \lambda_0 - \beta E_j$$
$$p_j = e^{-1-\lambda_0} \cdot e^{-\beta E_j}$$

**정규화에서 $\lambda_0$ 제거:**
$$\sum_j p_j = e^{-1-\lambda_0} \sum_j e^{-\beta E_j} = 1 \implies e^{-1-\lambda_0} = \frac{1}{\sum_j e^{-\beta E_j}} \equiv \frac{1}{Z(\beta)}$$

여기서 **분배함수**:
$$Z(\beta) = \sum_j e^{-\beta E_j}$$

따라서:
$$\boxed{p_j = \frac{e^{-\beta E_j}}{Z(\beta)}} \qquad \text{(정준분포)} \quad \square$$

---

### 유도 2: 라그랑주 승수 $\beta$ 가 역온도 $1/k_BT$ 임을 증명

**목표:** 제약 $U$ 를 변화시킬 때 최대화된 엔트로피 $S^* = k_B H^*$ 가 어떻게 반응하는지 계산해 $\beta = 1/k_BT$ 를 도출한다.

최대화된 엔트로피 ($p_i = e^{-\beta E_i}/Z$ 대입):
$$H^* = -\sum_i p_i \ln p_i = -\sum_i p_i(-\beta E_i - \ln Z)$$
$$= \beta\sum_i p_i E_i + \ln Z = \beta U + \ln Z(\beta)$$

자유 에너지를 $F \equiv -k_BT\ln Z$ 로 정의하면:
$$S^* = k_B H^* = k_B(\beta U + \ln Z) = k_B\left(\frac{U}{k_BT} + \ln Z\right) = \frac{U}{T} - \frac{F}{T}$$

즉:
$$F = U - TS^*$$

이것은 **열역학의 헬름홀츠 자유 에너지 관계식**과 동일하다!

열역학에서 $dF = -S\,dT - p\,dV$ 이고 엔트로피 $S = -(\partial F/\partial T)_V$. 이것을 정준분포로부터 유도된 $S^*, F$ 와 비교하면:

$$\frac{\partial F}{\partial\beta} = -\frac{k_B}{\beta^2}\cdot(-\beta^2)\frac{\partial F}{\partial(k_BT)} = \frac{\partial F}{\partial T}\cdot\frac{\partial T}{\partial\beta}$$

$\partial F/\partial\beta = k_BT^2\partial F/\partial(k_BT\cdot\beta)$... 대신 직접:

$$\frac{\partial \ln Z}{\partial \beta} = \frac{1}{Z}\sum_i (-E_i) e^{-\beta E_i} = -\langle E\rangle = -U$$

열역학적 일관성: $T = 1/k_B\beta$ 를 가정하면 $F = U - TS$ 가 성립함을 바로 위에서 보였다. $\beta = 1/k_BT$ 는 가정이 아니라 **에너지 제약 + 열역학 자유 에너지 관계의 일관성 요구**에서 나온다.

따라서:
$$\boxed{\beta = \frac{1}{k_B T}} \quad \square$$

---

### 유도 3: 대정준 분포 (입자 수 제약 추가)

**추가 제약:** $\langle N \rangle = \bar{N}$.

$$\text{최대화:} \; H = -\sum_{i,N} p_{i,N}\ln p_{i,N}$$
$$\text{제약:} \; \sum_{i,N}p_{i,N} = 1, \; \sum_{i,N}p_{i,N}E_i = U, \; \sum_{i,N}p_{i,N}N = \bar{N}$$

라그랑주 함수에 추가 승수 $-\alpha = \beta\mu$ 를 도입:

$$p_{i,N} = \frac{e^{-\beta(E_i - \mu N)}}{\mathcal{Z}}, \qquad \mathcal{Z} = \sum_{i,N} e^{-\beta(E_i - \mu N)} \quad \square$$

**해석:** 에너지 제약 → $\beta = 1/k_BT$, 입자 수 제약 → 화학 퍼텐셜 $\mu = -\alpha/\beta$. 제약의 수 = 라그랑주 승수의 수 = 세기 변수의 수. 이것이 "추론으로서의 통계역학"의 핵심 대응이다.

---

### 유도 4: 연속 분포 — 가우시안이 분산 제약의 최대 엔트로피

**문제:** 평균 $\langle x \rangle = 0$, 분산 $\langle x^2 \rangle = \sigma^2$ 를 제약으로 갖는 연속 분포 $p(x)$ 중 미분 엔트로피 $h = -\int p(x)\ln p(x)\,dx$ 를 최대화하는 $p(x)$ 는?

$$\mathcal{L}[p, \lambda_0, \lambda_2] = -\int p\ln p\,dx - \lambda_0\left(\int p\,dx - 1\right) - \lambda_2\left(\int x^2 p\,dx - \sigma^2\right)$$

$$\frac{\delta \mathcal{L}}{\delta p(x)} = -\ln p(x) - 1 - \lambda_0 - \lambda_2 x^2 = 0$$
$$\ln p(x) = -1 - \lambda_0 - \lambda_2 x^2$$
$$p(x) = e^{-1-\lambda_0}\cdot e^{-\lambda_2 x^2}$$

정규화: $\int e^{-\lambda_2 x^2}dx = \sqrt{\pi/\lambda_2}$, 따라서 $e^{-1-\lambda_0} = \sqrt{\lambda_2/\pi}$.

분산 제약: $\langle x^2\rangle = 1/(2\lambda_2) = \sigma^2$, 따라서 $\lambda_2 = 1/(2\sigma^2)$.

$$\boxed{p(x) = \frac{1}{\sqrt{2\pi\sigma^2}}\exp\!\left(-\frac{x^2}{2\sigma^2}\right)} \qquad \text{(가우시안)} \quad \square$$

**의미:** 가우시안이 분산 제약 하에 최대 엔트로피를 갖는다는 사실이 **중심 극한 정리를 정보이론적으로 설명**한다: 많은 독립 성분의 합이 가우시안이 되는 것은, 평균·분산 외의 정보 없이 엔트로피를 최대화하는 방향으로 수렴하기 때문이다.

---

### 유도 5: KL 다이버전스로 표현한 최대 엔트로피

**Kullback–Leibler 다이버전스:**
$$D_\text{KL}(p\|q) = \sum_i p_i \ln\frac{p_i}{q_i} \geq 0$$
등호는 $p = q$ 일 때.

MaxEnt 의 대안적 관점: 균등분포 $q_i = 1/n$ 으로부터 "가장 거리가 가까운(최소 KL 다이버전스)" 분포이면서 제약을 만족하는 것이 MaxEnt 분포다.

$$D_\text{KL}(p\|q) = \sum_i p_i\ln p_i - \sum_i p_i \ln q_i = -H(p) + \ln n$$

따라서 $D_\text{KL}$ 최소화 $\iff$ $H$ 최대화 (균등분포를 기준으로 할 때). $\square$

일반 사전 분포 $q$ 를 기준으로 하면 **최소 교차 엔트로피** (또는 **최대 엔트로피 갱신**, ME update):
$$p^* = \arg\min_{p:\text{제약}} D_\text{KL}(p\|q)$$
이것이 베이즈 추론의 정보이론적 일반화다. $\square$

---

## 🧪 실험·관측 증거

**맥스웰-볼츠만 분포.** 이상 기체 분자 속도 분포:
$$f(v) \propto v^2 e^{-mv^2/2k_BT}$$
이것은 에너지 평균 $\langle \tfrac{1}{2}mv^2\rangle = \tfrac{3}{2}k_BT$ 를 제약으로 한 3차원 MaxEnt 분포다. 기체 분자 속도 분포는 비행 시간 질량 분석기, 레이저 분광학으로 직접 측정된다.

**플랑크 흑체 복사.** 광자 기체에 에너지 평균 제약을 걸면 보즈-아인슈타인 분포, 더 나아가 플랑크 스펙트럼 $u(\nu) = 8\pi h\nu^3/c^3 \cdot 1/(e^{h\nu/k_BT}-1)$ 이 나온다. 우주 마이크로파 배경(CMB) 스펙트럼이 $T=2.725$ K 의 플랑크 곡선과 $10^{-5}$ 수준의 정밀도로 일치한다.

**아미노산 서열 통계.** 단백질 서열에서 위치 특이적 아미노산 빈도는 진화 제약(보존도) 하의 MaxEnt 분포로 모형화된다 (Potts 모형). 이 모형이 단백질 접힘·기능을 예측하는 데 쓰인다 (Morcos et al., 2011).

**금융 및 생태계.** 주가 수익률 분포, 생태계 종 풍부도 분포 — 알려진 모멘트 외에 추가 구조 없이 MaxEnt 가 관측 분포를 잘 기술한다는 것이 반복 확인된다.

---

## 🔬 경계

**경계 1: 제약의 완전성.** MaxEnt 는 제약에 명시된 것 **이외의** 정보를 쓰지 않는다. 제약이 불완전하면 MaxEnt 분포도 부정확하다. 예: 이상 기체에서 에너지 평균만 알면 정준분포를 얻지만, 상호작용이 강할 때는 높차 모멘트 제약이 필요하다.

**경계 2: 비볼록 제약.** 라그랑주 승수법은 제약이 선형일 때 최적해를 보장한다. 고차 모멘트 제약이나 비선형 제약이 있으면 수치 최적화가 필요하며 국소 최적에 빠질 수 있다.

**경계 3: 연속 분포의 기준 측도.** 연속 MaxEnt 에서 최대화하는 엔트로피는 기준 측도(reference measure) $q(x)$ 에 의존한다:
$$h_q = -\int p\ln\frac{p}{q}\,dx = -D_\text{KL}(p\|q) + \text{const}$$
기준 측도가 다르면 MaxEnt 분포가 달라진다. 물리에서는 보통 르베그 측도 또는 사전 대칭성으로 기준을 정한다.

**경계 4: 양자 상태.** 양자 MaxEnt 는 밀도 행렬 $\rho$ 에 대해:
$$S_\text{vN}(\rho) = -k_B\text{Tr}(\rho\ln\rho)$$
를 최대화한다. 해밀토니안 $H$ 의 기댓값 제약: $\rho^* = e^{-\beta H}/Z_q$. 이것이 양자 정준 앙상블이다. 양자 얽힘이 있는 경우 단순 텐서 곱 상태가 아닌 전체 힐베르트 공간 위에서 최적화해야 한다.

---

## 🧬 횡단 원리

**Occam의 면도날과 MaxEnt.** "가장 단순한(가장 편향 없는) 설명을 선택하라" — 이것이 MaxEnt 의 정보이론적 표현이다. 데이터(제약)가 허용하는 한 가장 넓은 분포를 고르는 것이 가장 정직한 추론이다.

**충분 통계량.** 정준 분포에서 에너지 $E_i$ 가 **충분 통계량**이다: 에너지 평균만 알면 분포 전체가 결정된다. 이것은 지수 족(exponential family) 분포의 일반 성질이고, MaxEnt 분포는 항상 지수 족 형태를 갖는다.

**베이즈 추론과 연결.** 사전 분포 $q$ 에서 데이터 $\mathcal{D}$ 를 받아 사후 분포 $p \propto q \cdot L(\mathcal{D})$ 로 갱신하는 베이즈 규칙은, 로그 가능도 제약 $\langle \ln L\rangle = \text{const}$ 를 걸고 $D_\text{KL}(p\|q)$ 를 최소화하는 문제와 동치다. 즉 **베이즈 갱신 = MaxEnt 갱신**.

---

## 🪜 창발

**열역학의 앙상블론 → 추론론.** 볼츠만·깁스의 앙상블 접근은 에르고딕 가설이나 동역학적 이완을 가정한다. Jaynes 의 MaxEnt 접근은 이런 가정 없이 동일한 결과를 낸다. 이것은 통계역학의 토대가 "미시 동역학"에서 "정보 이론적 추론"으로 이동할 수 있음을 보인다.

**최대 엔트로피 자연어 처리 (→ IQ AI Lab).** MaxEnt 언어 모델은 주어진 피처 기댓값(단어 동시 출현 빈도 등)을 만족하는 분포를 구한다. 이 분포가 소프트맥스 형태이고, 현대 트랜스포머의 어텐션 가중치가 소프트맥스다. 섀넌 엔트로피에서 시작한 추론이 LLM 의 구조에 직접 나타난다.

**블랙홀 열역학 (→ Ch5-05, L4).** Hawking 복사는 블랙홀 주변 진공 상태에서 에너지 제약 하의 MaxEnt 분포로 이해된다. 블랙홀이 열원(temperature $T_H$)처럼 행동한다는 사실이 MaxEnt 추론의 결과다.

**it-from-bit (→ Ch7-04, L6).** 제약 = 물리 법칙, MaxEnt 분포 = 자연의 상태 — 이 관점에서 물리 법칙은 "자연이 가장 편향 없이 작동한다는 추론"의 코딩이다. Wheeler 의 it-from-bit 이 이 방향을 가리킨다.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 결과 |
|------|----------|------|
| 이상 기체 에너지 평균 → 정준분포 → $C_V = \tfrac{3}{2}Nk_B$ | 열용량 측정 | 확인 |
| 분산 제약 → 가우시안이 최대 엔트로피 | 수치 최적화·중심 극한 정리 | 확인 |
| 플랑크 스펙트럼 = 광자 수·에너지 제약의 MaxEnt | CMB 스펙트럼 관측 | $10^{-5}$ 정밀도로 확인 |
| 입자 수 제약 추가 → 대정준 분포 → 화학 퍼텐셜 | 반도체·전기화학 실험 | 확인 |

**반증 가능한 예측.** 에너지 평균 제약만 주어졌을 때 정준분포 이외의 분포가 평형 통계역학을 더 잘 기술하는 계가 있다면, MaxEnt 원리는 틀렸다. 지금까지 알려진 모든 열역학 계에서 정준 분포는 실험과 일치한다.

---

## 🤔 다음 질문

1. 두 계 $X, Y$ 사이의 "공유된 불확실성"은 어떻게 정의하며, 이것이 왜 항상 0 이상인가? → **[Ch3-04 상호정보와 상관](./04-mutual-information.md)**

2. 최대 엔트로피로 뽑은 정보를 측정했다가 지우면 에너지 비용이 생기는가? → **[Ch3-05 정보는 물리적이다](./05-information-is-physical.md)**

3. MaxEnt 에서 나온 $\beta = 1/k_BT$ 와 실라드 엔진의 $W = k_BT\ln2$ — 이 둘이 어떻게 연결되는가? → **[Ch4-02 실라드 엔진](../ch4-maxwells-demon/02-szilard-engine.md)**

4. 양자 MaxEnt ($\rho^* = e^{-\beta H}/Z_q$) 와 고전 MaxEnt 의 차이는 어디서 나타나는가? → **[Ch6-03 양자 정보 맛보기](../ch6-quantum-fluctuations-information/03-quantum-information-taste.md)**

---

🧩 **Principle** — 최대 엔트로피 원리(Jaynes, 1957): "알려진 제약만 걸고 섀넌 엔트로피를 최대화하라." 이 단일 원리에서 라그랑주 승수법으로 정준분포 $p_i \propto e^{-\beta E_i}$, 역온도 $\beta = 1/k_BT$, 분배함수 $Z$, 자유 에너지 $F = -k_BT\ln Z$ 가 모두 **추론의 결과**로 도출된다. 통계역학 = 에너지 제약 하의 편향 없는 추론.

🔬 **Boundary** — MaxEnt 는 제약이 선형이고 기준 측도가 명시될 때 명확하다. 비선형 제약, 비평형 계, 강한 양자 얽힘이 있을 때는 단순한 라그랑주 승수법을 넘어서는 확장이 필요하다. 연속 분포에서 미분 엔트로피는 좌표 의존적이어서 기준 측도 선택이 결과에 영향을 준다.

🪜 **Emergence** — MaxEnt 에서 나온 지수 족 분포 $p \propto e^{-\beta E}$ 의 구조가 딥러닝의 소프트맥스, 에너지 기반 모형, 자연어 처리 MaxEnt 분류기로 이어진다. 더 위 레이어에서는 플랑크 복사·Hawking 복사로, 궁극적으로 "물리 법칙 = 가장 편향 없는 추론"이라는 it-from-bit 의 씨앗이 된다.

---

### 실험 1 — 수치 최적화로 MaxEnt 분포 유도: 에너지 제약 → 정준분포

```python
import numpy as np
from scipy.optimize import minimize
import matplotlib.pyplot as plt

# ── 에너지 준위 설정 ──────────────────────────────────────────────
E = np.array([0.0, 1.0, 2.0, 3.0, 4.0, 5.0])  # 에너지 준위
n = len(E)

def neg_entropy(log_p):
    """최소화할 함수: -H = sum p_i ln p_i"""
    p = np.exp(log_p)
    return np.sum(p * log_p)  # sum p_i * ln p_i (= -H)

def run_maxent(U_target, E, verbose=True):
    """에너지 평균 U_target 을 만족하는 MaxEnt 분포"""
    n = len(E)
    
    # 제약: sum p_i = 1, sum p_i E_i = U_target
    # 변수: log_p (수치 안정성)
    
    constraints = [
        {'type': 'eq', 'fun': lambda lp: np.sum(np.exp(lp)) - 1.0},
        {'type': 'eq', 'fun': lambda lp: np.sum(np.exp(lp) * E) - U_target},
    ]
    
    # 초기값: 균등분포
    lp0 = np.log(np.ones(n) / n)
    
    result = minimize(neg_entropy, lp0, method='SLSQP', constraints=constraints,
                      options={'ftol': 1e-12, 'maxiter': 1000})
    p_opt = np.exp(result.x)
    H_opt = -np.sum(p_opt * np.log(p_opt))
    
    return p_opt, H_opt

# ── 세 가지 에너지 평균에서 MaxEnt 분포 계산 ─────────────────────
U_targets = [1.0, 2.0, 3.5]
beta_analytical = []

fig, axes = plt.subplots(1, 3, figsize=(15, 5))

for ax, U_target in zip(axes, U_targets):
    p_opt, H_opt = run_maxent(U_target, E)
    
    # 최적 베타 추정: p_i = e^{-βE_i}/Z 에서 ln(p_i) = -β E_i - ln Z
    # 선형 회귀로 β 추출
    log_p = np.log(p_opt + 1e-15)
    coeffs = np.polyfit(E, log_p, 1)
    beta_fit = -coeffs[0]
    
    # 이론적 정준분포
    p_canonical = np.exp(-beta_fit * E)
    p_canonical /= p_canonical.sum()
    
    ax.bar(E - 0.15, p_opt, 0.3, label=f'MaxEnt (수치)\n$H^*$={H_opt:.3f}', 
           color='steelblue', alpha=0.8)
    ax.bar(E + 0.15, p_canonical, 0.3, label=f'정준 $e^{{-\\beta E}}/Z$\n$\\beta$={beta_fit:.3f}', 
           color='tomato', alpha=0.6)
    ax.set_xlabel('에너지 준위 $E_i$', fontsize=11)
    ax.set_ylabel('확률 $p_i$', fontsize=11)
    ax.set_title(f'$\\langle E \\rangle = {U_target}$\nMaxEnt = 정준분포', fontsize=11)
    ax.legend(fontsize=8)
    ax.grid(True, alpha=0.3)
    
    beta_analytical.append(beta_fit)
    print(f"U={U_target}: β_fit={beta_fit:.4f}, E_check={np.sum(p_opt*E):.4f}, "
          f"H={H_opt:.4f}, max_dev={np.max(np.abs(p_opt-p_canonical)):.2e}")

plt.tight_layout()
plt.savefig('maxent_canonical.png', dpi=150, bbox_inches='tight')
plt.show()

print("\n검증: MaxEnt 수치 최적화 = 정준분포 p ∝ exp(-βE)  ✓")
```

---

### 실험 2 — 가우시안이 분산 제약의 최대 엔트로피임을 수치 검증

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import minimize
from scipy.stats import norm

# 이산화된 연속 분포로 MaxEnt 근사
x = np.linspace(-4, 4, 201)
dx = x[1] - x[0]
sigma_target = 1.0

def discrete_entropy(p):
    p = np.maximum(p, 1e-15)
    return -np.sum(p * np.log(p) * dx)

def run_gaussian_maxent(sigma, x, dx):
    n = len(x)
    
    constraints = [
        {'type': 'eq', 'fun': lambda p: np.sum(p) * dx - 1.0},
        {'type': 'eq', 'fun': lambda p: np.sum(p * x**2) * dx - sigma**2},
        {'type': 'eq', 'fun': lambda p: np.sum(p * x) * dx},  # 평균 = 0
    ]
    bounds = [(1e-15, None)] * n
    p0 = np.ones(n) / (n * dx)
    
    result = minimize(lambda p: -discrete_entropy(p), p0,
                      method='SLSQP', constraints=constraints, bounds=bounds,
                      options={'ftol': 1e-10, 'maxiter': 2000})
    return result.x

p_maxent = run_gaussian_maxent(sigma_target, x, dx)
p_gauss = norm.pdf(x, 0, sigma_target)

# 엔트로피 비교
H_maxent = discrete_entropy(p_maxent)
H_gauss  = discrete_entropy(p_gauss / (np.sum(p_gauss) * dx))
H_theory = 0.5 * np.log(2 * np.pi * np.e * sigma_target**2)  # 이론값

print("=== 가우시안 = 분산 제약의 MaxEnt 분포 ===")
print(f"MaxEnt 수치 엔트로피:   H = {H_maxent:.5f}")
print(f"가우시안 엔트로피:      H = {H_gauss:.5f}")
print(f"이론값 0.5 ln(2πeσ²):  H = {H_theory:.5f}")

plt.figure(figsize=(8, 5))
plt.plot(x, p_maxent, 'b-', lw=2, label=f'MaxEnt (수치), H={H_maxent:.4f}')
plt.plot(x, p_gauss,  'r--', lw=2, label=f'가우시안 N(0,{sigma_target}²), H={H_gauss:.4f}')
plt.fill_between(x, p_maxent, p_gauss, alpha=0.2, color='green',
                 label=f'차이 최대값: {np.max(np.abs(p_maxent-p_gauss)):.2e}')
plt.xlabel('$x$', fontsize=12)
plt.ylabel('$p(x)$', fontsize=12)
plt.title('가우시안 = 분산 제약의 MaxEnt 분포\n(수치 최적화 vs 이론)', fontsize=12)
plt.legend()
plt.grid(True, alpha=0.3)
plt.savefig('maxent_gaussian.png', dpi=150, bbox_inches='tight')
plt.show()
print("가우시안 = 분산 제약 최대 엔트로피 분포  ✓")
```

---

## 📝 연습문제

**기초 — 라그랑주 승수법으로 정준분포 도출**

에너지 준위 $E_1 = 0$, $E_2 = \epsilon$ 인 이계 계(two-level system)에서 라그랑주 승수법을 적용해 정준분포 $p_1, p_2$ 를 구하라. 그리고 $\beta \epsilon \gg 1$ 과 $\beta \epsilon \ll 1$ 두 극한에서 어떤 분포에 수렴하는지 설명하라.

<details>
<summary>풀이</summary>

**라그랑주 함수:**
$$\mathcal{L} = -(p_1\ln p_1 + p_2\ln p_2) - \lambda(p_1+p_2-1) - \beta(p_1 \cdot 0 + p_2\epsilon - U)$$

정류 조건:
$$-\ln p_1 - 1 - \lambda = 0 \implies p_1 = e^{-1-\lambda}$$
$$-\ln p_2 - 1 - \lambda - \beta\epsilon = 0 \implies p_2 = e^{-1-\lambda-\beta\epsilon}$$

정규화: $p_1 + p_2 = e^{-1-\lambda}(1 + e^{-\beta\epsilon}) = 1$

따라서 $Z = 1 + e^{-\beta\epsilon}$ (분배함수) 이고:
$$p_1 = \frac{1}{Z} = \frac{1}{1+e^{-\beta\epsilon}}, \qquad p_2 = \frac{e^{-\beta\epsilon}}{Z} = \frac{e^{-\beta\epsilon}}{1+e^{-\beta\epsilon}}$$

**극한:**
- $\beta\epsilon \gg 1$ ($T\to0$): $e^{-\beta\epsilon} \to 0$, $p_1 \to 1$, $p_2 \to 0$. 거의 확실히 기저 상태 → 엔트로피 $\to 0$.
- $\beta\epsilon \ll 1$ ($T\to\infty$): $e^{-\beta\epsilon} \to 1$, $p_1 \to p_2 \to 1/2$. 균등분포 → 엔트로피 최대 $H = 1$ 비트.

직관: 온도가 높으면 에너지 차이 $\epsilon$ 이 열에너지 $k_BT$ 보다 작아져 두 상태가 동등하게 점유된다. $\square$

</details>

---

**심화 — 지수 분포가 평균 제약의 MaxEnt**

양의 실수 $x > 0$ 에서 평균 $\langle x \rangle = \mu$ 를 제약으로 갖는 분포 중 미분 엔트로피를 최대화하는 분포가 지수 분포 $p(x) = \frac{1}{\mu}e^{-x/\mu}$ 임을 라그랑주 승수법으로 유도하라. 또한 이 결과가 실패 시간(lifetime) 분포로서 지수 분포가 자주 나타나는 이유를 MaxEnt 관점에서 설명하라.

<details>
<summary>풀이</summary>

**라그랑주 함수 ($x > 0$):**
$$\mathcal{L}[p] = -\int_0^\infty p\ln p\,dx - \lambda_0\left(\int_0^\infty p\,dx - 1\right) - \lambda_1\left(\int_0^\infty xp\,dx - \mu\right)$$

변분 $\delta\mathcal{L}/\delta p = 0$:
$$-\ln p - 1 - \lambda_0 - \lambda_1 x = 0 \implies p(x) = e^{-1-\lambda_0} e^{-\lambda_1 x}$$

정규화: $\int_0^\infty e^{-\lambda_1 x}dx = 1/\lambda_1$, 따라서 $e^{-1-\lambda_0} = \lambda_1$.

평균 제약: $\langle x\rangle = \int_0^\infty x\lambda_1 e^{-\lambda_1 x}dx = 1/\lambda_1 = \mu$, 따라서 $\lambda_1 = 1/\mu$.

$$\boxed{p(x) = \frac{1}{\mu}e^{-x/\mu}} \quad \square$$

**MaxEnt 해석:** 실패 시간을 모를 때 아는 정보는 평균 수명 $\mu$ 뿐이다. MaxEnt 원리에 의해 이 평균 이외의 추가 구조 없이 가장 편향 없는 분포가 지수 분포다. 즉, "평균 수명만 알 때 가장 정직한 추론"이 지수 분포다. 방사성 붕괴, 포아송 과정의 대기 시간 등 물리·공학에서 지수 분포가 자주 나타나는 이유가 이것이다. $\square$

</details>

---

**논문 비평 — Jaynes (1957) "Information Theory and Statistical Mechanics" I·II**

Jaynes (1957a, 1957b)의 두 논문을 읽고 다음에 답하라: (a) Jaynes 가 볼츠만·깁스의 앙상블 해석과 MaxEnt 해석의 차이로 제시하는 구체적인 예측 차이는 무엇인가? (b) Jaynes 의 관점에서 "온도"를 정의하고, 이 정의가 음의 온도($\beta < 0$) 계에서 어떻게 확장되는지 설명하라. (c) 비평: MaxEnt 가 "어떤 제약을 고를 것인가"라는 문제를 해결하지 못한다는 지적에 대해 어떻게 답할 수 있는가?

<details>
<summary>풀이</summary>

**(a) 구체적 예측 차이.** 볼츠만의 H 정리와 에르고딕 가정 없이도 정준분포와 동일한 평형 예측을 낸다는 점에서 실험 예측은 같다. 하지만 **비평형 계**에서 차이가 난다: MaxEnt 는 아는 제약(예: 에너지 + 입자 흐름)으로부터 비평형 정상 상태 분포를 직접 구성하는 반면, 동역학적 접근은 이완 시간·동역학 방정식이 필요하다.

**(b) 온도의 MaxEnt 정의.** 에너지 평균 제약의 라그랑주 승수 $\beta = \partial S/\partial U$ (제약 변화에 대한 최적 엔트로피의 반응). $\beta > 0$ 이면 $T = 1/k_B\beta > 0$ (정상 온도). **음의 온도:** 에너지 준위에 상한이 있는 계(이계 계, 핵 스핀)에서 대부분의 집단이 상위 에너지 상태에 있으면 $\partial S/\partial U < 0$, 즉 $\beta < 0$, $T < 0$. 이 경우 "더 많은 에너지 = 더 낮은 엔트로피" — 상위 상태가 과점유된 역전 분포.

**(c) 제약 선택 문제.** 비판은 정당하다: MaxEnt 는 제약이 주어졌을 때의 분포를 주지만, 어떤 제약을 골라야 하는지는 말하지 않는다. 반론: (i) 제약은 "관측 가능한 것" (압력, 에너지, 입자 수)으로 정해진다 — 이것은 실험 설계의 문제이지 원리의 결함이 아니다. (ii) 동역학적 보존 법칙이 자연스러운 제약을 결정한다. (iii) 제약을 잘못 고르면 예측이 실험과 맞지 않아 즉시 반증된다. 즉 MaxEnt 는 "제약으로부터 최선의 추론을 하는 방법"을 주고, 제약 자체는 물리적 실험으로 결정된다. $\square$

</details>

---

<div align="center">

[◀ 이전: 엔트로피 = 무지](./02-entropy-as-ignorance.md) · [📚 README](../README.md) · [다음: 상호정보와 상관 ▶](./04-mutual-information.md)

</div>
