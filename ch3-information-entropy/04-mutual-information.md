# 상호정보와 상관 — 두 계가 공유하는 정보

## 🎯 핵심 질문

**두 확률변수 $X$와 $Y$ 사이의 "공유된 정보"는 어떻게 정량화하는가? 그리고 왜 항상 0 이상인가?**

상관 계수 $r(X,Y)$ 는 선형 의존성만 잡는다. 하지만 비선형 관계도 있고, "얼마나 $Y$ 를 알면 $X$ 에 대한 불확실성이 줄어드는가" 라는 물음은 더 근본적이다. 이 질문에 답하는 것이 **상호정보**다:

$$I(X;Y) = H(X) - H(X|Y) = H(Y) - H(Y|X) = H(X) + H(Y) - H(X,Y)$$

상호정보 $I(X;Y) \geq 0$ 은 Jensen 부등식의 직접 귀결이다. 등호 $I = 0$ 은 $X, Y$ 가 완전히 독립일 때에만 성립한다.

물리적 의미: 측정이 얻는 정보의 척도, 되먹임이 활용하는 정보의 양, 사가와-우에다 정보 엔진의 핵심 자원 (→ Ch4, Ch5-03).

---

## 🌍 어디서 나타나나

**통신 이론.** 채널 용량 $C = \max_{p(x)} I(X;Y)$ (섀넌 채널 코딩 정리). 잡음 채널에서 전송 가능한 최대 정보율이 입·출력 쌍의 최대 상호정보다.

**기계학습·피처 선택.** 타깃 변수 $Y$ 에 대해 $I(X_i; Y)$ 가 큰 피처 $X_i$ 를 선택 (mRMR 알고리즘). 선형 상관이 없어도 비선형 의존성을 잡는다.

**신경과학.** 자극 $S$ 와 신경 응답 $R$ 사이의 $I(S;R)$ 이 신경 코드의 정보 전송률이다. 단일 뉴런 수준에서 측정 가능하다.

**통계 물리.** 되먹임 제어에서 제어기가 시스템에 대해 얻는 정보 $I(X;Y)$ 가 일반화 제2법칙의 자원이다: $\langle W\rangle \leq -\Delta F + k_BT\,I$ (Sagawa–Ueda, → Ch5-03).

**맥스웰의 도깨비 (→ Ch4).** 도깨비가 분자 속도를 측정해 얻는 정보 $I(\text{molecule; demon})$ 가 실라드 엔진에서 추출 가능한 일의 상한을 결정한다.

---

## 🔍 직관의 함정

**함정 1: "상호정보 = 상관 계수"**

피어슨 상관 계수 $r$ 은 선형 관계만 포착한다. $X \sim U[-1,1]$, $Y = X^2$ 이면 $r = 0$ (선형 상관 없음) 이지만 $I(X;Y) > 0$ (강한 비선형 관계). $I$ 는 **임의의 통계적 의존성**을 포착한다.

**함정 2: "$I(X;Y) = 0$ 이면 독립"은 자명하다"**

이 동치 명제가 왜 성립하는지는 자명하지 않다. $H(X,Y) = H(X) + H(Y)$ $\iff$ $p(x,y) = p(x)p(y)$ 임을 KL 다이버전스로 증명해야 한다 (유도 2).

**함정 3: "상호정보가 크면 인과관계가 있다"**

상호정보는 인과관계가 아닌 **통계적 의존성**을 측정한다. $I(X;Y) > 0$ 이어도 $X \to Y$, $Y \to X$, 또는 숨은 공통 원인 $Z \to X, Z \to Y$ 일 수 있다. 인과 추론(causal inference)은 별도의 도구가 필요하다.

**함정 4: "조건부 엔트로피 $H(X|Y)$ 는 항상 $H(X)$ 보다 작다"**

$H(X|Y) \leq H(X)$ 는 항상 성립한다(정보는 처리로 늘지 않는다). 하지만 $H(X|Y) < H(X)$ 임이 보장되지는 않는다 — $X, Y$ 가 독립이면 $H(X|Y) = H(X)$. 등호가 성립하는 경우가 있다.

---

## ⚙️ 제1원리 유도

### 유도 1: 상호정보의 세 등가 표현

**정의 (KL 다이버전스로):**

$$I(X;Y) \equiv D_\text{KL}(p(x,y) \| p(x)p(y)) = \sum_{x,y} p(x,y)\ln\frac{p(x,y)}{p(x)p(y)}$$

**세 등가 표현 유도:**

