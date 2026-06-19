# 엔트로피 = 무지 — 볼츠만·깁스·섀넌의 한 본질

## 🎯 핵심 질문

**볼츠만, 깁스, 섀넌 세 사람이 각자 다른 맥락에서 쓴 엔트로피 공식이 왜 같은 것인가?**

$$S_B = k_B \ln W, \qquad S_G = -k_B \sum_i p_i \ln p_i, \qquad H = -\sum_i p_i \log_2 p_i$$

세 공식의 물리적 배경은 달라 보인다. 볼츠만은 기체의 거시 상태를 구현하는 미시 상태 수 $W$ 를 셌다. 깁스는 통계 앙상블의 확률 분포를 다뤘다. 섀넌은 통신 채널의 불확실성을 정량화했다. 하지만 세 식이 수치적으로 동일하다 ($k_B / \ln 2$ 의 단위 변환 제외). 이 수치적 동일성은 우연인가, 아니면 세 공식이 **같은 한 가지 — 관찰자의 무지 — 를 재는 것**이기 때문인가?

이 문서는 그 동일성을 제1원리에서 유도하고, "엔트로피 = 무질서"라는 오개념을 수술한다.

---

## 🌍 어디서 나타나나

**기체 열역학.** 이상 기체의 엔트로피 $S = Nk_B \ln V + \tfrac{3}{2}Nk_B \ln T + \text{const}$ 는 볼츠만 $\ln W$ 로 미시적으로 유도된다.

**통계 앙상블.** 정준 앙상블에서 $S_G = -k_B \sum_i p_i \ln p_i$ 는 평형 상태의 열역학 엔트로피와 동일하다.

**데이터 압축·통신.** 섀넌 $H$ 는 압축 하한이자 채널 용량의 기본 단위 (→ Ch3-01).

**블랙홀 열역학 (→ Ch5-05, L4).** 베켄슈타인–호킹 엔트로피 $S_\text{BH} = k_B A / 4 \ell_P^2$ 는 블랙홀 내부 미시 상태에 대한 외부 관찰자의 무지를 잰다. 세 공식의 논리적 후계자.

**뇌와 신경 코드.** 신경 발화 패턴의 엔트로피가 정보 전송률의 상한이다. 볼츠만·섀넌이 신경과학에서 만난다.

---

## 🔍 직관의 함정

**함정 1: "엔트로피 = 무질서"**

교과서의 단골 설명: "섞인 기체는 분리된 기체보다 무질서하므로 엔트로피가 높다." 하지만 무질서는 주관적 개념이다. 무엇이 "질서"이고 무엇이 "무질서"인지는 관찰자의 선택이다. 엔트로피는 **관찰자가 계의 미시 상태를 얼마나 모르는지**를 잰다. 두 방에 분리된 기체는 어느 방에 어느 분자가 있는지 알 수 있어 무지가 작다. 섞이면 어느 분자가 어디 있는지 모르게 되어 무지가 커진다. "무질서"보다 **"무지"** 가 정확하다.

**함정 2: "볼츠만과 깁스 엔트로피는 다른 개념이다"**

볼츠만 $S = k_B \ln W$ 는 균등분포 가정($p_i = 1/W$)이 깔린 특수 경우이고, 깁스 $S = -k_B \sum p_i \ln p_i$ 는 일반 분포에 대한 공식이다. $p_i = 1/W$ 를 깁스에 넣으면:
$$-k_B \sum_{i=1}^W \frac{1}{W}\ln\frac{1}{W} = k_B \ln W = S_B$$
볼츠만은 깁스의 특수 경우다.

**함정 3: "상수 $k_B$ 는 중요한 물리량이다"**

$k_B$ 는 단위 환산 인수다. 온도 $T$ 를 줄(joule) 단위로 재면 $k_B = 1$ 이 된다 (자연 단위계). 섀넌의 $H$ (비트)와 깁스의 $S$ (J/K) 의 차이는 단위 선택의 차이이지 물리적으로 다른 양이 아니다. $k_B / \ln 2$ 만큼 곱하면 섀넌을 열역학으로, $\ln 2 / k_B$ 를 곱하면 열역학을 섀넌으로 변환한다.

**함정 4: "엔트로피는 증가만 한다"**

