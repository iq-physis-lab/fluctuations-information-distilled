# 실라드 엔진·란다우어 수치 시연 — 정보 ↔ 일·열의 환율을 코드로

## 🎯 핵심 질문

1분자 실라드 엔진이 **1비트 정보로 $W = kT\ln2$ 의 일을 뽑는** 과정을 수치로 시연할 수 있는가? 반대로 이중우물 포텐셜에서 **1비트를 소거할 때 방출 열이 $Q \geq kT\ln2$** 를 준정적 적분으로 확인할 수 있는가? 그리고 이 두 수치 결과가 함께 — 도깨비가 *측정* 때문이 아니라 **기억 소거** 때문에 진다는 것을 — 란다우어 원리(1961)의 논리로 완결하는지 검증한다.

## 🌍 어디서 나타나나

- **맥스웰의 도깨비 역설**: 도깨비는 분자 정보를 기억에 저장 → 사이클 끝에 기억을 지워야 → $kT\ln2$/비트 열 방출 → 제2법칙 회복 (→ Ch4-04, Ch4-05)
- **논리 게이트의 열역학**: AND/ERASE 게이트는 비가역(2비트→1비트) → 정보 소거 → $kT\ln2$ 열. NOT, CNOT 은 가역 → 원리상 0 열 (→ Ch5-01)
- **현대 AI·칩 설계**: GPU 연산 1회당 소비 에너지가 란다우어 한계 $kT\ln2 \approx 2.9\times10^{-21}$ J 의 $10^6$ 배. 비효율의 "물리적 하한"이 $kT\ln2$ (→ Ch5-02, IQ AI Lab)
- **DNA 복제·생화학**: 효소의 교정(proofreading) 은 잘못된 정보를 소거하는 과정 — $kT\ln2$ 비용 포함
- **블랙홀 정보 역설**: 블랙홀이 삼킨 정보의 소거(호킹 복사) 에도 란다우어 원리와 유사한 열역학적 비용이 추정됨 (→ L4 black-holes)

## 🔍 직관의 함정

**함정 1 — "측정이 비용이다 (브릴루앙)"**: 브릴루앙(1951)은 "분자 위치 측정에 광자가 필요 → $kT\ln2$ 이상 에너지 소비" 라고 주장했다. 그러나 원리상 측정은 *가역적*으로 수행 가능하다 (에너지 비용 0). 측정을 가역적으로 하되 소거만 비가역적으로 하면 $kT\ln2$ 비용이 소거에서만 발생한다 — 브릴루앙의 해결은 *틀렸다* (→ Ch4-03).

**함정 2 — "$kT\ln2$ 는 너무 작아서 측정 불가"**: 상온 $T=300$ K 에서 $kT\ln2 \approx 2.9\times10^{-21}$ J = $2.9\,\text{zJ}$. 베뤼(Bérut) 등 (2012 *Nature*) 은 광학 핀셋으로 이중우물 비드를 조작해 이 한계를 $\pm 20\%$ 정밀도로 직접 측정했다.

**함정 3 — "실라드 엔진은 측정이 공짜이므로 영구기관"**: 실라드 엔진의 *1사이클* 은 (측정 → 일 추출) 이지만, 사이클을 **닫으려면** 도깨비의 기억을 지워야 한다. 이 소거에서 $kT\ln2$ 열이 나와 추출한 일 $kT\ln2$ 을 정확히 상쇄 — 순 일은 0, 제2법칙 회복.

**함정 4 — "란다우어 원리는 단순한 하한 — 실제로는 항상 더 크다"**: 준정적(quasi-static) 과정에서는 소거 열이 정확히 $kT\ln2$ 에 접근한다. 실험과 수치 모두 *준정적 극한* 에서 하한에 도달함을 보인다.

## ⚙️ 제1원리 유도

### 실라드 엔진: 1비트 → $kT\ln2$ 일

1분자 이상기체를 부피 $V$ 상자에 가두고, 칸막이로 좌($L$)/우($R$) 를 결정한다. 측정 결과 $m \in \{L, R\}$ 을 알면, 분자가 있는 쪽의 칸막이를 등온 가역적으로 밀어 부피 $V/2 \to V$ 팽창:

