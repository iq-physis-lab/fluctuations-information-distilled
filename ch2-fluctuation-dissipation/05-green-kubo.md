# 그린-쿠보 관계

> **핵심 명제:** 수송계수 = 평형 요동 상관함수의 시간 적분.  
> $\kappa = \int_0^\infty \langle J(0)J(t)\rangle_{\rm eq}\,dt$ — 비평형 수송(점성, 열전도, 확산, 전기 전도)을 외부 자극 없이 *평형 요동* 만으로 계산할 수 있다. 요동-소산 정리의 완전한 수송 통일이다.

---

## 🎯 핵심 질문

비평형 현상의 대표: 어딘가에 온도 차이가 있으면 열이 흐른다(열전도), 속도 차이가 있으면 운동량이 전달된다(점성), 농도 차이가 있으면 물질이 이동한다(확산), 전압 차이가 있으면 전류가 흐른다(전기 전도).

이 모든 수송 현상의 계수들 — 열전도율 $\lambda$, 전단 점도 $\eta$, 확산계수 $D$, 전기 전도도 $\sigma$ — 을 실험으로 측정하려면 *비평형* 조건을 만들어야 할 것 같다.

그런데 **그린-쿠보 관계(Green-Kubo relations)**는 말한다:

$$\kappa = \int_0^\infty \langle J(0)J(t)\rangle_{\rm eq}\,dt$$

외부 기울기(gradient)를 걸지 않아도 된다. 완전 평형 상태의 전류 요동의 *시간 상관함수*를 적분하면 수송계수가 나온다.

이것이 왜 놀라운가? 수송은 비평형 현상이다. 플럭스(flux)는 기울기가 있어야 생긴다. 그런데 기울기 없이, 완전 평형에서, 저절로 요동하는 전류 상관만으로 수송계수를 알 수 있다. 요동이 비평형 정보를 담고 있다.

이것이 **FDT 의 수송 계수 버전**이며, 이전 문서들의 총합이다:
- $D = \int_0^\infty \langle v(0)v(t)\rangle dt$ (→ Ch2-03 확산)
- $\sigma = (nq^2/k_BT)\int_0^\infty \langle v(0)v(t)\rangle dt$ (전기 전도)
- $\eta = (V/k_BT)\int_0^\infty \langle \sigma_{xy}(0)\sigma_{xy}(t)\rangle dt$ (점도)
- $\lambda = (V/k_BT^2)\int_0^\infty \langle J_E(0)J_E(t)\rangle dt$ (열전도)

---

## 🌍 어디서 나타나나

**① 분자 동역학(MD) 시뮬레이션**: 실험이 어려운 물질 (예: 고온 고압 행성 내부 물질, 핵융합 플라즈마)의 수송계수를 MD 시뮬레이션 + 그린-쿠보로 계산. 이 방법이 수송계수 계산의 표준이다.

**② 액체 금속 점도**: 철, 알루미늄, 구리 용융액의 점도가 직접 측정이 어렵지만, 그린-쿠보 + MD 로 수 퍼센트 정확도로 예측. 야금학과 재료 설계에 핵심.

**③ 생물학 이온 채널 전도도**: 나트륨·칼륨 채널의 이온 전도도를 전하 자기상관 함수에서 계산. MD 시뮬레이션으로 채널 구조와 전도도의 관계 분석.

**④ 열전 변환기 효율**: 제베크 계수, 전기 전도도, 열전도율의 그린-쿠보 계산이 열전 재료 설계에 사용된다.

**⑤ 플라즈마 물리**: 전자기 플라즈마에서 쿨롱 충돌에 의한 수송계수(랜다우 전도도)를 그린-쿠보로 계산.

**⑥ 생물물리 단백질 접힘**: 단백질 폴딩 동역학의 "확산계수" 를 반응 좌표 자기상관으로 추출해 자유에너지 면 위의 확산으로 기술.

---

## 🔍 직관의 함정

**함정 1: "비평형 계수를 구하려면 비평형 실험이 필요하다"**

틀렸다. 그린-쿠보는 평형에서 계산 가능하다. 직관: 비평형 상태에서 기울기가 만드는 플럭스는 사실 평형에서 자발적으로 요동하는 플럭스의 *지속 시간*이 결정한다. 상관 시간이 길수록 기울기에 의해 정렬된 요동이 더 오래 지속되어 큰 수송을 만든다.

**함정 2: "그린-쿠보 적분이 수렴하지 않을 수도 있다"**

일반적 선형 수송 계수는 수렴한다. 하지만 2차원 계에서는 점도 자기상관이 $t^{-1}$ 로 감소해 발산한다 (이른바 "장기 꼬리(long-time tail)" 문제). 이것은 비마르코프 효과이며, 수송 이론의 중요한 예외다.

**함정 3: "자기상관 함수는 음수가 될 수 없다"**

틀렸다. 점도 자기상관 $\langle \sigma_{xy}(0)\sigma_{xy}(t)\rangle$ 은 단조 감소하지 않고 음수 구간을 가질 수 있다 (백래시 효과). 밀도가 높은 액체에서 입자가 충돌 후 되튀어나오는 효과가 음의 상관을 만든다.

**함정 4: "그린-쿠보 = FDT 의 재진술"**

비슷하지만 더 넓다. FDT ($\chi = \langle\delta A^2\rangle/k_BT$)는 단일 자유도의 정적 감수율과 요동을 연결한다. 그린-쿠보는 *동적*이고 *집합적* — 시간 의존 상관 함수의 적분이 수송계수(비평형 반응)를 결정한다.

---

## ⚙️ 제1원리 유도

### 1. 선형 응답 이론 설정

**목표**: 외부 기울기 $\nabla T$, $\nabla\mu$, $E$ 등에 대한 정상 상태 플럭스의 비례 계수(수송계수)를 구한다.

외부 공역 힘 $X_\alpha$ (열역학적 힘: 온도 기울기, 화학 포텐셜 기울기, 전기장) 에 대해:
$$J_\alpha = \sum_\beta L_{\alpha\beta} X_\beta$$