제2법칙은 고립계의 총 엔트로피가 감소하지 않는다는 것이다. 부분계의 엔트로피는 감소할 수 있다 — 냉장고 안의 기체 엔트로피는 감소하지만, 냉장고 밖 환경과 합산하면 증가한다. 국소 엔트로피 감소는 정보(측정·되먹임)로도 달성할 수 있어 도깨비 논쟁의 핵심이 된다 (→ Ch4).

---

## ⚙️ 제1원리 유도

### 유도 1: 볼츠만 → 깁스 — 등확률 가정 제거

**목표:** $S_B = k_B \ln W$ 가 균등분포 가정에서 나왔음을 명시하고, 이를 일반화해 $S_G$ 를 얻는다.

**설정.** 계가 $n$ 개의 미시 상태 $\{1, \ldots, n\}$ 를 가지며, 상태 $i$ 의 확률이 $p_i$ 이다.

볼츠만의 원 논문(1877)의 핵심 아이디어: $N$ 개의 복사본(앙상블)을 만들면, 상태 $i$ 는 $N p_i$ 번 나타난다. 이 분포를 구현하는 앙상블 배열의 수:

$$\Omega(N; p_1, \ldots, p_n) = \frac{N!}{\prod_i (N p_i)!}$$

스털링 근사 ($\ln m! \approx m \ln m - m$, $m \gg 1$):

$$\ln \Omega \approx N\ln N - N - \sum_i (N p_i \ln(N p_i) - N p_i)$$
$$= N\ln N - \sum_i N p_i \ln(N p_i) = N\ln N - \sum_i N p_i (\ln N + \ln p_i)$$
$$= N\ln N - N\ln N \underbrace{\sum_i p_i}_{=1} - N\sum_i p_i \ln p_i = -N\sum_i p_i \ln p_i$$

따라서 복사본 당 엔트로피:
$$s \equiv \frac{\ln \Omega}{N} = -\sum_i p_i \ln p_i$$

$k_B$ 를 곱해 열역학 단위로 변환:
$$S_G = k_B s = -k_B \sum_i p_i \ln p_i \quad \square$$

균등분포 $p_i = 1/W$ 이면: $S_G = k_B \ln W = S_B$. 볼츠만은 깁스의 특수 경우. $\square$

---

### 유도 2: 깁스 → 섀넌 — 단위 환산

**목표:** 깁스와 섀넌이 단위 상수만 다름을 보인다.

자연 로그 vs 이진 로그:
$$H = -\sum_i p_i \log_2 p_i = -\sum_i p_i \frac{\ln p_i}{\ln 2} = \frac{1}{\ln 2}\left(-\sum_i p_i \ln p_i\right) = \frac{S_G}{k_B \ln 2}$$

따라서:
$$S_G = k_B \ln 2 \cdot H \qquad \Leftrightarrow \qquad H = \frac{S_G}{k_B \ln 2} \quad \square$$

상온 ($T = 300\,\text{K}$) 에서 $k_B T \ln 2 \approx 2.87 \times 10^{-21}\,\text{J}$ = 0.018 eV = 란다우어 한계 (→ Ch4-04, Ch5-02).

---

### 유도 3: 볼츠만 엔트로피를 정보이론으로 해석

**미시 상태와 무지.** 계가 거시 상태 $M$ 에 있을 때, 실제 미시 상태 $\mu$ 는 $W_M$ 가지 중 하나다. 관찰자가 거시 상태만 알고 미시 상태를 모른다면, 상태 $\mu$ 에 대한 무지:

$$I_\mu = -\log_2 \frac{1}{W_M} = \log_2 W_M \quad [\text{비트}]$$

섀넌 엔트로피 (균등):
$$H = \log_2 W_M$$

따라서:
$$S_B = k_B \ln W_M = k_B \ln 2 \cdot H$$

**해석:** 볼츠만 엔트로피는 거시 상태만 아는 관찰자가 계의 미시 상태에 대해 갖는 무지의 양 (비트 단위) 에 $k_B \ln 2$ 를 곱한 것이다. $\square$

---

### 유도 4: 열역학 제2법칙은 무지의 증가다

**설정.** 고립계의 미시 동역학은 해밀턴적(Hamiltonian)이므로 위상공간 부피가 보존된다(리우빌 정리). 그런데 왜 거시적으로 엔트로피가 증가하는가?

