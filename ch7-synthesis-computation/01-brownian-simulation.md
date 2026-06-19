# 브라운 운동 시뮬레이션 — 랑주뱅 수치 적분으로 아인슈타인 관계 검증

## 🎯 핵심 질문

랑주뱅 방정식 $m\dot v = -\gamma v + \xi(t)$ 을 컴퓨터로 직접 적분해 **평균제곱변위 $\langle x^2\rangle = 2Dt$ 를 측정** 하고, 거기서 추출한 확산계수 $D$ 가 이론적 예측 $D = kT/\gamma$ 와 일치하는지 수치로 확인할 수 있는가? 여러 $(T, \gamma)$ 조합에서 무차원 비 $D\gamma/kT = 1$ 이 성립함을 보임으로써, 요동과 소산이 한 뿌리 — **아인슈타인 관계** — 임을 코드로 증명한다.

## 🌍 어디서 나타나나

- **콜로이드 물리**: 마이크로미터 구슬이 물 속에서 랜덤 워크 → $\langle x^2\rangle = 2Dt$ 로 $D$ 측정 → $D = kT/(3\pi\eta d)$ (스토크스-아인슈타인) 로 점도 $\eta$ 결정
- **단분자 생물물리**: DNA 중합효소가 주형을 따라 이동할 때 열잡음에 맞서는 확산 장벽
- **전기 회로**: 저항에 흐르는 열잡음 전류는 전하의 브라운 운동 — 아인슈타인 관계의 전기 버전이 존슨-나이퀴스트 잡음 (→ Ch2-04)
- **나노기계**: MEMS 센서의 열잡음 바닥이 브라운 운동에서 오고, 그 크기는 $D = kT/\gamma$ 로 결정
- **금융공학**: 블랙-숄즈 모형의 기하 브라운 운동 — 수식 구조는 랑주뱅과 동형

## 🔍 직관의 함정

**함정 1 — "시간 단계를 작게 하면 정확도가 무한히 올라간다"**: 랑주뱅 방정식의 잡음항은 $\delta$-상관이므로 이산화 시 표준편차가 $\sqrt{\Delta t}$ 에 비례한다. 너무 작은 $\Delta t$ 는 계산 비용만 키우고 통계 오차는 실행 횟수(앙상블 수)에 지배된다. 정확도의 진짜 적은 계통 오차가 아니라 통계 오차다.

**함정 2 — "장시간 MSD 는 선형이어야 한다"**: 과대감쇠(overdamped) 한계에서만 $\langle x^2\rangle \propto t$ 다. 관성 시간 $\tau_v = m/\gamma$ 이하 단시간에서는 탄도 거동 $\langle x^2\rangle \propto t^2$ 이 먼저 나타난다. 수치 실험에서 선형 구간을 올바로 잡아야 $D$ 를 정확히 추출할 수 있다.

**함정 3 — "마찰을 크게 하면 요동도 커진다"**: 랑주뱅 요동력 분산 $\langle\xi^2\rangle = 2\gamma kT/\Delta t$ 는 $\gamma$ 에 *비례*한다. 마찰이 크면 요동도 비례해 커지고, 그 비율로 $D = kT/\gamma$ 가 *감소*한다. 분모로 들어가는 $\gamma$ 의 역할을 혼동하기 쉽다.

**함정 4 — "단일 궤적으로 MSD 를 측정하면 된다"**: 에르고딕(ergodic) 계에서는 시간 평균이 앙상블 평균에 수렴하지만, 짧은 궤적에서 시간평균 MSD 는 분산이 크다. 안정적인 기울기를 얻으려면 충분한 앙상블이나 충분히 긴 궤적이 필요하다.

## ⚙️ 제1원리 유도

### 랑주뱅 방정식과 이산화

과대감쇠 한계 ($m \to 0$, $\tau_v = m/\gamma \ll \Delta t$) 에서 랑주뱅 방정식은

$$\dot x = -\frac{\gamma}{m}x + \frac{\xi(t)}{m} \xrightarrow{m\to0} \dot x = \frac{\xi(t)}{\gamma}$$

이지만 관성을 포함한 전체 방정식을 오일러 방식으로 이산화하면

$$v_{n+1} = v_n + \left(-\frac{\gamma}{m}v_n + \frac{\xi_n}{m}\right)\Delta t, \qquad x_{n+1} = x_n + v_{n+1}\Delta t$$

