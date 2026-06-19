# 계산의 열역학

> **"계산에도 에너지가 든다"고 생각하는 것과, AND 게이트가 kT ln 2의 열을 낼 수밖에 없고 가역 게이트는 원리상 0인 이유를 란다우어–베넷 논리로 직접 유도하는 것은 다르다.**

---

## 🎯 핵심 질문

AND 게이트 하나는 왜 필연적으로 열을 발생시키는가? 2비트 입력을 1비트 출력으로 압축하면, 사라진 1비트의 정보는 어디로 가는가? 거꾸로, 출력만 보고 입력을 복원할 수 없는 논리 연산을 **비가역 연산**이라 부를 때, 이것이 열역학적 비용과 정확히 어떻게 연결되는가? 그리고 베넷(Bennett)이 보인 것처럼, 모든 계산을 원리상 가역으로 재설계하면 에너지 소비를 0으로 만들 수 있는가?

이 문서는 계산의 열역학적 하한을 제1원리에서 유도하고, 비가역 게이트의 비용이 정확히 $kT \ln 2$/비트임을 보인다.

---

## 🌍 어디서 나타나나

- **현대 프로세서**: 인텔 Core, Apple M 시리즈 — 게이트당 전환 에너지가 란다우어 한계의 $10^5$배 이상. 발열의 근원
- **데이터센터**: 전 세계 전력 소비의 1–2%. AI 추론 연산의 에너지 비용이 직접 이 한계에서 출발 (→ IQ AI Lab)
- **양자 컴퓨터**: 유니터리 연산은 본질적으로 가역. 양자 게이트가 고전 비가역 게이트보다 원리상 유리한 이유
- **뇌**: 뉴런 스파이크 하나 $\sim 10^{-12}$ J. 란다우어 한계 $\sim 10^{-21}$ J의 $10^9$배 — 생물도 한계까지는 멀다
- **DNA 복제**: 효소가 촉매하는 DNA 중합효소의 오류 교정 — 비가역 삭제를 수행할 때마다 $kT \ln 2$ 이상의 열

---

## 🔍 직관의 함정

**함정 1 — "모든 계산에는 에너지가 든다"**: 가역 계산은 원리상 0 에너지로 수행 가능하다. 비용은 계산 자체가 아니라 **비가역성**에서 온다.

**함정 2 — "메모리 읽기는 공짜지만 쓰기는 비싸다"**: 쓰기 자체가 아니라 **이전 상태를 지우는 것**이 비싸다. 새 정보를 쓰기 전에 기존 비트를 0으로 초기화하는 ERASE 연산이 란다우어 비용의 원인이다.

**함정 3 — "AND 게이트는 논리 연산이지 열역학이 아니다"**: AND 게이트는 (0,0)→0, (0,1)→0, (1,0)→0, (1,1)→1 의 4→2 상태 압축이다. 이 비가역성이 정보 1비트 손실을 만들고, 그 비트는 열로 변환된다.

**함정 4 — "가역 컴퓨터는 이론일 뿐"**: 베넷(1973)은 어떤 비가역 회로도 가역 회로로 시뮬레이션 할 수 있음을 구성적으로 보였다. 실제 가역 게이트(토폴리 게이트, 프레드킨 게이트)가 존재한다.

---

## ⚙️ 제1원리 유도

### 유도 1 — 비가역 연산의 엔트로피 비용

**설정**: 계산 장치(비트 레지스터)를 열원과 접촉한 계로 본다. 온도 $T$, 볼츠만 상수 $k$. 논리 연산 하나가 입력 공간 $\mathcal{X}$를 출력 공간 $\mathcal{Y}$로 사상한다.

**열역학 제2법칙(클라우지우스 부등식)**:

$$\Delta S_{\text{universe}} = \Delta S_{\text{system}} + \Delta S_{\text{reservoir}} \geq 0$$

열원으로 방출된 열 $Q_{\text{released}} \geq 0$에 대해:

