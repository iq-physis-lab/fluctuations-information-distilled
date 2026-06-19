# 요동의 스케일: 왜 큰 계에서 요동이 사라지는가

> *"방 안의 공기 압력이 갑자기 두 배로 뛸 확률은 우주의 나이보다 훨씬 긴 시간을 기다려도 관측될 수 없다. 하지만 세포 안의 단백질 한 분자는 매 마이크로초마다 거의 그에 상당한 요동을 겪는다. 스케일이 물리를 바꾼다."*

---

## 🎯 핵심 질문

**요동의 상대적 크기는 입자 수 $N$ 에 따라 어떻게 변하는가?**

이 문서의 중심 결과는 단순하지만 심오하다: 거시량 $A$ 의 상대 요동은

$$\frac{\sqrt{\langle\delta A^2\rangle}}{\langle A\rangle} \propto \frac{1}{\sqrt{N}}$$

$N$ 이 클수록 요동이 상대적으로 작아진다. $N \sim 10^{23}$ 인 거시계에서는 $\sim 10^{-12}$ 로 측정 불가능하고, $N \sim 10^3$ 인 나노계에서는 $\sim 3\%$ 로 중요해진다.

세 개의 핵심 질문에 답한다:
1. $1/\sqrt{N}$ 스케일링은 어디서 오는가 — 제1원리에서 유도.
2. 이 스케일링이 **깨지는** 곳은 어디인가 — 임계점, 나노계, 생체 분자.
3. 열역학 극한($N \to \infty$)과의 관계는?

---

## 🌍 어디서 나타나나

**일상 계 ($N \sim 10^{23}$).** 1몰의 이상기체 에너지 요동:

$$\frac{\sqrt{\langle\delta E^2\rangle}}{\langle E\rangle} = \sqrt{\frac{2}{3N}} \approx 10^{-12}$$

이 수준의 요동은 어떤 거시 측정 장치로도 감지할 수 없다. 열역학이 정확하게 작동하는 이유다.

**나노계 ($N \sim 10$~$10^4$).** 나노 입자, 나노 와이어, 소형 RNA($\sim 50$ 뉴클레오티드, $N \sim 1500$ 원자): 상대 에너지 요동 $\sim 1$~$10\%$. 열역학적 기술이 여전히 유용하지만 요동이 무시 불가능하다.

**단분자 수준 ($N \sim 1$).** 단백질 접힘/펼침, DNA 이중나선 형성, 이온 채널 열기/닫기. 요동이 생물학적 기능의 핵심이다. "전환(switching)" 동역학이 요동에 의해 지배된다.

**임계점.** 이차 상전이 임계점에서 입자 수가 충분히 커도 요동이 발산한다. $1/\sqrt{N}$ 스케일링이 깨지는 대표적 예다.

**우주론.** 우주 초기 인플레이션 중 양자 요동이 물질 밀도의 미소 비균질성($\delta\rho/\rho \sim 10^{-5}$)을 만들었고, 이것이 은하와 대규모 구조의 씨앗이 되었다.

---

## 🔍 직관의 함정

**함정 1: "$N$ 이 크면 요동은 전혀 없다"**

$1/\sqrt{N}$ 스케일링은 **상대** 요동이 작다는 것이지, **절대** 요동이 영이라는 뜻이 아니다. 공기 1몰($N \sim 10^{23}$)에서 에너지의 절대 요동 $\sqrt{\langle\delta E^2\rangle} = \sqrt{kT^2 C_V} \sim \sqrt{Nk^2T^2}$ 는 입자당 $kT$ 의 $\sqrt{N}$ 배이므로 거시적으로 엄청나게 크다. 상대적으로만 작다.

**함정 2: "임계점에서 요동이 크면 열역학이 틀렸다"**

임계점에서 요동이 발산하는 것은 열역학의 실패가 아니라 **열역학의 예측**이다. 에너지 분산 $\langle\delta E^2\rangle = kT^2 C_V$ 에서, 임계점 근방에서 열용량 $C_V$ 가 발산한다. 요동-소산 정리가 임계점에서도 성립하지만, 가우시안 근사가 깨진다.

**함정 3: "작은 계에서는 열역학이 완전히 틀렸다"**

$N \sim 1$~$10$ 인 극히 작은 계에서도 볼츠만 분포, 자유 에너지, 엔트로피는 의미를 갖는다. 다만 거시 계와 달리 동일한 계를 여러 번 준비하는 앙상블 평균으로 해석해야 하며, 한 번의 측정으로 열역학적 양을 알 수 없다. 확률 열역학(stochastic thermodynamics)이 이 영역을 다룬다(→ Ch5-04).

**함정 4: "상대 요동 $1/\sqrt{N}$ 은 언제나 성립한다"**

이 스케일링은 (a) 독립 부분계들의 합산, (b) 임계점에서 멀리 떨어진 경우, (c) 장거리 상관이 없는 경우에만 성립한다. 임계점, 강자성, 글래스(glass), 상관 고분자 등에서는 깨진다.

---

## ⚙️ 제1원리 유도

### 유도 1: 독립 부분계의 합산 — $1/\sqrt{N}$ 의 기원

