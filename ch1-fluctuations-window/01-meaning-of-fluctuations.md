# 요동의 의미: 평형은 정적이 아니다

> *"진자가 멈추면 '평형'이라 부른다. 하지만 멈춘 진자도 원자 수준에서는 끊임없이 흔들리고 있다. 그 떨림이 바로 열이고, 그 세기가 곧 온도다."*

---

## 🎯 핵심 질문

**평형 상태의 거시량 $A$ 는 정말로 고정된 값 $\langle A \rangle$ 을 갖는가?**

직관적 대답은 "그렇다"이다. 열역학 교과서는 평형을 "상태함수가 시간에 무관한 상태"로 정의하고, 온도·압력·부피 같은 거시량이 날카로운 값을 갖는다고 가르친다. 그러나 이 대답은 반만 맞다.

정밀하게 말하면: **평형에서 거시량은 $\langle A \rangle$ 라는 앙상블 평균값을 가지지만, 임의의 순간 측정값 $A(t)$ 는 그 둘레에서 끊임없이 요동(fluctuation)한다.** 요동의 크기는 $\langle \delta A^2 \rangle = \langle (A - \langle A \rangle)^2 \rangle$ 로 정량화되며, 이 분산이 영으로 사라지지 않는 한 "평형 = 정적"은 오해다.

이 문서는 세 질문에 답한다:
1. 왜 평형에서도 거시량이 요동하는가?
2. 그 요동의 크기 $\langle \delta A^2 \rangle$ 는 어떻게 결정되는가?
3. 요동은 어떻게 미시적 자유도(원자, 분자)를 드러내는 창문이 되는가?

---

## 🌍 어디서 나타나나

요동은 자연 어디에나 있다. 몇 가지 구체적 장면을 살펴보자.

**이상기체의 압력 요동.** 방 안의 공기를 생각하자. 벽에 가해지는 압력은 $N \sim 10^{25}$ 개 분자의 충돌로 만들어진다. 평균 압력 $\langle P \rangle$ 는 잘 정의되지만, 순간 순간 실제 압력은 $\langle P \rangle$ 위아래로 요동한다. 상대 요동은 $\delta P / \langle P \rangle \sim 1/\sqrt{N} \sim 10^{-12}$ 로 무시해도 좋지만, 나노스케일 용기 ($N \sim 10^3$) 에서는 $\sim 3\%$ 에 달한다.

**전기 저항의 존슨 잡음.** 실온에서 저항 $R$ 에는 전류가 흐르지 않아도 열잡음 전압 $\langle V^2 \rangle = 4kTR\Delta f$ 가 발생한다(→ Ch2-04). 이 잡음이 정밀 측정의 근본 한계다.

**생체 분자 모터.** 단백질 키네신은 ATP 1분자의 에너지 $\approx 20\,kT$ 로 8 nm 를 이동한다. 열 요동 에너지 $kT$ 가 분자 모터의 작동 에너지와 같은 자릿수이므로, 요동이 생체 기계의 작동 방식을 근본적으로 바꾼다. "열 요동 = 잡음"이 아니라 "열 요동 = 작동 원리"가 된다.

**임계점 근방의 밀도 요동.** 물이 임계점($T_c = 647\,\text{K}$, $P_c = 22\,\text{MPa}$) 근방에 있을 때, 밀도 요동의 상관 길이 $\xi$ 가 수백 나노미터로 성장한다. 빛 파장과 맞먹는 요동이 가시광선을 산란시키는 임계 단백화(critical opalescence) 현상이 나타난다.

**주가·기후·신경 활동.** 평형계가 아닌 비평형 복잡계에서도 요동은 핵심 역할을 한다. 그러나 이 문서는 평형 요동에 집중하고, 비평형으로의 확장은 (→ arrow-of-time-distilled) 에서 다룬다.

---

## 🔍 직관의 함정

**함정 1: "평형 = 정적, 요동은 예외"**

열역학의 거시적 언어는 "상태함수"라는 개념을 사용하며, 이는 "평형에서 계는 단 하나의 상태에 있다"는 인상을 준다. 그러나 통계역학의 언어로 말하면, 계는 앙상블의 수많은 미시상태(microstate)를 끊임없이 방문하고 있으며, 우리가 측정하는 값은 그 앙상블 평균일 뿐이다. 요동은 예외가 아니라 **평형의 본질적 구조**다.

**함정 2: "분산 $\langle \delta A^2 \rangle$ 은 늘 작다"**