$$\Delta S_{\text{reservoir}} = \frac{Q_{\text{released}}}{T}$$

**시스템의 엔트로피 변화**: 비트 레지스터가 초기에 $n$가지 동등한 상태를 가질 때, 볼츠만:

$$S_{\text{initial}} = k \ln n$$

비가역 연산이 $n$개 상태를 $m < n$개 상태로 줄이면:

$$S_{\text{final}} = k \ln m, \qquad \Delta S_{\text{system}} = k \ln m - k \ln n = -k \ln \frac{n}{m}$$

제2법칙 적용:

$$-k \ln \frac{n}{m} + \frac{Q_{\text{released}}}{T} \geq 0$$

$$\boxed{Q_{\text{released}} \geq kT \ln \frac{n}{m}}$$

**1비트 소거 ($n=2, m=1$)**:

$$Q_{\text{erase}} \geq kT \ln 2$$

이것이 **란다우어 한계**다. $\square$

### 유도 2 — AND 게이트의 열역학적 비용

AND 게이트의 진리표:

| 입력 $(x_1, x_2)$ | 출력 $y$ |
|:-:|:-:|
| (0, 0) | 0 |
| (0, 1) | 0 |
| (1, 0) | 0 |
| (1, 1) | 1 |

입력이 동등 확률 분포: 각 4가지 상태에 확률 $1/4$.

출력 0이 나오면 3가지 입력 중 하나 → 출력 1이 나오면 1가지 입력.

섀넌 엔트로피 계산:

$$H_{\text{input}} = \log_2 4 = 2 \text{ bits}$$

$$H_{\text{output}} = -\frac{3}{4}\log_2\frac{3}{4} - \frac{1}{4}\log_2\frac{1}{4} = \frac{3}{4}\log_2\frac{4}{3} + \frac{1}{4}\cdot2 \approx 0.811 \text{ bits}$$

정보 손실: $\Delta H = 2 - 0.811 = 1.189$ bits.

더 단순하게, 조건부 엔트로피로:

$$H(\text{input} | \text{output}) = \frac{3}{4} H\left(\frac{1}{3}, \frac{1}{3}, \frac{1}{3}\right) + \frac{1}{4} \cdot 0 = \frac{3}{4} \log_2 3 \approx 1.189 \text{ bits}$$

이 손실된 정보가 열로 변환:

$$Q_{\text{AND}} \geq kT \ln 2 \times 1.189 \approx 1.189 \, kT \ln 2$$

균등 분포 가정에서. 최악의 경우(1비트 ERASE를 포함하는 것으로 회로를 분해)는 문맥에 따라 다르지만 **하한은 $kT \ln 2$/비트 당**으로 일반화된다. $\square$

### 유도 3 — 베넷의 가역 계산: 비용 = 0

**핵심 아이디어**: 비가역 함수 $f: \mathcal{X} \to \mathcal{Y}$를 가역 함수로 만들려면 입력을 함께 보존하면 된다.

가역 게이트 구성:

$$U_f : (x, 0) \mapsto (x, f(x))$$

여기서 $x$를 보조 레지스터에 유지한다. 이 변환은 전단사(bijective)이므로 가역이고, 엔트로피 변화 $\Delta S_{\text{system}} = 0$, 따라서 $Q_{\text{released}} \geq 0$만 요구 — 사실상 준정적 극한에서 $Q = 0$.

**베넷의 3단계 프로토콜** (1973):

1. 가역 회로 $U_f$로 $(x, 0, 0) \to (x, f(x), \text{garbage})$ 계산
2. 출력 $f(x)$를 별도 레지스터에 COPY (COPY는 가역)
3. $U_f^{-1}$로 되돌리기: $(x, f(x), \text{garbage}) \to (x, 0, 0)$

단계 3에서 입력과 가비지 비트가 원래 상태로 복원된다. 전체 과정은 가역이고, 결과 레지스터에 $f(x)$만 남는다.

**에너지 비용**: 각 단계는 가역이므로 이상적 극한에서 소산 = 0.