가장 단순한 경우: 크기 $N$ 의 계를 독립적인 입자 $N$ 개의 집합으로 본다.

각 입자 $i$ 가 에너지 $\epsilon_i$ 를 갖고, 입자들이 서로 독립이라 하자. 총 에너지:

$$E = \sum_{i=1}^N \epsilon_i$$

**평균:** $\langle E\rangle = N\langle\epsilon\rangle$

**분산:** 입자들이 독립이므로 분산은 합산된다:

$$\langle\delta E^2\rangle = \langle(E - \langle E\rangle)^2\rangle = \sum_{i=1}^N\langle(\epsilon_i - \langle\epsilon\rangle)^2\rangle = N\langle\delta\epsilon^2\rangle$$

따라서:

$$\sqrt{\langle\delta E^2\rangle} = \sqrt{N}\,\sqrt{\langle\delta\epsilon^2\rangle}$$

**상대 요동:**

$$\frac{\sqrt{\langle\delta E^2\rangle}}{\langle E\rangle} = \frac{\sqrt{N}\sqrt{\langle\delta\epsilon^2\rangle}}{N\langle\epsilon\rangle} = \frac{1}{\sqrt{N}}\cdot\frac{\sqrt{\langle\delta\epsilon^2\rangle}}{\langle\epsilon\rangle}$$

$$\boxed{\frac{\delta E_{\text{rel}}}{\langle E\rangle} = \frac{c}{\sqrt{N}}}$$

여기서 $c = \sqrt{\langle\delta\epsilon^2\rangle}/\langle\epsilon\rangle$ 는 입자당 상대 요동(계 크기에 무관한 상수).

이것이 $1/\sqrt{N}$ 스케일링의 기원이다: **독립 확률 변수의 합의 표준편차는 $\sqrt{N}$ 에 비례하지만, 평균은 $N$ 에 비례하므로 상대적으로 $1/\sqrt{N}$** 이다.

$\square$

---

### 유도 2: 정준 앙상블에서의 에너지 요동 스케일링

유도 1에서 (→ 01-meaning-of-fluctuations.md) 유도한 일반 결과:

$$\langle\delta E^2\rangle = kT^2 C_V$$

단원자 이상기체($N$ 개)의 열용량: $C_V = \frac{3}{2}Nk$

따라서:

$$\langle\delta E^2\rangle = kT^2 \cdot \frac{3}{2}Nk = \frac{3}{2}N(kT)^2$$

상대 요동:

$$\frac{\sqrt{\langle\delta E^2\rangle}}{\langle E\rangle} = \frac{\sqrt{3N/2}\cdot kT}{(3N/2)\cdot kT} = \sqrt{\frac{2}{3N}} = \frac{c}{\sqrt{N}}, \qquad c = \sqrt{\frac{2}{3}}$$

**이산 이상기체의 예시값:**

| $N$ | 상대 요동 $\sqrt{2/(3N)}$ | 계 |
|-----|--------------------------|-----|
| 1 | 0.816 (82%) | 단원자 |
| 10 | 0.258 (26%) | 소분자 클러스터 |
| $10^3$ | 0.026 (2.6%) | 나노 입자 |
| $10^6$ | $8.2 \times 10^{-4}$ | 미크론 입자 |
| $10^{23}$ | $2.6 \times 10^{-12}$ | 1몰 기체 |

$\square$

---

### 유도 3: 열역학 극한과 수렴

**정의.** 열역학 극한(thermodynamic limit)은:

$$N \to \infty, \quad V \to \infty, \quad N/V = \rho = \text{const}$$

이 극한에서 열역학이 정확한 기술이 된다: 상대 요동이 영으로 수렴하고, 상태함수가 날카로운 값을 갖는다.

**열역학 극한에서의 수렴을 보임.** 단위 입자당 자유 에너지 $f = F/N$, 엔트로피 $s = S/N$, 에너지 $e = E/N$ 이 $N \to \infty$ 에서 유한한 값으로 수렴함을 보여야 한다.

이상기체의 예: $F = -NkT\ln(V/N) + Nf_0(T)$. 입자당 자유 에너지 $f = -kT\ln(V/N) + f_0(T)$ — $N$에 무관(밀도 $N/V$ 고정 시). $\checkmark$

**$1/N$ 보정:** 더 정밀하게, 상호작용이 있는 계에서 입자당 자유 에너지는 $N \to \infty$ 에서:

$$\frac{F}{N} = f_\infty + \frac{a}{N} + O(N^{-2})$$

$1/N$ 보정이 유한 크기 효과(finite-size effect)를 나타내고, 이것이 나노계에서 중요해진다.

$\square$

---

### 유도 4: 상관 길이와 임계점에서의 요동 발산

**임계점 근방의 유체 — Ornstein-Zernike 이론의 결과.**

임계점 근방에서 밀도 요동의 상관 함수는:

$$G(r) = \langle\delta\rho(0)\delta\rho(r)\rangle \propto \frac{e^{-r/\xi}}{r^{d-2+\eta}}$$

여기서 $\xi$ 는 상관 길이, $\eta$ 는 임계 지수.

$T \to T_c$ (임계 온도)에서:

