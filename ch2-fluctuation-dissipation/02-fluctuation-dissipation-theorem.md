# 요동-소산 정리

> **핵심 명제:** 마찰(소산)과 요동력은 같은 뿌리다.  
> $\langle \xi(t)\xi(t') \rangle = 2\gamma k_BT \,\delta(t - t')$ — 요동의 세기가 마찰 계수 $\gamma$ 와 온도 $T$ 의 곱에 묶여 있다. 이 둘을 분리할 수 없다.

---

## 🎯 핵심 질문

브라운 입자는 두 개의 힘을 받는다:

1. **마찰력** $-\gamma v$: 속도에 비례하는 제동, 에너지를 빼앗아 열로 소산
2. **요동력** $\xi(t)$: 무작위 충격, 에너지를 공급

이 두 힘이 독립적이라면 입자는 결국 $v = 0$ 으로 냉각되어야 한다. 그런데 실제 브라운 입자는 $T$ 의 열 속에서 영원히 떤다 — 평형 속도 분포 $p(v) \propto e^{-mv^2/2k_BT}$ 를 유지한다.

이것이 가능하려면 마찰과 요동이 *정확히 균형*을 이루어야 한다. 그리고 이 균형 조건이 바로:

$$\langle \xi(t)\xi(t') \rangle = 2\gamma k_B T \,\delta(t-t')$$

이것이 요동-소산 정리(Fluctuation-Dissipation Theorem, FDT)의 핵심이다.

더 깊은 질문: 이 등식은 단지 균형 조건인가, 아니면 더 근본적인 이유가 있는가? 마찰과 요동이 *같은 미시 메커니즘*에서 나온다면 이 등식은 논리적 필연이다.

---

## 🌍 어디서 나타나나

**① 브라운 운동**: 콜로이드 입자를 둘러싼 물 분자는 입자에 무수히 충돌한다. 같은 충돌이 *집단적으로 평균화되면* 점성 마찰 $\gamma v$ 가 되고, *개별 무작위성이 남으면* 요동력 $\xi(t)$ 가 된다. 마찰과 요동은 같은 충돌의 두 얼굴이다 (→ Ch1-03 랑주뱅 방정식).

**② 전기 저항과 잡음**: 저항기의 마찰(줄 열)과 존슨-나이퀴스트 잡음(전압 요동)이 같은 전자-격자 산란에서 나온다 (→ Ch2-04 존슨-나이퀴스트 잡음).

**③ 고분자 점탄성**: 점성 감쇠(소산)와 열 요동이 같은 분자 운동에서 기인한다. 레올로지(rheology)에서 복소 점도 $\eta^*(\omega)$ 의 허수부(소산)가 스트레스 자기상관 함수로 표현된다 (→ Ch2-05 그린-쿠보).

**④ 레이저 냉각의 한계**: 도플러 냉각은 원자 속도에 비례하는 마찰력을 만든다. 하지만 빛을 흡수·방출하는 양자 요동이 동시에 존재해, 최종 온도는 $k_BT = \hbar\Gamma/2$ ($\Gamma$: 선폭)로 제한된다. FDT 가 레이저 냉각의 한계를 결정한다.

**⑤ 금융 시장**: Black-Scholes 방정식의 변동성(volatility, 요동)과 시장 마찰(거래 비용, 유동성)이 연결된다는 점에서 FDT 의 경제물리학 유사체가 연구된다.

---

## 🔍 직관의 함정

**함정 1: "마찰이 없으면 요동도 없다"**

이것이 FDT 의 핵심이지만 반직관적이다. 마찰이 없는 이상적 계(예: 진공)에서는 요동력도 없어야 하고, 마찰이 강한 계에서는 요동력도 강해야 한다. 직관적으로는 마찰이 없는 완벽한 계는 더 안정적일 것 같지만, FDT 는 "마찰이 없으면 열 평형도 없다" 고 말한다.

**함정 2: "요동-소산 정리는 특정 모델의 결과"**

틀렸다. FDT 는 열 평형과 시간 반전 대칭(세밀 균형)의 귀결이다. 랑주뱅 방정식, 포커-플랑크 방정식, 양자 계, 상대론적 계 모두에서 각자의 형태로 등장한다. FDT 는 열역학적 보편성을 가진다.

**함정 3: "평형에서의 FDT 는 비평형과 관계없다"**

FDT 는 비평형 수송 계수를 평형 상관 함수로 쓰는 그린-쿠보 관계(Ch2-05)의 특수 경우다. 점성, 열전도, 확산 계수 모두 FDT 의 자손이다.

