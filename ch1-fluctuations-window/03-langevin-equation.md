# 랑주뱅 방정식: 요동력과 마찰의 공존

> *"뉴턴의 제2법칙 $F = ma$ 는 힘을 알면 운동을 준다. 하지만 브라운 입자를 때리는 수백만 물 분자의 힘을 어떻게 다 알겠는가? 폴 랑주뱅은 1908년 그 힘을 '확률적 요동력' 하나로 압축했다."*

---

## 🎯 핵심 질문

**브라운 입자의 동역학을 어떻게 방정식으로 기술하는가?**

브라운 운동 입자에 작용하는 힘은 두 종류다:
- **마찰력:** 입자가 유체를 헤치고 움직일 때 받는 저항, $-\gamma v$
- **요동력:** 수많은 유체 분자들의 충돌이 매 순간 무작위로 가하는 힘, $\xi(t)$

랑주뱅(Paul Langevin, 1908)이 제안한 방정식:

$$m\dot{v} = -\gamma v + \xi(t)$$

이 방정식의 요점은 $\xi(t)$ 의 통계적 성질이다:

$$\langle\xi(t)\rangle = 0, \qquad \langle\xi(t)\xi(t')\rangle = 2\gamma kT\,\delta(t-t')$$

첫 번째 조건은 "요동력의 평균은 영"이고, 두 번째 조건 — **요동-소산 관계(fluctuation-dissipation relation)** — 은 "요동력의 세기가 마찰계수 $\gamma$ 에 묶여 있다"는 것이다. 이 묶임이 왜 필요한지, 어디서 오는지를 제1원리에서 유도하는 것이 이 문서의 핵심이다.

---

## 🌍 어디서 나타나나

랑주뱅 방정식은 브라운 운동을 넘어 확률적 동역학이 필요한 모든 곳에서 나타난다.

**물리:** 전기 회로의 열잡음을 랑주뱅 방정식으로 기술한다(→ Ch2-04). 양자역학에서 열조와 결합한 조화 진동자의 감쇠(Caldeira-Leggett 모델)도 랑주뱅 방정식의 구조를 따른다.

**화학:** 반응 좌표를 따르는 화학 반응 — 에너지 장벽을 넘는 확률적 과정 — 이 랑주뱅 방정식으로 기술된다. Kramers 이탈(Kramers escape) 이론의 출발점이다.

**생물학:** DNA 의 구조 변화, 이온 채널의 열기/닫기, 분자 모터의 보행(stepping) 이 랑주뱅 방정식으로 모델링된다.

**공학:** MEMS 진동 센서, 원자간력 현미경(AFM) 캔틸레버, 자이로스코프의 열잡음 한계가 랑주뱅 방정식으로 계산된다.

**금융:** 블랙-숄즈 방정식의 핵심인 이토 확산(Itô diffusion)이 연속 시간 랑주뱅 방정식의 금융 버전이다.

---

## 🔍 직관의 함정

**함정 1: "요동력과 마찰은 서로 독립적이다"**

"마찰은 운동학적 저항이고, 요동은 열적 충격이므로 둘은 다른 물리"라고 생각하기 쉽다. 그러나 랑주뱅 방정식의 본질적 내용은 정반대다: $\langle\xi(t)\xi(t')\rangle = 2\gamma kT\,\delta(t-t')$ 에서 요동의 세기가 정확히 마찰계수 $\gamma$ 에 비례한다. **요동과 마찰은 분리 불가능한 한 쌍**이다 — 같은 미시 메커니즘의 두 얼굴이다(→ Ch2-02).

**함정 2: "$\xi(t)$ 는 단지 수학적 노이즈"**

$\xi(t)$ 는 편의상 도입한 수학적 기호가 아니다. 실제로 존재하는 물리적 힘 — 수백만 물 분자의 충돌 — 의 통계적 기술이다. 핵심은 이 복잡한 힘을 그 통계적 성질($\langle\xi\rangle$, $\langle\xi\xi\rangle$)만으로 완전히 특정할 수 있다는 것이다.

**함정 3: "등분배 정리는 입력 조건이다"**

랑주뱅 방정식에서 $\langle\xi(t)\xi(t')\rangle = 2\gamma kT\,\delta(t-t')$ 의 계수 $2\gamma kT$ 는 등분배 정리 $\frac{1}{2}m\langle v^2\rangle = \frac{1}{2}kT$ 를 요구하는 데서 나온다. 즉 요동력의 세기는 "계가 온도 $T$ 의 열조와 열평형에 있어야 한다"는 조건에서 결정된다. 계가 비평형이면 이 관계가 달라진다.

**함정 4: "과다 감쇠 극한은 항상 좋은 근사다"**

많은 교과서에서 $m\dot{v}$ 항을 무시한 과다 감쇠(overdamped) 형태 $\gamma\dot{x} = \xi(t)$ 를 기본으로 사용한다. 이 근사는 시간 스케일 $t \gg \tau_v = m/\gamma$ 에서만 유효하다. 단백질 접힘, 이온 채널 등 나노스케일 계에서 $\tau_v$ 가 의미 있는 시간 스케일이 될 수 있다.

---

## ⚙️ 제1원리 유도

### 유도 1: 랑주뱅 방정식에서 등속도 자기상관 함수

랑주뱅 방정식:

$$m\frac{dv}{dt} = -\gamma v + \xi(t)$$

**1단계: 적분인자 방법으로 풀기.**

$e^{\gamma t/m}$ 를 곱하면:

$$\frac{d}{dt}\!\left[v e^{\gamma t/m}\right] = \frac{\xi(t)}{m}e^{\gamma t/m}$$

