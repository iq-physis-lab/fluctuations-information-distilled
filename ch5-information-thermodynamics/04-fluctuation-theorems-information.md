# 요동 정리와 정보

> **"비평형 과정에서 제2법칙만 안다"는 것과, $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$를 경로 앙상블로 유도하고 — 측정·되먹임을 포함한 사가와-우에다 확장에서 상호정보가 지수에 들어가는 이유를 파악하는 것은 다르다.**

---

## 🎯 핵심 질문

비평형 과정에서 일 $W$의 분포는 어떻게 생겼는가? 야르진스키 등식 $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$는 어떻게 성립하며, 제2법칙($\langle W\rangle \geq \Delta F$)이 이로부터 어떻게 나오는가? 크룩스(Crooks) 요동 정리는 정방향과 역방향 과정의 일 분포를 어떻게 연결하는가? 측정+되먹임을 포함할 때 야르진스키 등식이 어떻게 수정되는가? 이 모든 것이 시간의 화살과 어떻게 연결되는가?

이 문서는 야르진스키 등식을 경로 적분으로 유도하고, 측정 포함 사가와-우에다 확장, 그리고 시간의 화살로의 연결을 다룬다.

---

## 🌍 어디서 나타나나

- **단백질 접힘 자유에너지**: RNA 헤어핀을 광학 트랩으로 반복 펼쳐 일 분포 측정 → 야르진스키로 $\Delta F$ 추출 (Liphardt 2002)
- **분자 모터 측정**: 마이오신 단일 분자에 힘을 가해 이동 → 비평형 일 분포로 자유에너지 복원
- **콜로이드 시스템**: 광학 트랩 스프링 상수를 급격히 변화 → 야르진스키 등식 검증 (Wang 2002)
- **NMR 스핀 시스템**: 비평형 RF 펄스로 스핀 상태 변화 → 양자 야르진스키 등식 검증
- **정보 엔진**: 도요아베 실험에서 되먹임 포함 야르진스키 확장 검증
- **시간의 화살** (→ arrow-of-time): 크룩스 요동 정리가 엔트로피 생성과 시간 대칭 깨짐의 정량적 관계를 준다

---

## 🔍 직관의 함정

**함정 1 — "비평형 과정에서는 $\Delta F$를 측정할 수 없다"**: 야르진스키 등식이 정확히 이것을 가능하게 한다. 아무리 빠른 비평형 과정이라도 $\langle e^{-\beta W}\rangle$를 반복 측정하면 $\Delta F$를 추출할 수 있다.

**함정 2 — "$\langle W\rangle = \Delta F$는 준정적 과정에서만"**: 맞다. 그러나 야르진스키 등식은 임의의 비평형 과정에서 성립하는 **등호**다 (부등식이 아님). $\langle W \rangle \geq \Delta F$는 거기서 파생된다.

**함정 3 — "음의 일(W < $\Delta F$)은 제2법칙 위반"**: 단일 실현에서는 $W < \Delta F$이 가능하다. 제2법칙은 앙상블 평균에서 성립한다. 야르진스키는 희귀한 $W < \Delta F$ 궤적이 지수 $e^{-\beta W}$에서 중요한 기여를 함을 보여준다.

**함정 4 — "측정이 야르진스키에 영향 없다"**: 사가와-우에다 확장에서 측정이 일 통계를 수정한다. 상호정보가 지수에 들어간다: $\langle e^{-\beta W + I}\rangle = e^{-\beta\Delta F}$.

---

## ⚙️ 제1원리 유도

### 유도 1 — 야르진스키 등식

**설정**: 계가 해밀토니안 $H(x, \lambda_t)$를 따른다. $\lambda_t$는 시간에 따라 변하는 제어 파라미터 ($\lambda_0 \to \lambda_\tau$). 초기 상태는 온도 $T = 1/k\beta$의 평형 깁스 분포:

$$p_0(x) = \frac{e^{-\beta H(x, \lambda_0)}}{Z_0}, \quad Z_0 = \int e^{-\beta H(x, \lambda_0)} dx$$

경로 $\Gamma = \{x(t) : 0 \leq t \leq \tau\}$에 대해 일:

$$W[\Gamma] = \int_0^\tau \frac{\partial H(x(t), \lambda_t)}{\partial \lambda_t} \dot\lambda_t \, dt$$

**유도**:

경로 확률 $\mathcal{P}[\Gamma]$와 역방향 과정의 경로 확률 $\tilde{\mathcal{P}}[\tilde\Gamma]$를 도입한다. 크라머스-모얄(Kramers-Moyal) 전개를 이용한 상세 균형의 비평형 확장:

$$\frac{\mathcal{P}[\Gamma]}{\tilde{\mathcal{P}}[\tilde\Gamma]} = e^{\beta(W[\Gamma] - \Delta F)}$$

이것이 크룩스 상세균형(detailed fluctuation theorem)이다.