**답.** 우리가 **거시 변수만 관측**하기 때문이다.

설명:
- $t=0$: 계가 거시 상태 $M_0$ 에 있고, $W_0$ 개의 미시 상태가 가능하다. $S_0 = k_B \ln W_0$.
- $t>0$: 미시 동역학이 전개된다. 위상공간 부피는 $W_0$ 로 보존되지만, 이 부피가 여러 거시 상태 $M_1, M_2, \ldots$ 에 걸쳐 퍼진다.
- 관찰자는 거시 상태 $M_1$ 을 본다: $W_1 > W_0$ (퍼졌으므로). $S_1 = k_B \ln W_1 > S_0$.

핵심: **미시 상태의 수는 변하지 않는다. 우리가 거시 관측만 하기 때문에, 관찰자의 무지가 커지는 것이 엔트로피 증가처럼 보인다.** $\square$

이것이 Jaynes (1957) 의 통찰이다: 제2법칙은 미시 역학의 결과가 아니라, 관찰자가 거시 변수만 알고 있다는 *인식론적 한계*에서 나온다.

---

### 유도 5: 비불록 엔트로피(볼츠만 $H$ 정리)

볼츠만의 $H$ 정리: 이상 기체에서 분포함수 $f(\mathbf{v}, t)$ 에 대해:

$$H_B(t) \equiv \int f \ln f\, d^3v$$

볼츠만 방정식에서 $dH_B/dt \leq 0$ (단조 감소). 따라서 $S_B = -k_B H_B$ 는 단조 증가 → 제2법칙.

하지만 $H$ 정리는 분자 혼돈 가정(Stosszahlansatz) 을 전제한다. 이 가정이 **관찰자가 두 충돌 분자 사이의 상관을 무시**하는 것이다. 즉, $H$ 정리 역시 관찰자의 무지 가정에 기반한다. $\square$

---

## 🧪 실험·관측 증거

**실험 1 — 기체 혼합 엔트로피.** 서로 다른 이상 기체 두 가지를 섞을 때 엔트로피 증가:
$$\Delta S_\text{mix} = -Nk_B (x\ln x + (1-x)\ln(1-x)) = Nk_B \ln 2 \cdot H(x)$$
$x = 1/2$ (동몰수)에서 최대 $\Delta S_\text{mix} = Nk_B \ln 2$. 섀넌 엔트로피 $H = 1$ 비트와 정확히 대응. 실험적으로 $\Delta S_\text{mix}$ 는 비열 측정으로 직접 확인된다.

**실험 2 — 맥스웰 속도 분포.** 이상 기체의 평형 속도 분포 $f \propto e^{-mv^2/2k_BT}$ 를 깁스 공식에 넣으면 이상 기체 엔트로피를 재현한다. 이 분포는 Ch3-03에서 최대 엔트로피 원리로도 유도된다 (→ Ch3-03).

**실험 3 — 양자 통계와 엔트로피.** 페르미-디랙 또는 보즈-아인슈타인 분포를 깁스 공식에 적용하면 퀀텀 기체의 열용량·엔트로피가 재현된다. 저온에서 고전(볼츠만) 결과와 달라지는 양이 정확히 측정된다 (He-4의 초유체 전이, 전자 기체의 열용량 $\propto T$ — 모두 깁스 엔트로피로 계산).

**실험 4 — 란다우어 한계 검증 (Bérut et al., 2012).** 1비트를 지울 때 방출 열 $Q \geq k_B T \ln 2$ 를 나노 구슬-광학 집게 시스템에서 측정. $k_B T \ln 2 \approx 2.87 \times 10^{-21}$ J 의 열이 방출됨을 확인. 깁스–섀넌 통일이 에너지 단위로 검증된 순간 (→ Ch4-04).

---

## 🔬 경계

**경계 1: 깁스 역설.** 동종 기체 두 가지를 섞으면 $\Delta S_\text{mix} = 0$ 이어야 하는데(거시적으로 변화 없음), 고전 볼츠만이 $Nk_B \ln 2 > 0$ 을 예측하는 문제. 해결: 동종 입자는 **구별 불가능** 하므로 $W$ 계산 시 $N!$ 로 나눈다(기브스 인수). 이것이 "무지" 해석을 지지한다: 동종 분자를 바꿔도 물리적으로 새 상태가 아니므로 무지가 변하지 않는다.