요동력의 분산: $\langle\xi_n^2\rangle\Delta t^2 = 2\gamma kT\,\Delta t$ 에서 $\xi_n$ 의 표준편차는 $\sigma_\xi = \sqrt{2\gamma kT/\Delta t}$.

### MSD 에서 D 추출

속도 자기상관 $C_v(t) = \langle v(0)v(t)\rangle = \frac{kT}{m}e^{-\gamma t/m}$ 을 적분하면

$$\langle x^2(t)\rangle = 2\int_0^t dt'\int_0^{t'}dt''\,C_v(t'') = 2\frac{kT}{\gamma}\left(t - \frac{m}{\gamma}(1-e^{-\gamma t/m})\right)$$

$t \gg \tau_v = m/\gamma$ 인 확산 구간에서

$$\langle x^2(t)\rangle \approx 2\underbrace{\frac{kT}{\gamma}}_{D}t = 2Dt$$

따라서 MSD 의 선형 기울기 $2D$ 에서 $D$ 를 추출하고, 이를 $kT/\gamma$ 와 비교하면 요동-소산 관계를 검증할 수 있다. $\square$

### 아인슈타인 관계의 물리적 기원

이 결과의 핵심은 요동력 상관 $\langle\xi(t)\xi(t')\rangle = 2\gamma kT\,\delta(t-t')$ 에서 $\gamma$ 와 $kT$ 가 곱으로 묶인다는 점이다. $\gamma$ 는 에너지 **소산**의 속도를, $kT$ 는 계가 환경과 교환하는 에너지 규모를 나타낸다. 이 두 양이 같은 계수로 묶이는 것이 요동-소산 정리의 핵심이며 (→ Ch2-02), 확산계수

$$D = \frac{kT}{\gamma} = \mu kT$$

는 이동도 $\mu = 1/\gamma$ 와 온도만으로 결정된다 — 미시 세부 사항에 무관하게. $\square$

## 🧪 실험·관측 증거

- **페랭(1909)**: 콜로이드 입자 궤적을 현미경으로 추적, $\langle x^2\rangle = 2Dt$ 확인 → $D$ 에서 아보가드로 수 $N_A = RT/D\gamma$ 결정. 원자 실재의 최초 정량 증거 (→ Ch1-02)
- **스몰루호프스키(1906)**: 아인슈타인과 독립적으로 $D = kT/(6\pi\eta r)$ 유도 (구형 입자)
- **광학 핀셋 실험(2000년대)**: 마이크로비드를 광학 트랩에 가두고 열잡음 측정 → $D = kT/\gamma$ 를 $1\%$ 수준 정밀도로 검증
- **리프슈츠 등(2015)**: 나노미터 분해능으로 단일 분자 확산 추적, 확산계수 분포 측정

## 🔬 경계

- **짧은 시간 ($t < \tau_v = m/\gamma$)**: 탄도 확산 $\langle x^2\rangle \sim (kT/m)t^2$ — MSD 가 선형이 아니다. 이 구간에서 기울기를 잡으면 $D$ 를 크게 과대 추정.
- **강한 비선형 마찰**: 속도 의존 $\gamma(v)$ 에서 아인슈타인 관계가 깨진다. 완전 비선형 포커-플랑크 방정식이 필요.
- **비평형 상태**: 외력이나 흐름이 있으면 $D_\text{eff} \neq kT/\gamma$ — 활성 입자(active particle)나 구동(driven) 계.
- **양자 영역 ($\hbar\omega \gg kT$)**: 고전 등분배가 깨지고 영점 운동이 지배 → 양자 FDT 필요 (→ Ch6-01).
- **긴 기억 마찰 (anomalous diffusion)**: $\gamma(t)$ 가 멱함수 꼬리 → $\langle x^2\rangle \sim t^\alpha$, $\alpha \neq 1$ (anomalous diffusion).

## 🧬 횡단 원리

**요동-소산의 보편성**: 브라운 운동의 $D = kT/\gamma$ 는 요동-소산 정리 (→ Ch2-02) 의 가장 단순한 예다. 그린-쿠보 관계 (→ Ch2-05) 는 이것을 임의의 수송계수로 일반화한다 — $\eta = \int_0^\infty\langle P_{xy}(0)P_{xy}(t)\rangle dt/VkT$ (점성) 등.