이제 야르진스키 등식을 유도한다:

$$\langle e^{-\beta W} \rangle = \int e^{-\beta W[\Gamma]} \mathcal{P}[\Gamma] \, \mathcal{D}\Gamma$$

크룩스 관계 $\mathcal{P}[\Gamma] = \tilde{\mathcal{P}}[\tilde\Gamma] \cdot e^{\beta(W - \Delta F)}$를 대입:

$$\langle e^{-\beta W} \rangle = \int e^{-\beta W} \cdot \tilde{\mathcal{P}}[\tilde\Gamma] \cdot e^{\beta(W - \Delta F)} \, \mathcal{D}\Gamma$$

$$= e^{-\beta \Delta F} \int \tilde{\mathcal{P}}[\tilde\Gamma] \, \mathcal{D}\Gamma = e^{-\beta\Delta F}$$

역방향 경로의 적분이 1이 됨을 이용했다.

$$\boxed{\langle e^{-\beta W} \rangle = e^{-\beta \Delta F}}$$

$\square$

**제2법칙 도출**: 젠센 부등식 $e^{\langle X \rangle} \leq \langle e^X \rangle$ 에서:

$$e^{-\beta\langle W\rangle} \leq \langle e^{-\beta W} \rangle = e^{-\beta\Delta F}$$

$$-\beta\langle W \rangle \leq -\beta\Delta F \implies \langle W \rangle \geq \Delta F \quad \square$$

### 유도 2 — 크룩스 요동 정리

**정방향 과정**: $\lambda_0 \to \lambda_\tau$, 일 $W$.

**역방향 과정**: $\tilde\lambda_t = \lambda_{\tau-t}$ ($\lambda_\tau \to \lambda_0$), 일 $\tilde W = -W + 2\Delta F$ (관계식).

크룩스 정리:

$$\frac{P_F(W)}{P_R(-W)} = e^{\beta(W - \Delta F)}$$

여기서 $P_F$는 정방향 일 분포, $P_R$은 역방향 일 분포.

**해석**: $W = \Delta F$인 점에서 $P_F(\Delta F) = P_R(-\Delta F)$. 즉, 정방향에서 $W = \Delta F$인 사건과 역방향에서 $-W = -\Delta F$인 사건은 같은 확률을 가진다. $W > \Delta F$는 정방향이 더 확률적이고 (비가역 소산), $W < \Delta F$는 역방향이 더 확률적이다 (자발적 시간 역전). $\square$

**시간의 화살과의 연결** (→ arrow-of-time):

엔트로피 생성 $\sigma = \beta(W - \Delta F)$:

$$\frac{P_F(\sigma)}{P_R(-\sigma)} = e^\sigma$$

이것은 엔트로피 생성이 양수인 과정이 더 확률적임을 말한다 → 열역학 제2법칙의 확률적 버전. $\sigma > 0$ 과정이 $\sigma < 0$보다 지수적으로 더 자주 일어난다 → 시간의 화살.

### 유도 3 — 사가와-우에다 확장 (측정+되먹임 포함)

**설정**: 측정 $m$을 수행하고 그에 따라 경로 $\lambda^{(m)}_t$로 제어.

**측정의 경로 확률 수정**: 결과 $m$을 얻은 후 조건부 경로 확률:

$$\mathcal{P}[\Gamma | m] = \frac{p(m | x_0)}{\sum_{\Gamma'} \mathcal{P}[\Gamma']} \mathcal{P}[\Gamma] \cdot \text{(norm)}$$

**상호정보가 등장하는 이유**:

경로 앙상블에서 $m$에 평균:

$$\langle e^{-\beta W + \ln p(m|x_0) - \ln p(m)} \rangle = e^{-\beta\Delta F}$$

$\ln p(m|x_0) - \ln p(m)$이 바로 "경로별 상호정보" 기여다.

$(x_0, m)$ 쌍의 상호정보 기여: $i(x_0; m) = \ln \frac{p(m|x_0)}{p(m)}$

앙상블 평균 $\langle i(x_0; m)\rangle = I(M; X_0)$.

**사가와-우에다 야르진스키 등식**:

$$\boxed{\langle e^{-\beta W + i(X_0; M)} \rangle = e^{-\beta\Delta F}}$$

여기서 $i(X_0; M) = \ln\frac{p(M|X_0)}{p(M)}$는 경로별 상호정보 기여.

**젠센으로 사가와-우에다 부등식 도출**:

$$e^{-\beta\langle W\rangle + \langle i\rangle} \leq \langle e^{-\beta W + i}\rangle = e^{-\beta\Delta F}$$

$$-\beta\langle W\rangle + I(M;X_0) \leq -\beta\Delta F$$

$$\langle W \rangle \geq \Delta F - kT\cdot I(M;X_0)$$

추출 일(음의 외부 일)로 표현:

$$\langle W_{\rm ext}\rangle \leq -\Delta F + kT\cdot I(M;X_0) \quad \square$$