$$Q_{\text{Bennett}} = 0 \quad \text{(이상적 준정적 극한)}$$

결론: **비가역 게이트(ERASE, AND)만 $kT \ln 2$/비트의 비용을 낸다. 가역 게이트(CNOT, 토폴리)는 원리상 0.** $\square$

### 유도 4 — 계산의 에너지 하한 공식

$n$번의 논리 비가역 연산(각각 $\Delta S_i$의 엔트로피 손실)을 수행하는 프로그램의 총 에너지 하한:

$$E_{\text{min}} = T \sum_{i=1}^{n} \Delta S_i = kT \sum_{i=1}^{n} \ln \frac{|\mathcal{X}_i|}{|\mathcal{Y}_i|}$$

특히 모든 연산이 1비트 소거이면:

$$\boxed{E_{\text{min}} = n_{\text{erase}} \cdot kT \ln 2}$$

여기서 $n_{\text{erase}}$는 ERASE(비트 리셋) 횟수. 가역적으로 재구성하면 $n_{\text{erase}} = 0 \Rightarrow E_{\text{min}} = 0$. $\square$

---

## 🧪 실험·관측 증거

**베넷(1973) — 가역 유니버설 컴퓨터**: 이론적 구성. 튜링 머신의 모든 비가역 단계를 가역 버전으로 대체할 수 있음을 증명. 계산의 에너지 하한이 가역성에 달려 있음을 확립.

**플레밍·톰슨(1993) — CMOS 트랜지스터 전환 에너지**: 90nm 공정 게이트 하나에서 전환당 $\sim 10^{-17}$ J. 란다우어 한계($kT \ln 2 \approx 2.8 \times 10^{-21}$ J, 상온)보다 $\sim 10^4$배 높다.

**베루트 외 (Bérut et al., *Nature* 2012)**: 마이크로미터 크기의 콜로이드 입자를 이중우물 퍼텐셜에 가두고, 레이저 트랩으로 1비트 소거를 수행하여 방출 열이 $kT \ln 2$에 수렴함을 실험 확인 (→ 02-landauer-limit-in-practice.md에서 상세).

**파렛토 외 (Parrondo et al., *Nature Physics* 2015)**: 정보 열역학 종설 — 실라드 엔진, 란다우어 소거, 사가와-우에다 일반화를 단일 프레임워크로. 이 레포 Ch5 전체의 이론적 배경.

**가역 계산 프로토타입**: MIT 빌링턴·프랭크(1998), 단열 CMOS 설계. 완전 가역에는 못 미치지만 표준 CMOS 대비 에너지 소비 10–100배 감소 시연. (→ IQ AI Lab — AI 칩 에너지 비용)

---

## 🔬 경계

**경계 1 — 속도-에너지 트레이드오프**: 베넷의 가역 계산은 준정적(무한히 느린) 극한에서 $Q = 0$이다. 유한 속도 연산은 비가역 기여가 생긴다. 빠를수록 란다우어 한계에서 멀어진다.

**경계 2 — 양자 가역성**: 양자 게이트(유니터리)는 수학적으로 완전 가역. 그러나 **측정**이 비가역 단계를 도입한다. 양자 오류 수정은 비가역 시퀀드로(→ Ch6).

**경계 3 — 열적 요동**: 온도 $T$에서 $kT$는 0이 아니다. $T \to 0$ 극한에서 란다우어 한계가 사라지지만, 절대영도는 열역학 제3법칙에 의해 도달 불가.

**경계 4 — 가비지 비트의 메모리 비용**: 베넷 프로토콜은 가비지 비트를 저장한다. 메모리가 유한하면 가비지를 소거해야 하고, 소거 비용이 다시 발생한다. 시간-공간 트레이드오프.

**경계 5 — 열역학적 비용만이 아니다**: 실제 회로의 전력 소비는 정전용량 충방전($CV^2 f$), 누설 전류, 클록 배선 등 란다우어 한계와 무관한 요인이 지배한다. 현재는 한계의 $10^4$–$10^6$배.

