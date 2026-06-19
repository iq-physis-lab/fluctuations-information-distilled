# 요동과 응답

> **핵심 명제:** 평형에서의 자발적 요동 크기가 외부 약한 자극에 대한 감수율 $\chi$ 를 *결정*한다.  
> 이 연결이 선형응답 이론의 출발점이며, 요동과 소산이 한 뿌리임을 예고한다.

---

## 🎯 핵심 질문

평형 상태에서 아무런 외부 힘 없이 자발적으로 요동하는 물리량 $A$ 가 있다.  
이 요동의 *크기* — $\langle \delta A^2 \rangle$ — 가 왜 외부 자극 $f$ 에 대한 응답(감수율) $\chi$ 와 같은 정보를 담고 있을까?

두 질문이 같은 질문인 것처럼 보이지 않는다:

- **요동 질문**: "평형에서 $A$ 는 평균 주위에서 얼마나 크게 흔들리는가?"
- **응답 질문**: "작은 외부장 $f$ 를 걸면 $\langle A \rangle$ 는 얼마나 바뀌는가?"

그러나 이 두 질문의 답은 같은 물리량으로 연결된다. 이것이 **요동-응답 정리(fluctuation-response theorem)**이며, 요동-소산 정리(FDT)의 정적(static) 버전이다.

평형에서 *아무것도 건드리지 않아도* 이미 모든 응답 정보가 요동 속에 암호화되어 있다.  
실험 없이, 힘을 가하지 않고, 순수 평형 요동의 시계열만으로 계의 선형 응답을 완전히 예측할 수 있다.

---

## 🌍 어디서 나타나나

**① 브라운 입자의 이동도**: 콜로이드 입자는 아무런 외부 힘 없이도 끊임없이 무작위 위치를 오간다. 이 위치 요동 $\langle x^2 \rangle$ 의 크기가 바로 작은 힘 $f$ 에 대한 입자의 이동도 $\mu$ 를 결정한다 (→ Ch2-03 확산과 이동도).

**② 자기 감수율**: 스핀 계(spin system)에 약한 외부 자기장을 걸면 자화(magnetization)이 생긴다. 이 감수율 $\chi_M = \partial \langle M \rangle / \partial H$ 는, 외부장 없는 평형에서의 자화 요동 $\langle \delta M^2 \rangle / (k_B T)$ 와 정확히 같다.

**③ 유전 감수율**: 극성 액체(물, 에탄올)에 전기장을 걸면 분극이 생긴다. 감수율 $\epsilon(\omega)$ 의 허수부(흡수)는 자발 쌍극자 요동의 스펙트럼 밀도와 연결된다.

**④ 압축률**: 이상 기체에 압력을 가하면 부피가 줄어든다. 등온 압축률 $\kappa_T = -(1/V)(\partial V/\partial P)_T$ 는 부피 요동 $\langle \delta V^2 \rangle / (k_B T V)$ 와 같다.

**⑤ 비열**: 열을 가하면 온도가 오른다. 비열 $C_V = (\partial \langle E \rangle / \partial T)_V$ 는 에너지 요동 $\langle \delta E^2 \rangle / (k_B T^2)$ 와 같다.

이 모든 경우에서 선형 응답(감수율)이 평형 요동으로 쓰인다 (→ L1 oscillations-waves-distilled 의 선형응답 장).

---

## 🔍 직관의 함정

**함정 1: "평형은 조용하니까 응답도 따로 측정해야 한다"**

틀렸다. 평형은 거시적으로는 고요하지만 미시적으로는 끊임없이 요동한다. 그 요동의 *시간 구조*(자기상관 함수)가 이미 응답 정보를 담고 있다. 자발 요동과 유발 응답은 *같은 동역학 메커니즘*에서 나온다.

**함정 2: "응답은 외부 힘이 있을 때만 정의된다"**

감수율 $\chi$ 는 $f \to 0$ 극한의 응답 비율이므로, 외부 힘이 실제로 필요하지 않다. 시간 반전 대칭이 살아 있는 평형에서는 요동 자체가 모든 선형 응답을 결정한다.

**함정 3: "큰 계에서는 요동이 사라지니까 무의미하다"**

