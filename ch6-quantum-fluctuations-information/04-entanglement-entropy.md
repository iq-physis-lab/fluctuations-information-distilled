# 얽힘 엔트로피: 양자 상관의 정보

> **Physis Layer 2 — Fluctuations & Information Distilled**  
> 계층: `L2 › ch6-quantum-fluctuations-information › 04`  
> 선수 문서: [03 양자 정보 맛보기](./03-quantum-information-taste.md)  
> 후속 문서: [05 양자 측정과 정보](./05-quantum-measurement-information.md)

---

## 🎯 핵심 질문

> **얽힘(entanglement)은 단순히 고전적 상관과 무엇이 다른가? 그리고 그 차이를 숫자 하나로 표현할 수 있는가?**

두 동전이 항상 같은 면이 나오도록 준비되었다고 하자. 이것은 **고전적 상관**이다—동전을 뒤집기 전에 이미 정해진 답이 있다. 반면, 양자 역학에서는 관측 이전에 어떤 면이 나올지 *근본적으로* 미결정인 상태에서도 두 큐비트가 완벽히 상관될 수 있다. 이것이 **얽힘**이다.

얽힘의 정도를 측정하는 가장 기본적인 도구가 **얽힘 엔트로피(entanglement entropy)**이다:

$$S_A = -\mathrm{Tr}\,\rho_A \ln \rho_A$$

여기서 $\rho_A$는 전체 계의 일부를 "잊어버린" 뒤 남은 **환원 밀도 행렬(reduced density matrix)**이다. 이 단순한 공식이 정보론, 응집 물질 물리, 그리고 궁극적으로는 홀로그래피(→ L5 holography)와 시공간의 창발까지 연결된다.

---

## 🌍 어디서 나타나나

얽힘 엔트로피는 물리학의 전 영역에 걸쳐 등장한다:

- **양자 정보**: 얽힘은 양자 통신·계산의 핵심 자원이며, $S_A$는 그 자원량을 측정한다 (→ L3 quantum-information).
- **응집 물질 물리**: 강상관 전자계, 위상 물질, 양자 임계점 근방에서 얽힘 엔트로피가 위상 불변량을 드러낸다. **면적 법칙** $S \propto |\partial A|$는 국소 해밀토니안의 지상 상태를 특징짓는다.
- **양자 중력·홀로그래피**: Ryu–Takayanagi 공식 $S_A = \mathrm{Area}(\gamma_A)/(4G_N)$는 경계 CFT의 얽힘 엔트로피가 벌크 AdS 시공간의 극소 곡면 넓이와 같음을 말해준다. 얽힘이 시공간 기하를 만든다 (→ L5 holography, L6).
- **양자 열역학**: 블랙홀 엔트로피의 미시적 기원이 얽힘 엔트로피와 긴밀히 연결된다. 베켄슈타인–호킹 공식도 면적 법칙의 한 사례로 해석된다.
- **양자 장론(QFT)**: 진공 상태조차도 방대한 얽힘을 품고 있다. 공형 장론(CFT)에서 $S_A \propto (c/3)\ln L$ 이 성립하며, 중심 전하 $c$가 얽힘을 통해 직접 측정된다.

---

## 🔍 직관의 함정

얽힘 엔트로피를 처음 접할 때 자주 빠지는 오해들을 먼저 정리하자.

**함정 1: "엔트로피가 크면 더 무질서하다"**  
열역학적 엔트로피와 달리, $S_A$가 크다는 것은 부분계 $A$가 *더 잘 모른다*는 뜻이 아니라, 전체 계에서 $A$와 $B$가 *더 강하게 얽혀 있다*는 뜻이다. 전체 상태 $|\psi\rangle_{AB}$가 순수 상태이더라도 $\rho_A$는 완전히 혼합될 수 있다.

**함정 2: "$S_A \neq S_B$이므로 정보가 비대칭하다"**  
순수 전체 상태에서는 반드시 $S_A = S_B$이다(슈미트 분해로 증명). 비대칭이 나타나는 것은 전체 상태가 이미 **혼합 상태**일 때뿐이며, 이 경우 $S_A$는 더 이상 얽힘의 척도가 되지 않는다.

**함정 3: "얽힘 엔트로피 = 얽힘"**  
다체계에서는 이분할(bipartition) 방식에 따라 $S_A$가 달라진다. GHZ 상태처럼 다자 얽힘이 있을 때 $S_A$만으로는 얽힘의 전모를 잡지 못한다. 얽힘 엔트로피는 **이분할 얽힘**의 척도이다.

**함정 4: "벨 부등식 위반 = 높은 $S_A$"**  
벨 부등식 위반은 얽힘의 **정성적** 증거이지만, 얽힘 엔트로피는 그 **정량적** 측도이다. 특정 상태는 벨 부등식을 위반하지 않으면서도 $S_A > 0$일 수 있다(Werner 상태).

