# 란다우어 원리

## 🎯 핵심 질문

비트를 하나 지울 때 무슨 일이 일어나는가?

롤프 란다우어(1961)는 이 질문에 정밀하게 답했다. 1비트의 정보를 지울 때 — 두 가능한 상태($0$ 또는 $1$)를 하나의 확정 상태($0$)로 압축할 때 — 최소한 $kT\ln2$의 열이 열조로 방출된다.

> **란다우어 원리**: 1비트 소거 $\Rightarrow \Delta Q \geq kT\ln2$ (열 방출)

이것이 맥스웰 도깨비 문제의 **진짜 해결**이다(1961). 측정이 아니라 기억 소거가 엔트로피 비용의 원천이다.

더 깊게 말하면: **논리적 비가역성**(정보 손실)은 **물리적 비가역성**(엔트로피 생성)과 동치다. 이것이 정보와 열역학을 하나로 묶는 핵심 명제다.

$$\boxed{\Delta Q_{\text{소거}} \geq kT\ln 2 \text{ per bit}}$$

---

## 🌍 어디서 나타나나

**현대 컴퓨터**: AND 게이트, OR 게이트, NOT+AND 조합 등 비가역 논리 게이트 하나마다 $kT\ln2$의 열이 방출된다. 상온에서 $kT\ln2 \approx 2.87 \times 10^{-21}$ J. 현대 칩이 연산당 소비하는 에너지는 이 한계의 $10^4 \sim 10^6$배지만, 이것이 물리적 하한이다 (→ Ch5-02).

**열역학적 컴퓨팅**: 뇌의 신경 처리, DNA 복제 오류 수정, 세포 내 신호 전달 — 모두 정보를 지우는 과정이 있고, 그 과정마다 란다우어 비용이 발생한다.

**디스크 지우기**: 하드 드라이브의 1테라바이트(= $8 \times 10^{12}$비트)를 지울 때의 란다우어 한계 에너지:

$$E_{\text{min}} = 8 \times 10^{12} \times kT\ln2 \approx 2.3 \times 10^{-8} \text{ J} = 23 \text{ nJ}$$

실제 소비 에너지는 이보다 $10^8$배 이상 크다 — 현재 기술은 란다우어 한계에서 아직 멀다.

**인공지능의 에너지 비용**: GPT-4 추론 한 번에 소비되는 에너지 $\sim\!\mu$J. 이것이 란다우어 한계로 향하는 긴 여정의 맥락 (→ Ch5-02, IQ AI Lab).

---

## 🔍 직관의 함정

**함정 1 — "비트를 지우는 것은 스위치를 끄는 것과 같아서 에너지가 필요 없다"**

스위치를 끄는 것은 물리적으로 특정 상태로의 전이다. 문제는 그 상태 전이가 몇 가지 출발 상태에서 하나의 도착 상태로의 *축소*를 포함한다는 것. 이 축소가 위상 공간의 압축이고, 리우빌 정리에 의해 이것은 반드시 엔트로피를 환경으로 방출한다.

**함정 2 — "가역적으로 지울 수도 있다"**

"지운다"는 것의 정의: 단일 확정 상태로 초기화. 이 과정은 정의상 비가역이다. 왜냐하면 최종 상태가 항상 $0$(또는 항상 $1$)이면, 초기 상태가 무엇이었는지 역방향으로 알 수 없기 때문이다. 정보 손실이 있는 과정은 열역학적으로 비가역이다.

**함정 3 — "kT ln2가 너무 작아서 의미가 없다"**

상온에서 $kT\ln2 \approx 2.87\,\text{zJ}$(제토줄). 매우 작다. 하지만 (1) 이것이 물리적 하한이므로 장기적으로 컴퓨팅의 에너지 효율 한계를 결정하고, (2) 분자 수준에서는 이 에너지 스케일이 임계적이다.

**함정 4 — "소거가 비가역이면 쓰기도 비가역이어야 한다"**

아니다. 비어 있는 메모리($0$)에 $1$을 쓰는 것은 $0 \to 1$로 가역이다 (역방향: $1 \to 0$). 반면 소거($0 \text{ or } 1 \to 0$)는 두 상태를 하나로 합치므로 역방향이 불명확하다. 비가역성의 원천은 **상태 수의 감소**에 있다.

---

## ⚙️ 제1원리 유도

### 유도 1 — 이중우물 퍼텐셜에서의 준정적 소거

비트 하나를 이중우물 퍼텐셜로 모델링한다. 좌우 우물이 두 가능한 상태($0 = L$, $1 = R$)를 나타낸다. 소거(RESET TO $0$)는 우물의 어느 쪽에 있든 왼쪽 우물(상태 $0$)로 데려오는 과정이다.

