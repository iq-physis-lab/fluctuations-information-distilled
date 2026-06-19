# 양자 정보 맛보기: 폰 노이만 엔트로피

> **Fluctuations & Information Distilled** · Physis Layer 2 · Chapter 6

---

## 🎯 핵심 질문

**양자계의 "무지(ignorance)"를 어떻게 수치화할 수 있는가?**

고전 정보이론에서 섀넌(Shannon)은 확률 분포 $\{p_i\}$ 에 대해

$$H = -\sum_i p_i \ln p_i$$

를 정의했다. 그런데 양자역학에서는 상태가 확률 벡터가 아니라 힐베르트 공간(Hilbert space) 위의 벡터(또는 그 혼합)로 기술된다. 이때 세 가지 근본적 질문이 생긴다.

1. **중첩(superposition)은 엔트로피를 올리는가?** 큐비트 $|\psi\rangle = \tfrac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$ 은 측정 전 결과를 "모른다"—그렇다면 $S > 0$ 인가?
2. **기저(basis) 선택에 따라 엔트로피가 달라지는가?** 섀넌 엔트로피는 확률 분포, 즉 특정 기저에 의존한다.
3. **고전 불확실성과 양자 불확실성은 어떻게 구분하는가?** 동전의 앞뒤를 모르는 것과 큐비트가 중첩에 있는 것은 같은가, 다른가?

폰 노이만(von Neumann) 엔트로피 $S(\rho) = -\operatorname{Tr}(\rho \ln \rho)$ 는 이 모든 질문에 단일한 답을 준다. 핵심 테제: **중첩은 엔트로피를 올리지 않는다. 혼합(mixture)이 엔트로피를 올린다.**

---

## 🌍 어디서 나타나나

폰 노이만 엔트로피는 양자 정보과학 전반에 등장한다.

- **얽힘 엔트로피(entanglement entropy)**: 이분 시스템 $AB$ 의 순수상태에서 부분계 $A$ 의 밀도 행렬 $\rho_A = \operatorname{Tr}_B |\Psi\rangle\langle\Psi|$ 의 폰 노이만 엔트로피가 얽힘의 척도가 된다 (→ 04-entanglement-entropy).
- **양자 채널 용량(quantum channel capacity)**: 양자 통신에서 전송 가능한 정보량의 상한을 결정한다 (→ L3 quantum-information).
- **열역학 제2법칙의 양자 버전**: 고립 양자계에서 $S(\rho)$ 는 유니터리 발전(unitary evolution) 하에 불변이지만, 측정이나 결어긋남(decoherence)에 의해 증가한다.
- **블랙홀 정보 역설**: 호킹(Hawking) 복사의 엔트로피를 계산할 때 $S = -\operatorname{Tr}\rho\ln\rho$ 형태가 직접 등장하며, Page 곡선의 핵심 역할을 한다 (→ L4 black-hole-information).
- **응집물질물리학의 위상 질서**: 위상 얽힘 엔트로피(topological entanglement entropy)는 위상 질서의 지표로 쓰인다.

---

## 🔍 직관의 함정

### 함정 1: "중첩 = 불확실 = 높은 엔트로피"

가장 흔한 오해다. $|\psi\rangle = \tfrac{1}{\sqrt{2}}(|0\rangle + |1\rangle)$ 은 측정하면 $|0\rangle$ 또는 $|1\rangle$ 이 각각 $\tfrac{1}{2}$ 확률로 나온다. 그러므로 "섀넌 엔트로피 $\ln 2$" 라고 생각하기 쉽다.

그러나 이것은 **순수상태(pure state)** 이고 $S = 0$ 이다. 측정 결과의 확률 분포에 적용하는 섀넌 엔트로피와, 상태 자체의 폰 노이만 엔트로피는 **다른 대상에 대한 다른 양**이다.

### 함정 2: "밀도 행렬은 그냥 확률 행렬"

밀도 행렬 $\rho$ 의 대각 원소는 특정 기저에서의 점유 확률처럼 보이지만, **비대각 원소(coherences)** 가 핵심이다. 순수상태의 밀도 행렬은 비대각 원소가 0이 아니며, 이것이 "혼합상태와 달리 간섭(interference)이 가능하다"는 것을 의미한다.

### 함정 3: "엔트로피는 기저에 따라 달라진다"

섀넌 엔트로피는 확률 분포(즉, 특정 기저)에 의존하지만, 폰 노이만 엔트로피는 $\rho$ 의 고유값만으로 결정되므로 **기저 불변(basis-independent)** 이다. 어떤 기저로 대각화해도 같은 값을 준다.

---

## ⚙️ 제1원리 유도

### 1단계: 큐비트와 힐베르트 공간

**큐비트(qubit)** 는 2차원 복소 힐베르트 공간 $\mathcal{H} = \mathbb{C}^2$ 위의 양자 상태다. 계산 기저 $\{|0\rangle, |1\rangle\}$ 에서 일반 순수상태는

$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle, \qquad \alpha, \beta \in \mathbb{C}, \quad |\alpha|^2 + |\beta|^2 = 1$$

이다. 전역 위상(global phase)을 제거하면 실수 매개변수 두 개로 표현할 수 있으며, **블로흐 구(Bloch sphere)** 표현이 편리하다:

$$|\psi\rangle = \cos\!\tfrac{\theta}{2}\,|0\rangle + e^{i\phi}\sin\!\tfrac{\theta}{2}\,|1\rangle, \qquad \theta \in [0, \pi],\; \phi \in [0, 2\pi)$$

블로흐 벡터 $\vec{r} = (\sin\theta\cos\phi,\, \sin\theta\sin\phi,\, \cos\theta)$ 는 단위 구면($|\vec{r}|=1$) 위의 점에 대응한다. **순수상태는 블로흐 구의 표면**, **혼합상태는 구의 내부**에 위치한다.

$\square$

---

### 2단계: 순수상태 밀도 행렬

단일 순수상태 $|\psi\rangle$ 에 대한 밀도 행렬을 사영 연산자(projection operator)로 정의한다:

$$\rho_{\text{pure}} = |\psi\rangle\langle\psi|$$

이 정의로부터 세 가지 핵심 성질이 따라온다.

**성질 1 (멱등성):** $\rho^2 = \rho$

$$\rho^2 = (|\psi\rangle\langle\psi|)(|\psi\rangle\langle\psi|) = |\psi\rangle\underbrace{\langle\psi|\psi\rangle}_{=1}\langle\psi| = |\psi\rangle\langle\psi| = \rho \qquad \square$$

**성질 2 (단위 트레이스):** $\operatorname{Tr}\rho = 1$

정규화 조건 $\langle\psi|\psi\rangle = 1$ 과 트레이스의 기저 불변성으로부터 즉시 따른다. $\square$

**성질 3:** $\operatorname{Tr}\rho^2 = 1$

$\operatorname{Tr}\rho^2 = \operatorname{Tr}\rho = 1$ (멱등성으로부터). $\square$

큐비트 $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ 의 명시적 형태:

$$\rho_{\text{pure}} = \begin{pmatrix} |\alpha|^2 & \alpha\beta^* \\ \alpha^*\beta & |\beta|^2 \end{pmatrix}$$

비대각 원소 $\alpha\beta^*$ 가 **양자 간섭(coherence)** 을 담당한다. 이 원소가 사라지면 고전 확률 분포와 구분할 수 없게 된다.

$\square$

---

### 3단계: 혼합상태 밀도 행렬

**혼합상태(mixed state)** 는 서로 다른 순수상태들의 **고전적 앙상블(classical ensemble)** 이다. 상태 $|\psi_i\rangle$ 가 확률 $p_i$ 로 준비된다면 ($p_i \geq 0$, $\sum_i p_i = 1$):

$$\rho_{\text{mixed}} = \sum_i p_i |\psi_i\rangle\langle\psi_i|$$

이는 선형 볼록 조합(convex combination)이며, 성질들이 달라진다.

**성질 1 (비멱등성):** $\rho^2 \neq \rho$ (일반적으로)

$\operatorname{Tr}\rho^2 = \sum_{i,j} p_i p_j |\langle\psi_i|\psi_j\rangle|^2 \leq \sum_{i,j} p_i p_j = 1$

등호는 하나의 $p_i = 1$ (순수상태)일 때만 성립한다. $\square$

**성질 2 (단위 트레이스):** $\operatorname{Tr}\rho = \sum_i p_i \operatorname{Tr}(|\psi_i\rangle\langle\psi_i|) = \sum_i p_i = 1$ $\square$

**성질 3:** $\operatorname{Tr}\rho^2 < 1$ (진정한 혼합상태이면)

**순수성(purity)** $\gamma \equiv \operatorname{Tr}\rho^2$ 는 $\tfrac{1}{d} \leq \gamma \leq 1$ 범위를 가지며, 여기서 $d = \dim\mathcal{H}$ 이다.

완전 혼합 큐비트 $\rho = \tfrac{1}{2}I$ 에서:

$$\rho_{\text{mixed}} = \frac{1}{2}\begin{pmatrix}1 & 0 \\ 0 & 1\end{pmatrix}, \qquad \operatorname{Tr}\rho^2 = \frac{1}{2} < 1 \qquad \square$$

$\square$

---

### 4단계: 폰 노이만 엔트로피의 정의와 유도

밀도 행렬 $\rho$ (에르미트, 양반정치, $\operatorname{Tr}\rho=1$) 의 **스펙트럼 분해(spectral decomposition)** 를 수행한다:

$$\rho = \sum_i \lambda_i |e_i\rangle\langle e_i|, \qquad \lambda_i \geq 0, \quad \sum_i \lambda_i = 1$$

여기서 $\{|e_i\rangle\}$ 는 $\rho$ 의 정규직교 고유벡터, $\{\lambda_i\}$ 는 해당 고유값이다.

행렬 함수(matrix function)의 정의에 따라:

$$\ln\rho = \sum_i (\ln\lambda_i)|e_i\rangle\langle e_i|$$

따라서:

$$\rho\ln\rho = \sum_i \lambda_i\ln\lambda_i\, |e_i\rangle\langle e_i|$$

$$\operatorname{Tr}(\rho\ln\rho) = \sum_i \lambda_i\ln\lambda_i$$