**경계 2: 시간 역전 대칭.** 미시 해밀턴 동역학은 시간 역전 대칭이다. 그런데 엔트로피는 왜 단방향으로만 증가하는가? 볼츠만의 $H$ 정리는 분자 혼돈 가정(상관 무시)으로 시간 비대칭을 도입한다. 이것은 기술적 가정이지 미시 역학의 결과가 아니다 (→ arrow-of-time).

**경계 3: 비평형 상태.** 깁스 $S = -k_B\sum p_i \ln p_i$ 는 평형 분포 $\{p_i\}$ 에 대해 잘 정의된다. 비평형 상태에서는 확률 흐름이 있고, 엔트로피 생성률 $\dot\sigma \geq 0$ 로 확장되어야 한다 (확률 열역학, stochastic thermodynamics). 세밀균형이 깨진 계에서 $S$ 의 정의 자체가 모호해진다.

**경계 4: 양자 얽힘.** 얽힘 상태에서 부분계의 깁스·섀넌 엔트로피는 고전 혼합 상태에서의 무지와 다른 의미를 갖는다. 순수 상태에서도 $S_A > 0$ 가 가능하다 (→ Ch6-04, L3 quantum-information).

---

## 🧬 횡단 원리

**공통 구조: 앙상블 평균.** 세 공식 모두 **확률 분포 $\{p_i\}$ 에 대한 로그 확률의 기댓값** 이다. 이 공통 구조가 통계역학·정보이론·열역학을 묶는다.

**로그의 역할.** 독립 계의 합성에서 엔트로피가 더해지도록(상가성) 로그가 필수다 (→ Ch3-01). 이 상가성은 열역학의 광역성(extensive property)에 대응한다.

**최대 엔트로피 = 편향 없음.** 아는 제약(에너지 평균, 입자 수 등)만 걸고 나머지는 최대 엔트로피가 되도록 분포를 고르면 정준·대정준 분포가 나온다 (→ Ch3-03). "무지를 최소화하는 추가 가정 없이 추론하라" — 이것이 최대 엔트로피 원리다.

---

## 🪜 창발

**폰 노이만 엔트로피 (→ Ch6-03).** 밀도 행렬 $\rho$ 에 대해:
$$S_\text{vN} = -k_B \text{Tr}(\rho \ln \rho) = -k_B \sum_i \lambda_i \ln \lambda_i$$
($\lambda_i$: $\rho$의 고유값). 이것은 깁스 공식의 양자 일반화다. 순수 상태($\rho = |\psi\rangle\langle\psi|$)에서 $S_\text{vN} = 0$ — 완전히 알고 있으므로 무지 없음. 혼합 상태에서 $S_\text{vN} > 0$ — 양자 불확정성에 의한 무지.

**얽힘 엔트로피 (→ Ch6-04, L3).** 얽힘 상태 $|\Psi_{AB}\rangle$ 에서 부분계 $A$ 의 엔트로피:
$$S_A = -k_B \text{Tr}(\rho_A \ln \rho_A) > 0$$
순수 상태에서도 $S_A > 0$: 부분계에 대한 무지는 고전적 무지가 아닌 **양자 얽힘에 의한 본질적 무지**다. 이것이 "엔트로피 = 무지" 해석이 양자 영역에서 더 깊어지는 곳이다.

**베켄슈타인–호킹 엔트로피 (→ Ch5-05, L4).** 블랙홀 표면적 $A$ 에 비례하는 엔트로피:
$$S_\text{BH} = \frac{k_B A}{4 \ell_P^2}$$
이것은 외부 관찰자가 사건 지평선 너머에 대해 갖는 무지다. 볼츠만–깁스–섀넌 통일의 궁극적 창발.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 결과 |
|------|----------|------|
| 기체 혼합: $\Delta S = -Nk_B\sum x_i\ln x_i$ | 비열 측정 | 확인 |
| 균등분포의 $S_B = k_B \ln W$ | 볼츠만 계산 vs 열역학 | 확인 |
| 동종 입자 혼합: $\Delta S = 0$ | 기브스 인수 포함 후 | 확인 |
| 란다우어: $Q \geq k_B T \ln 2$ = $k_B \ln 2 \cdot 1\text{ 비트}$ | Bérut et al. (2012) | 확인 |
| 양자 얽힘 상태: $S_A > 0$ (순수 상태에서도) | 벨 실험 | 확인 |

