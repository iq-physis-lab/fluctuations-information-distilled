# 섀넌 엔트로피 — 정보를 비트로 재다

## 🎯 핵심 질문

**정보를 숫자 하나로 잴 수 있는가? 그 숫자는 무엇을 재는가?**

동전 한 번의 결과, 주사위 한 번의 눈, 날씨 예보의 강수 확률 — 이 모두가 "얼마나 불확실한가"라는 하나의 질문을 공유한다. Claude Shannon (1948)은 이 직관을 공리로부터 출발해 유일한 척도를 유도했다:

$$H = -\sum_{i=1}^{n} p_i \log_2 p_i \quad [\text{비트}]$$

왜 이 형태인가? 왜 로그인가? 왜 $-\sum p \log p$ 이외의 다른 함수는 안 되는가? 그리고 "정보"를 "줄어든 무지"로 정의할 때 이 식이 어떻게 자연스럽게 나타나는가 — 이것이 이 문서의 핵심 질문이다.

---

## 🌍 어디서 나타나나

**통신 공학.** 전화선에 초당 몇 비트까지 실어 보낼 수 있는가 — 섀넌의 채널 용량 $C = B \log_2(1 + S/N)$ 의 핵심에 $H$ 가 있다 (→ measurement-uncertainty).

**압축 알고리즘.** 허프만 코드, ZIP, JPEG, MP3 — 모두 $H$ 를 이론적 하한으로 삼는다. 평균 코드 길이 $\geq H$ (섀넌의 소스 코딩 정리).

**통계역학.** 깁스 엔트로피 $S_G = -k\sum p_i \ln p_i$ 와 섀넌 엔트로피는 상수 $k / \ln 2$ 의 차이만 있다. "무질서"가 아니라 **모르는 정도** — 이 해석이 Ch3 전체의 실마리다 (→ Ch3-02).

**생물 정보.** DNA 의 정보 용량, 신경 스파이크 열의 정보 전송률, 단백질 서열의 보존 정도 — 모두 $H$ 로 측정된다.

**머신러닝.** 교차 엔트로피 손실 함수 $L = -\sum p \log q$ 는 $H(p,q) = H(p) + D_\text{KL}(p\|q)$ 의 분해로 이해된다. 모형 $q$ 가 실제 분포 $p$ 에 얼마나 가까운지를 잰다.

---

## 🔍 직관의 함정

**함정 1: "정보 = 데이터 크기"**  
파일의 바이트 수는 정보가 아니다. 모든 비트가 1인 파일과 무작위 비트 파일이 같은 크기라도, 전자의 엔트로피는 0, 후자는 최대다. $H$ 는 불확실성의 양이지 저장 크기가 아니다.

**함정 2: "로그는 임의적이다"**  
로그는 임의 선택이 아니다. 섀넌의 공리(독립 사건의 정보는 더해진다, 즉 **가산성**)가 로그를 강제한다. 두 독립 사건 $(X, Y)$ 의 정보가 $h(p_X \cdot p_Y) = h(p_X) + h(p_Y)$ 를 만족하는 연속 함수는 $h(p) = -c \log p$ 뿐이다 (코시 함수 방정식).

**함정 3: "엔트로피는 시스템의 속성이다"**  
$H$ 는 시스템 자체가 아니라 **관찰자의 지식 상태**에 대한 서술이다. 같은 기체를 완전히 아는 관찰자에게는 $H=0$, 모르는 관찰자에게는 $H>0$. 이것이 섀넌과 통계역학이 통일되는 핵심 열쇠다 (→ Ch3-02).

**함정 4: "균등분포가 항상 최대 엔트로피다"**  
이산 유한 분포에서는 맞다. 그러나 연속 분포에서는 제약에 따라 달라진다: 분산을 고정하면 가우시안이 최대 엔트로피이고, 평균을 고정하면 지수 분포가 최대다 (→ Ch3-03 최대 엔트로피 원리).

---

## ⚙️ 제1원리 유도