초기 조건 $v(0) = v_0$ 에서 적분:

$$v(t) = v_0 e^{-\gamma t/m} + \frac{1}{m}\int_0^t e^{-\gamma(t-s)/m}\xi(s)\,ds$$

**2단계: 속도 자기상관 함수 $C_v(t) = \langle v(0)v(t)\rangle$.**

초기 속도 $v_0$ 는 열적 앙상블에서 분포하며, $\xi(t)$ 와 독립. 초기 평형 조건 $\langle v_0^2\rangle = kT/m$ (등분배):

$$C_v(t) = \langle v_0 \rangle \cdot \langle v(t)\rangle_{\xi} + \langle v_0 \cdot \frac{1}{m}\int_0^t\cdots\rangle$$

$\langle v_0\rangle = 0$, $\langle v_0\xi(s)\rangle = 0$ (초기 조건과 이후 요동이 독립):

$$C_v(t) = \langle v_0^2\rangle e^{-\gamma t/m} = \frac{kT}{m}e^{-\gamma t/m}$$

따라서:

$$\boxed{C_v(t) = \frac{kT}{m}e^{-\gamma|t|/m}}$$

속도 상관 함수는 **지수적으로 감쇠**하고, 시간 상수 $\tau_v = m/\gamma$ 는 속도 기억이 사라지는 시간을 나타낸다.

$\square$

---

### 유도 2: 요동력 상관 $\langle\xi(t)\xi(t')\rangle = 2\gamma kT\,\delta(t-t')$ 의 결정

요동력 상관의 계수 $2\gamma kT$ 는 가정이 아니라, **등분배 정리와의 일관성 조건**에서 결정된다.

**1단계: $\langle v^2(t)\rangle$ 를 직접 계산.**

$v(t)$ 의 공식에서:

$$\langle v^2(t)\rangle = v_0^2 e^{-2\gamma t/m} + \frac{1}{m^2}\int_0^t\int_0^t e^{-\gamma(t-s)/m}e^{-\gamma(t-s')/m}\langle\xi(s)\xi(s')\rangle\,ds\,ds'$$

$\langle\xi(s)\xi(s')\rangle = \Gamma\delta(s-s')$ ($\Gamma$ 를 미정수로 놓음):

$$\frac{\Gamma}{m^2}\int_0^t e^{-2\gamma(t-s)/m}ds = \frac{\Gamma}{2\gamma m}\left(1 - e^{-2\gamma t/m}\right)$$

따라서 초기 조건 앙상블 평균 ($\langle v_0^2\rangle = kT/m$):

$$\langle v^2(t)\rangle = \frac{kT}{m}e^{-2\gamma t/m} + \frac{\Gamma}{2\gamma m}\left(1 - e^{-2\gamma t/m}\right)$$

**2단계: $t \to \infty$ 의 열평형 조건 적용.**

장시간 극한에서 계가 온도 $T$ 의 열조와 평형을 이루어야 하므로, 등분배 정리:

$$\lim_{t\to\infty}\langle v^2(t)\rangle = \frac{kT}{m}$$

이를 대입하면:

$$\frac{\Gamma}{2\gamma m} = \frac{kT}{m}$$

$$\boxed{\Gamma = 2\gamma kT}$$

즉:

$$\langle\xi(t)\xi(t')\rangle = 2\gamma kT\,\delta(t-t')$$

이 관계는 가정이 아니라 **계가 온도 $T$ 의 열조와 열평형에 있다는 물리적 요구**에서 유일하게 결정된다. 요동과 소산이 독립적으로 선택될 수 없음을 수학적으로 보여준다.

$\square$

---

### 유도 3: MSD $\langle x^2(t)\rangle = 2Dt$ 의 랑주뱅 방정식 유도

**단기 시간 ($t \ll \tau_v$) — 탄도 영역:**

$e^{-\gamma t/m} \approx 1 - \gamma t/m + \cdots$, $C_v(t) \approx kT/m$:

$$\langle x^2(t)\rangle = 2\int_0^t(t-s)C_v(s)\,ds \approx 2\frac{kT}{m}\int_0^t(t-s)\,ds = \frac{kT}{m}t^2$$

관성이 지배하는 탄도 운동: $\langle x^2\rangle \propto t^2$.

**장기 시간 ($t \gg \tau_v$) — 확산 영역:**

$$\langle x^2(t)\rangle = 2\int_0^t(t-s)\frac{kT}{m}e^{-\gamma s/m}\,ds$$

$t \gg m/\gamma$ 에서 상한을 $\infty$ 로 확장해도 오차가 작다:

$$\approx 2t\int_0^\infty \frac{kT}{m}e^{-\gamma s/m}\,ds - 2\int_0^\infty s\frac{kT}{m}e^{-\gamma s/m}\,ds$$

첫 항: $2t \cdot \frac{kT}{m} \cdot \frac{m}{\gamma} = \frac{2kT}{\gamma}t$

두 번째 항은 상수(시간 무관), 따라서 장기 거동:

$$\langle x^2(t)\rangle \approx \frac{2kT}{\gamma}t = 2Dt, \qquad D = \frac{kT}{\gamma}$$

$\square$

---

### 유도 4: 백색 잡음(white noise)의 이산화와 수치 적분 공식

연속 시간의 $\langle\xi(t)\xi(t')\rangle = 2\gamma kT\,\delta(t-t')$ 를 이산화하면, 시간 간격 $\Delta t$ 에서의 이산 요동력 $\xi_n$ 은:

$$\langle\xi_n\rangle = 0, \qquad \langle\xi_n\xi_{n'}\rangle = \frac{2\gamma kT}{\Delta t}\,\delta_{nn'}$$

따라서 수치 시뮬레이션에서 $\xi_n = \sqrt{2\gamma kT/\Delta t}\cdot\eta_n$ ($\eta_n \sim \mathcal{N}(0,1)$) 으로 쓴다.

오일러-마루야마(Euler-Maruyama) 이산화 방정식:

$$v_{n+1} = v_n + \frac{\Delta t}{m}\!\left(-\gamma v_n + \sqrt{\frac{2\gamma kT}{\Delta t}}\,\eta_n\right)$$

$$x_{n+1} = x_n + \Delta t\,v_n$$

이 공식은 수치 실험의 기초다.

**이산화의 일관성 검증:** 이산화된 방정식에서 장기 속도 분산을 계산하면:

$$\langle v_\infty^2\rangle = \frac{kT}{m} \cdot \frac{1}{1 + \gamma\Delta t/(2m)} \approx \frac{kT}{m}\left(1 - \frac{\gamma\Delta t}{2m}\right)$$

$\Delta t \to 0$ 극한에서 정확한 등분배 결과로 수렴한다. $\Delta t \ll m/\gamma$ 조건을 만족할 때 이산화 오차가 작다.

$\square$

---

### 유도 5: 포커-플랑크 방정식으로의 연결

랑주뱅 방정식은 확률 밀도 $P(v, t)$ 의 시간 발전을 기술하는 포커-플랑크(Fokker-Planck) 방정식과 동치다.

과다 감쇠 극한 $\gamma\dot{x} = \xi(t)$ 에서 위치 확률 밀도 $P(x, t)$ 의 포커-플랑크 방정식:

$$\frac{\partial P}{\partial t} = D\frac{\partial^2 P}{\partial x^2}$$

즉 확산 방정식이다. 초기 조건 $P(x,0) = \delta(x)$ 에서 가우시안 해:

$$P(x, t) = \frac{1}{\sqrt{4\pi Dt}}\exp\!\left(-\frac{x^2}{4Dt}\right)$$

이것이 브라운 운동의 확률 밀도다.

외력 $F(x) = -dU/dx$ 가 있으면 포커-플랑크 방정식:

$$\frac{\partial P}{\partial t} = -\frac{\partial}{\partial x}\!\left[\frac{F(x)}{\gamma}P\right] + D\frac{\partial^2 P}{\partial x^2}$$

정상 상태 해는 볼츠만 분포:

$$P_{\text{eq}}(x) \propto \exp\!\left(-\frac{U(x)}{kT}\right)$$

이는 랑주뱅 방정식이 **볼츠만 평형을 자동으로 만족**함을 보인다. $D = kT/\gamma$ 조건이 정확히 이것을 보장한다.

$\square$

---

## 🧪 실험·관측 증거

**AFM 캔틸레버 열잡음 (Florin 등, 1995).** 원자간력 현미경의 캔틸레버(길이 수십~수백 μm, 스프링 상수 $k \sim 0.01$~$10$ N/m)는 열 요동으로 진동한다. 힘 잡음 파워 스펙트럼이 $S_F(\omega) = 4\gamma kT$ 로 주어지며(포커-플랑크에서 유도), 이를 측정해 캔틸레버의 스프링 상수를 보정하는 "열 조율(thermal calibration)"이 표준 기법이 되었다.

**광학 집게의 위치 파워 스펙트럼.** 조화 포텐셜($U = \frac{1}{2}kx^2$) 안의 콜로이드 입자 위치의 파워 스펙트럼은 로렌츠(Lorentzian) 형태:

$$S_x(\omega) = \frac{2kT/\gamma}{\omega_0^2 + \omega^2}, \qquad \omega_0 = k/\gamma$$

이 형태를 피팅해 $kT$, $\gamma$, $k$ (포텐셜 강도)를 정밀 결정한다.

**MEMS 공진기 열잡음 (Cleland & Roukes, Nature 1998).** 마이크로 기계 공진기의 최소 검출 가능 질량 변화가 열잡음으로 제한됨을 랑주뱅 방정식으로 분석. 검출 한계 $\delta m_{\min} \propto \sqrt{kT B/(Q\omega_0^3 x_0^2)}$ ($B$: 대역폭, $Q$: 품질 인수).

**분자 모터 실험 (Svoboda 등, Nature 1993).** 키네신 분자 모터에 광학 집게 힘을 가하면서 보폭(8 nm)과 요동을 동시에 측정. 랑주뱅 방정식 + 포텐셜 모델로 분석해 모터의 에너지 변환 효율 추출.

---

## 🔬 경계

**마르코프(Markovian) 가정의 깨짐:** 랑주뱅 방정식은 $\xi(t)$ 가 무기억(delta-correlated)이라고 가정한다. 점탄성 유체에서는 과거 운동의 기억이 남아 $\langle\xi(t)\xi(t')\rangle \propto |t-t'|^{-\alpha}$ 같은 장거리 상관이 생긴다. 이를 기술하는 **일반화 랑주뱅 방정식(GLE)**:

$$m\dot{v}(t) = -\int_0^t\Gamma(t-s)v(s)\,ds + \xi(t)$$

이 경우 확산이 이상(anomalous)이 된다(→ Ch2-05 그린-쿠보).

**양자 요동:** 온도 $kT \lesssim \hbar\omega_{\text{cut}}$ 에서 양자 효과가 요동의 성질을 바꾼다. 고전 $\langle\xi\xi\rangle = 2\gamma kT\,\delta(t)$ 가 양자 버전으로 수정된다:

$$\langle\xi(t)\xi(0)\rangle = \frac{\hbar\gamma}{\pi}\int_0^\infty\omega\coth\!\left(\frac{\hbar\omega}{2kT}\right)\cos\omega t\,d\omega$$

$T \to 0$ 에서 $\langle\xi(t)\xi(0)\rangle \propto 1/t^2$ 로 장거리 상관이 남는다(→ Ch6-01).

**비평형 드라이빙:** 계가 외부에서 시간 의존 힘을 받으면, $\langle\xi\xi\rangle = 2\gamma kT\,\delta$ 가 성립하지 않는다. 비평형 요동-소산 정리가 필요하다(→ arrow-of-time-distilled).

**강한 결합·비선형:** 마찰이 속도에 비선형으로 의존하거나($\gamma = \gamma(v)$), 입자-매질 상호작용이 강하면 기술이 복잡해진다.

---

## 🧬 횡단 원리

**요동-소산의 씨앗.** $\langle\xi(t)\xi(t')\rangle = 2\gamma kT\,\delta(t-t')$ 는 요동-소산 정리의 가장 단순한 형태다. 마찰(소산)의 세기 $\gamma$ 가 요동의 세기를 정확히 결정한다. 이 구조가 전기 저항의 열잡음(→ Ch2-04), 일반 선형 응답 이론(→ Ch2-01), 그린-쿠보 관계(→ Ch2-05)로 일반화된다.

**스토캐스틱 열역학의 출발점.** 랑주뱅 방정식 하나의 궤적(단일 실현)에 열역학 제1법칙을 적용하면 무엇이 나오는가? 각 궤적에서 일(work)과 열(heat)을 정의하고, 그 분포를 기술하는 것이 확률 열역학(stochastic thermodynamics)이다(→ Ch5-04). 야르진스키 관계 $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$ 가 여기서 나온다.

**정보 측정의 기초.** 랑주뱅 방정식을 기반으로 한 브라운 운동을 "관측"하면 — 위치를 측정해 입자가 어느 쪽에 있는지 판단하면 — 정보를 얻는다. 이 정보를 이용해 일을 추출하는 것이 실라드 엔진(→ Ch4-02)이다.

---

## 🪜 창발

**포커-플랑크 → 확산 방정식.** 랑주뱅 방정식에서 포커-플랑크 방정식을 거쳐 확산 방정식이 나온다. 거시적 확산 법칙이 미시적 요동 방정식에서 창발하는 과정이다.

**요동-소산 정리 (→ Ch2-02).** 랑주뱅 방정식의 구조 — 특히 $\langle\xi\xi\rangle = 2\gamma kT\,\delta$ — 는 선형 응답 이론과 결합해 요동-소산 정리로 일반화된다. 평형 요동의 상관 함수가 외부 자극에 대한 감수율을 결정한다.

**확률 열역학 (→ Ch5-04).** 랑주뱅 방정식의 단일 궤적에 대한 열역학이 확률 열역학이다. 야르진스키·크룩스 관계가 여기서 도출되고, 비평형 자유 에너지 계산에 활용된다.

**양자 버전 (→ Ch6-01).** 랑주뱅 방정식의 양자 일반화(Caldeira-Leggett 모델)에서 양자 브라운 운동이 기술된다. 이는 양자 소산·양자 노이즈 이론의 기초다.

---

## 📐 예측·반증

**예측 1: 속도 자기상관 함수의 지수 감쇠.**
랑주뱅 방정식은 $C_v(t) = (kT/m)e^{-\gamma t/m}$ 을 예측한다. 시간 상수 $\tau_v = m/\gamma$ 를 독립적으로 계산하고 $C_v(t)$ 측정과 비교. 일치하지 않으면 마르코프 가정이 깨진 것이다.

**예측 2: 파워 스펙트럼의 로렌츠 형태.**
자유 브라운 입자의 속도 파워 스펙트럼:
$$S_v(\omega) = \int_{-\infty}^\infty C_v(t)e^{-i\omega t}dt = \frac{2kT\gamma/m^2}{\gamma^2/m^2 + \omega^2}$$
이 로렌츠 형태를 파워 스펙트럼 분석기로 측정해 $\gamma/m$ 과 $kT/m$ 을 결정.

**예측 3: 등분배 정리의 만족.**
장기 시간 후 $m\langle v^2\rangle = kT$ 여야 한다. 시뮬레이션이나 실험에서 이를 확인하는 것이 랑주뱅 방정식의 일관성 검증이다.

**반증의 조건:** 동일한 온도에서 측정한 $kT$ (속도 분산에서) 와 $D\gamma$ (MSD에서) 가 체계적으로 다르다면, $\langle\xi\xi\rangle = 2\gamma kT\delta$ 가 틀렸거나 Markov 가정이 깨진 것이다.

---

## 🤔 다음 질문

- 요동 세기 $2\gamma kT$ 는 왜 정확히 이 값이어야 하는가 — 더 일반적인 형태는? (→ Ch2-02 요동-소산 정리)
- 요동이 큰 계에서 사라지는 $1/\sqrt{N}$ 스케일링은 어떻게 설명하는가? (→ 04-scale-of-fluctuations.md)
- 랑주뱅 방정식에서 단일 궤적에 열역학 제1법칙을 적용하면 어떻게 되는가? (→ Ch5-04 야르진스키)
- 외력과 온도 기울기가 동시에 있을 때 랑주뱅 방정식은 어떻게 수정되는가? (→ Ch2-03 확산과 이동도)

---

🧩 **Principle** — 랑주뱅 방정식 $m\dot{v} = -\gamma v + \xi(t)$ 에서 요동력 상관 $\langle\xi(t)\xi(t')\rangle = 2\gamma kT\,\delta(t-t')$ 는 등분배 정리와의 일관성 조건에서 유일하게 결정된다 — 요동 세기가 마찰에 묶임.

🔬 **Boundary** — 비마르코프 매질(점탄성)에서 일반화 랑주뱅 필요; $kT \lesssim \hbar\omega_{\text{cut}}$ 에서 양자 요동 수정; 비평형 드라이빙에서 $\langle\xi\xi\rangle = 2\gamma kT\delta$ 의 파탄; 비선형 마찰 $\gamma(v)$ 에서 해석해 없음.

🪜 **Emergence** — 랑주뱅 → 포커-플랑크 → 확산 방정식(거시); → 요동-소산 정리(Ch2-02); → 야르진스키 등식(Ch5-04); → 양자 브라운 운동(Ch6-01); 검증: AFM 열 조율, 광학 집게 파워 스펙트럼, 등분배 확인.

---

### 실험 1 — 랑주뱅 방정식 오일러 적분: 속도 분포와 등분배 검증

```python
"""
실험 1: 랑주뱅 방정식 수치 적분
- 속도 분포 → 맥스웰-볼츠만 분포와 비교
- ⟨v²⟩ → kT/m (등분배 정리) 검증
- 시간 발전에서 장기 안정화 확인
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

def langevin_velocity(N_steps=500_000, dt=1e-3, gamma=2.0, kT=1.5, m=1.0, seed=0):
    """랑주뱅 방정식 오일러 적분. 속도 시계열 반환."""
    rng = np.random.default_rng(seed)
    sigma = np.sqrt(2 * gamma * kT / dt)
    v = 0.0
    vs = np.empty(N_steps)
    for i in range(N_steps):
        xi = sigma * rng.standard_normal()
        v  = v + dt * (-gamma * v / m + xi / m)
        vs[i] = v
    return vs

gamma = 2.0; kT = 1.5; m = 1.0
vs = langevin_velocity(gamma=gamma, kT=kT, m=m)

# 등분배: ⟨v²⟩ = kT/m
v2_measured = np.mean(vs**2)
v2_theory   = kT / m
tau_v = m / gamma   # 속도 완화 시간

fig, (ax1, ax2, ax3) = plt.subplots(1, 3, figsize=(15, 5))

# ① 속도 분포
ax1.hist(vs[1000:], bins=100, density=True, alpha=0.6, color='steelblue',
         label='수치 시뮬레이션')
v_range = np.linspace(vs.min(), vs.max(), 300)
sigma_maxwell = np.sqrt(kT / m)
ax1.plot(v_range, norm.pdf(v_range, 0, sigma_maxwell), 'r-', lw=2.5,
         label=f'맥스웰-볼츠만 $\\sigma=\\sqrt{{kT/m}}={sigma_maxwell:.3f}$')
ax1.set_xlabel('속도 $v$')
ax1.set_ylabel('확률 밀도')
ax1.set_title(f'속도 분포 ($\\gamma={gamma}$, $kT={kT}$, $m={m}$)')
ax1.legend(fontsize=9)
ax1.grid(True, alpha=0.3)

# ② 시간 발전: 이동 평균 ⟨v²⟩
window = 5000
rolling_v2 = np.convolve(vs**2, np.ones(window)/window, mode='valid')
t_roll = np.arange(len(rolling_v2)) * 1e-3
ax2.plot(t_roll[:20000], rolling_v2[:20000], lw=1, label='이동 평균 $\\langle v^2\\rangle$')
ax2.axhline(v2_theory, color='r', lw=2, linestyle='--',
            label=f'등분배 $kT/m = {v2_theory:.3f}$')
ax2.axvline(tau_v, color='g', lw=1.5, linestyle=':',
            label=f'$\\tau_v = m/\\gamma = {tau_v:.3f}$')
ax2.set_xlabel('시간 $t$')
ax2.set_ylabel('$\\langle v^2 \\rangle$')
ax2.set_title('속도 분산의 시간 발전')
ax2.legend(fontsize=9)
ax2.grid(True, alpha=0.3)

# ③ 속도 자기상관 함수
max_lag_samples = 5000
autocorr = np.array([np.mean(vs[:-max_lag_samples + lag if lag < max_lag_samples else None]
                             * vs[lag:]) for lag in range(max_lag_samples)])
# 더 효율적인 방법
burn_in = 10000
vs_eq = vs[burn_in:]
n_eq = len(vs_eq)
acf_max = 3000
acf = np.array([np.mean(vs_eq[:n_eq-lag] * vs_eq[lag:]) for lag in range(acf_max)])
acf_theory = (kT/m) * np.exp(-gamma * np.arange(acf_max) * 1e-3 / m)

t_acf = np.arange(acf_max) * 1e-3
ax3.plot(t_acf, acf / acf[0], 'b-', lw=1.5, label='수치 자기상관')
ax3.plot(t_acf, acf_theory / acf_theory[0], 'r--', lw=2,
         label=f'이론 $e^{{-\\gamma t/m}}$')
ax3.axvline(tau_v, color='g', lw=1.5, linestyle=':',
            label=f'$\\tau_v={tau_v:.2f}$')
ax3.set_xlabel('지연 시간 $\\tau$')
ax3.set_ylabel('$C_v(\\tau)/C_v(0)$')
ax3.set_title('속도 자기상관 함수')
ax3.set_xlim(0, 5 * tau_v)
ax3.legend(fontsize=9)
ax3.grid(True, alpha=0.3)

print(f"⟨v²⟩ 측정: {v2_measured:.4f}")
print(f"kT/m (이론): {v2_theory:.4f}")
print(f"상대 오차: {abs(v2_measured - v2_theory)/v2_theory * 100:.3f}%")
print(f"속도 완화 시간 τᵥ = m/γ = {tau_v:.4f}")

plt.tight_layout()
plt.savefig('langevin_velocity_check.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

### 실험 2 — 요동력 세기 $2\gamma kT$ 가 등분배를 보장함을 수치 검증

```python
"""
실험 2: 요동력 계수 Γ를 변화시키면서 장기 ⟨v²⟩가 어떻게 달라지는지 확인
Γ = 2γkT 일 때만 ⟨v²⟩ = kT/m 임을 수치로 검증 (요동-소산 관계의 핵심)
"""
import numpy as np
import matplotlib.pyplot as plt

def langevin_long_v2(Gamma, N_steps=300_000, dt=1e-3, gamma=1.0, m=1.0, seed=0):
    """요동력 세기 Gamma = ⟨ξ²⟩*dt 를 임의로 설정해 장기 ⟨v²⟩ 측정."""
    rng = np.random.default_rng(seed)
    sigma = np.sqrt(Gamma / dt)
    v = 0.0
    v2_sum = 0.0
    burn = N_steps // 5
    count = 0
    for i in range(N_steps):
        xi = sigma * rng.standard_normal()
        v  = v + dt * (-gamma * v / m + xi / m)
        if i > burn:
            v2_sum += v**2
            count  += 1
    return v2_sum / count

gamma = 1.0; kT = 1.0; m = 1.0
Gamma_theory = 2 * gamma * kT  # = 2.0

# Gamma 를 이론값의 0.3 ~ 2.0 배로 변화
ratios = np.linspace(0.3, 2.0, 15)
Gammas = ratios * Gamma_theory
measured_v2 = []

for Gamma in Gammas:
    v2 = langevin_long_v2(Gamma, gamma=gamma, m=m, seed=42)
    measured_v2.append(v2)

measured_v2 = np.array(measured_v2)
# 이론 예측: ⟨v²⟩ = Γ/(2γm)
theoretical_v2 = Gammas / (2 * gamma * m)

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 5))