옹사거 계수 $L_{\alpha\beta}$ 가 수송계수를 결정한다.

### 2. 시간 상관 함수 표현 (쿠보 공식)

외부 장 $F(t) = F_0 e^{i\omega t}e^{\epsilon t}$ ($\epsilon \to 0^+$, 아디아바틱 스위치온) 에 대한 전류 $J$ 의 선형 응답:

$$\langle J(\omega)\rangle = \tilde{\chi}_{JJ}(\omega) \cdot F_0$$

쿠보 공식 (→ Ch2-01):

$$\tilde{\chi}_{JJ}(\omega) = \int_0^\infty \chi_{JJ}(t) e^{i\omega t} dt = \frac{1}{k_BT}\int_0^\infty \dot{C}_{JJ}(t) e^{i\omega t} dt$$

여기서 $C_{JJ}(t) = \langle J(0)J(t)\rangle_{\rm eq}$ 는 평형 전류 자기상관.

부분 적분으로:

$$\tilde{\chi}_{JJ}(\omega) = \frac{1}{k_BT}\left[C_{JJ}(t)e^{i\omega t}\bigg|_0^\infty - i\omega\int_0^\infty C_{JJ}(t)e^{i\omega t}dt\right]$$

$C_{JJ}(\infty) = 0$ (상관 소멸), $C_{JJ}(0) = \langle J^2\rangle_{\rm eq}$ 이면:

$$\tilde{\chi}_{JJ}(\omega) = \frac{1}{k_BT}\left[-C_{JJ}(0) - i\omega\int_0^\infty C_{JJ}(t)e^{i\omega t}dt\right]$$

### 3. 직류 수송계수 ($\omega \to 0$ 극한)

$$\tilde{\chi}_{JJ}(\omega = 0) = -\frac{\langle J^2\rangle_{\rm eq}}{k_BT} + \frac{1}{k_BT}\int_0^\infty C_{JJ}(t)\,dt$$

항상 $\langle J\rangle_{\rm eq} = 0$ (평형에서 알짜 전류 없음), 그리고 $J$ 가 짝수 시간 반전 함수면 (대부분의 경우):

정적 수송계수 $\kappa = \tilde{\chi}_{JJ}(0)/(-1/k_BT)$ ... 구체적 계산에서는 계의 구조에 따라 다르지만, 핵심 결과:

$$\boxed{\kappa = \frac{V}{k_BT}\int_0^\infty \langle J(0)J(t)\rangle_{\rm eq}\,dt}$$

$\square$

여기서 $V$ 는 계의 부피, 인수 $V/k_BT$ 는 계의 크기와 온도로 결정되는 차원 인수다.

---

### 4. 확산 계수 (Green-Kubo, 가장 단순한 형태)

속도 자기상관과 확산: (→ Ch2-03 유도 결과 재확인)

$$D = \int_0^\infty \langle v(0)v(t)\rangle_{\rm eq}\,dt$$

1D 랑주뱅 계에서 $\langle v(0)v(t)\rangle = (k_BT/m)e^{-\gamma t/m}$:

$$D = \frac{k_BT}{m}\int_0^\infty e^{-\gamma t/m}\,dt = \frac{k_BT}{m}\cdot\frac{m}{\gamma} = \frac{k_BT}{\gamma}$$

$\square$

아인슈타인 관계 $D = k_BT/\gamma$ 의 자기상관 유도다.

---

### 5. 전단 점도 $\eta$ (Green-Kubo)

$N$ 입자계에서 응력 텐서(stress tensor)의 $xy$ 성분: $\sigma_{xy} = \sum_i m v_{ix}v_{iy} + \sum_{i<j}r_{ij,x}F_{ij,y}$

$$\boxed{\eta = \frac{V}{k_BT}\int_0^\infty \langle\sigma_{xy}(0)\sigma_{xy}(t)\rangle_{\rm eq}\,dt}$$

$\square$

이것이 점도의 그린-쿠보 공식이다. 응력 요동의 시간 상관을 적분하면 점도가 나온다.

직관: 점도는 운동량 전달의 용이성이다. 응력 $\sigma_{xy}$ 가 오래 상관되어 있을수록 (= 운동량 전달이 지속될수록) 점도가 크다.

---

### 6. 열전도율 $\lambda$ (Green-Kubo)

열 전류 밀도: $\vec{J}_E = \frac{1}{V}\left[\sum_i E_i\vec{v}_i + \frac{1}{2}\sum_{i\neq j}\vec{r}_{ij}(\vec{F}_{ij}\cdot\vec{v}_i)\right]$

$$\boxed{\lambda = \frac{V}{k_BT^2}\int_0^\infty \langle J_{E,x}(0)J_{E,x}(t)\rangle_{\rm eq}\,dt}$$

$\square$

열전도율 = 열 전류 요동 상관의 시간 적분 / $k_BT^2$. 인수 $T^2$ 차이는 옹사거 공식에서 열 기울기 $\nabla(1/T)$ 와의 켤레 관계에서 나온다.

---

### 7. 전기 전도도 $\sigma_{\rm el}$ (Green-Kubo)

전하 전류 밀도: $\vec{J}_q = \frac{1}{V}\sum_i q_i\vec{v}_i$

$$\boxed{\sigma_{\rm el} = \frac{V}{k_BT}\int_0^\infty \langle J_{q,x}(0)J_{q,x}(t)\rangle_{\rm eq}\,dt}$$

$\square$

단순 드루드 모델에서 $\langle J_{q,x}(0)J_{q,x}(t)\rangle = (ne)^2(k_BT/m)e^{-t/\tau_{\rm relax}}/V$:

$$\sigma_{\rm el} = \frac{V}{k_BT}\cdot\frac{(ne)^2 k_BT}{mV}\int_0^\infty e^{-t/\tau_{\rm relax}}\,dt = \frac{ne^2\tau_{\rm relax}}{m}$$

이것이 드루드 전도도 공식의 그린-쿠보 유도다. $\square$

