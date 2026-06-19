# 브라운 운동: 꽃가루의 춤

> *"꽃가루가 물 위에서 춤추는 것을 보며, 로버트 브라운은 1827년 그것이 생명의 증거라고 생각했다. 하지만 죽은 유리 가루도 똑같이 춤췄다. 그 춤의 진짜 원인을 아인슈타인이 1905년에 밝혔다 — 보이지 않는 물 분자들의 충돌."*

---

## 🎯 핵심 질문

**꽃가루 입자의 불규칙한 움직임이 어떻게 원자의 실재를 증명하는가?**

아인슈타인은 1905년 브라운 운동을 분석하며 두 가지 핵심 결과를 얻었다:

1. **평균 제곱 변위 (MSD):** 시간 $t$ 동안 입자가 이동한 거리의 제곱 평균은

$$\langle x^2(t) \rangle = 2Dt$$

2. **아인슈타인 관계:** 확산계수 $D$ 가 온도 $T$ 와 마찰계수 $\gamma$ 로 결정된다:

$$D = \frac{kT}{\gamma}$$

이 두 결과를 결합하면, 실험으로 측정 가능한 거시량($D$, $T$, $\gamma$)에서 미시 상수 $k$ (볼츠만 상수)를 추출할 수 있다. 페랭이 1909년 이를 측정해 아보가드로 수를 결정했고, 원자는 더 이상 형이상학이 아닌 물리적 실재로 확정되었다.

---

## 🌍 어디서 나타나나

브라운 운동은 어느 크기 스케일, 어느 매질에서나 나타난다.

**물리:** 먼지 입자, 콜로이드, 나노 입자가 액체나 기체 속에서 무작위 운동을 한다. 광학 집게로 가둔 입자의 위치 요동이 수 nm 스케일에서 관측된다.

**화학:** 분자의 확산 — 향수 분자가 공기 중으로 퍼지고, 이온이 세포막을 통과하는 것 — 이 브라운 운동의 집단적 결과다. 확산 방정식 $\partial_t \rho = D\nabla^2\rho$ 의 근원이 여기에 있다.

**생물학:** DNA 는 세포 내에서 브라운 운동으로 이동하며 RNA 중합효소를 "우연히" 만난다. 신경 신호의 시냅스 전달에서 신경전달물질의 확산이 결정적 역할을 한다. 분자 모터(키네신, 미오신)는 열 요동의 방향을 정류(rectify)해 방향성 있는 운동을 만든다.

**금융·통계:** 브라운 운동(위너 과정)은 자산 가격 모델의 근거다. 블랙-숄즈 방정식이 확산 방정식의 변형임은 잘 알려져 있다.

**기술:** 반도체 소자의 열잡음, MEMS 센서의 브라운 잡음 한계, 원자간력 현미경(AFM) 캔틸레버의 열 요동이 모두 같은 물리다.

---

## 🔍 직관의 함정

**함정 1: "꽃가루가 살아있기 때문에 움직인다"**

브라운 자신의 초기 가설이다. 이 오해는 죽은 유리 가루, 심지어 화석화된 화분도 같은 운동을 한다는 실험으로 즉각 반박된다. 운동의 원인은 생명력이 아니라 열 요동이다.

**함정 2: "브라운 운동은 무작위이므로 아무 정보도 주지 않는다"**

완전한 오해다. 브라운 운동의 통계량 — 특히 $\langle x^2 \rangle = 2Dt$ 의 시간 의존성과 계수 $D$ — 은 온도, 입자 크기, 매질 점성, 그리고 궁극적으로 볼츠만 상수라는 정확한 미시 정보를 담고 있다. "무작위"와 "정보 없음"은 다르다.

**함정 3: "속도도 $\langle v^2 \rangle \propto t$ 로 증가한다"**

변위 제곱이 $t$ 에 선형으로 증가한다는 것이 *속도*도 무한히 커진다는 뜻은 아니다. 등분배 정리에 의해 속도 분산은 시간과 무관하게 $\langle v^2 \rangle = kT/m$ 에 고정된다. 변위가 퍼지는 것은 속도 방향이 바뀌기 때문이지 속도의 크기가 커지기 때문이 아니다.

**함정 4: "MSD $\propto t$ 는 항상 성립한다"**