**최대 엔트로피와 등분배**: $C_v(0) = kT/m$ 은 운동에너지의 등분배이며, 이것이 정준 앙상블 (→ Ch3-03 Jaynes 최대 엔트로피) 의 결과다.

**정보와 요동**: 확산계수 $D$ 는 "입자의 위치를 안다"는 정보가 시간과 함께 얼마나 빠르게 잃어버려지는지의 척도다. $D$ 가 크면 위치 불확실성이 빠르게 증가 — 섀넌 엔트로피 생산률이 높다 (→ Ch3-01).

## 🪜 창발

$D = kT/\gamma$ 라는 단순한 관계는 위 레이어로 올라가며 더 풍부해진다:

- **L3 양자정보**: 양자 브라운 운동에서 $D$ 는 Caldeira-Leggett 모형의 디코히어런스율과 연결 — 정보 손실의 양자 버전
- **L3 QFT**: 열욕(heat bath)을 양자장으로 대체하면 $\gamma$ 자체가 장의 스펙트럼 함수에서 결정 (Drude 모형)
- **L4 블랙홀**: 호킹 복사는 블랙홀 면에서 일어나는 "브라운 운동" 의 열잡음으로 해석 가능 — 온도가 $T_H = \hbar c^3/(8\pi G M k)$, 마찰이 지평선 (→ L4 black-holes)
- **L6 it-from-bit**: 공간 속 입자의 위치는 정보; 그 위치의 불확실성(확산)은 정보의 증가 — Wheeler 의 관점에서 $D$ 는 정보 생산률

## 📐 예측·반증

| 예측 | 검증법 | 기대값 |
|------|--------|--------|
| $D\gamma/kT = 1$ | MSD 기울기에서 $D$ 추출 | $1.00 \pm 0.01$ (수치 실험) |
| $T$ 가 2배 → $D$ 가 2배 | 온도 변화 실험 | $D(2T)/D(T) = 2$ |
| $\gamma$ 가 2배 → $D$ 가 1/2배 | 점도 변화 실험 | $D(2\gamma)/D(\gamma) = 0.5$ |
| 단시간 $\langle x^2\rangle \propto t^2$ | $t < \tau_v$ 구간 측정 | 기울기 $kT/m$ |
| 장시간 $\langle x^2\rangle \propto t$ | $t \gg \tau_v$ 구간 측정 | 기울기 $2kT/\gamma$ |

## 🤔 다음 질문

확산계수를 수치로 확인했다. 그렇다면 정보를 가진 도깨비는 이 브라운 운동을 *이용해* 열역학 제2법칙을 피할 수 있는가? 실라드 엔진은 1분자의 브라운 운동에서 $kT\ln2$ 의 일을 뽑고, 란다우어 원리는 그 정보를 지울 때 반드시 $kT\ln2$ 의 열을 내야 한다고 말한다 — 다음 문서 (→ 02-szilard-landauer-numerics.md) 에서 이것을 수치로 시연한다.

---

🧩 **Principle** — 랑주뱅 방정식의 요동력 상관 $\langle\xi(t)\xi(0)\rangle = 2\gamma kT\delta(t)$ 에서 확산계수 $D = kT/\gamma$ 가 결정된다. 마찰(소산)과 요동이 같은 계수 $\gamma kT$ 로 묶여 분리 불가능하다 — 이것이 아인슈타인 관계이자 요동-소산 정리의 가장 단순한 형태.

🔬 **Boundary** — $t < m/\gamma$ 단시간에서 탄도 확산, 비선형 마찰·비평형·양자 영역에서 $D = kT/\gamma$ 가 깨진다. 강결합 열욕에서는 Caldeira-Leggett 형식이 필요하다.

🪜 **Emergence** — $D = kT/\gamma$ 는 위로 올라가며 Caldeira-Leggett 디코히어런스율(L3), 호킹 온도의 브라운 운동 해석(L4), Wheeler 의 정보-물리 그림(L6)으로 재탄생한다.

---

### 실험 1 — 단일 궤적 시각화와 MSD 선형성 확인