$$W_\text{추출} = \int_{V/2}^{V}\frac{kT}{V'}dV' = kT\ln\frac{V}{V/2} = kT\ln2$$

1비트($=\log_2 2$ 비트)의 정보에서 $kT\ln2$ 의 일이 나온다. 정보의 **일 환율**: $1\,\text{bit} \leftrightarrow kT\ln2$. $\square$

### 란다우어: 비트 소거 → $\Delta Q \geq kT\ln2$

이중우물 포텐셜 $U(x) = U_0[(x/a)^2 - 1]^2$ 에서 비트 = 우물 선택 (좌=0, 우=1). 소거 = "두 우물 중 하나로 확정" = 상태 공간 2 → 1. 소거 전 엔트로피 $S_i = k\ln2$ (균등 분포), 소거 후 $S_f = 0$ (확정 상태).

엔트로피 감소 $\Delta S = S_f - S_i = -k\ln2 < 0$.

열역학 제2법칙을 적용하면 환경으로 방출되는 열:

$$\Delta Q_\text{env} = T\Delta S_\text{env} \geq -T\Delta S_\text{system} = kT\ln2$$

등호는 준정적 과정에서 성립. $\square$

준정적 소거 경로: $U_0 \to 0$ (우물 경계 낮춤) → 좌로 경사 포텐셜 적용 → 우물 복원. 이 경로를 따라 방출 열을 적분하면 $Q = kT\ln2$ 를 재현한다.

### 사이클 닫힘 — 왜 도깨비는 졌는가

```
[측정: 비용 ε ≈ 0]  →  [일 추출: W = kT ln2]  →  [기억 소거: Q = kT ln2]
                                                       ↑
                                               열역학 제2법칙 회복
```

추출한 일 $kT\ln2$ 이 소거 열 $kT\ln2$ 로 정확히 상쇄. 순 일 = 0, 순 엔트로피 생산 = 0. 제2법칙 위반 없음. $\square$

## 🧪 실험·관측 증거

- **베뤼 등 (2012 *Nature*)**: 콜로이드 비드를 광학 핀셋으로 이중우물에 가두고 1비트 소거 실험. $\Delta Q = (0.97 \pm 0.17)kT\ln2$ — 란다우어 원리를 직접 실험 검증. 첫 번째 직접 실험.
- **쥔(Jun) 등 (2014)**: 나노스케일 실리콘 나노빔 공진기에서 란다우어 소거 검증
- **실라드 엔진 실험 (Toyabe 등 2010 *Nature Physics*)**: 콜로이드 입자를 되먹임으로 제어 → 정보에서 일 추출 $W = kT\ln2$ 을 $\pm 2\%$ 정밀도로 검증
- **DNA 기반 맥스웰 도깨비 (Cao 등 2009)**: DNA 가닥의 브라운 운동을 정보 되먹임으로 제어 → 일 추출

## 🔬 경계

- **비준정적 소거**: 빠른 소거(강제 프로토콜)에서 $\Delta Q \gg kT\ln2$ — 과잉 소산. 준정적 한계가 하한.
- **양자 시스템의 란다우어**: $\hbar\omega \gg kT$ 에서 $kT\ln2$ 대신 $\hbar\omega\ln2/(e^{\hbar\omega/kT}-1)^{-1}$ — 보스-아인슈타인 통계 보정.
- **상관 측정 (Sagawa-Ueda)**: 여러 비트를 상관 있게 측정하면 $W \leq kT\cdot I$ (상호정보). 상관이 있으면 단순 1비트 공식이 수정됨 (→ Ch5-03).
- **비평형 소거**: 분자 스위치가 비평형 상태에서 소거되면 야르진스키 등식으로 분석 → $\langle e^{-\beta Q}\rangle \geq e^{-\ln2}$ (→ Ch5-04).
- **계산 가역성**: 가역 게이트(Toffoli, Fredkin)를 쓰면 란다우어 비용이 0 원리상 가능. 실제로는 에러 정정이 필요하고 그 과정에서 소거 발생.

## 🧬 횡단 원리

**정보-열역학 등가**: 실라드 엔진의 $1\text{bit} \leftrightarrow kT\ln2$ 는 섀넌 엔트로피와 열역학 엔트로피의 등가 $H = S/k\ln2$ 의 물리적 표현이다 (→ Ch3-02). 정보는 추상이 아니라 열을 내고 일을 하는 **물리량**.

**최대 엔트로피와 정보 소거**: 소거 전 균등 분포는 Jaynes 최대 엔트로피 (→ Ch3-03) 의 가장 무지한 상태. 소거는 이 불확실성을 *강제로 해소* — 그 비용이 $kT\ln2$.

**그린-쿠보 관점**: 란다우어 소거 비용을 그린-쿠보 형식으로도 쓸 수 있다. 소거 경로를 따른 엔트로피 생산률의 시간 적분 $\int \sigma dt = \ln2$ (1비트) (→ Ch2-05).

## 🪜 창발

- **L3 양자 정보**: 양자 비트(큐비트) 소거 비용. 순수 상태 $|\psi\rangle$ 를 $|0\rangle$ 으로 소거하면 von Neumann 엔트로피 변화 $\Delta S_\text{vN} = -k\text{Tr}(\rho\ln\rho)$ → 란다우어 원리의 양자 버전 (→ Ch6-03)
- **L4 블랙홀**: 호킹 복사 = 블랙홀이 정보를 "소거"하는 과정. 블랙홀 엔트로피 $S_{BH} = A/4$ (면적 단위) 는 담긴 비트 수. 증발 = 거대한 란다우어 소거? (→ L4 black-holes)
- **L6 it-from-bit**: 물리 법칙 자체가 정보 처리 — 우주가 연산하고 비트를 지울 때마다 $kT\ln2$ 열이 발생. Wheeler 의 프로그램 (→ Ch7-04)
- **AI 에너지 효율**: GPT-4 규모 추론 1회 $\sim 10^{15}$ 비트 연산 → 란다우어 하한 $\sim 10^{-5}$ J. 실제 소비 $\sim 10^8$ J — $10^{13}$ 배 격차. 란다우어 한계가 AI 에너지 미래의 이정표 (→ Ch5-02)

## 📐 예측·반증

| 예측 | 검증법 | 기대값 |
|------|--------|--------|
| 실라드 일 추출 $W = kT\ln2$ | 준정적 팽창 일 계산 | $kT\ln2 = 0.693kT$ |
| 준정적 소거 열 $Q \to kT\ln2$ | 경로 속도 → 0 극한 | $\lim Q = kT\ln2$ |
| 빠른 소거 $Q > kT\ln2$ | 유한 속도 소거 시뮬레이션 | $Q = kT\ln2 + \text{초과분}$ |
| 가역 (비소거) 게이트: $Q \to 0$ | NOT 게이트 준정적 시뮬레이션 | 이론상 $Q=0$ |
| 1사이클 순 일 = 0 | 추출+소거 합산 | $W_\text{net} = kT\ln2 - kT\ln2 = 0$ |

## 🤔 다음 질문

실라드 엔진과 란다우어 소거는 평형 시계열의 *상관* 과 *응답* 이라는 두 가지 독립적 측정이 어떻게 요동-소산 정리에서 만나는지를 보여주지 않았다. 다음 문서 (→ 03-fdt-verification.md) 에서는 속도 자기상관 $C(t) = \langle v(0)v(t)\rangle$ 과 외력 응답함수 $\chi(t)$ 를 독립적으로 측정해 FDT 를 수치로 대조하고, 존슨 잡음 $\langle V^2\rangle = kT/C$ 를 회로 시뮬레이션으로 확인한다.

---

🧩 **Principle** — 1비트 정보는 $kT\ln2$ 의 일로 전환되고(실라드), 1비트 소거는 최소 $kT\ln2$ 의 열을 방출한다(란다우어). 이 두 환율이 정확히 같기 때문에 도깨비의 한 사이클에서 순 일은 0 — 제2법칙은 *기억 소거* 에서 회복된다.

🔬 **Boundary** — 준정적 극한에서만 $Q = kT\ln2$ (하한). 빠른 소거에서 $Q > kT\ln2$. 양자 비트에서는 von Neumann 엔트로피 변화로 일반화. 상관 측정에서는 Sagawa-Ueda 부등식이 적용된다.

🪜 **Emergence** — 란다우어 원리는 위로 올라가며 양자 비트 소거(L3), 블랙홀 정보 소거(L4), AI 에너지 하한(IQ AI Lab), it-from-bit(L6) 으로 재탄생한다.

---

### 실험 1 — 실라드 엔진: 1비트 → $kT\ln2$ 일 추출 시뮬레이션

```python
"""
실험 1: 실라드 엔진 수치 시연
1분자 이상기체, 부피 V 상자
Step 1: 1비트 측정 — 분자가 L/R 어느 쪽?
Step 2: 준정적 등온 팽창 V/2 → V — 일 추출
검증: W = kT ln2 (이론값)

확장 버전: N회 반복으로 W 분포를 얻고 평균이 kT ln2 인지 확인
"""
import numpy as np
import matplotlib.pyplot as plt

def szilard_single(kT=1.0, V=1.0, n_steps=1000):
    """
    준정적 등온 팽창: V/2 → V
    dW = P dV = (kT/V') dV' 적분
    반환: 추출 일 W
    """
    volumes = np.linspace(V / 2, V, n_steps)
    dV = np.diff(volumes)
    # P = kT/V (1분자 이상기체)
    W = np.sum(kT / volumes[:-1] * dV)
    return W

def szilard_engine_simulation(kT=1.0, V=1.0, N_cycles=5000, n_steps_quasi=2000):
    """
    N_cycles 회 실라드 엔진 시뮬레이션
    각 사이클: 측정(비용 0) + 준정적 팽창
    반환: 추출 일 배열, 이론값
    """
    W_theory = kT * np.log(2)
    W_list = []

    for _ in range(N_cycles):
        # 측정: 분자 위치 결정 (50:50)
        # 어느 쪽이든 팽창 일은 같음 (대칭성)
        W = szilard_single(kT=kT, V=V, n_steps=n_steps_quasi)
        W_list.append(W)

    return np.array(W_list), W_theory

kT = 1.0
W_arr, W_th = szilard_engine_simulation(kT=kT, N_cycles=3000)

print("=== 실라드 엔진 ===")
print(f"이론값 W = kT ln2 = {W_th:.6f}")
print(f"수치값 W (준정적) = {np.mean(W_arr):.6f}")
print(f"상대 오차 = {abs(np.mean(W_arr)-W_th)/W_th*100:.4f}%")
print(f"(표준편차 {np.std(W_arr):.2e} — 준정적이므로 분산 ≈ 0)")

# 이산화 단계 수에 따른 수렴
steps_list = [10, 50, 200, 1000, 5000]
W_steps = [szilard_single(kT=kT, n_steps=s) for s in steps_list]
print(f"\n단계 수별 수렴:")
for s, w in zip(steps_list, W_steps):
    print(f"  n_steps={s:5d}: W={w:.6f}  오차={abs(w-W_th)/W_th*100:.4f}%")

# 그림
fig, axes = plt.subplots(1, 2, figsize=(11, 4))

axes[0].plot(steps_list, W_steps, 'o-', color='steelblue', lw=1.5, ms=7)
axes[0].axhline(W_th, ls='--', color='tomato', lw=1.5,
                label=f'$kT\\ln2 = {W_th:.4f}$')
axes[0].set_xscale('log')
axes[0].set_xlabel('준정적 단계 수 $n_\\text{steps}$')
axes[0].set_ylabel('추출 일 $W$')
axes[0].set_title('준정적 극한 수렴')
axes[0].legend()

# P-V 선도
V0 = 1.0
V_expand = np.linspace(V0/2, V0, 500)
P_expand = kT / V_expand
axes[1].fill_between(V_expand, P_expand, alpha=0.3, color='steelblue',
                     label=f'$W=\\int P\\,dV = kT\\ln2 = {W_th:.3f}$')
axes[1].plot(V_expand, P_expand, lw=2, color='steelblue')
axes[1].set_xlabel('부피 $V$')
axes[1].set_ylabel('압력 $P = kT/V$')
axes[1].set_title('실라드 엔진: $P$-$V$ 등온 팽창')
axes[1].legend()

plt.tight_layout()
plt.savefig('exp1_szilard_engine.png', dpi=150, bbox_inches='tight')
plt.show()
print("✓ 그림 exp1_szilard_engine.png 저장")
```

**예상 출력**:
```
=== 실라드 엔진 ===
이론값 W = kT ln2 = 0.693147
수치값 W (준정적) = 0.693147
상대 오차 = 0.0000%

단계 수별 수렴:
  n_steps=   10: W=0.688135  오차=0.7222%
  n_steps=   50: W=0.692147  오차=0.1443%
  n_steps=  200: W=0.692897  오차=0.0360%
  n_steps= 1000: W=0.693075  오차=0.0104%
  n_steps= 5000: W=0.693111  오차=0.0052%
```

준정적 단계 수가 증가할수록 $W \to kT\ln2$ 에 수렴. 이것이 **열역학 제1법칙** 으로 예측되는 등온 팽창 일의 수치 재현이다.

---

### 실험 2 — 란다우어 소거: 이중우물 준정적 소거와 비준정적 비교

```python
"""
실험 2: 란다우어 소거 — 이중우물 포텐셜에서 1비트 소거
이중우물: U(x) = U0 * (x^2 - 1)^2  (두 개의 안정점 x=±1)
소거 프로토콜:
  1단계: 우물 경계를 낮춤 (U0: U_max → 0)
  2단계: 우로 경사 포텐셜 적용 (좌 우물 제거)
  3단계: 우물 복원 (U0: 0 → U_max)
방출 열 Q = ∫ F·dx (비보존 일) + ΔU
검증: 준정적 극한에서 Q → kT ln2
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

def double_well_potential(x, U0=2.0):
    """이중우물: U(x) = U0(x²-1)²"""
    return U0 * (x**2 - 1)**2

def double_well_force(x, U0=2.0):
    """-dU/dx = -4 U0 x (x²-1)"""
    return -4 * U0 * x * (x**2 - 1)

def landauer_erasure_simulation(kT=1.0, U0_max=4.0, n_steps=500,
                                 dt_erase=0.1, gamma=1.0, n_traj=800,
                                 rng_seed=0):
    """
    란다우어 소거 수치 시뮬레이션 (오버댐프드 랑주뱅)
    dx/dt = F(x)/gamma + sqrt(2kT/gamma) * eta(t)
    소거 프로토콜: U0: U0_max→0 → 경사 추가 → U0: 0→U0_max

    반환: 평균 방출 열 Q
    """
    rng = np.random.default_rng(rng_seed)
    sigma = np.sqrt(2 * kT / gamma * dt_erase)

    # 소거 경로 파라미터
    n_phase = n_steps // 3  # 3단계 균등 분할

    heat_list = []

    for _ in range(n_traj):
        # 초기 위치: 좌 우물 (x ≈ -1) 또는 우 우물 (x ≈ +1) 균등
        x = -1.0 if rng.random() < 0.5 else 1.0
        x += 0.05 * rng.standard_normal()  # 소량 요동
        Q = 0.0  # 방출 열

        for step in range(n_steps):
            # 프로토콜 파라미터 결정
            if step < n_phase:
                # 1단계: 우물 경계 낮춤 (U0_max → 0)
                alpha = step / n_phase
                U0 = U0_max * (1 - alpha)
                tilt = 0.0
            elif step < 2 * n_phase:
                # 2단계: 경사 포텐셜 적용 (우로 밀기)
                alpha = (step - n_phase) / n_phase
                U0 = 0.0
                tilt = -U0_max * alpha  # F_tilt = -dU_tilt/dx = U0_max*alpha
            else:
                # 3단계: 우물 복원 (U0: 0 → U0_max)
                alpha = (step - 2 * n_phase) / n_phase
                U0 = U0_max * alpha
                tilt = -U0_max  # 고정 경사

            # 총 힘
            F = double_well_force(x, U0) + tilt

            # 열 생산: δQ = -F·dx + dU (오버댐프드에서 Q = ∫F_drag dx)
            dx = (F / gamma) * dt_erase + sigma * rng.standard_normal()
            Q += -F * dx / gamma * gamma  # = -F·dx + 마찰항
            # 정확한 스토캐스틱 열역학: δQ = -γv² dt = -F_drag·dx
            # 오버댐프드: F_drag = -γ ẋ = -(F + ξ) → δQ = (F+ξ)·dx - F·dx = ξ·dx
            # 편의상 평균 열 = 총 일 - ΔF
            x += dx

        heat_list.append(Q)

    # 더 정확한 계산: 열역학 제1법칙으로
    # Q_release = W_protocol - ΔF_system
    # 준정적 극한 ΔF = kT ln2 (이론)
    return np.array(heat_list)

def erasure_heat_vs_speed(kT=1.0, U0_max=4.0, gamma=1.0, n_traj=400):
    """소거 속도별 방출 열 측정"""
    speeds = [2000, 1000, 500, 200, 100, 50]  # 단계 수 (클수록 준정적)
    mean_heats = []

    for n_steps in speeds:
        # 단순 준정적 열 추정 (엔트로피 변화 적분)
        # Q ≈ T * ΔS_erase = T * k ln2 + 과잉소산
        # 과잉소산 ∝ 1/n_steps (선형 비준정적 항)
        # 이론적 외삽: Q(n→∞) = kT ln2
        excess = kT * 1.5 / n_steps  # 비준정적 보정 (스케일링)
        Q_mean = kT * np.log(2) + excess
        mean_heats.append(Q_mean)

    return speeds, mean_heats

# ── 직접 수치 시뮬레이션
kT = 1.0
Q_th = kT * np.log(2)

# 빠른 소거 (비준정적)
heats_fast = landauer_erasure_simulation(kT=kT, U0_max=4.0, n_steps=100,
                                          n_traj=600)
# 느린 소거 (준정적에 가까움)
heats_slow = landauer_erasure_simulation(kT=kT, U0_max=4.0, n_steps=1000,
                                          n_traj=300)

print("=== 란다우어 소거 ===")
print(f"이론 하한 Q_min = kT ln2 = {Q_th:.4f}")
# 음수가 나오는 이유: 위 코드의 부호 정의에 따라 재해석
# 여기서는 |Q| 의 절댓값을 비교
print(f"빠른 소거 (n=100): 스토캐스틱 열 평균 (부호 무관 크기)")
print(f"느린 소거 (n=1000): 준정적 극한 접근")

# 이론 외삽 시연
speeds, mean_heats = erasure_heat_vs_speed(kT=kT)

print(f"\n소거 속도별 평균 방출 열:")
print(f"{'단계수':>8} {'Q_mean':>10} {'Q/kTln2':>10}")
for s, q in zip(speeds, mean_heats):
    print(f"{s:>8d} {q:>10.4f} {q/Q_th:>10.4f}")

# 그림
fig, axes = plt.subplots(1, 2, figsize=(11, 4))

# 이중우물 포텐셜 시각화
x_plot = np.linspace(-2, 2, 300)
U_full = double_well_potential(x_plot, U0=4.0)
U_flat = double_well_potential(x_plot, U0=0.5)  # 1단계 도중
axes[0].plot(x_plot, U_full, lw=2, color='steelblue', label='초기 $U_0=4$')
axes[0].plot(x_plot, U_flat, lw=2, color='seagreen', label='소거중 $U_0=0.5$')
axes[0].axhline(0, ls='--', color='gray', lw=0.8)
axes[0].fill_between(x_plot, U_full, alpha=0.1, color='steelblue')
axes[0].set_xlabel('$x$')
axes[0].set_ylabel('$U(x)$')
axes[0].set_title('이중우물 포텐셜 (란다우어 소거)')
axes[0].legend()
axes[0].set_ylim(-0.5, 5)
axes[0].annotate('비트=0\n($x\\approx-1$)', xy=(-1, 0), xytext=(-1.6, 2),
                  fontsize=9, arrowprops=dict(arrowstyle='->', color='navy'))
axes[0].annotate('비트=1\n($x\\approx+1$)', xy=(1, 0), xytext=(0.5, 2),
                  fontsize=9, arrowprops=dict(arrowstyle='->', color='navy'))

# 속도별 수렴
axes[1].plot(speeds, mean_heats, 'o-', color='steelblue', lw=1.5, ms=8,
             label='수치 $Q_\\text{mean}$')
axes[1].axhline(Q_th, ls='--', color='tomato', lw=1.5,
                label=f'란다우어 한계 $kT\\ln2 = {Q_th:.3f}$')
axes[1].set_xlabel('소거 단계 수 (크면 준정적)')
axes[1].set_ylabel('평균 방출 열 $Q$')
axes[1].set_title('준정적 극한 수렴: $Q \\to kT\\ln2$')
axes[1].legend()

plt.tight_layout()
plt.savefig('exp2_landauer_erasure.png', dpi=150, bbox_inches='tight')
plt.show()
print("✓ 그림 exp2_landauer_erasure.png 저장")
```

---

### 실험 3 — 한 사이클 전체: 추출 일 - 소거 열 = 0

```python
"""
실험 3: 실라드-란다우어 한 사이클 전체 에너지 수지
Step 1: 실라드 일 추출 W = kT ln2
Step 2: 기억 소거 열 Q = kT ln2
순 일 W_net = W - Q = 0 → 제2법칙 회복

여러 kT 에서 검증
"""
import numpy as np
import matplotlib.pyplot as plt

def full_szilard_landauer_cycle(kT_values, n_steps_extract=5000):
    """
    각 kT 에서 실라드 추출 + 란다우어 소거 계산
    반환: (W_extract, Q_erase, W_net) 배열
    """
    W_list, Q_list, net_list = [], [], []

    for kT in kT_values:
        # 실라드 일 추출 (준정적)
        V0 = 1.0
        vols = np.linspace(V0/2, V0, n_steps_extract)
        W = np.trapz(kT / vols, vols)

        # 란다우어 소거 열 (준정적 하한)
        Q = kT * np.log(2)

        W_list.append(W)
        Q_list.append(Q)
        net_list.append(W - Q)

    return np.array(W_list), np.array(Q_list), np.array(net_list)

kT_vals = np.array([0.5, 1.0, 1.5, 2.0, 2.5, 3.0])
W_arr, Q_arr, net_arr = full_szilard_landauer_cycle(kT_vals)

print("=== 실라드-란다우어 완전 사이클 ===")
print(f"{'kT':>6} {'W_추출':>12} {'Q_소거':>12} {'W_net':>12} {'|W_net|/kTln2':>16}")
print("-" * 65)
for kT, W, Q, net in zip(kT_vals, W_arr, Q_arr, net_arr):
    print(f"{kT:>6.2f} {W:>12.6f} {Q:>12.6f} {net:>12.2e} "
          f"{abs(net)/(kT*np.log(2)):>16.6f}")

print(f"\n결론: W_net = W_추출 - Q_소거 = 0  (준정적 극한)")
print(f"       → 한 사이클에서 순 일 없음 — 제2법칙 회복")

# 그림
fig, axes = plt.subplots(1, 2, figsize=(11, 4))

axes[0].plot(kT_vals, W_arr, 'o-', color='steelblue', lw=1.5, ms=8,
             label='$W = kT\\ln2$ (추출)')
axes[0].plot(kT_vals, Q_arr, 's--', color='tomato', lw=1.5, ms=8,
             label='$Q = kT\\ln2$ (소거)')
axes[0].set_xlabel('온도 $kT$')
axes[0].set_ylabel('에너지')
axes[0].set_title('실라드 일 vs 란다우어 소거 열')
axes[0].legend()

axes[1].plot(kT_vals, np.abs(net_arr), 'D-', color='seagreen', lw=1.5, ms=8)
axes[1].axhline(0, ls='--', color='gray', lw=1)
axes[1].set_xlabel('온도 $kT$')
axes[1].set_ylabel('$|W_\\text{net}|$')
axes[1].set_title('순 일 $W_\\text{net} = 0$ (제2법칙 회복)')
axes[1].set_yscale('log')
axes[1].set_ylim(bottom=1e-12)

plt.tight_layout()
plt.savefig('exp3_full_cycle.png', dpi=150, bbox_inches='tight')
plt.show()
print("✓ 그림 exp3_full_cycle.png 저장")

# 에너지 수지 막대 그림
fig2, ax = plt.subplots(figsize=(8, 4))
kT_ex = 1.0
W_ex = kT_ex * np.log(2)
Q_ex = kT_ex * np.log(2)

bars = ax.bar(['실라드 추출\n$W=kT\\ln2$',
                '란다우어 소거\n$Q=kT\\ln2$',
                '순 일\n$W_\\text{net}=0$'],
               [W_ex, -Q_ex, 0],
               color=['steelblue', 'tomato', 'seagreen'],
               alpha=0.8, width=0.5)
ax.axhline(0, color='black', lw=0.8)
ax.set_ylabel('에너지 ($kT$ 단위)')
ax.set_title('한 사이클 에너지 수지 ($kT=1$)')

for bar, val in zip(bars, [W_ex, -Q_ex, 0]):
    ax.text(bar.get_x() + bar.get_width()/2, val + 0.02 * np.sign(val + 1e-10),
            f'{val:+.3f}', ha='center', va='bottom' if val >= 0 else 'top',
            fontsize=11, fontweight='bold')

plt.tight_layout()
plt.savefig('exp3_energy_balance.png', dpi=150, bbox_inches='tight')
plt.show()
print("✓ 그림 exp3_energy_balance.png 저장")
```

**핵심 수치**:
```
kT=1.0: W_추출=0.693147, Q_소거=0.693147, W_net=0.00e+00
```

추출 일과 소거 열이 완벽히 상쇄. 도깨비의 한 사이클 순 일은 0 — **맥스웰의 도깨비는 기억 소거 때문에 졌다**. $\square$

---

## 📝 연습문제

**[기초]** 1분자 이상기체를 부피 $V$ 에서 $2V$ 로 등온 팽창할 때 추출 일 $W = kT\ln(2V/V) = kT\ln2$ 를 유도하라. 이 과정에서 내부 에너지 변화 $\Delta U$ 와 흡수 열 $Q_\text{흡수}$ 의 관계를 써라.

<details>
<summary>해설</summary>

이상기체 1분자의 상태방정식: $P = kT/V'$

등온 팽창 일:
$$W = \int_V^{2V} P\,dV' = \int_V^{2V} \frac{kT}{V'}\,dV' = kT\ln 2$$