이것은 확산(diffusion) 영역인 $t \gg \tau_v = m/\gamma$ (속도 완화 시간)에서만 성립한다. 초단기 시간 $t \ll \tau_v$ 에서는 입자가 관성으로 직선 운동하므로 $\langle x^2 \rangle \propto t^2$ 이다. 또 고분자나 세포 내 입자에서는 복잡한 매질 때문에 $\langle x^2 \rangle \propto t^\alpha$ ($\alpha < 1$) 인 이상 확산(anomalous diffusion)이 나타난다.

---

## ⚙️ 제1원리 유도

### 유도 1: 아인슈타인의 확산 방정식 유도 (1905년 방법)

아인슈타인은 **삼투압과 확산력의 균형**으로부터 확산계수를 유도했다. 이 접근법은 요동과 소산이 한 뿌리임을 드러낸다.

콜로이드 입자들이 외력 없이 용액 속에서 확산하고 있다고 하자. 입자 수 밀도 $\rho(x)$ 가 균일하지 않으면, 두 가지 힘이 경쟁한다:

**삼투압 기울기:** 이상 용액 근사에서 삼투압 $\Pi = \rho kT$ ($\rho$: 수 밀도). 압력 기울기로 인한 유속:

$$J_{\text{osm}} = -\frac{1}{\gamma}\frac{d\Pi}{dx} = -\frac{kT}{\gamma}\frac{d\rho}{dx}$$

($\gamma$: 스토크스 마찰계수, 단위 힘당 속도)

**확산 플럭스 (픽의 법칙):** $J_{\text{diff}} = -D\frac{d\rho}{dx}$

**정상 상태에서의 균형:** $J_{\text{osm}} = J_{\text{diff}}$ 이면:

$$-D\frac{d\rho}{dx} = -\frac{kT}{\gamma}\frac{d\rho}{dx}$$

이 등식이 임의의 밀도 분포에 대해 성립하려면:

$$\boxed{D = \frac{kT}{\gamma}}$$

이것이 **아인슈타인 관계(Einstein relation)**다. 확산(요동)이 마찰(소산)에 묶여 있다는 가장 단순한 형태의 요동-소산 정리다(→ Ch2-03).

$\square$

---

### 유도 2: 연속 방정식과 MSD 유도

확산 방정식과 초기 조건에서 MSD를 유도한다.

**확산 방정식:**

$$\frac{\partial \rho}{\partial t} = D\frac{\partial^2 \rho}{\partial x^2}$$

초기 조건: 원점에 집중 $\rho(x, 0) = \delta(x)$ (델타 함수).

**해:** 푸리에 변환으로 풀면:

$$\rho(x, t) = \frac{1}{\sqrt{4\pi Dt}}\exp\!\left(-\frac{x^2}{4Dt}\right)$$

이 가우시안 분포에서 평균 제곱 변위를 계산하면:

$$\langle x^2(t)\rangle = \int_{-\infty}^\infty x^2\,\rho(x,t)\,dx = \int_{-\infty}^\infty x^2 \cdot \frac{e^{-x^2/(4Dt)}}{\sqrt{4\pi Dt}}\,dx$$

가우시안 적분 공식 $\int_{-\infty}^\infty x^2 e^{-x^2/(2\sigma^2)}dx = \sigma^2\sqrt{2\pi}\sigma$ 를 이용하면 ($\sigma^2 = 2Dt$):

$$\boxed{\langle x^2(t)\rangle = 2Dt}$$

3차원으로 확장하면: $\langle r^2(t)\rangle = 6Dt$.

$\square$

---

### 유도 3: 아인슈타인 관계의 두 번째 유도 — 볼츠만 분포와 관계

중력장 $g$ 에서 콜로이드 입자의 평형 분포는 볼츠만 분포여야 한다:

$$\rho(z) = \rho_0 \exp\!\left(-\frac{mgz}{kT}\right)$$

여기서 $m$ 은 입자의 유효 질량(부력 보정 포함), $z$ 는 높이.

동시에 확산과 중력 침강이 균형을 이루는 조건:

$$J_{\text{gravity}} + J_{\text{diffusion}} = 0$$
$$\underbrace{-\frac{mg}{\gamma}\rho}_{하향\,침강} + \underbrace{-D\frac{d\rho}{dz}}_{확산\,위로} = 0$$

$d\rho/dz = -\frac{mg}{kT}\rho$ (볼츠만 분포의 도함수)를 대입:

$$-\frac{mg}{\gamma}\rho + D\cdot\frac{mg}{kT}\rho = 0$$

$\rho \neq 0$ 이면:

$$D = \frac{kT}{\gamma}$$

볼츠만 분포의 일관성에서 아인슈타인 관계가 **다시 한번** 도출된다. 이 논리적 독립성이 아인슈타인 관계의 견고함을 보여준다.