### 유도 1: 섀넌 공리에서 $H = -\sum p_i \log_2 p_i$

**공리 (Shannon, 1948)**

$H$ 는 $n$ 개의 가능한 결과를 갖고 확률이 $\{p_1, \ldots, p_n\}$ 인 실험의 불확실성 척도다. 다음 세 공리를 요구한다:

**(A1) 연속성:** $H(p_1,\ldots,p_n)$ 는 각 $p_i$ 에 대해 연속이다.

**(A2) 균등분포 단조성:** 균등분포 $U_n$ (각 $p_i = 1/n$) 에서, $H(U_n)$ 은 $n$ 에 관해 단조증가한다. 경우의 수가 많을수록 더 불확실하다.

**(A3) 체인 규칙(합성 가산성):**
$$H(p_1,\ldots,p_n) = H(p_1+p_2,p_3,\ldots,p_n) + (p_1+p_2)\,H\!\left(\frac{p_1}{p_1+p_2},\frac{p_2}{p_1+p_2}\right)$$

두 사건을 먼저 묶고 그 안에서 다시 고를 때의 불확실성은, 처음부터 나눠서 잰 불확실성과 같아야 한다.

**단계 1: 균등분포에서 $h(n) \equiv H(U_n)$ 의 형태**

독립 실험 두 번의 결합은 $mn$ 개의 균등 결과를 가지므로:
$$h(mn) = h(m) + h(n)$$
이것이 코시 함수 방정식이다. (A1) 연속성 하에서 유일한 해는:
$$h(n) = c \log n, \quad c > 0$$
(A2) 에 의해 $c > 0$ 이어야 한다. 로그 밑을 2로 잡으면 $c = 1$, $h(n) = \log_2 n$ 으로 정규화된다.

**단계 2: 유리수 확률로 확장**

$p_i = n_i/N$ (유리수) 이고 $\sum n_i = N$ 이라 하자. $N$ 개의 균등 결과를 $n$ 묶음으로 나눈 뒤 (A3) 를 재귀적으로 적용하면:

$$H(U_N) = H(p_1,\ldots,p_n) + \sum_i p_i \, H(U_{n_i})$$

$$\log_2 N = H(p_1,\ldots,p_n) + \sum_i p_i \log_2 n_i$$

$$H(p_1,\ldots,p_n) = \log_2 N - \sum_i p_i \log_2 n_i = -\sum_i p_i \log_2\!\left(\frac{n_i}{N}\right) = -\sum_i p_i \log_2 p_i$$

**단계 3: 실수 확률로 확장**

유리수 확률이 모든 실수 확률 분포에서 조밀하므로 (A1) 연속성에 의해 유리수 결과가 모든 실수 확률로 연장된다.

**결론:**

$$\boxed{H(p_1,\ldots,p_n) = -\sum_{i=1}^{n} p_i \log_2 p_i}$$

이 형태만이 세 공리를 동시에 만족한다. $\square$

---

### 유도 2: 자기정보와 평균

**자기정보.** 사건 $i$ 가 일어났을 때 얻는 정보량:
$$I_i \equiv -\log_2 p_i \quad [\text{비트}]$$

직관: 확률 $p_i = 1/2$ 의 동전 앞면이 나왔다면 $I = 1$ 비트. 확률 $p_i = 1/2^{10}$ 의 희귀 사건이 나왔다면 $I = 10$ 비트. 드물수록 정보가 크다.

왜 로그인가? 독립 사건 두 개가 동시에 일어났을 때 정보는 더해져야 한다:
$$I(A \cap B) = I(A) + I(B) \iff -\log p(A\cap B) = -\log p(A) - \log p(B)$$
이것은 독립일 때 $p(A\cap B) = p(A)p(B)$ 이므로 자동으로 성립한다.

**섀넌 엔트로피 = 자기정보의 기댓값:**

$$H = \mathbb{E}[I_i] = \sum_i p_i (-\log_2 p_i) = -\sum_i p_i \log_2 p_i \quad \square$$