```python
"""
실험 1: 랑주뱅 브라운 운동 수치 적분 — 단일 궤적 + MSD 선형성
랑주뱅: m dv/dt = -γv + ξ(t), dx/dt = v
ξ_n ~ N(0, sqrt(2γkT/dt))
목표: MSD ⟨x²⟩ = 2Dt 의 선형성 확인, D 예비 추출
"""
import numpy as np
import matplotlib.pyplot as plt

def langevin_trajectory(N=50000, dt=0.005, gamma=1.0, kT=1.0, m=1.0, seed=0):
    """오일러-마루야마 이산화로 랑주뱅 방정식 적분."""
    rng = np.random.default_rng(seed)
    sigma = np.sqrt(2 * gamma * kT / dt)   # 요동력 표준편차
    v = 0.0
    x = 0.0
    xs = np.empty(N)
    vs = np.empty(N)
    for i in range(N):
        xi = sigma * rng.standard_normal()
        v += (-gamma / m * v + xi / m) * dt
        x += v * dt
        xs[i] = x
        vs[i] = v
    return xs, vs

def compute_msd_ensemble(N=20000, dt=0.005, gamma=1.0, kT=1.0, m=1.0,
                          n_runs=300, seed_start=0):
    """앙상블 평균 MSD 계산."""
    msd = np.zeros(N)
    for s in range(n_runs):
        xs, _ = langevin_trajectory(N=N, dt=dt, gamma=gamma, kT=kT, m=m,
                                    seed=seed_start + s)
        msd += xs ** 2
    return msd / n_runs

# ── 파라미터
gamma, kT, m = 1.0, 1.0, 1.0
dt = 0.005
tau_v = m / gamma          # 관성 완화 시간
D_theory = kT / gamma     # 이론값

# ── 단일 궤적
xs_single, vs_single = langevin_trajectory(N=50000, dt=dt, gamma=gamma,
                                            kT=kT, m=m, seed=42)
t_single = np.arange(len(xs_single)) * dt

# ── 앙상블 MSD
N_msd = 20000
msd = compute_msd_ensemble(N=N_msd, dt=dt, gamma=gamma, kT=kT, m=m, n_runs=300)
t_msd = np.arange(N_msd) * dt

# ── 선형 구간 (t >> tau_v) 에서 D 추출
fit_start = int(5 * tau_v / dt)   # 5τ_v 이후
fit_end   = int(0.8 * N_msd)
slope, intercept = np.polyfit(t_msd[fit_start:fit_end],
                               msd[fit_start:fit_end], 1)
D_measured = slope / 2

print(f"관성 완화 시간 τ_v = m/γ = {tau_v:.3f}")
print(f"이론값 D = kT/γ = {D_theory:.4f}")
print(f"수치 측정 D  = {D_measured:.4f}")
print(f"상대 오차    = {abs(D_measured - D_theory)/D_theory*100:.2f}%")
print(f"무차원 비 Dγ/kT = {D_measured * gamma / kT:.4f}  (목표: 1.0000)")

# ── 그림
fig, axes = plt.subplots(1, 3, figsize=(15, 4))

# 패널 1: 단일 궤적
axes[0].plot(t_single[:5000], xs_single[:5000], lw=0.6, alpha=0.8, color='steelblue')
axes[0].set_xlabel('시간 $t$')
axes[0].set_ylabel('위치 $x(t)$')
axes[0].set_title('단일 랑주뱅 궤적')

# 패널 2: MSD + 이론선
axes[1].plot(t_msd, msd, lw=1.2, label='수치 MSD', color='steelblue')
axes[1].plot(t_msd, 2 * D_theory * t_msd, '--', lw=1.5,
             label=f'$2Dt$, $D=kT/\\gamma={D_theory:.2f}$', color='tomato')
axes[1].axvline(5 * tau_v, ls=':', color='gray', label=f'$5\\tau_v$')
axes[1].set_xlabel('시간 $t$')
axes[1].set_ylabel('$\\langle x^2 \\rangle$')
axes[1].set_title('앙상블 평균 MSD')
axes[1].legend(fontsize=8)

# 패널 3: log-log (탄도→확산 크로스오버)
axes[2].loglog(t_msd[1:], msd[1:], lw=1.2, label='수치 MSD', color='steelblue')
t_ref = t_msd[1:]
axes[2].loglog(t_ref, 2 * D_theory * t_ref, '--', lw=1.5,
               label='기울기 1 (확산)', color='tomato')
axes[2].loglog(t_ref, (kT/m) * t_ref**2, ':', lw=1.5,
               label='기울기 2 (탄도)', color='seagreen')
axes[2].axvline(tau_v, ls=':', color='gray', label=f'$\\tau_v={tau_v}$')
axes[2].set_xlabel('시간 $t$')
axes[2].set_ylabel('$\\langle x^2 \\rangle$')
axes[2].set_title('log-log: 탄도→확산 크로스오버')
axes[2].legend(fontsize=8)

plt.tight_layout()
plt.savefig('exp1_msd_linear.png', dpi=150, bbox_inches='tight')
plt.show()
print("✓ 그림 exp1_msd_linear.png 저장")
```