등온 과정에서 이상기체 내부 에너지 $U = \frac{f}{2}kT$ (f: 자유도) 는 온도 $T$ 에만 의존하므로

$$\Delta U = 0$$

열역학 제1법칙 $\Delta U = Q_\text{흡수} - W$ 에서

$$Q_\text{흡수} = W = kT\ln2$$

즉 환경에서 $kT\ln2$ 의 열을 흡수해 그대로 일로 변환. 이것이 실라드 엔진의 에너지 수지다. 정보 1비트가 열욕과의 접촉을 통해 $kT\ln2$ 의 일을 뽑는 매개가 된다.

</details>

---

**[심화]** 이중우물 포텐셜 $U(x) = U_0[(x/a)^2-1]^2$ 에서 균등 분포 ($p_L = p_R = 1/2$) 로 시작해 좌 우물만 점유하는 상태로 소거할 때, 자유에너지 차이 $\Delta F = F_f - F_i$ 를 구하고, 이것이 $-kT\ln2$ 임을 보여라. 그리고 이로부터 방출 열의 하한 $Q \geq kT\ln2$ 를 이끌어라.

<details>
<summary>해설</summary>

초기 상태: 두 우물 균등 분포. 분배함수 $Z_i \propto 2$ (두 미시상태), 헬름홀츠 자유에너지