---

### 유도 3: 이진 엔트로피와 두 예시

**이진 엔트로피 함수.** 동전: $p_1 = p$, $p_2 = 1-p$:
$$h(p) \equiv -p\log_2 p - (1-p)\log_2(1-p)$$

- $p=0$ 또는 $p=1$ (확정): $h = 0$ — 불확실성 없음.
- $p = 1/2$ (완전히 모름): $h = 1$ 비트 — 최대.
- $h(p) = h(1-p)$ — 대칭.

**예시 1 — 주사위:** $n=6$, 균등분포:
$$H = \log_2 6 \approx 2.585 \text{ 비트}$$

**예시 2 — 편향 주사위:** $p_1 = 1/2$, $p_2=p_3=\ldots=p_6=1/10$:
$$H = -\frac{1}{2}\log_2\frac{1}{2} - 5\cdot\frac{1}{10}\log_2\frac{1}{10} \approx 0.5 + 1.661 = 2.161 \text{ 비트}$$

균등분포가 같은 $n$ 에서 항상 최대 엔트로피를 갖는다 (다음 명제).

---

### 명제: 이산 분포에서 균등분포가 최대 엔트로피

$n$ 개의 결과에 대해:
$$H(p_1,\ldots,p_n) \leq \log_2 n$$

등호는 $p_i = 1/n$ 일 때 성립.

**증명 (Jensen 부등식).** 로그는 순볼록 함수이므로:
$$H = -\sum_i p_i \log_2 p_i = \sum_i p_i \log_2 \frac{1}{p_i} \leq \log_2 \sum_i p_i \cdot \frac{1}{p_i} = \log_2 n \quad \square$$

---

### 유도 4: 소스 코딩 정리 (압축의 한계)

$n$ 개의 심볼을 독립적으로 방출하는 정보원의 평균 코드 길이 $L$ 에 대해:

$$H \leq L < H + 1$$

**하한 증명 (Kraft 부등식 + 크로스 엔트로피).**

임의 접두어 없는 이진 코드에서 평균 코드 길이:
$$L = \sum_i p_i \ell_i$$

크래프트 부등식: $\sum_i 2^{-\ell_i} \leq 1$.

Jensen 부등식으로:
$$L - H = \sum_i p_i \ell_i + \sum_i p_i \log_2 p_i = \sum_i p_i (\ell_i + \log_2 p_i) = \sum_i p_i \log_2\frac{p_i}{2^{-\ell_i}}$$

이것은 $D_\text{KL}(p \| 2^{-\ell_\cdot})$ (KL 다이버전스) 형태이고, 항상 $\geq 0$ 이다. 따라서:
$$L \geq H \quad \square$$

즉, 섀넌 엔트로피는 **무손실 압축의 이론적 하한**이다.

---

## 🧪 실험·관측 증거

**존재 증명 — 허프만 코드 (1952).** 영어 텍스트의 섀넌 엔트로피는 약 1.0~1.3 비트/문자 (문자 간 통계적 의존성 포함). 허프만 코드는 이 하한에 접근한다. ASCII 는 8 비트/문자이므로 약 6~8배의 압축이 가능하다.

**채널 용량 실험.** 가우시안 채널에서 $C = (1/2)\log_2(1 + S/N)$ 은 인터넷 모뎀 속도의 이론적 상한으로 실험적으로 검증된다 (Shannon–Hartley 정리).

**DNA 정보 밀도.** 네 종류의 염기 A/T/G/C 가 균등하면 $H = \log_2 4 = 2$ 비트/뉴클레오타이드. 실제 유전체에서 보존 서열의 엔트로피는 낮고 ($H \ll 2$), 무작위 서열은 $H \approx 2$ 에 가깝다. 이 차이가 진화적 선택압의 정보 척도다.

**신경 코드.** 단일 뉴런의 발화 패턴에서 초당 정보 전송률이 섀넌 엔트로피로 측정되며, 운동 피질 뉴런은 약 3–5 bit/spike 로 알려진다 (Rieke et al., 1997).