---

## ⚙️ 제1원리 유도

### 설정: 이분할 힐베르트 공간

전체 양자 계가 두 부분계 $A$, $B$로 나뉜다고 하자. 전체 힐베르트 공간은

$$\mathcal{H}_{AB} = \mathcal{H}_A \otimes \mathcal{H}_B$$

이며, $\dim \mathcal{H}_A = d_A$, $\dim \mathcal{H}_B = d_B$이다.

### 단계 1: 슈미트 분해 (Schmidt Decomposition)

$\mathcal{H}_{AB}$의 임의의 순수 상태 $|\psi\rangle_{AB}$에 대해, 정규직교 기저 $\{|i\rangle_A\} \subset \mathcal{H}_A$, $\{|i\rangle_B\} \subset \mathcal{H}_B$가 존재하여

$$|\psi\rangle_{AB} = \sum_{i=1}^{r} \sqrt{\lambda_i}\,|i\rangle_A \otimes |i\rangle_B$$

로 쓸 수 있다. 여기서 $\lambda_i > 0$, $\sum_i \lambda_i = 1$이며, $r = \mathrm{rank}\,\rho_A \leq \min(d_A, d_B)$를 **슈미트 수(Schmidt number)**라 한다.

*증명 스케치*: $|\psi\rangle = \sum_{ij} c_{ij}|i\rangle_A|j\rangle_B$를 계수 행렬 $C_{ij} = c_{ij}$로 보고 특이값 분해(SVD) $C = U\Sigma V^\dagger$를 적용하면 위 형태를 얻는다. $\square$

### 단계 2: 환원 밀도 행렬 (Reduced Density Matrix)

전체 밀도 행렬 $\rho_{AB} = |\psi\rangle_{AB}\langle\psi|$에서, $B$계를 관측하지 않을 때 $A$계의 상태는 **부분 대각합(partial trace)**으로 정의된다:

$$\rho_A = \mathrm{Tr}_B\!\left(|\psi\rangle_{AB}\langle\psi|\right) = \mathrm{Tr}_B\!\left(\sum_{i,j}\sqrt{\lambda_i\lambda_j}\,|i\rangle_A\langle j|_A \otimes |i\rangle_B\langle j|_B\right)$$

$\mathrm{Tr}_B(|i\rangle_B\langle j|_B) = \delta_{ij}$를 이용하면

$$\boxed{\rho_A = \sum_{i=1}^{r} \lambda_i\,|i\rangle_A\langle i|_A}$$

$\rho_A$는 슈미트 기저에서 대각 행렬이며, 고유값은 정확히 $\{\lambda_i\}$이다. $\square$

### 단계 3: 얽힘 엔트로피 정의

$\rho_A$의 **폰 노이만 엔트로피(von Neumann entropy)**를 **얽힘 엔트로피**로 정의한다:

$$\boxed{S_A \equiv S(\rho_A) = -\mathrm{Tr}(\rho_A \ln \rho_A) = -\sum_{i=1}^{r} \lambda_i \ln \lambda_i}$$

이 식은 슈미트 계수 분포 $\{\lambda_i\}$의 섀넌 엔트로피와 동일하다. $\lambda_i \in (0,1]$이고 $\sum_i \lambda_i = 1$이므로, 각 항 $-\lambda_i \ln \lambda_i \geq 0$이어서 $S_A \geq 0$이다. $\square$

### 단계 4: 벨 상태의 최대 얽힘

**예시**: 벨 상태 $|\Phi^+\rangle = \dfrac{|00\rangle + |11\rangle}{\sqrt{2}}$

슈미트 분해가 이미 되어 있다: $\sqrt{\lambda_1} = \sqrt{\lambda_2} = 1/\sqrt{2}$, 즉 $\lambda_1 = \lambda_2 = 1/2$.

전체 밀도 행렬:

$$\rho_{AB} = |\Phi^+\rangle\langle\Phi^+| = \frac{1}{2}\bigl(|00\rangle\langle 00| + |00\rangle\langle 11| + |11\rangle\langle 00| + |11\rangle\langle 11|\bigr)$$

부분 대각합을 취하면:

$$\rho_A = \mathrm{Tr}_B\,\rho_{AB} = \frac{1}{2}|0\rangle_A\langle 0|_A + \frac{1}{2}|1\rangle_A\langle 1|_A = \frac{\mathbf{I}}{2}$$

이것은 **완전 혼합 상태**이다. 얽힘 엔트로피:

$$S_A = -\frac{1}{2}\ln\frac{1}{2} - \frac{1}{2}\ln\frac{1}{2} = \ln 2$$