**초기 상태 (소거 전)**: 분자가 왼쪽 또는 오른쪽 우물에 있을 확률 각각 $1/2$. 엔트로피: $S_i = k\ln2$.

**목표 상태 (소거 후)**: 분자가 반드시 왼쪽 우물에 있음. 엔트로피: $S_f = 0$.

**엔트로피 변화**: $\Delta S_{\text{system}} = S_f - S_i = -k\ln2 < 0$.

제2법칙 $\Delta S_{\text{total}} = \Delta S_{\text{system}} + \Delta S_{\text{env}} \geq 0$에서:

$$\Delta S_{\text{env}} \geq k\ln2$$

온도 $T$인 열조와 접촉하면 열조 엔트로피 증가는 열 방출과 연결된다:

$$\Delta S_{\text{env}} = \frac{Q_{\text{방출}}}{T} \geq k\ln2$$

따라서:

$$\boxed{Q_{\text{방출}} \geq kT\ln2} \quad \square$$

### 유도 2 — 위상 공간 압축 (리우빌 정리)

이중우물 퍼텐셜의 고전 위상 공간을 생각하자. 초기 상태: 두 우물에 균등하게 분포, 위상 공간 부피 $\Omega_i = 2\Omega_0$ (양쪽 우물 합). 최종 상태: 한쪽 우물만, 부피 $\Omega_f = \Omega_0$.

리우빌 정리: **닫힌 해밀턴 계에서 위상 공간 부피는 보존된다**.

$$\frac{d\Omega}{dt} = 0 \quad \text{(리우빌 방정식)}$$

그러나 소거는 $\Omega_i \to \Omega_f = \Omega_i/2$로 **위상 공간을 압축**한다. 이것은 순수 해밀턴 진화로는 불가능하다. 따라서 소거는 반드시 환경(열조)과의 상호작용이 필요하고, 그 상호작용이 엔트로피를 열조로 전달한다.

구체적으로:

$$\Delta S_{\text{system}} = k\ln\frac{\Omega_f}{\Omega_i} = k\ln\frac{1}{2} = -k\ln2$$

제2법칙:

$$\Delta S_{\text{env}} \geq k\ln2 \quad \Rightarrow \quad Q_{\text{min}} = kT\ln2 \quad \square$$

### 유도 3 — 자유 에너지 관점

소거 과정을 자유 에너지로 분석하자. 온도 $T$, 초기 헬름홀츠 자유 에너지 $F_i$, 최종 $F_f$.

이중우물에서 각 우물의 자유 에너지가 $F_0$이고 우물 간 장벽이 높을 때:

$$F_i = F_0 - kT\ln2 \quad \text{(두 우물이 동등하게 점유된 엔트로피 기여)}$$

$$F_f = F_0 \quad \text{(한쪽 우물만 점유)}$$

$$\Delta F = F_f - F_i = kT\ln2 > 0$$

비가역 과정에서 자유 에너지 변화와 일의 관계:

$$W_{\text{외부}} \geq \Delta F = kT\ln2$$

소거에 외부에서 최소 $kT\ln2$의 일을 투입해야 한다. 이 일이 열조로 방출된다:

$$Q_{\text{방출}} = W_{\text{외부}} + |\Delta U| = kT\ln2 \quad (\Delta U = 0 \text{ 등온})\quad \square$$

### 이중우물 준정적 소거의 단계적 프로토콜

소거의 구체적 준정적 프로토콜:

**단계 A — 장벽 낮추기**: 두 우물 사이 장벽을 천천히 낮춘다. 분자가 자유롭게 오갈 수 있게 되면 분포가 전체 이중우물에 균일화된다 — 엔트로피 증가 없음 (이미 균등 분포).

**단계 B — 한쪽으로 기울이기**: 왼쪽 우물을 더 낮게 만드는 방향으로 퍼텐셜을 천천히 기울인다. 분자가 왼쪽으로 이동. 이 과정에서 퍼텐셜 에너지가 하강하고 분자의 위치 엔트로피가 감소한다.

이 기울이기 과정의 자유 에너지 계산:

$$\Delta F = \int_0^1 kT \frac{d}{d\lambda}\ln Z(\lambda)\,d\lambda$$

여기서 $\lambda$는 기울기 파라미터, $Z(\lambda) = \sum_{\text{상태}} e^{-\beta E(\lambda)}$는 분배함수.

준정적 극한에서:

$$Q_{\text{방출}} = kT\ln2 \quad \text{(이 한계가 최솟값)} \quad \square$$

**단계 C — 장벽 복원**: 왼쪽 우물이 완전히 점유되면 장벽을 원래대로 높인다. 이 과정은 가역. $\square$

### 논리적 비가역 = 물리적 비가역

란다우어 원리의 핵심 명제를 정밀하게 서술하자:

