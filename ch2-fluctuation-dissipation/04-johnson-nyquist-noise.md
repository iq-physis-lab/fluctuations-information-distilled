# 존슨-나이퀴스트 잡음

> **핵심 명제:** 저항기는 아무것도 연결하지 않아도 열잡음 전압을 발생한다: $\langle V^2 \rangle = 4k_BT R\,\Delta f$. 콘덴서에 저항을 연결하면 $\langle V^2 \rangle = k_BT/C$ 로 수렴한다. 이것은 회로의 근본 요동이며, FDT 의 전기적 버전이다. 마찰(저항 $R$)과 요동(잡음 전압)이 다시 한 뿌리임이 드러난다 (→ L0 measurement-uncertainty-distilled).

---

## 🎯 핵심 질문

도선과 저항기로 만든 열린 회로가 있다. 어디에도 전원을 연결하지 않았다. 그런데 오실로스코프를 연결하면 미세한 전압 요동이 관측된다. 왜?

더 구체적으로: 온도 $T$, 저항 $R$ 의 저항기 양단 전압 요동의 파워 스펙트럼 밀도는?

$$S_V(f) = 4k_BT R \quad [\text{V}^2/\text{Hz}]$$

대역폭 $\Delta f$ 안에서 측정한 전압 분산:

$$\langle V^2 \rangle = 4k_BT R\,\Delta f$$

이것이 **존슨-나이퀴스트 잡음(Johnson-Nyquist noise)** 이다. 1928년 존슨(J. B. Johnson)이 실험으로, 나이퀴스트(H. Nyquist)가 이론으로 동시에 발표했다.

핵심 질문:
1. **왜 $R$ 에 비례하는가?** 마찰(저항)이 클수록 잡음이 강하다.
2. **왜 $T$ 에 비례하는가?** 온도가 높을수록 열 요동이 강하다.
3. **왜 $\Delta f$ 에 비례하는가?** 넓은 대역폭을 열면 더 많은 요동 모드를 관측한다.
4. **콘덴서 $\langle V^2 \rangle = k_BT/C$ 는 어디서 오는가?**

이 모든 것이 요동-소산 정리(Ch2-02)의 전기 버전으로 통일된다.

---

## 🌍 어디서 나타나나

**① 전자 회로 설계**: 저잡음 증폭기(LNA)의 소음 지수(noise figure)가 존슨 잡음에 의해 하한이 결정된다. RF 수신기, 의료 영상 기기, 중력파 검출기(LIGO)의 근본 잡음 한계.

**② LIGO 중력파 검출기**: 반사경(mirror)의 열 요동이 중력파 검출의 한계를 결정한다. 반사경 코팅 재료의 기계적 손실 $Q^{-1}$ (마찰)과 위치 요동이 $\langle x^2 \rangle = 4k_BTQ^{-1}/(m\omega_0^2)\Delta f$ 로 FDT 에 의해 연결된다.

**③ 핵 자기공명(NMR/MRI)**: RF 코일의 저항이 존슨 잡음을 내고, 이것이 신호 대 잡음비(SNR)를 제한한다. 초전도 코일은 $R \to 0$ 으로 잡음을 줄인다.

**④ 콘덴서 전압 잡음**: 회로 내 커패시터 양단의 전압 요동 $\langle V^2 \rangle = k_BT/C$. 이것은 $C$ 가 커지면 잡음이 줄어듦을 의미한다. 아날로그-디지털 변환기(ADC)의 샘플링 잡음이 이 원리로 분석된다.

**⑤ 생물 이온 채널**: 세포막의 이온 채널 저항이 존슨 잡음을 내고, 이것이 신경 신호의 최소 감지 가능 전류를 결정한다. 감각 기관(시각, 청각)의 민감도 한계가 FDT 로 설명된다.

**⑥ 볼로미터**: 적외선 검출기의 감도가 $\langle V^2 \rangle = 4k_TBR\Delta f$ 에 의한 열잡음으로 제한된다. 절대온도 0 에 가까이 냉각해야 고감도 달성.

---

## 🔍 직관의 함정

**함정 1: "저항이 없으면 잡음도 없다"**

이것은 맞지만 주의가 필요하다. 초전도 회로($R = 0$)에서 열 잡음은 없지만, 양자 잡음(영점 요동)이 남는다 ($T \to 0$ 극한에서 $\hbar\omega/2$ 항). 완전히 잡음 없는 회로는 고전적으로도 양자적으로도 불가능하다.