$N$ 입자계에서 $\langle \delta A^2 \rangle \propto 1/N$ 이지만, 감수율 $\chi \propto N$ 이므로 곱 $\langle \delta A^2 \rangle \cdot N$ 은 유한하게 남는다 (→ Ch1-04 요동의 스케일). 요동이 *작아지는 것* 이 문제가 아니라, 요동과 응답의 비율이 일정하게 유지된다.

**함정 4: "정적(static) 결과는 동역학과 관계없다"**

정적 감수율 $\chi$ 가 평형 요동과 연결되는 것은 동역학 FDT ($\chi''(\omega)$ ↔ 스펙트럼 밀도)의 $\omega \to 0$ 극한이다. 정적 결과는 더 깊은 동역학 등식의 특수 경우다.

---

## ⚙️ 제1원리 유도

### 1. 설정: 약한 외부 자극과 해밀토니언 변화

계의 기준 해밀토니언 $H_0$ 에 약한 외부장 $f$ 를 켜면 (시간 $t = 0$ 부터):

$$H = H_0 - f \cdot A$$

여기서 $A$ 는 관측량 (예: 자화, 위치, 에너지). $f \ll 1$ 이라 선형 응답만 고려한다.

### 2. 정적 요동-응답 등식 (Equilibrium fluctuation-response)

**목표**: $\langle A \rangle_f - \langle A \rangle_0 = \chi \cdot f$ 에서 $\chi$ 를 평형 요동으로 표현.

분배함수:
$$Z(f) = \text{Tr}\left[e^{-\beta(H_0 - fA)}\right] = Z_0 \left\langle e^{\beta f A} \right\rangle_0$$

$f$ 에 대한 $\langle A \rangle_f$ 의 도함수:

$$\frac{\partial \langle A \rangle_f}{\partial f}\bigg|_{f=0} = \frac{\partial}{\partial f} \frac{\text{Tr}[A\, e^{-\beta(H_0 - fA)}]}{Z(f)}\bigg|_{f=0}$$

분자 미분:
$$\frac{\partial}{\partial f}\text{Tr}[A e^{-\beta(H_0 - fA)}]\bigg|_{f=0} = \beta \text{Tr}[A^2 e^{-\beta H_0}] = \beta Z_0 \langle A^2 \rangle_0$$

분모 미분:
$$\frac{\partial Z(f)}{\partial f}\bigg|_{f=0} = \beta \text{Tr}[A e^{-\beta H_0}] = \beta Z_0 \langle A \rangle_0$$

몫의 미분 규칙으로:

$$\chi \equiv \frac{\partial \langle A \rangle_f}{\partial f}\bigg|_{f=0} = \beta \langle A^2 \rangle_0 - \beta \langle A \rangle_0^2 = \beta \langle \delta A^2 \rangle_0$$

$$\boxed{\chi = \frac{\langle \delta A^2 \rangle}{k_B T}}$$

$\square$

이것이 **정적 요동-응답 정리**다. 감수율(선형 응답)이 평형 요동 분산 나누기 온도와 같다.

### 3. 예시: 자기 감수율

스핀 계에서 $A = M$ (자화), $f = H$ (자기장):

$$\chi_M = \frac{\langle \delta M^2 \rangle}{k_B T}$$

퀴리 법칙 $\chi_M = C/T$ 에서 $\langle \delta M^2 \rangle = C k_B$ = 상수 (T 무관) 가 확인된다.

### 4. 예시: 등온 압축률

$A = V$ (부피), $f = -P$ (압력):

$$\kappa_T \equiv -\frac{1}{V}\frac{\partial V}{\partial P}\bigg|_T = \frac{\langle \delta V^2 \rangle}{k_B T V}$$

### 5. 동역학으로의 확장 — 감수율의 시간 구조

외부장이 시간 의존 $f(t) = f_0 e^{-i\omega t}$ 이면 응답도 시간 의존:

$$\langle A(t) \rangle = \int_{-\infty}^t \chi(t - t') f(t') \, dt'$$