**함정 4: "요동-소산 정리는 증명이 어렵다"**

균형(balance) 조건에서는 쉽다. 랑주뱅 방정식 + 열 평형 조건만으로 유도 가능하다. 더 깊은 의미(모든 선형 수동 계에 적용)는 Callen-Welton(1951)의 증명이 필요하지만, 핵심은 단순하다.

---

## ⚙️ 제1원리 유도

### 1. 랑주뱅 방정식에서 출발

1차원 브라운 입자의 운동 방정식:

$$m\dot{v} = -\gamma v + \xi(t)$$

요동력의 성질: $\langle \xi(t) \rangle = 0$, 그리고 구하고자 하는 상관: $\langle \xi(t)\xi(t') \rangle = ?$

### 2. 정상 상태 속도 분산 계산

형식해: $v(t) = v(0)e^{-\gamma t/m} + \frac{1}{m}\int_0^t e^{-\gamma(t-s)/m}\xi(s)\,ds$

장시간 $(\gamma t/m \gg 1)$ 에서 초기 조건 잊음:

$$v(t) \approx \frac{1}{m}\int_{-\infty}^t e^{-\gamma(t-s)/m}\xi(s)\,ds$$

속도 분산:

$$\langle v^2(t) \rangle = \frac{1}{m^2}\int_{-\infty}^t\int_{-\infty}^t e^{-\gamma(t-s)/m}e^{-\gamma(t-s')/m} \langle \xi(s)\xi(s') \rangle \,ds\,ds'$$

$\langle \xi(s)\xi(s') \rangle = 2B\,\delta(s-s')$ (백색 잡음 가정, $B$ 는 미정) 로 놓으면:

$$\langle v^2 \rangle = \frac{2B}{m^2}\int_{-\infty}^t e^{-2\gamma(t-s)/m}\,ds = \frac{2B}{m^2} \cdot \frac{m}{2\gamma} = \frac{B}{m\gamma}$$

### 3. 등분배 정리와 연결

열 평형에서 속도 분산은 등분배 정리:

$$\frac{1}{2}m\langle v^2 \rangle = \frac{1}{2}k_BT \implies \langle v^2 \rangle = \frac{k_BT}{m}$$

두 결과를 같다 놓으면:

$$\frac{B}{m\gamma} = \frac{k_BT}{m} \implies B = \gamma k_BT$$

따라서:

$$\boxed{\langle \xi(t)\xi(t') \rangle = 2\gamma k_B T\,\delta(t-t')}$$

$\square$

이것이 **요동-소산 정리의 가장 직접적인 형태**다. 요동의 세기 $B = \gamma k_BT$ 가 마찰 $\gamma$ 와 온도 $T$ 의 곱으로 결정된다. 마찰과 요동을 독립적으로 선택할 수 없다.

### 4. 상관 함수와 응답 함수의 등식 — 동역학 FDT

속도 자기상관 함수 $C(t) = \langle v(0)v(t) \rangle$:

$$C(t) = \frac{k_BT}{m} e^{-\gamma|t|/m}, \quad t \in \mathbb{R}$$

$t > 0$ 에서: $C(t) = \frac{k_BT}{m} e^{-t/\tau}$ ($\tau = m/\gamma$ 는 속도 자기상관 시간).

약한 힘 $f(t')$ 에 대한 속도 응답 함수 $\chi_v(t)$ (응답: $\langle \delta v(t) \rangle = \int_0^\infty \chi_v(s) f(t-s) ds$):

$$\chi_v(t) = \frac{1}{m}e^{-\gamma t/m}\,\theta(t) = \frac{1}{m}e^{-t/\tau}\,\theta(t)$$

**관찰**: $C(t)$ 와 $\chi_v(t)$ 는 같은 시간 구조 $e^{-t/\tau}$ 를 가진다! 비율:

$$\chi_v(t) = \frac{1}{k_BT}\dot{C}(t)\cdot(-1) = -\frac{1}{k_BT}\frac{d}{dt}C(t), \quad t > 0$$

정확히 하면:

$$\boxed{\chi_v(t) = -\frac{1}{k_BT}\frac{dC(t)}{dt}\,\theta(t)}$$

$\square$

이것이 **동역학 FDT (Kubo formula)** 의 속도 버전이다. 평형 자기상관 함수의 미분이 응답 함수를 결정한다.

### 5. 주파수 영역 FDT

$C(t) = (k_BT/m)e^{-\gamma|t|/m}$ 의 푸리에 변환:

$$\tilde{C}(\omega) = \int_{-\infty}^\infty C(t) e^{i\omega t} dt = \frac{2k_BT/m}{\omega^2 + (\gamma/m)^2} = \frac{2k_BT\gamma/m^2}{\omega^2 + (\gamma/m)^2} \cdot \frac{m}{\gamma}$$

응답 함수의 푸리에 변환:

$$\tilde{\chi}_v(\omega) = \int_0^\infty \frac{e^{-\gamma t/m}}{m} e^{i\omega t} dt = \frac{1}{m} \cdot \frac{1}{\gamma/m - i\omega} = \frac{1}{\gamma - im\omega}$$

허수부 (흡수):

$$\chi_v''(\omega) \equiv \text{Im}[\tilde{\chi}_v(\omega)] = \frac{-m\omega}{\gamma^2 + m^2\omega^2} \cdot (-1) = \frac{m\omega}{\gamma^2 + m^2\omega^2}$$

$\tilde{C}(\omega)$ 와 $\chi_v''(\omega)$ 의 관계:

$$\tilde{C}(\omega) = \frac{2k_BT}{\omega} \chi_v''(\omega)$$

$$\boxed{\tilde{C}(\omega) = \frac{2k_BT}{\omega}\,\chi''(\omega)}$$

$\square$

이것이 **FDT 의 주파수 영역 형태**다. 스펙트럼 밀도(요동의 주파수 성분)와 흡수(소산의 주파수 성분)가 $2k_BT/\omega$ 로 묶여 있다.

### 6. 분리 불가능성의 증명

마찰 $\gamma$ 와 요동 강도 $B$ 를 *독립적으로* 선택할 수 없음을 증명하자.

**요동** 만 있고 마찰이 없다면 ($\gamma = 0$, $B > 0$):

$$m\dot{v} = \xi(t), \quad \langle v^2(t) \rangle = \frac{B}{m^2} t \to \infty$$

계는 무한히 가열된다 — 열 평형 불가능.

**마찰** 만 있고 요동이 없다면 ($\gamma > 0$, $B = 0$):

$$v(t) = v(0)e^{-\gamma t/m} \to 0$$

계는 $T = 0$ 으로 냉각 — 열 평형 불가능.

**$B = \gamma k_BT$** 일 때만 $\langle v^2 \rangle = k_BT/m$ = 열 평형.

따라서: **마찰과 요동은 열 평형을 유지하기 위해 묶여야 한다.** 어느 한쪽만 바꿀 수 없다. $\square$

더 형식적으로: Onsager 역방향 관계와 세밀 균형(detailed balance)이 $B = \gamma k_BT$ 를 요구한다.

---

## 🧪 실험·관측 증거

**① 페랭의 브라운 운동 (1908)**: $\langle x^2 \rangle = 2Dt = 2(k_BT/\gamma)t$ 에서 $k_B$ 를 측정. 아보가드로 수 $N_A$ 결정. 이것은 $\langle \xi^2 \rangle = 2\gamma k_BT$ 를 간접 확인한 것이다.

**② 존슨의 저항 잡음 (1928)**: $\langle V^2 \rangle = 4k_TBR\Delta f$ 를 전기적으로 직접 측정. 마찰(저항 $R$)과 요동(전압 잡음)이 같은 $R$ 로 묶인다는 것을 실험으로 확인.

**③ 생물 분자 모터 (Bustamante et al., 2005)**: ATP 합성효소가 회전하면서 내는 토크 요동과 회전 마찰(점성) 사이의 관계를 광학 트랩으로 측정. $D_{\rm rot} = k_BT/\gamma_{\rm rot}$ 검증.

**④ 양자 광학 — 광자 쇼트 잡음**: 광검출기에서 관측되는 포아송 광자 잡음(요동)이 양자 광학 증폭기의 손실(소산)과 FDT 로 묶인다는 것을 입상관 실험으로 검증.

**⑤ Bérut et al. (2012)**: 콜로이드 입자를 이중 우물 퍼텐셜에서 제어해 란다우어 소거 비용 $\Delta Q \geq k_BT\ln 2$ 실험 검증 — FDT 와 정보 열역학의 교차점 (→ Ch4-04 란다우어 원리).

---

## 🔬 경계

**① 비평형 정상 상태**: 일정한 에너지 주입이 있는 계(예: 모터, 전류 흐름)에서는 요동과 소산의 비율이 $k_BT$ 가 아닌 유효 온도 $T_{\rm eff}(\omega)$ 로 주어진다. $T_{\rm eff}$ 는 주파수에 따라 다를 수 있다.

**② 강한 계-열저장소 결합**: 계와 열저장소의 결합이 강해 마르코프 가정(기억 없는 요동력)이 깨지면, $\langle \xi(t)\xi(t') \rangle = 2\gamma k_BT\delta(t-t')$ 대신 일반화 랑주뱅 방정식이 필요하다:
$$m\dot{v}(t) = -\int_0^t K(t-t')v(t')\,dt' + \xi(t), \quad \langle \xi(t)\xi(t') \rangle = k_BT\, K(t-t')$$

이것도 FDT 이지만 델타 함수가 아닌 기억핵 $K(t-t')$ 로 표현된다.

**③ 양자 영역**: $T \to 0$ 또는 $\hbar\omega \gg k_BT$ 에서 영점 요동이 열 요동을 압도한다. 양자 FDT:
$$\tilde{C}(\omega) = 2\hbar\chi''(\omega)\left[\frac{1}{e^{\hbar\omega/k_BT}-1} + \frac{1}{2}\right] = \hbar\chi''(\omega)\coth\left(\frac{\hbar\omega}{2k_BT}\right)$$
$T \to 0$: $\tilde{C}(\omega) \to \hbar|\chi''(\omega)|$ (영점 요동 잔류)  (→ Ch6-01 양자 요동).

**④ 색 잡음**: 실제 열저장소는 유한 대역폭을 가져, 엄밀히는 $\langle\xi(t)\xi(t')\rangle \neq 2\gamma k_BT\delta(t-t')$ 이다. 아주 짧은 시간 척도($t < \tau_{\rm corr}$)에서는 백색 잡음 가정이 깨진다.

---

## 🧬 횡단 원리

**엔트로피 생성과 FDT**: 세밀 균형(detailed balance)이 $B = \gamma k_BT$ 를 요구한다. 이것을 뒤집으면: $B \neq \gamma k_BT$ 이면 순 엔트로피 생성이 발생하고 계는 비평형이다. FDT 는 세밀 균형의 동역학적 표현이다 (→ Ch5-04 요동 정리와 정보).

**정보와의 연결**: FDT 에서 요동의 세기는 마찰에 비례한다. 마찰이 크다는 것은 에너지 소산이 많다는 것 = 주변 환경에 더 많은 정보가 새어 나간다는 것. 소산 = 정보 누출 (→ Ch3-04, Ch5).

**아인슈타인 관계**: $D = k_BT/\gamma$ 는 FDT $\langle\xi\xi\rangle = 2\gamma k_BT\delta$ 의 직접 귀결이다 (→ Ch2-03). 아인슈타인 관계는 FDT 의 가장 단순한 수송 계수 버전이다.

---

## 🪜 창발

**L2 arrow-of-time**: 시간 역방향($\gamma \to -\gamma$)으로 가면 마찰력이 가속력이 된다. 하지만 FDT 에서 요동도 $\langle\xi^2\rangle = 2|\gamma|k_BT$ 로 같이 변해야 한다. 방향을 바꾸면 계가 가열된다 — 시간의 화살이 FDT 에 새겨져 있다.

**L3 quantum-information**: 양자 계에서 FDT 는 KMS(Kubo-Martin-Schwinger) 조건으로 일반화된다. 열 상태(thermal state)를 정의하는 근본 조건이 FDT 다.

**L3 QFT**: 열장 이론(Thermal Field Theory)에서 실시간 그린 함수 형식이 FDT 를 자동으로 내장한다. Schwinger-Keldysh 형식이 FDT 의 장론 버전이다.

---

## 📐 예측·반증

**예측 1**: 브라운 입자의 점성 마찰 $\gamma$ 를 바꾸면(예: 용매 변화), 위치 요동 $\langle x^2(t)\rangle = 2Dt = 2(k_BT/\gamma)t$ 의 기울기가 $1/\gamma$ 에 비례해야 한다. 정밀 DLS 실험으로 확인 가능.

**예측 2**: 주파수 $\omega$ 에서의 역학 응답 $\chi''(\omega)$ 와 자기상관 스펙트럼 $\tilde{C}(\omega)$ 의 비율이 $2k_BT/\omega$ = 상수 × $T$ 여야 한다. 온도를 바꾸면 비율이 $T$ 에 비례하여 변해야 한다.

**반증 조건**: 비평형 정상 상태에서 유효 온도를 도입하지 않고 표준 FDT 가 성립한다고 주장하면 반증 가능하다 — 능동 물질(active matter), 세포 내 수송, ATP 구동 계에서 위반이 체계적으로 관측된다.

---

## 🤔 다음 질문

1. **확산과 이동도**: $\langle\xi^2\rangle = 2\gamma k_BT$ 에서 어떻게 $D = k_BT/\gamma$ 가 나오는가? 확산계수와 이동도는 왜 온도로 묶이는가? → **Ch2-03 확산과 이동도**

2. **전기 회로**: 저항기에서 FDT 는 어떤 모습인가? 왜 $\langle V^2\rangle = 4k_TBR\Delta f$ 인가? → **Ch2-04 존슨-나이퀴스트 잡음**

3. **일반 수송계수**: 점성, 열전도, 확산 계수를 모두 같은 원리로 쓸 수 있는가? → **Ch2-05 그린-쿠보 관계**

---

### 실험 1 — 랑주뱅 시뮬레이션: 자기상관 vs 응답 함수 대조 (FDT 검증)

```python
import numpy as np
import matplotlib.pyplot as plt

def fdt_verification(gamma=1.0, m=1.0, kT=1.0, dt=0.005,
                     N=500000, n_runs=20, seed=0):
    """
    랑주뱅 방정식으로 FDT 검증:
    1. 평형 시계열 → 속도 자기상관 C(t) = ⟨v(0)v(t)⟩
    2. 작은 임펄스 응답 → χ(t) = ⟨v(t)⟩ / f₀
    3. 비교: C(t) = (kT/m) exp(-γt/m)
             χ(t) = (1/m) exp(-γt/m)
    → C(t) / χ(t) = kT 이어야 함 (FDT)
    """
    rng = np.random.default_rng(seed)
    tau = m / gamma
    sigma = np.sqrt(2 * gamma * kT / dt)

    # ─── 1. 평형 자기상관 C(t) ───
    all_corrs = []
    lag_max = 500  # 상관 지연 최대

    for run in range(n_runs):
        v = 0.0
        vs = np.empty(N)
        for i in range(N):
            v += (-gamma * v / m + sigma * rng.standard_normal() / m) * dt
            vs[i] = v

        # FFT 로 자기상관 계산
        vs_centered = vs - vs.mean()
        fft_v = np.fft.rfft(vs_centered, n=2*N)
        corr_full = np.fft.irfft(fft_v * np.conj(fft_v))[:N]
        corr_full /= (N - np.arange(N))
        all_corrs.append(corr_full[:lag_max])

    C_meas = np.mean(all_corrs, axis=0)
    t_lag = np.arange(lag_max) * dt

    # ─── 2. 임펄스 응답 χ(t) ───
    f0 = 0.1 * kT  # 작은 힘
    chi_runs = []
    for run in range(n_runs):
        v = 0.0
        v_resp = 0.0
        vs_free = []
        vs_forced = []
        for i in range(N):
            noise = rng.standard_normal()
            # 자유 운동
            v += (-gamma * v / m + sigma * noise / m) * dt
            vs_free.append(v)
            # 임펄스: 첫 스텝에만 f0 적용
            if i == 0:
                v_resp = f0 / m  # 임펄스 → 속도 킥
            else:
                v_resp += (-gamma * v_resp / m + sigma * noise / m) * dt
            vs_forced.append(v_resp)
        chi_run = (np.array(vs_forced[:lag_max]) - np.array(vs_free[:lag_max])) / f0
        chi_runs.append(chi_run)

    chi_meas = np.mean(chi_runs, axis=0)

    # ─── 이론 곡선 ───
    C_theory = (kT / m) * np.exp(-t_lag / tau)
    chi_theory = (1.0 / m) * np.exp(-t_lag / tau)

    # ─── 플롯 ───
    fig, axes = plt.subplots(1, 3, figsize=(15, 5))

    axes[0].plot(t_lag, C_meas / C_meas[0], 'b-', label='$C(t)$ 측정', lw=1.5)
    axes[0].plot(t_lag, C_theory / C_theory[0], 'r--', label=r'$\exp(-t/\tau)$ 이론', lw=1.5)
    axes[0].set_xlabel('$t$')
    axes[0].set_ylabel(r'$C(t)/C(0)$')
    axes[0].set_title('속도 자기상관 함수')
    axes[0].legend(); axes[0].grid(True, alpha=0.3)

    axes[1].plot(t_lag, chi_meas / chi_meas[0], 'g-', label=r'$\chi(t)$ 측정', lw=1.5)
    axes[1].plot(t_lag, chi_theory / chi_theory[0], 'r--', label=r'$\exp(-t/\tau)$ 이론', lw=1.5)
    axes[1].set_xlabel('$t$')
    axes[1].set_ylabel(r'$\chi(t)/\chi(0)$')
    axes[1].set_title('응답 함수 (임펄스)')
    axes[1].legend(); axes[1].grid(True, alpha=0.3)

    # FDT 검증: C(t)/χ(t) = kT
    ratio = C_meas / (chi_meas + 1e-12)
    axes[2].plot(t_lag[1:20], ratio[1:20], 'ko-', label=r'$C(t)/\chi(t)$ 측정', markersize=5)
    axes[2].axhline(kT, color='r', linestyle='--', label=f'$k_BT = {kT}$ (이론)')
    axes[2].set_xlabel('$t$')
    axes[2].set_ylabel(r'$C(t)/\chi(t)$')
    axes[2].set_title(r'FDT 검증: $C(t)/\chi(t) = k_BT$')
    axes[2].legend(); axes[2].grid(True, alpha=0.3)

    plt.tight_layout()
    plt.savefig('fdt_verification.png', dpi=150)
    plt.show()

    print(f"FDT 검증 결과 (γ={gamma}, m={m}, kT={kT})")
    print(f"  C(0) = {C_meas[0]:.4f}  (이론: kT/m = {kT/m:.4f})")
    print(f"  χ(0) = {chi_meas[0]:.4f}  (이론: 1/m  = {1/m:.4f})")
    print(f"  C(0)/χ(0) = {C_meas[0]/chi_meas[0]:.4f}  (이론: kT = {kT:.4f})")

fdt_verification()
```

---

### 실험 2 — 요동 세기 $B = \gamma k_BT$ 의 다양한 $\gamma, T$ 검증

```python
import numpy as np
import matplotlib.pyplot as plt

def verify_B_gamma_kT(params, dt=0.005, N=300000, n_runs=30, seed=1):
    """
    요동-소산 정리: B = γ kT
    각 (γ, kT) 에서 랑주뱅 시뮬레이션 → 속도 분산 ⟨v²⟩ = kT/m 확인
    그리고 요동 세기 B_measured = γ * ⟨v²⟩ * m 계산 → γ kT 와 비교
    """
    rng = np.random.default_rng(seed)
    m = 1.0
    results = []

    for gamma, kT in params:
        sigma = np.sqrt(2 * gamma * kT / dt)
        var_v_list = []
        for r in range(n_runs):
            v = 0.0
            vs = np.empty(N)
            for i in range(N):
                v += (-gamma * v / m + sigma * rng.standard_normal() / m) * dt
                vs[i] = v
            var_v_list.append(np.var(vs[N//2:]))  # 후반부만 사용

        var_v = np.mean(var_v_list)
        kT_measured = m * var_v
        B_measured = gamma * m * var_v  # B = γ * m * ⟨v²⟩
        B_theory = gamma * kT
        results.append({
            'gamma': gamma, 'kT': kT,
            'kT_measured': kT_measured,
            'B_measured': B_measured,
            'B_theory': B_theory,
            'ratio': B_measured / B_theory
        })

    print(f"\n{'γ':>6} {'kT':>6} {'kT_meas':>10} {'B_meas':>10} {'B_theory':>10} {'ratio':>8}")
    print("-" * 60)
    for r in results:
        print(f"{r['gamma']:6.2f} {r['kT']:6.2f} {r['kT_measured']:10.4f} "
              f"{r['B_measured']:10.4f} {r['B_theory']:10.4f} {r['ratio']:8.4f}")

    gammas = [r['gamma'] for r in results]
    kTs = [r['kT'] for r in results]
    B_meas = [r['B_measured'] for r in results]
    B_theo = [r['B_theory'] for r in results]
    ratios = [r['ratio'] for r in results]

    fig, axes = plt.subplots(1, 2, figsize=(12, 5))

    axes[0].scatter(B_theo, B_meas, c='blue', zorder=3, label='시뮬레이션')
    max_B = max(B_theo)
    axes[0].plot([0, max_B], [0, max_B], 'r--', label='$B_{\\rm meas} = B_{\\rm theory}$')
    axes[0].set_xlabel(r'$B_{\rm theory} = \gamma k_BT$')
    axes[0].set_ylabel(r'$B_{\rm measured} = m\gamma\langle v^2\rangle$')
    axes[0].set_title(r'요동 세기 $B = \gamma k_BT$ 검증')
    axes[0].legend(); axes[0].grid(True, alpha=0.3)

    axes[1].bar(range(len(ratios)), ratios, color='steelblue')
    axes[1].axhline(1.0, color='r', linestyle='--')
    axes[1].set_xticks(range(len(ratios)))
    axes[1].set_xticklabels([f'γ={g},kT={k}' for g, k in zip(gammas, kTs)], rotation=30, ha='right', fontsize=8)
    axes[1].set_ylabel(r'$B_{\rm meas}/B_{\rm theory}$')
    axes[1].set_title(r'$B_{\rm meas}/B_{\rm theory}$ (1이어야 함)')
    axes[1].grid(True, alpha=0.3)

    plt.tight_layout()
    plt.savefig('fdt_B_verification.png', dpi=150)
    plt.show()

params = [(0.5, 1.0), (1.0, 1.0), (2.0, 1.0), (1.0, 2.0), (1.0, 0.5), (2.0, 2.0)]
verify_B_gamma_kT(params)
```

---

## 📝 연습문제

<details>
<summary><b>연습문제 1 [기초] — 1D 랑주뱅: $B = \gamma k_BT$ 손 유도</b></summary>

**문제**: 랑주뱅 방정식 $m\dot{v} = -\gamma v + \xi(t)$ 에서, 요동력 상관 $\langle \xi(t)\xi(t') \rangle = 2B\delta(t-t')$ 을 가정할 때 정상 상태 속도 분산 $\langle v^2 \rangle_{\rm ss}$ 를 계산하고, 등분배 정리 $\langle v^2 \rangle = k_BT/m$ 에서 $B = \gamma k_BT$ 임을 유도하라.

**풀이**:

$m\dot{v} + \gamma v = \xi(t)$ 의 해: $v(t) = \int_{-\infty}^t \frac{e^{-\gamma(t-s)/m}}{m}\xi(s)\,ds$ (정상상태)

$$\langle v^2(t) \rangle = \frac{1}{m^2}\int_{-\infty}^t\int_{-\infty}^t e^{-\gamma(t-s)/m}e^{-\gamma(t-s')/m}\langle\xi(s)\xi(s')\rangle\,ds\,ds'$$

$\langle\xi(s)\xi(s')\rangle = 2B\delta(s-s')$ 대입:

$$\langle v^2 \rangle = \frac{2B}{m^2}\int_{-\infty}^t e^{-2\gamma(t-s)/m}\,ds = \frac{2B}{m^2}\cdot\frac{m}{2\gamma} = \frac{B}{m\gamma}$$

등분배: $\langle v^2 \rangle = k_BT/m$

$$\frac{B}{m\gamma} = \frac{k_BT}{m} \implies \boxed{B = \gamma k_BT} \quad \square$$

</details>

<details>
<summary><b>연습문제 2 [심화] — 일반화 랑주뱅 방정식과 기억핵</b></summary>

**문제**: 마르코프 가정을 버리고, 마찰력이 기억핵 $K(t-t')$ 을 통해 과거 속도에 의존한다:
$$m\dot{v}(t) = -\int_0^t K(t-t')v(t')\,dt' + \xi(t)$$
요동력 상관이 $\langle\xi(t)\xi(t')\rangle = k_BT\,K(t-t')$ 여야 함을 등분배 정리로부터 보여라. 이것이 일반화 FDT 의 형태임을 설명하라.

**풀이**:

라플라스 변환 $\tilde{f}(s) = \int_0^\infty f(t)e^{-st}dt$ 를 취하면:

$$ms\tilde{v}(s) - mv_0 = -\tilde{K}(s)\tilde{v}(s) + \tilde{\xi}(s)$$

$$\tilde{v}(s) = \frac{mv_0 + \tilde{\xi}(s)}{ms + \tilde{K}(s)} \equiv G(s)[mv_0 + \tilde{\xi}(s)]$$

여기서 $G(s) = [ms + \tilde{K}(s)]^{-1}$ 는 동역학 그린 함수.

정상 상태 속도 분산 (초기 조건 무관):

$$\langle v^2\rangle_{\rm ss} = \int_0^\infty\int_0^\infty G(t)G(t')\langle\xi(t)\xi(t')\rangle\,dt\,dt'$$

$\langle\xi(t)\xi(t')\rangle = k_BT K(t-t')$ 가정 → 파르세발 정리로:

$$\langle v^2\rangle_{\rm ss} = k_BT\int_{-\infty}^\infty \frac{\tilde{K}''(\omega)}{|{-im\omega + \tilde{K}(\omega)}|^2}\frac{d\omega}{2\pi}$$

$K(t) > 0$ (양의 소산) 이면 이 적분은 $1/m$ 으로 수렴해:

$$\langle v^2\rangle_{\rm ss} = \frac{k_BT}{m}$$

즉 등분배 정리와 자동으로 일치한다. 따라서 $\langle\xi\xi'\rangle = k_BT K(t-t')$ 이 *필요충분조건* 이다.

이것이 **일반화 FDT**: 기억핵(마찰의 시간 구조)이 요동 상관의 시간 구조와 같아야 한다. 마르코프 극한 $K(t-t') = 2\gamma\delta(t-t')$ 로 표준 FDT 로 환원된다. $\square$

</details>

<details>
<summary><b>연습문제 3 [논문 비평] — Kubo (1966) "The fluctuation-dissipation theorem"</b></summary>

**문제**: Kubo (1966, *Rep. Prog. Phys.* 29, 255) 는 FDT 를 선형 응답 이론의 맥락에서 일반적으로 정리했다. (1) Kubo 공식 $\chi_{AB}(t) = -\theta(t)\langle[\hat{A}(t), \hat{B}(0)]\rangle/i\hbar$ 와 고전 FDT 의 관계를 설명하라. (2) "세밀 균형" 과 FDT 의 논리적 연결을 논하라. (3) 비평: 이 정리의 실용적 한계는 무엇인가?

**비평**:

**(1) 쿠보 공식 vs 고전 FDT:**

쿠보 공식은 양자 역학적 응답 함수를 교환자(commutator)로 표현한다. 고전 극한($\hbar \to 0$)에서 $[\hat{A}, \hat{B}]/i\hbar \to \{A, B\}_{\rm Poisson}$ 이고, 이를 통해 고전 FDT 로 수렴한다. 핵심 차이: 양자 버전에서는 $t < 0$ 의 인과율이 교환자의 영점($[\hat{A}(t), \hat{B}(0)] = 0$ for $t < 0$)으로 자동 구현된다.

**(2) 세밀 균형과 FDT:**

세밀 균형(detailed balance): 평형에서 미시적 전이율이 앞·뒤로 같다. 이것을 마스터 방정식 수준에서 표현하면 $p_n W_{n\to m} = p_m W_{m\to n}$ 이다. 랑주뱅 동역학으로 내려오면 세밀 균형 = $\langle\xi(t)\xi(t')\rangle = 2\gamma k_BT\delta(t-t')$. 즉 FDT 는 세밀 균형의 연속·동역학 버전이다.

**(3) 실용적 한계:**

- **선형 응답만**: $f$ 가 클 때 비선형 효과, 고조파 생성이 생겨 FDT 가 깨진다.
- **평형 가정**: 비평형 정상 상태, 능동 시스템에서 $T_{\rm eff} \neq T$ 가 등장한다.
- **관측 시간 문제**: 완화 시간 $\tau$ 보다 짧은 시간 척도에서는 기억 효과가 중요하고, 이산 뜀뛰기(jump process) 계는 연속 마르코프 가정을 넘어선다.
- **계산 비용**: 그린-쿠보 관계(Ch2-05)로 비평형 수송 계수를 계산할 때, 충분한 상관 시간 $\tau_{\rm corr}$ 이 필요해 큰 계의 시뮬레이션이 어렵다.

</details>

---

🧩 **Principle** — 마찰과 요동은 같은 뿌리다: $\langle\xi(t)\xi(0)\rangle = 2\gamma k_BT\delta(t)$. 열 평형에서 이 둘은 분리 불가능하며, 마찰 $\gamma$ 가 크면 요동도 반드시 강해진다. 아인슈타인 관계 $D = k_BT/\gamma$ 는 이 분리 불가능성의 가장 단순한 수송 표현이다.

🔬 **Boundary** — 강한 결합(일반화 랑주뱅), 비평형 정상 상태($T_{\rm eff} \neq T$), 양자 영역($\hbar\omega \gtrsim k_BT$)에서 표준 FDT 가 수정된다. 하지만 더 일반화된 FDT 형태가 항상 존재한다.

🪜 **Emergence** — FDT 는 위 레이어로 올라갈수록 깊어진다: 그린-쿠보 관계(Ch2-05)로 수송계수 통일, 야르진스키 등식(Ch5-04)으로 비평형 확장, 양자 KMS 조건(L3)으로 양자 일반화, 그리고 Schwinger-Keldysh 실시간 형식(L3 QFT)으로 완결된다.

---

<div align="center">

[◀ 이전: 요동과 응답](./01-fluctuation-and-response.md) · [📚 README](../README.md) · [다음: 확산과 이동도 ▶](./03-diffusion-and-mobility.md)

</div>