---

## 🧬 횡단 원리

**란다우어-섀넌 이중성**: 정보 $\Delta H$의 손실 = 엔트로피 증가 = 열 방출. 섀넌 엔트로피(→ Ch3-01)가 열역학 엔트로피와 같은 단위($k$ 환산)로 연결된다.

**비가역성 = 열역학적 비용**: 제2법칙이 논리 함수의 전단사성을 요구한다. 전단사가 아닌 연산은 반드시 소산한다. 이것은 논리의 범주론적 구조와 열역학이 만나는 지점.

**계산 = 물리 과정**: 튜링 머신의 각 단계는 물리 계로 구현될 때 상태 공간을 변환한다. 물리 법칙이 계산 복잡도에 제약을 건다. "물리적으로 실현 가능한 계산"의 하한이 란다우어 비용이다.

**되먹임과의 연결**: 측정+되먹임 엔진(→ Ch5-03)에서 측정 정보가 일 추출 자원이 되고, 기억 소거가 그 대가다. 계산의 열역학이 정보 엔진을 포괄한다.

---

## 🪜 창발

**AI와 계산 에너지**: ChatGPT 하나의 추론에서 소비 전력 $\sim 1$ W · 수초 = $\sim$ 수 J. 처리하는 비트 연산 수 $\sim 10^{12}$. 연산당 $\sim 10^{-12}$ J. 란다우어 한계 $2.8 \times 10^{-21}$ J보다 $\sim 10^9$배. 미래 뉴로모픽·가역 컴퓨팅이 이 간격을 줄이는 방향 (→ IQ AI Lab).

**양자 컴퓨팅의 원리적 이점**: 양자 게이트의 유니터리성이 원리적 가역성을 보장. 그러나 측정과 오류 수정이 비가역 단계를 재도입한다. 양자 오류 수정의 열역학이 활발한 연구 분야(→ Ch6-05).

**DNA 나노 컴퓨팅**: 효소 반응을 논리 게이트로 — 생물의 계산이 란다우어 한계에 얼마나 가까운지는 오픈 문제. 생물 정보 처리의 에너지 효율 상한 탐색(→ L4 black holes: 최대 정보 밀도).

---

## 📐 예측·반증

1. **예측**: 어떤 물리 구현에서도, 1비트를 소거하면 적어도 $Q = kT \ln 2$의 열이 방출된다. 이 아래로 내려가는 실험이 없다 → **반증 가능한 란다우어 부등식**.

2. **예측**: 동일한 알고리즘을 가역 회로로 재구현하면 소산이 $\to 0$ (이상적 극한). 단열 CMOS, 가역 논리 게이트의 에너지 소비가 표준 CMOS보다 낮아야 한다 → **측정 가능**.

3. **예측**: 비가역 연산 수 $n_{\text{erase}}$에 비례하는 에너지 하한 $E \geq n_{\text{erase}} \cdot kT \ln 2$ — 회로 비가역성을 정량화하면 발열 하한을 예측할 수 있다.

4. **반증 시도**: 2012년 베루트 실험 이전, 일부 연구자들은 란다우어 한계가 실험적으로 도달 불가능한 이론적 하한이라 주장. 베루트 실험이 $kT \ln 2$ 수렴을 확인하며 반박.

---

## 🤔 다음 질문

- 상온에서 란다우어 한계는 $kT \ln 2 \approx 2.9 \times 10^{-21}$ J인데, 현대 칩은 얼마나 멀리 있는가? (→ [02-landauer-limit-in-practice.md](./02-landauer-limit-in-practice.md))
- 측정+되먹임으로 일을 뽑을 때, 상호정보가 어떻게 자원이 되는가? (→ [03-feedback-information-engine.md](./03-feedback-information-engine.md))
- 야르진스키 등식이 란다우어 한계를 어떻게 포함하는가? (→ [04-fluctuation-theorems-information.md](./04-fluctuation-theorems-information.md))