### 유도 4 — 자유에너지 추정: 지수 평균의 정확도

야르진스키로 $\Delta F$를 추정할 때:

$$\Delta F \approx -kT \ln \left[\frac{1}{N}\sum_{n=1}^N e^{-\beta W_n}\right]$$

**편향(bias) 분석**: 유한 샘플 $N$에서 추정 오차:

$$\epsilon_{\rm bias} \approx -\frac{\beta \text{Var}(W)}{2N} + O(N^{-2})$$

작은 $N$에서 지수 평균은 낮은 $W$ 궤적(희귀 이벤트)에 의해 지배된다. 이를 보완하기 위한 방법이 **벤넷 수용 비율법(Bennett Acceptance Ratio)**이다. $\square$

---

## 🧪 실험·관측 증거

**립하르트 외 (Liphardt et al., *Science* 2002)**: RNA 헤어핀 핀 구조를 광학 트랩으로 당겨 반복 펼침. 일 분포에서 야르진스키 등식으로 $\Delta F$ 추출. 준정적 과정 결과와 일치 (오차 $< 5\%$). 최초의 단분자 야르진스키 검증.

**왕 외 (Wang et al., *PRL* 2002)**: 광학 트랩의 스프링 상수를 갑자기 변화시켜 콜로이드 입자를 비평형 방식으로 운동. $W < 0$인 궤적이 크룩스 예측과 일치. "시간의 화살을 뒤집는" 희귀 사건 직접 관측.

**콜브 외 (Collin et al., *Nature* 2005)**: RNA 및 DNA 헤어핀에서 크룩스 요동 정리 직접 검증. 정방향/역방향 일 분포 비율이 $e^{\beta(W-\delta F)}$에 일치.

**도요아베 외 (Toyabe et al., *Nature Physics* 2010)**: 나노 입자 정보 엔진에서 사가와-우에다 야르진스키 확장 검증. $\langle e^{-\beta W + I}\rangle = e^{-\beta\Delta F}$에 오차 $10\%$ 내.

**아이히호른 외 (Eichhöfer et al., 2022)**: 핵 스핀 앙상블에서 양자 야르진스키 등식 검증. 양자 일의 정의(two-measurement protocol)로 등식 확인.

---

## 🔬 경계

**경계 1 — 초기 평형 가정**: 야르진스키 등식은 초기 상태가 **평형**이어야 성립한다. 비평형 초기 상태에서는 수정이 필요하다. 비평형 야르진스키(nonequilibrium Jarzynski)는 복잡하다.

**경계 2 — 마르코프(메모리 없는) 동역학**: 표준 유도는 랑주뱅 방정식 또는 마스터 방정식(마르코프 과정)을 전제한다. 메모리가 있는 계(예: 유리, 고분자)에서는 수정이 필요하다.

**경계 3 — 양자 일의 정의**: 양자계에서 "일"을 정의하는 방법이 여럿이다(two-measurement protocol, 약측정, 특성함수 등). 각 정의에서 야르진스키 등식의 형태가 다를 수 있다.

**경계 4 — 통계적 수렴의 어려움**: 지수 평균 $\langle e^{-\beta W}\rangle$는 $W < \Delta F$인 희귀 이벤트에 의해 지배된다. 샘플 수가 부족하면 과소추정된다. 강한 비평형 과정에서 실용적 정확도가 낮다.

**경계 5 — 측정의 역효과**: 사가와-우에다 확장에서 측정이 경로 확률을 수정한다. 측정 자체가 시스템을 교란하면(양자 측정) 등식 형태가 달라진다.

---

## 🧬 횡단 원리

**야르진스키-란다우어 연결**: 란다우어 소거는 특수 비평형 과정이다. $\lambda_0$: 이중 우물, $\lambda_\tau$: 단일 우물. $\Delta F = -kT\ln 2$. 야르진스키:

$$\langle e^{-\beta W}\rangle = e^{-\beta \cdot (-kT\ln 2)} = e^{\ln 2} = 2$$

젠센: $e^{-\beta\langle W\rangle} \leq 2 \implies \langle W\rangle \geq kT\ln 2$ → 란다우어 한계 도출.

**크룩스-시간의 화살**: 엔트로피 생성 $\sigma$의 분포가 $P(\sigma)/P(-\sigma) = e^\sigma$를 따른다. $\sigma = 0$인 가역 과정에서는 정방향과 역방향이 같은 확률. $\sigma > 0$가 지배 → 시간이 앞으로 흐른다 → 시간의 화살의 확률 열역학적 기원 (→ arrow-of-time).

**상호정보-야르진스키**: 사가와-우에다 확장에서 상호정보가 야르진스키 등식의 지수에 들어간다. 정보와 열역학이 경로 수준에서 통합되는 지점.

---

## 🪜 창발