**함정 2: "$\langle V^2 \rangle = 4k_TBR\Delta f$ 는 회로가 연결되었을 때만"**

아니다. 이것은 저항기 자체의 내부 요동이다. 개방 회로(아무것도 연결 안 한)에서도 성립한다 — 측정 행위가 잡음을 만드는 게 아니다.

**함정 3: "잡음 파워가 주파수에 무관하다 (백색 잡음)"**

고전 FDT 에서는 $S_V(f) = 4k_TBR$ 이 주파수 독립 (백색). 하지만 $hf \sim k_BT$ 인 주파수 이상에서는 양자 보정:
$$S_V(f) = 4Rhf\left[\frac{1}{e^{hf/k_BT}-1} + \frac{1}{2}\right]$$
이 필요하다. 상온($T=300\,\text{K}$)에서 이 전환 주파수는 $f \sim k_BT/h \approx 6.25\,\text{THz}$ (적외선).

**함정 4: "콘덴서 $\langle V^2 \rangle = k_BT/C$ 는 대역폭과 무관하다"**

맞다 — 이것이 흥미롭다. $RC$ 회로에서 대역폭 $\Delta f = 1/(4RC)$ 이지만, $\langle V^2 \rangle = 4k_TBR \cdot 1/(4RC) = k_BT/C$ 로 $R$ 이 상쇄된다. 마찰(저항)이 클수록 대역폭이 좁아지지만 잡음 전력은 같다.

---

## ⚙️ 제1원리 유도

### 방법 1: 나이퀴스트의 열역학 논증 (1928)

**설정**: 특성 임피던스 $Z_0 = R$ 인 전송선(transmission line), 길이 $L$, 두 끝에 동일한 저항 $R$ 을 연결. 열 평형.

**전송선의 평형 에너지**: 각 전자기 모드의 에너지는 등분배에 의해 $k_BT$ (전기 + 자기 각 $k_BT/2$).

$L$ 길이 전송선의 주파수 $f$ 에서 $f + \Delta f$ 사이의 모드 수: $\Delta N = 2L\Delta f/v$ (광속 $v$, 양 방향).

전송선의 총 에너지: $U = k_BT \cdot 2L\Delta f/v$

단위 시간당 한 끝 저항에 전달되는 에너지 (빛의 속도로 전파):
$$P = \frac{U\cdot v}{2L} = k_BT\,\Delta f$$

저항 $R$ 이 받는 전력이 $P = \langle V_{\rm open}^2\rangle/(4R)$ (정합 조건):

$$k_BT\,\Delta f = \frac{\langle V_{\rm open}^2\rangle}{4R}$$

$$\boxed{\langle V^2\rangle = 4k_BTR\,\Delta f}$$

$\square$

이것이 나이퀴스트의 원래 유도다. 열역학 이외의 가정 없음.

---

### 방법 2: 드루드 모델에서의 직접 유도

전자 $n$ 개, 질량 $m_e$, 전하 $-e$, 완화 시간 $\tau_{\rm relax}$ (충돌 간 평균 시간).

드루드 마찰 계수: $\gamma_e = m_e/\tau_{\rm relax}$

저항의 미시 표현: $R = \gamma_e L/(ne^2 A)$ ($A$ = 단면적, $L$ = 길이).

전류 요동의 랑주뱅 방정식 (단위 길이당):

$$m_e\dot{J}(t)/ne = -\frac{m_e}{\tau_{\rm relax}}\frac{J(t)}{ne} + \frac{\xi(t)}{neA}$$

요동력 상관 (1D FDT): $\langle\xi(t)\xi(t')\rangle = 2\gamma_e k_BT\delta(t-t')$

이를 전류 밀도로 변환해 전압 잡음 스펙트럼 계산:

$$S_V(f) = \langle|\tilde{V}(f)|^2\rangle = \frac{4k_BT\,\text{Re}[Z(f)]}{1 + (f/f_c)^2} \xrightarrow{f \ll f_c} 4k_BTR$$

여기서 $f_c = 1/(2\pi\tau_{\rm relax}) \approx 10^{12}$ Hz (금속에서) $\gg$ 통상 측정 대역폭. $\square$

---

### 방법 3: FDT 직접 적용 ($A = V$, $f = Q$)

RC 회로를 단일 자유도 계로 보자. $A = V$ (콘덴서 전압), 외부 자극 = 전하 $Q$.

정적 감수율 (Ch2-01):
$$\chi = \frac{\partial\langle V\rangle}{\partial Q}\bigg|_{Q=0} = \frac{1}{C}$$

