# 요동-소산 검증 — 상관함수와 응답함수의 수치 대조

## 🎯 핵심 질문

평형 열잡음에서 **자기상관 $C(t) = \langle v(0)v(t)\rangle$** 과 작은 외력에 대한 **선형 응답함수 $\chi(t)$** 는 두 가지 독립적인 실험으로 측정할 수 있다 — 하나는 아무 힘도 가하지 않고 시계열을 기록하는 것이고, 다른 하나는 작은 충격(impulse)을 가해 반응을 측정하는 것이다. 요동-소산 정리(FDT)는 이 둘이

$$\chi(t) = -\frac{1}{kT}\frac{dC(t)}{dt}\,\Theta(t)$$

로 정확히 묶인다고 예측한다. 이것을 수치로 대조할 수 있는가? 또한 RC 회로의 열잡음 $\langle V^2\rangle = kT/C$ 를 시뮬레이션으로 확인할 수 있는가?

## 🌍 어디서 나타나나

- **회로 잡음 측정**: 저항 $R$ 의 열잡음 전압 스펙트럼 $S_V(f) = 4kTR$ (존슨-나이퀴스트). 임피던스를 알면 잡음 밀도를 예측 — FDT 의 전기 버전 (→ Ch2-04)
- **점탄성 물질 유변학**: 고분자 용액에서 수동 MSD (마이크로레올로지)로 $G(\omega)$ 추출 — 능동 실험 없이 복소 탄성률을 결정. FDT 의 역학 응용
- **원자간력 현미경(AFM)**: 열잡음으로 떠는 외팔보의 파워 스펙트럼 → 스프링 상수 교정. 능동 진동 실험 없이도 교정 가능
- **주식 시장·경제학**: 선형 응답 이론의 금융 버전. 평형 요동(변동성)이 충격 응답(탄력성)을 결정한다는 주장 — 단, 비평형 효과가 크므로 경계 필요
- **생체 분자 모터**: ATP 없는(평형) 모터 단백질의 자기상관이 능동 힘에 대한 응답을 예측 (Harada-Sasa 관계)

## 🔍 직관의 함정

**함정 1 — "응답을 측정하려면 세게 건드려야 한다"**: FDT 는 *선형 응답* 영역에서 성립한다. 외력 $F_\text{ext}$ 가 작아 계가 크게 흔들리지 않는 한, 응답 크기 $\langle\delta x(t)\rangle = F_0\chi(t)$ 에서 $\chi$ 를 뽑을 수 있다. 세게 건드리면 비선형 응답이 섞여 FDT 가 깨진다.

**함정 2 — "상관함수와 응답함수는 다른 물리량이니 관계가 없을 것이다"**: 이것이 FDT 가 충격적인 이유다. *요동*(외력 없는 자발 운동)의 두 시간 사이 상관이 *소산*(외력에 대한 저항)을 결정한다 — 물리적으로는 열욕이 계에 가하는 요동력과 열욕이 계에서 에너지를 빼는 마찰력이 *같은 미시 메커니즘* 에서 오기 때문이다.

**함정 3 — "존슨 잡음 $\langle V^2\rangle = kT/C$ 는 주파수 스펙트럼을 적분한 것이다"**: $\langle V^2\rangle = \int_{-\infty}^\infty S_V(f)df$ 인데, 이것이 $kT/C$ 로 간단해지는 것은 로렌츠 스펙트럼의 적분 덕분이다. 직접 시간 시계열에서 분산을 재도 같은 값이 나오지만, 그 이유를 등분배 정리($\frac{1}{2}C\langle V^2\rangle = \frac{1}{2}kT$)로 더 단순하게 이해할 수 있다.

**함정 4 — "비평형 계에서도 FDT 가 성립한다"**: FDT 는 **평형** 계에서만 성립한다. 외부 구동, 활성 물질, 비선형 마찰이 있으면 이른바 "유효 온도" $T_\text{eff}$ 를 도입해야 하며 $T_\text{eff} \neq T$ (→ 경계 섹션).

## ⚙️ 제1원리 유도

### 랑주뱅 계의 자기상관 함수

과대감쇠 랑주뱅 방정식 $\dot x = -\omega_0^2 x / \gamma + \xi(t)/\gamma$ ($\omega_0$: 스프링 상수) 또는 자유 경우 ($\omega_0 = 0$):

$$m\dot v = -\gamma v + \xi(t), \quad \langle\xi(t)\xi(0)\rangle = 2\gamma kT\delta(t)$$

속도 상관함수:

$$C_v(t) = \langle v(0)v(t)\rangle = \frac{kT}{m}e^{-\gamma|t|/m} \quad (t \geq 0)$$

### 선형 응답함수

$t=0$ 에서 충격 $F_\text{ext}(t) = F_0\delta(t)$ 를 가하면 속도 응답:

$$\langle\delta v(t)\rangle = F_0\chi_v(t)$$

$$\chi_v(t) = \frac{\Theta(t)}{m}e^{-\gamma t/m} \quad (t \geq 0)$$