$\ln 2 \approx 0.693$은 **큐비트의 최대 얽힘 엔트로피**이다. 단일 큐비트($d_A = 2$)에서 이분할 얽힘은 $\ln 2$ 이상 증가할 수 없음을 쉽게 보일 수 있다. $\square$

### 단계 5: 분리 가능 상태의 얽힘 엔트로피

**예시**: 곱 상태 $|\psi\rangle = |\phi\rangle_A \otimes |\chi\rangle_B$

이 경우 슈미트 수는 $r = 1$이며 $\lambda_1 = 1$이다.

$$\rho_A = \mathrm{Tr}_B\!\left(|\phi\rangle_A\langle\phi| \otimes |\chi\rangle_B\langle\chi|\right) = |\phi\rangle_A\langle\phi|_A \cdot \underbrace{\langle\chi|\chi\rangle}_{=1} = |\phi\rangle_A\langle\phi|_A$$

$\rho_A$는 **순수 상태**이고,

$$S_A = -1 \cdot \ln 1 = 0$$

얽힘이 없으면 부분계의 상태가 순수하고 $S_A = 0$이다. $\square$

### 단계 6: $S_A = S_B$ 대칭성 (순수 전체 상태)

슈미트 분해에서 $\rho_A$와 $\rho_B$ 모두 동일한 비영 고유값 $\{\lambda_i\}$를 가진다:

$$\rho_B = \mathrm{Tr}_A\,\rho_{AB} = \sum_{i=1}^{r}\lambda_i\,|i\rangle_B\langle i|_B$$

따라서

$$S_B = -\sum_{i=1}^{r}\lambda_i\ln\lambda_i = S_A$$

이 **대칭성**은 정보론적으로 중요하다: $A$가 $B$에 대해 갖는 얽힘의 양은 $B$가 $A$에 대해 갖는 얽힘의 양과 같다. $\square$

### 단계 7: 얽힘 엔트로피의 상한

$d = \min(d_A, d_B)$로 놓으면, 슈미트 수는 $r \leq d$이다. 엔트로피 $-\sum_{i=1}^{r}\lambda_i\ln\lambda_i$는 $\lambda_i = 1/r$ (등분포)일 때 최대화된다. 따라서

$$0 \leq S_A \leq \ln d = \ln\!\min(d_A, d_B)$$

등호 달성: $S_A = 0$은 $r=1$ (분리 가능 상태), $S_A = \ln d$는 $r = d$이고 모든 $\lambda_i = 1/d$ (최대 얽힘 상태). $\square$

### 단계 8: 면적 법칙 예고 (Area Law Preview)

국소 해밀토니안 $H = \sum_{\langle i,j\rangle} h_{ij}$의 $d$차원 격자에서 지상 상태의 얽힘 엔트로피는 일반적으로 부분계 $A$의 **경계 넓이**에만 의존한다:

$$S_A \propto |\partial A| \sim L^{d-1}$$

여기서 $L$은 $A$의 선형 크기이다. 구체적으로:

- **비임계 $d$차원계** (질량 갭 존재): $S_A = O(L^{d-1})$ — 면적 법칙
- **1D 임계계** (CFT, 질량 갭 없음): $S_A = \dfrac{c}{3}\ln L + \mathrm{const}$ — 로그 보정
- **체적 법칙**(volume law): 무작위 상태 $S_A \sim L^d$ — 면적 법칙 위반, 높은 얽힘

면적 법칙은 국소성(locality)의 직접적 결과이다: 얽힘은 주로 $A$와 $B$의 경계 근처의 자유도 사이에서 생성된다. 이 단순한 스케일링이 홀로그래픽 원리(→ L5 holography)와 라유-타카야나기 공식의 근거가 된다. $\square$

---

## 🧪 실험·관측 증거

얽힘 엔트로피는 직접 측정하기 어렵지만, 다양한 방법으로 간접 검증된다.

**SWAP 시험 (SWAP Test)**  
두 복사본 $\rho_A \otimes \rho_A$를 준비하여 SWAP 연산의 기댓값을 측정하면 $\mathrm{Tr}(\rho_A^2)$를 얻는다. 2차 Rényi 엔트로피 $S_A^{(2)} = -\ln\mathrm{Tr}(\rho_A^2)$가 $S_A$의 하한을 제공한다. 이온 트랩, 초전도 큐비트, 광자 실험에서 구현되었다.

**랜덤 측정 (Shadow Tomography)**  
$2019$년 이후, 무작위 단일 연산자를 적용한 후 측정을 반복하여 Rényi 엔트로피를 추출하는 **양자 섀도우(classical shadow)** 기법이 중간 규모 양자 장치에서 검증되었다.