---

### 8. 옹사거 역관계 (Onsager Reciprocal Relations)

그린-쿠보의 부산물: 교차 상관 계수 $L_{\alpha\beta} = L_{\beta\alpha}$ (시간 역전 대칭에서).

예: 제베크 효과(온도 기울기 → 전류)와 펠티에 효과(전류 → 열 흐름)의 계수가 같다.

$$L_{\rm Seebeck} = L_{\rm Peltier}$$

이것이 옹사거 역관계이며, 그린-쿠보에서 교차 상관 시간 반전 대칭으로 증명된다. $\square$

---

### 9. 통일: FDT, 아인슈타인, 그린-쿠보의 계층

$$\underbrace{\langle\xi^2\rangle = 2\gamma k_BT}_{\text{Ch2-02 FDT (요동력 수준)}}$$
$$\downarrow \text{속도 자기상관 적분}$$
$$\underbrace{D = \int_0^\infty\langle v(0)v(t)\rangle\,dt = \frac{k_BT}{\gamma}}_{\text{Ch2-03 아인슈타인 관계}}$$
$$\downarrow \text{다자유도 일반화}$$
$$\underbrace{\kappa = \frac{V}{k_BT}\int_0^\infty\langle J(0)J(t)\rangle\,dt}_{\text{Ch2-05 그린-쿠보 (수송계수 통일)}}$$

요동력 수준의 FDT → 단입자 수송(아인슈타인) → 집합 수송(그린-쿠보)의 계층이 성립한다. $\square$

---

## 🧪 실험·관측 증거

**① 아르곤 액체 점도 (Rahman, 1964)**: 최초의 그린-쿠보 MD 시뮬레이션. 아르곤 864 원자, Lennard-Jones 퍼텐셜. 응력 자기상관 적분으로 점도 계산 → 실험값과 10% 이내 일치.

**② 물 자기확산 계수**: MD + 그린-쿠보로 계산한 물 $H_2O$ 의 자기확산 계수 $D \approx 2.3\times10^{-9}\,\text{m}^2/\text{s}$ (25°C) 이 NMR 측정값과 5% 이내 일치 (SPC/E 모델).

**③ 용융 철 점도 (Alfè & Gillan, 1998)**: 지구 내핵 조건($T \approx 6000\,\text{K}$, $P \approx 300\,\text{GPa}$)의 철 점도를 MD + 그린-쿠보로 계산. 직접 실험이 불가능한 조건.

**④ 이온 채널 MD**: K$^+$ 채널(KcsA)의 이온 전도도를 MD + 전하 자기상관 그린-쿠보로 계산. 전기생리학 측정과 1차 수준 일치 (Bhaskara et al., 2010).

**⑤ 그래핀 열전도**: MD + 에너지 자기상관 그린-쿠보로 계산한 단층 그래핀 열전도율 $\lambda \approx 3000\text{W/(m·K)}$. 레이저 라만 측정과 일치 (Balandin et al., 2008).

---

## 🔬 경계

**① 장기 꼬리 (Long-time tails)**: 2차원 계와 3차원 저밀도 계에서 속도 자기상관이 $\langle v(0)v(t)\rangle \propto t^{-d/2}$ ($d$ = 차원)로 감소한다. $d = 2$: $t^{-1}$ 감소 → 적분 발산 → 2D 점도 = $\infty$. Alder & Wainwright (1970)의 발견. 해결: 유한 계 크기, 유체역학 모드 결합 이론.

**② 수렴 문제 (통계 잡음)**: 그린-쿠보 적분은 짧은 시간에서 통계 잡음이 크고, 긴 시간에서는 점근 감소. 실용적으로는 잡음과 수렴 사이의 타협점(적분 잘라내기)이 필요하다.

**③ 비선형 수송**: 강한 기울기(높은 레이놀즈 수, 강한 전기장) 에서는 선형 응답이 깨진다. 비선형 수송 이론이 필요하다.

**④ 양자 그린-쿠보**: 고체의 전자 열전도, 양자 도체에서는 전자 파동 함수가 중요해 고전 MD 가 적용 안 된다. 양자 역학적 시간 발전 연산자(time evolution operator)를 이용한 양자 그린-쿠보가 필요하다.

**⑤ 네마틱 액정, 유리**: 느린 완화 (수~수천 초)를 가진 계에서는 자기상관 함수의 수렴이 매우 느려 실용적 어려움. 유리 전이 근방에서 '장기 꼬리' 가 더 심각해진다.

---

## 🧬 횡단 원리

**온사거 원리의 미시 기반**: 옹사거(1931)의 역관계 $L_{\alpha\beta} = L_{\beta\alpha}$ 는 현상론 수준의 가정이었다. 그린-쿠보는 이것을 미시 시간 반전 대칭에서 *유도*한다. 평형 상관 함수의 대칭성이 거시 열역학의 역관계를 낳는다.

**정보이론 관점**: 자기상관 시간 적분 $\int_0^\infty C(t)dt$ 는 계가 초기 상태 정보를 "기억"하는 총 시간이다. 점도나 전도도가 큰 계는 운동량·전하가 오래 기억되는 계다. 수송계수 = 정보 기억 시간 × 요동 크기 (→ Ch3-04 상호정보와 상관).

**FDT 계층의 완성**: FDT (요동력 수준) → 아인슈타인 (단입자) → 쿠보 (동역학 감수율) → 그린-쿠보 (수송계수) 의 계층이 완성된다. 이 계층이 비평형 수송을 평형 요동으로 완전히 환원한다.

---

## 🪜 창발

**L2 arrow-of-time**: 수송계수가 시간 방향을 가진다 — $t > 0$ 에서만 상관을 적분한다. 이 방향성이 비평형 열역학의 제2법칙 방향성과 연결된다 (→ arrow-of-time-distilled).