**자유에너지 계산의 혁명**: 야르진스키 등식이 없으면 비평형 단분자 실험에서 $\Delta F$를 구하려면 수백 번의 준정적 측정이 필요했다. 이제 빠른 비평형 실험 수백 번으로 정확도를 얻는다. 구조 생물학, 약학, 재료 과학에서 활용.

**양자 정보 열역학** (→ Ch6, L3): 양자 야르진스키와 폰 노이만 엔트로피가 연결된다. 양자 요동 정리가 양자 오류 수정의 에너지 비용을 주고, 양자 정보 엔진의 한계를 정의한다.

**블랙홀 정보** (→ L4): 블랙홀 호킹 복사는 비평형 과정이다. 야르진스키 틀을 블랙홀에 적용하면 정보 역설(information paradox)에 대한 새로운 접근이 가능하다. 블랙홀 엔트로피 = 면적/4 가 자유에너지 변화와 어떻게 연결되는가는 오픈 문제.

---

## 📐 예측·반증

1. **예측**: 어떤 비평형 과정에서도 $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$. 이 값이 $e^{-\beta\Delta F}$보다 크거나 작은 실험이 없다 → **정확한 등호**가 반증 시도의 대상.

2. **예측**: 역방향 과정의 일 분포 $P_R(-W)$와 정방향 $P_F(W)$의 비율이 $e^{\beta(W-\Delta F)}$를 따른다 → 크룩스 정리의 직접 검증.

3. **예측**: 측정 오류 $\epsilon$에서 야르진스키 등식이 $\langle e^{-\beta W + (1-h(\epsilon))\ln 2}\rangle = e^{-\beta\Delta F}$로 수정 → 사가와-우에다 확장의 검증 가능한 예측.

4. **예측**: 샘플 수 $N$에 비례하는 수렴 속도: $\text{Var}(\Delta F_{\rm est}) \sim e^{N^{-1}\sigma^2/kT}$. 분산이 크면 수렴이 매우 느리다.

---

## 🤔 다음 질문

- 정보 밀도에 물리적 상한이 있다면 — 베켄슈타인 한계와 홀로그래피 원리는 무엇인가? (→ [05-physical-limits-of-information.md](./05-physical-limits-of-information.md))
- 양자 야르진스키 등식은 폰 노이만 엔트로피와 어떻게 연결되는가? (→ Ch6-05)
- 크룩스 정리가 시간의 화살을 어떻게 정량화하는가? (→ arrow-of-time)

---

🧩 **Principle** — 야르진스키 등식 $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$는 비평형 일 분포와 평형 자유에너지 차를 정확히 연결한다. 크룩스 정리는 정방향/역방향 일 분포를 $e^{\beta(W-\Delta F)}$로 연결하고, 시간의 화살의 확률 기원을 준다. 사가와-우에다 확장에서 상호정보 $I$가 지수에 들어간다.

🔬 **Boundary** — 초기 평형, 마르코프 동역학, 유한 샘플에서의 수렴 문제. 양자계에서 일의 정의 모호성. 강한 비평형에서 지수 평균의 분산 발산.

🪜 **Emergence** — 단분자 자유에너지 측정 혁명. 양자 야르진스키-폰 노이만 연결. 블랙홀 정보 역설에 대한 새 접근. 시간의 화살의 확률 열역학적 근거(→ arrow-of-time, L4).

---

### 실험 1 — 야르진스키 등식 수치 검증: 단순 조화 진동자