**응집 물질 실험**  
냉원자(cold atoms) 광격자 실험에서 이중 복사 기법(many-body interference)을 이용해 최대 수 사이트 크기의 부분계에 대한 2차 Rényi 엔트로피를 직접 측정하였다 (Greiner 그룹, 2015). 면적 법칙과 CFT 예측의 로그 보정이 $10\%$ 이내 정밀도로 확인되었다.

**중성자·X선 산란의 간접 증거**  
스핀 액체(quantum spin liquid)와 위상 절연체에서 **위상 얽힘 엔트로피(topological entanglement entropy)** $S_\mathrm{topo} = -\ln \mathcal{D}$ ($\mathcal{D}$: 총 양자 차원)의 존재가 산란 실험과 수치 시뮬레이션으로 뒷받침된다.

---

## 🔬 경계

얽힘 엔트로피가 **작동하지 않거나 수정이 필요한** 상황:

1. **혼합 전체 상태**: $\rho_{AB}$가 순수하지 않으면 $S_A \neq S_B$가 가능하며, $S_A$는 얽힘뿐 아니라 고전적 혼합도까지 포함한다. 이 경우 **얽힘 포메이션(entanglement of formation)**, **왜곡 가능 얽힘(distillable entanglement)** 등 별도 척도가 필요하다.

2. **다자 얽힘**: GHZ 상태처럼 3개 이상의 부분계가 얽힌 경우, 이분할 $S_A$만으로는 다자 얽힘 구조를 완전히 기술하지 못한다. **단량체 얽힘(monogamy of entanglement)**이라는 제약도 존재한다.

3. **체적 법칙 상태**: 양자 오류 정정 코드의 논리 큐비트 상태처럼 $S_A \propto |\mathrm{Vol}(A)|$인 상태는 면적 법칙을 위반한다. 이런 상태는 텐서 네트워크(MPS, PEPS 등)로 효율적으로 표현하기 어렵다.

4. **발산 문제 (QFT)**: 연속 양자 장론에서 $S_A$는 자외선(UV) 발산을 포함한다. 격자 정규화 또는 차이(relative entropy)를 사용하여 유한한 물리량을 추출해야 한다.

5. **비평형·열적 상태**: 열 평형 상태 $\rho \propto e^{-\beta H}$에서도 얽힘 엔트로피를 정의할 수 있지만, 이것은 열역학적 엔트로피와 다르며 해석에 주의가 필요하다.

---

## 🧬 횡단 원리

얽힘 엔트로피는 다음 원리들과 깊이 연결된다:

**정보 = 물리 (It from Bit)**  
존 아치볼드 휠러의 격언처럼, 얽힘 엔트로피는 양자 정보가 물리적 구조를 결정한다는 구체적 사례이다. 슈미트 분해는 정보론의 SVD가 물리적 상태 구조를 정확히 드러냄을 보여준다 (→ L3 quantum-information).

**최대 엔트로피 원리**  
$S_A = \ln d$를 달성하는 최대 얽힘 상태는 $\rho_A = \mathbf{I}/d$로, 부분계에 대해 완전히 무작위한 상태이다. 이것은 제약 없는 혼합 상태의 최대 엔트로피 상태와 형식적으로 동일하다.

**노이즈–채널 이중성**  
$B$계를 측정하고 결과를 무시하면 $A$계는 $\rho_A$로 변환된다. 이는 양자 채널(quantum channel)의 관점에서 **환경과의 얽힘이 결잃음(decoherence)의 원천**임을 보여준다 (→ L3 quantum-information).

**단조성 (Monotonicity)**  
LOCC(국소 연산 + 고전 통신)에 대해 얽힘 엔트로피는 증가하지 않는다. 이는 얽힘이 자원으로서 LOCC만으로 생성될 수 없음을 의미한다. $\square$

---

## 🪜 창발

얽힘 엔트로피가 더 고차원적 구조로 이어지는 창발의 사다리:

**1단계: 슈미트 구조 → 텐서 네트워크**  
면적 법칙을 만족하는 상태는 **행렬 곱 상태(MPS)** 등 텐서 네트워크로 효율적으로 압축된다. 텐서 네트워크는 양자 다체 시뮬레이션(DMRG)의 수치적 기반이 된다.

**2단계: 얽힘 스케일링 → 임계 현상**  
1D 임계계에서 $S_A = (c/3)\ln L$의 계수 $c$는 공형 장론의 **중심 전하**이다. 얽힘 엔트로피가 임계 현상을 분류하는 양자 정보론적 척도가 된다.

**3단계: 면적 법칙 → 홀로그래픽 원리**  
면적 법칙 $S \propto |\partial A|$는 **경계 정보로 벌크를 재구성**하는 홀로그래픽 원리의 정보론적 근거이다. 라유-타카야나기 공식

$$S_A = \frac{\mathrm{Area}(\gamma_A)}{4G_N}$$