FDT: $\chi = \langle \delta V^2\rangle / k_BT$:

$$\frac{1}{C} = \frac{\langle\delta V^2\rangle}{k_BT} \implies \boxed{\langle V^2\rangle = \frac{k_BT}{C}}$$

$\square$

이것이 **콘덴서 열잡음**이다. 저항 $R$ 에 무관 — 마찰의 세기는 대역폭과 잡음 크기가 정확히 상쇄되도록 묶여 있다.

---

### 방법 4: 파워 스펙트럼에서 시간 도메인 잡음 계산

$RC$ 병렬 회로의 임피던스: $Z(\omega) = R/(1 + i\omega RC)$

$\text{Re}[Z(\omega)] = R/(1 + \omega^2R^2C^2)$

동역학 FDT (전기 버전):

$$S_V(\omega) = 4k_BT\,\text{Re}[Z(\omega)] = \frac{4k_BTR}{1+\omega^2R^2C^2}$$

시간 도메인 분산 ($\omega_c = 1/RC$):

$$\langle V^2\rangle = \int_{-\infty}^\infty \frac{S_V(\omega)}{2\pi}\,d\omega = \frac{4k_BTR}{2\pi}\int_{-\infty}^\infty\frac{d\omega}{1+\omega^2R^2C^2}$$

$$= \frac{4k_BTR}{2\pi}\cdot\frac{\pi}{RC} = \frac{2k_BTR}{RC} \cdot \frac{1}{2} = \frac{k_BT}{C}$$

$\square$

여기서 $R$ 이 완전히 상쇄된다는 사실 — 대역폭 $\propto 1/RC$ 와 스펙트럼 밀도 $\propto R$ 이 곱해서 상쇄.

---

### 방법 5: 노이즈 등가 회로

테브냥(Thévenin) 등가: 저항기 = 잡음 없는 저항 $R$ 직렬로 이상적 잡음 전압원 $V_n$:

$$S_{V_n}(f) = 4k_BTR \quad [\text{V}^2/\text{Hz}]$$

노턴(Norton) 등가: 저항기 = 잡음 없는 저항 $R$ 병렬로 이상적 잡음 전류원 $I_n$:

$$S_{I_n}(f) = \frac{S_{V_n}}{R^2} = \frac{4k_BT}{R} \quad [\text{A}^2/\text{Hz}]$$

이 등가 표현이 회로 시뮬레이션(SPICE)에서 저항 잡음 모델의 표준이다. $\square$

---

### 양자 버전 (Callen-Welton)

$\hbar\omega \gtrsim k_BT$ 영역에서 양자 FDT:

$$S_V(\omega) = 4R\hbar\omega\left[\frac{1}{e^{\hbar\omega/k_BT}-1} + \frac{1}{2}\right] = 2R\hbar\omega\coth\left(\frac{\hbar\omega}{2k_BT}\right)$$

- 고온($\hbar\omega \ll k_BT$): $\coth(\hbar\omega/2k_BT) \approx 2k_BT/\hbar\omega$ → $S_V = 4k_BTR$ (고전 회복)
- 영온($T \to 0$): $\coth \to 1$ → $S_V = 2R\hbar\omega$ (양자 영점 잡음)

$$\langle V^2\rangle_{T=0} = \int_0^{\omega_{\rm max}} \frac{R\hbar\omega}{\pi}\,d\omega = \frac{R\hbar\omega_{\rm max}^2}{2\pi}$$

$\square$

---

## 🧪 실험·관측 증거

**① 존슨 (1928)**: 진공관 증폭기로 저항기(탄소, 와이어) 양단 잡음 전압 측정. $\langle V^2\rangle \propto RT$ 를 $200\,\text{K} \sim 600\,\text{K}$ 범위에서 검증. $k_B$ 를 볼츠만의 값과 1% 이내 일치.

**② 나이퀴스트 (1928)**: 같은 해 이론 논문에서 전송선 모드 계산으로 $4k_BTR$ 을 유도. 고전 이론이 $hf \ll k_BT$ 에서만 적용됨을 명시.

**③ LIGO 열잡음 (2009)**: Advanced LIGO 의 반사경 코팅(TaO $\cdot$ SiO$_2$)의 열잡음이 FDT 로 예측한 값과 일치함을 직접 측정 (Abramovici 외). 검출 가능 중력파 변형(strain)의 하한이 $h \sim 10^{-23}/\sqrt{\text{Hz}}$ 에서 FDT 로 결정.