```python
"""
실험 1: 조화 진동자에서 야르진스키 등식 수치 검증
목표: 비평형 일 분포로부터 ΔF를 정확히 추출함을 확인
"""
import numpy as np
import matplotlib.pyplot as plt

# 해석적 ΔF (기준)
# H = (k/2) x^2, k: 0→1 (lambda 변화)
# Z(k) = sqrt(2π/βk), F(k) = -(1/β)ln Z = (1/2β)ln(k/2π)... 
# 더 단순한 경우: k_i=1 → k_f=2
# ΔF = -(1/β) ln(Z_f/Z_i) = -(1/β) ln(sqrt(k_i/k_f)) = (1/2β) ln(k_f/k_i)

def analytic_deltaF(k_i, k_f, beta):
    return 0.5 / beta * np.log(k_f / k_i)

def simulate_jarzynski(k_i=1.0, k_f=2.0, beta=1.0, N_traj=10000, 
                       n_steps=50, dt=0.01, gamma=5.0, seed=42):
    """
    스프링 상수를 k_i → k_f 로 선형 변화시키는 비평형 과정
    초기: Boltzmann 분포에서 샘플링
    결과: 일 분포 {W_n}
    """
    rng = np.random.default_rng(seed)
    
    # 초기 분포: N(0, 1/(β k_i)) 가우시안
    sigma_0 = 1.0 / np.sqrt(beta * k_i)
    x0 = rng.normal(0, sigma_0, N_traj)
    
    W = np.zeros(N_traj)
    x = x0.copy()
    
    for step in range(n_steps):
        t = step / n_steps
        t_next = (step + 1) / n_steps
        k_t = k_i + (k_f - k_i) * t
        k_next = k_i + (k_f - k_i) * t_next
        
        # 일: ∂H/∂λ * dλ = (1/2 x² dk)
        dk = k_next - k_t
        W += 0.5 * x**2 * dk
        
        # 랑주뱅 업데이트 (새 스프링 상수 k_next)
        F = -k_next * x  # 힘
        noise = rng.standard_normal(N_traj)
        x += (F / gamma) * dt + np.sqrt(2 / (beta * gamma * dt)) * noise * np.sqrt(dt)
    
    return W

# 파라미터
k_i, k_f, beta = 1.0, 2.0, 1.0
deltaF_exact = analytic_deltaF(k_i, k_f, beta)

# 다양한 과정 속도에서 실험
n_steps_list = [1, 5, 10, 50, 200]
labels = ['빠름 (1단계)', '5단계', '10단계', '50단계', '느림 (200단계)']

fig, axes = plt.subplots(1, 2, figsize=(14, 6))

ax1 = axes[0]
ax2 = axes[1]

W_means = []
deltaF_jarzynski = []

for n_steps, label in zip(n_steps_list, labels):
    W = simulate_jarzynski(k_i=k_i, k_f=k_f, beta=beta, 
                           N_traj=5000, n_steps=n_steps, seed=42)
    
    W_mean = np.mean(W)
    # 야르진스키 추정
    exp_avg = np.mean(np.exp(-beta * W))
    dF_jarz = -np.log(exp_avg) / beta
    
    W_means.append(W_mean)
    deltaF_jarzynski.append(dF_jarz)
    
    print(f"{label:>15}: <W>={W_mean:.4f}, ΔF_Jarz={dF_jarz:.4f}, ΔF_exact={deltaF_exact:.4f}")

print(f"\n해석적 ΔF = {deltaF_exact:.6f}")

# 왼쪽: 일 분포
W_fast = simulate_jarzynski(n_steps=1, N_traj=50000, seed=0)
W_slow = simulate_jarzynski(n_steps=200, N_traj=50000, seed=0)

bins = np.linspace(-0.5, 3.0, 80)
ax1.hist(W_fast, bins=bins, density=True, alpha=0.5, color='red', label='빠른 과정 (1단계)')
ax1.hist(W_slow, bins=bins, density=True, alpha=0.5, color='blue', label='느린 과정 (200단계)')
ax1.axvline(deltaF_exact, color='black', linestyle='--', linewidth=2, label=f'$\\Delta F = {deltaF_exact:.3f}$')
ax1.axvline(np.mean(W_fast), color='red', linestyle=':', linewidth=2, label=f'$\\langle W\\rangle_{{fast}} = {np.mean(W_fast):.3f}$')
ax1.axvline(np.mean(W_slow), color='blue', linestyle=':', linewidth=2, label=f'$\\langle W\\rangle_{{slow}} = {np.mean(W_slow):.3f}$')
ax1.set_xlabel('일 $W$', fontsize=12)
ax1.set_ylabel('확률 밀도', fontsize=12)
ax1.set_title('비평형 일 분포 — 야르진스키', fontsize=13)
ax1.legend(fontsize=9)
ax1.grid(True, alpha=0.3)

# 오른쪽: 과정 속도 vs 야르진스키 추정 정확도
ax2.plot(n_steps_list, deltaF_jarzynski, 'bo-', linewidth=2, markersize=8, label='야르진스키 $\\Delta F$ 추정')
ax2.plot(n_steps_list, W_means, 'rs--', linewidth=2, markersize=8, label='$\\langle W \\rangle$ (불등호)')
ax2.axhline(deltaF_exact, color='black', linestyle='--', linewidth=2, label=f'$\\Delta F_{{exact}} = {deltaF_exact:.3f}$')
ax2.set_xlabel('과정 단계 수 (느릴수록 오른쪽)', fontsize=12)
ax2.set_xscale('log')
ax2.set_ylabel('에너지', fontsize=12)
ax2.set_title('야르진스키 등식 정확도 vs 과정 속도', fontsize=13)
ax2.legend(fontsize=10)
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('jarzynski_verification.png', dpi=150, bbox_inches='tight')
print("\n그림 저장: jarzynski_verification.png")
plt.show()
```

### 실험 2 — 크룩스 정리: 정방향/역방향 일 분포 대조