은 CFT의 얽힘 엔트로피 = AdS 벌크의 극소 곡면 넓이를 선언한다 (→ L5 holography).

**4단계: 얽힘 → 시공간 기하**  
Van Raamsdonk(2010)의 통찰: 두 CFT 사이의 얽힘이 사라지면 그에 대응하는 AdS 시공간이 두 조각으로 분리된다. "얽힘이 시공간을 엮는다(entanglement builds spacetime)" (→ L5, L6).

---

## 📐 예측·반증

얽힘 엔트로피 이론의 검증 가능한 예측들:

| 예측 | 조건 | 반증 조건 |
|------|------|-----------|
| $S_A = S_B$ | 전체 계가 순수 상태 | 순수 상태에서 $S_A \neq S_B$ 측정 |
| $0 \leq S_A \leq \ln\min(d_A,d_B)$ | 임의의 순수 상태 | 음수 얽힘 엔트로피 측정 |
| 벨 상태 $S_A = \ln 2$ | $|\Phi^+\rangle$ 정확 준비 | SWAP 시험 결과 $S_A \neq \ln 2$ |
| 분리 상태 $S_A = 0$ | 곱 상태 준비 | $S_A > 0$ 검출 |
| 면적 법칙 $S_A \propto L^{d-1}$ | 국소, 갭 있는 해밀토니안 | 체적 법칙 스케일링 $S_A \propto L^d$ 관측 |
| CFT 로그 보정 $(c/3)\ln L$ | 1D 임계 해밀토니안 | 비로그 스케일링 |

---

## 🤔 다음 질문

이 문서에서 다룬 내용은 더 깊은 질문들로 이어진다:

1. **$S_A$를 어떻게 직접 측정하는가?** — 양자 상태 단층 촬영(tomography)은 지수적 비용이 드는데, 더 효율적인 방법은? (→ L3 quantum-information, 05 양자 측정과 정보)

2. **얽힘 스펙트럼(entanglement spectrum)**이란 무엇인가? $\{\lambda_i\}$ 전체가 $S_A$ 하나보다 많은 정보를 담고 있는가?

3. **면적 법칙이 깨지는 위상적 상태는 어떻게 분류하는가?** 위상 얽힘 엔트로피 $S_\mathrm{topo}$는 무엇을 측정하는가?

4. **홀로그래픽 얽힘 엔트로피는 인과율을 어떻게 반영하는가?** Hubeny–Rangamani–Takayanagi(HRT) 공식과 코반트 엔트로피 (→ L5 holography)?

5. **블랙홀 정보 역설과 얽힘 엔트로피의 관계는?** 호킹 복사의 페이지 곡선(Page curve)은 왜 중요한가? (→ L5, L6)

6. **연속 텐서 네트워크(cMERA)는 AdS/CFT의 어떤 측면을 포착하는가?** (→ L5 holography)

---

🧩 **Principle** — 얽힘 엔트로피 $S_A = -\text{Tr}\,\rho_A\ln\rho_A$ 는 부분계가 얼마나 전체와 얽혀 있는지를 측정한다: 순수 얽힘 상태에서 $S_A = S_B$, 벨 상태에서 최대 $S_A = \ln 2$, 분리 가능 상태에서 $S_A = 0$.  
🔬 **Boundary** — 혼합 전체 상태에서는 $S_A \neq S_B$ 일 수 있어 얽힘 엔트로피가 얽힘의 척도가 아니게 되며, 다체계에서는 면적 법칙이 깨지는(체적 법칙) 특이 상태가 존재한다.  
🪜 **Emergence** — 면적 법칙 $S \propto \partial A$ 는 홀로그래픽 원리(→ L5 holography)와 라유-타카야나기(Ryu–Takayanagi) 공식으로 이어지며, 얽힘 엔트로피는 AdS/CFT에서 벌크 기하를 결정하는 정보가 된다(→ L5, L6).

---

### 실험 4 — 벨 상태 얽힘 엔트로피와 혼합도