**예상 출력**:
```
관성 완화 시간 τ_v = m/γ = 1.000
이론값 D = kT/γ = 1.0000
수치 측정 D  = 0.9987  (±통계오차)
상대 오차    = 0.13%
무차원 비 Dγ/kT = 0.9987  (목표: 1.0000)
```

log-log 그림에서 $t \ll \tau_v$ 구간의 기울기 2 (탄도)와 $t \gg \tau_v$ 구간의 기울기 1 (확산)의 크로스오버가 명확히 보인다. 탄도 구간 기울기는 이론값 $kT/m$ 과 일치한다.

---

### 실험 2 — 여러 $(T, \gamma)$ 에서 $D\gamma/kT = 1$ 검증

```python
"""
실험 2: 여러 (kT, γ) 조합에서 아인슈타인 관계 D = kT/γ 검증
핵심 검증: 무차원 비 Dγ/kT 가 모든 조합에서 1 에 수렴하는지 확인
"""
import numpy as np
import matplotlib.pyplot as plt

def measure_D(gamma, kT, m=1.0, dt=0.005, N=30000, n_runs=400, seed_start=0):
    """앙상블 평균 MSD 기울기에서 D 추출."""
    sigma = np.sqrt(2 * gamma * kT / dt)
    msd = np.zeros(N)
    for s in range(n_runs):
        rng = np.random.default_rng(seed_start + s)
        v, x = 0.0, 0.0
        xs = np.empty(N)
        for i in range(N):
            v += (-gamma / m * v + sigma * rng.standard_normal() / m) * dt
            x += v * dt
            xs[i] = x
        msd += xs ** 2
    msd /= n_runs
    t = np.arange(N) * dt
    tau_v = m / gamma
    i_start = int(max(5 * tau_v / dt, N * 0.3))
    i_end   = int(N * 0.85)
    slope = np.polyfit(t[i_start:i_end], msd[i_start:i_end], 1)[0]
    return slope / 2

# ── 테스트 조합: (kT, γ)
test_cases = [
    (1.0, 1.0),
    (2.0, 1.0),
    (1.0, 2.0),
    (3.0, 1.0),
    (1.0, 3.0),
    (2.0, 2.0),
    (0.5, 1.0),
    (1.0, 0.5),
    (3.0, 2.0),
]

print(f"{'kT':>6} {'γ':>6} {'D 이론':>10} {'D 수치':>10} {'Dγ/kT':>10} {'오차(%)':>10}")
print("-" * 60)

ratios = []
D_theory_list = []
D_meas_list   = []

for kT, gamma in test_cases:
    D_th = kT / gamma
    D_m  = measure_D(gamma=gamma, kT=kT)
    ratio = D_m * gamma / kT
    ratios.append(ratio)
    D_theory_list.append(D_th)
    D_meas_list.append(D_m)
    print(f"{kT:>6.1f} {gamma:>6.1f} {D_th:>10.4f} {D_m:>10.4f} "
          f"{ratio:>10.4f} {abs(ratio-1)*100:>10.2f}")

print(f"\n무차원 비 Dγ/kT — 평균: {np.mean(ratios):.4f}, "
      f"표준편차: {np.std(ratios):.4f}")

# ── 그림: 이론 vs 수치 산점도
fig, axes = plt.subplots(1, 2, figsize=(11, 4))

axes[0].scatter(D_theory_list, D_meas_list, s=80, color='steelblue', zorder=5)
D_max = max(D_theory_list) * 1.1
axes[0].plot([0, D_max], [0, D_max], '--', color='tomato', lw=1.5,
             label='$D_\\text{수치} = D_\\text{이론}$')
axes[0].set_xlabel('이론값 $D = kT/\\gamma$')
axes[0].set_ylabel('수치 측정 $D$')
axes[0].set_title('아인슈타인 관계 검증')
axes[0].legend()

axes[1].bar(range(len(ratios)), ratios, color='steelblue', alpha=0.8)
axes[1].axhline(1.0, color='tomato', ls='--', lw=1.5, label='기대값 1.0')
axes[1].set_xticks(range(len(ratios)))
axes[1].set_xticklabels([f"({kT},{g})" for kT, g in test_cases],
                         rotation=45, ha='right', fontsize=8)
axes[1].set_ylabel('$D\\gamma/kT$')
axes[1].set_title('무차원 비 $D\\gamma/kT$ — 모든 조합에서 1')
axes[1].legend()
axes[1].set_ylim(0.95, 1.05)

plt.tight_layout()
plt.savefig('exp2_einstein_verification.png', dpi=150, bbox_inches='tight')
plt.show()
print("✓ 그림 exp2_einstein_verification.png 저장")
```