**L5 AdS/CFT**: 강결합 게이지 이론에서 점도를 직접 계산하기 어렵다. KSS 한계 $\eta/s \geq \hbar/(4\pi k_B)$ ($s$ = 엔트로피 밀도)는 AdS/CFT 로 유도된다. 이것의 고전 한계가 그린-쿠보의 결과와 연결된다.

**L4 블랙홀**: 호킹 복사가 열 평형 복사라면, 블랙홀의 "흡수 단면적" (= 소산)과 복사 스펙트럼 (= 요동)이 FDT / 그린-쿠보로 연결된다. 블랙홀 열역학의 수송 이론적 기반.

---

## 📐 예측·반증

**예측 1**: MD 시뮬레이션에서 레나드-존스 유체의 점도를 응력 자기상관 적분으로 계산하면, 밀도와 온도의 함수로 실험값과 10% 이내 일치해야 한다. 재현 가능한 수치 검증.

**예측 2**: 2D 유체 시뮬레이션에서 속도 자기상관이 $t^{-1}$ 감소 (장기 꼬리)를 보여야 하고, 이로 인해 2D 점도가 시스템 크기에 의존하는 발산을 보여야 한다.

**예측 3**: 단백질 반응 좌표의 확산계수 $D(\xi) = \int_0^\infty\langle\delta\xi(0)\delta\xi(t)\rangle dt$ 를 MD 로 계산하면, 자유에너지 면 위의 포커-플랑크 확산 방정식과 일치하는 접힘 속도를 예측해야 한다.

**반증**: 만약 그린-쿠보 공식이 평형 시뮬레이션에서 비평형 수송계수를 재현하지 못한다면, 이것은 (a) 비선형 효과, (b) 비마르코프 효과, (c) 양자 효과 중 하나의 신호다.

---

## 🤔 다음 질문

1. **정보와 엔트로피**: 수송계수가 평형 요동으로 결정된다는 것이 정보이론적으로 무슨 의미인가? 섀넌 엔트로피와 수송의 연결은? → **Ch3 정보와 엔트로피**

2. **비평형의 더 깊은 구조**: 약한 비평형(선형 응답)을 넘어 강한 비평형에서도 요동-소산 원리가 일반화되는가? 야르진스키 등식은? → **Ch5-04 요동 정리와 정보**

3. **정보 엔진**: 수송계수 계산에서 얻은 통찰이 정보를 이용한 일 추출(실라드, 란다우어)과 어떻게 연결되는가? → **Ch4 맥스웰의 도깨비**

---

### 실험 1 — 확산계수 그린-쿠보 수치 계산: $D = \int_0^\infty \langle v(0)v(t)\rangle dt$

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import cumulative_trapezoid