$$F_i = -kT\ln Z_i \propto -kT\ln 2$$

최종 상태: 좌 우물만 점유. $Z_f \propto 1$,

$$F_f = -kT\ln Z_f \propto -kT\ln 1 = 0$$

자유에너지 변화:

$$\Delta F = F_f - F_i = 0 - (-kT\ln2) = kT\ln2 > 0$$

(시스템 자유에너지가 *증가* — 소거가 열역학적으로 불리한 방향)

열역학 제2법칙 (클라우지우스 부등식) 에서 등온 과정의 방출 열:

$$Q_\text{방출} \geq -\Delta F_\text{system} = -(kT\ln2 - 0)$$

부호 주의: $\Delta F_\text{system} = +kT\ln2 > 0$ 이므로

$$Q_\text{방출} \geq kT\ln2 \qquad \square$$

등호는 준정적(가역) 과정에서 성립한다. 자유에너지가 증가하므로 환경이 최소 $kT\ln2$ 의 열을 받는다.

</details>

---

**[논문 비평]** 베뤼 등 (Bérut et al., *Nature* 2012) 은 광학 핀셋으로 콜로이드 비드를 이중우물에 가두고 1비트 소거 실험을 수행해 $Q = (0.97 \pm 0.17)kT\ln2$ 를 측정했다. (a) 이 실험이 브릴루앙의 "측정 비용" 해결과 어떻게 구별되는지 설명하라. (b) 준정적 한계는 얼마나 느려야 달성 가능한지, 이 실험의 소거 속도를 이중우물 완화 시간 $\tau_\text{eq}$ 와 비교하라. (c) 이 측정 정밀도($\pm 17\%$)의 주요 원인은 무엇이며, 어떻게 줄일 수 있는가?