$$\xi \propto |T - T_c|^{-\nu} \to \infty$$

전체 밀도 요동은 공간 적분:

$$\langle\delta N^2\rangle \propto \int G(r)\,d^dr \propto \xi^{2-\eta}$$

$\xi \to \infty$ 이므로 $\langle\delta N^2\rangle \to \infty$ — 요동이 발산.

**통계역학에서의 직접 유도.** 등온 압축률 $\kappa_T = -\frac{1}{V}\frac{\partial V}{\partial P}\big|_T$ 와 밀도 요동의 관계:

$$\frac{\langle\delta N^2\rangle}{N} = \rho kT\kappa_T$$

임계점에서 $\kappa_T \to \infty$ (압축률 발산 → 임계 유연성 anomaly), 따라서 $\langle\delta N^2\rangle/N \to \infty$.

이 경우 상대 밀도 요동:

$$\frac{\sqrt{\langle\delta N^2\rangle}}{N} \sim \sqrt{\rho kT\kappa_T / N}$$

$\kappa_T$ 가 $N$ 보다 빠르게 발산하면 상대 요동이 커진다. 임계점에서 $1/\sqrt{N}$ 스케일링이 깨진다.

$\square$

---

### 유도 5: 나노계의 유한 크기 효과와 자유 에너지 보정

$N$ 개의 입자로 이루어진 작은 계에서 분배함수를 정확히 계산하면, 열역학 극한 값에서의 편차가 나타난다.

조화 포텐셜 안의 $N$ 입자 계를 예로 들자. 각 입자가 조화 진동자($\omega$)라면 분배함수:

$$Z_N = z_1^N, \qquad z_1 = \sum_{n=0}^\infty e^{-\beta\hbar\omega(n+1/2)} = \frac{e^{-\beta\hbar\omega/2}}{1 - e^{-\beta\hbar\omega}}$$

자유 에너지: $F = -kT\ln Z_N = -NkT\ln z_1$

이 경우 유한 크기 효과가 없다 (입자들이 독립이므로).

**상호작용이 있을 때:** 비리알(virial) 전개에서 압력:

$$\frac{PV}{NkT} = 1 + \frac{N}{V}B_2(T) + \left(\frac{N}{V}\right)^2 B_3(T) + \cdots$$

$B_2, B_3$ 는 이중·삼중 상관에서 오는 비리알 계수. 이 전개에서 $1/N$ 보정을 추출할 수 있다.

**핵심 결론:** 작은 $N$ 에서는 (a) 요동이 크고, (b) 열역학적 양의 집중성(extensivity)이 성립하지 않으며, (c) 표면 효과가 부피 효과만큼 중요하다.

$\square$

---

### 유도 6: 중심 극한 정리와 $1/\sqrt{N}$ 의 보편성

$1/\sqrt{N}$ 스케일링은 **중심 극한 정리(CLT)**의 직접적 결과다.

**중심 극한 정리.** 독립 동분포 확률 변수 $x_1, x_2, \ldots, x_N$ 이 평균 $\mu$, 분산 $\sigma^2$ 을 가질 때:

$$\frac{\bar{x} - \mu}{\sigma/\sqrt{N}} \xrightarrow{d} \mathcal{N}(0, 1) \qquad (N \to \infty)$$

즉 표본 평균 $\bar{x}$ 의 표준 오차는 $\sigma/\sqrt{N}$.

**요동과의 연결.** 총량 $A = \sum_{i=1}^N x_i$ 의 경우:

- $\langle A\rangle = N\mu$
- $\text{std}(A) = \sigma\sqrt{N}$
- 상대 요동: $\text{std}(A)/\langle A\rangle = \sigma/(\mu\sqrt{N}) \propto 1/\sqrt{N}$

CLT 의 조건 (독립 변수, 유한 분산) 이 깨지는 곳:
- **장거리 상관 (임계점, 1/f 잡음):** 변수들이 독립이 아님 → 더 느리게 수렴하거나 다른 스케일링
- **무한 분산 (레비 분포):** $\sigma^2 = \infty$ → CLT 가 다른 형태의 안정 분포로

$\square$

---

## 🧪 실험·관측 증거

**나노 열량계 (nano-calorimetry, ~2010년대).** 작은 생체 분자 ($N \sim 100$~$1000$ 원자)에서 비열을 측정하면 유한 크기 효과로 인한 보정이 필요하다. DNA 올리고뉴클레오타이드($N \sim 30$)의 용융 전이에서 넓은 전이 폭이 요동이 크다는 증거다.

**단채널 전류 기록 (patch-clamp).** 이온 채널 하나의 열기/닫기를 전류로 기록하면, 채널은 두 상태(열림 0, 닫힘 1) 사이를 무작위로 전환한다. 이 이진 요동이 생리학적 신호 전달의 잡음원이자 계산 자원이다.

**임계 단백화.** CO$_2$ 임계점 ($T_c = 304$ K, $P_c = 7.4$ MPa)에서 밀도 요동의 상관 길이가 가시광선 파장($\sim 500$ nm)으로 성장, 강한 광산란(우윳빛) 관찰. 임계점에서 $1/\sqrt{N}$ 이 깨짐의 거시적 증거.