def green_kubo_diffusion(gamma=1.0, kT=1.0, m=1.0, dt=0.005,
                          N=500000, n_runs=50, lag_max=1000, seed=0):
    """
    그린-쿠보 공식으로 확산계수 계산:
    D = ∫₀^∞ ⟨v(0)v(t)⟩ dt
    랑주뱅 시뮬레이션 → 속도 자기상관 VACF → 시간 적분 → D
    검증: D_GK vs D_Einstein = kT/γ
    """
    rng = np.random.default_rng(seed)
    sigma = np.sqrt(2 * gamma * kT / dt)

    # ─── 속도 자기상관 함수 (VACF) ───
    all_vacf = []
    for run in range(n_runs):
        v = 0.0
        vs = np.empty(N)
        for i in range(N):
            v += (-gamma * v / m + sigma * rng.standard_normal() / m) * dt
            vs[i] = v

        # 정상 상태 (후반부)
        vs_eq = vs[N//2:]
        n_eq = len(vs_eq)

        # 자기상관 (FFT 방법)
        vs_c = vs_eq - vs_eq.mean()
        fft_v = np.fft.rfft(vs_c, n=2*n_eq)
        acf = np.fft.irfft(fft_v * np.conj(fft_v))[:n_eq]
        acf /= (n_eq - np.arange(n_eq))
        acf /= acf[0]  # 정규화
        all_vacf.append(acf[:lag_max])

    vacf_mean = np.mean(all_vacf, axis=0)
    t_lag = np.arange(lag_max) * dt

    # VACF 스케일 (⟨v²⟩ = kT/m)
    var_v = kT / m
    vacf_scaled = vacf_mean * var_v  # ⟨v(0)v(t)⟩

    # 그린-쿠보 적분
    D_gk_cumulative = cumulative_trapezoid(vacf_scaled, t_lag, initial=0)
    D_gk = D_gk_cumulative[-1]
    D_einstein = kT / gamma

    # 이론 VACF
    tau = m / gamma
    vacf_theory = var_v * np.exp(-t_lag / tau)
    D_theory_from_vacf = np.trapz(vacf_theory, t_lag)

    print(f"\n=== 그린-쿠보 확산 계수 (γ={gamma}, kT={kT}, m={m}) ===")
    print(f"  D_Einstein    = kT/γ = {D_einstein:.4f}")
    print(f"  D_Green-Kubo  (수치) = {D_gk:.4f}")
    print(f"  D_GK(이론 VACF 적분) = {D_theory_from_vacf:.4f}")
    print(f"  비율 D_GK/D_E        = {D_gk/D_einstein:.4f}  (=1이어야 함)")

    fig, axes = plt.subplots(1, 3, figsize=(15, 5))

    # VACF
    axes[0].plot(t_lag, vacf_scaled / var_v, 'b-', lw=1.5, label='시뮬레이션 VACF')
    axes[0].plot(t_lag, np.exp(-t_lag / tau), 'r--', lw=1.5, label=r'$e^{-t/\tau}$ 이론')
    axes[0].axhline(0, color='k', alpha=0.3)
    axes[0].set_xlabel(r'시간 지연 $t$')
    axes[0].set_ylabel(r'$C_v(t)/C_v(0)$')
    axes[0].set_title(r'속도 자기상관 $\langle v(0)v(t)\rangle$')
    axes[0].legend(); axes[0].grid(True, alpha=0.3)

    # 누적 적분
    axes[1].plot(t_lag, D_gk_cumulative, 'b-', lw=1.5, label='누적 적분')
    axes[1].axhline(D_einstein, color='r', linestyle='--', lw=1.5,
                    label=f'$D_E = k_BT/\\gamma = {D_einstein:.3f}$')
    axes[1].set_xlabel(r'적분 상한 $t_{\max}$')
    axes[1].set_ylabel(r'$\int_0^{t_{\max}} C_v(t)\,dt$')
    axes[1].set_title(r'Green-Kubo 누적 적분 → $D$')
    axes[1].legend(); axes[1].grid(True, alpha=0.3)

    # 다양한 γ 에서 비교
    gamma_list = [0.5, 1.0, 2.0, 4.0]
    D_gk_list, D_einstein_list = [], []
    for g in gamma_list:
        sig = np.sqrt(2 * g * kT / dt)
        rng2 = np.random.default_rng(99)
        vacfs = []
        for r in range(20):
            v = 0.0
            vs = np.empty(N // 2)
            for i in range(N // 2):
                v += (-g * v / m + sig * rng2.standard_normal() / m) * dt
                vs[i] = v
            vs_c = vs - vs.mean()
            fft_v = np.fft.rfft(vs_c, n=len(vs_c)*2)
            acf = np.fft.irfft(fft_v * np.conj(fft_v))[:len(vs_c)]
            acf /= (len(vs_c) - np.arange(len(vs_c)))
            vacfs.append(acf[:500] / acf[0])
        vacf_g = np.mean(vacfs, axis=0) * (kT / m)
        t_g = np.arange(500) * dt
        D_gk_list.append(np.trapz(vacf_g, t_g))
        D_einstein_list.append(kT / g)

    axes[2].scatter(D_einstein_list, D_gk_list, color='blue', s=80, zorder=3, label='Green-Kubo')
    max_D = max(D_einstein_list)
    axes[2].plot([0, max_D], [0, max_D], 'r--', lw=2, label='$D_{GK} = D_E$')
    axes[2].set_xlabel(r'$D_{\rm Einstein} = k_BT/\gamma$')
    axes[2].set_ylabel(r'$D_{\rm Green-Kubo}$')
    axes[2].set_title('다양한 $\\gamma$ 에서 Green-Kubo vs Einstein')
    axes[2].legend(); axes[2].grid(True, alpha=0.3)

    plt.tight_layout()
    plt.savefig('green_kubo_diffusion.png', dpi=150)
    plt.show()

green_kubo_diffusion()
```

---

### 실험 2 — 점도 그린-쿠보: 응력 자기상관에서 점도 추출

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import cumulative_trapezoid

def green_kubo_viscosity(N_particles=100, rho=0.8, kT=1.0,
                          dt=0.002, N_steps=300000, seed=42):
    """
    2D LJ 유체 (간소화)의 전단 점도 그린-쿠보 계산.
    응력 텐서 σxy = Σ m*vx*vy (운동론 기여만) 의 자기상관 적분.
    η = (V/kT) ∫₀^∞ ⟨σxy(0)σxy(t)⟩ dt
    
    완전한 LJ 계산은 복잡하므로, 단순 하드 디스크 유사 가스에서
    속도 자기상관 기반 점도 근사를 시연한다.
    """
    rng = np.random.default_rng(seed)
    m = 1.0

    # 2D 박스, PBC
    L = np.sqrt(N_particles / rho)
    V = L**2

    # 초기화: 격자 위 배치, 맥스웰-볼츠만 속도
    nx = int(np.ceil(np.sqrt(N_particles)))
    xs = (np.arange(N_particles) % nx + 0.5) * L / nx
    ys = (np.arange(N_particles) // nx + 0.5) * L / nx
    vx = rng.normal(0, np.sqrt(kT / m), N_particles)
    vy = rng.normal(0, np.sqrt(kT / m), N_particles)
    vx -= vx.mean(); vy -= vy.mean()  # 질량 중심 속도 = 0

    lag_max = 500
    sigma_xy_list = []

    for step in range(N_steps):
        # 자유 이동 (힘 없이 — 이상 기체 근사)
        xs = (xs + vx * dt) % L
        ys = (ys + vy * dt) % L

        # 열 재초기화 (온도 유지 — 단순 앤더슨 서모스탯)
        if step % 100 == 0:
            mask = rng.random(N_particles) < 0.05
            vx[mask] = rng.normal(0, np.sqrt(kT / m), mask.sum())
            vy[mask] = rng.normal(0, np.sqrt(kT / m), mask.sum())
            vx -= vx.mean(); vy -= vy.mean()

        if step > N_steps // 2:
            sigma_xy = m * np.sum(vx * vy) / V  # 운동론 응력
            sigma_xy_list.append(sigma_xy)

    sigma_xy_arr = np.array(sigma_xy_list)
    n_eq = len(sigma_xy_arr)

    # 응력 자기상관
    sxy_c = sigma_xy_arr - sigma_xy_arr.mean()
    fft_s = np.fft.rfft(sxy_c, n=2*n_eq)
    acf_s = np.fft.irfft(fft_s * np.conj(fft_s))[:n_eq]
    acf_s /= (n_eq - np.arange(n_eq))

    t_lag = np.arange(lag_max) * dt
    acf_s_short = acf_s[:lag_max]

    # 그린-쿠보 점도 (이상 기체 기여)
    eta_cumulative = cumulative_trapezoid(V / kT * acf_s_short, t_lag, initial=0)
    eta_gk = eta_cumulative[-1]

    # 이상 기체 이론 점도: η_ideal = rho * kT * τ (τ = 자기상관 시간)
    # (이상 기체에서는 충돌 사이에 응력이 완화됨)
    print(f"\n=== 점도 그린-쿠보 (N={N_particles}, ρ={rho}, kT={kT}) ===")
    print(f"  응력 요동 ⟨σxy²⟩¹/² = {np.sqrt(np.var(sigma_xy_arr)):.4e}")
    print(f"  그린-쿠보 점도 η_GK  = {eta_gk:.4f}")
    print(f"  (이상 기체 한계: η = ρkTτ, τ = 평균 자유 비행 시간)")

    fig, axes = plt.subplots(1, 2, figsize=(12, 5))

    # 응력 자기상관
    acf_norm = acf_s_short / acf_s_short[0]
    axes[0].plot(t_lag, acf_norm, 'b-', lw=1.5)
    axes[0].axhline(0, color='k', alpha=0.3)
    axes[0].set_xlabel(r'시간 지연 $t$')
    axes[0].set_ylabel(r'$\langle\sigma_{xy}(0)\sigma_{xy}(t)\rangle / \langle\sigma_{xy}^2\rangle$')
    axes[0].set_title(r'응력 자기상관 (점도 그린-쿠보의 피적분함수)')
    axes[0].grid(True, alpha=0.3)

    # 누적 적분
    axes[1].plot(t_lag, eta_cumulative, 'b-', lw=1.5)
    axes[1].axhline(eta_gk, color='r', linestyle='--', label=f'η_GK = {eta_gk:.3f}')
    axes[1].set_xlabel(r'적분 상한 $t_{\max}$')
    axes[1].set_ylabel(r'$\frac{V}{k_BT}\int_0^{t_{\max}}\langle\sigma_{xy}(0)\sigma_{xy}(t)\rangle\,dt$')
    axes[1].set_title(r'점도 Green-Kubo 누적 적분')
    axes[1].legend(); axes[1].grid(True, alpha=0.3)

    plt.tight_layout()
    plt.savefig('green_kubo_viscosity.png', dpi=150)
    plt.show()

green_kubo_viscosity()
```

---

### 실험 3 — 수송계수 통일 요약: FDT → Einstein → Green-Kubo

```python
import numpy as np
import matplotlib.pyplot as plt

def transport_hierarchy_demo(gamma=1.0, kT=1.0, m=1.0, dt=0.005,
                              N=500000, n_runs=30, seed=7):
    """
    FDT → Einstein → Green-Kubo 의 계층 시연.
    같은 랑주뱅 시뮬레이션에서:
    1. 요동력 분산 B (FDT 검증: B = γ kT)
    2. 속도 분산 ⟨v²⟩ (등분배: ⟨v²⟩ = kT/m)
    3. MSD 기울기 (아인슈타인: D = kT/γ)
    4. VACF 적분 (그린-쿠보: D = ∫⟨v(0)v(t)⟩dt)
    """
    rng = np.random.default_rng(seed)
    sigma_noise = np.sqrt(2 * gamma * kT / dt)

    # 한 번의 긴 시뮬레이션
    v, x = 0.0, 0.0
    vs, xs = np.empty(N), np.empty(N)
    xi_sq_sum = 0.0  # 요동력 제곱합

    for i in range(N):
        noise = rng.standard_normal()
        xi = sigma_noise * noise
        xi_sq_sum += xi**2
        v += (-gamma * v / m + xi / m) * dt
        x += v * dt
        vs[i] = v
        xs[i] = x

    # 1. FDT: B = γ kT
    B_measured = xi_sq_sum / N * dt  # 분산 × dt = 스펙트럼 밀도 / 2
    B_theory = gamma * kT

    # 2. 등분배: ⟨v²⟩ = kT/m
    var_v = np.var(vs[N//2:])

    # 3. 아인슈타인: D = kT/γ
    xs_late = xs[N//2:]
    t_late = np.arange(len(xs_late)) * dt
    slope = np.polyfit(t_late, (xs_late - xs_late[0])**2, 1)[0]
    D_einstein_meas = slope / 2

    # 4. 그린-쿠보: D = ∫⟨v(0)v(t)⟩dt
    vs_eq = vs[N//2:]
    n_eq = len(vs_eq)
    vs_c = vs_eq - vs_eq.mean()
    fft_v = np.fft.rfft(vs_c, n=2*n_eq)
    vacf = np.fft.irfft(fft_v * np.conj(fft_v))[:n_eq]
    vacf /= (n_eq - np.arange(n_eq))
    vacf_scaled = vacf[:1000] / vacf[0] * var_v
    t_gk = np.arange(1000) * dt
    D_gk = np.trapz(vacf_scaled, t_gk)

    D_theory = kT / gamma

    print("=" * 60)
    print("FDT → Einstein → Green-Kubo 계층 검증")
    print("=" * 60)
    print(f"\n[1] FDT: 요동력 분산")
    print(f"    B_theory = γ·kT  = {B_theory:.4f}")
    print(f"    B_measured (추정) = {B_measured:.4f}")
    print(f"\n[2] 등분배: 속도 분산")
    print(f"    kT/m      = {kT/m:.4f}")
    print(f"    ⟨v²⟩ 측정 = {var_v:.4f}")
    print(f"\n[3] 아인슈타인: MSD 기울기")
    print(f"    D = kT/γ      = {D_theory:.4f}")
    print(f"    D_Einstein 측정 = {D_einstein_meas:.4f}  (비율: {D_einstein_meas/D_theory:.4f})")
    print(f"\n[4] Green-Kubo: VACF 적분")
    print(f"    D = kT/γ     = {D_theory:.4f}")
    print(f"    D_GK 측정    = {D_gk:.4f}  (비율: {D_gk/D_theory:.4f})")
    print()

    fig, axes = plt.subplots(2, 2, figsize=(12, 10))
    fig.suptitle(r'FDT $\to$ Einstein $\to$ Green-Kubo 계층 ($\gamma$=' + f'{gamma}, kT={kT})',
                 fontsize=13)

    # [1] 요동력 분산
    axes[0, 0].bar(['이론 $B=\gamma k_BT$', '측정 $B$'],
                   [B_theory, B_measured], color=['steelblue', 'coral'], alpha=0.7)
    axes[0, 0].set_title('[1] FDT: 요동력 분산 $B = \\gamma k_BT$')
    axes[0, 0].set_ylabel('$B$')
    axes[0, 0].grid(True, alpha=0.3)

    # [2] 속도 분포
    v_eq = vs[N//2:]
    axes[0, 1].hist(v_eq, bins=80, density=True, alpha=0.6, color='steelblue')
    v_range = np.linspace(-4*np.sqrt(kT/m), 4*np.sqrt(kT/m), 200)
    axes[0, 1].plot(v_range, np.exp(-v_range**2/(2*kT/m)) / np.sqrt(2*np.pi*kT/m),
                    'r-', lw=2, label=f'맥스웰-볼츠만 (kT={kT})')
    axes[0, 1].set_title('[2] 등분배: 속도 분포 $p(v) \\propto e^{-mv^2/2k_BT}$')
    axes[0, 1].set_xlabel('$v$'); axes[0, 1].set_ylabel('$p(v)$')
    axes[0, 1].legend(); axes[0, 1].grid(True, alpha=0.3)

    # [3] MSD
    t_msd = np.arange(0, min(5000, len(xs_late)), 10) * dt
    msd_arr = np.array([(xs_late[i] - xs_late[0])**2 if i < len(xs_late) else 0
                        for i in range(0, min(5000, len(xs_late)), 10)])
    axes[1, 0].plot(t_msd, msd_arr, 'b-', lw=1, alpha=0.7, label='$\\langle x^2\\rangle$ 측정')
    axes[1, 0].plot(t_msd, 2*D_theory*t_msd, 'r--', lw=2,
                    label=f'$2Dt$, $D=k_BT/\\gamma={D_theory:.2f}$')
    axes[1, 0].set_xlabel('$t$'); axes[1, 0].set_ylabel(r'$\langle x^2\rangle$')
    axes[1, 0].set_title('[3] 아인슈타인: MSD $= 2Dt$')
    axes[1, 0].legend(); axes[1, 0].grid(True, alpha=0.3)

    # [4] VACF & Green-Kubo
    tau = m / gamma
    axes[1, 1].plot(t_gk[:200], vacf_scaled[:200] / var_v, 'b-', lw=1.5, label='VACF 측정')
    axes[1, 1].plot(t_gk[:200], np.exp(-t_gk[:200]/tau), 'r--', lw=1.5,
                    label=r'$e^{-\gamma t/m}$ 이론')
    axes[1, 1].axhline(0, color='k', alpha=0.3)
    ax2 = axes[1, 1].twinx()
    from scipy.integrate import cumulative_trapezoid
    D_cum = cumulative_trapezoid(vacf_scaled[:200], t_gk[:200], initial=0)
    ax2.plot(t_gk[:200], D_cum, 'g-', lw=1.5, alpha=0.7, label='누적 $D$')
    ax2.axhline(D_theory, color='g', linestyle=':', alpha=0.8, label=f'$D_E={D_theory:.2f}$')
    ax2.set_ylabel('누적 Green-Kubo $D$', color='g')
    axes[1, 1].set_xlabel('$t$')
    axes[1, 1].set_ylabel('VACF/$C_v(0)$')
    axes[1, 1].set_title('[4] Green-Kubo: $D = \\int C_v(t)dt$')
    axes[1, 1].legend(loc='upper right'); ax2.legend(loc='center right')
    axes[1, 1].grid(True, alpha=0.3)

    plt.tight_layout()
    plt.savefig('transport_hierarchy.png', dpi=150)
    plt.show()

transport_hierarchy_demo()
```

---

## 📝 연습문제

<details>
<summary><b>연습문제 1 [기초] — 드루드 모델로 전기 전도도의 그린-쿠보 유도</b></summary>

**문제**: $N$ 개의 전자 (전하 $-e$, 질량 $m_e$), 단위 부피당 밀도 $n = N/V$, 충돌 완화 시간 $\tau$. 전류 자기상관 $\langle J_x(0)J_x(t)\rangle = \frac{ne^2k_BT}{m_e}e^{-t/\tau}$ 임을 보이고, 그린-쿠보 공식으로 전기 전도도 $\sigma = ne^2\tau/m_e$ 를 유도하라.

**풀이**:

전류 밀도: $J_x = \frac{1}{V}\sum_i(-e)v_{ix} = -ne\bar{v}_x$ ($\bar{v}_x$ = 평균 속도)

평형에서 각 전자 독립, 등분배 $\langle v_{ix}^2\rangle = k_BT/m_e$, $\langle v_{ix}v_{jx}\rangle = 0$ ($i\neq j$):

$$\langle J_x(0)J_x(t)\rangle = n^2e^2\langle\bar{v}_x(0)\bar{v}_x(t)\rangle = n^2e^2\cdot\frac{1}{N}\langle v_{ix}(0)v_{ix}(t)\rangle$$

드루드 자기상관: $\langle v_{ix}(0)v_{ix}(t)\rangle = (k_BT/m_e)e^{-t/\tau}$:

$$\langle J_x(0)J_x(t)\rangle = \frac{ne^2k_BT}{m_e}e^{-t/\tau}$$

그린-쿠보:

$$\sigma = \frac{V}{k_BT}\int_0^\infty \langle J_x(0)J_x(t)\rangle\,dt = \frac{V}{k_BT}\cdot\frac{ne^2k_BT}{m_e}\int_0^\infty e^{-t/\tau}dt$$

$V \cdot n = N$, $\int_0^\infty e^{-t/\tau}dt = \tau$:

$$\sigma = \frac{ne^2k_BT}{k_BTm_e}\tau = \frac{ne^2\tau}{m_e} \quad \square$$

이것이 드루드 전도도다. 완화 시간 $\tau$ 가 전도도를 결정하며, 그린-쿠보는 이 $\tau$ 를 전자 속도 자기상관 시간으로 정확히 식별한다.

</details>

<details>
<summary><b>연습문제 2 [심화] — 장기 꼬리(long-time tail): 2D 점도 발산</b></summary>

**문제**: 2차원 유체에서 속도 자기상관 함수가 장시간에서 $\langle v(0)v(t)\rangle \propto (4\pi\nu t)^{-1}$ ($\nu = \eta/\rho$ = 운동 점도)로 감소함을 유체역학 모드 결합 이론으로 보여라. 이것이 2D 점도의 발산을 어떻게 암시하는가?

**풀이**:

**유체역학 모드 결합**:

평형에서 2D 유체의 속도 요동은 유체역학 방정식(나비에-스토크스)으로 전파된다. 모드 $\vec{k}$ 의 속도 요동이 점도 $\nu$ 로 확산:

$$\langle v(\vec{k},0)v(\vec{k},t)\rangle \propto e^{-\nu k^2 t}$$

공간 상관을 통합:

$$\langle v(0,0)v(0,t)\rangle = \frac{1}{(2\pi)^2}\int d^2k\,\langle|v_k|^2\rangle e^{-\nu k^2 t}$$

등방 적분 ($k$: $0 \to k_{\max}$):

$$\propto \int_0^{k_{\max}} k\,e^{-\nu k^2 t}\,dk = \frac{1}{2\nu t}\left(1 - e^{-\nu k_{\max}^2 t}\right)$$

$t \to \infty$ 에서:

$$\langle v(0)v(t)\rangle \sim \frac{1}{4\pi\nu t} \quad (\text{2D})$$

**발산 결론**:

그린-쿠보: $D = \int_0^\infty \langle v(0)v(t)\rangle dt \propto \int_0^\infty \frac{dt}{t} = \ln(\infty)$

2D 에서 확산계수가 발산한다. 물리적으로: 2D 에서 유체역학 와(vortex)가 입자 자신의 이전 위치로 되돌아오는 확률이 크다 — 입자가 자신의 흔적에서 빠져나오지 못한다. 3D 에서는 $\langle v(0)v(t)\rangle \sim t^{-3/2}$ → 수렴. $\square$

실험: Alder & Wainwright (1970)의 분자 동역학 시뮬레이션이 처음 이 장기 꼬리를 발견했다.

</details>

<details>
<summary><b>연습문제 3 [논문 비평] — Kubo (1957) "Statistical-Mechanical Theory of Irreversible Processes"</b></summary>

**문제**: 쿠보(R. Kubo, *J. Phys. Soc. Japan* 12, 570, 1957)의 논문은 선형 응답 이론과 그린-쿠보 관계를 정립했다. (1) 이 논문의 두 핵심 기여를 설명하라. (2) "일반화된 감수율" 의 의미와 그린 (M. S. Green, 1954)의 선행 연구와의 관계를 논하라. (3) 현대 계산 화학에서 그린-쿠보의 실용적 한계와 해결책은?

**비평**:

**(1) 두 핵심 기여**:

①  *쿠보 공식*: 양자 역학적 응답 함수 $\chi_{AB}(t) = -(i/\hbar)\theta(t)\langle[\hat{A}(t), \hat{B}(0)]\rangle$ 를 교환자로 표현. 기존 섭동 이론보다 체계적이고, 인과율 및 크라머스-크로니히 관계가 자동으로 내장된다.

②  *수송 계수 공식화*: 수송 계수(점도, 전도도, 확산)를 전류 자기상관 함수의 시간 적분으로 표현. 비평형 수송을 평형 요동으로 완전히 환원.

**(2) 그린의 선행 연구**:

M. S. Green (1954, *J. Chem. Phys.* 22, 398)은 고전 통계역학에서 같은 결과를 먼저 얻었지만 (그린 공식: $\eta = V/kT \int_0^\infty \langle\sigma_{xy}(0)\sigma_{xy}(t)\rangle dt$), 양자 역학 및 일반 감수율로의 확장이 쿠보의 기여다. "그린-쿠보" 라는 이름이 이 역사를 반영한다.

**(3) 계산적 한계와 해결책**:

- *통계 잡음*: 자기상관 함수의 장시간 꼬리가 통계 잡음에 묻힌다. 해결: 적분 잘라내기(truncation), 지수 피팅 외삽.
- *자기상관 시간*: 느린 계(유리, 고분자)에서 $\tau_{\rm corr}$ 가 ns~ms 이고, 이를 커버하는 시뮬레이션 비용이 매우 크다. 해결: 멀티스케일 방법, 가속 MD.
- *장기 꼬리*: 2D~저밀도 3D 에서 발산 경향. 해결: 유한 크기 스케일링, 유체역학 보정.
- *양자 효과*: 저온 전자 계에서 고전 MD 불가. 해결: 경로 적분 MD (PIMD), 반고전 근사.

현대적 의의: LAMMPS, GROMACS 등 MD 소프트웨어에 그린-쿠보가 표준 기능으로 구현되어 있어, 재료 설계·생물물리 연구의 핵심 도구가 되었다.

</details>

---

🧩 **Principle** — 수송계수 = 평형 요동 자기상관의 시간 적분. $\kappa = (V/k_BT)\int_0^\infty\langle J(0)J(t)\rangle dt$. 비평형을 측정하지 않아도 평형 요동 속에 이미 수송 정보가 있다. 점성·열전도·확산·전기 전도가 같은 원리로 통일된다.

🔬 **Boundary** — 2D 유체(장기 꼬리 발산), 비선형 강한 비평형, 양자 계($\hbar\omega \gtrsim k_BT$), 느린 계(유리·고분자)에서 표준 그린-쿠보가 수렴 문제나 정확도 한계에 직면한다.

🪜 **Emergence** — 그린-쿠보는 야르진스키·크룩스 등식(Ch5-04)으로 비평형 확장되고, AdS/CFT KSS 점도 경계($\eta/s \geq \hbar/4\pi k_B$, L5)로 강결합 일반화된다. 위로는 블랙홀 흡수 단면적과 복사 스펙트럼의 FDT 관계(L4)로 이어진다.

---

<div align="center">

[◀ 이전: 존슨-나이퀴스트 잡음](./04-johnson-nyquist-noise.md) · [📚 README](../README.md) · [다음: 섀넌 엔트로피 ▶](../ch3-information-entropy/01-shannon-entropy.md)

</div>