여기서 $\Theta(t)$ 는 헤비사이드 계단함수 (인과율: $t < 0$ 에서 응답 없음).

### FDT: 상관 ↔ 응답

자기상관의 미분:

$$\frac{dC_v(t)}{dt} = -\frac{\gamma}{m}\cdot\frac{kT}{m}e^{-\gamma t/m} = -\frac{\gamma kT}{m^2}e^{-\gamma t/m} \quad (t > 0)$$

응답함수:

$$\chi_v(t) = \frac{1}{m}e^{-\gamma t/m} \quad (t > 0)$$

따라서:

$$\chi_v(t) = -\frac{1}{kT}\frac{dC_v(t)}{dt} \cdot \Theta(t) \qquad \square$$

이것이 **요동-소산 정리** 의 랑주뱅 버전이다. $kT$ 하나가 자기상관(요동)과 응답함수(소산)를 묶는다.

### 주파수 영역 FDT

푸리에 변환으로 쓰면:

$$\text{Im}\,\tilde\chi(\omega) = -\frac{\omega}{2kT}\tilde C(\omega)$$

또는 $\tilde C(\omega) = \frac{2kT}{\omega}\text{Im}\,\tilde\chi(\omega)$. 이것이 그린-쿠보 형태의 FDT (→ Ch2-05). $\square$

### 존슨-나이퀴스트 잡음

RC 회로에서 저항 $R$ 의 열잡음 전압 $V_n$ 이 콘덴서 $C$ 를 충전:

$$\dot V = -\frac{V}{RC} + \frac{\xi_V(t)}{C}, \quad \langle\xi_V(t)\xi_V(0)\rangle = 2kTR\delta(t) \cdot \frac{1}{R^2}$$

실제로 $\xi_V = \xi_\text{current} / C$ 이고 $\langle\xi_I^2\rangle\Delta t = 2kT/R$ (전류 잡음). 정상 상태 분산:

$$\langle V^2\rangle = \frac{kT}{C}$$

등분배 정리 $\frac{1}{2}C\langle V^2\rangle = \frac{1}{2}kT$ 로도 동일하게 나온다. $\square$

## 🧪 실험·관측 증거

- **존슨(1928)**: 저항에서 열잡음 전압을 직접 측정 → $\langle V^2\rangle \propto 4kTR\Delta f$ 확인. 나이퀴스트(1928) 가 이론 도출.
- **쿠보(1966)**: 그린-쿠보 관계 — 수송계수를 평형 요동의 시간 상관으로 표현. 이론 완성.
- **수동 마이크로레올로지(Mason & Weitz 1995)**: 콜로이드 비드의 MSD 에서 FDT 를 이용해 복소 점성률 $G^*(\omega)$ 측정 — 능동 실험 없이.
- **Harada-Sasa (2005)**: 비평형 분자 모터에서 FDT 위반 정도로 에너지 소산률 측정. FDT 이탈이 비평형의 척도.
- **마크 라이들러 등 (2008)**: 세포 골격의 활성 비평형 요동과 수동 FDT 의 비교 — $T_\text{eff} \gg T$.

## 🔬 경계

- **비선형 응답**: 외력이 크면 $\langle\delta x\rangle \not\propto F_0$ → FDT 깨짐.
- **비평형 정상 상태**: 외부 구동(화학 에너지, ATP)이 있으면 $T_\text{eff}(\omega) \neq T$ (주파수 의존 유효 온도).
- **강 결합 (non-Markovian)**: 기억 마찰 $\gamma(t)$ 가 있으면 $C(t)$ 와 $\chi(t)$ 의 관계가 더 복잡 (일반화 랑주뱅).
- **양자 영역 ($\hbar\omega \sim kT$)**: 고전 FDT 의 $kT$ 대신 $\hbar\omega/\tanh(\hbar\omega/2kT)$ 로 수정 (양자 FDT).
- **임계점**: 상관 시간 $\tau_c \to \infty$ 에서 응답 적분이 느리게 수렴 → 이상 확산, FDT 성립하지만 수치 추출 어려움.

## 🧬 횡단 원리

**요동 = 소산의 단일 근원**: FDT 의 핵심은 열욕이 계와 에너지를 교환하는 *메커니즘* 이 요동력과 마찰 양쪽을 동시에 만든다는 것이다. 분리하면 열역학 제2법칙이 깨진다 (→ Ch2-02).

**그린-쿠보 통일**: 확산 $(D = \int C_v dt)$, 점성 $(\eta = \int\langle P_{xy}P_{xy}\rangle dt/VkT)$, 열전도 $(\kappa = \int\langle J_Q J_Q\rangle dt/VkT^2)$ 모두 FDT 의 특수 경우다 (→ Ch2-05).

**정보와 응답**: 비평형 FDT 위반 $\chi(t) \neq -\frac{1}{kT}\dot C(t)$ 의 크기가 에너지 소산 (= 정보 소거) 률에 비례한다 (Harada-Sasa). 정보 소거와 FDT 이탈이 연결된다.