---

🧩 **Principle** — 비가역 논리 연산은 정보를 소거하고, 소거된 $\Delta H$ 비트는 $kT \ln(\cdot)$의 열로 변환된다. 가역 연산은 원리상 소산이 없다. 계산의 열역학적 하한은 $E_{\min} = n_{\text{erase}} \cdot kT \ln 2$.

🔬 **Boundary** — 준정적 가역 극한에서만 $Q \to 0$. 유한 속도, 유한 메모리, 열적 요동, 양자 측정은 모두 추가 비용을 낸다. 현재 기술은 한계의 $10^4$–$10^6$배 위에 있다.

🪜 **Emergence** — AI 에너지 비용의 원리적 하한이 여기에서 나온다. 뉴로모픽·가역 컴퓨팅·양자 컴퓨팅이 이 한계에 접근하는 방향이다. 정보 처리의 물리적 비용이 란다우어–베켄슈타인–홀로그래피로 이어진다 (→ L4, L6).

---

### 실험 1 — 비가역 게이트의 정보 손실 정량화

```python
"""
실험 1: AND, OR, NAND 게이트의 정보 손실(비트) 계산
목표: 각 비가역 게이트가 몇 비트의 정보를 소거하는지 정량화
"""
import numpy as np

def gate_info_loss(gate_func, n_inputs=2):
    """
    n_inputs 비트 게이트의 정보 손실 계산
    gate_func: (x1, x2) -> y 함수
    """
    # 동등 확률 입력 분포
    n_states = 2**n_inputs
    p_input = 1.0 / n_states
    
    # 출력 분포 계산
    outputs = {}
    for i in range(n_states):
        bits = [(i >> j) & 1 for j in range(n_inputs)]
        y = gate_func(*bits)
        outputs[y] = outputs.get(y, 0) + p_input
    
    # 입력 엔트로피
    H_in = np.log2(n_states)
    
    # 출력 엔트로피
    H_out = -sum(p * np.log2(p) for p in outputs.values() if p > 0)
    
    # 조건부 엔트로피 H(input|output) = H_in - H_out + 여분 항
    # 직접 계산
    # 각 출력값에서 입력의 조건부 분포
    cond_entropy = 0.0
    for y_val, p_y in outputs.items():
        # 이 출력을 내는 입력들
        inputs_for_y = []
        for i in range(n_states):
            bits = [(i >> j) & 1 for j in range(n_inputs)]
            if gate_func(*bits) == y_val:
                inputs_for_y.append(i)
        
        n_y = len(inputs_for_y)
        if n_y > 1:
            H_cond_y = np.log2(n_y)
        else:
            H_cond_y = 0.0
        cond_entropy += p_y * H_cond_y
    
    info_loss_bits = cond_entropy  # H(X|Y) = H_in - I(X;Y) = 정보 손실
    info_loss_kTln2 = info_loss_bits * np.log(2)  # kT 단위로
    
    return H_in, H_out, info_loss_bits, info_loss_kTln2

# 게이트 정의
gates = {
    'AND':  lambda x1, x2: x1 & x2,
    'OR':   lambda x1, x2: x1 | x2,
    'NAND': lambda x1, x2: 1 - (x1 & x2),
    'XOR':  lambda x1, x2: x1 ^ x2,
    'COPY': lambda x1, x2: x1,   # 비가역: x2 정보 손실
}

print("=" * 65)
print(f"{'게이트':<8} {'H_in':>8} {'H_out':>8} {'손실(bits)':>12} {'손실(kTln2)':>14}")
print("-" * 65)

kT = 1.0  # kT = 1 단위
for name, func in gates.items():
    H_in, H_out, loss_bits, loss_kTln2 = gate_info_loss(func)
    Q_min = loss_kTln2 * kT
    print(f"{name:<8} {H_in:>8.3f} {H_out:>8.3f} {loss_bits:>12.4f} {loss_kTln2:>14.4f} [kT단위]")

print("=" * 65)

# ERASE 게이트 (1비트 → 0): 가장 순수한 란다우어 소거
print("\n1비트 ERASE (1비트 → 고정 0):")
print(f"  정보 손실 = 1 비트 = 1 × ln2 [kT 단위] = kT ln2 [에너지]")
print(f"  상온 kT = {1.381e-23 * 298:.3e} J")
print(f"  Q_Landauer = kT ln2 = {1.381e-23 * 298 * np.log(2):.3e} J")

# 가역 게이트 예시: CNOT (제어-NOT)
print("\n가역 게이트 CNOT (제어-NOT):")
print("  (x1, x2) -> (x1, x1 XOR x2)  — 전단사, 정보 손실 = 0 bits")
n = 4
# CNOT 전사성 확인
cnot_map = {(x1, x2): (x1, x1^x2) for x1 in [0,1] for x2 in [0,1]}
is_bijective = len(set(cnot_map.values())) == n
print(f"  전단사 여부: {is_bijective} → Q_min = 0 (이상적 극한)")
```