거시계($N \to \infty$)에서 상대 요동 $\sqrt{\langle \delta A^2 \rangle}/\langle A \rangle \propto 1/\sqrt{N}$ 은 영으로 수렴한다. 이 극한에서 열역학 기술이 성립한다. 그러나 **임계점·나노계·생체 분자** 에서는 이 스케일 인수가 적용되지 않아 요동이 지배적이 된다(→ 04-scale-of-fluctuations.md).

**함정 3: "요동은 측정 오차"**

요동을 실험적 부정확성과 혼동하는 경우가 많다. 그러나 존슨 잡음이나 분자 모터의 열 요동은 **물리적 요동**으로, 측정 장치를 개선해도 사라지지 않는다. $kT$ 에 비례하므로 온도를 낮추지 않는 한 근본적으로 제거 불가능하다.

**함정 4: "요동은 단지 귀찮은 잡음"**

이 레포의 핵심 주제 중 하나는 **요동이 정보를 담고 있다**는 것이다. 브라운 운동의 요동에서 볼츠만 상수를 측정하고(페랭), 전압 요동에서 저항 값을 추론하며(존슨-나이퀴스트), 열용량 요동에서 에너지 준위 간격을 알 수 있다. 요동은 미시 세계를 들여다보는 창문이다.

---

## ⚙️ 제1원리 유도

### 유도 1: 정준 앙상블에서 에너지 요동

계가 온도 $T$ 의 열조(heat reservoir)와 접촉한 정준 앙상블(canonical ensemble)에 있다고 하자. 에너지 $E_i$ 를 가지는 미시상태 $i$ 의 확률은 볼츠만 분포다:

$$p_i = \frac{e^{-E_i/kT}}{Z}, \qquad Z = \sum_i e^{-E_i/kT}$$

**평균 에너지.** 분배함수 $Z$ 의 $\beta \equiv 1/(kT)$ 에 대한 로그 미분으로:

$$\langle E \rangle = \sum_i p_i E_i = -\frac{\partial \ln Z}{\partial \beta}$$

**에너지 분산.** 두 번 미분하면:

$$\langle E^2 \rangle = \frac{1}{Z}\frac{\partial^2 Z}{\partial \beta^2}$$

따라서:

$$\langle \delta E^2 \rangle = \langle E^2 \rangle - \langle E \rangle^2 = \frac{\partial^2 \ln Z}{\partial \beta^2} = -\frac{\partial \langle E \rangle}{\partial \beta}$$

$\beta = 1/(kT)$ 이므로 $\partial/\partial\beta = -kT^2 \partial/\partial T$, 그리고 열용량 $C_V = \partial \langle E \rangle / \partial T$ 를 사용하면:

$$\boxed{\langle \delta E^2 \rangle = kT^2 C_V}$$

이 결과는 심오하다. **에너지 요동의 분산이 열용량과 직접 연결**되어 있다. 열용량 $C_V$ 는 거시량(계가 단위 온도당 흡수하는 열)이고, $\langle \delta E^2 \rangle$ 는 미시 요동의 크기다. 거시와 미시가 등식으로 연결된다.

$\square$

---

### 유도 2: 등분배 정리와 요동 — 조화 진동자

$d$ 자유도 조화 진동자를 생각하자. 해밀토니안:

$$H = \sum_{i=1}^d \left(\frac{p_i^2}{2m} + \frac{m\omega^2 q_i^2}{2}\right)$$

각 이차 항에 대해 고전 등분배 정리(equipartition theorem)가 성립한다:

$$\left\langle \frac{p_i^2}{2m} \right\rangle = \frac{1}{2}kT, \qquad \left\langle \frac{m\omega^2 q_i^2}{2} \right\rangle = \frac{1}{2}kT$$

**유도.** $x$ 가 이차 해밀토니안의 인수이면 ($H \ni \frac{1}{2}ax^2$):

$$\langle x^2 \rangle = \frac{\int x^2 e^{-\beta a x^2/2} dx}{\int e^{-\beta a x^2/2} dx} = \frac{1}{\beta a} = \frac{kT}{a}$$

따라서 $\langle \frac{1}{2}ax^2 \rangle = \frac{kT}{2}$.

위치 요동의 분산:

$$\langle \delta q^2 \rangle = \langle q^2 \rangle = \frac{kT}{m\omega^2}$$

온도가 올라갈수록, 또는 용수철 상수 $m\omega^2$ 가 작아질수록 위치 요동이 커진다. 이 결과는 뒤에서 나올 요동-소산 정리의 씨앗이다(→ Ch2-02-fluctuation-dissipation-theorem.md).

$\square$

---

### 유도 3: 일반 거시량 $A$ 의 요동 — 엔트로피 팽창