---

## 🔬 경계

**경계 1: 고전적 독립 가정.** $H$ 는 각 사건이 독립(또는 확률분포로 충분히 기술됨)임을 전제한다. 사건들 사이에 복잡한 의존성이 있을 때는 조건부 엔트로피 $H(X|Y)$, 연쇄 규칙, 또는 상호정보 $I(X;Y)$ 로 확장해야 한다 (→ Ch3-04).

**경계 2: 연속 분포.** 연속 확률변수의 미분 엔트로피:
$$h(X) = -\int p(x) \log p(x)\, dx$$
는 이산 엔트로피와 달리 음수가 될 수 있고, 좌표 변환에 의존한다. 절대적인 정보량이 아닌 **상대적 정보량** (KL 다이버전스) 이 더 적절하다.

**경계 3: 양자 정보.** 고전 섀넌 엔트로피는 양자 얽힘을 포착하지 못한다. 밀도 행렬 $\rho$ 에 대한 **폰 노이만 엔트로피**:
$$S_\text{vN} = -\text{Tr}(\rho \ln \rho)$$
가 양자 정보의 자연스러운 일반화다 (→ Ch6-03, L3 quantum-information).

**경계 4: 실제 정보원.** 언어, DNA, 신경 신호는 독립 심볼이 아니라 강한 시간적 상관이 있다. 진정한 섀넌 엔트로피는 $n \to \infty$ 극한의 $H_n / n$ 으로, 실제 측정은 어렵다.

---

## 🧬 횡단 원리

**정보 = 줄어든 무지.** 사건 $i$ 가 일어났다는 것을 알기 전, 불확실성은 $H$. 알고 나면 0. 얻은 정보량 = $H - 0 = H$. 이 관계는 볼츠만 엔트로피 $S = k\ln W$ 와 완전히 대응된다: 거시 상태가 결정되기 전 미시 자유도의 "모르는 정도" 가 $S$ 이고, 미시 상태를 알면 $S=0$ (→ Ch3-02).

**가산성.** 독립 계의 합성 엔트로피는 더해진다: $H(X,Y) = H(X) + H(Y)$. 이것은 열역학 엔트로피의 **상가성**에 대응한다.

**단조성(데이터 처리 부등식).** 두 확률변수 $X \to Y \to Z$ (마르코프 체인) 에서:
$$I(X;Z) \leq I(X;Y)$$
정보는 처리 과정에서 늘어나지 않는다 — 계산 또는 측정으로 정보를 더 만들 수 없다는 물리적 원리와 호응한다.

---

## 🪜 창발

**볼츠만–깁스–섀넌 통일 (→ Ch3-02).** $H$ 는 단순한 통신 이론의 도구가 아니다. $k_B H$ (비트를 나트로 환산) 는 깁스 엔트로피와 수치적으로 동일하다. 통계역학 전체가 "관측자의 무지를 최소화하는 추론"으로 재해석된다 — Jaynes의 최대 엔트로피 원리 (→ Ch3-03).

**폰 노이만 엔트로피 (→ Ch6-03, L3).** 순수 양자 상태 $|\psi\rangle$ 는 $S_\text{vN} = 0$, 혼합 상태는 $S_\text{vN} > 0$. 얽힘 엔트로피는 부분계에 대해 순수 상태에서도 $S_\text{vN} > 0$ 가 될 수 있어 고전과 질적으로 다르다 (→ Ch6-04, L3).

**베켄슈타인 한계 (→ Ch5-05, L4).** 반지름 $R$, 에너지 $E$ 의 시스템에 저장 가능한 최대 정보:
$$S \leq \frac{2\pi k_B R E}{\hbar c}$$
$H$ 의 물리적 상한이 일반상대론과 양자역학이 만나는 지점에 있다.