**폰 노이만 엔트로피(von Neumann entropy)** 를 정의한다:

$$\boxed{S(\rho) = -\operatorname{Tr}(\rho\ln\rho) = -\sum_i \lambda_i \ln\lambda_i}$$

규약: $0 \ln 0 \equiv 0$ (극한 $\lim_{x\to 0^+} x\ln x = 0$ 으로 정의).

이 표현은 섀넌 엔트로피 $H = -\sum_i p_i \ln p_i$ 와 형식이 완전히 동일하며, $\rho$ 의 고유값 $\{\lambda_i\}$ 를 확률 분포로 삼는 셈이다. 그러나 $S(\rho)$ 는 **기저 독립적**이다—어떤 정규직교 기저에서 $\rho$ 를 표현해도 트레이스는 변하지 않는다.

$\square$

---

### 5단계: 순수상태에서 $S = 0$

순수상태 $\rho = |\psi\rangle\langle\psi|$ 의 스펙트럼을 분석한다. 멱등성 $\rho^2 = \rho$ 에 의해 고유값 방정식 $\lambda^2 = \lambda$ 이므로 $\lambda \in \{0, 1\}$. 단위 트레이스 $\sum_i \lambda_i = 1$ 이고 $d$차원이면 정확히 하나의 고유값이 $1$, 나머지는 $0$이다.

$$S(\rho_{\text{pure}}) = -\bigl(1\cdot\ln 1 + 0\cdot\ln 0 + \cdots\bigr) = -(0 + 0 + \cdots) = 0 \qquad \square$$

**결론:** 순수상태는 설령 중첩이어도 폰 노이만 엔트로피는 $0$ 이다. 이는 상태에 대해 최대의 정보(완전한 양자적 지식)를 가지고 있음을 의미한다.

$\square$

---

### 6단계: 완전 혼합 큐비트에서 $S = \ln 2$

$d = 2$ 큐비트의 완전 혼합상태:

$$\rho = \frac{I}{2} = \frac{1}{2}\begin{pmatrix}1&0\\0&1\end{pmatrix}$$

고유값: $\lambda_1 = \lambda_2 = \tfrac{1}{2}$.

$$S\!\left(\frac{I}{2}\right) = -2 \cdot \frac{1}{2}\ln\frac{1}{2} = -\ln\frac{1}{2} = \ln 2 \approx 0.693 \;\text{nat} \qquad \square$$

이것이 큐비트에서 가능한 최대 엔트로피다. 일반 $d$ 차원계의 최대 엔트로피는 $S_{\max} = \ln d$ 이다.

$\square$

---

### 7단계: 섀넌 엔트로피와의 연결

$\rho$ 가 어떤 정규직교 기저 $\{|i\rangle\}$ 에 대해 **대각(diagonal)** 이면:

$$\rho = \sum_i p_i |i\rangle\langle i|$$

이때 폰 노이만 엔트로피는 고유값 $\lambda_i = p_i$ 이므로:

$$S(\rho) = -\sum_i p_i \ln p_i = H_{\text{Shannon}}(\{p_i\})$$

즉, **대각 밀도 행렬에서 폰 노이만 엔트로피는 섀넌 엔트로피와 일치한다**.

그러나 $\rho$ 가 비대각이면 어떤 기저에서 대각화하느냐에 따라 대각 원소가 다르므로, 그 대각 원소에 섀넌 공식을 적용한 값은 기저에 따라 달라진다. 폰 노이만 엔트로피만이 기저 불변의 양을 준다.

**섀넌 엔트로피와의 차이 요약:**

| 성질 | 섀넌 엔트로피 $H$ | 폰 노이만 엔트로피 $S$ |
|------|-------------------|----------------------|
| 입력 | 확률 분포 $\{p_i\}$ | 밀도 행렬 $\rho$ |
| 기저 의존성 | 예 (분포는 기저 선택에 따름) | 아니오 (트레이스는 기저 불변) |
| 순수상태 | 해당 없음 | $S = 0$ |
| 고전 극한 | — | $S \to H_{\text{Shannon}}$ (대각 $\rho$) |

$\square$

---

### 8단계: 명시적 예시—중첩 vs. 혼합

**예시 A: 순수 중첩상태 $|\psi\rangle = \tfrac{1}{\sqrt{2}}(|0\rangle + |1\rangle) \equiv |{+}\rangle$**

$$\rho_{+} = |{+}\rangle\langle{+}| = \frac{1}{2}\begin{pmatrix}1 & 1 \\ 1 & 1\end{pmatrix}$$

고유값 방정식: $\det(\rho_{+} - \lambda I) = 0 \Rightarrow \lambda(\lambda - 1) = 0$. 따라서 $\lambda_1 = 1,\; \lambda_2 = 0$.

$$S(\rho_{+}) = -(1\cdot\ln 1 + 0\cdot\ln 0) = 0 \qquad \square$$

중첩이지만 순수상태이므로 $S = 0$ 이다. 비대각 원소($\text{coherence}$) $\tfrac{1}{2}$ 가 사라지지 않았다.

**예시 B: 혼합상태 $\rho_{\text{mix}} = \tfrac{1}{2}|0\rangle\langle 0| + \tfrac{1}{2}|1\rangle\langle 1|$**