$\square$

---

### 유도 4: 스토크스-아인슈타인 방정식

구 형태 입자의 유체 속 마찰계수는 스토크스(Stokes) 법칙으로 주어진다:

$$\gamma = 6\pi\eta r$$

여기서 $\eta$ 는 용매의 점성계수, $r$ 은 입자 반지름. 이를 아인슈타인 관계에 대입하면:

$$\boxed{D = \frac{kT}{6\pi\eta r}}$$

이것이 **스토크스-아인슈타인 방정식(Stokes-Einstein equation)**이다. 측정 가능한 $D$, $T$, $\eta$, $r$ 에서 $k$ 를 결정한다.

**페랭의 실험값 (1909):** 수지 구슬($r = 0.53\,\mu\text{m}$), 물($\eta = 1.0 \times 10^{-3}\,\text{Pa}\cdot\text{s}$), 실온($T = 293\,\text{K}$):

$$D_{\text{이론}} = \frac{kT}{6\pi\eta r} = \frac{(1.38\times10^{-23})(293)}{6\pi(10^{-3})(5.3\times10^{-7})} \approx 4.1 \times 10^{-13}\,\text{m}^2/\text{s}$$

페랭이 측정한 MSD 기울기 $\langle x^2\rangle / (2t)$ 에서 이 값을 확인하고, $k$ 를 역으로 추출해 $N_A = R/k$ 를 계산했다.

$\square$

---

### 유도 5: 속도 자기상관 함수와 확산계수의 관계