**It from Bit (→ Ch7-04, L6).** Wheeler: "모든 물리적 사물은 근본에서 정보이론적 기원을 갖는다." 섀넌 $H$ 에서 시작한 정보의 정량화가 블랙홀 엔트로피, 홀로그래피, 양자 중력의 언어가 된다.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 결과 |
|------|----------|------|
| 균등 이진원의 최소 코드 = 1 비트/심볼 | 허프만 코딩 | 확인 |
| 영어 텍스트 엔트로피 ≈ 1–1.3 비트/문자 | 퍼플렉서티 측정 | 확인 |
| 독립 사건 $n$ 개 결합: $H_\text{total} = nH$ | 정보이론 시험 | 확인 |
| 데이터 처리 부등식: 처리 후 정보 ≤ 처리 전 | 마르코프 체인 실험 | 확인 |
| 양자 얽힘 상태: $S_\text{vN}$(부분계) $> 0$ | 벨 부등식 실험 | 확인 (→ Ch6-04) |

**반증 가능한 예측.** 만약 처리(측정, 계산) 후 정보량이 증가하는 계를 발견하면 데이터 처리 부등식이 깨지고, 섀넌 공리(특히 체인 규칙)를 수정해야 한다.

---

## 🤔 다음 질문

1. 섀넌 $H$ 와 볼츠만·깁스 엔트로피는 정말 같은가, 아니면 유사한 형태일 뿐인가? → **[Ch3-02 엔트로피 = 무지](./02-entropy-as-ignorance.md)**

2. "아는 것만 제약으로 넣고 나머지는 최대 엔트로피" — 이 원리가 왜 정준분포를 통계역학보다 더 직접적으로 유도하는가? → **[Ch3-03 최대 엔트로피 원리](./03-maximum-entropy.md)**

3. 두 계가 공유하는 정보량 $I(X;Y)$ 는 어떻게 정의하고, 왜 항상 양수인가? → **[Ch3-04 상호정보와 상관](./04-mutual-information.md)**

4. 정보에 엔트로피가 있다면 정보를 다루는 데 에너지 비용이 있는가? → **[Ch3-05 정보는 물리적이다](./05-information-is-physical.md)**

---

🧩 **Principle** — 섀넌 엔트로피 $H = -\sum p_i \log_2 p_i$ 는 세 공리(연속성·단조성·체인 규칙)에서 유일하게 결정되는 불확실성 척도다. 이것은 자기정보 $-\log_2 p_i$ 의 기댓값이며, 로그 가산성이 독립 사건의 정보 합산을 보장한다.

🔬 **Boundary** — 연속 분포에서 미분 엔트로피는 음수가 되고 좌표 의존성이 생긴다. 양자 얽힘은 고전 $H$ 로 포착되지 않아 폰 노이만 엔트로피가 필요하다. 실제 정보원은 심볼 간 상관이 있어 $H$ 는 $n$-심볼 블록 극한으로만 정확히 정의된다.

🪜 **Emergence** — $H$ 에 $k_B / \ln 2$ 를 곱하면 깁스 엔트로피가 된다. 이 수치적 동일성이 통계역학을 추론으로 재해석하는 출발점이다. 더 위 레이어에서 $H$ 는 폰 노이만 엔트로피, 얽힘 엔트로피, 베켄슈타인 한계, it-from-bit으로 이어진다.

---

### 실험 1 — 이산 분포의 섀넌 엔트로피와 균등분포 최대성 검증