$$\rho_{\text{mix}} = \frac{1}{2}\begin{pmatrix}1 & 0 \\ 0 & 1\end{pmatrix} = \frac{I}{2}$$

고유값: $\lambda_1 = \lambda_2 = \tfrac{1}{2}$.

$$S(\rho_{\text{mix}}) = -2\cdot\frac{1}{2}\ln\frac{1}{2} = \ln 2 \qquad \square$$

$\rho_{+}$ 와 $\rho_{\text{mix}}$ 는 동일한 대각 원소 $\tfrac{1}{2}$ 를 갖지만, **비대각 원소의 유무**가 순수/혼합을 가른다. 측정 결과의 통계(대각 원소)는 같아도, **물리적 상태는 완전히 다르다**—전자는 간섭 실험에서 줄무늬를 만들고, 후자는 만들지 않는다.

$\square$

---

## 🧪 실험·관측 증거

### 양자 상태 단층촬영(Quantum State Tomography, QST)

초전도 큐비트(IBM Quantum, Google Sycamore) 및 이온 트랩(IonQ, Honeywell)에서 $\rho$ 를 실험적으로 재구성하고 $S(\rho)$ 를 측정한다. 결어긋남(decoherence) 시간 $T_2$ 동안 순수상태가 혼합상태로 전환되는 과정에서 $S$ 가 $0 \to \ln 2$ 로 증가하는 것이 직접 관측된다.

구체적으로 파울리 연산자 $\{I, X, Y, Z\}$ 의 기댓값 측정으로:

$$\rho = \frac{1}{2}(I + \langle X\rangle\sigma_x + \langle Y\rangle\sigma_y + \langle Z\rangle\sigma_z)$$

이를 통해 블로흐 벡터 $\vec{r}$ 을 재구성하면 $|\vec{r}| = 1$ (순수), $|\vec{r}| < 1$ (혼합) 로 구분된다.

### 얽힘 엔트로피 측정

광자 쌍 실험(Aspect 1982, Zeilinger 등)에서 벨 상태(Bell state)의 얽힘 엔트로피 $S = \ln 2$ 가 직접 측정된다. 이는 부분 트레이스(partial trace)로 얻은 $\rho_A$ 의 폰 노이만 엔트로피이며, 비국소 양자 상관의 척도로 쓰인다.

---

## 🔬 경계

폰 노이만 엔트로피가 **적용되지 않거나 수정이 필요한** 영역:

1. **연속(아날로그) 자유도**: 위치 $x$ 나 운동량 $p$ 를 갖는 연속 변수 시스템에서 $S = -\int \rho(x)\ln\rho(x)\,dx$ 형태의 **미분 엔트로피(differential entropy)** 를 쓰는데, 이는 발산할 수 있고 좌표 변환 하에 불변이 아니다.

2. **개방 양자계(Lindblad 방정식)**: 환경과 결합된 계에서 $\rho(t)$ 는 완전 양성 트레이스-보존(CPTP) 사상으로 발전한다. 이때 $S(\rho(t))$ 는 단조 증가를 보장하지 않는다—채널에 따라 감소할 수 있다. 열역학 제2법칙의 양자 버전은 총계(계+환경)에서 성립한다.

3. **일반 POVM 측정**: 사영 측정(projective measurement)이 아닌 일반 POVM(Positive Operator-Valued Measure)으로 고전 정보를 추출할 때, 결과 분포의 섀넌 엔트로피는 폰 노이만 엔트로피로 환원되지 않고 복잡한 부등식(Holevo bound)에 의해 제한된다:

$$\chi \leq S(\rho) - \sum_i p_i S(\rho_i)$$

4. **상대적 엔트로피(Relative entropy) 발산**: Rényi 엔트로피 $S_\alpha = \tfrac{1}{1-\alpha}\ln\operatorname{Tr}\rho^\alpha$ 는 $\alpha \to 1$ 극한에서 폰 노이만 엔트로피로 수렴하지만, $\alpha \to \infty$ 극한(min-entropy)은 단일 사건(one-shot) 정보이론에서 별도로 중요하다.

---

## 🧬 횡단 원리

폰 노이만 엔트로피는 여러 분야를 관통하는 보편적 구조를 드러낸다.

**열역학과의 연결**: 기브스(Gibbs) 앙상블 $\rho_{\text{eq}} = e^{-\beta H}/Z$ 에 대해

$$S(\rho_{\text{eq}}) = \ln Z + \beta\langle H\rangle = S_{\text{Boltzmann}}$$

즉, 통계역학의 볼츠만 엔트로피가 폰 노이만 엔트로피의 특별한 경우다. 열역학 제2법칙 $\delta Q \leq T\,dS$ 는 개방계에서 폰 노이만 엔트로피의 증가 경향으로 미시적 근거를 얻는다.

**복잡계 이론(complexity theory)**: 양자 회로의 복잡도(circuit complexity)와 폰 노이만 엔트로피는 모두 "상태에 담긴 정보의 구조"를 측정하지만 다른 측면을 포착한다. 얽힘 엔트로피가 낮아도 복잡도는 높을 수 있다.

**홀로그래피(holography)**: Ryu-Takayanagi 공식