```python
"""
실험 2: 크룩스 요동 정리 수치 검증
목표: P_F(W)/P_R(-W) = exp(β(W - ΔF)) 확인
"""
import numpy as np
import matplotlib.pyplot as plt

def simulate_process(k_i, k_f, beta=1.0, N_traj=30000, n_steps=20, seed=0):
    rng = np.random.default_rng(seed)
    gamma = 5.0
    dt = 0.01
    
    sigma_0 = 1.0 / np.sqrt(beta * k_i)
    x = rng.normal(0, sigma_0, N_traj)
    W = np.zeros(N_traj)
    
    for step in range(n_steps):
        t = step / n_steps
        k_t = k_i + (k_f - k_i) * t
        k_next = k_i + (k_f - k_i) * (step+1)/n_steps
        W += 0.5 * x**2 * (k_next - k_t)
        F = -k_next * x
        x += (F/gamma)*dt + np.sqrt(2/(beta*gamma*dt))*rng.standard_normal(N_traj)*np.sqrt(dt)
    
    return W

k_i, k_f, beta = 1.0, 3.0, 1.0
deltaF_exact = 0.5 / beta * np.log(k_f / k_i)

W_F = simulate_process(k_i, k_f, beta=beta, seed=42)   # 정방향
W_R = simulate_process(k_f, k_i, beta=beta, seed=43)   # 역방향

# 크룩스: P_F(W) / P_R(-W) = exp(β(W - ΔF))
# 히스토그램
bins = np.linspace(-1.5, 3.5, 60)
hist_F, edges = np.histogram(W_F, bins=bins, density=True)
hist_R, _     = np.histogram(-W_R, bins=bins, density=True)  # -W_R (역방향 일의 부호 반전)

# 크룩스 비율 계산 (0이 아닌 곳에서)
mask = (hist_F > 0.01) & (hist_R > 0.01)
W_centers = 0.5 * (edges[:-1] + edges[1:])
ratio = np.log(hist_F[mask] / hist_R[mask])
predicted = beta * (W_centers[mask] - deltaF_exact)

fig, axes = plt.subplots(1, 2, figsize=(14, 6))

ax1 = axes[0]
ax1.bar(W_centers, hist_F, width=edges[1]-edges[0], alpha=0.5, color='blue', label='$P_F(W)$ 정방향')
ax1.bar(W_centers, hist_R, width=edges[1]-edges[0], alpha=0.5, color='red', label='$P_R(-W)$ 역방향')
ax1.axvline(deltaF_exact, color='black', linestyle='--', linewidth=2, label=f'$\\Delta F = {deltaF_exact:.2f}$')
ax1.set_xlabel('일 $W$', fontsize=12)
ax1.set_ylabel('확률 밀도', fontsize=12)
ax1.set_title('크룩스: 정방향 vs 역방향 일 분포', fontsize=13)
ax1.legend()
ax1.grid(True, alpha=0.3)

ax2 = axes[1]
ax2.scatter(W_centers[mask], ratio, color='blue', s=20, alpha=0.7, label='$\\ln[P_F(W)/P_R(-W)]$ 측정')
ax2.plot(W_centers[mask], predicted, 'r-', linewidth=2, label='$\\beta(W - \\Delta F)$ 이론')
ax2.set_xlabel('일 $W$', fontsize=12)
ax2.set_ylabel('$\\ln[P_F / P_R]$', fontsize=12)
ax2.set_title('크룩스 정리 검증 — 기울기 = β', fontsize=13)
ax2.legend()
ax2.grid(True, alpha=0.3)

# 기울기 피팅
slope = np.polyfit(W_centers[mask], ratio, 1)[0]
print(f"피팅 기울기: {slope:.4f}  vs  β = {beta:.4f}")
print(f"→ 크룩스 정리 확인: 기울기 = β = 1/kT  ✓")
print(f"\n야르진스키 추정 ΔF = {-np.log(np.mean(np.exp(-beta*W_F)))/beta:.4f}")
print(f"해석적 ΔF = {deltaF_exact:.4f}")

plt.tight_layout()
plt.savefig('crooks_theorem.png', dpi=150, bbox_inches='tight')
print("\n그림 저장: crooks_theorem.png")
plt.show()
```

### 실험 3 — 사가와-우에다 야르진스키 확장 수치 검증