**④ 양자 존슨 잡음 (Koch et al., 1982)**: 4.2 K 에서 마이크로파 주파수($f = 1\sim6\,\text{GHz}$, $hf/k_BT \sim 0.1\sim0.6$)에서 $S_V(f)$ 를 측정. 고전 $4k_BTR$ 에서 벗어나는 양자 보정이 Callen-Welton 공식과 일치.

**⑤ 단분자 잡음 (Bezryadin et al., 2000)**: 탄소 나노튜브 한 개의 저항($R \sim 6.5\,\text{k}\Omega$)과 전류 잡음 측정. $S_I = 4k_BT/R$ (고전) + 쇼트 잡음 $S_I = 2eI$ (양자) 분리 관측.

---

## 🔬 경계

**① 주파수 상한 (양자)**: $f > k_BT/h \approx 6.25\,\text{THz}$ (상온)에서 $S_V \neq 4k_TBR$. 양자 버전 필수. 밀리미터파·테라헤르츠·광학 회로에서 양자 보정이 필수.

**② 비선형 소자**: 다이오드, 트랜지스터는 선형 수동 소자가 아니므로 $S_V = 4k_TBR$ 이 직접 적용되지 않는다. 쇼트 잡음 $S_I = 2eI$ (전자의 산탄 잡음), 1/f 잡음 (플리커 잡음)이 추가 성분으로 등장.

**③ 비평형 저항**: 전류 $I$ 가 흐르는 저항기는 $I^2R$ 의 에너지 소산 → 온도 상승. 진정한 $T$ 가 증가하므로 $S_V = 4k_BTR$ 이 이 새 $T$ 로 성립하지만, 측정이 복잡해진다.

**④ 1/f 잡음 (플리커 잡음)**: 저주파에서 $S_V \propto 1/f$ 인 성분이 FDT 예측을 벗어난다. 이것은 저항체 내부의 느린 요동 (트랩, 이온 이동)에서 기인하며, 비마르코프 요동의 예다.

**⑤ 슈퍼커패시터와 비이상 거동**: 실제 커패시터는 등가 직렬 저항(ESR)을 가지며, 주파수 의존 임피던스를 보인다. $\langle V^2\rangle = k_BT/C$ 는 이상 커패시터에서만 정확히 성립.

---

## 🧬 횡단 원리

**전기판 FDT**: 존슨-나이퀴스트 잡음은 역학계의 FDT ($\langle\xi^2\rangle = 2\gamma k_BT$)와 정확히 대응한다:

| 역학계 | 회로 |
|--------|------|
| 마찰 $\gamma$ | 저항 $R$ |
| 요동력 $\xi(t)$ | 잡음 전압 $V_n(t)$ |
| $\langle\xi^2\rangle = 2\gamma k_BT$ | $S_V = 4k_TBR$ (백색 잡음 가정) |
| 속도 $v$ | 전류 $I$ |
| 운동량 $p$ | 전하 $Q$ |
| 관성 $m$ | 인덕턴스 $L$ |
| 스프링 $k$ | $1/C$ |

이 대응표가 회로와 역학계의 유사성(analogy)을 요동-소산 수준에서 완성한다.

**정보와의 연결**: $\langle V^2\rangle = k_BT/C$ 는 $k_BT$ 의 에너지가 커패시터에 저장됨을 의미한다. 이 에너지가 정보 저장 비용과 연결된다 — 1비트를 커패시터에 저장하려면 최소 $k_BT\ln 2$ 의 에너지가 필요하다 (란다우어 원리의 회로 버전) (→ Ch4-04 란다우어 원리).

---

## 🪜 창발

**L0 measurement-uncertainty-distilled**: 존슨 잡음은 전자 측정 기기의 근본 잡음 한계를 설정한다. 전압계, 전류계의 SNR 이 $k_BT$ 로 하한이 결정된다.

**L3 quantum-information**: 초전도 큐비트 회로에서 양자 존슨 잡음이 큐비트 결맞음 시간 $T_2$ 를 제한한다. 양자 컴퓨터의 오류율이 FDT 에 의해 부분적으로 결정된다.

**L3 QFT**: 전자기장의 진공 요동(Casimir 등)이 회로 수준에서는 양자 Johnson 잡음으로 나타난다. 완전한 QFT 에서 광자의 영점 요동과 회로 임피던스의 관계가 확립된다.

**LIGO → 중력파**: 반사경 FDT 열잡음이 중력파 검출 감도의 근본 한계. 위 레이어(중력 물리)의 관측이 FDT 에 의해 제한된다.

---

## 📐 예측·반증