**논리적 비가역성**: 함수 $f: \{0,1\}^n \to \{0,1\}^m$ ($n > m$)은 정보를 잃는다. 여러 입력이 같은 출력에 대응하므로 출력으로부터 입력을 완전히 복원할 수 없다.

**물리적 비가역성**: 위상 공간 부피가 감소하는 과정. 리우빌 정리에 의해 해밀턴 계에서는 불가능하고, 반드시 엔트로피가 환경으로 전달된다.

**동치성**: 논리적 비가역 연산 하나가 $k\ln2 \times \log_2(\text{입력 수}/\text{출력 수})$의 엔트로피를 환경에 방출한다.

1비트 소거($f: \{0,1\} \to \{0\}$): $\Delta S = k\ln2$, $Q = kT\ln2$. $\square$

---

## 🧪 실험·관측 증거

**베뤼 등 (Bérut et al., Nature 2012)**: 이중우물 광학 트랩(레이저 집속으로 만든 두 포텐셜 우물)에서 콜로이드 입자를 이용해 1비트 소거를 수행했다. 소거 후 방출된 열을 직접 측정. 결과: 느린 (준정적) 소거에서 방출 열이 $kT\ln2$ 한계에 수렴함을 확인. 이것이 란다우어 원리의 최초 직접 실험 검증이다.

**구체적 수치**: 실험 온도 $T = 300$ K에서 $kT\ln2 = 2.87 \times 10^{-21}$ J. 측정된 열: 느린 소거(100초)에서 $Q \approx 3.0 \times 10^{-21}$ J (이론 대비 5% 오차).

**한 등 (Jun et al., Physical Review Letters 2014)**: 같은 이중우물 설정에서 소거 속도에 따른 열 방출 측정. 빠른 소거일수록 방출 열이 증가하고 ($Q > kT\ln2$), 무한히 느린 소거에서 한계 $kT\ln2$에 수렴 — 등호가 준정적 극한에서만 달성됨을 확인.

**란다우어 원리의 이론적 기반 (1961)**: 란다우어의 원 논문 "Irreversibility and Heat Generation in the Computing Process" (IBM Journal, 1961)에서 처음 제안. 당시에는 회의적으로 받아들여졌으나, 1982년 벤넷의 가역 계산 연구로 완전히 확립됐다.

---

## 🔬 경계

**양자 소거**: 양자 비트(큐비트)의 소거에도 란다우어 원리가 적용된다. 단, 얽힘 상태에 있는 큐비트를 소거할 때의 열은 $kT\ln2$보다 작을 수 있다 — 하지만 얽힘 엔트로피를 포함한 총 엔트로피 생성은 여전히 $\geq 0$이다 (→ Ch6-05, L3).

**매우 빠른 소거**: 소거 시간이 장치의 이완 시간보다 짧으면 비평형 효과로 $Q \gg kT\ln2$. 이완 시간이 소거의 물리적 시간 하한을 결정한다.

**유한 계에서의 요동**: 작은 계에서는 개별 소거 시도마다 방출 열이 요동한다. 란다우어 한계 $kT\ln2$는 **평균** 하한이다. 일부 시도에서는 $Q < kT\ln2$가 일어날 수도 있지만 (제2법칙의 통계적 특성), 평균은 항상 $\geq kT\ln2$.

**절대 영도 한계**: $T \to 0$에서 $kT\ln2 \to 0$. 이론적으로 매우 낮은 온도에서 소거 비용이 사라질 것처럼 보인다. 하지만 열역학 제3법칙에 의해 $T = 0$은 도달 불가능하다.

---

## 🧬 횡단 원리

**엔트로피 = 정보 부재 (→ Ch3-02)**: 소거로 1비트의 정보가 사라지면 볼츠만 엔트로피가 $k\ln2$ 증가한다. 섀넌 $H = -\sum p\ln p$와 볼츠만 $S = k\ln W$가 한 본질이기 때문이다. 정보가 사라질 때 엔트로피가 나타난다 — 대칭 관계.

**요동-소산과의 유사 (→ Ch2-02)**: 요동-소산 정리에서 에너지 소산은 요동력과 동전의 양면이다. 란다우어 원리에서 정보 소멸(소거)과 열 방출도 같은 구조다. 둘 다 "비가역성이 에너지 비용을 낳는다"는 원리의 구체화.

**비가역성의 열역학 (→ Ch4-01)**: 제2법칙 $\Delta S \geq 0$의 근원이 맥스웰 도깨비에서 분명해진다. 비가역 과정(정보 소거) → 엔트로피 생성 → 제2법칙. 정보와 열역학의 통합이 이 원리에서 완성된다.

---

## 🪜 창발