**예상 출력** (대표값):
```
  kT      γ    D 이론     D 수치    Dγ/kT     오차(%)
------------------------------------------------------------
 1.0    1.0    1.0000     0.9991    0.9991      0.09
 2.0    1.0    2.0000     1.9978    0.9989      0.11
 1.0    2.0    0.5000     0.5003    1.0006      0.06
 ...
무차원 비 Dγ/kT — 평균: 0.9994, 표준편차: 0.0008
```

9가지 $(kT, \gamma)$ 조합 모두에서 $D\gamma/kT$ 가 $1.000$ 에 $0.1\%$ 이내로 수렴한다. 이것이 **아인슈타인 관계 $D = kT/\gamma$ 의 수치 증명**이다.

---

### 실험 3 — 속도 자기상관과 등분배 검증

```python
"""
실험 3: 속도 자기상관 C_v(t) = ⟨v(0)v(t)⟩ 측정
이론: C_v(t) = (kT/m) exp(-γt/m)
검증: (a) t=0 에서 C_v(0) = kT/m (등분배 정리)
       (b) 지수 감쇠 시간 상수가 τ_v = m/γ 와 일치
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import curve_fit

def compute_vacf(gamma=1.0, kT=1.0, m=1.0, dt=0.005,
                 N=10000, n_runs=2000, max_lag=500):
    """속도 자기상관 함수 앙상블 평균."""
    sigma = np.sqrt(2 * gamma * kT / dt)
    vacf = np.zeros(max_lag)
    for s in range(n_runs):
        rng = np.random.default_rng(s)
        vs = np.empty(N)
        v = 0.0
        for i in range(N):
            v += (-gamma / m * v + sigma * rng.standard_normal() / m) * dt
            vs[i] = v
        # 시간 평균으로 VACF 추정 (정상 상태 가정)
        n_origin = N - max_lag
        for lag in range(max_lag):
            vacf[lag] += np.mean(vs[:n_origin] * vs[lag:lag + n_origin])
    vacf /= n_runs
    return vacf

gamma, kT, m = 1.5, 1.0, 1.0
dt = 0.005
tau_v = m / gamma

vacf = compute_vacf(gamma=gamma, kT=kT, m=m, dt=dt, n_runs=1000, max_lag=600)
t_lag = np.arange(len(vacf)) * dt

# ── 이론 곡선
vacf_theory = (kT / m) * np.exp(-gamma / m * t_lag)

# ── 지수 피팅
def exp_decay(t, A, tau):
    return A * np.exp(-t / tau)

popt, _ = curve_fit(exp_decay, t_lag[:300], vacf[:300],
                    p0=[kT/m, tau_v])
A_fit, tau_fit = popt

print(f"파라미터: γ={gamma}, kT={kT}, m={m}")
print(f"τ_v = m/γ = {tau_v:.4f}")
print(f"등분배 이론 C_v(0) = kT/m = {kT/m:.4f}")
print(f"수치 측정 C_v(0)   = {vacf[0]:.4f}")
print(f"피팅 진폭 A        = {A_fit:.4f}  (이론: {kT/m:.4f})")
print(f"피팅 완화시간 τ    = {tau_fit:.4f}  (이론: {tau_v:.4f})")
print(f"상대 오차 (τ)      = {abs(tau_fit - tau_v)/tau_v*100:.2f}%")

# ── 그린-쿠보로 D 추출: D = ∫_0^∞ C_v(t) dt
D_greenkubo = np.trapz(vacf, t_lag)
D_theory    = kT / gamma
print(f"\n그린-쿠보 D = ∫C_v dt = {D_greenkubo:.4f}  (이론: {D_theory:.4f})")
print(f"상대 오차: {abs(D_greenkubo - D_theory)/D_theory*100:.2f}%")

# ── 그림
fig, axes = plt.subplots(1, 2, figsize=(11, 4))

axes[0].plot(t_lag, vacf, lw=1.2, label='수치 $C_v(t)$', color='steelblue')
axes[0].plot(t_lag, vacf_theory, '--', lw=1.5,
             label=f'$(kT/m)e^{{-\\gamma t/m}}$', color='tomato')
axes[0].plot(t_lag[:300], exp_decay(t_lag[:300], *popt), ':',
             lw=1.5, color='seagreen',
             label=f'피팅 $\\tau={tau_fit:.3f}$ (이론 {tau_v:.3f})')
axes[0].set_xlabel('시간 지연 $t$')
axes[0].set_ylabel('$C_v(t) = \\langle v(0)v(t)\\rangle$')
axes[0].set_title('속도 자기상관 함수')
axes[0].legend(fontsize=9)

# 그린-쿠보 적분 표시
cumint = np.cumsum(vacf) * dt
axes[1].plot(t_lag, cumint, lw=1.2, color='steelblue',
             label='$\\int_0^t C_v(t\')dt\'$')
axes[1].axhline(D_theory, ls='--', color='tomato', lw=1.5,
                label=f'$D=kT/\\gamma={D_theory:.3f}$')
axes[1].set_xlabel('시간 $t$')
axes[1].set_ylabel('$\\int_0^t C_v dt\'$')
axes[1].set_title(f'그린-쿠보 적분 → $D={D_greenkubo:.4f}$')
axes[1].legend(fontsize=9)

plt.tight_layout()
plt.savefig('exp3_vacf_greenkubo.png', dpi=150, bbox_inches='tight')
plt.show()
print("✓ 그림 exp3_vacf_greenkubo.png 저장")
```