### 실험 2 — 베넷 가역 회로의 에너지 절감 추정

```python
"""
실험 2: 비가역 vs 가역 회로의 이론적 에너지 비교
목표: 주어진 알고리즘의 비가역 게이트 수를 줄이면 에너지가 어떻게 감소하는가
"""
import numpy as np
import matplotlib.pyplot as plt

# 파라미터
T = 298.0              # 상온 K
k_B = 1.381e-23        # 볼츠만 상수
kT = k_B * T
E_Landauer = kT * np.log(2)  # 1비트 소거 최소 에너지

# 현실적 비교: 64비트 정수 덧셈 (리플-캐리 가산기)
# 표준 비가역: AND, OR, XOR 게이트 사용
# 각 비트 자리: 3개 게이트, AND는 비가역 → 보수적으로 비트당 1 ERASE
n_bits = 64
n_erase_irreversible = n_bits  # 비가역 가산기: 비트당 약 1번 소거

# 가역 가산기 (베넷 방식): CNOT, 토폴리 게이트만 사용
n_erase_reversible = 0  # 이상적 가역 회로

E_irreversible = n_erase_irreversible * E_Landauer
E_reversible = n_erase_reversible * E_Landauer

print("64비트 가산기 에너지 하한 비교 (란다우어 한계):") 
print(f"  비가역 가산기: {n_erase_irreversible}번 소거")
print(f"    E_min = {E_irreversible:.3e} J (란다우어 한계)")
print(f"  가역 가산기 (베넷):  {n_erase_reversible}번 소거")
print(f"    E_min = {E_reversible:.3e} J (이상적 극한)")
print()

# 현실: 실제 칩에서의 에너지 vs 란다우어 한계
print("현실 칩 vs 란다우어 한계:")
chip_energy_per_op = {
    'Intel Core (현재)': 1e-15,   # J/게이트 (대략)
    '뉴로모픽 시냅스': 1e-18,      # J/시냅스 연산
    '실험적 단열 CMOS': 1e-19,    # J/op (최첨단)
    '란다우어 한계': E_Landauer,   # ~2.8e-21 J
}

print(f"\n{'구현':<25} {'에너지/op':>15} {'한계 대비':>15}")
print("-" * 55)
for name, E in chip_energy_per_op.items():
    ratio = E / E_Landauer
    print(f"{name:<25} {E:>15.2e} J {ratio:>14.1f}×")

# 시각화: 소거 횟수 vs 에너지 하한
fig, axes = plt.subplots(1, 2, figsize=(12, 5))

n_erase_range = np.arange(0, 1001, 10)
E_min_range = n_erase_range * E_Landauer

ax1 = axes[0]
ax1.plot(n_erase_range, E_min_range * 1e21, 'b-', linewidth=2, label=r'$E_{\min} = n_{\rm erase} \cdot kT\ln2$')
ax1.set_xlabel('소거 횟수 $n_{\\rm erase}$', fontsize=12)
ax1.set_ylabel('에너지 하한 [×10⁻²¹ J]', fontsize=12)
ax1.set_title('계산의 에너지 하한', fontsize=13)
ax1.legend()
ax1.grid(True, alpha=0.3)

# 스택 바: 다양한 구현의 에너지 비교 (log 스케일)
ax2 = axes[1]
names = list(chip_energy_per_op.keys())
energies = list(chip_energy_per_op.values())
colors = ['#e74c3c', '#f39c12', '#2ecc71', '#3498db']
bars = ax2.barh(names, [np.log10(e) for e in energies], color=colors, alpha=0.85)
ax2.set_xlabel('log₁₀(에너지/op) [J]', fontsize=12)
ax2.set_title('현실 vs 란다우어 한계', fontsize=13)
ax2.grid(True, alpha=0.3)
# 참조선: 란다우어 한계
ax2.axvline(np.log10(E_Landauer), color='black', linestyle='--', linewidth=2, label='란다우어 한계')
ax2.legend()

plt.tight_layout()
plt.savefig('thermodynamics_of_computation.png', dpi=150, bbox_inches='tight')
print("\n그림 저장: thermodynamics_of_computation.png")
plt.show()
```