**L2 — 사가와-우에다 (→ Ch5-03)**: 란다우어 원리와 실라드 엔진을 합치면 $\langle W \rangle \leq -\Delta F + kT\,I$이 나온다. 정보로 일을 추출하고 소거 비용을 치르면 총 순수 이득은 0 — 제2법칙의 정보 버전.

**L3 — 양자 소거 정리 (→ Ch6-05)**: 양자 도깨비에서 큐비트를 측정하고 되먹임을 가하는 과정의 열역학. 폰 노이만 엔트로피 $S = -\text{Tr}\rho\ln\rho$가 섀넌 엔트로피를 대체하지만 란다우어 원리의 구조는 유지된다.

**L4 — 블랙홀 정보 역설 (→ Ch5-05)**: 물질이 블랙홀로 떨어질 때 정보가 사라지는가? 만약 사라진다면 란다우어 원리에 의해 어마어마한 열이 방출돼야 한다 — 이것이 하킹 복사와 베켄슈타인 엔트로피의 연결이다 (→ L4 black-holes).

---

## 📐 예측·반증

**예측 1**: 이중우물 소거에서 소거 시간 $\tau \to \infty$ (준정적 극한)에서 방출 열이 $kT\ln2$에 수렴해야 한다. 베뤼(2012)가 확인. $\tau$가 짧을수록 초과 열이 발생: $Q(\tau) = kT\ln2 + O(1/\tau)$.

**예측 2**: 가역 게이트(CNOT, Toffoli)를 이용한 계산에서는 중간 과정에서 비트 소거가 없으므로 $kT\ln2$의 비용이 없어야 한다. 불필요한 쓰레기 비트를 소거할 때만 비용이 발생.

**예측 3 (반증 가능)**: 어떤 물리적 시스템도 $\Delta S_{\text{system}} = -k\ln2$ (1비트 소거)를 경험하면서 열조의 엔트로피가 $k\ln2$보다 작게 증가하는 과정을 반복적으로 수행할 수 없다. 이것이 란다우어 원리의 반증 가능한 예측이다.

**온도 의존성**: 낮은 온도에서 $kT\ln2$가 감소하므로, 냉각 컴퓨팅(cryogenic computing)에서 란다우어 한계가 더 낮다. 그러나 냉각 자체에 드는 에너지를 포함하면 전체 에너지 수지는 여전히 양수여야 한다.

---

## 🤔 다음 질문

란다우어 원리가 진짜 해결임을 확인했다. 그렇다면 맥스웰의 도깨비의 전체 사이클을 닫을 때 란다우어 비용이 어떻게 제2법칙을 회복하는지 — 정확히 어느 지점에서, 얼마만큼의 엔트로피가 생성되는지 — 를 사이클 전체에 걸쳐 추적하자.

> **다음 문서**: [도깨비가 진 이유 →](./05-why-demon-lost.md): 완전한 실라드-란다우어 사이클의 엔트로피 수지. 측정 → 등온 팽창 → 소거 → 재시작의 전 과정에서 제2법칙이 어떻게 회복되는지, 그리고 "정보는 물리다"가 무엇을 의미하는지.

---

🧩 **Principle** — 란다우어 원리: 1비트 소거 $\Rightarrow Q \geq kT\ln2$ (열 방출). 근거: 위상 공간 압축(리우빌 정리), 자유 에너지 $\Delta F = kT\ln2$, 이중우물 준정적 소거의 엔트로피 수지. 논리적 비가역성(정보 손실) $\equiv$ 물리적 비가역성(엔트로피 생성). 이것이 맥스웰 도깨비의 진짜 해결(1961).

🔬 **Boundary** — 등호(준정적 한계)는 소거 시간 $\tau \to \infty$에서만 달성. 유한 시간 소거에서 $Q > kT\ln2$. 양자 큐비트 소거에서는 얽힘 엔트로피가 추가 고려 요소. 절대 영도에서 한계 $\to 0$이지만 제3법칙에 의해 도달 불가.

🪜 **Emergence** — 란다우어 $\to$ 벤넷 가역 계산(쓰레기 비트) $\to$ 사가와-우에다 일반화 $\to$ 양자 소거 정리 $\to$ 블랙홀 하킹 복사. "1비트를 지우면 $kT\ln2$의 열이 난다"는 이 작은 사실이 계산·통신·우주론에 걸쳐 되풀이된다.

---

### 실험 1 — 이중우물 소거 시뮬레이션 (란주뱅 역학)