ax1.plot(ratios, measured_v2, 'o-', color='steelblue', ms=7, label='수치 $\\langle v^2\\rangle$')
ax1.plot(ratios, theoretical_v2, 'r--', lw=2, label='이론 $\\Gamma/(2\\gamma m)$')
ax1.axvline(1.0, color='g', lw=1.5, linestyle=':', label='$\\Gamma = 2\\gamma kT$ (정확)')
ax1.axhline(kT/m, color='purple', lw=1.5, linestyle='-.', label=f'등분배 $kT/m={kT/m}$')
ax1.set_xlabel('$\\Gamma / (2\\gamma kT)$')
ax1.set_ylabel('$\\langle v^2 \\rangle$')
ax1.set_title('요동력 세기 $\\Gamma$ 와 속도 분산')
ax1.legend(fontsize=9)
ax1.grid(True, alpha=0.3)

# 등분배 만족 비율
ax2.plot(ratios, measured_v2 / (kT/m), 'o-', color='darkorange', ms=7)
ax2.axhline(1.0, color='r', lw=2, linestyle='--', label='등분배 = 1')
ax2.axvline(1.0, color='g', lw=1.5, linestyle=':',
            label='$\\Gamma = 2\\gamma kT$')
ax2.set_xlabel('$\\Gamma / (2\\gamma kT)$')
ax2.set_ylabel('$m\\langle v^2\\rangle / (kT)$ (등분배 만족 = 1)')
ax2.set_title('등분배 정리 만족 여부')
ax2.legend(fontsize=9)
ax2.grid(True, alpha=0.3)