```python
import numpy as np
from scipy.linalg import eigvalsh
import matplotlib.pyplot as plt

def partial_trace_B(rho_AB, dim_A, dim_B):
    """부분 대각합: ρ_A = Tr_B(ρ_AB)"""
    rho_A = np.zeros((dim_A, dim_A), dtype=complex)
    for j in range(dim_B):
        for k in range(dim_B):
            if j == k:
                # Extract the (dim_A × dim_A) block
                block = rho_AB[j*dim_A:(j+1)*dim_A, k*dim_A:(k+1)*dim_A]
                rho_A += block
    return rho_A

def von_neumann_entropy(rho):
    eigenvalues = eigvalsh(rho)
    eigenvalues = eigenvalues[eigenvalues > 1e-12]
    return -np.sum(eigenvalues * np.log(eigenvalues))

# === 벨 상태 분석 ===
print("=== 벨 상태 얽힘 엔트로피 ===\n")

# |Φ⁺⟩ = (|00⟩ + |11⟩)/√2
Phi_plus = np.array([1, 0, 0, 1]) / np.sqrt(2)
rho_AB = np.outer(Phi_plus, Phi_plus.conj())
rho_A = partial_trace_B(rho_AB, 2, 2)
rho_B_check = rho_AB[:2, :2] + rho_AB[2:, 2:]  # ρ_B similarly

S_A = von_neumann_entropy(rho_A)
print(f"|Φ⁺⟩ = (|00⟩+|11⟩)/√2:")
print(f"  ρ_A = Tr_B(ρ_AB) =\n{rho_A.real}")
print(f"  S_A = {S_A:.6f}  (이론: ln2 = {np.log(2):.6f})")
print(f"  ✓ 완전 혼합 큐비트 → 최대 얽힘")

# 분리 가능 상태: |00⟩
print(f"\n분리 가능 상태 |00⟩:")
psi_sep = np.array([1, 0, 0, 0])
rho_sep = np.outer(psi_sep, psi_sep.conj())
rho_A_sep = partial_trace_B(rho_sep, 2, 2)
S_A_sep = von_neumann_entropy(rho_A_sep)
print(f"  ρ_A = {rho_A_sep.real}")
print(f"  S_A = {S_A_sep:.6f}  (이론: 0 — 얽힘 없음)")

# θ로 매개변수화된 상태: cos θ|00⟩ + sin θ|11⟩
print(f"\n=== 얽힘 엔트로피 vs 얽힘 각도 ===")
theta_vals = np.linspace(0, np.pi/2, 100)
S_theta = []
for theta in theta_vals:
    psi = np.array([np.cos(theta), 0, 0, np.sin(theta)])
    rho = np.outer(psi, psi.conj())
    rho_A_th = partial_trace_B(rho, 2, 2)
    S_theta.append(von_neumann_entropy(rho_A_th))

# 이론값: S = -cos²θ ln cos²θ - sin²θ ln sin²θ
S_theory = np.array([-np.cos(t)**2 * np.log(np.cos(t)**2 + 1e-15) - np.sin(t)**2 * np.log(np.sin(t)**2 + 1e-15) for t in theta_vals])

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

ax1 = axes[0]
ax1.plot(theta_vals * 180 / np.pi, S_theta, 'b-', linewidth=2, label='수치 계산 S_A(θ)')
ax1.plot(theta_vals * 180 / np.pi, S_theory, 'r--', linewidth=2, label='이론: −cos²θ lncos²θ − sin²θ lnsin²θ')
ax1.axhline(y=np.log(2), color='green', linestyle=':', label=f'최대 얽힘 ln2 (θ=45°)')
ax1.axvline(x=45, color='gray', linestyle=':', alpha=0.7)
ax1.set_xlabel('얽힘 각도 θ [도]')
ax1.set_ylabel('얽힘 엔트로피 S_A [nat]')
ax1.set_title('cos θ|00⟩ + sin θ|11⟩ 의 얽힘 엔트로피\n(θ=0: 분리, θ=45°: 최대 얽힘 = 벨 상태)')
ax1.legend(fontsize=9)
ax1.grid(True, alpha=0.3)

# 오른쪽: 면적 법칙 예시 (1D 격자)
ax2 = axes[1]
L_vals = np.arange(1, 20)
# 1D 임계계: S ∝ (c/3) ln L (공형 장론)
c_eff = 1.0  # 자유 보존 페르미온의 중심 전하
S_area_1D = (c_eff / 3) * np.log(L_vals)
# 면적 법칙 (비임계): S ≈ const (경계만)
S_area_law = np.ones(len(L_vals)) * np.log(2)

ax2.plot(L_vals, S_area_1D, 'b-', linewidth=2, label='1D 임계계: S ∝ (c/3)ln L (체적→로그)')
ax2.plot(L_vals, S_area_law, 'r--', linewidth=2, label='비임계 1D: S ≈ const (면적 법칙)')
ax2.set_xlabel('부분계 크기 L (격자점 수)')
ax2.set_ylabel('얽힘 엔트로피 S_A')
ax2.set_title('면적 법칙 vs 임계계\n(홀로그래피 → L5)')
ax2.legend(fontsize=9)
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('entanglement_entropy.png', dpi=100, bbox_inches='tight')
plt.show()

print(f"\n=== 핵심 결과 ===")
print(f"벨 상태 S_A = ln2 = {np.log(2):.4f} (최대 얽힘)")
print(f"분리 가능 상태 S_A = 0 (얽힘 없음)")
print(f"순수 전체 상태: S_A = S_B (대칭성)")
```