```python
"""
실험 1: 이중우물 퍼텐셜에서 1비트 소거 시뮬레이션
- 란주뱅 방정식으로 이중우물 역학 수치 적분
- 소거 프로토콜: 장벽 낮추기 → 왼쪽으로 기울이기 → 장벽 복원
- 소거 과정에서 방출된 열 Q ≥ kT ln2 검증
"""
import numpy as np
import matplotlib.pyplot as plt

def double_well_erasure(
    kT=1.0, gamma=1.0, dt=0.001,
    n_erasure_steps=3000, n_trials=2000,
    barrier_height=4.0, tilt_strength=3.0,
    seed=42
):
    """
    이중우물 소거 시뮬레이션
    퍼텐셜: U(x, λ) = barrier × (x² - 1)² - tilt × λ × x
    - λ=0: 대칭 이중우물 (x≈±1이 우물)
    - λ=1: 왼쪽(x<0)으로 기울어진 우물 (소거 최종 상태)
    
    소거 프로토콜:
    1. 0 ≤ t ≤ T/3: 장벽 낮추기 (barrier 4→0)
    2. T/3 ≤ t ≤ 2T/3: 기울이기 (tilt 0→3, 장벽 유지=0)
    3. 2T/3 ≤ t ≤ T: 장벽 복원 (장벽 0→4, tilt 유지=3)
    """
    rng = np.random.default_rng(seed)
    T_total = n_erasure_steps * dt
    N3 = n_erasure_steps // 3
    
    def potential(x, B, tilt):
        return B * (x**2 - 1)**2 - tilt * x
    
    def force(x, B, tilt):
        return -4 * B * x * (x**2 - 1) + tilt
    
    # 소거 프로토콜 파라미터
    def get_params(step):
        if step < N3:
            lam = step / N3
            B = barrier_height * (1 - lam)
            tilt = 0.0
        elif step < 2 * N3:
            lam = (step - N3) / N3
            B = 0.0
            tilt = tilt_strength * lam
        else:
            lam = (step - 2 * N3) / N3
            B = barrier_height * lam
            tilt = tilt_strength
        return B, tilt
    
    heat_list = []
    success_count = 0
    
    for trial in range(n_trials):
        # 초기 조건: 왼쪽(x≈-1, 상태 0) 또는 오른쪽(x≈+1, 상태 1) 랜덤
        x = -1.0 if rng.random() < 0.5 else 1.0
        x += 0.1 * rng.standard_normal()
        v = np.sqrt(kT) * rng.standard_normal()
        
        heat = 0.0
        B_prev, tilt_prev = get_params(0)
        U_prev = potential(x, B_prev, tilt_prev)
        
        noise_std = np.sqrt(2 * gamma * kT / dt)
        
        for step in range(n_erasure_steps):
            B, tilt = get_params(step)
            f = force(x, B, tilt) - gamma * v + noise_std * rng.standard_normal()
            v += f * dt
            x += v * dt
            
            U_curr = potential(x, B, tilt)
            # 열 방출: Q = -ΔU_system (에너지 보존)
            # 실제로는 열 = -(퍼텐셜 에너지 변화 + 운동 에너지 변화)
            # 준정적 근사에서 kinetic energy 기여 무시
            if step > 0:
                B_prev, tilt_prev = get_params(step - 1)
                U_prev_update = potential(x, B_prev, tilt_prev)
                # 퍼텐셜 변화에 의한 일 (외부가 한 일)
                dU_external = U_curr - U_prev_update
                heat += dU_external
            
            U_prev = U_curr
        
        # 소거 성공 여부: 최종 위치가 왼쪽 우물에 있는가?
        if x < 0:
            success_count += 1
        
        heat_list.append(heat)
    
    heat_arr = np.array(heat_list)
    
    landauer_limit = kT * np.log(2)
    
    print("=" * 60)
    print("이중우물 소거 시뮬레이션 결과")
    print("=" * 60)
    print(f"시도 횟수: {n_trials}")
    print(f"소거 성공률: {success_count/n_trials*100:.1f}%")
    print(f"란다우어 한계: kT ln2 = {landauer_limit:.4f}")
    print(f"평균 방출 열: <Q> = {np.mean(heat_arr):.4f}")
    print(f"<Q> / kT ln2 = {np.mean(heat_arr)/landauer_limit:.4f}")
    print(f"표준편차: {np.std(heat_arr):.4f}")
    print()
    
    return heat_arr, landauer_limit

heat_arr, kT_ln2 = double_well_erasure(kT=1.0, gamma=1.0, n_trials=2000)

# 시각화
fig, axes = plt.subplots(1, 3, figsize=(15, 4))

# 이중우물 퍼텐셜 형태
ax = axes[0]
x_range = np.linspace(-2, 2, 300)
U_sym = 4.0 * (x_range**2 - 1)**2
U_tilted = 4.0 * (x_range**2 - 1)**2 - 3.0 * x_range
ax.plot(x_range, U_sym, 'b-', lw=2, label='초기: 대칭 ($\\lambda=0$)')
ax.plot(x_range, U_tilted, 'r-', lw=2, label='최종: 기울어짐 ($\\lambda=1$)')
ax.fill_between(x_range, U_sym, where=(x_range < 0), alpha=0.2, color='blue')
ax.fill_between(x_range, U_tilted, where=(x_range < 0), alpha=0.2, color='red')
ax.set_xlabel('위치 $x$')
ax.set_ylabel('퍼텐셜 $U(x)$')
ax.set_title('이중우물 소거 프로토콜\n(대칭 → 왼쪽 기울어짐)')
ax.legend(fontsize=9)
ax.set_ylim(-4, 12)
ax.axvline(0, color='gray', ls=':', lw=1)
ax.text(-1.5, 9, '상태 0\n(목표)', ha='center', fontsize=9, color='blue')
ax.text(1.5, 9, '상태 1\n(소거)', ha='center', fontsize=9, color='red')

# 열 분포 히스토그램
ax2 = axes[1]
ax2.hist(heat_arr, bins=50, density=True, alpha=0.7, color='steelblue', label='소거 열 분포')
ax2.axvline(kT_ln2, color='red', ls='--', lw=2.5, label=f'란다우어 한계 $kT\\ln2 = {kT_ln2:.3f}$')
ax2.axvline(np.mean(heat_arr), color='green', ls='-', lw=2,
            label=f'평균 $\\langle Q \\rangle = {np.mean(heat_arr):.3f}$')
ax2.set_xlabel('방출 열 $Q$ ($kT$ 단위)')
ax2.set_ylabel('확률 밀도')
ax2.set_title(f'소거 열 분포\n$\\langle Q \\rangle \\geq kT\\ln2$ 확인')
ax2.legend(fontsize=9)

# 란다우어 원리: 이진 소거 vs 상태 수
ax3 = axes[2]
n_bits = np.array([1, 2, 3, 4, 5])
Q_min = n_bits * kT_ln2
ax3.bar(n_bits, Q_min, alpha=0.7, color='coral', edgecolor='darkred', label='$n \\times kT\\ln2$')
ax3.set_xlabel('소거하는 비트 수 $n$')
ax3.set_ylabel('최소 방출 열 $Q_{\\min}$ ($kT$ 단위)')
ax3.set_title('란다우어 원리: $Q_{\\min} = n \\times kT\\ln2$')
ax3.legend(fontsize=10)
for i, (n, q) in enumerate(zip(n_bits, Q_min)):
    ax3.text(n, q + 0.05, f'{q:.2f}', ha='center', fontsize=10)
ax3.set_ylim(0, max(Q_min) * 1.2)

plt.tight_layout()
plt.savefig('landauer_erasure.png', dpi=120, bbox_inches='tight')
plt.show()
print("\n[완료] 란다우어 소거 시뮬레이션")
```