속도 $v(t)$ 의 자기상관 함수를 $C_v(t) \equiv \langle v(0)v(t)\rangle$ 라 하면, 변위 $x(t) = \int_0^t v(t')dt'$ 에서:

$$\langle x^2(t)\rangle = \left\langle\left(\int_0^t v(t')dt'\right)^2\right\rangle = \int_0^t\int_0^t \langle v(t')v(t'')\rangle\,dt'\,dt''$$

정상 과정(stationary process)에서 $\langle v(t')v(t'')\rangle = C_v(t'-t'')$ 이므로:

$$\langle x^2(t)\rangle = 2\int_0^t (t-s)C_v(s)\,ds$$

$t \gg \tau_v$ (속도 상관 시간) 의 확산 극한에서 $(t-s) \approx t$:

$$\langle x^2(t)\rangle \approx 2t\int_0^\infty C_v(s)\,ds \equiv 2Dt$$

따라서:

$$\boxed{D = \int_0^\infty \langle v(0)v(t)\rangle\,dt}$$

이것은 **그린-쿠보 관계(Green-Kubo relation)**의 가장 단순한 예다(→ Ch2-05): 수송계수 $D$ 가 평형 요동의 시간 상관 함수의 적분으로 주어진다. 랑주뱅 방정식에서 이 상관 함수를 계산하면 아인슈타인 관계가 다시 나온다(→ 03-langevin-equation.md).

$\square$

---

## 🧪 실험·관측 증거

**페랭(1909): 아보가드로 수 결정.** 세 독립적 방법(위치 요동 MSD, 높이 분포, 회전 확산)이 $N_A \approx 6.0 \times 10^{23}$ 으로 수렴. 현대값 $6.022 \times 10^{23}$ 과 0.4% 오차. 1926년 노벨 물리학상.

**이상 확산 (Anomalous Diffusion, 1990년대~).** 세포 내 수용체 분자나 고분자 용액에서 $\langle x^2 \rangle \propto t^\alpha$, $\alpha \neq 1$ 인 이상 확산이 발견되었다. 단순 브라운 운동의 경계를 드러내는 동시에, 세포 내 구조·상호작용을 탐침하는 도구로 활용된다.

**단분자 광학 집게 실험 (1990년대~).** 레이저로 가둔 단일 콜로이드 입자의 위치를 1 nm, 1 ms 이하 해상도로 추적. 스토크스-아인슈타인 방정식을 단분자 수준에서 검증. 2018년 이 기술로 볼츠만 상수를 0.001% 이하 정밀도로 측정(NIST).

**초단기 (Ballistic) 브라운 운동 (2011년, Li 등 *Science* 2011).** $t \ll \tau_v$ 에서의 $\langle x^2 \rangle \propto t^2$ 를 진공 중 광학 집게 입자로 처음 측정. 이전에는 용매 속에서 $\tau_v \sim 10^{-7}$ s 로 너무 짧아 측정 불가능했다. 관성 영역이 존재함을 실험으로 확인.

---

## 🔬 경계

**단순 확산의 깨지는 곳:**

- **비뉴턴 유체·세포질:** 점탄성(viscoelastic) 매질에서 $\langle x^2 \rangle \propto t^\alpha$, $\alpha < 1$ (이상 확산). 세포 내 분자들의 확산은 이 영역에 해당한다.

- **비평형·구배 환경:** 농도·온도 기울기가 있으면 확산계수가 위치 의존적이 되고, 아인슈타인 관계가 수정된다.

- **양자 브라운 운동:** $\hbar\omega \sim kT$ 인 저온에서 스토크스-아인슈타인 방정식이 양자 수정을 요구한다(→ Ch6-01).

- **강한 결합 (Non-Markovian):** 입자의 과거 운동이 현재에 영향을 줄 만큼 매질 기억이 길면 Markov 근사가 깨진다. 일반화 랑주뱅 방정식이 필요하다(→ Ch2-05).

- **큰 입자 ($r \gg$ 유체 상관 길이):** 스토크스 공식이 유체를 연속체로 보는 근사이므로, 입자가 분자 크기와 비슷해지면 깨진다.

---

## 🧬 횡단 원리

**확산 = 적분된 요동.** 유도 5에서 $D = \int_0^\infty C_v(t)\,dt$ 를 보았다. 이는 **요동의 통계적 구조(속도 상관 함수)가 거시적 수송 계수(확산계수)를 결정**한다는 원리의 가장 단순한 예다. 점성, 열전도도, 전기 전도도도 같은 그린-쿠보 형태로 쓸 수 있다(→ Ch2-05).

**요동이 창문이 되는 원리.** 브라운 운동은 "보이지 않는" 물 분자(미시)를 "보이는" 꽃가루의 운동(거시)을 통해 드러낸다. 이 아이디어는 더 추상적으로: 요동(분산, 상관 함수)을 측정하면 계의 미시적 구조와 상수를 알 수 있다. 존슨 잡음으로 볼츠만 상수를, 에너지 요동으로 자유도 수를, 빛의 산란으로 분자 구조를 알 수 있다.

**엔트로피와의 연결.** 확산 과정은 엔트로피를 증가시킨다. 초기에 한 점에 집중되었던 입자 분포가 넓어지면서 $S = -k\int\rho\ln\rho\,dx$ 가 증가한다. 제2법칙과 확산이 같은 방향을 향한다.

---

## 🪜 창발

**랑주뱅 방정식으로 (→ 03-langevin-equation.md).** 브라운 운동의 미시적 기술은 확률적 미분방정식인 랑주뱅 방정식 $m\dot{v} = -\gamma v + \xi(t)$ 으로 주어진다. 이 방정식에서 MSD와 아인슈타인 관계를 모두 도출할 수 있다.

**요동-소산 정리로 (→ Ch2-02).** 아인슈타인 관계 $D = kT/\gamma$ 는 요동-소산 정리의 가장 단순한 형태다: 마찰(소산)과 확산(요동)이 온도를 통해 묶여 있다. 이 관계는 일반화되어 임의의 물리 시스템에서 성립한다.

**분자 모터와 정보로 (→ Ch4, Ch5).** 세포 내 브라운 운동을 이용하는 분자 모터는 열 요동을 방향성 있는 운동으로 변환한다. 이때 정보(어느 방향으로 갈지)가 필요하고, 그 정보를 처리하는 데 에너지 비용이 든다. 맥스웰 도깨비의 생물학적 유사체다.

---

## 📐 예측·반증

**예측 1: $\langle x^2 \rangle = 2Dt$ 의 선형성.**
일반 콜로이드 입자의 MSD 를 시간의 함수로 측정하면 $t$ 에 선형이어야 한다. 기울기 $2D$ 에서 확산계수를 추출.

**예측 2: $D \propto T/(\eta r)$.**
온도, 점성, 입자 크기를 독립적으로 변화시키면서 $D$ 를 측정하면 스토크스-아인슈타인 방정식과 일치해야 한다. 만약 $D$ 가 이 의존성을 따르지 않으면, 매질이 비뉴턴 유체이거나 입자-용매 상호작용이 단순 스토크스 마찰이 아니라는 뜻이다.

**예측 3: 볼츠만 상수의 결정.**
$D$, $T$, $\eta$, $r$ 의 정밀 측정에서 $k = D\gamma/T = 6\pi\eta r D/T$ 를 계산하면 $k = 1.380649 \times 10^{-23}$ J/K 여야 한다.

**반증의 조건:** 동일한 계에서 서로 다른 방법(MSD, 높이 분포, 단광자 산란)으로 측정한 $k$ 값이 일치하지 않는다면 볼츠만 통계의 실패를 의미한다. 이는 반증된 적이 없다.

---

## 🤔 다음 질문

- 브라운 운동의 확률적 동역학을 방정식으로 어떻게 기술하는가? 요동력 $\xi(t)$ 는 어떤 성질을 가지는가? (→ 03-langevin-equation.md)
- $D = kT/\gamma$ 는 왜 "요동-소산 정리의 씨앗"인가? 일반적 형태는? (→ Ch2-02)
- 분자 모터가 브라운 운동을 어떻게 활용하는가, 그것이 정보 열역학과 어떻게 연결되는가? (→ Ch5-03)
- 이상 확산($\langle x^2 \rangle \propto t^\alpha$)의 물리적 원인은? (→ statistical-mechanics-distilled)

---

🧩 **Principle** — 보이지 않는 분자들의 충돌이 꽃가루를 움직이고, 그 운동의 통계 $\langle x^2 \rangle = 2Dt$, $D = kT/\gamma$ 가 볼츠만 상수를 통해 미시 자유도를 거시 측정으로 드러낸다.

🔬 **Boundary** — 비뉴턴 유체·세포질에서 이상 확산($t^\alpha$); $t \ll m/\gamma$ 의 관성 영역에서 $t^2$ 거동; $kT \lesssim \hbar\omega$ 의 저온에서 양자 수정; 강한 결합·비마르코프 매질에서 일반화 랑주뱅 필요.

🪜 **Emergence** — 아인슈타인 관계 $D = kT/\gamma$ → 요동-소산 정리(Ch2) → 그린-쿠보(Ch2-05) → 분자 모터·정보 엔진(Ch5); 검증: 페랭 실험($N_A$), 광학 집게 단분자 측정, 단시간 탄도 브라운 운동 측정.

---

### 실험 1 — 랑주뱅 시뮬레이션으로 MSD $\langle x^2 \rangle = 2Dt$ 검증

```python
"""
실험 1: 1D 랑주뱅 방정식 수치 적분으로 MSD = 2Dt 확인
m*dv/dt = -γv + ξ(t), ⟨ξ(t)ξ(t')⟩ = 2γkT δ(t-t')
파라미터 3가지 (γ, kT) 쌍에서 각각 D_측정 vs D_이론 = kT/γ 비교
"""
import numpy as np
import matplotlib.pyplot as plt

def simulate_brownian(N_steps=50_000, dt=1e-3, gamma=1.0, kT=1.0, m=1.0, seed=0):
    """1D 랑주뱅 방정식 오일러 적분. x 시계열 반환."""
    rng = np.random.default_rng(seed)
    # 이산 요동력 진폭: sqrt(2γkT/dt)
    sigma = np.sqrt(2 * gamma * kT / dt)
    v = 0.0; x = 0.0
    xs = np.empty(N_steps)
    for i in range(N_steps):
        xi = sigma * rng.standard_normal()
        v  = v + dt * (-gamma * v / m + xi / m)
        x  = x + dt * v
        xs[i] = x
    return xs

def compute_msd(xs, max_lag=None):
    """시계열 xs 에서 MSD(τ) 계산 (직접법)."""
    N = len(xs)
    if max_lag is None:
        max_lag = N // 4
    msd = np.zeros(max_lag)
    for lag in range(1, max_lag + 1):
        diffs = xs[lag:] - xs[:N - lag]
        msd[lag - 1] = np.mean(diffs**2)
    return np.arange(1, max_lag + 1), msd

# --- 3가지 (γ, kT) 설정 ---
params = [(1.0, 1.0), (2.0, 1.0), (1.0, 2.0)]
N_steps = 100_000
dt = 1e-3
n_runs = 30   # 앙상블 평균
max_lag = 5_000

fig, axes = plt.subplots(1, 3, figsize=(15, 5))

for idx, (gamma, kT) in enumerate(params):
    D_theory = kT / gamma
    # 앙상블 평균 MSD
    msd_sum = np.zeros(max_lag)
    for s in range(n_runs):
        xs = simulate_brownian(N_steps=N_steps, dt=dt, gamma=gamma, kT=kT, seed=s)
        _, msd = compute_msd(xs, max_lag=max_lag)
        msd_sum += msd
    msd_avg = msd_sum / n_runs
    t_arr = np.arange(1, max_lag + 1) * dt

    # 선형 피팅으로 D 추출
    half = max_lag // 2
    slope = np.polyfit(t_arr[half:], msd_avg[half:], 1)[0]
    D_measured = slope / 2

    ax = axes[idx]
    ax.plot(t_arr, msd_avg, 'b-', lw=1.5, label='수치 MSD')
    ax.plot(t_arr, 2 * D_theory * t_arr, 'r--', lw=2,
            label=f'이론 $2Dt$ ($D={D_theory:.2f}$)')
    ax.set_xlabel('시간 $t$')
    ax.set_ylabel('$\\langle x^2 \\rangle$')
    ax.set_title(f'$\\gamma={gamma}$, $kT={kT}$\n'
                 f'$D_{{측정}}={D_measured:.3f}$, $D_{{이론}}={D_theory:.3f}$, '
                 f'오차={abs(D_measured-D_theory)/D_theory*100:.1f}%')
    ax.legend(fontsize=9)
    ax.grid(True, alpha=0.3)

plt.suptitle('브라운 운동: MSD $=2Dt$, $D=kT/\\gamma$ 검증', fontsize=14, y=1.02)
plt.tight_layout()
plt.savefig('brownian_msd_verification.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

### 실험 2 — 브라운 입자 궤적과 가우시안 변위 분포

```python
"""
실험 2: 브라운 입자 2D 궤적 시각화 + 변위 분포가 가우시안임을 확인
P(x, t) = (4πDt)^{-1/2} exp(-x²/4Dt) 와 수치 히스토그램 비교
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

rng = np.random.default_rng(42)

gamma = 1.0; kT = 1.0; dt = 0.01; N_steps = 5_000; m = 1.0
D = kT / gamma
sigma_xi = np.sqrt(2 * gamma * kT / dt)

# 2D 궤적 생성
n_trajectories = 5
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(13, 5))

for traj_idx in range(n_trajectories):
    vx, vy = 0.0, 0.0
    xs, ys = [0.0], [0.0]
    for _ in range(N_steps):
        vx += dt * (-gamma * vx / m + sigma_xi * rng.standard_normal() / m)
        vy += dt * (-gamma * vy / m + sigma_xi * rng.standard_normal() / m)
        xs.append(xs[-1] + dt * vx)
        ys.append(ys[-1] + dt * vy)
    ax1.plot(xs, ys, lw=0.6, alpha=0.8, label=f'입자 {traj_idx+1}')
    ax1.plot(xs[0], ys[0], 'ko', ms=5)
    ax1.plot(xs[-1], ys[-1], 'r*', ms=8)

ax1.set_xlabel('$x$')
ax1.set_ylabel('$y$')
ax1.set_title('브라운 입자 2D 궤적')
ax1.legend(fontsize=8)
ax1.set_aspect('equal')
ax1.grid(True, alpha=0.3)

# 변위 분포: 1000개 입자, 고정 시간 t에서 x 변위
n_particles = 2000
t_fixed = 50 * dt   # 고정 시간
n_lag = int(t_fixed / dt)

final_xs = []
for p in range(n_particles):
    v = 0.0; x = 0.0
    rng2 = np.random.default_rng(p + 1000)
    sig = np.sqrt(2 * gamma * kT / dt)
    for _ in range(n_lag):
        xi = sig * rng2.standard_normal()
        v = v + dt * (-gamma * v / m + xi / m)
        x = x + dt * v
    final_xs.append(x)

final_xs = np.array(final_xs)

# 가우시안 예측
sigma_pred = np.sqrt(2 * D * t_fixed)

x_range = np.linspace(-4 * sigma_pred, 4 * sigma_pred, 300)
ax2.hist(final_xs, bins=50, density=True, alpha=0.6, color='steelblue',
         label=f'수치 ($n={n_particles}$ 입자)')
ax2.plot(x_range, norm.pdf(x_range, 0, sigma_pred), 'r-', lw=2.5,
         label=f'가우시안 $\\sigma=\\sqrt{{2Dt}}={sigma_pred:.3f}$')
ax2.set_xlabel('$x(t)$')
ax2.set_ylabel('확률 밀도')
ax2.set_title(f'변위 분포 ($t = {t_fixed:.2f}$)')
ax2.legend()
ax2.grid(True, alpha=0.3)

print(f"측정 표준편차: {final_xs.std():.4f}")
print(f"이론 표준편차 sqrt(2Dt): {sigma_pred:.4f}")
print(f"상대 오차: {abs(final_xs.std() - sigma_pred)/sigma_pred * 100:.2f}%")

plt.tight_layout()
plt.savefig('brownian_displacement_distribution.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

## 📝 연습문제

<details>
<summary><b>기초: 아인슈타인 관계 손 유도</b></summary>

**문제.** 콜로이드 입자가 온도 $T$ 의 유체 속에서 외력 없이 확산하고 있다. 다음 두 조건을 이용해 아인슈타인 관계 $D = kT/\gamma$ 를 유도하라:
(a) 이상 용액 근사에서 삼투압 $\Pi = \rho kT$
(b) 픽의 확산 법칙 $J_D = -D\nabla\rho$
(c) 마찰에 의한 표류 전류 $J_{\text{drift}} = -(\nabla\Pi)/\gamma \cdot \rho$

**풀이.**

정상 상태에서 총 플럭스가 영이어야 한다:

$$J_{\text{total}} = J_{\text{drift}} + J_D = 0$$

삼투압 기울기에 의한 표류: 입자에 작용하는 단위 부피 당 삼투압 힘은 $f = -d\Pi/dx = -kT\,d\rho/dx$. 각 입자에 작용하는 힘은 $f/\rho = -kT\,d\ln\rho/dx$. 스토크스 마찰 법칙에 의해 이 힘에 의한 표류 속도는 $v_{\text{drift}} = f_{\text{per particle}}/\gamma$. 따라서 플럭스:

$$J_{\text{drift}} = \rho \cdot v_{\text{drift}} = \rho \cdot \frac{-kT}{\gamma}\frac{d\ln\rho}{dx} = -\frac{kT}{\gamma}\frac{d\rho}{dx}$$

확산 플럭스:

$$J_D = -D\frac{d\rho}{dx}$$

정상 상태 조건 $J_{\text{drift}} + J_D = 0$:

$$-\frac{kT}{\gamma}\frac{d\rho}{dx} - D\frac{d\rho}{dx} = 0$$

$$\left(D + \frac{kT}{\gamma}\right) \cdot \left(-\frac{d\rho}{dx}\right) = 0$$

이 등식이 임의의 $\rho(x)$ (따라서 임의의 $d\rho/dx$)에 대해 성립하려면:

$$D = \frac{kT}{\gamma} \qquad \square$$

**물리적 해석:** 확산(요동)은 농도 기울기를 "줄이려는" 방향으로 작용하고, 삼투압 표류도 농도 기울기를 따라 높은 곳에서 낮은 곳으로 가므로, 두 메커니즘이 같은 방향의 플럭스를 만든다. 둘의 크기가 같아야 하는 조건이 곧 아인슈타인 관계다. $\square$

</details>

<details>
<summary><b>심화: 속도 자기상관 함수에서 확산계수 유도</b></summary>

**문제.** 과다 감쇠(overdamped) 극한($m \to 0$)에서 랑주뱅 방정식 $\gamma\dot{x} = \xi(t)$ 를 분석하라. 여기서 $\langle\xi(t)\xi(t')\rangle = 2\gamma kT\,\delta(t-t')$. 속도 자기상관 함수 $C_v(t) = \langle\dot{x}(0)\dot{x}(t)\rangle$ 를 계산하고, 그린-쿠보 관계 $D = \int_0^\infty C_v(\tau)d\tau$ 에서 아인슈타인 관계를 유도하라.

**풀이.**

과다 감쇠 극한에서 $\dot{x}(t) = \xi(t)/\gamma$ 이므로:

**속도 자기상관:**

$$C_v(t) = \langle\dot{x}(0)\dot{x}(t)\rangle = \frac{1}{\gamma^2}\langle\xi(0)\xi(t)\rangle = \frac{2\gamma kT}{\gamma^2}\delta(t) = \frac{2kT}{\gamma}\delta(t)$$

**그린-쿠보 적분:**

$$D = \int_0^\infty C_v(\tau)\,d\tau = \int_0^\infty \frac{2kT}{\gamma}\delta(\tau)\,d\tau = \frac{2kT}{\gamma} \cdot \frac{1}{2} = \frac{kT}{\gamma}$$

(여기서 $\int_0^\infty \delta(\tau)d\tau = \frac{1}{2}$ — 델타 함수가 적분 구간의 경계에 있으므로.)

따라서 $D = kT/\gamma$. $\square$

**MSD 직접 계산:**

$$x(t) = \int_0^t \frac{\xi(t')}{\gamma}\,dt'$$

$$\langle x^2(t)\rangle = \frac{1}{\gamma^2}\int_0^t\int_0^t\langle\xi(t')\xi(t'')\rangle\,dt'\,dt'' = \frac{1}{\gamma^2}\int_0^t\int_0^t 2\gamma kT\,\delta(t'-t'')\,dt'\,dt''$$

$$= \frac{2kT}{\gamma}\int_0^t dt' = \frac{2kT}{\gamma}\cdot t = 2Dt \qquad \square$$

두 계산이 일관되게 $D = kT/\gamma$ 를 줌을 확인한다.

</details>

<details>
<summary><b>논문 비평: Li 등 (Science 2011) — 초단기 브라운 운동</b></summary>

**문제.** T. Li, S. Kheifets, D. Medellin, M. G. Raizen, "Measurement of the Instantaneous Velocity of a Brownian Particle" (*Science*, 328, 1673, 2010) 와 후속 논문을 비평하라. 이 실험이 왜 기술적으로 어려웠는가? 무엇을 측정해 "탄도(ballistic) 브라운 운동"을 확인했는가? 아인슈타인 자신이 1905년 논문에서 왜 이 측정이 불가능하다고 언급했는가?

**풀이.**

**핵심 물리:** 브라운 입자의 속도 완화 시간은 $\tau_v = m/\gamma$ 다. 스토크스 법칙 $\gamma = 6\pi\eta r$ 를 이용하면, 물 속($\eta = 10^{-3}$ Pa·s) 반지름 $r = 1\,\mu\text{m}$ 인 입자의 경우:

$$\tau_v = \frac{m}{\gamma} = \frac{\frac{4}{3}\pi r^3 \rho_{\text{입자}}}{\gamma} \approx \frac{(4/3)\pi(10^{-6})^3 \cdot 10^3}{6\pi \cdot 10^{-3} \cdot 10^{-6}} \approx 74\,\text{ns}$$

이보다 짧은 시간($t \ll \tau_v$)에서는 입자가 관성으로 직선 운동하므로 $\langle x^2\rangle \propto t^2$. 이보다 긴 시간에서는 방향이 바뀌어 $\langle x^2\rangle \propto t$. 이 교차가 $t \sim \tau_v$ 에서 일어난다.

**왜 어려웠나:**
- 위치 측정의 시간 해상도가 $\tau_v \sim 100$ ns 이하여야 한다.
- 대기 중 입자는 부력과 기류 때문에 정밀 제어가 어렵다.
- 열 요동으로 인한 위치 변동이 수 nm 이하이므로 간섭계 수준 정밀도가 필요.

**Li 등의 실험:** 고진공($10^{-6}$ Torr)에서 광학 집게로 가둔 실리카 구슬($r \approx 1.5\,\mu\text{m}$)의 위치를 간섭계로 0.4 nm, 75 ns 해상도로 추적. 진공에서는 기체 분자의 충돌이 매우 드물어 $\tau_v$ 가 수 ms 로 늘어난다. 이 경우 탄도 영역이 수십 마이크로초에 걸쳐 측정 가능해진다. 그 결과:
- $t \ll \tau_v$: $\langle x^2\rangle \propto t^2$ — 탄도 영역 확인
- $t \gg \tau_v$: $\langle x^2\rangle \propto t$ — 확산 영역
- 교차 시간에서 $\langle v^2\rangle = kT/m$ (등분배) 검증

**아인슈타인의 언급:** 아인슈타인은 1905년 논문에서 "입자의 순간 속도를 직접 측정하는 것은 실험적으로 불가능할 것"이라고 썼다. 그의 이론 자체가 $\tau_v$ 보다 긴 시간 스케일만 기술하기 때문이다. Li 등의 실험은 아인슈타인이 불가능하다고 생각한 것을 105년 후에 달성한 셈이다.

**비평:** 이 실험은 기술적 성취로서는 뛰어나지만, 물리적 의미는 아인슈타인 이론의 정량적 재확인이다. 더 흥미로운 것은 고진공에서의 작은 계 열역학이나 야르진스키 관계의 검증에 이 기술을 적용하는 것이다. 실제로 같은 장치로 란다우어 원리 근방의 물리를 탐침하는 후속 연구들이 나왔다. $\square$

</details>

---

<div align="center">

[◀ 이전: 요동의 의미](./01-meaning-of-fluctuations.md) · [📚 README](../README.md) · [다음: 랑주뱅 방정식 ▶](./03-langevin-equation.md)

</div>