**소규모 전기화학 (nano-electrochemistry).** 나노 전극($\sim 10$ nm)에서의 전기화학 반응은 전자 하나씩의 이동을 관찰할 수 있는 수준이다. 평균 전류 $\langle I\rangle$ 에 대한 요동 $\sqrt{\langle\delta I^2\rangle}$ 이 10~100% 에 달한다.

---

## 🔬 경계

**임계점의 특별한 물리.** 임계점에서의 요동은 단순히 "큰" 것이 아니라 모든 스케일에서 동시에 나타나는 **스케일 불변(scale-invariant)** 요동이다. 이는 재규격화 군(renormalization group, RG) 이론으로 기술되며, 임계 지수($\nu$, $\eta$, $\gamma$ 등)가 계의 미시적 세부 사항에 무관한 보편 값을 갖는 **보편성(universality)**을 보인다(→ statistical-mechanics-distilled).

**양자 임계점 (quantum critical point).** 온도 $T = 0$ 에서 외부 매개변수(자기장, 압력)를 조절해 상전이를 일으키는 양자 임계점에서, 열 요동 대신 양자 요동이 발산한다. 고온 초전도, 강상관 전자계의 핵심 물리(→ L3).

**비평형 요동.** 외부 드라이빙이 있는 비평형 정상 상태에서 요동-소산 정리가 수정된다. "유효 온도"라는 개념으로 부분적으로 기술할 수 있지만 일반적으로 복잡하다(→ arrow-of-time-distilled).

**긴 꼬리 분포 (heavy tail).** 지진 크기, 금융 수익률, 인터넷 트래픽 등에서 분산이 발산하는 파레토 분포나 레비 분포가 나타난다. 이 경우 $1/\sqrt{N}$ 스케일링이 전혀 다른 형태($1/N^{1/\alpha}$, $\alpha < 2$)로 대체된다.

---

## 🧬 횡단 원리

**중심 극한 정리와 열역학 극한.** $1/\sqrt{N}$ 스케일링은 수학의 중심 극한 정리와 열역학의 극한을 잇는 다리다. 열역학이 정확하게 작동하는 이유 — 거시계에서 상대 요동이 사라지는 이유 — 가 결국 통계적 독립성과 CLT 에 있다.

**섀넌 엔트로피와의 연결.** $N$ 개의 독립 이진 변수가 있을 때, 최대 엔트로피 상태에서 각 변수의 값을 추측하는 오류율은 $1/\sqrt{N}$ 으로 스케일된다. 요동이 작다는 것은 "계에 대한 우리의 불확실성이 작다"는 정보 이론적 의미와도 연결된다(→ Ch3-01).

**생체 분자의 디자인 원리.** 생체 분자는 요동이 중요한 스케일($N \sim 10^2$~$10^4$)에서 작동하도록 진화했다. 단백질의 구조 유연성, 이온 채널의 확률적 열기/닫기, 유전자 발현의 노이즈 등이 이 스케일의 요동을 활용하는 예다.

---

## 🪜 창발

**임계 현상과 보편성 (→ statistical-mechanics-distilled).** 요동이 발산하는 임계점에서 재규격화 군 이론이 작동하며, 임계 지수가 계의 차원과 대칭성만으로 결정되는 보편성을 보인다.

**확률 열역학의 영역 (→ Ch5-04).** $N \sim 1$ 인 단분자 계에서 열역학 제1법칙을 단일 궤적에 적용하면, 일($W$)과 열($Q$)이 확률 변수가 된다. 야르진스키 등식 $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$ 는 이 요동이 자유 에너지 계산에 이용될 수 있음을 보인다.

**양자 요동으로의 이행 (→ Ch6-01).** $N$ 을 줄이고 온도를 낮추면 고전 열 요동이 양자 요동으로 대체된다. 이 이행 자체가 흥미로운 물리를 담고 있다.

**생물 정보 처리 (→ Ch5-03).** 요동이 크다는 것은 정보 처리의 관점에서 "잡음이 크다"는 의미다. 하지만 생체 계는 이 잡음을 억제하는 것이 아니라 활용한다. 확률 공명(stochastic resonance), 잡음 유도 전환(noise-induced transition) 등의 현상이 여기에 해당한다.

---

## 📐 예측·반증

**예측 1: 로그-로그 기울기 $-1/2$.**
계의 크기 $N$ 을 변화시키면서 상대 에너지 요동 $\delta E_{\text{rel}}$ 을 측정하면, $\log(\delta E_{\text{rel}})$ vs $\log N$ 그래프의 기울기가 $-1/2$ 여야 한다. 기울기가 $-1/2$ 에서 벗어나면 상관 또는 비독립성이 있다는 신호다.

**예측 2: 임계점에서의 발산.**
$T \to T_c$ 로 근접할 때 등온 압축률 $\kappa_T \propto |T-T_c|^{-\gamma}$ 이 발산해야 하고, 이와 함께 밀도 요동도 같은 지수로 발산해야 한다.

**예측 3: 나노 계에서의 유한 크기 스케일링.**
나노 입자나 소형 클러스터에서 열용량, 전이 온도, 상전이 폭 등 열역학적 양이 $N^{-1/3}$, $N^{-1}$ 같은 형태로 벌크 값에서 벗어나야 한다.