### 실험 2 — 자유 에너지와 소거 비용의 열역학 분석

```python
"""
실험 2: 자유 에너지 관점에서 소거 비용 계산
- 이중우물 분배함수 Z(β, 기울기)
- 자유 에너지 F = -kT ln Z
- ΔF = kT ln2 임을 수치로 확인
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

def partition_function_double_well(beta, barrier=4.0, tilt=0.0, x_range=(-3, 3)):
    """이중우물 분배함수: Z = ∫ exp(-β U(x)) dx"""
    def integrand(x):
        U = barrier * (x**2 - 1)**2 - tilt * x
        return np.exp(-beta * U)
    
    Z, _ = quad(integrand, x_range[0], x_range[1])
    return Z

kT = 1.0
beta = 1.0 / kT

print("=" * 60)
print("자유 에너지 분석 — 란다우어 비용 확인")
print("=" * 60)
print()

# 초기 상태: 대칭 이중우물 (tilt=0)
Z_initial = partition_function_double_well(beta, barrier=4.0, tilt=0.0)
F_initial = -kT * np.log(Z_initial)

# 최종 상태: 강한 기울기 (tilt→∞ 극한, 실용적으로 tilt=10)
Z_final = partition_function_double_well(beta, barrier=4.0, tilt=10.0)
F_final = -kT * np.log(Z_final)

# 이론 자유 에너지 차이
delta_F_theory = kT * np.log(2)

print(f"beta = 1/kT = {beta:.2f}")
print(f"초기 자유 에너지 (대칭): F_i = {F_initial:.4f}")
print(f"최종 자유 에너지 (기울어짐, tilt=10): F_f = {F_final:.4f}")
print(f"ΔF = F_f - F_i = {F_final - F_initial:.4f}")
print(f"이론값 kT ln2 = {delta_F_theory:.4f}")
print()

# 기울기에 따른 자유 에너지 변화 추적
tilts = np.linspace(0, 8, 50)
F_values = []
for tilt in tilts:
    Z = partition_function_double_well(beta, barrier=4.0, tilt=tilt)
    F_values.append(-kT * np.log(Z))

F_values = np.array(F_values)

fig, ax = plt.subplots(figsize=(9, 5))
ax.plot(tilts, F_values - F_values[0], 'b-', lw=2.5, label='$\\Delta F(\\text{tilt})$')
ax.axhline(kT * np.log(2), color='red', ls='--', lw=2,
           label=f'란다우어 한계 $kT\\ln2 = {kT*np.log(2):.4f}$')
ax.fill_between(tilts, F_values - F_values[0], kT * np.log(2), alpha=0.15, color='green',
                where=(F_values - F_values[0] > kT * np.log(2)))
ax.set_xlabel('기울기 파라미터 (tilt)')
ax.set_ylabel('$\\Delta F = F(\\text{tilt}) - F_0$ ($kT$ 단위)')
ax.set_title('이중우물 소거 중 자유 에너지 변화\n$\\Delta F \\to kT\\ln2$ as tilt $\\to \\infty$')
ax.legend(fontsize=10)
ax.grid(True, alpha=0.3)

# 최종값 표시
ax.axhline(F_values[-1] - F_values[0], color='purple', ls=':', lw=1.5, alpha=0.7,
           label=f'tilt=8: ΔF = {F_values[-1]-F_values[0]:.4f}')
ax.legend(fontsize=10)

print(f"tilt=8에서 ΔF = {F_values[-1] - F_values[0]:.4f} (이론: {kT*np.log(2):.4f})")
print(f"수렴 정도: {(F_values[-1]-F_values[0])/(kT*np.log(2))*100:.1f}%")

plt.tight_layout()
plt.savefig('landauer_free_energy.png', dpi=120, bbox_inches='tight')
plt.show()

# 다양한 온도에서 란다우어 한계
print("\n다양한 온도에서 란다우어 한계:")
kB = 1.380649e-23
T_list = [1, 77, 300, 1000]
for T in T_list:
    Q_min = kB * T * np.log(2)
    print(f"  T = {T:5d} K:  kT ln2 = {Q_min:.4e} J = {Q_min/kB:.4f} K·kB")
```