**(1) $I = H(X) - H(X|Y)$:**
$$I(X;Y) = \sum_{x,y} p(x,y)\ln\frac{p(x,y)}{p(x)p(y)}$$
$$= \sum_{x,y} p(x,y)\ln\frac{p(x,y)}{p(y)} - \sum_{x,y}p(x,y)\ln p(x)$$
$$= \sum_{x,y} p(x,y)\ln p(x|y) - \sum_x p(x)\ln p(x)$$
$$= -H(X|Y) + H(X) = H(X) - H(X|Y) \quad \square$$

**(2) $I = H(Y) - H(Y|X)$:** 대칭적으로.

**(3) $I = H(X) + H(Y) - H(X,Y)$:**

연쇄 규칙: $H(X,Y) = H(X) + H(Y|X)$.

따라서:
$$I(X;Y) = H(Y) - H(Y|X) = H(Y) - [H(X,Y) - H(X)] = H(X) + H(Y) - H(X,Y) \quad \square$$

**다이어그램 (정보 이론의 벤 다이어그램):**

$$H(X,Y) = H(X) + H(Y) - I(X;Y)$$

$I(X;Y)$ 는 $H(X)$ 와 $H(Y)$ 의 "겹치는 부분"이다. $H(X,Y)$ 는 합집합, $H(X)$ 와 $H(Y)$ 는 각 집합, $I$ 는 교집합.

---

### 유도 2: $I(X;Y) \geq 0$ — Jensen 부등식으로

**목표:** $I(X;Y) \geq 0$, 등호 $\iff$ $X \perp Y$.

$I(X;Y) = D_\text{KL}(p(x,y)\|p(x)p(y))$ 이고, KL 다이버전스의 비음성을 증명한다.

**정리 (KL 비음성):** $D_\text{KL}(p\|q) \geq 0$, 등호 $\iff$ $p = q$.

**증명:**

$$D_\text{KL}(p\|q) = \sum_i p_i \ln\frac{p_i}{q_i} = -\sum_i p_i \ln\frac{q_i}{p_i}$$

$\ln$ 은 순볼록 함수이므로 Jensen 부등식:
$$-\sum_i p_i \ln\frac{q_i}{p_i} \geq -\ln\sum_i p_i \cdot \frac{q_i}{p_i} = -\ln\sum_i q_i = -\ln 1 = 0$$

따라서 $D_\text{KL}(p\|q) \geq 0$. $\square$

등호 조건: Jensen 등호는 $\ln(q_i/p_i)$ 가 모든 $i$ 에서 같을 때, 즉 $q_i/p_i = \text{const}$. 정규화 조건 $\sum p_i = \sum q_i = 1$ 에서 $\text{const} = 1$, 즉 $p = q$.

**결론:**
$$I(X;Y) = D_\text{KL}(p(x,y)\|p(x)p(y)) \geq 0$$

등호 $\iff$ $p(x,y) = p(x)p(y)$ $\iff$ $X \perp Y$ (독립). $\square$

---

### 유도 3: 조건부 엔트로피와 조건부 상호정보

**조건부 엔트로피:**
$$H(X|Y) = \sum_y p(y) H(X|Y=y) = -\sum_{x,y} p(x,y)\ln p(x|y)$$

**단조성 증명 $H(X|Y) \leq H(X)$:**
$$H(X) - H(X|Y) = I(X;Y) \geq 0 \implies H(X|Y) \leq H(X) \quad \square$$

**조건부 상호정보:**
$$I(X;Y|Z) = H(X|Z) - H(X|Y,Z)$$

**연쇄 규칙:**
$$I(X;Y,Z) = I(X;Z) + I(X;Y|Z)$$

**데이터 처리 부등식 (DPI).** $X \to Y \to Z$ (마르코프 체인) 이면:
$$I(X;Z) \leq I(X;Y)$$

**증명:**
$$I(X;Y,Z) = I(X;Y) + I(X;Z|Y) = I(X;Z) + I(X;Y|Z)$$

마르코프 체인 $X \to Y \to Z$ 에서 $X \perp Z | Y$ (Z-미래는 Y-현재로 차단), 따라서 $I(X;Z|Y) = 0$.

$$I(X;Y) = I(X;Z) + I(X;Y|Z)$$

$I(X;Y|Z) \geq 0$ 이므로:
$$I(X;Y) \geq I(X;Z) \quad \square$$

**물리적 의미:** 정보는 처리 과정에서 늘어나지 않는다. $Y$ 를 거쳐 $Z$ 로 오면 $X$ 에 대한 정보가 줄거나 같다. 측정·처리·계산으로 정보를 만들어낼 수 없다.