**예측 1**: 저항 $R$ 을 $n$ 배 늘리면 잡음 파워 $\langle V^2\rangle \propto R$ 이 $n$ 배 증가해야 한다. 대역폭을 고정하면 $V_{\rm rms} \propto \sqrt{R}$. 정밀 저잡음 측정으로 1% 이내 검증 가능.

**예측 2**: $\langle V^2\rangle = k_BT/C$ 에서 $C$ 를 $n$ 배 늘리면 잡음이 $1/n$ 배로 줄어야 한다. ADC 샘플링 커패시터 크기와 잡음의 관계로 검증.

**예측 3 (양자 보정)**: 마이크로파 주파수($\sim\text{GHz}$)에서 극저온($T < 100\,\text{mK}$)으로 냉각하면 $\hbar\omega \gtrsim k_BT$ 가 되어 고전 $4k_TBR$ 에서 벗어나야 한다. 현대 마이크로파 양자 광학 실험으로 검증됨.

**반증 조건**: 만약 $\langle V^2\rangle = 4k_TBR\Delta f$ 가 열 평형 저항기에서 성립하지 않는다면, 이것은 FDT 의 실패 (= 열역학 제2법칙 위반)를 의미한다. 지금까지 FDT 위반은 관측되지 않았다.

---

## 🤔 다음 질문

1. **점성·열전도의 일반화**: 존슨 잡음이 전기 저항의 FDT 라면, 점성 저항과 요동, 열 저항과 열 요동도 같은 원리로 표현되는가? 모든 수송 계수가 평형 상관 함수로 쓰이는 일반 이론은? → **Ch2-05 그린-쿠보 관계**

2. **정보와의 연결**: $\langle V^2\rangle = k_BT/C$ 가 커패시터에 $k_BT$ 의 열에너지가 저장됨을 의미한다면, 이것이 정보 저장 비용 (란다우어 원리)과 어떻게 연결되는가? → **Ch4-04 란다우어 원리**

---

### 실험 1 — RC 회로 열잡음 시뮬레이션: $\langle V^2\rangle = k_BT/C$

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import signal