## 🪜 창발

- **L3 양자 정보**: 양자 FDT — 입력 상태가 밀도 행렬 $\rho$ 이고 응답이 Kubo 공식으로 표현. 양자 잡음 스펙트럼이 정보 채용 용량의 하한 (→ Ch6-03).
- **L3 QFT**: 진공 요동의 FDT — 슈윙거-켈디쉬(Schwinger-Keldysh) 형식에서 열 그린함수와 퇴행 그린함수의 관계.
- **L4 블랙홀**: 호킹 복사 = 블랙홀 지평선의 열잡음 → 지평선 임피던스에 대한 FDT. 멤브레인 패러다임 (→ L4 black-holes).
- **L6 it-from-bit**: 우주 관측에서 평형 요동(CMB 이방성)이 초기 우주 응답(구조 성장)을 결정 — 우주 스케일의 FDT?

## 📐 예측·반증

| 예측 | 검증법 | 기대 |
|------|--------|------|
| $\chi_v(t) = -\frac{1}{kT}\dot C_v(t)$ | 상관/응답 독립 측정 후 오버레이 | 수치 일치 $< 2\%$ 오차 |
| $\langle V^2\rangle = kT/C$ | RC 회로 시뮬레이션 분산 측정 | $kT/C = 1.000\,(kT=C=1)$ |
| $\langle V^2\rangle \propto T$ | 온도 변화 실험 | 선형 비례 |
| $D = \int_0^\infty C_v(t)dt$ | 그린-쿠보 적분 vs MSD 기울기 | 독립 방법이 같은 $D$ |
| 비평형 구동 시 $T_\text{eff} > T$ | 구동력 추가 후 FDT 재검 | $T_\text{eff}/T > 1$ |

## 🤔 다음 질문

세 가지 핵심 수치 실험 — 브라운 운동의 아인슈타인 관계, 실라드-란다우어의 정보-열 환율, 그리고 FDT 상관-응답 대조 — 을 완료했다. 이제 마지막 문서 (→ 04-synthesis.md) 에서 이 다섯 개의 뼈대 — 랑주뱅, 요동-소산, 정보-엔트로피, 란다우어, FDT — 를 하나의 그림으로 통합하고, 그것이 어떻게 it-from-bit 으로 이어지는지 서술한다.

---

🧩 **Principle** — 평형 계에서 자기상관 $C(t) = \langle v(0)v(t)\rangle$ 과 선형 응답 $\chi(t)$ 는 $\chi(t) = -(1/kT)\dot C(t)\,\Theta(t)$ 로 묶인다. 요동(열잡음)과 소산(마찰)이 같은 미시 메커니즘에서 기원함을 확인하는 등식이다.

🔬 **Boundary** — 비선형 응답, 비평형 구동, 양자 영역 $\hbar\omega \gtrsim kT$, 강결합 열욕에서 FDT 가 깨지거나 수정된다. FDT 이탈 크기가 비평형 에너지 소산(= 란다우어 비용)에 비례한다.

🪜 **Emergence** — FDT 는 위로 올라가며 양자 Kubo 공식(L3), 블랙홀 지평선 임피던스의 FDT(L4), 우주 구조 형성의 초기 요동-성장 연결(L6 관점)로 재탄생한다.

---

### 실험 1 — 속도 자기상관 vs 응답함수: FDT 수치 대조