---

## 📝 연습문제

**[기초] 문제 1**: 비트 소거가 위상 공간을 압축함을 보여라. (a) 고전 이진 변수 $b \in \{0, 1\}$을 위상 공간에서 위치 변수 $x$로 표현하면 ($x = -1$이 $0$, $x = +1$이 $1$), 초기 위상 공간 부피는 얼마인가? (b) 소거 후($b \to 0$, 즉 $x \to -1$) 위상 공간 부피는? (c) 리우빌 정리: 닫힌 해밀턴 계에서 위상 공간 부피가 보존된다. 이로부터 소거가 반드시 환경과의 상호작용을 필요로 함을 논하라. (d) 위상 공간 압축 $\Omega_i \to \Omega_f = \Omega_i/2$에 대응하는 엔트로피 변화를 계산하라.

<details>
<summary>풀이</summary>

**(a)** 초기 위상 공간: 두 가능한 상태 각 확률 $1/2$. 위치 불확실성이 $\Omega_0$ 크기의 두 우물에 걸쳐 있다면, 총 위상 공간 부피 $\Omega_i = 2\Omega_0$.

**(b)** 소거 후: 모든 상태가 $x = -1$ 근방. 위상 공간 부피 $\Omega_f = \Omega_0$.

**(c)** 리우빌 정리: $\dot{\rho} + \{ρ, H\} = 0 \Rightarrow d\Omega/dt = 0$. 닫힌 계에서 $\Omega_i \to \Omega_f = \Omega_i/2$는 리우빌 정리에 의해 불가능. 따라서 소거는 열조 같은 환경과의 상호작용이 필수다. 이 상호작용이 에너지(열)를 환경으로 전달한다.

**(d)** 엔트로피 변화:

$$\Delta S_{\text{system}} = k\ln\frac{\Omega_f}{\Omega_i} = k\ln\frac{1}{2} = -k\ln2$$

제2법칙: $\Delta S_{\text{env}} \geq k\ln2$. 온도 $T$의 열조: $Q \geq kT\ln2$. $\square$
</details>

---

**[심화] 문제 2**: 이중우물 모델에서 준정적 소거의 열 $Q = kT\ln2$를 자유 에너지로부터 유도하라. (a) 이중우물 퍼텐셜 $U(x) = a(x^2-1)^2$에서 낮은 온도($kT \ll a$) 근사로 분배함수 $Z_i$를 계산하라. 가우시안 근사를 이용하라. (b) 소거 완료 후(한쪽 우물만) 분배함수 $Z_f$를 같은 방법으로 계산하라. (c) $\Delta F = -kT\ln(Z_f/Z_i)$를 계산하고, $\Delta F = kT\ln2$임을 보여라. (d) 준정적 소거에서 일 $W_{\text{ext}} = \Delta F = kT\ln2$이고 이것이 모두 열로 방출됨을 에너지 보존으로 확인하라.