계의 엔트로피 $S(E, X)$ 를 에너지와 외부 매개변수 $X$ 의 함수로 보자. 거시량 $A$ 가 $A_0$ 에서 벗어날 확률은 엔트로피의 감소로 통제된다:

$$P(\delta A) \propto \exp\!\left[\frac{S(A_0 + \delta A) - S(A_0)}{k}\right]$$

엔트로피를 $\delta A$ 에 대해 테일러 전개하면:

$$S(A_0 + \delta A) \approx S(A_0) + \underbrace{\frac{\partial S}{\partial A}\bigg|_{A_0}}_{=0 \text{ (평형에서 극대)}} \delta A + \frac{1}{2}\frac{\partial^2 S}{\partial A^2}\bigg|_{A_0} (\delta A)^2 + \cdots$$

평형에서 $S$ 가 극대이므로 일차 항이 사라지고:

$$P(\delta A) \propto \exp\!\left[\frac{1}{2k}\frac{\partial^2 S}{\partial A^2}\bigg|_{A_0} (\delta A)^2\right]$$

이는 가우시안(정규) 분포이고, 분산은:

$$\boxed{\langle \delta A^2 \rangle = -k \left(\frac{\partial^2 S}{\partial A^2}\bigg|_{A_0}\right)^{-1}}$$

$S$ 의 이차 도함수가 음이어야 하므로(안정 평형의 조건), $\langle \delta A^2 \rangle > 0$ 임이 보장된다.

**압력 요동의 예.** 이상기체에서 부피 요동을 계산하면 $S = Nk\ln V + \cdots$ 이므로 $\partial^2 S/\partial V^2 = -Nk/V^2$, 따라서:

$$\langle \delta V^2 \rangle = \frac{V^2}{N}$$

상대 요동 $\sqrt{\langle \delta V^2 \rangle}/V = 1/\sqrt{N}$ — 입자 수의 제곱근에 반비례한다.

$\square$

---

### 유도 4: 요동이 미시 자유도를 드러내다

유도 1의 결과 $\langle \delta E^2 \rangle = kT^2 C_V$ 를 다시 보자. 단원자 이상기체의 경우 $C_V = \frac{3}{2}Nk$ 이므로:

$$\langle \delta E^2 \rangle = kT^2 \cdot \frac{3}{2}Nk = \frac{3}{2}Nk^2T^2$$

에너지 요동을 실험으로 측정하면 $N$ (입자 수) 과 $k$ (볼츠만 상수) 의 곱을 알 수 있다. 만약 부피·압력·온도로 $Nk = PV/T$ 를 독립적으로 알면, 에너지 요동에서 $k$ 값을 추출할 수 있다. 요동이 **미시 상수를 드러내는 창문**이 되는 것이다.

더 일반적으로, 계의 자유도 수 $f$ 는 열용량으로 $C_V = \frac{f}{2}Nk$ 이고, 따라서:

$$f = \frac{2\langle \delta E^2 \rangle}{Nk^2T^2}$$

이 관계는 거시 요동 측정으로 미시 자유도 수를 세는 방법을 제공한다.

$\square$

---

## 🧪 실험·관측 증거

**페랭(1909)의 브라운 운동 측정.** 장 페랭(Jean Perrin)은 브라운 운동 입자의 위치 요동을 현미경으로 추적해 아보가드로 수 $N_A \approx 6.0 \times 10^{23}$ 을 측정했다. 이는 볼츠만 상수 $k = R/N_A$ 를 통해 에너지 요동의 스케일 $kT$ 를 확정했다. 요동 측정이 곧 원자 실재의 증거가 되었다(→ 02-brownian-motion.md).

**존슨(1928)의 열잡음 측정.** 존 버틀러 존슨(John B. Johnson)은 저항에서 온도에 비례하는 전압 요동 $\langle V^2 \rangle = 4kTR\Delta f$ 를 실험으로 측정했다. 나이퀴스트(Nyquist)가 이를 이론적으로 설명했다(→ Ch2-04). 이 실험은 전기 회로에서 요동이 $kT$ 로 스케일됨을 직접 보였다.

**임계 단백화.** 이산화탄소를 임계점 근방에서 압력·온도를 조절하면 원래 무색 투명한 기체가 우윳빛으로 변한다. 이는 밀도 요동의 상관 길이가 빛 파장을 넘어서기 때문이다. 요동이 육안으로 보이는 현상을 만들어낸다.