```python
import numpy as np
import matplotlib.pyplot as plt

# ── 섀넌 엔트로피 함수 ──────────────────────────────────────────────
def shannon_entropy(p, base=2):
    """H = -sum p_i log_b(p_i), 0*log(0) = 0 으로 처리"""
    p = np.asarray(p, dtype=float)
    p = p[p > 0]  # 0 항 제거 (0 log 0 = 0)
    return -np.sum(p * np.log(p) / np.log(base))

# ── 1. 이진 엔트로피 h(p) 플롯 ─────────────────────────────────────
p_vals = np.linspace(0.001, 0.999, 500)
h_vals = np.array([shannon_entropy([p, 1-p]) for p in p_vals])

fig, axes = plt.subplots(1, 3, figsize=(15, 5))

axes[0].plot(p_vals, h_vals, 'b-', lw=2, label=r'$h(p) = -p\log_2 p - (1-p)\log_2(1-p)$')
axes[0].axvline(0.5, color='r', ls='--', label='최대: $p=0.5$, $h=1$ 비트')
axes[0].axhline(1.0, color='r', ls=':', alpha=0.5)
axes[0].set_xlabel('$p$ (앞면 확률)', fontsize=12)
axes[0].set_ylabel('$h(p)$ [비트]', fontsize=12)
axes[0].set_title('이진 엔트로피 함수', fontsize=13)
axes[0].legend(fontsize=9)
axes[0].grid(True, alpha=0.3)

# ── 2. n가지 균등분포 vs 비균등분포 엔트로피 ─────────────────────
n_vals = np.arange(2, 33)
H_uniform = np.log2(n_vals)  # H_max = log2(n)

# 비균등: p1=1/2, 나머지 균등 분배
H_biased = []
for n in n_vals:
    if n == 1:
        H_biased.append(0.0)
        continue
    p_rest = 0.5 / (n - 1)
    dist = [0.5] + [p_rest] * (n - 1)
    H_biased.append(shannon_entropy(dist))

axes[1].plot(n_vals, H_uniform, 'b-o', ms=4, label='균등분포 $H = \\log_2 n$')
axes[1].plot(n_vals, H_biased, 'r-s', ms=4, label='편향 분포 ($p_1=0.5$)')
axes[1].fill_between(n_vals, H_biased, H_uniform, alpha=0.2, color='green',
                     label='균등분포가 항상 최대')
axes[1].set_xlabel('결과 수 $n$', fontsize=12)
axes[1].set_ylabel('$H$ [비트]', fontsize=12)
axes[1].set_title('균등분포 = 최대 엔트로피', fontsize=13)
axes[1].legend(fontsize=9)
axes[1].grid(True, alpha=0.3)

# ── 3. 허프만 효율 시뮬레이션 ────────────────────────────────────
# 자주 쓰이는 영어 문자 빈도 근사 (top-8)
chars   = list('ETAOINSR')
freqs_raw = np.array([12.7, 9.1, 8.2, 7.5, 7.0, 6.7, 6.3, 6.0])
probs   = freqs_raw / freqs_raw.sum()

H_source = shannon_entropy(probs)

# 최적 허프만 코드 길이 (Kraft 부등식으로 하한 추정)
# 직접 계산: ceil(-log2(p))
code_lengths = np.ceil(-np.log2(probs)).astype(int)
L_avg = np.sum(probs * code_lengths)

axes[2].bar(chars, probs, color='steelblue', alpha=0.7, label=f'H = {H_source:.3f} 비트')
axes[2].set_xlabel('문자', fontsize=12)
axes[2].set_ylabel('확률', fontsize=12)
axes[2].set_title(f'영어 문자 빈도\n$H$={H_source:.3f} 비트, 허프만 평균길이≈{L_avg:.2f}', fontsize=11)
axes[2].axhline(1/8, color='r', ls='--', label=f'균등 분포 (H={np.log2(8):.2f})')
axes[2].legend(fontsize=9)
axes[2].grid(True, alpha=0.3, axis='y')

plt.tight_layout()
plt.savefig('shannon_entropy_demo.png', dpi=150, bbox_inches='tight')
plt.show()

# ── 요약 출력 ────────────────────────────────────────────────────────
print("=== 섀넌 엔트로피 계산 ===")
print(f"동전 (균등): H = {shannon_entropy([0.5, 0.5]):.4f} 비트")
print(f"동전 (p=0.9): H = {shannon_entropy([0.9, 0.1]):.4f} 비트")
print(f"주사위 (균등): H = {shannon_entropy([1/6]*6):.4f} 비트 (이론: {np.log2(6):.4f})")
print(f"영어 상위 8자 분포: H = {H_source:.4f} 비트")
print(f"균등 8자 분포: H = {np.log2(8):.4f} 비트")
print(f"허프만 평균 코드 길이: {L_avg:.4f} 비트 ≥ H (소스 코딩 정리 확인)")
```