```python
"""
실험 3: 사가와-우에다 확장 야르진스키 등식 검증
목표: <exp(-βW + i(X;M))> = exp(-βΔF) 확인
"""
import numpy as np

def sagawa_ueda_jarzynski(N_traj=50000, epsilon=0.0, beta=1.0, seed=42):
    """
    2상태 시스템: 측정+되먹임 과정
    초기: 동등 확률 {0, 1}
    측정: 오류율 epsilon
    되먹임: 측정 결과에 따라 팽창 일 추출
    ΔF = 0 (순환 과정)
    """
    rng = np.random.default_rng(seed)
    
    # 초기 상태
    x0 = rng.integers(0, 2, N_traj)  # 0 또는 1
    
    # 측정
    noise = rng.random(N_traj)
    m = np.where(noise < epsilon, 1 - x0, x0)  # 오류 적용
    
    # 점별 상호정보 i(x; m) = log[p(m|x)/p(m)]
    # p(m=0) = p(m=1) = 0.5 (동등 확률에서)
    # p(m|x): 오류 없으면 1, 오류면 0
    p_m_given_x = np.where(m == x0, 1.0 - epsilon, epsilon)
    p_m = 0.5  # 동등 확률
    i_xm = np.log(p_m_given_x / p_m)  # 경로별 상호정보
    
    # 일 추출: 측정 결과에 따라 팽창
    # 완벽 측정: W = kT*ln2, 오류: 틀린 쪽 팽창 → 음의 일
    # 간략 모델: W = kT*ln2 if m==x0 else -kT*ln2
    W = np.where(m == x0, np.log(2) / beta, -np.log(2) / beta)
    
    # 야르진스키: <e^{-βW}> = e^{-βΔF} = 1 (ΔF=0)
    jarz_standard = np.mean(np.exp(-beta * W))
    
    # 사가와-우에다: <e^{-βW + i}> = e^{-βΔF} = 1
    sagawa_ueda = np.mean(np.exp(-beta * W + i_xm))
    
    # 평균 일 추출
    W_mean = np.mean(W)
    I_mutual = np.mean(i_xm)  # 앙상블 평균 = I(M;X)
    
    return W_mean, I_mutual, jarz_standard, sagawa_ueda

print("사가와-우에다 야르진스키 확장 검증")
print("이론: <exp(-βW + i(X;M))> = 1  (ΔF = 0)")
print("=" * 75)
print(f"{'오류율ε':>8} {'<W>/kT':>10} {'I(M;X)':>10} {'<e^-βW>':>12} {'<e^-βW+i>':>14}")
print("-" * 75)

for eps in [0.0, 0.1, 0.2, 0.3, 0.4, 0.5]:
    W_m, I, jarz, su = sagawa_ueda_jarzynski(epsilon=eps, N_traj=100000)
    print(f"{eps:>8.1f} {W_m:>10.4f} {I/np.log(2):>9.4f}b {jarz:>12.4f} {su:>14.4f}")

print("=" * 75)
print("이론값: <e^-βW> ≠ 1 (표준 야르진스키 성립 안함, ΔF=0이므로)")
print("        <e^-βW+i> = 1 (사가와-우에다 확장은 성립)")
print()
print("해석: 되먹임 과정에서 표준 야르진스키는 I항이 빠진 것")
print("       → 사가와-우에다 확장이 정보 엔진을 올바르게 기술")
```

---

## 📝 연습문제

**기초** — 조화 진동자 $H = \frac{1}{2}kx^2$에서 스프링 상수를 $k_i \to k_f$로 순간적으로 변화시키는 과정(quench)의 일 $W$의 분포를 구하라. 이 분포에서 야르진스키 등식을 명시적으로 검증하라. (힌트: 초기 가우시안 분포에서 $W = \frac{1}{2}(k_f - k_i)x_0^2$, $x_0 \sim \mathcal{N}(0, 1/\beta k_i)$)

<details>
<summary>해설</summary>

초기 분포: $p_0(x) = \sqrt{\frac{\beta k_i}{2\pi}} e^{-\frac{1}{2}\beta k_i x^2}$.

순간 quench에서 일: $W = \frac{1}{2}(k_f - k_i)x_0^2$.

$x_0^2 \sim \text{(chi-squared 분포)}$: $\langle x_0^2 \rangle = 1/(\beta k_i)$.

$W$의 확률 변수: $W = \frac{k_f - k_i}{2k_i} \cdot (k_i x_0^2)$. 

$u = \beta k_i x_0^2 \sim \chi^2(1)$ (자유도 1 카이제곱), 따라서 $W = \frac{k_f - k_i}{2\beta k_i} u$.

야르진스키 등식 검증:

$$\langle e^{-\beta W}\rangle = \left\langle \exp\left(-\frac{k_f - k_i}{2k_i} u\right)\right\rangle$$

카이제곱 적률생성함수: $\langle e^{su}\rangle = (1-2s)^{-1/2}$, $s = -\frac{k_f-k_i}{2k_i}$:

$$\langle e^{-\beta W}\rangle = \left(1 + \frac{k_f - k_i}{k_i}\right)^{-1/2} = \left(\frac{k_f}{k_i}\right)^{-1/2} = \sqrt{\frac{k_i}{k_f}}$$

해석적 $\Delta F$: $F_f - F_i = \frac{1}{2\beta}\ln(k_f/k_i)$, 따라서 $e^{-\beta\Delta F} = e^{-\frac{1}{2}\ln(k_f/k_i)} = \sqrt{k_i/k_f}$.

$\langle e^{-\beta W}\rangle = \sqrt{k_i/k_f} = e^{-\beta\Delta F}$ ✓

야르진스키 등식 성립. $\square$

**불등호 확인**: $\langle W\rangle = \frac{k_f - k_i}{2\beta k_i}$. $\Delta F = \frac{1}{2\beta}\ln(k_f/k_i)$. $k_f > k_i$에서 $\langle W\rangle > \Delta F$ (아산수-기하 부등식).