**분자 모터의 열 요동.** 단분자 실험(optical tweezer)으로 키네신·미오신 등 분자 모터의 움직임을 추적하면, 수 nm 스케일의 열 요동이 명확히 보인다. 모터의 보폭($\sim 8$ nm)이 열 요동의 진폭과 비슷한 자릿수다.

---

## 🔬 경계

**열역학 극한 ($N \to \infty$).** 상대 요동 $\sim 1/\sqrt{N}$ 이 사라지는 극한에서 열역학이 성립한다. 이 극한에서 요동은 측정 가능하지만 거시 법칙에 영향을 주지 않는다.

**임계점.** 이차 상전이의 임계점에서 상관 길이 $\xi$ 가 발산하고, 요동이 모든 스케일에서 동시에 나타난다. 분산 $\langle \delta A^2 \rangle$ 이 발산하면서 가우시안 근사가 깨진다(→ statistical-mechanics-distilled).

**나노계·단분자.** 자유도 수 $N \sim 1$~$10^3$ 인 나노계에서는 상대 요동이 크고, 열역학적 기술 자체가 불확실해진다. 확률 열역학(stochastic thermodynamics)이 필요하다(→ Ch5-04).

**양자 요동 ($T \to 0$).** 고전 열 요동 $kT$ 가 사라지는 저온 극한에서도 양자 요동 $\hbar\omega$ 가 남는다. 등분배 정리가 $k_B T \gg \hbar\omega$ 의 고전 극한에서만 성립한다(→ Ch6-01).

**강한 결합·비가우시안 요동.** 상호작용이 강하면 요동 분포가 가우시안을 크게 벗어난다. 유도 3의 엔트로피 이차 팽창이 깨진다.

---

## 🧬 횡단 원리

요동의 의미는 이 레포를 관통하는 핵심 구조와 연결된다.

**엔트로피와의 연결.** 유도 3에서 $P(\delta A) \propto e^{\Delta S / k}$ 임을 보았다. 이는 엔트로피 $S$ 가 "요동 확률의 로그"라는 볼츠만의 원래 통찰이다. $S = k\ln W$ 의 반전: 미시상태의 수 $W$ 가 클수록 그 거시 상태가 더 자주 방문된다(→ Ch3-02).

**정보와의 연결.** 요동이 미시 자유도를 드러내는 창문이라는 주제는 정보 이론과 맞닿는다. 요동을 측정함으로써 계에 대한 정보(자유도 수, 상수 값)를 얻는다. 측정이 정보를 추출하는 행위임이 Ch3·Ch4 에서 더 깊게 논의된다(→ Ch3-04, Ch4-02).

**요동-소산 정리의 예고.** 유도에서 요동의 크기 $\langle \delta A^2 \rangle$ 가 열역학 응답 함수(열용량 $C_V$, 부피 탄성률 등)와 연결됨을 보았다. 이는 요동-소산 정리(FDT)의 전조다: 평형 요동이 외부 자극에 대한 응답을 결정한다(→ Ch2-02).

---

## 🪜 창발

이 문서의 요동 개념은 위 레이어에서 더 풍부해진다.

**양자 요동으로의 확장 (→ Ch6, L3).** 고전 등분배 정리 $\langle \frac{1}{2}ax^2 \rangle = \frac{1}{2}kT$ 는 양자역학에서 수정된다. 조화 진동자의 에너지는 $E_n = \hbar\omega(n + \frac{1}{2})$ 이고, $T=0$ 에서도 영점 에너지 $\frac{1}{2}\hbar\omega$ 가 남는다. 고전 요동의 개념이 양자 요동으로 이어진다.

**정보 열역학으로의 확장 (→ Ch4, Ch5).** 요동이 "미시 자유도를 드러내는 창문"이라는 아이디어는, 측정을 통해 정보를 얻고 그 정보를 이용해 일을 추출한다는 실라드 엔진의 핵심 아이디어로 발전한다. 요동을 측정하는 행위 자체가 물리적 비용을 갖는다(란다우어 원리).

**블랙홀 엔트로피 (→ L4).** 호킹 복사는 블랙홀 사건 지평선 근방의 양자 요동에서 발생한다. 베켄슈타인-호킹 엔트로피 $S_{\text{BH}} = A/(4l_P^2)$ 는 요동의 개념이 중력까지 확장될 때 무엇이 나타나는지 보여준다.

---

## 📐 예측·반증

이 문서에서 유도된 결과들은 명확히 검증 가능하다.

**예측 1: $\langle \delta E^2 \rangle = kT^2 C_V$.**
단원자 이상기체 $N$ 개에 대해 $C_V = \frac{3}{2}Nk$ 이므로 에너지 요동 $\langle \delta E^2 \rangle = \frac{3}{2}Nk^2T^2$. 볼츠만 상수 $k$ 를 독립적으로 알면, 에너지 요동 측정으로 $N$ 을 추론할 수 있다.