---

### 실험 2 — KL 다이버전스와 '모르는 비용' 수치 검증

```python
import numpy as np

def kl_divergence(p, q, base=2):
    """D_KL(p||q) = sum p_i log(p_i/q_i)  (0/0=0 처리)"""
    p, q = np.asarray(p, dtype=float), np.asarray(q, dtype=float)
    mask = p > 0
    return np.sum(p[mask] * (np.log(p[mask]/q[mask]) / np.log(base)))

# 실제 분포 p vs 가정 분포 q 일 때 평균 코드 길이 손실 = D_KL(p||q)
p_true = np.array([0.5, 0.25, 0.125, 0.125])        # 실제 분포
q_uniform = np.array([0.25, 0.25, 0.25, 0.25])       # 균등 분포 가정
q_wrong   = np.array([0.1,  0.4,  0.4,  0.1])        # 잘못된 가정

H_true     = shannon_entropy(p_true)
H_cross_u  = -np.sum(p_true * np.log2(q_uniform))    # 교차 엔트로피
H_cross_w  = -np.sum(p_true * np.log2(q_wrong))

print("=== KL 다이버전스: 잘못된 모형의 비용 ===")
print(f"실제 엔트로피  H(p)         = {H_true:.4f} 비트")
print(f"균등 가정 교차 엔트로피     = {H_cross_u:.4f} 비트")
print(f"  비용 D_KL(p||q_uniform)  = {kl_divergence(p_true, q_uniform):.4f} 비트")
print(f"잘못된 가정 교차 엔트로피   = {H_cross_w:.4f} 비트")
print(f"  비용 D_KL(p||q_wrong)    = {kl_divergence(p_true, q_wrong):.4f} 비트")
print()
print("검증: H(p,q) = H(p) + D_KL(p||q)")
print(f"  균등 가정: {H_true:.4f} + {kl_divergence(p_true, q_uniform):.4f}"
      f" = {H_true + kl_divergence(p_true, q_uniform):.4f}  ≈  {H_cross_u:.4f} ✓")
# ⇒ D_KL ≥ 0 확인: 모형이 틀릴수록 평균 코드 길이가 늘어난다
```

---

## 📝 연습문제

**기초 — 이진 엔트로피와 코드 길이**

동전을 두 번 던진다. 결과의 집합 $\{HH, HT, TH, TT\}$ 가 각각 확률 $\{1/4, 1/4, 1/4, 1/4\}$ 를 갖는다. 섀넌 엔트로피를 계산하고, 한 번 던질 때의 엔트로피와 비교하라.

<details>
<summary>풀이</summary>

한 번 던질 때: $H_1 = -2 \cdot \tfrac{1}{2}\log_2\tfrac{1}{2} = 1$ 비트.

두 번 던질 때 (독립): $H_2 = -4 \cdot \tfrac{1}{4}\log_2\tfrac{1}{4} = 4 \cdot \tfrac{1}{4} \cdot 2 = 2$ 비트.

가산성 확인: $H_2 = 2 H_1 = 2$ 비트. 독립 실험의 결합 엔트로피는 각 엔트로피의 합이다.

이것은 섀넌 공리 (A3) 의 직접적 결과다: $H(X,Y) = H(X) + H(Y|X) = H(X) + H(Y)$ (독립일 때).

</details>

---

**심화 — 섀넌 공리에서 유일성 증명**