plt.suptitle('요동력 세기 $\\Gamma = 2\\gamma kT$ 가 등분배를 보장한다', fontsize=13, y=1.02)
plt.tight_layout()
plt.savefig('fluctuation_dissipation_seed.png', dpi=150, bbox_inches='tight')
plt.show()

print(f"\n이론값 Γ = 2γkT = {Gamma_theory:.2f} 일 때:")
idx_theory = np.argmin(np.abs(ratios - 1.0))
print(f"  ⟨v²⟩ 측정: {measured_v2[idx_theory]:.4f}")
print(f"  kT/m  이론: {kT/m:.4f}")
print(f"  오차: {abs(measured_v2[idx_theory] - kT/m)/(kT/m)*100:.3f}%")
```

---

### 실험 3 — 단기(탄도)·장기(확산) 교차: MSD 스케일링 검증

```python
"""
실험 3: MSD의 단기 t² (탄도) → 장기 t (확산) 교차를 수치로 확인
교차 시간: τᵥ = m/γ
"""
import numpy as np
import matplotlib.pyplot as plt

def simulate_full_langevin_msd(N_steps=200_000, dt=1e-4, gamma=5.0, kT=1.0, m=1.0,
                                n_runs=100, seed=0):
    """m이 의미 있는 완전 랑주뱅 방정식으로 MSD 계산."""
    sigma = np.sqrt(2 * gamma * kT / dt)
    msd = np.zeros(N_steps)
    for run in range(n_runs):
        rng = np.random.default_rng(seed + run)
        v = 0.0; x = 0.0; xs = np.empty(N_steps)
        for i in range(N_steps):
            xi = sigma * rng.standard_normal()
            v  = v + dt * (-gamma * v / m + xi / m)
            x  = x + dt * v
            xs[i] = x
        msd += xs**2
    return msd / n_runs