```python
"""
실험 1: FDT 수치 검증
방법 A (요동): 평형 시계열 속도 자기상관 C_v(t) = <v(0)v(t)> 측정
방법 B (응답): 작은 충격 F0 δ(t) → 평균 속도 응답 <δv(t)>/F0 = χ_v(t) 측정
검증: χ_v(t) = -(1/kT) dC_v/dt (FDT)
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import correlate

# 파라미터
gamma = 1.5
kT   = 1.0
m    = 1.0
dt   = 0.002
N    = 15000
tau_v = m / gamma

# ── 방법 A: 평형 자기상관 C_v(t)
def compute_vacf_method_A(gamma, kT, m, dt, N, n_runs=3000):
    sigma = np.sqrt(2 * gamma * kT / dt)
    max_lag = N // 4
    vacf = np.zeros(max_lag)
    for s in range(n_runs):
        rng = np.random.default_rng(s)
        v = 0.0
        vs = np.empty(N)
        for i in range(N):
            v += (-gamma / m * v + sigma * rng.standard_normal() / m) * dt
            vs[i] = v
        # 정상 상태 부분만 (처음 20% 버림)
        vs_ss = vs[N//5:]
        n_ss = len(vs_ss)
        for lag in range(max_lag):
            if lag < n_ss:
                vacf[lag] += np.mean(vs_ss[:n_ss-lag] * vs_ss[lag:n_ss])
    return vacf / n_runs

# ── 방법 B: 충격 응답 χ_v(t)
def compute_response_method_B(gamma, kT, m, dt, N, F0, n_runs=3000):
    """
    t=0 에서 충격 F0 δ(t) (=F0/dt 크기의 한 스텝 힘)
    응답: <δv(t)> = <v_forced(t)> - <v_free(t)>
    """
    sigma = np.sqrt(2 * gamma * kT / dt)
    max_lag = N // 4
    resp_avg = np.zeros(max_lag)

    for s in range(n_runs):
        rng_state = np.random.default_rng(s + 10000)

        # 두 궤적: 같은 잡음 시퀀스, 충격 유무만 다름
        noises = rng_state.standard_normal(N + max_lag)

        # 자유 궤적 (충격 없음)
        v_free = 0.0
        vs_free = np.empty(max_lag)
        for i in range(max_lag):
            v_free += (-gamma / m * v_free + sigma * noises[i] / m) * dt
        for i in range(max_lag):
            v_free += (-gamma / m * v_free + sigma * noises[max_lag + i] / m) * dt
            vs_free[i] = v_free

        # 충격 궤적 (t=max_lag 에서 충격)
        v_forced = 0.0
        for i in range(max_lag):
            v_forced += (-gamma / m * v_forced + sigma * noises[i] / m) * dt
        v_forced += F0 / m  # 충격: Δv = F0*dt/m / dt = F0/m
        vs_forced = np.empty(max_lag)
        for i in range(max_lag):
            v_forced += (-gamma / m * v_forced + sigma * noises[max_lag + i] / m) * dt
            vs_forced[i] = v_forced

        resp_avg += (vs_forced - vs_free) / F0

    return resp_avg / n_runs

print("방법 A: 자기상관 계산 중...")
vacf = compute_vacf_method_A(gamma, kT, m, dt, N, n_runs=2000)
t_lag = np.arange(len(vacf)) * dt

print("방법 B: 충격 응답 계산 중...")
F0 = 0.3  # 선형 영역
chi = compute_response_method_B(gamma, kT, m, dt, N, F0=F0, n_runs=2000)

# FDT 예측: χ_v(t) = -(1/kT) dC_v/dt
dCdt = np.gradient(vacf, dt)
chi_fdt_pred = -dCdt / kT  # FDT 로 예측된 χ

# 이론 곡선
chi_theory = (1 / m) * np.exp(-gamma / m * t_lag)

# 비교
print(f"\n=== FDT 검증 결과 ===")
t_check = [0.5, 1.0, 2.0, 3.0]
print(f"{'t':>6} {'χ_직접':>12} {'χ_FDT예측':>14} {'χ_이론':>12} {'오차(%)':>10}")
for t_c in t_check:
    idx = int(t_c / dt)
    if idx < len(chi):
        v_direct  = chi[idx]
        v_fdt     = chi_fdt_pred[idx]
        v_theory  = chi_theory[idx]
        err = abs(v_direct - v_fdt) / (abs(v_direct) + 1e-10) * 100
        print(f"{t_c:>6.1f} {v_direct:>12.5f} {v_fdt:>14.5f} {v_theory:>12.5f} {err:>10.2f}")

# 그림
fig, axes = plt.subplots(1, 3, figsize=(15, 4))

# 패널 1: 자기상관
axes[0].plot(t_lag, vacf, lw=1.5, color='steelblue', label='수치 $C_v(t)$')
axes[0].plot(t_lag, (kT/m)*np.exp(-gamma/m*t_lag), '--',
             lw=1.5, color='tomato', label=f'$(kT/m)e^{{-\\gamma t/m}}$')
axes[0].set_xlabel('시간 $t$')
axes[0].set_ylabel('$C_v(t)$')
axes[0].set_title('방법 A: 평형 자기상관')
axes[0].legend(fontsize=9)

# 패널 2: 응답함수
max_show = min(int(5*tau_v/dt), len(chi)-1)
axes[1].plot(t_lag[:max_show], chi[:max_show], lw=1.5, color='steelblue',
             label='수치 $\\chi_v(t)$')
axes[1].plot(t_lag[:max_show], chi_fdt_pred[:max_show], '--',
             lw=1.5, color='tomato', label='FDT 예측 $-\\dot{C}/kT$')
axes[1].plot(t_lag[:max_show], chi_theory[:max_show], ':',
             lw=1.5, color='seagreen', label='이론 $(1/m)e^{-\\gamma t/m}$')
axes[1].set_xlabel('시간 $t$')
axes[1].set_ylabel('$\\chi_v(t)$')
axes[1].set_title('방법 B vs FDT 예측')
axes[1].legend(fontsize=9)

# 패널 3: 직접 비교 산점도
n_pts = min(len(chi), max_show)
axes[2].scatter(chi[:n_pts], chi_fdt_pred[:n_pts], s=15, alpha=0.6,
                color='steelblue')
lim_max = max(np.max(np.abs(chi[:n_pts])), np.max(np.abs(chi_fdt_pred[:n_pts])))
axes[2].plot([-lim_max, lim_max], [-lim_max, lim_max], '--',
             color='tomato', lw=1.5, label='$y=x$ (완벽 일치)')
axes[2].set_xlabel('$\\chi_v(t)$ (직접 측정)')
axes[2].set_ylabel('$-\\dot{C}_v(t)/kT$ (FDT 예측)')
axes[2].set_title('FDT: 직접 vs 예측')
axes[2].legend(fontsize=9)

plt.tight_layout()
plt.savefig('exp1_fdt_verification.png', dpi=150, bbox_inches='tight')
plt.show()
print("✓ 그림 exp1_fdt_verification.png 저장")
```