$$S_A = \frac{\text{Area}(\gamma_A)}{4G_N}$$

은 경계(CFT)의 얽힘 엔트로피(폰 노이만 엔트로피)가 벌크(AdS) 의 극소 면적으로 기하학적으로 표현됨을 말한다 (→ L4). 이는 공간과 정보의 심층적 관계를 암시한다.

---

## 🪜 창발

**어떻게 폰 노이만 엔트로피에서 더 복잡한 구조가 창발하는가?**

- **레이어 2 → 레이어 3**: 폰 노이만 엔트로피 $S(\rho)$ 는 양자 정보이론(→ L3 quantum-information)의 기초 언어다. 양자 채널 용량, Holevo 정보, 양자 데이터 압축(Schumacher 압축)이 모두 이 위에 세워진다.

- **얽힘 엔트로피로의 확장**: 이분 시스템 $AB$ 에서 $S(\rho_A)$ (→ 04-entanglement-entropy)는 얽힘의 "양"을 측정한다. 순수 이분 상태에서 $S(\rho_A) = S(\rho_B)$ 이며, 이것이 0이면 얽힘이 없고(분리 가능), $\ln\min(d_A, d_B)$ 이면 최대 얽힘이다.

- **많은 입자계에서 면적 법칙(area law)**: 격자 시스템의 기저 상태에서 얽힘 엔트로피는 대개 경계 면적에 비례 $S \propto |\partial A|$ 하며, 이 구조가 텐서 네트워크(MPS, MERA)의 효율적 표현을 가능케 한다.

- **블랙홀로의 창발**: 큐비트 엔트로피 $\ln 2$ 에서 출발해, 거시적 계의 $S = k_B \ln\Omega$ 를 거쳐, 블랙홀의 베켄슈타인-호킹(Bekenstein-Hawking) 엔트로피 $S_{\text{BH}} = A/(4\ell_P^2)$ 로 이어지는 계층적 창발 구조가 있다.

---

## 📐 예측·반증

폰 노이만 엔트로피로부터 검증 가능한 예측들:

1. **결어긋남 모니터링**: 단일 큐비트 시스템에서 $T_2$ 결어긋남 시간 내에 $S(t)$ 가 $0$ 에서 $\ln 2$ 로 단조 증가해야 한다. **반증 가능성**: 만약 결어긋남 환경에서 $S$ 가 감소하는 사건이 반복 관측되면 Lindblad 동역학의 수정이 필요하다.

2. **Holevo 상한**: 양자 채널을 통해 전송 가능한 고전 정보량 $\chi \leq S(\rho)$. **실험적 검증**: 초전도 큐비트의 양자 통신 실험에서 실제 전송 정보가 이 상한을 초과하면 폰 노이만 엔트로피 공식에 수정이 필요하다.

3. **얽힘 엔트로피 면적 법칙**: 1차원 격자 기저 상태에서 $S(A) = O(1)$ (비임계계) 또는 $S(A) = O(\ln L)$ (임계계). CFT 예측으로부터의 이탈은 새로운 물리를 시사한다.

4. **Page 곡선**: 블랙홀 증발에서 호킹 복사의 엔트로피가 Page 시간 이후 감소해야 한다. 이를 폰 노이만 엔트로피로 계산하는 도구가 **섬(island) 공식**이며, 현재 활발히 검증 중이다 (→ L4).

---

## 🤔 다음 질문

이 절에서 다루지 못한 심화 질문들:

1. **얽힘 엔트로피란 무엇인가?** $\rho_A = \operatorname{Tr}_B|\Psi\rangle\langle\Psi|$ 의 폰 노이만 엔트로피는 왜 얽힘의 척도가 되는가? 분리 가능(separable) 상태에서 왜 $S(\rho_A) = 0$ 인가? (→ 04-entanglement-entropy)

2. **양자 채널과 CPTP 사상**: 노이즈 채널(bit flip, phase flip, depolarizing)이 $\rho$ 에 작용할 때 $S(\rho)$ 는 어떻게 변하는가? 측정 후 상태의 엔트로피 변화는? (→ L3 quantum-information)

3. **Rényi 엔트로피의 역할**: $S_\alpha(\rho) = \tfrac{1}{1-\alpha}\ln\operatorname{Tr}\rho^\alpha$ 는 왜 실험적으로 측정하기 더 쉬운가? 복제 트릭(replica trick)과 어떻게 연결되는가?

4. **열화(thermalization)와 ETH**: 고립 양자계가 열화할 때 부분계의 $S(\rho_A)$ 는 열평형 엔트로피로 수렴하는가? 고유상태 열화 가설(ETH)의 양자 정보적 함의는?

5. **양자 마르코프성과 조건부 상호 정보**: $I(A:C|B) = S(\rho_{AB}) + S(\rho_{BC}) - S(\rho_{ABC}) - S(\rho_B) \geq 0$ (강한 부가 정리, SSA)는 왜 고전보다 증명이 어려운가?

---