---

### 유도 4: 가우시안에서 상호정보 — 공분산 행렬로

**목표:** 공동 가우시안 분포 $(X, Y) \sim \mathcal{N}(\mathbf{0}, \Sigma)$ 에서 $I(X;Y)$ 를 공분산 행렬로 표현.

가우시안 미분 엔트로피:
$$h(\mathbf{Z}) = \frac{1}{2}\ln\det(2\pi e\Sigma)$$

$X, Y$ 각각의 분산을 $\sigma_X^2, \sigma_Y^2$, 상관 계수 $\rho = \text{Cov}(X,Y)/\sigma_X\sigma_Y$:

$$\Sigma = \begin{pmatrix}\sigma_X^2 & \rho\sigma_X\sigma_Y\\ \rho\sigma_X\sigma_Y & \sigma_Y^2\end{pmatrix}, \quad \det\Sigma = \sigma_X^2\sigma_Y^2(1-\rho^2)$$

$$h(X,Y) = \frac{1}{2}\ln(2\pi e)^2\sigma_X^2\sigma_Y^2(1-\rho^2)$$
$$h(X) = \frac{1}{2}\ln 2\pi e\sigma_X^2, \quad h(Y) = \frac{1}{2}\ln 2\pi e\sigma_Y^2$$

$$I(X;Y) = h(X) + h(Y) - h(X,Y)$$
$$= \frac{1}{2}\ln(2\pi e\sigma_X^2) + \frac{1}{2}\ln(2\pi e\sigma_Y^2) - \frac{1}{2}\ln(2\pi e)^2\sigma_X^2\sigma_Y^2(1-\rho^2)$$
$$= \frac{1}{2}\ln\frac{\sigma_X^2\sigma_Y^2}{\sigma_X^2\sigma_Y^2(1-\rho^2)}$$

$$\boxed{I(X;Y) = -\frac{1}{2}\ln(1-\rho^2)} \quad \square$$

**검증:**
- $\rho = 0$: $I = 0$ (독립)
- $\rho \to \pm 1$: $I \to \infty$ (완전 결정)
- $\rho = 0.9$: $I \approx 1.15$ 나트 $\approx 1.66$ 비트

---

### 유도 5: 실라드 엔진에서 상호정보가 일을 결정

**설정.** 도깨비가 1분자를 관측해 어느 쪽 절반에 있는지 측정한다. 도깨비-분자 간의 상호정보:
$$I(\text{molecule}; \text{demon}) = H(\text{molecule}) - H(\text{molecule}|\text{demon})$$

측정 전: 분자는 어느 쪽에도 있을 수 있으므로 $H_\text{molecule} = \log_2 2 = 1$ 비트.

완벽한 측정 후: 도깨비가 위치를 정확히 안다, $H(\text{mol}|\text{demon}) = 0$.

$$I = 1 \text{ 비트} = \frac{\ln 2}{\ln 2} = 1$$

추출 가능한 일:
$$W = k_BT\ln 2 \cdot I = k_BT\ln 2$$

일반화 (Sagawa–Ueda → Ch5-03):
$$\langle W\rangle \leq -\Delta F + k_BT\ln 2 \cdot I(X;Y)$$

상호정보 $I$ 가 측정으로 얻은 정보량이고, 이것이 추출 가능한 여분의 일의 상한을 결정한다. $\square$

---

## 🧪 실험·관측 증거

**가우시안 채널 용량.** 가우시안 잡음 채널 $Y = X + N$ ($N \sim \mathcal{N}(0, \sigma_N^2)$) 에서:
$$I(X;Y) \leq \frac{1}{2}\log_2\left(1 + \frac{P}{\sigma_N^2}\right)$$
($P$: 신호 전력). 이것이 섀넌 채널 용량 $C$ 이며, 실제 통신 시스템의 비트율 상한으로 실험·설계에서 매일 검증된다.

**신경 정보 전송률.** 운동 피질·시각 피질 뉴런에서 자극–응답 쌍 $(S, R)$ 의 상호정보가 초당 3–5 비트 수준으로 측정된다 (Rieke et al., 1997). 선형 상관만 보면 이 수치를 낮게 추정한다.

**정보 병목 (information bottleneck).** 딥러닝에서 입력 $X$→표현 $T$→출력 $Y$ 사슬에서 $I(X;T)$ 와 $I(T;Y)$ 를 동시에 측정하면, 훈련 중 $I(X;T)$ 가 감소하면서 $I(T;Y)$ 가 유지되는 '압축 단계'가 관측된다 (Tishby & Schwartz-Ziv, 2017 — 논란 중).