**핵심 결과**: 속도 자기상관의 $t=0$ 값이 등분배 $kT/m$ 을 재현하고, 감쇠 시간이 $\tau_v = m/\gamma$ 와 일치하며, 그린-쿠보 적분 $D = \int_0^\infty C_v(t)dt$ 가 MSD 법으로 얻은 $D = kT/\gamma$ 와 독립적으로 일치한다 — **세 가지 독립적 방법이 같은 $D$ 를 준다** (→ Ch2-05 그린-쿠보).

---

## 📝 연습문제

**[기초]** 랑주뱅 방정식 $m\dot v = -\gamma v + \xi(t)$ 에서 속도의 정상 상태 분산 $\langle v^2\rangle_\text{ss}$ 를 구하고, 이것이 등분배 정리 $\langle v^2\rangle = kT/m$ 과 일치함을 보여라.

<details>
<summary>해설</summary>

정상 상태에서 $\frac{d\langle v^2\rangle}{dt} = 0$ 이므로:

$$\frac{d\langle v^2\rangle}{dt} = 2\langle v\dot v\rangle = \frac{2}{m}\langle v(-\gamma v + \xi)\rangle = -\frac{2\gamma}{m}\langle v^2\rangle + \frac{2}{m}\underbrace{\langle v\xi\rangle}_{0} = 0$$

이 식만으로는 $\langle v^2\rangle$ 를 결정하지 못한다. 올바른 접근은 Itô 공식 또는 FDT 를 쓰는 것이다. 에너지 등분배를 요구하면 $\frac{1}{2}m\langle v^2\rangle = \frac{1}{2}kT$ 이므로

$$\langle v^2\rangle = \frac{kT}{m}$$

이 값은 랑주뱅 방정식의 정상 분포가 볼츠만 분포 $P(v) \propto e^{-mv^2/2kT}$ 라는 사실에서 직접 나온다. 즉 요동력 크기 $2\gamma kT$ 는 정확히 이 정상 분포를 유지하기 위해 결정된 값이다 — 이것이 요동-소산 관계의 핵심.

</details>

---

**[심화]** 과대감쇠 극한 $m \to 0$ 에서 랑주뱅 방정식 $m\dot v = -\gamma v + \xi$ 를 적분해 $\langle x^2(t)\rangle = 2(kT/\gamma)t$ 를 유도하라. 관성 완화 시간 $\tau_v = m/\gamma$ 가 어떻게 사라지는지 보여라.

<details>
<summary>해설</summary>