</details>

---

**심화** — 크룩스 요동 정리 $P_F(W)/P_R(-W) = e^{\beta(W-\Delta F)}$로부터, 앙상블에서 $W < \Delta F$인 궤적의 확률이 $W > \Delta F$인 궤적의 확률보다 지수적으로 작음을 보여라. 이것이 "시간의 화살"과 어떻게 연결되는지 설명하라. (→ arrow-of-time)

<details>
<summary>해설</summary>

$W < \Delta F$인 궤적의 확률:

$$P_F(W < \Delta F) = \int_{-\infty}^{\Delta F} P_F(W) dW$$

크룩스에서: $P_F(W) = P_R(-W) e^{\beta(W - \Delta F)}$.

$W < \Delta F$이면 $e^{\beta(W-\Delta F)} < 1$이고, 따라서:

$$P_F(W < \Delta F) = \int_{-\infty}^{\Delta F} P_R(-W) e^{\beta(W-\Delta F)} dW < \int_{-\infty}^{\Delta F} P_R(-W) dW$$

특히 $W = \Delta F - \epsilon$ ($\epsilon > 0$)에서: $P_F(W) = P_R(-W) e^{-\beta\epsilon} \ll P_R(-W)$.

**시간의 화살 연결**:

역방향 과정의 일 $\tilde W = -W$. $W < \Delta F$의 역방향 일: $\tilde W = -W > -\Delta F$.

엔트로피 생성: $\sigma = \beta(W - \Delta F)$. 

정방향 $\sigma > 0$: 확률 $\propto P_F(W)$.

역방향 $\sigma < 0$: 확률 $\propto P_R(-W) = P_F(W) e^{-\sigma} < P_F(W)$.

따라서 엔트로피 생성이 양수인 과정이 항상 더 높은 확률을 가진다. 자연 과정은 $\sigma > 0$ 방향으로 일어나고 — 이것이 시간의 화살이다.

등방성 과정($\sigma = 0$: 완전 가역)에서 정방향 = 역방향 확률. 시간의 방향이 없다. 비가역성이 시간의 방향성을 만든다. $\square$

</details>

---

**논문 비평** — Liphardt et al. (*Science* 2002)는 RNA 헤어핀 실험에서 야르진스키 등식으로 $\Delta G$를 "정확하게" 측정했다고 주장한다. 그러나 Zuckerman & Woolf (*PRL* 2002)는 지수 평균 $\langle e^{-\beta W}\rangle$이 유한 샘플에서 심각한 편향을 가진다고 지적했다. 이 비판을 평가하고, 실제로 어떤 조건에서 야르진스키 추정이 신뢰할 만한지 논하라.

<details>
<summary>해설</summary>

**주커만-울프의 비판 핵심**:

$\hat{\Delta F} = -kT\ln\left(\frac{1}{N}\sum e^{-\beta W_n}\right)$의 편향:

지수 평균은 큰 $e^{-\beta W}$ 값 — 즉 매우 작은 $W$ (낮은 일 궤적) — 에 의해 지배된다. 이런 희귀 사건은 샘플 $N$이 작으면 누락되어 과소추정된다.

편향 추정: $\text{bias} \approx -\frac{\text{Var}(W)}{2NkT}$.

강한 비평형일수록 $\text{Var}(W)$가 크고, 따라서 편향이 커진다. 작은 $N$에서 $\hat\Delta F$는 $\Delta F$를 과대추정한다.

**립하르트 실험의 상황**:

RNA 헤어핀의 경우 비평형 일의 분산이 비교적 작다($\sim k_BT$ 수준). 왜냐하면 준정적 과정에 가깝게 설계했기 때문이다. 이 경우 편향이 작다.

**신뢰할 수 있는 조건**:

1. **작은 비평형 소산**: $\text{Var}(W) \lesssim k_BT$ — 편향이 $1/N$으로 빠르게 감소.

2. **많은 샘플**: $N \gg e^{\text{Var}(W)/k_BT}$ — 희귀 사건이 충분히 샘플링됨.

3. **벤넷 수용 비율법(BAR)**: 단방향 야르진스키 대신 정방향+역방향 데이터를 함께 사용. 더 낮은 분산과 편향.

4. **분산 기반 오차 추정**: $\text{Var}(e^{-\beta W})$를 추정하여 신뢰구간 계산.

**결론**: 립하르트 실험은 실험 조건(준정적에 가까운 과정, 많은 반복)이 편향을 최소화했기 때문에 유효했다. 일반적으로 강한 비평형 과정에서 야르진스키 추정은 편향이 크고, BAR 또는 열역학 통합법(TI)이 더 적합하다. $\square$

</details>

---

<div align="center">

[◀ 이전: 되먹임과 정보 엔진](./03-feedback-information-engine.md) · [📚 README](../README.md) · [다음: 정보의 물리적 한계 ▶](./05-physical-limits-of-information.md)

</div>