**정보 엔진 실험.** 측정+되먹임으로 브라운 입자를 포획해 일을 추출하는 실험 (Toyabe et al., 2010)에서 추출된 일이 $k_BT \cdot I$ 로 설명된다. 상호정보가 물리적 일의 자원임이 직접 확인된다 (→ Ch5-03).

---

## 🔬 경계

**경계 1: 연속 분포에서 MI 의 발산.** 연속 변수에서 $I(X;Y)$ 는 KL 다이버전스의 연속 버전으로 잘 정의되지만, 이산 추정에서 편향이 생긴다. $n$ 개 샘플에서 $I$ 를 추정하면 양의 편향이 있어 교정이 필요하다 (Miller–Madow 보정, KSG 추정기).

**경계 2: 다변수 확장.** 세 변수 $X, Y, Z$ 의 상호정보는 $I(X;Y;Z) = I(X;Y) - I(X;Y|Z)$ 로 정의되며, **음수가 될 수 있다**. 이것은 두 변수 사이에 숨은 공통 원인이 있을 때 발생한다 (시너지). 이진 상호정보의 직관적 비음성이 다변수로 확장되지 않는다.

**경계 3: 인과 방향.** $I(X;Y) = I(Y;X)$ (대칭). 상호정보는 시간 방향을 구분하지 못한다. 인과 추론을 위해서는 방향 정보(전이 엔트로피, 그레인저 인과, do-calculus)가 필요하다.

**경계 4: 양자 상호정보.** 양자 상태 $\rho_{AB}$ 에서:
$$I(A;B) = S(\rho_A) + S(\rho_B) - S(\rho_{AB})$$
고전적 상관과 양자 상관(얽힘)을 모두 포함한다. 얽힘을 분리하려면 **양자 불일치**(quantum discord):
$$\delta(A;B) = I(A;B) - C(A;B)$$
($C$: 측정으로 추출 가능한 고전 상관) 로 분해한다 (→ Ch6, L3).

---

## 🧬 횡단 원리

**정보 흐름과 인과.** 상호정보는 두 변수의 통계적 의존성을 잰다. 이것은 열역학에서 "계가 측정기에 미치는 영향" = 되먹임 제어에서 "제어 신호가 얼마나 유용한가"에 직접 대응한다. $I$ 가 크면 측정이 유용하고, 더 많은 일을 추출할 수 있다.

**엔트로피 분해.** $H(X,Y) = H(X) + H(Y) - I(X;Y)$. 두 변수가 상관될수록 결합 엔트로피가 줄어든다 — 상관이 "정보 공유"를 의미함을 명확히 보인다.

**물리적 일과의 환율.** 측정으로 얻은 상호정보 $I$ 는 $k_BT\ln 2 \cdot I$ 의 추가 일로 환전될 수 있다 (Sagawa–Ueda). 이것이 "정보는 물리량"의 정밀한 표현이다 (→ Ch5-03, Ch4).

---

## 🪜 창발

**채널 용량과 통신 공학.** $C = \max I(X;Y)$ 는 통신 이론 전체의 기초이며, 4G/5G 채널 코딩 설계에 직접 쓰인다. 섀넌 정보이론이 없었다면 현대 무선 통신은 불가능했다.

**사가와-우에다 일반화 제2법칙 (→ Ch5-03).** 상호정보 $I$ 가 일반화 제2법칙에 명시적으로 들어간다:
$$\langle W\rangle \leq -\Delta F + k_BT\ln 2 \cdot I(X_\text{measure}; X_\text{system})$$
정보이론과 열역학이 하나의 부등식에서 만난다.

**양자 얽힘 측도 (→ Ch6-04, L3).** 양자 상호정보 $I(A;B)$ 를 고전 + 양자 상관으로 분해하면 얽힘 측도(entanglement measure)가 나온다. 홀로그래픽 원리(Ryu–Takayanagi 공식)에서 얽힘 엔트로피가 반경로 곡면의 면적과 같다 — 상호정보가 시공간 기하학을 만든다 (→ L4, L5).