**예측 2: 상대 요동 $\propto N^{-1/2}$.**
입자 수 $N$ 을 바꾸면서 압력 요동을 측정하면 로그-로그 그래프의 기울기가 $-\frac{1}{2}$ 여야 한다(→ 04-scale-of-fluctuations.md).

**예측 3: 요동 분포의 가우시안 형태.**
$N$ 이 충분히 크면 $P(\delta A)$ 가 가우시안이어야 한다. 임계점에서는 이 가우시안 형태가 깨진다.

**반증의 조건:** 만약 열조와 접촉한 계에서 에너지 요동이 $kT^2 C_V$ 와 체계적으로 다르다면, 볼츠만 통계 자체를 의심해야 한다. 이는 사실상 반증된 적이 없다.

---

## 🤔 다음 질문

이 문서는 "요동이 있다"는 것을 보였지만, **그 요동이 어떻게 시간에 따라 전개되는가**는 다루지 않았다.

- 브라운 입자의 위치 요동은 시간에 따라 어떻게 성장하는가? $\langle x^2(t) \rangle = 2Dt$ 의 유도 (→ 02-brownian-motion.md)
- 요동력과 마찰을 동시에 기술하는 방정식은? (→ 03-langevin-equation.md)
- 큰 계에서 요동이 사라지는 스케일 $1/\sqrt{N}$ 의 정확한 의미와 경계는? (→ 04-scale-of-fluctuations.md)
- 요동이 외부 자극에 대한 응답(마찰, 감수율)을 결정한다는 요동-소산 정리의 증명은? (→ Ch2-02)

---

🧩 **Principle** — 평형 거시량 $A$ 는 앙상블 평균 $\langle A \rangle$ 둘레에서 요동하며, 분산 $\langle \delta A^2 \rangle = kT^2 C_V$ 가 미시 자유도를 거시 측정으로 드러낸다.

🔬 **Boundary** — 열역학 극한 ($N \to \infty$) 에서 상대 요동이 사라짐; 임계점·나노계에서 발산; 저온 ($kT \lesssim \hbar\omega$) 에서 고전 등분배 정리가 깨지며 양자 요동이 지배.

🪜 **Emergence** — 에너지 요동 → 요동-소산 정리(Ch2) → 엔트로피-정보 연결(Ch3) → 실라드 엔진·란다우어(Ch4-5) → 양자 요동·베켄슈타인(Ch6, L4); 검증: 존슨 잡음·페랭 실험·임계 단백화.

---

### 실험 1 — 에너지 요동과 열용량의 관계 수치 검증

```python
"""
실험 1: 정준 앙상블에서 에너지 요동 ⟨δE²⟩ = kT²Cᵥ 검증
이산 에너지 준위(조화 진동자)를 몬테카를로 샘플링으로 직접 확인
"""
import numpy as np
import matplotlib.pyplot as plt

def canonical_energy_fluctuation(omega, kT, n_max=500, n_samples=100_000, seed=42):
    """
    1D 조화 진동자의 정준 앙상블 에너지 요동을 MC 샘플링으로 측정.
    hbar = 1 단위계 사용.
    """
    rng = np.random.default_rng(seed)
    # 에너지 준위: E_n = hbar*omega*(n + 1/2), hbar=1
    ns = np.arange(n_max)
    E_levels = omega * (ns + 0.5)
    beta = 1.0 / kT

    # 볼츠만 가중치
    weights = np.exp(-beta * E_levels)
    weights /= weights.sum()

    # 앙상블 샘플링
    sampled_ns = rng.choice(ns, size=n_samples, p=weights)
    sampled_E  = omega * (sampled_ns + 0.5)

    mean_E = sampled_E.mean()
    var_E  = sampled_E.var()
    return mean_E, var_E

def analytical_variance(omega, kT):
    """
    조화 진동자 에너지 분산 해석해:
    ⟨δE²⟩ = (hbar*omega)² * exp(-hbar*omega/kT) / (1 - exp(-hbar*omega/kT))²
    (hbar=1)
    """
    x = omega / kT
    return (omega**2) * np.exp(-x) / (1 - np.exp(-x))**2

# --- 여러 온도에서 수치 vs 해석 비교 ---
omega = 1.0
kT_vals = np.linspace(0.5, 5.0, 20)
numerical_var = []
analytical_var = []

for kT in kT_vals:
    _, var_num = canonical_energy_fluctuation(omega, kT)
    numerical_var.append(var_num)
    analytical_var.append(analytical_variance(omega, kT))

numerical_var  = np.array(numerical_var)
analytical_var = np.array(analytical_var)

# 고온 극한 ⟨δE²⟩ → (kT)²
classical_var = kT_vals**2

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 5))

ax1.plot(kT_vals, numerical_var,  'o', label='MC 샘플링 (수치)', ms=7)
ax1.plot(kT_vals, analytical_var, '-', label='해석해', lw=2)
ax1.plot(kT_vals, classical_var,  '--', label='고온 극한 $(kT)^2$', lw=1.5, color='gray')
ax1.set_xlabel('$kT$')
ax1.set_ylabel('$\\langle \\delta E^2 \\rangle$')
ax1.set_title('에너지 분산: 수치 vs 해석')
ax1.legend()
ax1.grid(True, alpha=0.3)

# 상대 오차
rel_error = np.abs(numerical_var - analytical_var) / analytical_var * 100
ax2.semilogy(kT_vals, rel_error, 'r-o', ms=6)
ax2.set_xlabel('$kT$')
ax2.set_ylabel('상대 오차 (%)')
ax2.set_title('MC vs 해석해 상대 오차')
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('energy_fluctuation_verification.png', dpi=150, bbox_inches='tight')
plt.show()

print("kT     수치분산    해석분산    상대오차(%)")
print("-" * 45)
for kT, nv, av in zip(kT_vals[::4], numerical_var[::4], analytical_var[::4]):
    print(f"{kT:.2f}   {nv:.4f}     {av:.4f}     {abs(nv-av)/av*100:.2f}%")
```