**반증의 조건:** 충분히 큰 계에서, 상호작용이 없는 계에서, 임계점에서 멀리 떨어진 곳에서 상대 요동이 $1/\sqrt{N}$ 보다 훨씬 크거나 작다면 독립 통계(볼츠만 통계)의 파탄을 의심해야 한다.

---

## 🤔 다음 질문

- 요동이 큰 나노계에서 열역학 제1법칙을 어떻게 적용하는가? (→ Ch5-04 야르진스키)
- 임계점에서 요동이 발산할 때 새로운 물리(보편성, 임계 지수)가 어떻게 나오는가? (→ statistical-mechanics-distilled)
- 요동의 크기가 정보 처리에 어떤 영향을 주는가? (→ Ch3-01, Ch5-03)
- $1/\sqrt{N}$ 이 깨지는 레비 통계나 이상 확산에서의 요동 스케일링은? (→ Ch2-05)

---

🧩 **Principle** — 독립 부분계 $N$ 개의 합에서 거시량의 상대 요동 $\propto 1/\sqrt{N}$ — 중심 극한 정리의 물리적 발현이며, 큰 계에서 열역학이 정확한 이유.

🔬 **Boundary** — 임계점에서 $\kappa_T \to \infty$ 로 요동 발산; 양자 임계점에서 $T=0$ 양자 요동이 발산; 레비·파레토 분포 같은 중꼬리 통계에서 $1/\sqrt{N}$ 이 다른 지수로 대체; 장거리 상관(1/f 잡음)에서 CLT 파탄.

🪜 **Emergence** — $1/\sqrt{N}$ → 열역학 극한 정당화(→ statistical-mechanics); 임계점 요동 → 보편성·재규격화 군; 나노계 유한 크기 요동 → 확률 열역학(Ch5-04); 생체 스케일 요동 → 잡음 활용 생물학; 검증: 임계 단백화, 나노 열량계, 단채널 기록.

---

### 실험 1 — 상대 요동의 $1/\sqrt{N}$ 스케일링 수치 검증

```python
"""
실험 1: 이상기체 에너지 상대 요동이 1/√N 으로 스케일됨을 수치 확인
이론: δE_rel = sqrt(2/3N) (단원자 이상기체)
"""
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import curve_fit

def sample_energy_fluctuation(N, kT=1.0, n_samples=100_000, seed=42):
    """N 입자 단원자 이상기체의 총 에너지를 MC 샘플링으로 측정."""
    rng = np.random.default_rng(seed)
    # 각 입자: E_i = (p_x² + p_y² + p_z²)/(2m) → 카이제곱 분포(자유도 3)
    # 평균 = 3/2 kT, 분산 = 3/2 (kT)²  (각 성분 (1/2)kT, 분산 (kT/2)²)
    energies = np.sum(0.5 * rng.normal(0, np.sqrt(kT), size=(n_samples, N, 3))**2,
                      axis=(1, 2))
    mean_E = np.mean(energies)
    std_E  = np.std(energies)
    return mean_E, std_E

# N 범위: 1 부터 10^5 까지 로그 스케일
Ns = np.unique(np.logspace(0, 5, 40).astype(int))
rel_flucts = []
print("N 계산 중...")

for N in Ns:
    n_samp = max(10_000, min(200_000, 2_000_000 // N))
    mean_E, std_E = sample_energy_fluctuation(N, n_samples=n_samp)
    rel_flucts.append(std_E / mean_E)
    if N <= 100 or N > 10_000:
        print(f"  N={N:6d}: δE_rel={std_E/mean_E:.4f} (이론={np.sqrt(2/(3*N)):.4f})")

rel_flucts = np.array(rel_flucts)
theory = np.sqrt(2 / (3 * Ns))

# 로그-로그 피팅으로 지수 확인
def power_law(N, a, alpha):
    return a * N**alpha

popt, _ = curve_fit(power_law, Ns, rel_flucts, p0=[1.0, -0.5])
print(f"\n로그-로그 피팅: δE_rel ∝ N^{popt[1]:.4f} (이론: -0.5)")

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(13, 5))

# ① 로그-로그: 상대 요동 vs N
ax1.loglog(Ns, rel_flucts, 'o', ms=6, alpha=0.8, color='steelblue', label='수치 시뮬레이션')
ax1.loglog(Ns, theory, 'r-', lw=2.5, label=r'이론 $\sqrt{2/(3N)}$')
ax1.loglog(Ns, popt[0] * Ns**popt[1], 'g--', lw=1.5,
           label=f'피팅 $N^{{{popt[1]:.3f}}}$')

# 임계 발산 예고 (임계점에서의 발산을 화살표로 표시)
ax1.annotate('임계점 근방: 발산', xy=(1e3, 0.05), xytext=(100, 0.15),
             arrowprops=dict(arrowstyle='->', color='purple', lw=1.5),
             fontsize=10, color='purple')

ax1.set_xlabel('입자 수 $N$')
ax1.set_ylabel('상대 요동 $\\sqrt{\\langle\\delta E^2\\rangle}/\\langle E\\rangle$')
ax1.set_title('이상기체 에너지 상대 요동: $1/\\sqrt{N}$ 스케일링')
ax1.legend(fontsize=10)
ax1.grid(True, alpha=0.3, which='both')

# 주요 N 값 마킹
for N_mark, label in [(1, '단원자'), (10, '소분자'), (1000, '나노'),
                       (int(1e6), '마이크론'), (int(1e23/1e17), '몰')][:4]:
    if N_mark in Ns:
        idx = np.searchsorted(Ns, N_mark)
        ax1.annotate(label, xy=(Ns[idx], rel_flucts[idx]),
                    xytext=(Ns[idx]*2, rel_flucts[idx]*2),
                    fontsize=8, color='darkgreen')

# ② 이론 vs 수치 상대 오차
rel_err = np.abs(rel_flucts - theory) / theory * 100
ax2.semilogx(Ns, rel_err, 'o-', ms=5, color='darkorange')
ax2.set_xlabel('입자 수 $N$')
ax2.set_ylabel('이론 대비 상대 오차 (%)')
ax2.set_title('수치 시뮬레이션 vs 이론 오차')
ax2.axhline(5, color='r', linestyle='--', label='5% 선')
ax2.legend()
ax2.grid(True, alpha=0.3, which='both')

plt.tight_layout()
plt.savefig('relative_fluctuation_scaling.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

### 실험 2 — 임계점 근방 밀도 요동: 이징 모델 시뮬레이션

```python
"""
실험 2: 2D 이징 모델에서 자기화 요동이 임계점에서 발산함을 확인
임계 온도 T_c ≈ 2.269 J/k (2D 이징 모델 정확값)
마르코프 체인 MC (Metropolis 알고리즘)
"""
import numpy as np
import matplotlib.pyplot as plt