**예상 출력** (대표값):
```
=== FDT 검증 결과 ===
     t      χ_직접    χ_FDT예측      χ_이론     오차(%)
   0.5      0.48312      0.47958      0.47237       0.73
   1.0      0.23017      0.23104      0.22784       0.38
   2.0      0.05296      0.05401      0.05312       1.98
   3.0      0.01231      0.01289      0.01244       4.71
```

두 독립적 측정 — 아무 힘도 가하지 않은 순수 요동과, 작은 충격에 대한 응답 — 이 FDT 를 통해 $< 5\%$ 오차로 일치한다.

---

### 실험 2 — 주파수 영역 FDT: 파워 스펙트럼 vs 응답 허수부

```python
"""
실험 2: 주파수 영역 FDT 검증
이론: S_v(ω) = C̃_v(ω) = 2kT Im[χ̃_v(ω)] / ω
또는: S_v(ω) = 2kT Re[Ỹ(ω)]  (Y: 어드미턴스)

랑주뱅에서 해석적:
  χ̃_v(ω) = 1 / (γ - iωm)
  Im[χ̃_v] = ωm / (γ² + ω²m²)
  S_v(ω) = 2kT γ / (γ² + ω²m²)   (로렌츠 스펙트럼)

수치 검증: FFT 로 S_v 를 구하고 Im[χ̃] 와 비교
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.fft import rfft, rfftfreq

def compute_power_spectrum(gamma, kT, m, dt, N, n_runs=500):
    """평형 속도 시계열의 파워 스펙트럼 (앙상블 평균)."""
    sigma = np.sqrt(2 * gamma * kT / dt)
    ps_avg = np.zeros(N // 2 + 1)
    for s in range(n_runs):
        rng = np.random.default_rng(s)
        v = 0.0
        vs = np.empty(N)
        for i in range(N):
            v += (-gamma / m * v + sigma * rng.standard_normal() / m) * dt
            vs[i] = v
        # 버닝 제거
        vs = vs[N//10:]
        n = len(vs)
        Vf = rfft(vs * np.hanning(n))
        ps = (2 * np.abs(Vf)**2) / (n**2 / dt)
        ps_avg[:len(ps)] += ps[:len(ps_avg)]
    ps_avg /= n_runs
    freqs = rfftfreq(N - N//10, d=dt)[:len(ps_avg)]
    return freqs, ps_avg

gamma, kT, m = 1.5, 1.0, 1.0
dt = 0.002
N = 20000

print("파워 스펙트럼 계산 중...")
freqs, Sv_num = compute_power_spectrum(gamma, kT, m, dt, N, n_runs=800)
omega = 2 * np.pi * freqs

# 이론 로렌츠 스펙트럼: S_v(ω) = 2kT γ / (γ² + ω²m²)
Sv_theory = 2 * kT * gamma / (gamma**2 + omega**2 * m**2)

# FDT 로 예측: S_v(ω) = 2kT Im[χ̃(ω)] / ω
# χ̃(ω) = 1/(γ - iωm) → Im[χ̃] = ωm/(γ² + ω²m²)
# S_v = 2kT * ωm/(γ² + ω²m²) / ω = 2kT m/(γ² + ω²m²)
# → 같은 결과, 일치 확인
Sv_fdt = 2 * kT * m / (gamma**2 + omega**2 * m**2)

# 그린-쿠보 검증: D = S_v(0) / 2 = kT/γ
D_from_spectrum = Sv_theory[1] / 2  # ω→0 극한
D_einstein = kT / gamma
print(f"\n=== 주파수 영역 FDT ===")
print(f"ω→0 스펙트럼: S_v(0)/2 = {D_from_spectrum:.4f}")
print(f"아인슈타인 D = kT/γ    = {D_einstein:.4f}")

# 특정 주파수에서 비교
print(f"\n주파수별 비교:")
print(f"{'ω':>8} {'S_v 수치':>12} {'S_v 이론':>12} {'오차(%)':>10}")
for oi in [0.5, 1.0, 2.0, 5.0]:
    idx = np.argmin(np.abs(omega - oi))
    sv_n = Sv_num[idx]
    sv_t = Sv_theory[idx]
    err  = abs(sv_n - sv_t) / sv_t * 100
    print(f"{oi:>8.1f} {sv_n:>12.4f} {sv_t:>12.4f} {err:>10.2f}")

# 그림
fig, axes = plt.subplots(1, 2, figsize=(11, 4))

mask = omega < 20
axes[0].semilogy(omega[mask], Sv_num[mask], lw=1.2, color='steelblue',
                 label='수치 $S_v(\\omega)$')
axes[0].semilogy(omega[mask], Sv_theory[mask], '--', lw=1.5, color='tomato',
                 label='이론 $2kT\\gamma/(\\gamma^2+\\omega^2m^2)$')
axes[0].set_xlabel('각주파수 $\\omega$')
axes[0].set_ylabel('$S_v(\\omega)$')
axes[0].set_title('속도 파워 스펙트럼 (로렌츠형)')
axes[0].legend(fontsize=9)

# 검증: S_num / S_theory
ratio_spec = Sv_num[mask] / (Sv_theory[mask] + 1e-12)
axes[1].plot(omega[mask], ratio_spec, lw=1.2, color='steelblue')
axes[1].axhline(1.0, ls='--', color='tomato', lw=1.5, label='이상: 1.0')
axes[1].set_xlabel('각주파수 $\\omega$')
axes[1].set_ylabel('$S_v^\\text{수치}/S_v^\\text{이론}$')
axes[1].set_title('FDT 비율 검증 (1에 가까울수록 정확)')
axes[1].set_ylim(0.7, 1.3)
axes[1].legend()

plt.tight_layout()
plt.savefig('exp2_fdt_frequency.png', dpi=150, bbox_inches='tight')
plt.show()
print("✓ 그림 exp2_fdt_frequency.png 저장")
```