**반증 가능한 예측.** 두 개의 거시적으로 구별 불가능한 계를 섞을 때 $\Delta S > 0$ 가 측정된다면 기브스 인수와 깁스 역설 해결이 틀렸다는 신호다. 실제로는 항상 $\Delta S = 0$ 이 확인된다.

---

## 🤔 다음 질문

1. "아는 제약만 걸고 나머지는 최대 엔트로피" — 이 원리가 정준분포를 어떻게 라그랑주 승수로 도출하는가? → **[Ch3-03 최대 엔트로피 원리](./03-maximum-entropy.md)**

2. 두 계가 공유하는 정보량 $I(X;Y)$ 는 엔트로피의 언어로 어떻게 쓰이는가? → **[Ch3-04 상호정보와 상관](./04-mutual-information.md)**

3. 엔트로피 = 무지라면, 무지를 지우는(정보를 소거하는) 데 에너지 비용이 있는가? → **[Ch3-05 정보는 물리적이다](./05-information-is-physical.md)**

4. 엔트로피의 증가 방향이 곧 시간의 화살인가 — 비가역성의 통계역학적 기원은? → **[arrow-of-time-distilled](https://github.com/iq-ai-lab)**

---

🧩 **Principle** — 볼츠만 $S_B = k_B \ln W$, 깁스 $S_G = -k_B\sum p_i \ln p_i$, 섀넌 $H = -\sum p_i \log_2 p_i$ 는 세 공식이 아닌 **한 가지 물리량의 세 가지 표현**이다: 관찰자가 계의 미시 상태에 대해 갖는 무지의 양. $k_B$ 는 단위 환산 상수, $\ln 2$ 는 비트↔나트 변환 상수다.

🔬 **Boundary** — 이 통일은 (i) 고전 확률론의 영역, (ii) 독립 미시 상태의 존재를 가정할 때 성립한다. 양자 얽힘에서 부분계 엔트로피는 고전 무지와 다른 의미를 갖고, 비평형 상태에서 엔트로피 정의 자체가 모호해진다. 블랙홀 엔트로피는 면적에 비례해 체적 무지를 초월한다.

🪜 **Emergence** — 볼츠만–깁스–섀넌의 "무지"가 양자 영역에서 폰 노이만 엔트로피·얽힘 엔트로피로, 중력 영역에서 베켄슈타인–호킹 엔트로피로, 정보이론에서 란다우어 에너지 비용으로 이어진다. "엔트로피 = 무지" 가 물리의 모든 스케일에 관통한다.

---

### 실험 1 — 세 엔트로피의 수치적 통일 검증

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import entropy as scipy_entropy

# ── 세 엔트로피 공식 구현 ─────────────────────────────────────────
kB = 1.380649e-23  # [J/K]

def S_boltzmann(W):
    """S_B = k_B ln W  (균등분포 가정)"""
    return kB * np.log(W)

def S_gibbs(probs):
    """S_G = -k_B sum p_i ln p_i"""
    p = np.asarray(probs, dtype=float)
    p = p[p > 0]
    return -kB * np.sum(p * np.log(p))

def H_shannon(probs):
    """H = -sum p_i log2 p_i  [비트]"""
    p = np.asarray(probs, dtype=float)
    p = p[p > 0]
    return -np.sum(p * np.log2(p))

# ── 검증 1: 볼츠만 = 깁스 (균등분포) ─────────────────────────────
print("=== 볼츠만 = 깁스 (균등분포) ===")
for W in [2, 4, 8, 16, 32, 100]:
    p_uniform = np.ones(W) / W
    SB = S_boltzmann(W)
    SG = S_gibbs(p_uniform)
    H  = H_shannon(p_uniform)
    ratio = SG / (kB * np.log(2) * H)  # S_G / (k_B ln2 · H) 는 1이어야 함
    print(f"W={W:4d}: S_B={SB/kB:.4f} k_B,  S_G/k_B={SG/kB:.4f},  H={H:.4f} bit,  S_G/(k_B ln2 H)={ratio:.6f}")

print()
print("=== 깁스 ↔ 섀넌 환산: S_G = k_B ln2 · H ===")
test_distributions = [
    ("균등 2분포", [0.5, 0.5]),
    ("균등 4분포", [0.25]*4),
    ("편향 분포", [0.7, 0.2, 0.05, 0.05]),
    ("극단 분포", [0.99, 0.005, 0.005]),
]
for name, p in test_distributions:
    SG = S_gibbs(p)
    H  = H_shannon(p)
    predicted_SG = kB * np.log(2) * H
    print(f"{name:15s}: H={H:.4f} bit,  S_G={SG/kB:.4f} k_B,  k_B·ln2·H/k_B={predicted_SG/kB:.4f}  (오차: {abs(SG-predicted_SG)/kB:.2e})")

# ── 검증 2: 기체 혼합 엔트로피 ────────────────────────────────────
print("\n=== 기체 혼합 엔트로피 ΔS_mix = -Nk_B Σ x_i ln x_i ===")
N = 1000  # 분자 수 (단위)
x_vals = np.linspace(0.01, 0.99, 200)
dS_mix_theory = np.array([-N * kB * (x*np.log(x) + (1-x)*np.log(1-x)) for x in x_vals])
dS_mix_shannon = N * kB * np.log(2) * np.array([H_shannon([x, 1-x]) for x in x_vals])

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

axes[0].plot(x_vals, dS_mix_theory / (N * kB), 'b-', lw=2, label=r'$-\sum x_i \ln x_i$ (깁스)')
axes[0].plot(x_vals, dS_mix_shannon / (N * kB), 'r--', lw=2, label=r'$\ln 2 \cdot H(x)$ (섀넌 환산)')
axes[0].set_xlabel('몰 분율 $x$', fontsize=12)
axes[0].set_ylabel(r'$\Delta S_{\rm mix} / Nk_B$', fontsize=12)
axes[0].set_title('기체 혼합 엔트로피\n깁스 = 섀넌 (단위 환산)', fontsize=12)
axes[0].legend()
axes[0].grid(True, alpha=0.3)
axes[0].axvline(0.5, ls='--', color='gray', alpha=0.5)
axes[0].axhline(np.log(2), ls=':', color='gray', alpha=0.5,
                label=f'최대 = ln2 ≈ {np.log(2):.3f}')

# 세 엔트로피 비교 바 차트
n_vals = [2, 4, 8, 16, 32]
H_vals = [np.log2(n) for n in n_vals]
SG_vals = [kB * np.log(n) / kB for n in n_vals]  # k_B 단위
SB_vals = [np.log(n) for n in n_vals]               # k_B 단위

x_pos = np.arange(len(n_vals))
w = 0.25
axes[1].bar(x_pos - w, H_vals, w, label='$H$ [비트]', color='steelblue', alpha=0.8)
axes[1].bar(x_pos,     SG_vals, w, label='$S_G / k_B$ [nat]', color='tomato', alpha=0.8)
axes[1].bar(x_pos + w, SB_vals, w, label='$S_B / k_B = \\ln W$', color='green', alpha=0.8, linestyle='--')
axes[1].set_xticks(x_pos)
axes[1].set_xticklabels([f'W={n}' for n in n_vals])
axes[1].set_ylabel('값 (로그 스케일)', fontsize=11)
axes[1].set_title('세 엔트로피 비교 (균등분포)\n비트·나트 단위 차이만', fontsize=11)
axes[1].legend(fontsize=9)
axes[1].grid(True, alpha=0.3, axis='y')

plt.tight_layout()
plt.savefig('entropy_unification.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

### 실험 2 — 스털링 근사와 앙상블 엔트로피의 수렴

```python
import numpy as np

# 스털링 근사: ln(n!) ≈ n ln n - n
# 앙상블에서 S_G 유도를 수치로 확인

def stirling_log_factorial(n):
    """스털링 근사: ln(n!) ≈ n ln n - n"""
    if n == 0:
        return 0.0
    return n * np.log(n) - n  # n ≥ 1

def log_multinomial_exact(N, ns):
    """ln(N! / prod(n_i!)) 정확값"""
    import math
    return math.lgamma(N+1) - sum(math.lgamma(ni+1) for ni in ns)

def log_multinomial_stirling(N, probs):
    """스털링 근사로 ln Ω / N = -sum p ln p"""
    ps = np.array(probs)
    return -np.sum(ps[ps>0] * np.log(ps[ps>0]))  # 복사본당 근사값

print("=== 스털링 근사 수렴 검증: ln Ω / N → -sum p ln p ===")
print(f"{'N':>8}  {'ln Ω / N (정확)':>20}  {'-Σp ln p (근사)':>20}  {'오차(%)':>10}")

probs = [0.5, 0.3, 0.2]
s_approx = log_multinomial_stirling(1, probs)  # = -sum p ln p

for N_exp in range(1, 6):
    N = 10**N_exp
    ns = [int(N * p) for p in probs]
    ns[-1] = N - sum(ns[:-1])  # 반올림 오차 수정
    
    log_omega = log_multinomial_exact(N, ns)
    per_copy = log_omega / N
    error = abs(per_copy - s_approx) / s_approx * 100
    print(f"{N:>8d}  {per_copy:>20.6f}  {s_approx:>20.6f}  {error:>10.4f}%")

print(f"\n이론값 -Σp ln p = {s_approx:.6f}")
print("N 이 클수록 스털링 근사가 정확해져 깁스 공식으로 수렴한다.")
print(f"볼츠만→깁스 도출 검증 완료: S_G = k_B × (-Σp ln p)  ✓")
```

---

## 📝 연습문제

**기초 — 볼츠만과 깁스의 동치 확인**

4개의 미시 상태를 가진 계에서 확률 분포가 (a) 균등: $p_i = 1/4$, (b) 편향: $p = (1/2, 1/4, 1/8, 1/8)$ 인 두 경우에 대해 볼츠만 공식(경우 a만)과 깁스 공식을 각각 적용하여 $S/k_B$ 를 계산하라. 또한 섀넌 엔트로피 $H$ 와의 관계를 $k_B \ln 2 \cdot H = S_G$ 로 확인하라.

<details>
<summary>풀이</summary>

**(a) 균등분포 $p_i = 1/4$, $W=4$:**

- 볼츠만: $S_B = k_B \ln 4 = 2 k_B \ln 2 \approx 1.386 k_B$
- 깁스: $S_G = -k_B \cdot 4 \cdot \tfrac{1}{4}\ln\tfrac{1}{4} = k_B \ln 4 = 2k_B\ln2 \approx 1.386 k_B$
- 섀넌: $H = \log_2 4 = 2$ 비트
- 확인: $k_B \ln 2 \cdot H = 2 k_B \ln 2 = S_G$ ✓

**(b) 편향 분포 $p = (1/2, 1/4, 1/8, 1/8)$:**

- 깁스: $S_G = -k_B[\tfrac{1}{2}\ln\tfrac{1}{2} + \tfrac{1}{4}\ln\tfrac{1}{4} + 2\cdot\tfrac{1}{8}\ln\tfrac{1}{8}]$
  $= k_B[\tfrac{1}{2}\ln2 + \tfrac{1}{4}\cdot2\ln2 + 2\cdot\tfrac{1}{8}\cdot3\ln2]$
  $= k_B\ln2[\tfrac{1}{2} + \tfrac{1}{2} + \tfrac{3}{4}] = \tfrac{7}{4}k_B\ln2 \approx 1.213 k_B$
- 섀넌: $H = \tfrac{1}{2}\cdot1 + \tfrac{1}{4}\cdot2 + \tfrac{1}{8}\cdot3 + \tfrac{1}{8}\cdot3 = \tfrac{7}{4}$ 비트
- 확인: $k_B \ln 2 \cdot H = \tfrac{7}{4} k_B \ln 2 = S_G$ ✓

비교: 균등분포 $S/k_B = 2\ln2 \approx 1.386$, 편향 분포 $S/k_B = \tfrac{7}{4}\ln2 \approx 1.213$. 균등분포가 최대 엔트로피. $\square$

</details>

---

**심화 — 스털링 근사로 깁스 공식 도출**

$N$ 개 복사본 앙상블에서 상태 $i$ 가 $N p_i$ 번 나타난다. 앙상블 배열 수 $\Omega = N! / \prod_i (Np_i)!$ 에 스털링 근사 $\ln n! \approx n\ln n - n$ 을 적용해 $\ln\Omega / N = -\sum_i p_i \ln p_i$ 를 단계별로 유도하라. 그리고 이 유도에서 $N \to \infty$ 극한이 필요한 이유를 설명하라.

<details>
<summary>풀이</summary>

$$\ln\Omega = \ln N! - \sum_i \ln(Np_i)!$$

스털링 적용:
$$\approx (N\ln N - N) - \sum_i (Np_i \ln(Np_i) - Np_i)$$
$$= N\ln N - N - \sum_i Np_i(\ln N + \ln p_i) + N\sum_i p_i$$
$$= N\ln N - N - N\ln N\underbrace{\sum_i p_i}_{=1} - N\sum_i p_i\ln p_i + N$$
$$= -N\sum_i p_i \ln p_i$$

따라서 $\ln\Omega / N = -\sum_i p_i \ln p_i = S_G / k_B$.

**$N \to \infty$ 이 필요한 이유:** 스털링 근사 $\ln n! \approx n\ln n - n$ 의 상대 오차는 $O(1/n)$ 이다. $N p_i \gg 1$ (즉 $N \to \infty$) 이어야 각 항의 근사가 유효하다. 유한 $N$ 에서는 이산성 효과가 있어 근사가 약간 틀린다 (실험 2에서 수치 확인). 즉 **열역학 극한 $N \to \infty$ 에서 깁스 공식이 정확하게 성립**한다. $\square$

</details>

---

**논문 비평 — Jaynes (1957) "Information Theory and Statistical Mechanics"**

Jaynes (1957) 의 논문 핵심 주장을 읽고 다음에 답하라: (a) Jaynes 가 깁스 엔트로피를 "주관적"이라고 하는 이유는 무엇이며, 이것이 엔트로피의 물리성과 어떻게 공존하는가? (b) "통계역학 = 추론" 이라는 Jaynes 의 관점에서 분배함수 $Z = \sum_i e^{-\beta E_i}$ 는 어떤 역할을 하는가? (c) 이 관점에 대한 비판(엔트로피의 주관성 논쟁)을 요약하고, 본인의 입장을 물리적 근거를 들어 정당화하라.

<details>
<summary>풀이</summary>

**(a) 주관적 엔트로피와 물리성.** Jaynes 는 $S = -k_B\sum p_i \ln p_i$ 에서 $\{p_i\}$ 가 **관찰자가 갖는 정보**에 의존한다는 점에서 주관적이라 한다. 같은 계에 대해 더 많이 아는 관찰자는 더 낮은 $S$ 를 할당한다. 하지만 이것이 물리성과 모순되지 않는다: 측정 가능한 물리량(압력, 온도, 일)은 거시 제약이 주어졌을 때 $S$ 를 최대화하는 분포 $\{p_i\}$ 로 계산하면 실험값과 일치한다. 즉 $S$ 는 "주어진 정보 아래의 최선의 추론" 이고, 그 추론이 실험적으로 검증된다.

**(b) 분배함수 = 추론의 정규화 상수.** 최대 엔트로피 원리(Ch3-03)에서 $p_i \propto e^{-\beta E_i}$ 를 구하면, 정규화 조건 $\sum_i p_i = 1$ 에서 $Z = \sum_i e^{-\beta E_i}$ 가 자동으로 나타난다. $Z$ 는 열역학 퍼텐셜 $F = -k_BT\ln Z$ 를 낳는다. Jaynes 의 관점: $Z$ 는 미시 역학의 결과가 아니라 **에너지 평균 제약을 가진 추론 문제의 라그랑주 정규화 인수**다.

**(c) 비판과 반론.** 비판: 엔트로피가 관찰자 의존적이면 제2법칙은 물리 법칙이 아니라 논리 법칙인가? 반론: 제2법칙은 **거시 관측자가 거시 변수만 알 때** 성립한다. 거시 관측자의 무지가 증가하는 방향이 곧 시간의 화살이다. 주관적 해석과 객관적 열역학 법칙은 "관찰자의 수준"을 고정하면 동치다. 실험적으로: 란다우어 (Ch4-04) 가 1비트 소거 시 $k_BT\ln 2$ 열을 실측함으로써, 정보의 무지를 지우는 것이 실제 에너지 비용을 낳는다는 것을 확인했다. 엔트로피 = 무지 = 물리량. $\square$

</details>

---

<div align="center">

[◀ 이전: 섀넌 엔트로피](./01-shannon-entropy.md) · [📚 README](../README.md) · [다음: 최대 엔트로피 원리 ▶](./03-maximum-entropy.md)

</div>