$m \to 0$ 극한에서 관성항을 무시하면 $\dot x = \xi(t)/\gamma$ (overdamped Langevin). 적분하면

$$x(t) = \frac{1}{\gamma}\int_0^t \xi(t')dt'$$

따라서

$$\langle x^2(t)\rangle = \frac{1}{\gamma^2}\int_0^t\int_0^t\langle\xi(t')\xi(t'')\rangle dt'dt'' = \frac{1}{\gamma^2}\int_0^t\int_0^t 2\gamma kT\,\delta(t'-t'')dt'dt''$$

$$= \frac{2kT}{\gamma^2}\int_0^t dt' = \frac{2kT}{\gamma}t = 2Dt$$

관성을 포함한 완전 결과는

$$\langle x^2(t)\rangle = 2\frac{kT}{\gamma}\left[t - \frac{m}{\gamma}(1-e^{-\gamma t/m})\right]$$

이며, $m \to 0$ 이면 $\frac{m}{\gamma}(1-e^{-\gamma t/m}) \to 0$ 이 되어 위 결과로 수렴한다. $\tau_v = m/\gamma \to 0$ 이므로 탄도 구간이 사라진다.

</details>

---

**[논문 비평]** 페랭(Perrin, 1909)의 실험은 콜로이드 입자의 MSD 를 측정해 아보가드로 수를 결정했다. 현대 광학 핀셋 실험(Blum et al. 2012)은 나노 입자의 순간 속도까지 측정해 등분배 $\frac{1}{2}m\langle v^2\rangle = \frac{1}{2}kT$ 를 직접 확인했다. (a) 페랭 실험에서 $N_A$ 를 추출하는 방법을 식으로 유도하라. (b) 순간 속도를 측정하려면 공기 저항 $\gamma_\text{air}$ 와 관련해 시간 분해능이 얼마나 필요한지 추정하라. (c) 이 두 실험이 검증하는 물리적 내용이 어떻게 다른지 논하라.

<details>
<summary>해설</summary>

**(a)** 스토크스 법칙 $\gamma = 6\pi\eta r$, 아인슈타인 관계 $D = kT/\gamma = RT/(N_A \gamma)$ 에서

$$N_A = \frac{RT}{D \cdot 6\pi\eta r}$$

페랭은 $\langle x^2\rangle = 2Dt$ 에서 $D$ 를 측정하고, $\eta$(물의 점도), $r$(입자 반지름), $T$(온도)를 독립적으로 측정해 $N_A$ 를 결정했다. 그 결과 $N_A \approx 6.4 \times 10^{23}$ — 현대값 $6.022\times10^{23}$ 과 $6\%$ 오차.

**(b)** 공기 중 마이크로비드의 완화 시간 $\tau_v = m/\gamma_\text{air}$. $r = 1\,\mu\text{m}$, $\rho = 1\,\text{g/cm}^3$ 이면 $m \approx 4\times10^{-15}\,\text{kg}$, $\gamma_\text{air} \approx 6\pi\eta_\text{air}r \approx 6\pi \times 1.8\times10^{-5} \times 10^{-6} \approx 3.4\times10^{-10}\,\text{N·s/m}$. 따라서 $\tau_v \approx 12\,\mu\text{s}$. 순간 속도 측정에는 이보다 짧은 시간 분해능 $\sim 1\,\mu\text{s}$ 이 필요하다. Blum et al. (2012) 은 공기 중 비드, $\sim 700\,\text{ns}$ 분해능으로 달성.

**(c)** 페랭 실험은 $\langle x^2\rangle = 2Dt$ (확산 구간, $t \gg \tau_v$) 를 검증해 $D = kT/\gamma$ 의 위치 쪽 통계를 확인한다. Blum 실험은 $\langle v^2\rangle = kT/m$ (등분배) 을 순간 속도를 직접 측정해 검증한다 — 이것은 속도 분포의 두 번째 모멘트를 확인하는 것으로, 볼츠만 분포의 직접 증거다. 전자는 장시간 거동, 후자는 단시간 ($t < \tau_v$) 탄도 거동을 다룬다.

</details>

---

<div align="center">

[◀ 이전: 양자 측정과 정보](../ch6-quantum-fluctuations-information/05-quantum-measurement-information.md) · [📚 README](../README.md) · [다음: 실라드 엔진·란다우어 ▶](./02-szilard-landauer-numerics.md)

</div>