🧩 **Principle** — 폰 노이만 엔트로피 $S = -\text{Tr}\,\rho\ln\rho$ 는 섀넌 엔트로피의 양자 일반화이다: 큐비트 순수상태에서 $S=0$, 완전 혼합상태에서 $S=\ln2$, 그리고 고전 극한에서 $S \to H_\text{Shannon}$ 으로 환원된다.
🔬 **Boundary** — 폰 노이만 엔트로피는 아날로그(연속) 시스템에서는 엔트로피가 발산하고, 개방 양자계(Lindblad 방정식)에서는 단조 감소를 보장하지 않으며, 일반 POVM 측정으로는 고전 섀넌 엔트로피로 환원되지 않는다.
🪜 **Emergence** — 폰 노이만 엔트로피는 양자 정보이론(→ L3 quantum-information)의 초석이 되며, 얽힘 엔트로피(→ 04)의 정의에 그대로 쓰이고, 블랙홀 정보 역설(→ L4)에서 호킹 복사의 엔트로피 계산에 등장한다.

---

### 실험 3 — 폰 노이만 엔트로피: 순수상태 vs 혼합상태

```python
import numpy as np
from scipy.linalg import eigvalsh, logm

def von_neumann_entropy(rho, base='nat'):
    """폰 노이만 엔트로피 S = -Tr(ρ ln ρ)"""
    eigenvalues = eigvalsh(rho)
    eigenvalues = eigenvalues[eigenvalues > 1e-12]  # 수치 안정성
    if base == 'nat':
        return -np.sum(eigenvalues * np.log(eigenvalues))
    elif base == 'bit':
        return -np.sum(eigenvalues * np.log2(eigenvalues))

# === 큐비트 예시들 ===
print("=== 큐비트 폰 노이만 엔트로피 ===\n")

# 1. 순수상태 |0⟩
rho_0 = np.array([[1, 0], [0, 0]], dtype=complex)
S_0 = von_neumann_entropy(rho_0)
print(f"1. 순수상태 |0⟩: ρ = diag(1,0)")
print(f"   S = {S_0:.6f}  (이론: 0)")

# 2. 순수상태 |+⟩ = (|0⟩+|1⟩)/√2
psi_plus = np.array([1, 1]) / np.sqrt(2)
rho_plus = np.outer(psi_plus, psi_plus.conj())
S_plus = von_neumann_entropy(rho_plus)
print(f"\n2. 순수상태 |+⟩ = (|0⟩+|1⟩)/√2: ρ = [[1/2,1/2],[1/2,1/2]]")
print(f"   S = {S_plus:.6f}  (이론: 0 — 중첩 ≠ 혼합!)")

# 3. 완전 혼합상태 ρ = I/2
rho_mixed = np.eye(2) / 2
S_mixed = von_neumann_entropy(rho_mixed)
print(f"\n3. 완전 혼합상태 ρ = I/2:")
print(f"   S = {S_mixed:.6f}  (이론: ln2 = {np.log(2):.6f})")

# 4. 부분 혼합상태 ρ = p|0⟩⟨0| + (1-p)|1⟩⟨1|
print(f"\n4. 부분 혼합상태 ρ = p|0⟩⟨0| + (1-p)|1⟩⟨1|:")
p_vals = np.linspace(0, 1, 50)
S_partial = []
for p in p_vals:
    rho_p = np.array([[p, 0], [0, 1-p]])
    S_partial.append(von_neumann_entropy(rho_p))

# 5. 섀넌 엔트로피 비교
H_shannon = -p_vals * np.log(p_vals + 1e-15) - (1-p_vals) * np.log(1-p_vals + 1e-15)
H_shannon[p_vals == 0] = 0
H_shannon[p_vals == 1] = 0

import matplotlib.pyplot as plt
fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# 왼쪽: S(p) vs H_Shannon(p)
ax1 = axes[0]
ax1.plot(p_vals, S_partial, 'b-', linewidth=2, label='폰 노이만 S(ρ)')
ax1.plot(p_vals, H_shannon, 'r--', linewidth=2, label='섀넌 H(p)')
ax1.axhline(y=np.log(2), color='green', linestyle=':', label=f'ln2 = {np.log(2):.3f}')
ax1.set_xlabel('혼합 확률 p')
ax1.set_ylabel('엔트로피 [nat]')
ax1.set_title('폰 노이만 vs 섀넌 엔트로피\n(대각 ρ에서 동치)')
ax1.legend()
ax1.grid(True, alpha=0.3)

# 오른쪽: Bloch 구 위 순수/혼합상태 개념도
ax2 = axes[1]
theta_vals = np.linspace(0, np.pi, 100)
phi_val = 0  # xz 평면
# 순수상태: r=1 (구면), 혼합상태: r<1 (내부)
r_pure = 1.0
r_mixed = 0.5
x_pure = r_pure * np.sin(theta_vals) * np.cos(phi_val)
z_pure = r_pure * np.cos(theta_vals)
ax2.plot(x_pure, z_pure, 'b-', linewidth=2, label='순수상태 (Bloch 구면, S=0)')
circle_theta = np.linspace(0, 2*np.pi, 100)
ax2.plot(r_mixed * np.cos(circle_theta), r_mixed * np.sin(circle_theta), 'r--', linewidth=2, label='혼합상태 (구 내부, S>0)')
ax2.plot(0, 0, 'k*', markersize=12, label='완전 혼합 (중심, S=ln2)')
ax2.plot(0, 1, 'b^', markersize=10, label='|0⟩')
ax2.plot(0, -1, 'bv', markersize=10, label='|1⟩')
ax2.set_xlabel('x')
ax2.set_ylabel('z')
ax2.set_title('Bloch 구와 엔트로피\n(순수→S=0, 혼합→S>0)')
ax2.legend(fontsize=8)
ax2.set_aspect('equal')
ax2.grid(True, alpha=0.3)
ax2.set_xlim(-1.3, 1.3)
ax2.set_ylim(-1.3, 1.3)

plt.tight_layout()
plt.savefig('von_neumann_entropy.png', dpi=100, bbox_inches='tight')
plt.show()

print(f"\n=== 핵심 결과 ===")
print(f"순수상태 S = 0 (중첩이어도 순수!)")
print(f"완전 혼합상태 S = ln2 = {np.log(2):.4f} nat")
print(f"대각 ρ에서: S = H_Shannon (섀넌 = 폰 노이만의 고전 극한)")
```