---

### 실험 2 — 가우시안 요동 분포: 엔트로피 이차 팽창 검증

```python
"""
실험 2: 이상기체 에너지 요동이 가우시안임을 수치로 확인
P(δE) ∝ exp[-δE² / (2⟨δE²⟩)] 를 시뮬레이션 히스토그램과 비교
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

def sample_ideal_gas_energy(N, kT, n_samples=200_000, seed=0):
    """
    단원자 이상기체 N개의 총 에너지를 카이제곱 분포(자유도 3N)로 샘플링.
    각 운동량 성분이 Maxwell-Boltzmann 분포를 따름.
    """
    rng = np.random.default_rng(seed)
    # 각 입자의 운동에너지: 3 자유도 × (1/2)kT 씩
    # E_total = sum of 3N independent (1/2)kT chi-squared(1) 분포
    velocities = rng.normal(0, np.sqrt(kT), size=(n_samples, N, 3))
    energies   = 0.5 * np.sum(velocities**2, axis=(1, 2))
    return energies

N   = 1000
kT  = 1.0
energies = sample_ideal_gas_energy(N, kT)

mean_E   = energies.mean()
var_E    = energies.var()
# 이론값
mean_E_theory = 1.5 * N * kT
var_E_theory  = 1.5 * N * kT**2  # C_V = 1.5 Nk → ⟨δE²⟩ = kT² Cᵥ = 1.5 Nk²T² = 1.5 NkT² (k=1)

delta_E = energies - mean_E

fig, ax = plt.subplots(figsize=(9, 5))
ax.hist(delta_E, bins=80, density=True, alpha=0.6, color='steelblue', label='N개 이상기체 에너지 요동')

# 가우시안 피팅
sigma = np.sqrt(var_E)
x = np.linspace(delta_E.min(), delta_E.max(), 300)
ax.plot(x, norm.pdf(x, 0, sigma), 'r-', lw=2.5, label=f'가우시안 피팅 $\\sigma={sigma:.2f}$')

ax.set_xlabel('$\\delta E = E - \\langle E\\rangle$')
ax.set_ylabel('확률 밀도')
ax.set_title(f'이상기체 에너지 요동 분포 ($N={N}$, $kT={kT}$)')
ax.legend()
ax.grid(True, alpha=0.3)

textstr = (f'측정값: $\\langle E \\rangle={mean_E:.1f}$, $\\langle\\delta E^2\\rangle={var_E:.1f}$\n'
           f'이론값: $\\langle E \\rangle={mean_E_theory:.1f}$, $\\langle\\delta E^2\\rangle={var_E_theory:.1f}$')
ax.text(0.03, 0.95, textstr, transform=ax.transAxes, verticalalignment='top',
        bbox=dict(boxstyle='round', facecolor='wheat', alpha=0.5))

plt.tight_layout()
plt.savefig('gaussian_fluctuation.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"⟨E⟩ 측정: {mean_E:.2f} | 이론: {mean_E_theory:.2f}")
print(f"⟨δE²⟩ 측정: {var_E:.2f} | 이론: {var_E_theory:.2f}")
print(f"비율: {var_E/var_E_theory:.4f} (1에 가까울수록 이론과 일치)")
```