gamma = 5.0; kT = 1.0; m = 1.0; dt = 1e-4
tau_v = m / gamma           # = 0.2
D     = kT / gamma          # = 0.2
N_steps = 100_000

msd = simulate_full_langevin_msd(N_steps=N_steps, dt=dt, gamma=gamma, kT=kT, m=m)
t   = np.arange(1, N_steps + 1) * dt

fig, ax = plt.subplots(figsize=(9, 6))
ax.loglog(t, msd, 'b-', lw=1.5, label='수치 MSD')

# 탄도 영역: ⟨x²⟩ = (kT/m) t²
t_bal = t[t < tau_v / 5]
ax.loglog(t_bal, (kT/m) * t_bal**2, 'r--', lw=2,
          label=r'탄도 영역 $\langle x^2\rangle = (kT/m)t^2$')

# 확산 영역: ⟨x²⟩ = 2Dt
t_diff = t[t > 5 * tau_v]
ax.loglog(t_diff, 2 * D * t_diff, 'g--', lw=2,
          label=r'확산 영역 $\langle x^2\rangle = 2Dt$')

ax.axvline(tau_v, color='orange', lw=2, linestyle=':', label=f'$\\tau_v = m/\\gamma = {tau_v}$')

ax.set_xlabel('시간 $t$')
ax.set_ylabel('$\\langle x^2 \\rangle$')
ax.set_title('브라운 운동 MSD: 탄도 → 확산 교차\n'
             f'($\\gamma={gamma}$, $kT={kT}$, $m={m}$, $D={D}$)')