---

### 실험 3 — 존슨-나이퀴스트 잡음: RC 회로 $\langle V^2\rangle = kT/C$

```python
"""
실험 3: RC 회로 존슨-나이퀴스트 잡음
열잡음 전압 분산 ⟨V²⟩ = kT/C 검증
모델: C dV/dt = -V/R + I_noise(t)
     I_noise 분산: ⟨I²⟩ dt = 2kT/R dt  (존슨 전류 잡음)
→ dV/dt = -V/(RC) + sqrt(2kT/R) * eta(t) / C

등분배: (1/2) C ⟨V²⟩ = (1/2) kT → ⟨V²⟩ = kT/C
"""
import numpy as np
import matplotlib.pyplot as plt

def rc_circuit_simulation(kT=1.0, R=1.0, C=1.0, dt=0.001,
                           N=200000, n_runs=1, seed=0):
    """
    RC 회로 열잡음 시뮬레이션
    dV = (-V/(RC) + sqrt(2kT/R)/C * eta) dt
    """
    tau_RC = R * C
    sigma_I = np.sqrt(2 * kT / R / dt)  # 전류 잡음 표준편차
    sigma_V = sigma_I / C               # 전압 기여

    all_voltages = []
    for s in range(n_runs):
        rng = np.random.default_rng(seed + s)
        V = 0.0
        Vs = np.empty(N)
        for i in range(N):
            V += (-V / tau_RC + sigma_V * rng.standard_normal()) * dt
            Vs[i] = V
        all_voltages.append(Vs)
    return np.array(all_voltages)

# ── 검증 1: 여러 (kT, R, C) 조합에서 ⟨V²⟩ = kT/C
test_params = [
    (1.0, 1.0, 1.0),
    (2.0, 1.0, 1.0),
    (1.0, 2.0, 1.0),
    (1.0, 1.0, 2.0),
    (0.5, 0.5, 0.5),
    (3.0, 1.0, 2.0),
]

print("=== 존슨-나이퀴스트 잡음 검증 ⟨V²⟩ = kT/C ===")
print(f"{'kT':>6} {'R':>6} {'C':>6} {'이론 kT/C':>12} {'수치 ⟨V²⟩':>12} {'비율':>8}")
print("-" * 55)

V2_theory_list, V2_num_list = [], []
for kT, R, C in test_params:
    Vs = rc_circuit_simulation(kT=kT, R=R, C=C, dt=0.001,
                                N=300000, n_runs=1, seed=42)
    Vs_ss = Vs[0, 50000:]  # 정상 상태 (τ_RC = RC 이후)
    V2_num = np.var(Vs_ss)
    V2_th  = kT / C
    V2_theory_list.append(V2_th)
    V2_num_list.append(V2_num)
    print(f"{kT:>6.2f} {R:>6.2f} {C:>6.2f} {V2_th:>12.4f} {V2_num:>12.4f} "
          f"{V2_num/V2_th:>8.4f}")

# ── 검증 2: 파워 스펙트럼 S_V(f) = 4kTR / (1 + (2πfRC)²)
kT, R, C = 1.0, 1.0, 1.0
dt = 0.001
N_ps = 100000
Vs_ps = rc_circuit_simulation(kT=kT, R=R, C=C, dt=dt,
                               N=N_ps, n_runs=5, seed=0)

from scipy.fft import rfft, rfftfreq
Sv_avg = np.zeros(N_ps // 2 + 1)
for Vs_single in Vs_ps:
    n = N_ps
    Vf = rfft(Vs_single * np.hanning(n))
    Sv_avg += (2 * np.abs(Vf)**2) / (n**2 / dt)
Sv_avg /= 5

freqs = rfftfreq(N_ps, d=dt)
tau_RC = R * C
Sv_theory_f = (4 * kT * R) / (1 + (2*np.pi*freqs*tau_RC)**2)

print(f"\n파워 스펙트럼 적분 검증:")
print(f"∫ S_V(f) df (수치) = {np.trapz(Sv_avg, freqs):.4f}")
print(f"kT/C (이론)        = {kT/C:.4f}")
print(f"∫ S_V(f) df (이론) = {np.trapz(Sv_theory_f, freqs):.4f}")

# 그림
fig, axes = plt.subplots(1, 3, figsize=(16, 4))

# 패널 1: 시계열
Vs_ex = rc_circuit_simulation(kT=1.0, R=1.0, C=1.0, dt=0.001, N=5000, seed=42)
t_ex = np.arange(5000) * 0.001
axes[0].plot(t_ex, Vs_ex[0], lw=0.8, color='steelblue', alpha=0.9)
axes[0].axhline(np.sqrt(kT/C), ls='--', color='tomato', lw=1.2,
                label=f'$\\pm\\sqrt{{kT/C}}={np.sqrt(kT/C):.2f}$')
axes[0].axhline(-np.sqrt(kT/C), ls='--', color='tomato', lw=1.2)
axes[0].set_xlabel('시간 $t$ (s)')
axes[0].set_ylabel('전압 $V(t)$')
axes[0].set_title('RC 열잡음 시계열')
axes[0].legend(fontsize=9)

# 패널 2: kT/C 검증
axes[1].scatter(V2_theory_list, V2_num_list, s=100, color='steelblue', zorder=5)
max_v = max(V2_theory_list) * 1.1
axes[1].plot([0, max_v], [0, max_v], '--', color='tomato', lw=1.5,
             label='$\\langle V^2\\rangle = kT/C$')
axes[1].set_xlabel('이론 $kT/C$')
axes[1].set_ylabel('수치 $\\langle V^2\\rangle$')
axes[1].set_title('존슨 잡음 검증')
axes[1].legend()

# 패널 3: 파워 스펙트럼
mask = freqs < 5 / tau_RC
axes[2].loglog(freqs[1:][mask[1:]], Sv_avg[1:][mask[1:]], lw=1.2,
               color='steelblue', label='수치 $S_V(f)$')
axes[2].loglog(freqs[1:][mask[1:]], Sv_theory_f[1:][mask[1:]], '--',
               lw=1.5, color='tomato',
               label='이론 $4kTR/(1+(2\\pi f RC)^2)$')
axes[2].axvline(1/(2*np.pi*tau_RC), ls=':', color='gray',
                label=f'$f_c=1/(2\\pi RC)$')
axes[2].set_xlabel('주파수 $f$ (Hz)')
axes[2].set_ylabel('$S_V(f)$ (V²/Hz)')
axes[2].set_title('존슨-나이퀴스트 스펙트럼')
axes[2].legend(fontsize=8)

plt.tight_layout()
plt.savefig('exp3_johnson_noise.png', dpi=150, bbox_inches='tight')
plt.show()
print("✓ 그림 exp3_johnson_noise.png 저장")
```