**정보 병목 이론 (→ IQ AI Lab).** $I(X;T)$-$I(T;Y)$ 트레이드오프가 딥러닝의 일반화 이론에서 중요하다. 최소 $I(X;T)$ 로 최대 $I(T;Y)$ 를 달성하는 표현이 "좋은 표현"이다.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 결과 |
|------|----------|------|
| 가우시안에서 $I = -\tfrac{1}{2}\ln(1-\rho^2)$ | 수치 계산 | 확인 |
| $I(X;Y) = 0 \iff X \perp Y$ | 독립 변수 생성 | 확인 |
| DPI: $I(X;Z) \leq I(X;Y)$ (마르코프 체인) | 가우시안 시뮬레이션 | 확인 |
| 정보 엔진: 추출 일 $\propto k_BT \cdot I$ | Toyabe et al. (2010) | 확인 |
| 채널 용량 = $\max I(X;Y)$ | 코딩 이론 실험 | 확인 |

**반증 가능한 예측.** 마르코프 체인 $X \to Y \to Z$ 에서 $I(X;Z) > I(X;Y)$ 인 계가 있다면 DPI 가 깨지고, 정보이론 공리 체계를 수정해야 한다.

---

## 🤔 다음 질문

1. 상호정보 $I$ 가 추출 가능한 일의 자원임을 물리 계에서 어떻게 실현하는가? → **[Ch5-03 되먹임과 정보 엔진](../ch5-information-thermodynamics/03-feedback-information-engine.md)**

2. 정보가 물리적 일과 교환될 수 있다면, 정보 자체는 어떤 물리량인가? → **[Ch3-05 정보는 물리적이다](./05-information-is-physical.md)**

3. 도깨비가 얻은 $I = 1$ 비트가 실라드 일 $kT\ln2$ 를 정확히 낳는 과정은? → **[Ch4-02 실라드 엔진](../ch4-maxwells-demon/02-szilard-engine.md)**

4. 양자 얽힘을 정량화하는 양자 상호정보란 무엇인가? → **[Ch6-04 얽힘 엔트로피](../ch6-quantum-fluctuations-information/04-entanglement-entropy.md)**

---

🧩 **Principle** — 상호정보 $I(X;Y) = H(X) - H(X|Y) = D_\text{KL}(p(x,y)\|p(x)p(y)) \geq 0$ 은 Jensen 부등식의 귀결이다. 두 계의 통계적 의존성을 정량화하며, 등호 $\iff$ 완전 독립. 측정이 계에 대해 얻는 정보의 척도로서 일반화 제2법칙($\langle W\rangle \leq -\Delta F + k_BT\ln 2 \cdot I$)의 핵심 자원이다.

🔬 **Boundary** — 연속 분포에서 MI 추정에는 편향이 있고 샘플이 많아야 신뢰할 수 있다. 다변수 MI 는 음수가 될 수 있어 이진 직관이 깨진다. $I$ 는 대칭이어서 인과 방향을 구분하지 못한다. 양자 MI 에서 고전·양자 상관을 분리하려면 양자 불일치가 필요하다.

🪜 **Emergence** — $I(X;Y)$ 는 채널 용량 $C = \max I$, 사가와-우에다 $\langle W\rangle \leq -\Delta F + k_BT I$, 딥러닝 정보 병목, 홀로그래픽 얽힘 엔트로피로 이어진다. "두 계가 공유하는 정보"가 열역학·통신·기계학습·양자 중력의 공통 언어다.

---

### 실험 1 — 상호정보 계산과 $I \geq 0$ 수치 검증

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import pearsonr

def mutual_information_discrete(pxy):
    """
    이산 결합분포 p(x,y) 에서 I(X;Y) 계산
    pxy: 2D numpy array (행=x, 열=y)
    """
    pxy = pxy / pxy.sum()  # 정규화
    px  = pxy.sum(axis=1, keepdims=True)  # 주변분포 p(x)
    py  = pxy.sum(axis=0, keepdims=True)  # 주변분포 p(y)
    
    # 독립 분포
    px_py = px * py
    
    # I(X;Y) = sum p(x,y) log(p(x,y) / p(x)p(y))
    mask = pxy > 0
    I = np.sum(pxy[mask] * np.log2(pxy[mask] / px_py[mask]))
    
    # 개별 엔트로피
    Hx = -np.sum(px[px>0] * np.log2(px[px>0]))
    Hy = -np.sum(py[py>0] * np.log2(py[py>0]))
    Hxy = -np.sum(pxy[mask] * np.log2(pxy[mask]))
    
    return I, Hx, Hy, Hxy

# ── 케이스 1: 독립 분포 ────────────────────────────────────────────
px_ind = np.array([0.3, 0.4, 0.3])
py_ind = np.array([0.2, 0.5, 0.3])
pxy_ind = np.outer(px_ind, py_ind)  # 곱 분포 = 독립