---

## 📝 연습문제

**문제 1 (기초)** 두 큐비트 계의 순수상태 $|\psi\rangle = \cos\theta\,|00\rangle + \sin\theta\,|11\rangle$ 의 밀도 행렬 $\rho$ 를 구하고, 폰 노이만 엔트로피 $S(\rho)$ 가 $0$ 임을 보여라. 단, $\theta = \pi/4$ (벨 상태)에서도 $S(\rho) = 0$ 임을 확인하라.

<details>
<summary>풀이</summary>

**밀도 행렬 구성**

계산 기저 $\{|00\rangle, |01\rangle, |10\rangle, |11\rangle\}$ 에서:

$$|\psi\rangle = \cos\theta\,|00\rangle + \sin\theta\,|11\rangle$$

$$\rho = |\psi\rangle\langle\psi| = \begin{pmatrix} \cos^2\theta & 0 & 0 & \cos\theta\sin\theta \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ \cos\theta\sin\theta & 0 & 0 & \sin^2\theta \end{pmatrix}$$

**순수상태임을 확인**

$\rho$ 는 순수상태의 사영 연산자이므로 멱등성 $\rho^2 = \rho$ 가 성립한다. 이를 직접 검증:

$$\rho^2 = |\psi\rangle\underbrace{\langle\psi|\psi\rangle}_{=1}\langle\psi| = |\psi\rangle\langle\psi| = \rho$$

따라서 고유값은 $\{\lambda_1 = 1, \lambda_2 = \lambda_3 = \lambda_4 = 0\}$ 이다.

**폰 노이만 엔트로피**

$$S(\rho) = -(1\cdot\ln 1 + 0\cdot\ln 0 + 0\cdot\ln 0 + 0\cdot\ln 0) = 0 \qquad \square$$

**$\theta = \pi/4$ (벨 상태) 확인**

$$|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|00\rangle + |11\rangle)$$

$$\rho_{\Phi^+} = \frac{1}{2}\begin{pmatrix} 1 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 1 \end{pmatrix}$$

고유값: 트레이스 $= 1$, $\operatorname{Tr}\rho^2 = \tfrac{1}{4}(1+0+0+1)^2/4\cdots$ 보다 직접적으로—이 역시 순수상태이므로 $\lambda_1=1$, 나머지 $=0$. 따라서 $S = 0$.

**주의**: 이 순수 이분 상태에서 *부분* 엔트로피 $S(\rho_A)$ (부분 트레이스 후)는 $\ln 2 \neq 0$ 이다. 전체 상태의 엔트로피와 부분계의 엔트로피를 혼동하지 않아야 한다.

</details>

---

**문제 2 (심화)** 폰 노이만 엔트로피의 **부가성(additivity)** 을 증명하라:

$$S(\rho_A \otimes \rho_B) = S(\rho_A) + S(\rho_B)$$

이것이 섀넌 엔트로피의 부가성 $H(X,Y) = H(X) + H(Y)$ (독립 확률 변수의 경우)과 어떻게 대응하는가?

<details>
<summary>풀이</summary>

**스펙트럼 분해**

$\rho_A = \sum_i \lambda_i^A |a_i\rangle\langle a_i|$, $\rho_B = \sum_j \lambda_j^B |b_j\rangle\langle b_j|$ 라 하자.

텐서 곱의 고유 분해:

$$\rho_A \otimes \rho_B = \sum_{i,j} \lambda_i^A \lambda_j^B\, |a_i\rangle\langle a_i| \otimes |b_j\rangle\langle b_j|$$

$\{|a_i\rangle \otimes |b_j\rangle\}$ 는 $\mathcal{H}_A \otimes \mathcal{H}_B$ 의 정규직교 기저이고, 고유값은 $\mu_{ij} = \lambda_i^A \lambda_j^B$ 이다.

**엔트로피 계산**

$$S(\rho_A \otimes \rho_B) = -\sum_{i,j} \mu_{ij}\ln\mu_{ij} = -\sum_{i,j} \lambda_i^A \lambda_j^B \ln(\lambda_i^A \lambda_j^B)$$

로그의 합으로 분리:

$$= -\sum_{i,j} \lambda_i^A \lambda_j^B (\ln\lambda_i^A + \ln\lambda_j^B)$$

$$= -\sum_i \lambda_i^A \ln\lambda_i^A \underbrace{\sum_j \lambda_j^B}_{=1} - \sum_j \lambda_j^B \ln\lambda_j^B \underbrace{\sum_i \lambda_i^A}_{=1}$$

$$= S(\rho_A) + S(\rho_B) \qquad \square$$

**섀넌 엔트로피와의 대응**

독립 확률 변수 $X, Y$ ($p_{ij} = p_i^X p_j^Y$) 에 대해:

$$H(X,Y) = -\sum_{i,j} p_i^X p_j^Y \ln(p_i^X p_j^Y) = H(X) + H(Y)$$

위 증명과 정확히 같은 구조다. 텐서 곱 $\rho_A \otimes \rho_B$ 는 두 시스템 사이에 **고전적 상관도, 양자 얽힘도 없는** 독립 상태에 대응하며, 섀넌의 독립 변수 부가성의 양자 버전이다.

**중요한 차이**: $\rho_{AB} \neq \rho_A \otimes \rho_B$ (얽힘이 있는 경우)에는 $S(\rho_{AB}) \leq S(\rho_A) + S(\rho_B)$ (강한 부가 정리)가 성립하고, 벨 상태처럼 순수 이분 상태에서는 $S(\rho_{AB}) = 0 < S(\rho_A) + S(\rho_B) = 2\ln 2$ 이다.

</details>

---

**문제 3 (논문 비평)** Nielsen & Chuang (2010, Ch. 11)에서 폰 노이만 엔트로피의 **오목성(concavity)** 과 **단조성(monotonicity)** 이 왜 양자 정보이론에서 중요한지 논하라.

<details>
<summary>풀이</summary>

**오목성(concavity)**

폰 노이만 엔트로피는 오목 함수(concave function)다:

$$S\!\left(\sum_k p_k \rho_k\right) \geq \sum_k p_k S(\rho_k), \qquad p_k \geq 0,\; \sum_k p_k = 1$$

Nielsen & Chuang은 이를 Klein 부등식

$$\operatorname{Tr}(A\ln A - A\ln B) \geq \operatorname{Tr}(A - B) \quad (A, B > 0)$$

을 이용해 증명한다. 이 부등식에서 $A \to \rho$, $B \to \sigma$ 로 놓으면 **양자 상대 엔트로피(quantum relative entropy)**

$$D(\rho\|\sigma) = \operatorname{Tr}(\rho\ln\rho - \rho\ln\sigma) \geq 0$$

(Klein 부등식)가 따라오고, 오목성은 이의 직접적 귀결이다.

**정보이론적 중요성**: 오목성은 "혼합하면 불확실성이 증가한다"는 직관을 수학적으로 보장한다. 양자 데이터 압축(Schumacher 압축)에서 $n$ 큐비트 앙상블의 최소 압축 비율이 $S(\rho)$ 임을 보이는 데 오목성이 핵심적으로 사용된다.

**단조성(monotonicity)—약한 단조성**

CPTP 사상(양자 채널) $\mathcal{E}$ 에 대해:

$$S(\mathcal{E}(\rho)) \geq S(\rho) \quad \text{(일반적으로 성립하지 않음!)}$$

오히려 단방향 채널은 $S$ 를 감소시킬 수 있다. Nielsen & Chuang Ch.11이 강조하는 **단조성**은 두 형태다:

1. **데이터 처리 부등식(data processing inequality)**: 양자 상대 엔트로피에 대해

   $$D(\mathcal{E}(\rho)\|\mathcal{E}(\sigma)) \leq D(\rho\|\sigma)$$

   채널을 통과하면 두 상태의 "구별 가능성"이 줄어든다.

2. **강한 부가 정리(Strong Subadditivity, SSA)**:

   $$S(\rho_{ABC}) + S(\rho_B) \leq S(\rho_{AB}) + S(\rho_{BC})$$

   이것이 폰 노이만 엔트로피의 **가장 심오한 성질**이며, 증명(Lieb-Ruskai 1973)이 매우 비자명하다.

**양자 정보이론에서의 중요성**:

- 오목성 → Holevo 상한 $\chi \leq S(\rho) - \sum_i p_i S(\rho_i)$ (양자 채널의 고전 용량 상한)
- SSA → 조건부 상호 정보 $I(A:C|B) \geq 0$ → 마르코프 사슬 구조 → 양자 오류 정정(quantum error correction)의 회복 가능성 조건
- 데이터 처리 부등식 → 측정으로 정보를 잃는 방향성, 양자 채널의 비가역성

Nielsen & Chuang의 논의는 이 두 성질이 단순한 수학적 정리를 넘어, **양자 정보 처리의 근본 제약**—정보를 자유롭게 복제하거나 노이즈를 역전시킬 수 없다는 사실—을 엔트로피 언어로 포착한다는 점을 강조한다.

</details>

---

<div align="center">

[◀ 이전: 카시미르 효과](./02-casimir-effect.md) · [📚 README](../README.md) · [다음: 얽힘 엔트로피 ▶](./04-entanglement-entropy.md)

</div>