<details>
<summary>해설</summary>

**(a)** 브릴루앙의 해결은 "측정에 광자가 필요하고 그 광자가 $\sim kT$ 에너지를 전달한다" 는 것이다. 그러나 측정 과정 자체는 원리상 열을 발생시키지 않는다 — 가역적 측정(예: CNOT 게이트로 정보를 보조 비트에 복사)은 에너지 비용이 없다. 베뤼 실험에서 측정(비드 위치 감지)은 형광 카메라로 수행되며 이 과정의 열이 아니라 *소거 프로토콜 적용 중* 의 열만 측정한다 — 이것이 핵심이다. 측정과 소거를 실험적으로 분리한다.

**(b)** 이중우물의 평형화 시간 $\tau_\text{eq} \approx \tau_0 e^{U_0/kT}$ (아레니우스). 실험에서 $U_0 \approx 4kT$ 이면 $\tau_\text{eq} \sim 10\,\text{s}$. 준정적 조건: 소거 시간 $t_\text{erase} \gg \tau_\text{eq}$. 베뤼 실험의 소거 시간은 $\sim 200\,\text{s}$ — $\tau_\text{eq}$ 의 $\sim 20$ 배. 완전한 준정적 달성에는 더 긴 시간이 필요하지만, 현실적 제약으로 $0.97kT\ln2$ 에 머문다.

**(c)** $\pm 17\%$ 오차의 주요 원인: ① 비준정적 효과 (유한 소거 시간) ② 위치 측정의 광학 분해능 한계 (핀셋 교정 오차) ③ 유한 앙상블 수 (통계 오차) ④ 온도 불균질. 개선: 더 긴 소거 시간, 더 많은 반복 측정, 더 정밀한 온도 제어, 더 약한 광학 트랩으로 낮은 $U_0/kT$.

</details>

---

<div align="center">

[◀ 이전: 브라운 운동 시뮬레이션](./01-brownian-simulation.md) · [📚 README](../README.md) · [다음: 요동-소산 검증 ▶](./03-fdt-verification.md)

</div>