---

## 📝 연습문제

<details>
<summary><b>기초: 이상기체 에너지 요동</b></summary>

**문제.** 이상기체 $N$ 개가 온도 $T$ 의 열조와 접촉해 있다. 정준 앙상블에서 에너지의 평균과 분산을 구하고, 상대 요동 $\delta E_{\text{rel}} \equiv \sqrt{\langle \delta E^2 \rangle}/\langle E \rangle$ 이 $N^{-1/2}$ 에 비례함을 보여라.

**풀이.**

단원자 이상기체의 분배함수: 연속 극한에서 한 입자의 분배함수는

$$z_1 = \int \frac{d^3p}{h^3} e^{-\beta p^2/(2m)} = \left(\frac{2\pi m kT}{h^2}\right)^{3/2} V$$

$N$ 개의 구별 불가능한 입자에 대해 $Z = z_1^N / N!$, 따라서 $\ln Z = N\ln z_1 - \ln N!$.

**평균 에너지:**

$$\langle E \rangle = -\frac{\partial \ln Z}{\partial \beta} = N \cdot \left(-\frac{\partial \ln z_1}{\partial \beta}\right) = N \cdot \frac{3}{2}kT = \frac{3}{2}NkT$$

**에너지 분산:**

$$\langle \delta E^2 \rangle = -\frac{\partial \langle E \rangle}{\partial \beta} = \frac{\partial}{\partial \beta}\!\left(\frac{3N}{2\beta}\right) = \frac{3N}{2\beta^2} = \frac{3N(kT)^2}{2}$$

또는 $kT^2 C_V$ 로: $C_V = \frac{3}{2}Nk$ 이므로 $kT^2 \cdot \frac{3}{2}Nk = \frac{3}{2}Nk^2T^2 = \frac{3}{2}N(kT)^2$.

**상대 요동:**

$$\delta E_{\text{rel}} = \frac{\sqrt{\langle \delta E^2 \rangle}}{\langle E \rangle} = \frac{\sqrt{3N/2} \cdot kT}{(3N/2) \cdot kT} = \sqrt{\frac{2}{3N}} \propto \frac{1}{\sqrt{N}}$$

$N = 10^{23}$ 이면 $\delta E_{\text{rel}} \sim 10^{-12}$, 즉 요동이 사실상 측정 불가능하다. 반면 $N = 100$ 이면 $\delta E_{\text{rel}} \approx 8\%$ 로 의미 있다. $\square$

</details>

<details>
<summary><b>심화: 등분배 정리의 파탄과 양자 수정</b></summary>

**문제.** 1D 조화 진동자의 에너지 분산 $\langle \delta E^2 \rangle$ 을 양자역학적으로 정확히 계산하고, 고전 극한 ($kT \gg \hbar\omega$) 과 저온 극한 ($kT \ll \hbar\omega$) 에서의 거동을 분석하라.

**풀이.**

에너지 준위 $E_n = \hbar\omega(n + \frac{1}{2})$, $n = 0, 1, 2, \ldots$

분배함수:

$$Z = \sum_{n=0}^\infty e^{-\beta\hbar\omega(n+1/2)} = \frac{e^{-\beta\hbar\omega/2}}{1 - e^{-\beta\hbar\omega}}$$

$x \equiv \beta\hbar\omega = \hbar\omega/(kT)$ 로 놓으면:

$$\ln Z = -\frac{x}{2} - \ln(1 - e^{-x})$$

**평균 에너지:**

$$\langle E \rangle = -\frac{\partial \ln Z}{\partial \beta} = \hbar\omega\left(\frac{1}{2} + \frac{1}{e^x - 1}\right)$$

**에너지 분산:**

$$\langle \delta E^2 \rangle = -\frac{\partial \langle E \rangle}{\partial \beta} = (\hbar\omega)^2 \frac{e^x}{(e^x - 1)^2}$$

**고온 극한 ($x \ll 1$, $kT \gg \hbar\omega$):**

$e^x \approx 1 + x$, $(e^x - 1)^2 \approx x^2$, $e^x \approx 1$:

$$\langle \delta E^2 \rangle \approx (\hbar\omega)^2 \cdot \frac{1}{x^2} = (kT)^2$$

이는 등분배 정리 결과와 일치: $C_V = k$ 이므로 $kT^2 C_V = k^2T^2 = (kT)^2$. $\checkmark$