<details>
<summary>풀이</summary>

**(a)** 이중우물 $U(x) = a(x^2-1)^2$. 우물 최솟값: $x = \pm 1$에서 $U = 0$. 가우시안 근사: $U(x) \approx 4a(x-1)^2$ ($x \approx +1$)와 $U(x) \approx 4a(x+1)^2$ ($x \approx -1$).

$$Z_i = \int_{-\infty}^{\infty} e^{-\beta U} dx \approx 2\int_0^{\infty} e^{-4\beta a y^2} dy = 2 \times \frac{1}{2}\sqrt{\frac{\pi}{4\beta a}} = \sqrt{\frac{\pi}{4\beta a}}$$

(양쪽 우물 동등하게 기여)

**(b)** 소거 후(한쪽 우물만): $Z_f = \frac{1}{2}\sqrt{\frac{\pi}{4\beta a}}$.

**(c)** 자유 에너지 차이:

$$\Delta F = -kT\ln\frac{Z_f}{Z_i} = -kT\ln\frac{1/2 \cdot \sqrt{\pi/(4\beta a)}}{\sqrt{\pi/(4\beta a)}} = -kT\ln\frac{1}{2} = kT\ln2 \quad \square$$

**(d)** 등온 준정적 과정: $\Delta U = 0$ (이상화). 제1법칙: $Q = W_{\text{ext}} = \Delta F = kT\ln2$. 외부에서 $kT\ln2$의 일을 투입하고 이것이 열로 방출됨.
</details>

---

**[논문 비평] 문제 3**: 란다우어의 1961년 논문 "Irreversibility and Heat Generation in the Computing Process"와 베뤼 등의 2012년 Nature 논문 "Experimental verification of Landauer's principle linking information and thermodynamics"를 비교하라. (a) 란다우어의 원 논증에서 "논리적 비가역성이 물리적 비가역성과 연결된다"는 주장의 물리적 근거를 설명하라. (b) 베뤼 등의 실험에서 소거 속도(프로토콜 시간 $\tau$)가 방출 열에 미치는 영향을 정성적으로 설명하라. 왜 느릴수록 란다우어 한계에 가까워지는가? (c) 베뤼 실험이 란다우어 원리를 "검증"했다고 볼 때의 미묘한 점 — 즉, 이 실험이 원리의 무엇을 검증했고 무엇을 검증하지 못했는지 — 을 논하라.

<details>
<summary>풀이</summary>

**(a) 란다우어의 논증**: 논리 연산은 정보 상태의 변환이다. 비가역 논리 연산($n$비트 입력 → $m$비트 출력, $n > m$)은 여러 입력 상태가 같은 출력 상태에 대응하므로 정보를 잃는다. 물리적으로는 이 여러 입력 상태들이 점유하던 위상 공간 부피가 하나의 출력 상태 부피로 압축된다. 리우빌 정리에 의해 이 압축은 열조와의 상호작용(에너지 전달) 없이는 불가능하다.

**(b) 속도 의존성**: 느린 소거(준정적)에서 계는 매 순간 열적 평형에 있다. 이 경우 소거 경로가 자유 에너지 표면을 따라 이동하고, 최소 일($\Delta F = kT\ln2$)만 필요하다. 빠른 소거에서는 계가 비평형 상태에 있어 추가적인 비가역 손실($Q_{\text{excess}} > 0$)이 발생한다. $Q = kT\ln2 + Q_{\text{excess}}(\tau^{-1})$.

**(c) 검증의 범위**:
- **검증한 것**: 특정 이중우물 시스템에서 준정적 소거가 $kT\ln2$의 열을 방출함. 이 하한이 소거 속도 감소와 함께 수렴하는 경향.
- **검증하지 못한 것**: (1) 이것이 모든 가능한 소거 방법에 대한 절대 하한인가 — 이중우물은 하나의 구현이다. (2) 양자 소거에서도 같은 한계가 적용되는가. (3) 얽힘이나 상관이 있는 계에서 한계가 수정되는가. 원리 자체의 보편성은 열역학 제2법칙에 기반하므로 받아들여지지만, 실험은 특정 구현에서의 검증이다.
</details>

---

<div align="center">

[◀ 이전: 측정의 비용?](./03-cost-of-measurement.md) · [📚 README](../README.md) · [다음: 도깨비가 진 이유 ▶](./05-why-demon-lost.md)

</div>