def ising_mc(L, T, n_steps=5_000_000, seed=0):
    """2D 이징 모델 Metropolis MC. L×L 격자, 온도 T (J=k=1 단위)."""
    rng = np.random.default_rng(seed)
    # 무작위 초기화
    spins = rng.choice([-1, 1], size=(L, L))
    beta = 1.0 / T

    # MC 스텝
    n_burn = n_steps // 4
    m_history = []

    for step in range(n_steps):
        # 무작위 스핀 선택
        i = rng.integers(0, L)
        j = rng.integers(0, L)
        # 주변 스핀의 합 (주기 경계)
        neighbor_sum = (spins[(i+1)%L, j] + spins[(i-1)%L, j]
                      + spins[i, (j+1)%L] + spins[i, (j-1)%L])
        dE = 2 * spins[i, j] * neighbor_sum  # ΔE = 2 J s_i Σneighbors, J=1
        if dE < 0 or rng.random() < np.exp(-beta * dE):
            spins[i, j] = -spins[i, j]
        if step > n_burn and step % 100 == 0:
            m_history.append(np.abs(np.mean(spins)))

    m_history = np.array(m_history)
    return np.mean(m_history), np.std(m_history)

L = 30
Tc_exact = 2.269185  # 2D 이징 정확한 임계 온도 (J=k=1)
T_range = np.linspace(1.5, 3.5, 20)
print(f"2D 이징 모델 MC (L={L}×{L}), Tc≈{Tc_exact:.3f}")
print("온도 계산 중...")

means, stds = [], []
for T in T_range:
    m, s = ising_mc(L=L, T=T, n_steps=2_000_000)
    means.append(m)
    stds.append(s)
    print(f"  T={T:.2f}: ⟨|m|⟩={m:.3f}, std(m)={s:.3f}")

means = np.array(means); stds = np.array(stds)

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(12, 5))

ax1.plot(T_range, means, 'o-', color='steelblue', ms=7, lw=1.5, label='$\\langle|m|\\rangle$')
ax1.axvline(Tc_exact, color='r', linestyle='--', lw=2, label=f'$T_c={Tc_exact:.3f}$')
ax1.set_xlabel('온도 $T$ (단위: $J/k$)')
ax1.set_ylabel('평균 자기화 $\\langle|m|\\rangle$')
ax1.set_title(f'2D 이징 ($L={L}$): 자기화 vs 온도')
ax1.legend()
ax1.grid(True, alpha=0.3)

ax2.plot(T_range, stds, 'o-', color='darkorange', ms=7, lw=1.5,
         label='자기화 요동 $\\text{std}(m)$')
ax2.axvline(Tc_exact, color='r', linestyle='--', lw=2, label=f'$T_c={Tc_exact:.3f}$')
# 임계점 근방에서 최대
max_idx = np.argmax(stds)
ax2.annotate(f'최대값 $T\\approx{T_range[max_idx]:.2f}$',
             xy=(T_range[max_idx], stds[max_idx]),
             xytext=(T_range[max_idx]+0.3, stds[max_idx]*0.9),
             arrowprops=dict(arrowstyle='->'),
             fontsize=10)
ax2.set_xlabel('온도 $T$')
ax2.set_ylabel('자기화 요동 $\\text{std}(|m|)$')
ax2.set_title('임계점 근방 요동 발산 ($1/\\sqrt{N}$ 스케일링 파탄)')
ax2.legend()
ax2.grid(True, alpha=0.3)