인과율: $\chi(t-t') = 0$ for $t < t'$.

푸리에 변환된 감수율 $\tilde{\chi}(\omega) = \chi'(\omega) + i\chi''(\omega)$ 에 대해:

**쿠보 공식 (Kubo formula)**:

$$\tilde{\chi}(\omega) = \int_0^\infty \chi(t) e^{i\omega t} dt$$

여기서 시간 응답 함수 $\chi(t)$ 는 자기상관 함수의 미분으로:

$$\chi(t) = -\frac{1}{k_B T} \frac{d}{dt} \langle \delta A(0) \delta A(t) \rangle_{\text{eq}}, \quad t > 0$$

$\square$

이를 **쿠보 공식** 또는 **동역학 요동-응답 정리**라 한다 (→ Ch2-02 에서 전개).

### 6. 흡수와 스펙트럼 밀도

$\tilde{\chi}''(\omega)$ (감수율 허수부, 흡수) 와 자기상관 함수의 스펙트럼 밀도 $S_{AA}(\omega) = \int_{-\infty}^\infty \langle \delta A(0) \delta A(t) \rangle e^{i\omega t} dt$ 의 관계:

$$\chi''(\omega) = \frac{\omega}{2 k_B T} S_{AA}(\omega)$$

$\square$

이것이 동역학 FDT 의 기본 형태이며, $\omega \to 0$ 극한이 정적 요동-응답 정리로 수렴한다.

---

## 🧪 실험·관측 증거

**① 비열 측정 vs 에너지 요동**: 나노 클러스터의 비열 $C_V$ 를 열량계로 측정하고, 동시에 에너지 요동 $\langle \delta E^2 \rangle$ 을 X선 산란 스펙트럼에서 추출해 $C_V = \langle \delta E^2 \rangle/(k_B T^2)$ 를 검증 (Brandbyge & Jacobsen, 1997).

**② 자기 감수율 직접 측정**: 상자성 재료에 대해 SQUID 로 잰 $\chi_M(T)$ 와 중성자 산란으로 잰 자화 요동 스펙트럼 $S_{MM}(\omega)$ 의 $\omega \to 0$ 극한을 비교해 일치 확인 (Mezei et al., 1987).

**③ 광 산란 스펙트럼**: 레이저 동적 광 산란(DLS)으로 콜로이드 입자의 위치 요동 자기상관 함수 $C(t) = \langle \delta x(0) \delta x(t) \rangle$ 를 측정하고, 이로부터 이동도 $\mu$ 를 추출해 직접 측정한 이동도와 일치 확인.

**④ 생물물리: 막 열린도와 이온 전도**: 이온 채널 전류 요동 분산 $\langle \delta I^2 \rangle$ 에서 채널 전도도 $g = \langle \delta I^2 \rangle / (k_B T V)$ 를 예측하고 패치 클램프 측정과 비교.

---

## 🔬 경계

**① 강한 외부장**: $f$ 가 충분히 크면 비선형 응답이 시작되고 $\chi = \langle \delta A^2 \rangle / k_B T$ 가 깨진다. 고차 항 $\chi^{(2)}, \chi^{(3)}$ 이 필요해진다.

**② 비평형 정상 상태**: 전류가 흐르는 저항, 전단 흐름 속 유체처럼 비평형 정상 상태에서는 요동과 응답의 비율이 온도로 결정되지 않는다. "유효 온도" $T_{\text{eff}} \neq T_{\text{bath}}$ 가 등장한다 (→ Ch5-04 요동 정리와 정보).

**③ 임계점**: 2차 상전이 임계점 근방에서 $\langle \delta A^2 \rangle \to \infty$ 이면 $\chi \to \infty$ (임계 발산). 요동-응답 정리는 여전히 성립하지만 두 양 모두 발산하므로 비율 $\chi / \langle \delta A^2 \rangle = 1/k_B T$ 는 유한하다.

**④ 양자 계**: 저온 양자 계에서는 $\hbar\omega \gg k_B T$ 인 모드가 존재하고, FDT 는 양자 버전으로 교체된다: $S_{AA}(\omega) = (2 k_B T / \omega) \chi''(\omega)$ 대신 $\hbar \coth(\hbar\omega/2k_BT)$ 인자가 들어간다 (→ Ch6-01 양자 요동).

---

## 🧬 횡단 원리

**요동 = 정보**: 정적 감수율 $\chi = \langle \delta A^2 \rangle / k_B T$ 는 단순히 수식이 아니다. 이것은 "평형 요동 속에 이미 응답 정보가 들어 있다" 는 것을 의미한다. 이것의 정보이론적 해석은 피셔 정보(Fisher information)와 연결된다: 매개변수 $f$ 에 대한 피셔 정보 $\mathcal{I}(f) = \langle (\partial \ln p / \partial f)^2 \rangle = \beta^2 \langle \delta A^2 \rangle = \beta \chi$ (→ Ch3-04 상호정보와 상관).

**엔트로피와의 관계**: 자유에너지 $F(f) = -k_B T \ln Z(f)$ 에서 $\partial^2 F / \partial f^2 = -k_B T \chi$. 즉 감수율은 자유에너지의 곡률(= 확률 분포의 log-likelihood 곡률)이다.

**선형성의 보편성**: 선형응답 이론이 적용되는 한 (약한 자극 한계), 감수율은 *항상* 평형 요동으로 표현된다. 이 보편성이 FDT 를 단순한 공식이 아니라 깊은 원리로 만든다 (→ Ch2-02, L1 oscillations).

---

## 🪜 창발

**위 레이어로의 창발**: 요동-응답 정리는 여기서는 평형 통계역학의 결과로 도출된다. 위로 올라가면:

- **L3 quantum-information**: 양자 계에서는 $\chi = \beta \langle \delta A^2 \rangle$ 가 Kubo-Martin-Schwinger(KMS) 조건으로 대체되며, 이것이 양자 FDT 의 출발점이다.
- **L3 quantum-field-theory**: 장론에서는 그린 함수(Green function)가 선형 응답과 연결되며, 산란 행렬(S-matrix)이 요동 스펙트럼을 결정한다.
- **정보 엔진**: 감수율 $\chi$ 가 크다는 것은 작은 신호에 민감하다는 것. 이것이 정보를 추출하는 능력과 연결된다 (→ Ch5-03 되먹임과 정보 엔진).

---

## 📐 예측·반증

**검증 가능 예측 1**: 콜로이드 계에서 DLS 로 측정한 $\langle \delta x^2 \rangle$ 와 점성 실험으로 측정한 이동도 $\mu$ 의 비율이 $k_B T$ 와 같아야 한다. 오차 1% 이내 확인 가능.

**검증 가능 예측 2**: 자성체를 임계점에 접근시키면 $\langle \delta M^2 \rangle$ 과 $\chi_M$ 이 같은 지수로 발산해야 한다. 임계 지수의 비율 $\gamma = \gamma'$ (위 임계 지수 = 아래 임계 지수) 가 검증 가능하다.

**반증 조건**: 비평형 정상 상태에서 유효 온도 $T_{\text{eff}}$ 를 도입하지 않고 $\chi = \langle \delta A^2 \rangle / k_B T$ 가 성립한다고 주장하면 반증 가능하다 — 전단 흐름 실험이나 능동 입자(active matter) 실험에서 위반이 체계적으로 관측된다.

---

## 🤔 다음 질문

1. **동역학적 FDT**: $\chi$ 가 정적 요동으로 표현된다면, 시간 의존 응답 $\chi(t)$ 는 시간 의존 자기상관 $C(t) = \langle \delta A(0) \delta A(t) \rangle$ 와 어떻게 연결되는가? → **Ch2-02 요동-소산 정리**

2. **마찰과 요동**: 요동이 응답을 결정한다면, 마찰(소산)은? $\gamma$ 는 어디서 오는가? $\chi$ 와 $\gamma$ 는 결국 같은 뿌리인가? → **Ch2-02**

3. **확산과 이동도**: 이동도 $\mu$ 와 확산계수 $D$ 는 어떻게 연결되는가? → **Ch2-03**

---

```python
### 실험 1 — 정적 요동-응답 정리 수치 검증: ⟨δA²⟩/kT = χ

import numpy as np
import matplotlib.pyplot as plt

def verify_fluctuation_response(beta_values, N_spins=1000, n_samples=50000, seed=42):
    """
    1D Ising 모델 (평균장 근사)에서 자화 요동과 자기 감수율 비교.
    H = -J * sum(si) * m_avg (평균장) → 자화 m = tanh(beta J m)
    감수율 χ = beta * (1 - m^2)  (자기장 f=0 근방 선형 응답)
    요동    ⟨δm²⟩ = (1 - m^2) / N_spins
    → χ * N_spins = beta * ⟨δm²⟩ * N_spins 를 비교
    """
    rng = np.random.default_rng(seed)
    J = 1.0

    chi_theory = []
    delta_m2_measured = []
    betas = []

    for beta in beta_values:
        # 평균장 자화 (고온 상: T > Tc, Tc = J/kB 에서 m=0)
        # 여기서는 β*J < 1 (고온) 가정 → m=0
        if beta * J < 1.0:
            m_eq = 0.0
        else:
            # 수치로 자기 일관 방정식 풀기
            m = 0.5
            for _ in range(1000):
                m = np.tanh(beta * J * m)
            m_eq = m

        # 이론 감수율 χ = β(1 - m²)  [per spin]
        chi_th = beta * (1.0 - m_eq**2)
        chi_theory.append(chi_th * N_spins)  # extensive

        # MC 샘플링으로 ⟨δm²⟩ 측정
        # 각 스핀 독립 (평균장 근사)
        h_eff = J * m_eq
        p_up = np.exp(beta * h_eff) / (np.exp(beta * h_eff) + np.exp(-beta * h_eff))
        spins = 2 * (rng.random((n_samples, N_spins)) < p_up).astype(float) - 1
        m_samples = spins.mean(axis=1)
        var_m = np.var(m_samples)
        delta_m2_measured.append(var_m * N_spins)  # extensive: N * ⟨δm²⟩
        betas.append(beta)

    chi_theory = np.array(chi_theory)
    delta_m2_N = np.array(delta_m2_measured)
    # 요동-응답: chi = beta * N * ⟨δm²⟩
    chi_from_fluct = np.array(betas) * delta_m2_N

    fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 5))

    ax1.plot(betas, chi_theory, 'b-o', label=r'$\chi_{\rm theory} = N\beta(1-m^2)$', markersize=4)
    ax1.plot(betas, chi_from_fluct, 'r--s', label=r'$\beta \cdot N\langle\delta m^2\rangle$', markersize=4)
    ax1.set_xlabel(r'역온도 $\beta J$')
    ax1.set_ylabel(r'자기 감수율 $N\chi$')
    ax1.set_title(r'정적 요동-응답 정리: $\chi = \beta\langle\delta A^2\rangle$')
    ax1.legend()
    ax1.grid(True, alpha=0.3)

    ratio = chi_from_fluct / chi_theory
    ax2.plot(betas, ratio, 'k-o', markersize=4)
    ax2.axhline(1.0, color='red', linestyle='--', label='이상값 = 1')
    ax2.set_xlabel(r'역온도 $\beta J$')
    ax2.set_ylabel(r'$(\beta N\langle\delta m^2\rangle) / N\chi_{\rm theory}$')
    ax2.set_title('비율 (1에 가까울수록 요동-응답 등식 성립)')
    ax2.legend()
    ax2.grid(True, alpha=0.3)
    ax2.set_ylim(0.9, 1.1)

    plt.tight_layout()
    plt.savefig('fluctuation_response_check.png', dpi=150)
    plt.show()

    print("beta*J   chi_theory   chi_from_fluct   ratio")
    for b, ct, cf in zip(betas, chi_theory, chi_from_fluct):
        print(f"  {b:.2f}     {ct:.4f}       {cf:.4f}         {cf/ct:.4f}")

beta_values = np.linspace(0.1, 0.9, 9)
verify_fluctuation_response(beta_values)
```

---

```python
### 실험 2 — 연속 자유도: 조화 진동자의 응답과 위치 요동 비교

import numpy as np
import matplotlib.pyplot as plt

def harmonic_oscillator_response(T_values, k_spring=1.0, n_samples=200000, seed=0):
    """
    1D 조화 진동자 H = k x² / 2
    - 평형 위치 요동: ⟨x²⟩ = kT / k_spring  (등분배)
    - 정적 감수율:   χ = ∂⟨x⟩/∂f |_{f→0} = 1/k_spring  (f 는 작은 힘)
    - 요동-응답: χ = ⟨x²⟩ / (kT)  →  χ * kT = 1  (k_spring=1 이면)
    """
    rng = np.random.default_rng(seed)
    kB = 1.0

    chi_theory = 1.0 / k_spring  # 힘-위치 감수율

    chi_from_fluct = []
    for T in T_values:
        # 볼츠만 분포에서 위치 샘플
        sigma_x = np.sqrt(kB * T / k_spring)
        x_samples = rng.normal(0, sigma_x, n_samples)
        var_x = np.var(x_samples)
        chi_meas = var_x / (kB * T)
        chi_from_fluct.append(chi_meas)

    chi_from_fluct = np.array(chi_from_fluct)

    fig, axes = plt.subplots(1, 2, figsize=(12, 5))

    axes[0].plot(T_values, chi_from_fluct, 'b-o', label=r'$\langle x^2\rangle / k_BT$ (측정)', markersize=5)
    axes[0].axhline(chi_theory, color='r', linestyle='--', label=f'$1/k = {chi_theory:.2f}$ (이론)')
    axes[0].set_xlabel('온도 $T$')
    axes[0].set_ylabel(r'$\chi = \langle\delta x^2\rangle / k_BT$')
    axes[0].set_title(r'조화 진동자: 요동-응답 $\chi = \langle\delta x^2\rangle/k_BT$')
    axes[0].legend()
    axes[0].grid(True, alpha=0.3)

    axes[1].plot(T_values, chi_from_fluct / chi_theory, 'k-o', markersize=5)
    axes[1].axhline(1.0, color='red', linestyle='--', label='이상값 = 1')
    axes[1].set_xlabel('온도 $T$')
    axes[1].set_ylabel('측정 $\chi$ / 이론 $\chi$')
    axes[1].set_title('비율 검증 (온도 무관)')
    axes[1].legend()
    axes[1].grid(True, alpha=0.3)
    axes[1].set_ylim(0.95, 1.05)

    plt.tight_layout()
    plt.savefig('harmonic_response.png', dpi=150)
    plt.show()

    print(f"\n조화 진동자 (k={k_spring}): 이론 χ = {chi_theory:.4f}")
    print("T       χ_측정    χ_측정/χ_이론")
    for T, chi in zip(T_values, chi_from_fluct):
        print(f"{T:.2f}    {chi:.4f}     {chi/chi_theory:.4f}")

T_values = np.linspace(0.5, 3.0, 8)
harmonic_oscillator_response(T_values)
```

---

## 📝 연습문제

<details>
<summary><b>연습문제 1 [기초] — 비열과 에너지 요동</b></summary>

**문제**: 계의 에너지 $E$ 의 평형 요동 $\langle \delta E^2 \rangle$ 과 비열 $C_V = (\partial \langle E \rangle / \partial T)_V$ 의 관계를 정준 앙상블에서 유도하라.

**풀이**:

정준 앙상블에서 $\langle E \rangle = -\partial \ln Z / \partial \beta$ ($\beta = 1/k_BT$).

$$\langle E^2 \rangle - \langle E \rangle^2 = \frac{\partial^2 \ln Z}{\partial \beta^2}$$

한편:
$$C_V = \frac{\partial \langle E \rangle}{\partial T} = \frac{\partial \langle E \rangle}{\partial \beta} \cdot \frac{\partial \beta}{\partial T} = \left(-\frac{\partial^2 \ln Z}{\partial \beta^2}\right) \cdot \left(-\frac{1}{k_B T^2}\right) = \frac{\langle \delta E^2 \rangle}{k_B T^2}$$

따라서:
$$\boxed{C_V = \frac{\langle \delta E^2 \rangle}{k_B T^2}}$$

이것은 $A = E$, $f = \beta$ 로 놓은 정적 요동-응답 정리의 특수 경우다. $\square$

</details>

<details>
<summary><b>연습문제 2 [심화] — 쿠보 공식과 자기상관 함수의 관계 유도</b></summary>

**문제**: 시간 응답 함수 $\chi(t) = -\frac{1}{k_BT} \frac{d}{dt} \langle \delta A(0) \delta A(t) \rangle$ 임을 증명하라. (시간 반전 대칭을 이용하라.)

**풀이**:

랑주뱅 동역학에서, 약한 힘 $f(t')$ 가 시간 $t'$ 에 켜질 때 $t > t'$ 에서의 응답:

$$\langle \delta A(t) \rangle_f = \int_{-\infty}^t \chi(t-t') f(t') dt'$$

Heisenberg 표상에서 $f$ 에 대한 일차 섭동론:

$$\langle A(t) \rangle_f = \langle A(t) \rangle_0 + i\int_{-\infty}^t \langle [A(t), A(t')] \rangle_0 \frac{f(t')}{\hbar} dt' \quad \text{(양자 버전)}$$

고전 극한($\hbar \to 0$)에서 교환자 → 포아송 괄호 → 인과 응답:

$$\chi(t-t') = \frac{\beta}{t-t'} \frac{d}{dt}\langle \delta A(t) \delta A(t') \rangle_0 \cdot \theta(t-t')$$

더 직접적으로, 시간 균일 평형에서 $C(t) = \langle \delta A(0) \delta A(t) \rangle$:

$$\dot{C}(t) = \langle \delta \dot{A}(0) \delta A(t) \rangle$$

시간 반전 $t \to -t$: $C(t) = C(-t)$ (평형의 세밀 균형) →
$$\dot{C}(t) = -\dot{C}(-t) \implies \chi(t) = -\frac{\dot{C}(t)}{k_BT} \theta(t) \quad \square$$

</details>

<details>
<summary><b>연습문제 3 [논문 비평] — Callen & Welton (1951) 의 "Irreversibility and Generalized Noise"</b></summary>

**문제**: Callen & Welton (1951, *Phys. Rev.* 83, 34) 은 선형 수동 계의 임피던스 $Z(\omega)$ 와 열잡음 스펙트럼 밀도를 연결하는 일반 요동-소산 정리를 제시했다. 이 논문의 핵심 가정, 유도 방법, 그리고 이 문서에서 유도한 정적 요동-응답 정리와의 관계를 논하라. 어디에서 고전-양자 경계를 교차하는가?

**비평**:

**핵심 가정**: (1) 계가 선형 수동 (passive linear) 응답을 보인다. (2) 계가 열 저장소와 평형이다. (3) 인과율이 성립한다.

**유도 방법**: 양자 역학적 고조파 진동자 앙상블 모델에서 출발해, 임피던스의 실수부 $R(\omega) = \text{Re}[Z(\omega)]$ 와 전압 요동의 스펙트럼 밀도 $S_V(\omega)$ 를 연결:
$$S_V(\omega) = 2 R(\omega) \cdot \hbar\omega \cdot \left[\coth\left(\frac{\hbar\omega}{2k_BT}\right)\right]$$

고전 극한 $\hbar\omega \ll k_BT$: $\coth(\hbar\omega/2k_BT) \approx 2k_BT/\hbar\omega$ → $S_V(\omega) = 4k_BT R(\omega)$ = 존슨-나이퀴스트 공식 (→ Ch2-04).

**이 문서와의 관계**: Callen-Welton 은 이 문서의 정적 요동-응답 정리 $\chi = \langle\delta A^2\rangle/k_BT$ 의 동역학·양자 일반화다. 정적 버전은 $\omega \to 0$ + 고전 극한에서 얻어진다.

**고전-양자 경계**: $\hbar\omega \sim k_BT$ 에서 고전·양자 결과가 갈라진다. 상온에서 $k_BT \approx 25$ meV 이므로, 주파수 $\nu \sim 6$ THz ($\lambda \sim 50\,\mu\text{m}$, 적외선) 이상에서 양자 보정이 필수다. 마이크로파~광 주파수 회로와 광학 빗살(frequency comb) 잡음에서 양자 FDT 가 필수적으로 등장한다.

</details>

---

🧩 **Principle** — 평형 요동의 분산 $\langle \delta A^2 \rangle$ 이 약한 외부 자극에 대한 감수율 $\chi = \langle \delta A^2 \rangle / k_BT$ 를 결정한다. 평형은 고요하지 않다 — 모든 응답 정보가 요동 속에 이미 암호화되어 있다.

🔬 **Boundary** — 강한 외부장(비선형 응답), 비평형 정상 상태(유효 온도 $T_\text{eff} \neq T$), 양자 계($\hbar\omega \gtrsim k_BT$) 에서 고전 정적 요동-응답 정리는 수정된다.

🪜 **Emergence** — 이 정적 등식은 동역학 FDT (Ch2-02), 쿠보 공식, 양자 KMS 조건으로 확장된다. 위 레이어(L3 QFT)에서는 그린 함수와 산란 행렬의 관계로, L5 홀로그래피에서는 AdS/CFT 응답 이론으로 재탄생한다.

---

<div align="center">

[◀ 이전: 요동의 스케일](../ch1-fluctuations-window/04-scale-of-fluctuations.md) · [📚 README](../README.md) · [다음: 요동-소산 정리 ▶](./02-fluctuation-dissipation-theorem.md)

</div>