---

## 📝 연습문제

**문제 1 (기초)** 벨 상태 $|\Psi^-\rangle = \dfrac{|01\rangle - |10\rangle}{\sqrt{2}}$ 의 환원 밀도 행렬 $\rho_A = \mathrm{Tr}_B\,\rho$ 를 명시적으로 계산하고 $S_A = \ln 2$ 를 확인하라.

<details><summary>풀이</summary>

전체 밀도 행렬을 전개한다:

$$\rho_{AB} = |\Psi^-\rangle\langle\Psi^-| = \frac{1}{2}\bigl(|01\rangle\langle 01| - |01\rangle\langle 10| - |10\rangle\langle 01| + |10\rangle\langle 10|\bigr)$$

4차원 공간의 기저 순서를 $\{|00\rangle, |01\rangle, |10\rangle, |11\rangle\}$으로 잡으면:

$$\rho_{AB} = \frac{1}{2}\begin{pmatrix}0&0&0&0\\0&1&-1&0\\0&-1&1&0\\0&0&0&0\end{pmatrix}$$

부분 대각합 $\rho_A = \mathrm{Tr}_B\,\rho_{AB}$: 기저 $|0\rangle_B$, $|1\rangle_B$로 분해하면

$$\rho_A = \langle 0|_B \rho_{AB} |0\rangle_B + \langle 1|_B \rho_{AB} |1\rangle_B$$

$\langle 0|_B \rho_{AB} |0\rangle_B$의 $(i,j)$ 성분은 $\rho_{(i0),(j0)}$이므로:

$$\langle 0|_B \rho_{AB} |0\rangle_B = \frac{1}{2}\begin{pmatrix}0&0\\0&1\end{pmatrix}, \quad \langle 1|_B \rho_{AB} |1\rangle_B = \frac{1}{2}\begin{pmatrix}1&0\\0&0\end{pmatrix}$$

따라서

$$\rho_A = \frac{1}{2}\begin{pmatrix}1&0\\0&1\end{pmatrix} = \frac{\mathbf{I}}{2}$$

고유값: $\lambda_1 = \lambda_2 = 1/2$. 얽힘 엔트로피:

$$S_A = -\frac{1}{2}\ln\frac{1}{2} - \frac{1}{2}\ln\frac{1}{2} = \ln 2 \quad \checkmark$$

이는 $|\Phi^+\rangle$과 동일한 결과이다. 모든 벨 상태는 $\rho_A = \mathbf{I}/2$이므로 최대 얽힘 엔트로피 $S_A = \ln 2$를 가진다.

</details>

---

**문제 2 (심화)** 3-큐비트 GHZ 상태 $|\mathrm{GHZ}\rangle = \dfrac{|000\rangle + |111\rangle}{\sqrt{2}}$ 에서 큐비트 $A$ (첫 번째 큐비트)의 환원 밀도 행렬과 얽힘 엔트로피 $S_A$ 를 구하라. $S_A$ 가 벨 상태와 같은가? 이것이 "다체 얽힘의 새로운 구조"를 시사하는 이유를 논하라.

<details><summary>풀이</summary>

전체 상태:

$$|\mathrm{GHZ}\rangle = \frac{1}{\sqrt{2}}\bigl(|0\rangle_A|00\rangle_{BC} + |1\rangle_A|11\rangle_{BC}\bigr)$$

전체 밀도 행렬:

$$\rho_{ABC} = \frac{1}{2}\bigl(|000\rangle\langle 000| + |000\rangle\langle 111| + |111\rangle\langle 000| + |111\rangle\langle 111|\bigr)$$

$BC$계를 부분 대각합으로 제거:

$$\rho_A = \mathrm{Tr}_{BC}\,\rho_{ABC} = \frac{1}{2}\bigl(|0\rangle_A\langle 0| \cdot \langle 00|00\rangle_{BC} + |1\rangle_A\langle 1| \cdot \langle 11|11\rangle_{BC}\bigr)$$

교차항은 $\langle 00|11\rangle_{BC} = 0$이므로 소멸. 따라서:

$$\rho_A = \frac{1}{2}|0\rangle_A\langle 0| + \frac{1}{2}|1\rangle_A\langle 1| = \frac{\mathbf{I}}{2}$$

얽힘 엔트로피: $S_A = \ln 2$

**벨 상태와의 비교**: 수치적으로 $S_A^\mathrm{GHZ} = S_A^\mathrm{Bell} = \ln 2$이다. 그러나 이것이 두 상태의 얽힘 구조가 같다는 의미는 **아니다**.