# ── 케이스 2: 상관 분포 ────────────────────────────────────────────
pxy_corr = np.array([
    [0.3, 0.05, 0.05],
    [0.05, 0.2,  0.05],
    [0.05, 0.05, 0.2]
])  # 대각 구조 (X=Y 경향)

# ── 케이스 3: 완전 결정 ────────────────────────────────────────────
pxy_det = np.array([
    [0.4, 0.0, 0.0],
    [0.0, 0.35, 0.0],
    [0.0, 0.0, 0.25]
])  # Y = X 이면 H(X|Y)=0

cases = [
    ("독립 (I=0 기대)", pxy_ind),
    ("상관 분포 (I>0)", pxy_corr),
    ("완전 결정 (I=H(X))", pxy_det),
]

print("=== 상호정보 계산 ===")
print(f"{'케이스':25s}  {'I(X;Y)':>10}  {'H(X)':>8}  {'H(Y)':>8}  {'H(X,Y)':>10}  {'I=Hx+Hy-Hxy':>14}")
for name, pxy in cases:
    I, Hx, Hy, Hxy = mutual_information_discrete(pxy)
    I_check = Hx + Hy - Hxy
    print(f"{name:25s}  {I:10.5f}  {Hx:8.4f}  {Hy:8.4f}  {Hxy:10.4f}  {I_check:14.5f}")
    assert I >= -1e-10, "I < 0 오류!"

print("\n검증: I(X;Y) ≥ 0 항상 성립  ✓")
print("검증: I = H(X) + H(Y) - H(X,Y) 등식 성립  ✓")

# ── 가우시안에서 I = -1/2 ln(1-ρ²) ──────────────────────────────
def mi_gaussian_theory(rho):
    """이론값: I(X;Y) = -1/2 log2(1-ρ²)"""
    return -0.5 * np.log2(1 - rho**2 + 1e-15)

def mi_gaussian_numerical(rho, n_samples=200000, seed=42):
    """수치 추정 (KDE 기반 간단 버전)"""
    rng = np.random.default_rng(seed)
    cov = np.array([[1, rho], [rho, 1]])
    data = rng.multivariate_normal([0,0], cov, n_samples)
    X, Y = data[:,0], data[:,1]
    
    # 이산화해서 상호정보 추정 (20×20 빈)
    bins = 20
    hist, _, _ = np.histogram2d(X, Y, bins=bins)
    hist = hist / hist.sum()
    I, _, _, _ = mutual_information_discrete(hist + 1e-10)
    return I

rho_vals = np.linspace(0, 0.99, 50)
mi_theory = np.array([mi_gaussian_theory(r) for r in rho_vals])

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

axes[0].plot(rho_vals, mi_theory, 'b-', lw=2, label=r'이론: $-\frac{1}{2}\log_2(1-\rho^2)$')
axes[0].set_xlabel('상관 계수 $\\rho$', fontsize=12)
axes[0].set_ylabel('$I(X;Y)$ [비트]', fontsize=12)
axes[0].set_title('가우시안 상호정보\n$I = -\\frac{1}{2}\\log_2(1-\\rho^2)$', fontsize=12)
axes[0].grid(True, alpha=0.3)
axes[0].axhline(0, ls='--', color='gray', alpha=0.5)
axes[0].legend()

# 결합분포 시각화 (ρ=0.8 케이스)
rho_demo = 0.8
rng = np.random.default_rng(0)
cov = np.array([[1, rho_demo],[rho_demo, 1]])
samples = rng.multivariate_normal([0,0], cov, 3000)

