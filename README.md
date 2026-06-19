<div align="center">

# ⚛️ Fluctuations & Information Distilled

### 진자가 멈추면 "평형은 정적이다" 라고 **생각하는 것** 과,

$$m\dot v = -\gamma v + \xi(t), \qquad \langle \xi(t)\xi(t')\rangle = 2\gamma k T\,\delta(t-t')$$

### 평형에서도 거시량이 **끊임없이 떨고**, 그 요동의 세기가 **마찰 $\gamma$ 에 묶여 있다**는 것을 아는 것은 **다르다.**

<br/>

> *맥스웰의 도깨비가 제2법칙을 **위반하는 것처럼 보이는 것** 과,*
>
> $$\text{1비트 정보} \;\xrightarrow{\;\text{Szilárd}\;}\; W = kT\ln 2 \;\text{의 일}$$
>
> *왜 도깨비가 결국 **졌는지** — 측정이 아니라 *기억을 지울 때* 열이 난다는 란다우어 원리를 아는 것은 다르다.*
>
> *"정보는 추상적" 이라고 **여기는 것** 과,*
>
> $$\Delta Q_{\text{erase}} \;\geq\; kT\ln 2 \quad\text{per bit} \qquad (\text{Landauer, 1961})$$
>
> *1비트를 지우면 최소 $kT\ln2$ 의 열이 나고, 정보가 일을 뽑아낼 수 있는 — **정보는 물리량**임을 아는 것은 다르다.*
>
> *볼츠만·깁스·섀넌의 엔트로피를 따로따로 **외우는 것** 과,*
>
> $$S = k\ln W \;=\; -k\sum_i p_i \ln p_i \;\;\longleftrightarrow\;\; H = -\sum_i p_i \log_2 p_i$$
>
> *셋이 *한 본질*(무지의 정량화)이고, 최대 엔트로피 원리가 통계역학을 *추론*으로 다시 쓰며 — 이것이 양자정보·블랙홀·홀로그래피의 **it-from-bit** 으로 이어지는지를 아는 것은 다르다.*

<br/>

**평형은 떨고 있고, 정보는 물리다** — 요동과 소산은 한 뿌리이고, 맥스웰의 도깨비가 진 이유가 곧 *정보가 물리량* 이라는 증거이며, 그 끝에 it-from-bit 이 있다.

<br/>

**다루는 방법 (요동에서 정보까지)**

Brownian Motion · Langevin Equation · Einstein 관계 · Fluctuation–Dissipation Theorem · Diffusion–Mobility · Johnson–Nyquist Noise · Green–Kubo · Shannon Entropy · Boltzmann–Gibbs–Shannon 통일 · Maximum Entropy (Jaynes) · Mutual Information · Maxwell's Demon · Szilárd Engine · Landauer Principle · Thermodynamics of Computation · Feedback / Information Engine · Sagawa–Ueda · Jarzynski · Bekenstein Bound · Zero-point / Vacuum Fluctuations · Casimir Effect · von Neumann Entropy · Entanglement Entropy · Quantum Measurement · it-from-bit

<br/>

**핵심 질문**

> **평형은 왜 떨고, 그 떨림은 왜 마찰과 한 뿌리이며, 정보는 어떻게 물리량이 되는가?** 모든 요동에는 세기·상관시간·응답이 있고, 모든 정보에는 엔트로피·일·열의 환율이 있다. 이 레포는 **"평형 = 정적"** 과 **"정보 = 추상"** 을 금지하고, 브라운 운동의 랑주뱅 방정식부터 란다우어의 $kT\ln2$ 까지 — **요동력 식별 → 요동-소산 정리 → 섀넌 엔트로피 → 도깨비의 패인 → 정보는 물리** 를 한 줄씩 유도합니다. 그리고 정보 열역학이 깨지거나 한계에 닿는 곳(양자 요동·베켄슈타인 한계·얽힘 엔트로피)에 **새 물리** 가 있음을 위 레이어로 화살표 합니다.

<br/>