**다체 얽힘의 새로운 구조**:
- GHZ 상태에서 큐비트 $A$와 $B$ 사이의 얽힘을 측정하면 $S_{A|B} = ?$: $B$만 부분 대각합하면 $\rho_{AC}$를 구해야 한다. 계산하면 $\rho_{AC} = (|00\rangle\langle 00| + |11\rangle\langle 11|)/2$로, 이것은 **고전적 혼합**이며 얽힘이 없다!
- 즉 GHZ 상태는 어떤 두 큐비트 쌍도 순수하게 얽혀 있지 않으면서 **세 큐비트가 집단적으로** 얽혀 있다.
- 반면 벨 상태는 $A$-$B$ 이분할에서 최대 얽힘이다.

이를 **얽힘 단형성(monogamy of entanglement)**으로 이해할 수 있다: GHZ 상태에서 $A$의 얽힘이 $B$와 $C$ **모두**에 "분배"되어 있어, 개별 쌍의 얽힘이 0이 된다. $S_A$만으로는 이 구조를 포착하지 못하므로, 다체 얽힘을 기술하려면 얽힘 스펙트럼, 다자 얽힘 척도, 또는 이분할 전체 집합의 $S$ 값이 필요하다.

</details>

---

**문제 3 (논문 비평)** Ryu & Takayanagi (2006)의 홀로그래픽 얽힘 엔트로피 공식 $S_A = \mathrm{Area}(\gamma_A)/(4G_N)$ 는 면적 법칙의 어떤 일반화인가? 이것이 AdS/CFT에서 시공간 기하가 얽힘에서 창발한다는 주장을 어떻게 지지하는지 설명하라.

<details><summary>풀이</summary>

**면적 법칙의 일반화**:

응집 물질에서의 면적 법칙 $S_A \propto |\partial A|$는 **격자 상수**를 자외선 절단으로 사용하며, 비례 상수는 특정 이론에 의존한다. RT 공식은 이를 다음과 같이 일반화한다:

$$S_A = \frac{\mathrm{Area}(\gamma_A)}{4G_N}$$

여기서 $\gamma_A$는 CFT의 경계 부분계 $A$의 경계 $\partial A$에 끝나는 AdS 벌크의 **극소 공곡면(minimal codimension-2 surface)**이다. $G_N$은 벌크의 뉴턴 상수이다.

비교:
- 격자 면적 법칙: $S_A = \alpha \cdot |\partial A| / \epsilon^{d-1}$ ($\epsilon$: 격자 간격)
- RT 공식: $S_A = \mathrm{Area}(\gamma_A)/(4G_N)$

RT 공식은 격자 경계가 아니라 **벌크 기하학적 곡면의 넓이**를 사용하므로, UV 정규화 방식이 다르다. 그러나 $\epsilon \to 0$ 극한에서 선도항이 $|\partial A|$에 비례하는 면적 발산을 포함한다는 점에서 면적 법칙의 구조를 보존한다.

**시공간 창발 지지 논거**:

1. **역방향 구성**: RT 공식이 성립한다면, CFT의 얽힘 엔트로피 데이터로부터 벌크 기하를 **역산(reconstruct)**할 수 있다. 즉 $\{S_A\}_{A \subset \partial}$이 $\{\gamma_A\}$의 넓이를 결정하고, 이것이 벌크 계량(metric)을 결정한다.

2. **얽힘 결여 → 기하 분리**: Van Raamsdonk(2010)은 RT를 이용하여 두 CFT 사이의 얽힘이 0이 되면 대응하는 AdS 시공간(영원한 AdS 블랙홀, Maldacena ER = EPR)이 두 인과적으로 분리된 조각으로 나뉨을 보였다.

3. **Einstein 방정식의 창발**: Faulkner 외(2014)는 CFT의 얽힘 1차 변분 $\delta S_A = \delta\langle K_A\rangle$ (모듈러 해밀토니안)이 벌크의 선형화된 Einstein 방정식에 해당함을 증명했다.

4. **페이지 곡선 (Page Curve)**: 블랙홀 정보 역설의 해소에서 RT(와 그 일반화, 양자 극단 곡면 처방)는 호킹 복사의 엔트로피가 페이지 곡선을 따름을 예측—블랙홀 정보가 보존됨을 시사한다.

결론: RT 공식은 면적 법칙의 중력적 실현일 뿐 아니라, **경계 얽힘 구조 ↔ 벌크 기하**의 사전(dictionary)이다. 얽힘이 기하적 연결성(connectedness)을 결정하므로, "시공간은 얽힘으로 짜여 있다"는 명제를 정량적으로 뒷받침한다.

</details>

---

<div align="center">

[◀ 이전: 양자 정보 맛보기](./03-quantum-information-taste.md) · [📚 README](../README.md) · [다음: 양자 측정과 정보 ▶](./05-quantum-measurement-information.md)

</div>