ax.legend(fontsize=10)
ax.grid(True, alpha=0.3, which='both')

print(f"속도 완화 시간 τᵥ = {tau_v:.4f}")
print(f"확산계수 D = kT/γ = {D:.4f}")
print(f"탄도 영역 t ≪ {tau_v:.4f}: ⟨x²⟩ ∝ t²")
print(f"확산 영역 t ≫ {tau_v:.4f}: ⟨x²⟩ = 2Dt")

plt.tight_layout()
plt.savefig('ballistic_diffusive_crossover.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

## 📝 연습문제

<details>
<summary><b>기초: 랑주뱅 방정식에서 ⟨v(t)⟩ 와 ⟨v²(t)⟩ 시간 발전</b></summary>

**문제.** 랑주뱅 방정식 $m\dot{v} = -\gamma v + \xi(t)$ 에서 $\langle\xi\rangle = 0$, $\langle\xi(t)\xi(t')\rangle = 2\gamma kT\delta(t-t')$ 를 사용해 다음을 구하라:
(a) 초기 조건 $v(0) = v_0$ 에서 $\langle v(t)\rangle$
(b) 초기 조건 $v(0) = 0$ 에서 $\langle v^2(t)\rangle$, 그리고 $t \to \infty$ 에서의 값

**풀이.**

**(a) $\langle v(t)\rangle$:**

랑주뱅 방정식의 해: $v(t) = v_0 e^{-\gamma t/m} + \frac{1}{m}\int_0^t e^{-\gamma(t-s)/m}\xi(s)\,ds$

앙상블 평균: $\langle\xi(s)\rangle = 0$ 이므로:

$$\langle v(t)\rangle = v_0 e^{-\gamma t/m}$$

초기 속도가 감쇠 시간 $\tau_v = m/\gamma$ 로 지수 감쇠한다. 이것은 단순 마찰 방정식 $m\dot{v} = -\gamma v$ 의 해와 동일하다 — 평균 동역학은 마찰만이 지배한다.

**(b) $\langle v^2(t)\rangle$ ($v_0 = 0$):**

$$v(t) = \frac{1}{m}\int_0^t e^{-\gamma(t-s)/m}\xi(s)\,ds$$

$$\langle v^2(t)\rangle = \frac{1}{m^2}\int_0^t\int_0^t e^{-\gamma(t-s)/m}e^{-\gamma(t-s')/m} \cdot 2\gamma kT\delta(s-s')\,ds\,ds'$$

$$= \frac{2\gamma kT}{m^2}\int_0^t e^{-2\gamma(t-s)/m}\,ds = \frac{2\gamma kT}{m^2}\cdot\frac{m}{2\gamma}\left(1 - e^{-2\gamma t/m}\right)$$

$$\boxed{\langle v^2(t)\rangle = \frac{kT}{m}\left(1 - e^{-2\gamma t/m}\right)}$$

$t \to \infty$: $\langle v^2\rangle \to kT/m$ — 등분배 정리와 일치.

**시간 발전 해석:**
- $t \ll m/(2\gamma)$: $\langle v^2\rangle \approx \frac{kT}{m}\cdot\frac{2\gamma t}{m} = \frac{2kT\gamma}{m^2}t$ — 선형 증가 (계속 요동력을 받아 에너지가 쌓임)
- $t \sim m/\gamma$: 포화 시작
- $t \gg m/\gamma$: $\langle v^2\rangle = kT/m$ — 열평형 $\square$

</details>

<details>
<summary><b>심화: 파워 스펙트럼과 요동-소산 관계</b></summary>

**문제.** 랑주뱅 방정식에서 속도의 파워 스펙트럼 $S_v(\omega) = \int_{-\infty}^\infty \langle v(0)v(t)\rangle e^{-i\omega t}dt$ 를 계산하고, 요동력 파워 스펙트럼 $S_\xi(\omega)$ 와의 관계를 유도하라. 이 관계가 어떻게 요동-소산 정리와 연결되는지 논하라.

**풀이.**

**속도 자기상관 함수의 푸리에 변환:**

$C_v(t) = (kT/m)e^{-\gamma|t|/m}$ 의 푸리에 변환:

$$S_v(\omega) = \int_{-\infty}^\infty \frac{kT}{m}e^{-\gamma|t|/m}e^{-i\omega t}dt = \frac{kT}{m}\cdot\frac{2\gamma/m}{(\gamma/m)^2 + \omega^2}$$

$$\boxed{S_v(\omega) = \frac{2kT\gamma/m^2}{(\gamma/m)^2 + \omega^2}}$$

이 로렌츠 형태는 각진동수 $\omega_0 = 0$ (자유 입자), 선폭 $\Delta\omega = \gamma/m$ 을 갖는다.

**요동력과 속도의 관계:** 주파수 영역에서 랑주뱅 방정식 $-im\omega \tilde{v} = -\gamma\tilde{v} + \tilde{\xi}$, 즉:

$$\tilde{v}(\omega) = \frac{\tilde{\xi}(\omega)}{-im\omega + \gamma}$$

파워 스펙트럼:

$$S_v(\omega) = \frac{S_\xi(\omega)}{m^2\omega^2 + \gamma^2}$$

요동력이 백색 잡음 $S_\xi(\omega) = 2\gamma kT$ (상수)이면:

$$S_v(\omega) = \frac{2\gamma kT}{m^2\omega^2 + \gamma^2}$$

$\gamma^2$ 으로 나누면 위의 결과와 일치. $\checkmark$

**요동-소산 정리와의 연결:**

시스템의 응답 함수(그린 함수) $\chi(\omega)$는 $\tilde{v} = \tilde{\xi}\chi(\omega)/m$ 으로 정의되면 $\chi(\omega) = m/(-im\omega + \gamma)$. $\text{Im}\,\chi(\omega) = m\gamma/(m^2\omega^2 + \gamma^2)$. 따라서:

$$S_\xi(\omega) = 2kT\cdot\frac{\gamma}{\text{Im}\,\chi(\omega)/\omega \cdot \omega} = ?$$

더 직접적으로: $S_v(\omega) = \frac{2kT}{\omega}\text{Im}\,\chi_v(\omega)$ 의 형태가 FDT 의 일반 표현이다. 이 구조가 Ch2-02 에서 완전히 전개된다. $\square$

</details>

<details>
<summary><b>논문 비평: 랑주뱅(1908)과 아인슈타인(1905)의 접근법 비교</b></summary>

**문제.** Paul Langevin 의 1908년 논문 "Sur la théorie du mouvement brownien" (*C.R. Acad. Sci. Paris*, 146, 530)과 Einstein 의 1905년 논문 "Über die von der molekularkinetischen Theorie der Wärme geforderte Bewegung von in ruhenden Flüssigkeiten suspendierten Teilchen" (*Ann. Phys.*, 17, 549)을 비교하라. 두 접근법의 물리적 가정과 결론이 어떻게 다른가? 랑주뱅 방법이 아인슈타인 방법에 비해 어떤 장단점을 갖는가?

**풀이.**

**아인슈타인(1905)의 접근법:**
- **물리적 가정:** 확산-삼투압 균형, 충분히 긴 시간 스케일 $\tau \gg \tau_v$
- **수학적 방법:** 확률 밀도 $P(x,t)$ 의 이동 방정식(master equation)에서 확산 방정식 유도
- **결과:** $\langle x^2\rangle = 2Dt$, $D = kT/\gamma$
- **장점:** 수학적으로 엄밀; 확산의 거시적 기술과 직접 연결
- **단점:** 단일 입자 궤적의 동역학을 기술하지 않음; 단기 시간 거동 ($t \ll \tau_v$) 접근 불가

**랑주뱅(1908)의 접근법:**
- **물리적 가정:** 력의 분리 (마찰 + 요동), 요동력의 통계적 성질
- **수학적 방법:** 확률적 미분방정식(SDE)으로 단일 궤적 기술
- **결과:** $\langle v^2\rangle = kT/m$ (등분배), $\langle x^2\rangle = 2Dt$ (장기)
- **장점:** 물리적으로 직관적; 단기·장기 거동 모두 기술; 외력·포텐셜 쉽게 추가; 수치 시뮬레이션에 자연스럽게 이어짐
- **단점:** $\xi(t)$ 의 통계적 성질을 별도로 가정해야 함; 수학적 엄밀성(이토 vs 스트라토노비치) 문제

**두 접근법의 관계:**
두 방법은 동치다. 랑주뱅 방정식에서 포커-플랑크 방정식을 거쳐 확산 방정식이 나온다 (유도 5). 그러나 랑주뱅 방법이 더 강력하고 유연하다.

**역사적 맥락:**
아인슈타인의 1905년 논문은 원자의 실재를 증명하기 위한 가설적 분석이었다. 랑주뱅은 아인슈타인의 결과가 "수학적으로 복잡하다"고 비판하며, 동일한 결과를 훨씬 단순한 방법으로 유도했다. 역설적으로 랑주뱅 방법이 더 단순하지만, 그 기저에 있는 수학(이토 확률적분)은 더 정교함을 요구한다.

**현대적 의미:**
랑주뱅 방정식은 이후 포커-플랑크 방정식, 경로 적분(path integral), 확률 열역학의 기초가 되었다. 야르진스키 관계, 사가와-우에다 정리 등 현대 비평형 물리의 핵심 결과들이 모두 랑주뱅 방정식의 틀 안에서 유도된다(→ Ch5-04). $\square$

</details>

---

<div align="center">

[◀ 이전: 브라운 운동](./02-brownian-motion.md) · [📚 README](../README.md) · [다음: 요동의 스케일 ▶](./04-scale-of-fluctuations.md)

</div>