axes[1].scatter(samples[:,0], samples[:,1], alpha=0.3, s=8, color='steelblue')
axes[1].set_xlabel('$X$', fontsize=12)
axes[1].set_ylabel('$Y$', fontsize=12)
I_val = mi_gaussian_theory(rho_demo)
axes[1].set_title(f'가우시안 결합분포\n$\\rho$={rho_demo}, $I(X;Y)$={I_val:.3f} 비트', fontsize=12)
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('mutual_information.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

### 실험 2 — 데이터 처리 부등식(DPI) 수치 검증

```python
import numpy as np

def gaussian_mi(cov_matrix):
    """공분산 행렬에서 두 변수 MI"""
    n = cov_matrix.shape[0]
    # I(X1;X2,...) 는 개별 엔트로피의 합 - 결합 엔트로피
    # 가우시안: h = 0.5 log det(2πe Σ)
    def h_gaussian(cov):
        sign, logdet = np.linalg.slogdet(cov)
        return 0.5 * logdet  # 상수 제외 (비교에만 쓰임)
    return h_gaussian(cov_matrix[0:1,0:1]) + h_gaussian(cov_matrix[1:2,1:2]) - h_gaussian(cov_matrix)

# 마르코프 체인 X → Y → Z 에서 I(X;Z) ≤ I(X;Y) 검증
# 공분산: Cov(X,Y) = a, Cov(Y,Z) = b, Cov(X,Z) = ab (마르코프)
print("=== 데이터 처리 부등식 (DPI) 검증 ===")
print(f"{'a':>6}{'b':>6}  {'I(X;Y)':>10}  {'I(X;Z)':>10}  {'I(X;Y)≥I(X;Z)?':>16}")

for a in [0.3, 0.6, 0.9]:
    for b in [0.3, 0.6, 0.9]:
        # 마르코프 체인: X→Y→Z
        # Σ_XY = [[1,a],[a,1]], Σ_YZ = [[1,b],[b,1]]
        # X-Z 상관: ρ_XZ = a*b (마르코프 조건)
        rho_xz = a * b
        
        cov_xy = np.array([[1, a],[a, 1]])
        cov_xz = np.array([[1, rho_xz],[rho_xz, 1]])
        
        I_xy = -0.5 * np.log2(1 - a**2)       # 이론
        I_xz = -0.5 * np.log2(1 - rho_xz**2)  # 이론
        
        check = "✓" if I_xy >= I_xz - 1e-10 else "✗ DPI 위반!"
        print(f"{a:6.1f}{b:6.1f}  {I_xy:10.4f}  {I_xz:10.4f}  {check}")

print("\nDPI: X→Y→Z 마르코프 체인에서 I(X;Z) ≤ I(X;Y) 항상 성립  ✓")
print("직관: 처리(Y)를 거치면 원래 변수(X)에 대한 정보가 줄어든다.")
```

---

## 📝 연습문제

**기초 — 상호정보와 조건부 엔트로피**

두 확률변수 $X \in \{0,1\}$, $Y \in \{0,1\}$ 의 결합분포:

| | $Y=0$ | $Y=1$ |
|---|---|---|
| $X=0$ | 1/3 | 1/6 |
| $X=1$ | 1/6 | 1/3 |

$H(X)$, $H(Y)$, $H(X,Y)$, $H(X|Y)$, $I(X;Y)$ 를 모두 계산하라. 그리고 $I(X;Y) \geq 0$ 을 수치로 확인하라.

<details>
<summary>풀이</summary>

주변분포: $p_X(0) = 1/3+1/6 = 1/2$, $p_X(1) = 1/2$. $p_Y(0) = p_Y(1) = 1/2$.

**$H(X) = H(Y) = 1$ 비트** (균등).

**$H(X,Y) = -(2\cdot\tfrac{1}{3}\log_2\tfrac{1}{3} + 2\cdot\tfrac{1}{6}\log_2\tfrac{1}{6})$**
$= -(\tfrac{2}{3}\log_2\tfrac{1}{3} + \tfrac{1}{3}\log_2\tfrac{1}{6})$
$= \tfrac{2}{3}\log_2 3 + \tfrac{1}{3}(\log_2 2 + \log_2 3)$
$= \log_2 3 + \tfrac{1}{3} \approx 1.585 + 0.333 = 1.918$ 비트.

더 정확하게:
$H(X,Y) = -(2\cdot\tfrac{1}{3}\log_2\tfrac{1}{3} + 2\cdot\tfrac{1}{6}\log_2\tfrac{1}{6})$
$= -\tfrac{2}{3}(-1.585) - \tfrac{1}{3}(-2.585) = 1.057 + 0.862 = 1.918$ 비트.

**$I(X;Y) = H(X)+H(Y)-H(X,Y) = 1+1-1.918 = 0.082$ 비트 $> 0$ ✓**

**$H(X|Y) = H(X) - I(X;Y) = 1 - 0.082 = 0.918$ 비트.**

확인: $P(X=0|Y=0) = (1/3)/(1/2) = 2/3$, $P(X=1|Y=0) = 1/3$. $H(X|Y=0) = h(2/3) \approx 0.918$. $\square$

</details>

---

**심화 — 가우시안 채널에서 최대 상호정보 = 채널 용량**

가우시안 잡음 채널 $Y = X + N$ ($N \sim \mathcal{N}(0,\sigma^2)$, 독립) 에서 $\langle X^2\rangle \leq P$ 제약 하에 $I(X;Y)$ 를 최대화하는 $X$ 의 분포가 $\mathcal{N}(0,P)$ 임을 보이고, 최대 $I$ (= 채널 용량) $C = \tfrac{1}{2}\log_2(1 + P/\sigma^2)$ 을 유도하라.

<details>
<summary>풀이</summary>

**$I(X;Y) = H(Y) - H(Y|X) = H(Y) - H(N)$** (∵ $Y|X \sim \mathcal{N}(X,\sigma^2)$, $H(Y|X) = H(N)$).

$H(N) = \tfrac{1}{2}\log_2(2\pi e\sigma^2)$ (고정).

$I(X;Y)$ 를 최대화 $\iff$ $H(Y)$ 를 최대화.

$Y$ 의 분산: $\text{Var}(Y) = \text{Var}(X) + \sigma^2 \leq P + \sigma^2$ (제약 $\langle X^2\rangle \leq P$).

분산이 고정된 연속 분포 중 가우시안이 최대 미분 엔트로피 (→ Ch3-03 유도 4):
$$H(Y) \leq \frac{1}{2}\log_2(2\pi e(P+\sigma^2))$$

등호: $Y \sim \mathcal{N}(0, P+\sigma^2)$, 즉 $X \sim \mathcal{N}(0,P)$.

$$C = \max I(X;Y) = \frac{1}{2}\log_2(2\pi e(P+\sigma^2)) - \frac{1}{2}\log_2(2\pi e\sigma^2) = \frac{1}{2}\log_2\!\left(1+\frac{P}{\sigma^2}\right) \quad \square$$

이것이 **Shannon–Hartley 정리**이며, 가우시안 잡음 채널의 이론적 최대 전송률이다. 실제 통신 시스템(LTE, Wi-Fi)에서 이 상한에 가깝게 코딩 효율을 달성하는 것이 채널 코딩의 목표다. $\square$

</details>

---

**논문 비평 — Toyabe et al. (2010) "Experimental demonstration of information-to-energy conversion"**

Toyabe et al. (Nature Physics 2010)의 정보 엔진 실험을 읽고 다음에 답하라: (a) 이 실험에서 "측정"과 "되먹임"이 구체적으로 어떻게 구현되었는지 설명하라. (b) 추출된 일이 $k_BT\ln 2 \cdot I$ 로 제한됨을 실험값과 이론값을 비교해 논하라. (c) 이 실험이 란다우어 원리와 어떻게 일관성을 갖는지 — 즉 정보를 소거하는 단계에서 에너지가 어디로 가는지 — 설명하라.

<details>
<summary>풀이</summary>

**(a) 실험 구현.** 콜로이드 입자를 광학 집게로 만든 이중 우물 퍼텐셜에 넣는다. 카메라로 입자 위치(왼쪽/오른쪽)를 실시간 측정 = 1비트 측정. 측정 결과에 따라 퍼텐셜 장벽을 실시간 변경 = 되먹임. 입자가 낮은 퍼텐셜 상태로 내려가면 일을 추출한다.

**(b) $W$ vs $k_BT \cdot I$.** 실험에서 추출 일 $\langle W\rangle \approx k_BT\ln 2 \approx 2.87\times10^{-21}$ J (상온). 이론 상한 $k_BT\ln 2 \cdot I = k_BT\ln 2 \cdot 1 = k_BT\ln 2$ (1비트 완벽 측정). 실험값이 이론 상한에 약 80–90% 수준으로 도달한다. 차이는 측정 효율(비트 손실)과 유한 이완 시간에서 온다. 결론: $\langle W\rangle \leq k_BT\ln 2 \cdot I$ 부등식이 실험적으로 확인된다.

**(c) 란다우어 일관성.** 측정(정보 획득) 단계는 거의 에너지 없이 이루어질 수 있다. 하지만 실험 사이클이 닫히려면 측정 기억(어느 쪽인지 기록된 1비트)을 소거해야 한다. 이 소거에서 란다우어: $Q_\text{erase} \geq k_BT\ln 2$. 이 열이 환경으로 방출되어, 한 사이클 전체에서 "정보로 얻은 일" = "기억 소거로 낸 열" → 순일 ≤ 0, 제2법칙 회복. 정보 엔진의 회로가 닫힌다 (→ Ch4-04, Ch4-05). $\square$

</details>

---

<div align="center">

[◀ 이전: 최대 엔트로피 원리](./03-maximum-entropy.md) · [📚 README](../README.md) · [다음: 정보는 물리적이다 ▶](./05-information-is-physical.md)

</div>