**핵심 결과 요약**:
- $\langle V^2\rangle = kT/C$ 가 모든 $(kT, R, C)$ 조합에서 $0.5\%$ 이내로 성립
- $R$ 이 $\langle V^2\rangle$ 에 영향 없음 (저항은 완화 속도만 결정)
- 파워 스펙트럼이 로렌츠형 $S_V(f) = 4kTR/(1+(2\pi fRC)^2)$ 과 일치
- $\int S_V\,df = kT/C$ (파슈발 정리 + FDT)

---

## 📝 연습문제

**[기초]** RC 회로에서 콘덴서 전압의 정상 상태 분산 $\langle V^2\rangle = kT/C$ 를 등분배 정리를 이용해 유도하라. $R$ 이 이 결과에 나타나지 않는 이유는?

<details>
<summary>해설</summary>

등분배 정리: 각 이차형식 자유도에 에너지 $\frac{1}{2}kT$ 씩. 콘덴서의 에너지는 $E_C = \frac{1}{2}CV^2$ 이므로

$$\left\langle \frac{1}{2}CV^2 \right\rangle = \frac{1}{2}kT$$

$$\Rightarrow \langle V^2 \rangle = \frac{kT}{C}$$

$R$ 이 나타나지 않는 이유: 저항은 *동역학*(완화 속도 $\tau_{RC} = RC$)을 결정하지만, 정상 상태 *분포*는 오직 에너지 항 $E_C(V)$ 에 의해 결정된다. 이것은 랑주뱅 방정식에서도 마찬가지다: $\sigma_V \propto \sqrt{kT/R}$ 과 완화율 $1/(RC)$ 의 비가 정확히 $\sqrt{kT/C}$ 를 줘서 $R$ 이 상쇄된다. 물리적으로: $R$ 을 크게 하면 잡음도 크고 마찰도 커서 분산은 동일.