**저온 극한 ($x \gg 1$, $kT \ll \hbar\omega$):**

$e^x \gg 1$:

$$\langle \delta E^2 \rangle \approx (\hbar\omega)^2 e^{-x} = (\hbar\omega)^2 e^{-\hbar\omega/(kT)}$$

지수적으로 억제된다. 계가 대부분 바닥 상태 $n=0$ 에 있고 첫 번째 들뜬 상태 $n=1$ 로의 전이 확률이 $e^{-x}$ 에 비례하기 때문이다.

**물리적 함의:** 고전 등분배 정리는 $\hbar\omega \ll kT$ 인 모드에 대해서만 성립한다. 소리의 고주파 모드나 고체의 광학 포논은 실온에서 "$\frac{1}{2}kT$"가 아니라 양자적으로 억제된 에너지를 갖는다. 이것이 아인슈타인·데바이 비열 공식의 핵심이다(→ statistical-mechanics-distilled). $\square$

</details>

<details>
<summary><b>논문 비평: 페랭의 1909년 실험</b></summary>

**문제.** Jean Perrin의 1909년 논문 "Mouvement Brownien et réalité moléculaire" (*Ann. Chim. Phys.*, 18, 1–114)을 비평하라. 페랭이 어떤 물리량을 측정해 아보가드로 수를 결정했는가? 그의 방법의 정확성을 현대값과 비교하고, 이 실험이 원자의 실재를 증명하는 논증에서 어떤 역할을 했는지 논하라. 또한 이 실험의 한계는 무엇이며 현대적 개선은 어떻게 이루어졌는가?

**풀이.**

**페랭의 측정 방법들:**

페랭은 최소한 세 가지 독립적 방법으로 $N_A$ 를 결정했다.

(1) **브라운 운동 위치 요동:** 균일 크기의 수지 구슬($r \approx 0.5\,\mu\text{m}$)의 시간 $\tau$ 동안의 변위 $\langle \Delta x^2 \rangle = 2D\tau$ 를 측정. 스토크스 공식 $\gamma = 6\pi\eta r$ 과 아인슈타인 관계 $D = kT/\gamma = RT/(N_A \cdot 6\pi\eta r)$ 을 결합:
$$N_A = \frac{RT\tau}{3\pi\eta r \langle \Delta x^2 \rangle}$$

(2) **중력 하에서의 농도 분포:** 입자가 중력과 확산의 균형으로 지수 분포 $n(z) = n_0 e^{-mgz/kT}$ 를 이룰 때, 높이 $z$ 에서의 수 밀도를 세어 $kT = RT/N_A$ 를 결정.

(3) **회전 브라운 운동:** 입자의 회전 요동으로 $D_\text{rot} = kT/(8\pi\eta r^3)$ 을 측정.

**결과:** 페랭의 세 방법이 $N_A \approx 6.0 \times 10^{23}$ 으로 수렴했다. 현대값 $N_A = 6.022 \times 10^{23}$\,mol$^{-1}$ 과 약 0.4% 오차. 당시 기술로 놀라운 정밀도다.

**논증의 역할:** 1905년 이전에는 원자의 존재 자체를 의심하는 물리학자(예: 마흐)가 있었다. 페랭의 실험은 (a) 세 독립적 방법이 같은 $N_A$ 로 수렴하고 (b) 아인슈타인의 이론 예측과 정량적으로 일치함으로써 원자 가설을 반증 불가능한 형이상학에서 검증 가능한 물리학으로 격상시켰다. 이는 요동 물리학이 미시 자유도를 드러낸다는 이 문서의 핵심 주제의 역사적 선례다.

**한계:**
- 입자 크기 균일성이 핵심이지만, 당시 제조 공정이 불완전했다.
- 용매 점성 $\eta$ 의 온도 의존성 보정이 충분하지 않았다.
- 광학 현미경 해상도 한계로 짧은 시간 스케일의 요동을 추적하지 못했다.

**현대적 개선:** 광학 집게(optical tweezer)를 이용한 단분자 추적은 나노미터 정밀도로 브라운 운동을 측정하고, 볼츠만 상수를 $0.01\%$ 이하 정밀도로 결정한다. 2019년 SI 개정에서 볼츠만 상수가 정확히 고정됨으로써 페랭의 측정 방식이 이제 온도의 정의로 역할이 뒤바뀌었다. $\square$

</details>

---

<div align="center">

[📚 README](../README.md) · [다음: 브라운 운동 ▶](./02-brownian-motion.md)

</div>