공리 (A1)~(A3) 를 만족하는 $H$ 가 $-c\sum p_i \log p_i$ (상수 $c > 0$) 뿐임을 다음 두 단계로 증명하라: (1) 균등분포에서 $h(mn) = h(m)+h(n)$ 으로부터 $h(n) = c\log n$ 을 유도하라. (2) 유리수 확률 $p_i = n_i/N$ 에 대해 체인 규칙을 반복 적용해 일반식을 유도하라.

<details>
<summary>풀이</summary>

**(1) 균등분포 함수 $h(n)$.**

$m \times n$ 격자 위의 균등분포를 두 방법으로 분해: (i) $mn$ 개 결과 직접 = $h(mn)$. (ii) 먼저 행(m가지)을 고르면 $h(m)$, 그 뒤 열(n가지)을 고르면 $h(n)$. (A3) 에 의해 $h(mn) = h(m) + h(n)$.

코시 함수 방정식 + (A1) 연속성: 해는 $h(n) = c \log n$. (A2) 단조성: $c > 0$.

**(2) 유리수 확률.**

$p_i = n_i/N$, $\sum n_i = N$. $N$개의 균등 결과를 $k$ 개 묶음으로 나눈 것으로 보면:

$$h(N) = H(p_1,\ldots,p_k) + \sum_i p_i h(n_i)$$
$$c\log N = H + c\sum_i p_i \log n_i$$
$$H = c\log N - c\sum_i p_i \log n_i = -c\sum_i p_i \log\frac{n_i}{N} = -c\sum_i p_i \log p_i$$

(A1) 연속성으로 실수 확률까지 확장. 유일성 증명 완료. $\square$

</details>

---

**논문 비평 — Shannon (1948) 의 소스 코딩 정리**

Shannon (1948) "A Mathematical Theory of Communication"의 소스 코딩 정리를 읽고 다음에 답하라: (a) 정리가 말하는 하한 $H$ 와 상한 $H+1$ 은 어떤 조건에서 성립하는가? (b) 블록 코딩($n$-심볼 블록)을 사용할 때 평균 코드 길이가 $H$ 에 임의로 가까워질 수 있음을 직관적으로 설명하라. (c) 이 정리가 정보의 물리적 의미(란다우어 원리)와 어떻게 연결되는지 1문단으로 논하라.

<details>
<summary>풀이</summary>

**(a) 조건.** 정리는 독립·동일 분포(i.i.d.) 정보원에 대해 성립한다. 하한 $H$: 크래프트 부등식과 Jensen 부등식으로 임의의 접두어 없는 코드에서 $\mathbb{E}[\ell] \geq H$ (본문 유도 4 참고). 상한 $H+1$: $\ell_i = \lceil -\log_2 p_i \rceil$ 으로 설정하면 $\mathbb{E}[\ell] < H + 1$.

**(b) 블록 코딩.** $n$ 개의 심볼을 하나의 블록으로 묶으면, 블록의 엔트로피는 $nH$ 이고 블록 수는 $2^{nH}$ 개의 전형적 서열(typical sequences)에 집중된다. 이 전형적 서열에 $nH$ 비트 코드를 부여하면 심볼당 코드 길이 $\to H$. $n \to \infty$ 극한에서 $H$ 에 도달.

**(c) 란다우어 연결.** 소스 코딩 정리는 $H$ 가 정보의 최소 표현 비용임을 말한다. 란다우어 원리는 1비트를 지우는 데 최소 $kT\ln 2$ 의 열이 필요함을 말한다. 따라서 $H$ 비트의 정보를 지우는 물리적 비용은 최소 $H \cdot kT\ln 2$ 이다. 정보의 압축 하한(섀넌)이 정보 소거의 에너지 하한(란다우어)과 직접 연결되어, "정보는 추상이 아니라 물리적 비용을 갖는 물리량"임을 보인다 (→ Ch3-05, Ch4-04).

</details>

---

<div align="center">

[◀ 이전: 그린-쿠보 관계](../ch2-fluctuation-dissipation/05-green-kubo.md) · [📚 README](../README.md) · [다음: 엔트로피 = 무지 ▶](./02-entropy-as-ignorance.md)

</div>