---

## 📝 연습문제

**기초** — AND 게이트의 진리표를 이용해, 입력이 동등 확률 분포일 때 소거되는 정보량이 $\log_2 3 - \frac{1}{2}$ 비트임을 직접 계산하라. 이 값이 $kT \ln(3/\sqrt{2})$의 열 방출에 해당함을 보여라.

<details>
<summary>해설</summary>

AND 게이트: 입력 4가지에 각 확률 $1/4$.

출력 분포: $P(y=0) = 3/4$, $P(y=1) = 1/4$.

입력 엔트로피: $H_{\rm in} = \log_2 4 = 2$ bits.

출력 엔트로피: $H_{\rm out} = -\frac{3}{4}\log_2\frac{3}{4} - \frac{1}{4}\log_2\frac{1}{4} = \frac{3}{4}(\log_2 4 - \log_2 3) + \frac{1}{4} \cdot 2 = \frac{3}{4}(2 - \log_2 3) + \frac{1}{2}$.

정보 손실 = $H(X|Y)$:

출력 $y=0$일 때 입력은 $(0,0),(0,1),(1,0)$ 중 하나 → $H(X|y=0) = \log_2 3$.

출력 $y=1$일 때 입력은 $(1,1)$ 하나 → $H(X|y=1) = 0$.

$$H(X|Y) = \frac{3}{4}\log_2 3 + \frac{1}{4} \cdot 0 = \frac{3}{4}\log_2 3$$

이것이 정보 손실. 열 방출 하한:

$$Q \geq kT \cdot \frac{3}{4}\log_2 3 \cdot \ln 2 = kT \cdot \frac{3}{4} \ln 3$$

$= kT \ln 3^{3/4} = kT \ln(3\sqrt[4]{3}/3^{1/4})$. 확인: $\frac{3}{4}\ln 3 = \ln 3^{3/4}$. 따라서 $Q \geq kT \ln 3^{3/4}$. $\square$

</details>

---

**심화** — 베넷의 가역 계산 프로토콜을 적용할 때, 보조(가비지) 비트를 지우려면 결국 소거 비용이 발생한다는 주장이 있다. 이 주장의 어떤 부분이 맞고 어떤 부분이 틀린지 분석하라. 특히, 계산 결과를 보존하면서 가비지만 소거하는 것이 왜 가역적으로 가능한지 설명하라.

<details>
<summary>해설</summary>

**주장의 맞는 부분**: 가비지 비트를 표준 ERASE 연산으로 지우면 $kT \ln 2$/비트의 비용이 발생한다.

**주장의 틀린 부분**: 베넷 프로토콜은 ERASE를 사용하지 않는다. 3단계 프로토콜:

1. $U_f$: $(x, 0, 0) \to (x, f(x), G)$ — 가역 (가비지 $G$ 발생)
2. COPY: 결과 $f(x)$를 별도 레지스터 $R$에 복사: $(x, f(x), G, 0) \to (x, f(x), G, f(x))$. COPY는 가역 (CNOT으로 구현).
3. $U_f^{-1}$: $(x, f(x), G) \to (x, 0, 0)$ — 가역 역연산. 가비지가 원래 상태(0)로 돌아온다.

최종 상태: $(x, 0, 0, f(x))$ — 가비지 비트는 0으로 복원(ERASE 없이), 결과 $f(x)$는 레지스터 $R$에 보존.

**왜 가능한가**: 가비지가 원래 0이었고, $U_f$와 $U_f^{-1}$ 모두 가역이므로 $(x, f(x), G) \to (x, 0, 0)$은 합법적 가역 연산이다. 이는 ERASE(비트를 특정 값으로 강제 설정)와 다르다: 여기서는 출력 $f(x)$를 보조로 사용해 정확히 역변환한다.

핵심: **COPY는 가역이고 ERASE는 비가역이다.** COPY $(0 \to f(x))$는 (제어 비트, 타겟) = $(f(x), 0) \to (f(x), f(x))$ 즉 CNOT이고 전단사다. $\square$

</details>

---

**논문 비평** — Bennett(1982) "The Thermodynamics of Computation — a Review"는 가역 컴퓨터가 에너지 소비를 0으로 만들 수 있다고 주장한다. 그러나 이 주장에는 물리적으로 달성 불가능한 전제들이 있다. 논문의 핵심 전제 세 가지를 나열하고, 각 전제가 실제 물리에서 어떻게 깨지는지 분석하라. (힌트: 준정적 과정, 완전 절연, 유한 에너지 장벽)

<details>
<summary>해설</summary>

**전제 1 — 준정적(무한히 느린) 과정**: 베넷의 $Q \to 0$은 연산 속도 $\to 0$ 극한이다. 실제로는 유한 시간 $\tau$에 수행할 때 비평형 소산이 추가된다. 확률 열역학에 의해 $\langle Q \rangle \geq kT \ln 2 + \langle W_{\rm diss} \rangle$, $W_{\rm diss} > 0$ (유한 속도에서). 따라서 실제 에너지 비용은 항상 0보다 크다.

**전제 2 — 완전 열적 절연 불가**: 가역 게이트가 완벽히 열원과 분리되어야 한다. 실제로는 어떤 계도 완전히 절연되지 않는다. 열 누출이 발생하면 가역성이 깨진다.

**전제 3 — 유한 에너지 장벽과 열 요동**: 두 논리 상태 $\{0, 1\}$를 구분하려면 장벽 $\Delta E \gg kT$ 가 필요하다. 그런데 에너지 장벽이 충분히 크면 상태 전환에 $\Delta E$의 에너지가 필요하다. 가역 연산이 에너지 0이라는 주장은 장벽을 무시한다. 반면 장벽을 낮추면 열 요동에 의한 오류 확률이 $e^{-\Delta E/kT}$로 증가한다. 에러-없는 동작과 에너지-0 동작은 동시에 달성될 수 없다.

**결론**: 베넷의 주장은 이론적으로는 정확하지만, 실제 물리에서 달성하기 위한 조건들 — 무한히 느린 속도, 완전 절연, 무한 에너지 장벽 — 은 열역학 법칙 범위 안에서 근사적으로만 가능하다. 논문의 가치는 에너지 하한이 $kT \ln 2$/비트 소거라는 원리를 확립한 것이지, 현실에서 0 에너지를 달성하라는 지침이 아니다. $\square$

</details>

---

<div align="center">

[◀ 이전: 도깨비가 진 이유](../ch4-maxwells-demon/05-why-demon-lost.md) · [📚 README](../README.md) · [다음: 란다우어 한계와 실제 ▶](./02-landauer-limit-in-practice.md)

</div>