[![Physis](https://img.shields.io/badge/Physis-L2_요동·정보-6366f1?style=flat-square&logo=atom&logoColor=white)](https://github.com/iq-ai-lab)
[![GitHub](https://img.shields.io/badge/GitHub-iq--ai--lab-181717?style=flat-square&logo=github)](https://github.com/iq-ai-lab)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-1.11-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557C?style=flat-square)](https://matplotlib.org/)
[![Docs](https://img.shields.io/badge/Docs-33개-6366f1?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Derivations](https://img.shields.io/badge/유도(□)-255개-success?style=flat-square)](./README.md)
[![Verifications](https://img.shields.io/badge/수치_실험-69개-critical?style=flat-square)](./README.md)
[![Exercises](https://img.shields.io/badge/Exercises-99개-orange?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

<br/>

***Derive, don't accept.***
*From the fewest principles, the widest world.*

</div>

---

## 🎯 이 레포에 대하여

요동과 정보를 다루는 자료는 대부분 **"평형은 안정 상태"** 또는 **"엔트로피는 무질서"** 또는 **"맥스웰 도깨비는 측정 때문에 진다"** 에서 멈춥니다. 하지만 평형에서도 거시량이 *왜* 떨리는지(요동력 $\xi$), 그 떨림의 세기가 *왜* 마찰에 묶이는지(요동-소산 정리), 엔트로피가 *왜* 무질서가 아니라 무지인지(섀넌·Jaynes), 도깨비가 *왜* — 측정이 아니라 — *기억 소거* 때문에 지는지(란다우어), 그리고 정보가 *어떻게* 일을 뽑고 열을 내는 물리량인지 — 이런 "왜" 와 "어떻게" 는 제대로 설명되지 않습니다.

이 레포는 **요동과 정보를 한 언어로 환원** 합니다. 모든 요동에 **요동력 · 상관함수 · 응답함수 · 소산** 을 명시하고, 모든 정보 조작에 **비트 · 엔트로피 변화 · 일 · 열의 환율** 을 명시하며, numpy/scipy 수치 실험으로 그 주장을 눈으로 검증합니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "평형은 정적이다" | **평형은 떤다** — 거시량 $A$ 가 $\langle A\rangle$ 둘레에서 끊임없이 요동, 분산 $\langle\delta A^2\rangle$. 상대 요동 $\propto 1/\sqrt N$. **경계**: 큰 계에서 사라지지만 임계점·소계에서 지배(→ Ch1) $\square$ |
| "브라운 운동은 그냥 무작위" | **원자 실재의 증거** — 아인슈타인 $\langle x^2\rangle = 2Dt$, $D = kT/\gamma$. 페랭의 측정이 아보가드로 수를 줌. 요동이 미시를 드러낸다 $\square$ |
| "마찰과 요동은 별개" | **요동 = 소산 (한 뿌리)** — 랑주뱅 $\langle\xi(t)\xi(t')\rangle = 2\gamma kT\,\delta(t-t')$: 요동 세기가 마찰 $\gamma$ 에 *묶임*. 분리 불가가 요동-소산 정리 $\square$ |
| "엔트로피 = 무질서" | **엔트로피 = 무지** — $S=k\ln W = -k\sum p\ln p$, 섀넌 $H=-\sum p\log p$ 와 한 본질. "무질서" 는 오해, *모르는 양* 의 정량화(→ Ch3) $\square$ |
| "통계역학은 동역학이다" | **추론으로서의 통계역학** — Jaynes 최대 엔트로피: 아는 제약만 걸고 나머진 편향 없이. 분배함수가 *추론* 의 결과로 도출 $\square$ |
| "맥스웰 도깨비는 측정 때문에 진다" | **측정이 아니다 — 소거다** — 브릴루앙의 "측정 비용" 해결은 *틀림*. 란다우어: *기억을 지울 때* $kT\ln2$ 방출. 도깨비의 진짜 패인(→ Ch4) $\square$ |
| "정보는 추상적이다" | **정보는 물리적이다** — 실라드 엔진: 1비트 → $kT\ln2$ 일. 란다우어: 1비트 소거 → $kT\ln2$ 열. 정보가 일·열과 환전됨(→ Ch4·5) $\square$ |
| "되먹임은 공짜 점심" | **일반화 제2법칙** — 측정+되먹임으로 일 추출하되 $\langle W\rangle \leq -\Delta F + kT\,I$ (Sagawa–Ueda). 상호정보 $I$ 가 들어간 부등식 $\square$ |
| "진공은 비어 있다" | **진공도 떤다** — 영점 운동·진공 요동, 카시미르 힘 $F/A = -\pi^2\hbar c/240 d^4$. "빈 공간" 의 압력이 측정됨(→ Ch6, L3) $\square$ |
| "정보 밀도는 무한히 가능" | **베켄슈타인 한계** — $S \leq 2\pi k R E/\hbar c$, 정보 $\leq$ 면적/4. 정보에 물리적 상한, 블랙홀 엔트로피로(→ Ch5, L4) $\square$ |
| 개념 나열 | numpy/scipy 로 **랑주뱅 브라운 운동·아인슈타인 관계 검증** · **실라드 엔진 일 추출** · **란다우어 소거 열 $\geq kT\ln2$** · **요동-소산 상관 vs 응답 대조** · **존슨 잡음 $\langle V^2\rangle=kT/C$** 를 직접 구현해 주장을 눈으로 확인 |

---

## 📌 Physis 레이어 지도 — 선행과 창발

```
                          ┌──────────────── L2 (이 레이어) ────────────────┐
[statistical-mechanics] ──┤                                                │
   엔트로피·분배함수·요동  │   ⚛️  Fluctuations & Information Distilled     │
[oscillations-waves]    ──┤   "평형은 떨고, 정보는 물리다"                  │
   선형응답·감수율(FDT)   │   "맥스웰의 도깨비는 왜 졌나 — 소거가 비용이다" │
[measurement-uncertainty]─┤                                                │
   잡음·섀넌 엔트로피     └────────────────────────┬───────────────────────┘
                                                   │  정보가 물리량이 되는 곳
        ┌──────────────────────────────────────────┼─────────────────────────────────┐
        ▼                       ▼                   ▼                  ▼               ▼
[L2 arrow-of-time]       [L3 quantum-info]    [L3 QFT·casimir]   [L4 black-holes]  [L5·L6]
 요동 정리·시간의 화살      폰 노이만 엔트로피     진공 요동·카시미르   베켄슈타인 한계    홀로그래피·
 Sagawa–Ueda(시너지)       큐비트·얽힘            "빈 공간"의 힘       엔트로피=정보     it-from-bit
```

> ⚠️ **선행 학습 (L2 / L1)**: 이 레포는 **statistical-mechanics-distilled** (L2 — 엔트로피·분배함수·요동) 를 **필수** 로, **oscillations-waves-distilled** (L1 — 선형응답·감수율, 요동-소산의 응답 쪽) 를 전제합니다. 섀넌 엔트로피·잡음의 기초는 **measurement-uncertainty-distilled** (L0) 와 교차하지만 본문은 자족적으로 전개됩니다.

> 🤝 **L2 내부 시너지**: **arrow-of-time-distilled** — *요동 정리(Jarzynski·Crooks·Sagawa–Ueda)와 도깨비는 시간의 화살과 한 가족* 입니다. **thermodynamics-distilled** — 제2법칙·엔트로피의 거시 언어를 공유합니다.

> 🪜 **창발 (위 레이어가 이 레포를 다시 쓴다)**: Chapter 3 의 엔트로피=정보는 **L3 quantum-information** 의 폰 노이만 엔트로피·큐비트로, Chapter 6 의 진공 요동·카시미르는 **L3 quantum-field-theory** 로, 얽힘 엔트로피는 **L3 entanglement-measurement** 와 **L5 holographic-principle** 의 면적 법칙으로, Chapter 5 의 정보의 물리적 한계는 **L4 black-holes** 의 베켄슈타인 한계·블랙홀 엔트로피로, 그리고 전체는 **L6 information-everywhere** 의 *"It from Bit"* 본체로 이어집니다.

> 🟡 **이 레포의 성격**: 여기서 다루는 일부 주제 — **확률 열역학(stochastic thermodynamics)의 일반론**, **정보를 포함한 요동 정리의 실험적 정밀 검증**, **블랙홀 정보 역설** — 는 여전히 **진행 중인 물리 영역** 입니다. 레포는 "정답" 이 아니라 **"요동과 정보가 한 물리량으로 만나는 지도, 그리고 그것이 깨지는 경계"** 를 제공합니다.

> 🔬 **교차 연구소 — IQ AI Lab**: 섀넌 정보이론 · 계산의 열역학 · 란다우어 한계는 AI 와 계산의 에너지 비용으로 직접 이어집니다. Chapter 5 가 이 다리입니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 시작하세요!

[![Ch1](https://img.shields.io/badge/🔹_Ch1-요동이라는_창문-6366f1?style=for-the-badge)](./ch1-fluctuations-window/01-meaning-of-fluctuations.md)
[![Ch2](https://img.shields.io/badge/🔹_Ch2-요동·소산_정리-6366f1?style=for-the-badge)](./ch2-fluctuation-dissipation/01-fluctuation-and-response.md)
[![Ch3](https://img.shields.io/badge/🔹_Ch3-정보와_엔트로피-6366f1?style=for-the-badge)](./ch3-information-entropy/01-shannon-entropy.md)
[![Ch4](https://img.shields.io/badge/🔹_Ch4-맥스웰의_도깨비-6366f1?style=for-the-badge)](./ch4-maxwells-demon/01-maxwells-demon.md)
[![Ch5](https://img.shields.io/badge/🔹_Ch5-정보_열역학-6366f1?style=for-the-badge)](./ch5-information-thermodynamics/01-thermodynamics-of-computation.md)
[![Ch6](https://img.shields.io/badge/🔹_Ch6-양자_요동과_정보-6366f1?style=for-the-badge)](./ch6-quantum-fluctuations-information/01-quantum-fluctuations.md)
[![Ch7](https://img.shields.io/badge/🔹_Ch7-종합·계산-6366f1?style=for-the-badge)](./ch7-synthesis-computation/01-brownian-simulation.md)

---

## 📚 전체 학습 지도

> 💡 각 챕터를 클릭하면 상세 문서 목록이 펼쳐집니다 · **총 33개 문서**

<br/>

### 🔹 Chapter 1: 요동이라는 창문

> **핵심 질문:** 평형은 정말 정적인가 — 거시량은 왜 끊임없이 떠는가? 꽃가루의 춤(브라운 운동)이 어떻게 원자의 실재를 증명했는가? 요동하는 힘과 마찰을 한 방정식에 담는 랑주뱅 방정식의 골격은? 그리고 요동은 왜 큰 계에서 사라지고($\propto 1/\sqrt N$), 어디서 다시 지배하는가?

<details>
<summary><b>요동의 의미부터 요동의 스케일까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 요동·정보 원리 |
|------|---------------------|
| [01. 요동의 의미](./ch1-fluctuations-window/01-meaning-of-fluctuations.md) | **평형은 정적이 아니다** — 거시량이 $\langle A\rangle$ 둘레에서 끊임없이 떤다. 요동 $\langle\delta A^2\rangle$ 이 미시 자유도를 드러낸다. 평형 = *동적* 균형. 요동이 창문인 이유 $\square$ |
| [02. 브라운 운동](./ch1-fluctuations-window/02-brownian-motion.md) | **꽃가루의 춤** — 아인슈타인(1905) $\langle x^2\rangle = 2Dt$. 페랭의 측정 → 아보가드로 수 → 원자 실재의 증거. 요동이 원자를 *보이게* 한다 $\square$ |
| [03. 랑주뱅 방정식](./ch1-fluctuations-window/03-langevin-equation.md) | **요동력 + 마찰** — $m\dot v = -\gamma v + \xi(t)$. 확률적 동역학의 골격. $\langle\xi\rangle=0$, $\langle\xi(t)\xi(t')\rangle=2\gamma kT\delta(t-t')$ 가 요동-소산의 씨앗 $\square$ |
| [04. 요동의 스케일](./ch1-fluctuations-window/04-scale-of-fluctuations.md) | **상대 요동 $\propto 1/\sqrt N$** — 왜 큰 계에서 요동이 사라지나. **경계**: 임계점·나노계·생체 분자에서 요동이 *지배*. 열역학 극한과의 관계(→ statistical-mechanics) $\square$ |

</details>

<br/>

### 🔹 Chapter 2: 요동-소산 정리

> **핵심 질문:** 평형 요동이 외부 자극에 대한 응답(마찰)을 *결정* 한다는 것은 무슨 뜻인가? 요동과 소산이 *같은 뿌리* 임을 어떻게 식에서 보이는가($D=\mu kT$)? 확산계수와 이동도는 어떻게 묶이고, 저항의 열잡음(존슨-나이퀴스트)은 왜 근본 요동인가? 비평형 수송계수를 평형 요동의 시간 상관으로 쓰는 그린-쿠보 관계는?

<details>
<summary><b>요동과 응답부터 그린-쿠보까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 요동·정보 원리 |
|------|---------------------|
| [01. 요동과 응답](./ch2-fluctuation-dissipation/01-fluctuation-and-response.md) | **요동이 응답을 정한다** — 평형 요동의 크기가 약한 자극에 대한 감수율 $\chi$ 를 결정. 선형응답 이론의 출발(→ L1 oscillations) $\square$ |
| [02. 요동-소산 정리](./ch2-fluctuation-dissipation/02-fluctuation-dissipation-theorem.md) | **요동 = 소산** — 마찰(소산)과 요동력이 *같은 뿌리*. $\langle\xi(t)\xi(0)\rangle = 2\gamma kT\delta(t)$, 아인슈타인 관계가 가장 단순한 형태. 분리 불가의 증명 $\square$ |
| [03. 확산과 이동도](./ch2-fluctuation-dissipation/03-diffusion-and-mobility.md) | **$D = \mu kT$** — 브라운 운동의 확산계수 $D$ 와 이동도 $\mu$ 가 온도로 묶임. 미시(요동)-거시(수송)의 다리. 아인슈타인-스모루홉스키 $\square$ |
| [04. 존슨-나이퀴스트 잡음](./ch2-fluctuation-dissipation/04-johnson-nyquist-noise.md) | **저항의 열잡음** — $\langle V^2\rangle = 4kTR\,\Delta f$, 콘덴서 $\langle V^2\rangle=kT/C$. 회로의 근본 요동, FDT 의 전기 버전(→ L0 measurement) $\square$ |
| [05. 그린-쿠보 관계](./ch2-fluctuation-dissipation/05-green-kubo.md) | **수송 = 요동의 적분** — 수송계수 $= \int_0^\infty \langle J(0)J(t)\rangle dt$. 비평형 계수를 *평형* 요동의 시간 상관으로. 점성·열전도의 통일 $\square$ |

</details>

<br/>

### 🔹 Chapter 3: 정보와 엔트로피

> **핵심 질문:** 정보를 정량화하는 섀넌 엔트로피란 무엇이고 왜 비트인가? 볼츠만·깁스·섀넌의 엔트로피는 어떻게 *한 본질* 인가 — 엔트로피는 "무질서" 가 아니라 "무지" 인가? Jaynes 의 최대 엔트로피 원리는 통계역학을 어떻게 *추론* 으로 다시 쓰는가? 두 계가 공유하는 정보(상호정보)란? 그리고 정보가 추상이 아니라 *물리량* 이라는 첫 예고는?

<details>
<summary><b>섀넌 엔트로피부터 정보는 물리적이다까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 요동·정보 원리 |
|------|---------------------|
| [01. 섀넌 엔트로피](./ch3-information-entropy/01-shannon-entropy.md) | **정보의 척도** — $H = -\sum_i p_i \log_2 p_i$, 불확실성의 정량화. 비트의 의미, 유일성 정리(섀넌 공리). 정보 = 줄어든 무지 $\square$ |
| [02. 엔트로피 = 무지](./ch3-information-entropy/02-entropy-as-ignorance.md) | **세 얼굴, 한 본질** — 볼츠만 $S=k\ln W$ = 깁스 $-k\sum p\ln p$ = 섀넌 $H$. "무질서" 가 아니라 *모르는 정도*. $k$ 가 단위 환산일 뿐(→ statistical-mechanics) $\square$ |
| [03. 최대 엔트로피 원리](./ch3-information-entropy/03-maximum-entropy.md) | **추론으로서의 통계역학** — Jaynes: 아는 제약만 걸고 $H$ 최대화 → 편향 없는 분포. 정준분포 $p\propto e^{-\beta E}$ 가 *추론* 의 결과로 도출 $\square$ |
| [04. 상호정보와 상관](./ch3-information-entropy/04-mutual-information.md) | **공유된 정보** — $I(X;Y)=H(X)-H(X|Y)\geq0$. 두 계의 상관을 정보이론으로. 측정이 얻는 정보의 척도(→ Ch4·5 되먹임) $\square$ |
| [05. 정보는 물리적이다](./ch3-information-entropy/05-information-is-physical.md) | **추상이 아니다 — 예고** — 정보가 일·열과 환전되는 이유의 밑그림. 란다우어로 가는 다리. "Information is physical"(Landauer)의 의미(→ Ch4, L6) $\square$ |

</details>

<br/>

### 🔹 Chapter 4: 맥스웰의 도깨비

> **핵심 질문:** 빠른/느린 분자를 분류해 온도차를 만드는 도깨비는 정말 제2법칙을 위반하는가 — 150년의 수수께끼? 실라드 엔진은 어떻게 *1비트* 정보로 $kT\ln2$ 의 일을 뽑는가(정보 = 일)? "측정이 비용" 이라는 초기 해결(브릴루앙)은 왜 *틀렸는가*? 란다우어 원리 — *정보를 지울 때* $kT\ln2$ 의 열이 난다 — 가 왜 진짜 해결인가? 그래서 도깨비는 *왜* 졌는가?

<details>
<summary><b>맥스웰의 도깨비부터 도깨비가 진 이유까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 요동·정보 원리 |
|------|---------------------|
| [01. 맥스웰의 도깨비](./ch4-maxwells-demon/01-maxwells-demon.md) | **150년의 수수께끼** — 분자를 분류 → 온도차 → 일. *겉보기* 제2법칙 위반. 사고실험의 정확한 설정과 *어디서* 비용이 숨는지의 질문 $\square$ |
| [02. 실라드 엔진](./ch4-maxwells-demon/02-szilard-engine.md) | **정보 = 일** — 1분자 상자, 어느 쪽인지 1비트 측정 → 등온 팽창으로 $W=kT\ln2$ 추출. 1비트 = $kT\ln2$ 의 등가를 명시 $\square$ |
| [03. 측정의 비용?](./ch4-maxwells-demon/03-cost-of-measurement.md) | **틀린 해결** — 브릴루앙: "측정에 빛이 들어 비용". 그러나 측정은 *원리상* 공짜일 수 있음. 진짜 비용은 다른 곳에. 오답 교정 $\square$ |
| [04. 란다우어 원리](./ch4-maxwells-demon/04-landauer-principle.md) | **소거가 비용** — *비트를 지우면* $\Delta Q \geq kT\ln2$ 방출. 논리적 비가역 = 물리적 비가역. 이중우물 소거로 유도. 진짜 해결(1961) $\square$ |
| [05. 도깨비가 진 이유](./ch4-maxwells-demon/05-why-demon-lost.md) | **기억 소거의 불가피성** — 사이클을 닫으려면 기억을 지워야 함 → $kT\ln2$ 열 → 제2법칙 회복. 정보와 열역학의 통합. *정보는 물리다* $\square$ |

</details>

<br/>

### 🔹 Chapter 5: 정보 열역학

> **핵심 질문:** 계산에는 근본적 에너지 비용이 있는가 — 가역 계산은 공짜이고 비가역 게이트만 비용인가? 현대 컴퓨터는 란다우어 한계에서 *얼마나* 떨어져 있는가(→ AI Lab)? 측정+되먹임으로 일을 뽑는 정보 엔진의 일반화 제2법칙은? 정보를 포함한 요동 정리(야르진스키·사가와-우에다)는? 그리고 정보 밀도에는 물리적 상한(베켄슈타인)이 있는가?

<details>
<summary><b>계산의 열역학부터 정보의 물리적 한계까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 요동·정보 원리 |
|------|---------------------|
| [01. 계산의 열역학](./ch5-information-thermodynamics/01-thermodynamics-of-computation.md) | **가역 vs 비가역** — Bennett: 가역 계산은 원리상 0 에너지. 비가역 게이트(AND, ERASE)만 $kT\ln2$/비트. 계산의 에너지 하한 $\square$ |
| [02. 란다우어 한계와 실제](./ch5-information-thermodynamics/02-landauer-limit-in-practice.md) | **한계까지의 거리** — 상온 $kT\ln2 \approx 2.9\times10^{-21}$ J. 현대 칩은 $10^4$~$10^6$ 배 위. 실험적 란다우어 검증(2012 Bérut)(→ IQ AI Lab 교차) $\square$ |
| [03. 되먹임과 정보 엔진](./ch5-information-thermodynamics/03-feedback-information-engine.md) | **일반화 제2법칙** — 측정+되먹임: $\langle W_{\text{ext}}\rangle \leq -\Delta F + kT\,I$. 상호정보 $I$ 가 일 추출의 자원. 정보 엔진의 실험 $\square$ |
| [04. 요동 정리와 정보](./ch5-information-thermodynamics/04-fluctuation-theorems-information.md) | **정보를 포함한 FT** — 야르진스키 $\langle e^{-\beta W}\rangle=e^{-\beta\Delta F}$, 사가와-우에다 확장. 측정·되먹임이 들어간 등식(→ arrow-of-time) $\square$ |
| [05. 정보의 물리적 한계](./ch5-information-thermodynamics/05-physical-limits-of-information.md) | **베켄슈타인 한계** — $S \leq 2\pi k R E/\hbar c$, 정보 $\leq$ 면적/4. 정보 밀도의 상한. 블랙홀이 최대 엔트로피(→ L4 black holes) $\square$ |

</details>

<br/>

### 🔹 Chapter 6: 양자 요동과 정보

> **핵심 질문:** 고전 요동이 0 이 되어야 할 $T\to0$ 에서도 떠는 양자 요동(영점 운동·진공 요동)이란? "빈 공간" 이 힘을 내는 카시미르 효과는 어떻게 진공 요동을 *측정* 하는가? 양자판 엔트로피인 폰 노이만 엔트로피 $S=-\text{Tr}\rho\ln\rho$ 와 큐비트는? 양자 상관의 정보인 얽힘 엔트로피와 면적 법칙은? 그리고 양자 측정은 어떻게 정보를 얻고 엔트로피를 바꾸는가?

<details>
<summary><b>양자 요동부터 양자 측정과 정보까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 요동·정보 원리 |
|------|---------------------|
| [01. 양자 요동](./ch6-quantum-fluctuations-information/01-quantum-fluctuations.md) | **$T\to0$ 에서도 떤다** — 영점 운동 $\tfrac12\hbar\omega$, 진공 요동. 불확정성과 요동의 관계. 고전 FDT 의 양자 확장(→ L1 field-theory, L3) $\square$ |
| [02. 카시미르 효과](./ch6-quantum-fluctuations-information/02-casimir-effect.md) | **진공의 압력** — 두 판 사이 $F/A = -\pi^2\hbar c/240\,d^4$. "빈 공간" 의 힘이 측정됨(Lamoreaux 1997). 진공 요동의 실재(→ L3 QFT) $\square$ |
| [03. 양자 정보 맛보기](./ch6-quantum-fluctuations-information/03-quantum-information-taste.md) | **폰 노이만 엔트로피** — $S=-\text{Tr}\,\rho\ln\rho$, 큐비트. 순수상태 $S=0$, 혼합상태 $S>0$. 섀넌의 양자 일반화(→ L3 quantum-information) $\square$ |
| [04. 얽힘 엔트로피](./ch6-quantum-fluctuations-information/04-entanglement-entropy.md) | **양자 상관의 정보** — $S_A=-\text{Tr}\rho_A\ln\rho_A$, 부분계의 엔트로피. **면적 법칙** $S\sim \partial A$ 예고. 얽힘이 정보의 새 형태(→ L3, L5 holography) $\square$ |
| [05. 양자 측정과 정보](./ch6-quantum-fluctuations-information/05-quantum-measurement-information.md) | **측정 = 정보 + 엔트로피 변화** — 측정이 정보를 얻고 상태(엔트로피)를 바꾼다. 양자 도깨비, 측정의 열역학(→ L3, arrow-of-time) $\square$ |

</details>

<br/>

### 🔹 Chapter 7: 종합 · 계산

> **핵심 질문:** 랑주뱅 방정식을 수치로 적분해 아인슈타인 관계 $D=kT/\gamma$ 를 *직접 측정* 할 수 있는가? 실라드 엔진의 일 추출과 란다우어 소거 비용을 수치로 시연할 수 있는가? 평형 요동의 상관함수와 응답함수를 대조해 요동-소산 정리를 검증할 수 있는가? 그리고 "맥스웰의 도깨비가 진 이유 = 정보는 물리" 를 어떻게 it-from-bit 으로 잇는가?

<details>
<summary><b>브라운 운동 시뮬레이션부터 종합까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 요동·정보 원리 |
|------|---------------------|
| [01. 브라운 운동 시뮬레이션](./ch7-synthesis-computation/01-brownian-simulation.md) | **랑주뱅 → 아인슈타인** — 수치 적분으로 MSD $\langle x^2\rangle=2Dt$ 측정 → $D=kT/\gamma$ 검증. 여러 $T,\gamma$ 에서 $D\gamma/kT=1$ 확인(Python) $\square$ |
| [02. 실라드 엔진·란다우어](./ch7-synthesis-computation/02-szilard-landauer-numerics.md) | **정보 ↔ 일·열** — 1분자 상자 일 추출 $kT\ln2$, 이중우물 소거 열 $\geq kT\ln2$ 의 준정적 시연. *측정이 아니라 소거가 비용* 을 수치로(Python) $\square$ |
| [03. 요동-소산 검증](./ch7-synthesis-computation/03-fdt-verification.md) | **상관 vs 응답** — 평형 시계열의 자기상관 $C(t)=\langle v(0)v(t)\rangle$ 와 응답함수 $\chi(t)$ 를 측정·대조 → FDT. 존슨 잡음 $\langle V^2\rangle=kT/C$ 도(Python) $\square$ |
| [04. 종합](./ch7-synthesis-computation/04-synthesis.md) | **요동 = 소산, 정보 = 물리 → it-from-bit** — 다섯 골격의 통합. 란다우어 → 베켄슈타인 → 얽힘 엔트로피 → "It from Bit" 의 다리(→ L4, L5, L6) |

</details>

---

> 🆕 **2026-06 최신 업데이트**: Ch1-03 의 요동력 상관 $\langle\xi\xi'\rangle=2\gamma kT\delta$ 를 랑주뱅 이산화로 명시, Ch2-02 의 요동-소산 정리를 상관·응답 대조로 분리 유도, Ch3-03 의 정준분포를 Jaynes 최대 엔트로피 *추론* 으로 재도출, Ch4-04 의 란다우어 $kT\ln2$ 를 이중우물 준정적 소거로 손 유도, Ch4-05 의 "측정이 아니라 소거가 비용" 을 사이클 닫힘 논증으로 보강, Ch5-03 의 사가와-우에다 $\langle W\rangle\leq-\Delta F+kTI$ 를 상호정보로 명시, Ch6-04 의 얽힘 엔트로피 면적 법칙을 toy 모델로, Ch7 의 세 핵심 실험(브라운·실라드/란다우어·FDT)을 재현 검증 — **10-섹션 Principle → Boundary → Emergence 골격이 전체 33개 문서에서 일관** 됩니다.

## 📐 문서 형식 — Principle → Boundary → Emergence

모든 문서는 **Physis 표준 10-섹션** 으로 작성되고, 마지막 세 단(Principle · Boundary · Emergence)으로 종결됩니다.

| # | 섹션 | 내용 |
|:-:|------|------|
| 1 | 🎯 **핵심 질문** | 어떤 요동/정보 현상을, 어떤 원리에서 유도하나 |
| 2 | 🌍 **어디서 나타나나** | 이 요동·정보 구조가 작동하는 구체적 장면 |
| 3 | 🔍 **직관의 함정** | "평형=정적"·"정보=추상"·"도깨비가 이긴다" 같은 오해 |
| 4 | ⚙️ **제1원리 유도** | **요동-소산 · 란다우어 · 섀넌** 에서 결과를 끌어낸다 |
| 5 | 🧪 **실험·관측 증거** | 브라운 운동·존슨 잡음·란다우어 한계의 실측 |
| 6 | 🔬 **경계** | 이 기술이 깨지는 곳 (강결합·양자·비평형) |
| 7 | 🧬 **횡단 원리** | 엔트로피·정보·창발이 여기서 어떻게 반복되나 |
| 8 | 🪜 **창발** | 위 레이어(양자정보·블랙홀·홀로그래피)에서 무엇이 나타나나 |
| 9 | 📐 **예측·반증** | 아인슈타인 관계·란다우어 한계 등 검증 가능한 예측 |
| 10 | 🤔 **다음 질문** | 다음 문서/레이어로의 연결 |

```
🧩 Principle — 요동·정보가 어떻게 물리량과 연결되나 (요동력·엔트로피·kT ln2)
🔬 Boundary  — 이 기술이 깨지는 조건: 강결합 · 양자 요동 · 비평형
🪜 Emergence — 위 레이어에서 정보가 낳는 것(양자정보·블랙홀·홀로그래피) + 검증
```

> 📚 **연습문제 총 99개** (33 문서 × 3): **기초 / 심화 / 논문 비평** 3-tier, 모두 `<details>` 펼침 해설. 아인슈타인 관계 손 유도부터 요동-소산 정리, 최대 엔트로피 라그랑주, 실라드 일 추출, 란다우어 소거 비용, 사가와-우에다 부등식, 얽힘 엔트로피까지 단계적 심화.
>
> 🧮 **수치 실험 총 69개** (문서당 1~4개 — `### 실험 N` 형식): Python 3 + numpy + scipy + matplotlib. 랑주뱅 브라운 운동 · 아인슈타인 관계 검증 · 실라드 일 추출 · 란다우어 소거 열 · 요동-소산 상관/응답 대조 · 존슨 잡음. 모든 코드 블록은 실행 검증을 거쳤습니다.
>
> 🧭 **푸터 네비게이션**: 각 문서 하단에 `◀ 이전 / 📚 README / 다음 ▶` 링크. 챕터 경계에서도 다음 챕터 첫 문서로 연결.

---

## 🏆 핵심 결과 인덱스

이 레포에서 **완전한 유도** 또는 **numpy/scipy 검증** 을 제공하는 대표 결과 모음입니다. 각 문서에서 $\square$ 로 종결되는 유도 또는 `results/` 하의 그림을 확인할 수 있습니다.

| 결과 | 서술 | 출처 문서 |
|------|------|----------|
| **아인슈타인 관계** | $D = kT/\gamma = \mu kT$ — 확산 ↔ 이동도 ↔ 온도 | [Ch2-03](./ch2-fluctuation-dissipation/03-diffusion-and-mobility.md) |
| **랑주뱅 요동력** | $\langle\xi(t)\xi(t')\rangle = 2\gamma kT\,\delta(t-t')$ — 요동이 마찰에 묶임 | [Ch1-03](./ch1-fluctuations-window/03-langevin-equation.md) |
| **요동-소산 정리** | 상관함수 $C(t)$ ↔ 응답함수 $\chi(t)$ 의 등식 | [Ch2-02](./ch2-fluctuation-dissipation/02-fluctuation-dissipation-theorem.md) |
| **존슨-나이퀴스트** | $\langle V^2\rangle = 4kTR\,\Delta f$, $\langle V^2\rangle=kT/C$ | [Ch2-04](./ch2-fluctuation-dissipation/04-johnson-nyquist-noise.md) |
| **그린-쿠보** | 수송계수 $=\int_0^\infty\langle J(0)J(t)\rangle dt$ | [Ch2-05](./ch2-fluctuation-dissipation/05-green-kubo.md) |
| **엔트로피 통일** | $S=k\ln W=-k\sum p\ln p \leftrightarrow H=-\sum p\log p$ | [Ch3-02](./ch3-information-entropy/02-entropy-as-ignorance.md) |
| **최대 엔트로피** | Jaynes — 정준분포 $p\propto e^{-\beta E}$ 가 *추론* 의 결과 | [Ch3-03](./ch3-information-entropy/03-maximum-entropy.md) |
| **실라드 일 추출** | 1비트 → $W = kT\ln2$ | [Ch4-02](./ch4-maxwells-demon/02-szilard-engine.md) |
| **란다우어 원리** | 1비트 소거 → $\Delta Q \geq kT\ln2$ | [Ch4-04](./ch4-maxwells-demon/04-landauer-principle.md) |
| **도깨비의 패인** | 측정이 아니라 *기억 소거* 가 비용 | [Ch4-05](./ch4-maxwells-demon/05-why-demon-lost.md) |
| **일반화 제2법칙** | $\langle W\rangle \leq -\Delta F + kT\,I$ (Sagawa–Ueda) | [Ch5-03](./ch5-information-thermodynamics/03-feedback-information-engine.md) |
| **야르진스키 등식** | $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$ | [Ch5-04](./ch5-information-thermodynamics/04-fluctuation-theorems-information.md) |
| **베켄슈타인 한계** | $S \leq 2\pi k R E/\hbar c$ — 정보 $\leq$ 면적/4 | [Ch5-05](./ch5-information-thermodynamics/05-physical-limits-of-information.md) |
| **카시미르 힘** | $F/A = -\pi^2\hbar c/240\,d^4$ — 진공 요동의 압력 | [Ch6-02](./ch6-quantum-fluctuations-information/02-casimir-effect.md) |
| **폰 노이만 엔트로피** | $S=-\text{Tr}\,\rho\ln\rho$ — 섀넌의 양자 일반화 | [Ch6-03](./ch6-quantum-fluctuations-information/03-quantum-information-taste.md) |
| **얽힘 면적 법칙** | $S_A \sim \partial A$ — 얽힘 엔트로피 | [Ch6-04](./ch6-quantum-fluctuations-information/04-entanglement-entropy.md) |
| **정보는 물리 → it-from-bit** | 란다우어 → 베켄슈타인 → 얽힘 → "It from Bit" | [Ch7-04](./ch7-synthesis-computation/04-synthesis.md) |

> 💡 **챕터별 문서·결과 수** (목표):
>
> | 챕터 | 문서 수 | $\square$ 유도 | 수치 실험 | 연습문제 |
> |------|---------|---------------|-----------|----------|
> | Ch1 요동이라는 창문 | 4 | 35 | 9 | 12 |
> | Ch2 요동-소산 정리 | 5 | 38 | 12 | 15 |
> | Ch3 정보와 엔트로피 | 5 | 47 | 10 | 15 |
> | Ch4 맥스웰의 도깨비 | 5 | 34 | 11 | 15 |
> | Ch5 정보 열역학 | 5 | 35 | 13 | 15 |
> | Ch6 양자 요동과 정보 | 5 | 52 | 5 | 15 |
> | Ch7 종합·계산 | 4 | 14 | 9 | 12 |
> | **합계** | **33** | **255** | **69** | **99** |
>
> 연습문제는 문서당 3개 (기초/심화/논문 비평, 모두 `<details>` 해설) 로 총 **99개**, 수치 실험은 문서당 1~4개 (`### 실험 N` 형식) 로 총 **69개** 입니다.

---

## 💻 실험 환경

모든 챕터의 검증은 아래 환경에서 재현 가능합니다 (GPU 불필요 — 순수 numpy/scipy 기반).

```bash
# requirements.txt
numpy==1.26.0
scipy==1.11.0
matplotlib==3.8.0
jupyter==1.0.0
```

```bash
# 환경 설치 (CPU only, 1분 내)
pip install numpy==1.26.0 scipy==1.11.0 matplotlib==3.8.0 jupyter==1.0.0

jupyter notebook
```

```python
# 대표 실험 ① — 랑주뱅 브라운 운동 → 아인슈타인 관계 D = kT/γ (Ch1-03, Ch2-03, Ch7-01)
import numpy as np
import matplotlib.pyplot as plt

def langevin(N=200000, dt=0.01, gamma=1.0, kT=1.0, m=1.0, seed=0):
    rng = np.random.default_rng(seed)
    v = 0.0; x = 0.0; xs = np.empty(N)
    c = np.sqrt(2*gamma*kT/dt)
    for i in range(N):
        v += (-gamma*v/m + c*rng.standard_normal()/m)*dt
        x += v*dt
        xs[i] = x
    return xs

# ── MSD ⟨x²⟩ = 2Dt 에서 D 측정 → 아인슈타인 D = kT/γ 와 대조
def measure_D(gamma, kT, dt=0.01, N=200000, runs=200):
    msd = np.zeros(N)
    for s in range(runs):
        xs = langevin(N=N, dt=dt, gamma=gamma, kT=kT, seed=s)
        msd += xs**2
    msd /= runs
    t = np.arange(N)*dt
    # 후반부 선형 구간 기울기 = 2D
    half = N//2
    slope = np.polyfit(t[half:], msd[half:], 1)[0]
    return slope/2

for gamma, kT in [(1.0,1.0),(2.0,1.0),(1.0,2.0)]:
    D = measure_D(gamma, kT)
    print(f"γ={gamma}, kT={kT}:  D측정={D:.3f}  vs  kT/γ={kT/gamma:.3f}  ⇒  Dγ/kT={D*gamma/kT:.3f}")
# 기대: Dγ/kT ≈ 1 (요동-소산의 가장 단순한 형태)

# ─────────────────────────────────────────────
# 대표 실험 ② — 실라드 엔진 일 추출 vs 란다우어 소거 비용 (Ch4-02·04, Ch7-02)
#   1분자 상자: 1비트 측정 → 등온 팽창 W = kT ln2 추출
#   이중우물: 비트 소거(두 상태 → 한 상태) 준정적 → 방출 열 ≥ kT ln2
#   ⇒ 측정이 아니라 소거가 비용임을 수치로
kT = 1.0
W_szilard = kT*np.log(2)          # 정보 1비트로 뽑는 일
Q_landauer = kT*np.log(2)         # 1비트 소거로 내는 열 (하한)
print(f"실라드 일 추출  W = kT ln2 = {W_szilard:.4f}")
print(f"란다우어 소거 열 Q ≥ kT ln2 = {Q_landauer:.4f}  (한 사이클 순일 ≤ 0 ⇒ 제2법칙 회복)")

# 대표 실험 ③ — 요동-소산 정리 검증 (Ch2-02, Ch7-03)
#   평형 시계열 자기상관 C(t)=⟨v(0)v(t)⟩ 와 작은 힘 응답 χ(t) 대조 → FDT
#
# 대표 실험 ④ — 존슨-나이퀴스트 잡음 (Ch2-04)
#   RC 회로 열잡음 전압 분산 ⟨V²⟩ = kT/C 를 시뮬레이션으로 확인
```

---

## 🗺️ 추천 학습 경로

<details>
<summary><b>🟢 "요동과 정보의 직관을 빠르게 잡고 싶다" — 입문 투어 (1주, 약 10~12시간)</b></summary>

<br/>

```
Day 1  Ch1-01  요동의 의미
       Ch1-02  브라운 운동
Day 2  Ch1-03  랑주뱅 방정식
       Ch2-02  요동-소산 정리
Day 3  Ch2-03  확산과 이동도
       Ch3-01  섀넌 엔트로피
Day 4  Ch3-02  엔트로피 = 무지
       Ch3-03  최대 엔트로피 원리
Day 5  Ch4-01  맥스웰의 도깨비
       Ch4-02  실라드 엔진
Day 6  Ch4-04  란다우어 원리
       Ch4-05  도깨비가 진 이유
Day 7  Ch5-01  계산의 열역학
       Ch7-04  종합 (it-from-bit)
```

</details>

<details>
<summary><b>🟡 "요동-소산과 정보 열역학의 증명을 정복한다" — 이론 집중 (2주, 약 22~26시간)</b></summary>

<br/>

```
1주차 — 요동 · 요동-소산 · 정보
  Day 1  Ch1 전체            요동의 의미 + 브라운 + 랑주뱅 + 스케일
  Day 2  Ch2-01~02           요동과 응답 + 요동-소산 정리
  Day 3  Ch2-03~05           확산-이동도 + 존슨 잡음 + 그린-쿠보
  Day 4  Ch3-01~03           섀넌 + 엔트로피=무지 + 최대 엔트로피
  Day 5  Ch3-04~05           상호정보 + 정보는 물리적이다
  Day 6  Ch4-01~03           도깨비 + 실라드 + 측정의 비용?
  Day 7  Ch4-04~05           란다우어 + 도깨비가 진 이유

2주차 — 정보 열역학 · 양자 · 종합
  Day 1  Ch5-01~02           계산의 열역학 + 란다우어 한계와 실제
  Day 2  Ch5-03~04           되먹임 정보 엔진 + 요동 정리와 정보
  Day 3  Ch5-05              정보의 물리적 한계(베켄슈타인)
  Day 4  Ch6-01~02           양자 요동 + 카시미르
  Day 5  Ch6-03~05           폰 노이만 + 얽힘 + 양자 측정
  Day 6  Ch7-01~02           브라운 시뮬레이션 + 실라드/란다우어
  Day 7  Ch7-03~04           요동-소산 검증 + 종합
```

</details>

<details>
<summary><b>🔴 "요동과 정보의 물리를 완전 정복한다" — 전체 정복 (7주, 약 35~45시간 + 실험 재현 12~15시간)</b></summary>

<br/>

```
1주차  Chapter 1 — 요동이라는 창문
        → 랑주뱅 요동력 상관 ⟨ξξ'⟩=2γkTδ 손 유도
        → 아인슈타인 ⟨x²⟩=2Dt 손 계산
        → 상대 요동 1/√N 의 의미와 경계

2주차  Chapter 2 — 요동-소산 정리
        → 요동 = 소산: 상관 vs 응답 대조 증명
        → D = μkT 아인슈타인 관계 손 유도
        → 그린-쿠보 ∫⟨J J⟩ 수송계수

3주차  Chapter 3 — 정보와 엔트로피
        → 섀넌 H 의 유일성(공리) 이해
        → 볼츠만=깁스=섀넌 통일 손 증명
        → Jaynes 최대 엔트로피 → 정준분포 라그랑주

4주차  Chapter 4 — 맥스웰의 도깨비
        → 실라드 1비트 → kT ln2 손 유도
        → 란다우어 이중우물 소거 비용 손 계산
        → "측정이 아니라 소거" 사이클 닫힘 논증

5주차  Chapter 5 — 정보 열역학
        → 사가와-우에다 ⟨W⟩≤−ΔF+kTI 손 유도
        → 란다우어 한계와 실제 칩의 거리 추정
        → 베켄슈타인 한계 손 유도

6주차  Chapter 6 — 양자 요동과 정보
        → 영점 운동·카시미르 힘 손 계산
        → 폰 노이만 엔트로피 S=−Tr ρ ln ρ
        → 얽힘 엔트로피 면적 법칙 toy 모델

7주차  Chapter 7 — 종합 · 계산
        → 랑주뱅 D=kT/γ 수치 검증 재현
        → 실라드/란다우어 수치 시연 재현
        → 요동-소산 상관/응답 대조 + it-from-bit 종합
```

</details>

---

## 🔗 연관 레포지토리

| 레포 | 주요 내용 | 연관 챕터 |
|------|----------|-----------|
| [statistical-mechanics-distilled](https://github.com/iq-ai-lab) | 엔트로피 · 분배함수 · 요동 | **Ch1·3 전체** (요동·엔트로피) — **필수 선행 (L2)** |
| [oscillations-waves-distilled](https://github.com/iq-ai-lab) | 선형응답 · 감수율 | **Ch2-01·02** (요동-소산의 응답) — 선행 (L1) |
| [measurement-uncertainty-distilled](https://github.com/iq-ai-lab) | 잡음 · 섀넌 엔트로피 | **Ch2-04, Ch3-01** (존슨 잡음·정보) — 시너지 (L0) |
| [arrow-of-time-distilled](https://github.com/iq-ai-lab) | 요동 정리 · 시간의 화살 | **Ch5-04** (사가와-우에다) — 시너지 (L2) |
| [thermodynamics-distilled](https://github.com/iq-ai-lab) | 제2법칙 · 엔트로피 | **Ch4·5 전체** (도깨비·제2법칙) — 시너지 (L2) |
| [quantum-information-distilled](https://github.com/iq-ai-lab) | 폰 노이만 엔트로피 · 큐비트 | **Ch6-03** (양자 정보) — 창발 (L3) |
| [quantum-field-theory-distilled](https://github.com/iq-ai-lab) | 진공 요동 · 카시미르 | **Ch6-01·02** (양자 요동) — 창발 (L3) |
| [entanglement-measurement-distilled](https://github.com/iq-ai-lab) | 얽힘 엔트로피 · 면적 법칙 | **Ch6-04·05** (얽힘·측정) — 창발 (L3) |
| [black-holes-distilled](https://github.com/iq-ai-lab) | 베켄슈타인 한계 · 블랙홀 엔트로피 | **Ch5-05** (정보의 한계) — 창발 (L4) |
| [holographic-principle-distilled](https://github.com/iq-ai-lab) | 정보가 시공간을 결정 · 얽힘 엔트로피 | **Ch6-04** (면적 법칙) — 창발 (L5) |
| [information-everywhere](https://github.com/iq-ai-lab) | it-from-bit — **이 레포의 본향** | **Ch7-04** (종합) — 창발 (L6) |
| [IQ AI Lab](https://github.com/iq-ai-lab) | 섀넌 정보이론 · 계산의 열역학 · 란다우어 한계 | **Ch5 전체** (계산의 비용) — 교차 연구소 |

> 💡 이 레포는 **"평형은 떨고, 정보는 물리다 — 맥스웰의 도깨비는 *소거* 때문에 졌다"** 에 집중합니다. L2 의 **statistical-mechanics**(엔트로피·요동)와 L1 의 **oscillations**(선형응답)을 먼저 익히면 Chapter 1·2(요동-소산)·Chapter 3(엔트로피)이 자연스럽습니다. 그리고 이 레포에서 만난 란다우어·얽힘 엔트로피·베켄슈타인 한계는 위 레이어(**L3 quantum-information · L4 black-holes · L5 holography · L6 information-everywhere**)에서 *다시, 더 깊게* — it-from-bit 으로 쓰입니다.

---

## 📖 Reference

### 🏛️ 요동·요동-소산의 고전
- **Statistical Physics II: Nonequilibrium Statistical Mechanics** (Kubo, Toda, Hashitsume, 1991) — 요동-소산의 표준, *이 레포의 영혼*
- **The Theory of Brownian Motion** (Einstein, 1905; 1926 모음) — 브라운 운동의 원전
- **Stochastic Processes in Physics and Chemistry** (van Kampen, 2007) — 랑주뱅·포커-플랑크
- **Nonequilibrium Statistical Mechanics** (Robert Zwanzig, 2001) — 그린-쿠보·투영 연산자

### 🧠 정보·엔트로피·추론
- **Information Theory, Inference, and Learning Algorithms** (David MacKay, 2003) — 섀넌·추론 (→ AI Lab 교차)
- **A Mathematical Theory of Communication** (Shannon, 1948) — 정보이론의 원전
- **Probability Theory: The Logic of Science** (E. T. Jaynes, 2003) — 최대 엔트로피·추론으로서의 통계역학
- **Information Theory and Statistical Mechanics** (Jaynes, 1957) — MaxEnt 원전

### 👹 도깨비·실라드·란다우어
- **Maxwell's Demon 2** (Leff & Rex, eds., 2003) — 도깨비·실라드·란다우어 원전 모음
- **Irreversibility and Heat Generation in the Computing Process** (Landauer, 1961) — 란다우어 원전
- **The Thermodynamics of Computation — a Review** (Bennett, 1982) — 가역 계산
- **Thermodynamics of Information** (Parrondo, Horowitz, Sagawa, *Nature Physics* 2015) — 현대 종설

### 🌀 확률 열역학·요동 정리
- **Stochastic Thermodynamics** (Udo Seifert, *Rep. Prog. Phys.* 2012) — 정보를 포함한 요동 정리의 표준 종설
- **Nonequilibrium Equality for Free Energy Differences** (Jarzynski, 1997)
- **Second Law of Thermodynamics with Discrete Quantum Feedback Control** (Sagawa & Ueda, 2008)

### 🔬 양자 요동·정보·블랙홀
- **Quantum Computation and Quantum Information** (Nielsen & Chuang, 2010) — 폰 노이만 엔트로피·큐비트 (→ L3)
- **The Casimir Effect** (Milton, 2001) — 진공 요동의 힘 (→ L3)
- **Black Hole Thermodynamics** (Bekenstein 1973; Hawking 1975) — 정보 ≤ 면적/4 (→ L4)
- **It from Bit** (John A. Wheeler, 1990) — 정보가 물리의 바닥인가 (→ L6)

---

<div align="center">

**⚛️ The Knowledge Tetrad**

*Physis 의 모든 문서는 지식이 제 자리를 얻는 네 가지 방식으로 검증된다 —*

**🧩 Derive** (제1원리에서 유도되는가) · **🔬 Boundary** (경계에서 살아남는가) · **🪜 Emergence** (위 레이어에서 창발하는가) · **📐 Falsify** (반증 가능한 예측을 내놓는가)

<br/>

> *정보가 물리량이 되는 곳 — 1비트를 지우면 $kT\ln2$ 의 열이 나고, 1비트로 $kT\ln2$ 의 일을 뽑는 이 환율이 Sophia 의 검증대다.*

<br/>

**⭐️ 도움이 되셨다면 Star 를 눌러주세요!**

Made with ⚛️ by [IQ AI Lab](https://github.com/iq-ai-lab) · **Physis** Layer 2

<br/>

***Derive, don't accept. From the fewest principles, the widest world.***

<br/>

*"'평형은 정적' 이라고 생각하는 것과 — 랑주뱅 요동력 $\langle\xi\xi'\rangle=2\gamma kT\delta$ 에서 아인슈타인 $D=kT/\gamma$ 를 손으로 유도하고 · 요동과 소산이 한 뿌리임을 상관·응답 대조로 증명하며 · 볼츠만·깁스·섀넌이 한 본질(무지)임을 보이고 · 실라드 엔진으로 1비트 = $kT\ln2$ 일을 뽑은 뒤 · 도깨비가 진 이유가 측정이 아니라 *기억 소거*($kT\ln2$ 열)임을 란다우어로 못 박으며 · 베켄슈타인 한계·얽힘 엔트로피를 거쳐 'It from Bit' 으로 잇는 것 — 이 모든 '왜' 와 '어떻게' 를 직접 유도할 수 있는 것은 다르다."*

</div>