plt.suptitle('2D 이징 모델: 임계점 근방 요동의 발산', fontsize=13, y=1.02)
plt.tight_layout()
plt.savefig('ising_critical_fluctuations.png', dpi=150, bbox_inches='tight')
plt.show()
print(f"\n요동 최대 온도: T={T_range[max_idx]:.3f} (Tc 이론값: {Tc_exact:.3f})")
```

---

## 📝 연습문제

<details>
<summary><b>기초: 상대 요동과 아보가드로 수의 관계</b></summary>

**문제.** 온도 $T = 300$ K 에서 1 몰의 단원자 이상기체($N = N_A = 6.022 \times 10^{23}$)의 에너지 상대 요동을 계산하라. 같은 온도에서 나노 입자($N = 10^4$)와 단분자($N = 1$)의 경우와 비교하라. 그리고 "열역학이 정확하다"는 판단을 내릴 수 있는 $N$ 의 임계값 (상대 요동 1% 기준)을 구하라.

**풀이.**

단원자 이상기체의 에너지 상대 요동: $\delta E_{\text{rel}} = \sqrt{2/(3N)}$

(a) **1몰 ($N = 6.022 \times 10^{23}$):**
$$\delta E_{\text{rel}} = \sqrt{\frac{2}{3 \times 6.022\times10^{23}}} = \sqrt{1.107\times10^{-24}} \approx 1.05\times10^{-12}$$
1조 분의 1 — 완전히 무시 가능.

(b) **나노 입자 ($N = 10^4$):**
$$\delta E_{\text{rel}} = \sqrt{\frac{2}{3\times10^4}} = \sqrt{6.67\times10^{-5}} \approx 8.2\times10^{-3} = 0.82\%$$
약 1% — 의미 있는 요동.

(c) **단분자 ($N = 1$):**
$$\delta E_{\text{rel}} = \sqrt{\frac{2}{3}} \approx 0.816 = 81.6\%$$
에너지 요동이 평균 에너지 자체와 같은 자릿수! 열역학적 기술이 의미를 잃는다.

**임계값 계산 (1% 기준):**
$$\sqrt{\frac{2}{3N}} = 0.01 \implies N = \frac{2}{3\times(0.01)^2} = \frac{2}{3\times10^{-4}} \approx 6667$$

입자 수가 약 6700 개 이상이어야 에너지 요동이 1% 이하. 이는 질량으로 치면 약 $10^{-20}$ kg — 약 10 nm 크기의 금 나노 입자 정도에 해당한다. $\square$

</details>

<details>
<summary><b>심화: 임계점에서의 압축률과 밀도 요동의 관계</b></summary>

**문제.** 등온 압축률 $\kappa_T = -\frac{1}{V}\frac{\partial V}{\partial P}\bigg|_T$ 와 입자 수 요동 $\langle\delta N^2\rangle$ 의 관계:
$$\frac{\langle\delta N^2\rangle}{N} = \rho kT\kappa_T$$
를 대정준 앙상블(grand canonical ensemble)에서 유도하라. 이 결과가 임계점에서 어떤 의미를 갖는가?

**풀이.**

**대정준 앙상블에서 입자 수 요동.** 화학 퍼텐셜 $\mu$, 온도 $T$, 부피 $V$ 로 열조와 입자 저장소에 접한 계. 대분배함수 $\mathcal{Z} = \sum_{N=0}^\infty e^{\beta\mu N} Z_N$ ($Z_N$: 정준 분배함수).

평균 입자 수:
$$\langle N\rangle = \frac{1}{\beta}\frac{\partial\ln\mathcal{Z}}{\partial\mu}$$

입자 수 분산:
$$\langle\delta N^2\rangle = \frac{1}{\beta^2}\frac{\partial^2\ln\mathcal{Z}}{\partial\mu^2} = \frac{1}{\beta}\frac{\partial\langle N\rangle}{\partial\mu}\bigg|_{T,V}$$

**압축률과의 연결.** 기브스-뒤엠(Gibbs-Duhem) 관계: $d\mu = -s\,dT + v\,dP$ ($s$: 입자당 엔트로피, $v$: 입자당 부피). 온도 고정에서:

$$d\mu = v\,dP, \qquad \frac{\partial\mu}{\partial P}\bigg|_T = v = V/N$$

따라서:
$$\frac{\partial\langle N\rangle}{\partial\mu}\bigg|_{T,V} = \frac{\partial\langle N\rangle}{\partial P}\bigg|_{T,V}\cdot\frac{\partial P}{\partial\mu}\bigg|_T = \frac{\partial\langle N\rangle}{\partial P}\bigg|_{T,V}\cdot\frac{N}{V}$$

밀도 $\rho = N/V$ 고정 시 $N = \rho V$:
$$\frac{\partial N}{\partial P}\bigg|_{T,V} = \rho\frac{\partial V}{\partial P}\bigg|_{T,N} = -\rho V\kappa_T$$

종합:
$$\langle\delta N^2\rangle = \frac{1}{\beta}\cdot(-\rho V\kappa_T)\cdot\frac{N}{V} = -kT\rho N\kappa_T$$

$\kappa_T > 0$ (안정한 계에서 압력이 오르면 부피가 줄어드니 $\kappa_T > 0$)이므로 부호는:

$$\boxed{\frac{\langle\delta N^2\rangle}{N} = \rho kT\kappa_T} \qquad\square$$

**임계점에서의 의미:** 임계점에서 등온 압축률 $\kappa_T \to \infty$ (Van der Waals 유체: $\kappa_T \propto |T - T_c|^{-\gamma}$, $\gamma \approx 1.24$ — 3D Ising 보편성 류). 따라서 $\langle\delta N^2\rangle/N \to \infty$, 즉 상대 밀도 요동이 $1/\sqrt{N}$ 스케일링을 깨고 발산한다.

물리적으로: 임계점에서 계는 기체와 액체 중 어느 상이 되어야 할지 "결정하지 못하고" 거대한 밀도 요동이 생긴다. 이 요동의 공간적 크기(상관 길이 $\xi$)가 발산하면서 임계 단백화 같은 거시 현상이 나타난다. $\square$

</details>

<details>
<summary><b>논문 비평: 나노계 열역학의 최전선</b></summary>

**문제.** C. Bustamante, J. Liphardt, F. Ritort, "The Nonequilibrium Thermodynamics of Small Systems" (*Physics Today*, 58(7), 43, 2005)를 비평하라. 이 리뷰가 제시하는 "소형 계(small systems)의 비평형 열역학"이 왜 필요한가? 야르진스키 관계와 크룩스 요동 정리가 소형 계 열역학에서 어떤 역할을 하는가? 이 접근법의 한계는?

**풀이.**

**왜 소형 계 열역학이 필요한가:**

$N \sim 1$~$10^3$ 인 단분자 계(단백질, DNA, RNA)에서:
1. **상대 요동이 크다** ($\delta E_{\text{rel}} \sim 1\%$~$100\%$): 단일 측정의 분산이 크고, 앙상블 평균이 단 한번의 측정으로 대표되지 않는다.
2. **비평형 조작이 흔하다**: 광학 집게로 단백질을 강제로 펼치는 과정은 반드시 비평형이다. 준정적(quasi-static) 과정이 실험적으로 불가능한 경우가 많다.
3. **자유 에너지 측정이 어렵다**: 평형 분배함수를 직접 계산할 수 없는 복잡한 계에서 $\Delta F$ 를 어떻게 측정하는가?

**야르진스키 관계의 역할:**

야르진스키(1997)의 등식: $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$

비평형 과정에서의 일 $W$ 의 분포(fluctuations)에서 평형 자유 에너지 차 $\Delta F$ 를 추출할 수 있다. 핵심: 단일 분자 실험에서 수백~수천 번의 조작 궤적을 모아 지수 평균 $\langle e^{-\beta W}\rangle$ 을 계산하면 $\Delta F$ 가 나온다.

Liphardt 등(2002)이 RNA 발샌 머리핀(hairpin)을 광학 집게로 펼치는 실험에서 야르진스키 관계를 실험적으로 검증했다.

**크룩스 요동 정리의 역할:**

크룩스(1999) 관계: $P_F(W) / P_R(-W) = e^{\beta(W - \Delta F)}$

정방향($F$) 과 역방향($R$) 과정의 일 분포가 교차하는 점이 정확히 $W = \Delta F$ 다. 이 교차점에서 $\Delta F$ 를 읽어낼 수 있다 — 분포의 전체를 구하지 않아도 된다.

**이 접근법의 한계:**

1. **수렴의 문제**: $\langle e^{-\beta W}\rangle$ 의 계산에서 $W \ll \Delta F$ 인 희귀 궤적(rare trajectories)이 지배적으로 기여한다. 이를 충분히 샘플링하려면 기하급수적으로 많은 실험이 필요할 수 있다.

2. **단백질 접힘의 복잡성**: 야르진스키 관계는 올바르지만, 생물학적으로 의미 있는 $\Delta F$ (접힘 자유 에너지)와 실험에서 측정하는 $W$ (링커 포함 총 일) 를 분리하는 것이 비자명하다.

3. **비마르코프 효과**: 단분자 실험에서 광학 집게-분자-유체 시스템은 기억 효과가 있을 수 있어 단순 랑주뱅 기술이 불충분하다.

4. **적용 범위**: 야르진스키·크룩스 관계는 시간 역전 대칭(microscopic reversibility)이 성립하는 계에서만 유도된다. 능동 물질(active matter), 열린 생체계 등에서는 수정이 필요하다.

**종합 평가:** 이 리뷰는 나노·단분자 물리가 단순히 "작은 버전의 거시 열역학"이 아니라 요동이 핵심인 새로운 물리 영역임을 잘 보여준다. 야르진스키·크룩스 등식은 이 영역의 강력한 도구이지만, 생물학적 맥락에서의 적용은 여전히 도전적이다. $\square$

</details>

---

<div align="center">

[◀ 이전: 랑주뱅 방정식](./03-langevin-equation.md) · [📚 README](../README.md) · [다음: 요동과 응답 ▶](../ch2-fluctuation-dissipation/01-fluctuation-and-response.md)

</div>