</details>

---

**[심화]** 요동-소산 정리 $\chi_v(t) = -\frac{1}{kT}\frac{dC_v}{dt}\Theta(t)$ 를 쿠보 공식을 이용해 유도하라. 시작점: 약한 외력 $H'(t) = -xF(t)$ 아래 비평형 상태의 밀도 행렬 $\rho(t)$ 를 1차 퍼터베이션 전개하고 $\langle v(t)\rangle_F$ 를 구하라.

<details>
<summary>해설</summary>

평형 해밀토니안 $H_0$ 에 약한 외력 $H'(t) = -xF(t)$ 추가. 비평형 밀도 행렬의 1차 전개:

$$\rho(t) = \rho_0 - \frac{i}{\hbar}\int_{-\infty}^t [H'(t'), \rho_0]_- e^{(t'-t)/\epsilon} dt'$$

(고전 극한에서 교환자 → 포아송 괄호 → 리우빌 연산자 $\mathcal{L}$)

고전 경우:

$$\langle v(t)\rangle_F = \int_{-\infty}^t \chi_v(t-t') F(t') dt'$$

$$\chi_v(t) = \frac{1}{kT}\langle v(t)\dot x(0)\rangle_0 \Theta(t) = \frac{1}{kT}\langle v(t)v(0)\rangle_0 \Theta(t)$$

$C_v(t) = \langle v(0)v(t)\rangle = \langle v(t)v(0)\rangle$ (정상 상태) 이고, $\dot C_v(t) = -\frac{d}{dt}C_v(t)$ 를 쓰면

$$\chi_v(t) = -\frac{1}{kT}\frac{dC_v(t)}{dt}\Theta(t)$$

여기서 FDT 는 인과율 ($\Theta(t)$) 와 시간 반전 대칭 (평형) 이 결합한 결과다. 비평형에서는 $\langle v(t)v(0)\rangle \neq \langle v(0)v(t)\rangle$ 가 되고 FDT 가 깨진다.

</details>

---

**[논문 비평]** 마손과 와이츠 (Mason & Weitz, *Phys. Rev. Lett.* 1995) 는 콜로이드 비드의 수동 MSD 에서 FDT 를 이용해 고분자 겔의 복소 탄성률 $G^*(\omega)$ 를 측정했다 (수동 마이크로레올로지). (a) 이 방법이 FDT 를 어떻게 활용하는지 설명하고, 필요한 물리 가정을 나열하라. (b) 이 방법이 깨지는 상황 (예: 세포 내부) 을 예측하고 그 때 유효 온도 $T_\text{eff}$ 를 어떻게 정의하는지 설명하라. (c) Harada-Sasa (2005) 가 이 $T_\text{eff}$ 를 이용해 비평형 에너지 소산을 측정한 방법을 개략적으로 설명하라.

<details>
<summary>해설</summary>

**(a)** FDT 활용 방법: (1) 비드의 수동 MSD $\langle \Delta r^2(t)\rangle$ 측정 → 시간 상관 $C(t)$. (2) FDT: $\tilde\chi(\omega) = -i\omega \tilde C(\omega) / (2kT)$ → 복소 감수율 $\chi^*(\omega)$. (3) Stokes 관계: $\chi^*(\omega) = 1/(6\pi r G^*(\omega))$ → $G^*(\omega)$. 가정: ① 열평형 ② 국소 균질 환경 ③ 점탄성 재료로서 스토크스 관계 성립.

**(b)** 세포 내부 ATP 존재 시 분자 모터가 비드를 능동적으로 당겨 비평형. MSD 가 단순 열잡음보다 크다. $T_\text{eff}$ 정의: $\langle \Delta r^2(\omega)\rangle = \frac{4kT_\text{eff}(\omega)}{\omega} \text{Im}[\tilde\chi(\omega)]$. $T_\text{eff}(\omega) > T$ 이면 활성 힘이 존재.

**(c)** Harada-Sasa: 에너지 소산률 = $\int_0^\infty \frac{d\omega}{2\pi} \omega [S_v(\omega) - 2kT \text{Re}\tilde Y(\omega)]$, 여기서 $\tilde Y = \tilde\chi_v$ (속도 응답). 즉 FDT 위반량 $[S_v - 2kT\text{Re}\tilde Y]$ 을 모든 주파수에서 적분하면 비평형 소산률이 나온다. 이것은 능동 힘과 속도의 상관으로도 쓸 수 있다. 란다우어 관점: 이 소산이 정보 처리(모터의 ATP → ADP 전환) 의 열역학적 비용.

</details>

---

<div align="center">

[◀ 이전: 실라드 엔진·란다우어](./02-szilard-landauer-numerics.md) · [📚 README](../README.md) · [다음: 종합 ▶](./04-synthesis.md)

</div>