def johnson_nyquist_simulation(R=1e3, C=1e-6, kT=1.0,
                                dt=1e-7, N=2000000, n_runs=20, seed=0):
    """
    RC 회로 열잡음 시뮬레이션.
    dV/dt = -V/(RC) + sqrt(2kT/(RC²)) * noise
    이산화: V[n+1] = V[n]*(1 - dt/RC) + sqrt(2kT*dt/RC²) * N(0,1)
    → 정상 상태 분산 ⟨V²⟩ = kT/C 검증
    """
    rng = np.random.default_rng(seed)
    tau = R * C
    sigma_step = np.sqrt(2 * kT * dt / (tau * C))  # 이산화 잡음 표준편차

    var_list = []
    psd_list = []

    for run in range(n_runs):
        V = 0.0
        Vs = np.empty(N)
        for i in range(N):
            V = V * (1 - dt / tau) + sigma_step * rng.standard_normal()
            Vs[i] = V

        # 정상 상태 분산 (후반부)
        var_list.append(np.var(Vs[N//2:]))

        # PSD 계산 (Welch)
        f_psd, psd = signal.welch(Vs, fs=1.0/dt, nperseg=2**14)
        psd_list.append(psd)

    var_mean = np.mean(var_list)
    psd_mean = np.mean(psd_list, axis=0)

    # 이론값
    var_theory = kT / C
    psd_theory_dc = 4 * kT * R  # 저주파 스펙트럼 밀도

    print(f"\n=== RC 회로 존슨 잡음 (R={R:.0f}Ω, C={C:.2e}F, kT={kT}) ===")
    print(f"  이론 ⟨V²⟩ = kT/C  = {var_theory:.6f}")
    print(f"  측정 ⟨V²⟩          = {var_mean:.6f}")
    print(f"  비율 ⟨V²⟩C/kT      = {var_mean*C/kT:.4f}  (=1이어야 함)")
    print(f"  이론 S_V(f≈0) = 4kTR = {psd_theory_dc:.4e} V²/Hz")
    print(f"  측정 S_V(f≈0)        = {psd_mean[1]:.4e} V²/Hz")

    fig, axes = plt.subplots(1, 3, figsize=(15, 5))

    # 분산 분포
    axes[0].bar(['이론\n$k_BT/C$', '시뮬레이션\n$\\langle V^2\\rangle$'],
                [var_theory, var_mean], color=['steelblue', 'coral'], alpha=0.7)
    axes[0].set_ylabel('전압 분산 ($\\text{V}^2$)')
    axes[0].set_title(r'$\langle V^2\rangle = k_BT/C$ 검증')
    axes[0].grid(True, alpha=0.3)

    # PSD 플롯
    f_c = 1.0 / (2 * np.pi * tau)
    mask = f_psd < 10 * f_c
    axes[1].loglog(f_psd[mask], psd_mean[mask], 'b-', label='시뮬레이션 PSD', lw=1.5)
    psd_lorentz = psd_theory_dc / (1 + (f_psd[mask] / f_c)**2)
    axes[1].loglog(f_psd[mask], psd_lorentz, 'r--', lw=1.5,
                   label=r'$4k_BTR/(1+(f/f_c)^2)$')
    axes[1].axvline(f_c, color='k', linestyle=':', alpha=0.6, label=f'$f_c$={f_c:.1f} Hz')
    axes[1].set_xlabel('주파수 $f$ (Hz)')
    axes[1].set_ylabel('$S_V(f)$ ($\\text{V}^2/\\text{Hz}$)')
    axes[1].set_title('전압 잡음 파워 스펙트럼 (PSD)')
    axes[1].legend(); axes[1].grid(True, alpha=0.3)

    # 다양한 C 값에서 ⟨V²⟩ vs kT/C
    C_values = np.array([1e-7, 3e-7, 1e-6, 3e-6, 1e-5])
    var_measured_arr = []
    for C_val in C_values:
        tau_val = R * C_val
        sig = np.sqrt(2 * kT * dt / (tau_val * C_val))
        V = 0.0
        Vs = np.empty(N // 5)
        rng2 = np.random.default_rng(42)
        for i in range(N // 5):
            V = V * (1 - dt / tau_val) + sig * rng2.standard_normal()
            Vs[i] = V
        var_measured_arr.append(np.var(Vs[len(Vs)//2:]))

    kT_C_theory = kT / C_values
    axes[2].loglog(C_values, kT_C_theory, 'r--', lw=2, label='이론 $k_BT/C$')
    axes[2].loglog(C_values, var_measured_arr, 'bo-', lw=1.5, markersize=7, label='시뮬레이션')
    axes[2].set_xlabel('커패시턴스 $C$ (F)')
    axes[2].set_ylabel(r'$\langle V^2\rangle$ (V²)')
    axes[2].set_title(r'$\langle V^2\rangle = k_BT/C$ (C 의존성)')
    axes[2].legend(); axes[2].grid(True, alpha=0.3)

    plt.tight_layout()
    plt.savefig('johnson_nyquist.png', dpi=150)
    plt.show()

johnson_nyquist_simulation()
```

---

### 실험 2 — 존슨 잡음으로 $k_B$ 추출

```python
import numpy as np
import matplotlib.pyplot as plt

def extract_kB_from_johnson_noise(T_values_K=None, R_ohm=1e4,
                                   C_F=1e-8, dt=1e-9, N=3000000, seed=5):
    """
    여러 온도에서 RC 회로 시뮬레이션 → ⟨V²⟩ 측정 → kB = ⟨V²⟩·C/T 추출
    """
    if T_values_K is None:
        T_values_K = [100, 200, 300, 400, 500]
    kB_true = 1.380649e-23  # J/K

    rng = np.random.default_rng(seed)
    kB_extracted = []
    var_measured = []

    for T in T_values_K:
        kT_val = kB_true * T
        tau = R_ohm * C_F
        sigma_step = np.sqrt(2 * kT_val * dt / (tau * C_F))

        V = 0.0
        Vs = np.empty(N)
        for i in range(N):
            V = V * (1 - dt / tau) + sigma_step * rng.standard_normal()
            Vs[i] = V

        var_V = np.var(Vs[N//2:])
        var_measured.append(var_V)
        kB_ext = var_V * C_F / T
        kB_extracted.append(kB_ext)

    print(f"\n=== 존슨 잡음에서 볼츠만 상수 추출 (R={R_ohm:.0f}Ω, C={C_F:.1e}F) ===")
    print(f"{'T (K)':>8} {'⟨V²⟩ (V²)':>14} {'kB 추출':>14} {'오차 (%)':>10}")
    print("-" * 55)
    for T, var_V, kB_e in zip(T_values_K, var_measured, kB_extracted):
        err_pct = abs(kB_e - kB_true) / kB_true * 100
        print(f"{T:8.0f} {var_V:14.4e} {kB_e:14.4e} {err_pct:10.2f}")
    print(f"\n  참값 kB = {kB_true:.6e} J/K")
    print(f"  평균 추출값 = {np.mean(kB_extracted):.6e} J/K")

    fig, axes = plt.subplots(1, 2, figsize=(12, 5))

    # ⟨V²⟩ vs T
    T_arr = np.array(T_values_K)
    var_arr = np.array(var_measured)
    T_line = np.linspace(T_arr.min()*0.9, T_arr.max()*1.1, 100)
    axes[0].scatter(T_arr, var_arr, color='blue', zorder=3, s=80, label='시뮬레이션')
    axes[0].plot(T_line, kB_true/C_F * T_line, 'r--', lw=2,
                 label=f'이론 $k_BT/C$ ($k_B$={kB_true:.2e})')
    axes[0].set_xlabel('온도 $T$ (K)')
    axes[0].set_ylabel(r'$\langle V^2\rangle$ (V²)')
    axes[0].set_title(r'존슨 잡음 $\langle V^2\rangle = k_BT/C$ vs $T$')
    axes[0].legend(); axes[0].grid(True, alpha=0.3)

    # kB 추출값
    axes[1].bar(range(len(T_values_K)), np.array(kB_extracted)/kB_true,
                color='steelblue', alpha=0.7)
    axes[1].axhline(1.0, color='r', linestyle='--', lw=2, label='이상값 = 1')
    axes[1].set_xticks(range(len(T_values_K)))
    axes[1].set_xticklabels([f'{T}K' for T in T_values_K])
    axes[1].set_ylabel('추출 $k_B$ / 참값 $k_B$')
    axes[1].set_title('볼츠만 상수 추출 (존슨 잡음 역산)')
    axes[1].legend(); axes[1].grid(True, alpha=0.3)
    axes[1].set_ylim(0.95, 1.05)

    plt.tight_layout()
    plt.savefig('johnson_kB_extraction.png', dpi=150)
    plt.show()

extract_kB_from_johnson_noise()
```

---

## 📝 연습문제

<details>
<summary><b>연습문제 1 [기초] — 존슨 잡음 계산과 측정 한계</b></summary>

**문제**: 상온 $T = 300\,\text{K}$ 에서 $R = 1\,\text{M}\Omega$ 저항기의 존슨 잡음 전압 RMS 값을 대역폭 $\Delta f = 10\,\text{kHz}$ 에서 계산하라. 이 저항기로 $1\,\mu\text{V}$ 신호를 측정할 수 있는가?

**풀이**:

$$\langle V^2\rangle = 4k_BTR\Delta f$$
$$= 4 \times 1.381\times10^{-23} \times 300 \times 10^6 \times 10^4$$
$$= 4 \times 1.381\times10^{-23} \times 3\times10^{11}$$
$$= 1.657\times10^{-11}\,\text{V}^2$$

$$V_{\rm rms} = \sqrt{\langle V^2\rangle} = \sqrt{1.657\times10^{-11}} \approx 4.07\,\mu\text{V}$$

$1\,\mu\text{V}$ 신호는 $V_{\rm rms} \approx 4\,\mu\text{V}$ 잡음보다 작으므로 **측정 불가능**하다.  
SNR = $V_{\rm signal}/V_{\rm rms} = 1/4.07 \approx 0.25 \ll 1$.

해결책: (1) $R$ 을 낮춤, (2) 대역폭 $\Delta f$ 를 줄임, (3) 냉각 ($T$ 감소). 예를 들어 $T = 77\,\text{K}$ (액체 질소)로 냉각하면 $V_{\rm rms} \propto \sqrt{T}$ 로 약 2배 감소한다. $\square$

</details>

<details>
<summary><b>연습문제 2 [심화] — 최적 증폭기 잡음 지수 (Friis 공식)</b></summary>

**문제**: 두 개의 저잡음 증폭기(LNA)를 직렬로 연결했다. 첫 번째 증폭기: 이득 $G_1 = 10\,\text{dB}$, 잡음 지수 $F_1 = 2\,\text{dB}$. 두 번째: $G_2 = 20\,\text{dB}$, $F_2 = 5\,\text{dB}$. Friis 공식으로 전체 잡음 지수를 계산하고, 물리적으로 해석하라. 왜 첫 번째 단의 잡음이 지배적인가?

**풀이**:

dB → 선형 변환: $G_1 = 10$, $F_1 = 1.585$; $G_2 = 100$, $F_2 = 3.162$.

**Friis 공식**:
$$F_{\rm total} = F_1 + \frac{F_2 - 1}{G_1} = 1.585 + \frac{3.162 - 1}{10} = 1.585 + 0.216 = 1.801$$

잡음 지수: $F_{\rm total,dB} = 10\log_{10}(1.801) \approx 2.55\,\text{dB}$

**물리적 해석**: 첫 번째 단의 잡음이 $G_1$ 배 증폭되어 두 번째 단에 도달하므로, 두 번째 단의 잡음은 상대적으로 $(F_2-1)/G_1$ 배 희석된다. 이득이 클수록 두 번째 단 잡음의 기여가 줄어든다.

이것의 존슨 잡음 관련: $F_1 = 1 + T_1^{\rm noise}/T_0$ (시스템 잡음 온도로 표현). 첫 번째 LNA 의 입력 등가 잡음 온도 $T_1^{\rm noise} = (F_1-1)T_0 = 0.585\times290\,\text{K} = 170\,\text{K}$. 이것을 낮추는 것이 저잡음 설계의 핵심이다. $\square$

</details>

<details>
<summary><b>연습문제 3 [논문 비평] — Johnson (1928) & Nyquist (1928) 쌍둥이 논문</b></summary>

**문제**: 존슨(J.B. Johnson, *Phys. Rev.* 32, 97, 1928)과 나이퀴스트(H. Nyquist, *Phys. Rev.* 32, 110, 1928)의 논문 쌍을 비평하라: (1) 나이퀴스트 유도의 핵심 아이디어는? (2) 이 두 논문이 "측정으로 FDT 를 확인"한 것이 맞는가? (3) 현대적 관점에서 이 논문들의 한계는?

**비평**:

**(1) 나이퀴스트 아이디어**: 특성 임피던스가 맞는 전송선에서 전자기 모드의 등분배 에너지 $k_BT$ 와 이 에너지가 단위 시간당 양 끝으로 운반되는 양을 계산. 독특한 점: 동역학적 세부 사항(전자의 충돌) 없이 열역학만으로 유도했다. "전송선 + 등분배" 논증이 핵심.

**(2) FDT 확인 여부**: 엄밀히는 FDT 의 특수 경우 (단일 자유도 $R$) 를 확인했다. 완전한 동역학 FDT ($\chi''(\omega)$ ↔ $C(\omega)$ 등식)는 쿠보(1957)까지 기다려야 한다. 그러나 개념적으로는 "마찰(저항)과 요동(잡음)의 결합 상수 = $k_BT$" 를 최초로 실험으로 확인했다.

**(3) 현대적 한계**:
- 양자 보정을 포함하지 않았다 ($hf/k_BT \ll 1$ 암묵 가정).
- 비선형 소자, 1/f 잡음, 비마르코프 계에 대한 언급 없음.
- 단일 모드 근사 (실제 전송선은 연속 분포).

하지만 이 한계는 1928년 맥락에서는 이해 가능하며, 양자전기역학과 반도체 물리가 발달하기 이전이었다. 두 논문이 같은 저널 같은 호에 나란히 발표된 것은 이론-실험 협력의 모범 사례다.

</details>

---

🧩 **Principle** — 저항 $R$ 이 열 속에 있으면 피할 수 없는 전압 요동 $S_V = 4k_BTR$ 을 발생한다. 회로의 마찰(줄 열)과 요동(잡음)은 한 뿌리이며 $k_BT$ 로 묶인다. RC 회로에서 $R$ 이 상쇄되어 $\langle V^2\rangle = k_BT/C$ 가 나오는 것은 FDT 의 정교한 귀결이다.

🔬 **Boundary** — 고주파($f > k_BT/h \approx 6\,\text{THz}$ at 300K)에서 양자 보정 필수. 비선형 소자·비평형 전류에서 1/f 잡음·쇼트 잡음이 추가. 초전도($R=0$)에서 열잡음은 없지만 양자 영점 잡음 잔류.

🪜 **Emergence** — 존슨 잡음은 LIGO 중력파 검출의 근본 한계를 설정하고, 초전도 큐비트 결맞음 시간 $T_2$ 를 제한한다. 위로는 양자 마이크로파 광학 실험의 단일 광자 수준 잡음 측정으로 확장된다. 란다우어 원리(Ch4-04)와 연결되면 "커패시터 비트 저장 비용 = $k_BT\ln2$" 로 이어진다.

---

<div align="center">

[◀ 이전: 확산과 이동도](./03-diffusion-and-mobility.md) · [📚 README](../README.md) · [다음: 그린-쿠보 관계 ▶](./05-green-kubo.md)

</div>
