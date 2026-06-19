# 카시미르 효과: 진공이 민다

> **Physis Layer 2 — Fluctuations & Information Distilled**  
> 진공도 떤다; 빈 공간도 힘을 낸다.

---

## 🎯 핵심 질문

두 장의 금속판을 진공 속에 수 나노미터 간격으로 나란히 세워 두면 어떤 일이 일어날까? 고전 전자기학은 "아무것도 없다"고 답한다. 그러나 양자역학은 다르다. **아무것도 없는 진공 자체가 흔들리며, 그 흔들림이 판을 서로 끌어당기는 힘을 만든다.**

이 현상을 **카시미르 효과(Casimir effect)**라 한다. 1948년 네덜란드 물리학자 헨드릭 카시미르(Hendrik Casimir)가 이론적으로 예측했고, 1997년 스티브 라모로(Steve Lamoreaux)가 실험으로 확인했다. 핵심 결과는 하나의 공식으로 압축된다:

$$\boxed{\frac{F}{A} = -\frac{\pi^2 \hbar c}{240\, d^4}}$$

여기서 $d$는 두 판의 간격, $\hbar$는 환산 플랑크 상수, $c$는 빛의 속도이다. 음의 부호는 **인력**을 의미한다. 이 힘의 근원은 판 사이 영공간에서의 전자기 진공 요동(vacuum fluctuations) — 즉 **영점 에너지(zero-point energy)**의 기하학적 의존성이다.

핵심 질문을 세 층위로 정리하면:
1. 진공 에너지는 실재하는가, 아니면 계산상 편의적 인공물인가?
2. 발산하는 무한합을 어떻게 물리적으로 의미 있는 유한값으로 다루는가?
3. 이 효과는 거시 세계(나노기술, 우주론)와 어떻게 연결되는가?

---

## 🌍 어디서 나타나나

카시미르 효과는 여러 물리·공학 문맥에서 모습을 드러낸다.

**나노 기계(NEMS/MEMS):** 수십~수백 나노미터 간격의 미세 기계 요소들은 카시미르 힘 때문에 서로 달라붙는 **풀인 불안정성(pull-in instability)**을 겪는다. $d = 100\,\text{nm}$에서의 카시미르 압력은 대략 $10^{-1}\,\text{Pa}$로, 기계적 복원력과 경쟁할 수 있는 수준이다.

**콜로이드 화학:** 분산 매질 속의 콜로이드 입자들 사이에는 **반데르발스-카시미르-리프시츠(van der Waals–Casimir–Lifshitz)** 힘이 작용한다. 입자 간격이 수십 나노미터 이하일 때 비지연(non-retarded) 반데르발스 힘이 우세하지만, 간격이 커지면 빛의 유한 속도로 인한 지연 효과가 중요해지고 카시미르 체계로 전환된다.

**생물물리학:** 세포막, 단백질 접힘, DNA 이중 나선의 안정성에서도 이와 유사한 카시미르형 요동 유발 힘이 논의된다.

**우주론:** 진공 에너지 밀도 $\rho_\Lambda \sim \hbar c / \ell_P^4$(플랑크 길이 $\ell_P$)가 관측된 우주론적 상수(암흑 에너지 $\Lambda$)와 극단적으로 불일치하는 **진공 에너지 문제(cosmological constant problem)**는 카시미르 효과 연구와 긴밀히 연결된다(→ L5).

---

## 🔍 직관의 함정

카시미르 효과를 처음 접하는 학습자가 빠지기 쉬운 직관의 함정들을 짚어 보자.

**함정 1: "힘은 전하나 질량이 있어야 생긴다"**  
고전역학에서 힘은 명시적 원천(전하, 질량, 용수철)을 필요로 한다. 카시미르 효과는 전하도, 질량도, 용수철도 없는 순수한 진공에서 힘이 발생한다는 것을 보여 준다. 원천은 **진공 요동 자체**이다.

**함정 2: "발산하는 합은 물리에서 쓸모없다"**  
$\sum_{n=1}^\infty n$은 명백히 발산한다. 그러나 이 발산을 다루는 **해석적 연속(analytic continuation)**과 **제타 함수 규격화(zeta function regularization)**를 통해 유한하고 실험적으로 측정 가능한 양이 추출된다. 규격화는 수학적 꼼수가 아니라 물리적으로 올바른 절차이다.

**함정 3: "카시미르 힘은 반데르발스 힘과 같다"**  
둘 다 전자기적 기원을 갖지만 다르다. 반데르발스 힘은 쌍극자 상호작용의 합산이고, 카시미르 힘은 거시 도체 판 사이의 경계 조건이 진공 모드 구조를 바꿔 생기는 집합적(collective) 효과이다. 거리 의존성도 다르다: 반데르발스 $\propto 1/d^3$, 카시미르 $\propto 1/d^4$.

**함정 4: "진공 에너지는 기준점이므로 관측 불가능하다"**  
에너지의 절대값은 고전적으로 정의되지 않지만, **에너지의 기하학적 의존성**—즉 경계 조건에 따른 에너지 변화—은 관측 가능하다. 카시미르 힘은 이 차이를 직접 측정한다.

---

## ⚙️ 제1원리 유도

### 단계 0: 자유 공간의 전자기장 영점 에너지

양자 전기역학(QED)에서 전자기장은 모드 $\mathbf{k}$별로 독립된 양자 조화 진동자로 분해된다. 각 모드의 에너지 고유값은

$$E_n = \left(n + \frac{1}{2}\right)\hbar\omega_k, \quad n = 0, 1, 2, \ldots$$

이므로 진공 상태($n=0$)에서도 각 모드는 $\tfrac{1}{2}\hbar\omega_k$의 **영점 에너지**를 갖는다. 자유 공간의 총 진공 에너지는

$$E_\text{vac} = \sum_{\mathbf{k}} \frac{1}{2}\hbar\omega_k = \sum_{\mathbf{k}} \frac{\hbar c |\mathbf{k}|}{2}$$

으로, 모드가 연속이므로 발산한다. 이 발산이 문제의 출발점이다.

### 단계 1: 두 평행 도체 판 사이의 모드 양자화

두 완전 도체 평판이 $z = 0$과 $z = d$에 놓여 있다고 하자. 완전 도체 경계 조건은 표면에서 전기장의 접선 성분이 $0$이어야 함을 요구한다:

$$E_\parallel\big|_{z=0} = E_\parallel\big|_{z=d} = 0$$

이로부터 $z$ 방향 파수 $k_z$가 양자화된다:

$$k_n = \frac{n\pi}{d}, \quad n = 1, 2, 3, \ldots$$

$x, y$ 방향은 여전히 연속이다. 편광(polarization) 자유도 2를 포함하면, 판 사이의 에너지 스펙트럼은

$$\omega_{n,\mathbf{k}_\perp} = c\sqrt{\mathbf{k}_\perp^2 + \left(\frac{n\pi}{d}\right)^2}$$

이다. 여기서 $\mathbf{k}_\perp = (k_x, k_y)$.

### 단계 2: 단위 면적당 에너지 — 1차원 유추

3차원 계산을 진행하기 전에, 핵심 아이디어를 명확히 하기 위해 1차원 유추부터 살펴본다. 1D에서 $x$ 방향만 고려하면 판 사이의 단위 길이당 진공 에너지는

$$\frac{E(d)}{L} = \frac{\hbar c}{2} \cdot \frac{\pi}{d} \sum_{n=1}^{\infty} n$$

이 합 $\sum_{n=1}^\infty n$은 발산한다. 그러나 제타 함수 규격화를 통해 의미 있는 값을 추출할 수 있다.

### 단계 3: 제타 함수 규격화

리만 제타 함수는

$$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s}, \quad \text{Re}(s) > 1$$

로 정의되지만, 해석적 연속을 통해 $s < 0$으로도 확장된다. 우리에게 필요한 값은

$$\sum_{n=1}^{\infty} n = \sum_{n=1}^{\infty} n^1 = \zeta(-1)$$

이며, 해석적 연속에 의해

$$\zeta(-1) = -\frac{1}{12}$$

이 결과는 물리적으로 다음과 같이 이해할 수 있다: 규격화(자외선 차단 함수 $e^{-\epsilon n}$을 도입하여 $\epsilon \to 0$ 극한을 취하는 **드미트리예프-페르미 규격화**나 **파울리-빌라르 규격화**)를 통해 발산하는 부분은 $d$에 무관한 상수로 나타나 물리 결과에 영향을 주지 않는다. 오직 유한하고 $d$에 의존하는 부분만 힘에 기여한다:

$$\sum_{n=1}^{\infty} n \;\xrightarrow{\text{규격화}}\; -\frac{1}{12}$$

$\square$

### 단계 4: 3차원 전체 계산

3차원에서 두 편광과 연속 횡방향 모드를 포함한 단위 면적당 에너지는

$$\frac{E(d)}{A} = 2 \cdot \frac{1}{2} \int \frac{d^2\mathbf{k}_\perp}{(2\pi)^2} \left[\sum_{n=0}^{\infty}{}' \hbar c \sqrt{\mathbf{k}_\perp^2 + \left(\frac{n\pi}{d}\right)^2}\right]$$

여기서 프라임($'$)은 $n=0$ 항에 $1/2$ 가중치를 부여함을 나타낸다($n=0$은 편광 자유도 1개). 이 발산하는 적분을 제타 함수 규격화로 처리하면:

극좌표로 전환하고, 자외선 발산을 적절히 규격화한 뒤 $d$에 의존하는 유한 부분만 추출하면:

$$\frac{E_\text{Casimir}}{A} = -\frac{\pi^2 \hbar c}{720\, d^3}$$

음의 부호는 판 사이의 에너지가 판이 없을 때보다 작다는 것을 의미한다 — 이것이 인력의 근원이다. $\square$

### 단계 5: 카시미르 힘 도출

힘은 에너지를 판 간격에 대해 미분하여 얻는다:

$$\frac{F}{A} = -\frac{\partial}{\partial d}\left(\frac{E_\text{Casimir}}{A}\right) = -\frac{\partial}{\partial d}\left(-\frac{\pi^2 \hbar c}{720\, d^3}\right)$$

$$= -\frac{3\pi^2 \hbar c}{720\, d^4} = -\frac{\pi^2 \hbar c}{240\, d^4}$$

$$\boxed{\frac{F}{A} = -\frac{\pi^2 \hbar c}{240\, d^4}} \quad \square$$

음의 부호 = **인력(attractive force)**. 판을 서로 가깝게 당긴다.

### 물리적 해석

왜 인력인가? 핵심은 **모드 수의 비대칭**이다.

- **판 사이(inside):** $z$ 방향 모드가 $k_n = n\pi/d$로 양자화되어, 특히 장파장 모드($\lambda > 2d$)는 존재할 수 없다. **모드 수가 제한된다.**
- **판 바깥(outside):** 모든 파장의 모드가 자유롭게 존재한다. **모드 수가 풍부하다.**

진공 압력의 관점에서: 바깥쪽 진공 요동이 판을 안쪽으로 미는 압력이, 제한된 판 사이의 요동이 판을 바깥으로 미는 압력보다 크다. **순 효과는 판을 서로 끌어당기는 것이다.**

이것은 음파에 비유할 수 있다: 두 배의 내부 공간에 들어갈 수 있는 음파의 수가 바깥보다 적으면, 바깥의 음압이 배를 안으로 밀어 붙인다.

$$\text{(바깥 모드 압력)} > \text{(안 모드 압력)} \implies F_\text{net}: \text{인력}$$

수치 예시: $d = 100\,\text{nm}$에서

$$\left|\frac{F}{A}\right| = \frac{\pi^2 \times 1.055\times10^{-34} \times 3\times10^8}{240 \times (10^{-7})^4} \approx 0.13\,\text{Pa}$$

이는 대기압($\sim 10^5\,\text{Pa}$)의 $10^{-6}$ 수준이지만, 나노스케일 기계에서는 무시할 수 없는 힘이다.

---

## 🧪 실험·관측 증거

### Lamoreaux (1997) — 첫 정밀 측정

스티브 라모로는 비틀림 진자(torsion pendulum)를 이용해 카시미르 힘을 처음으로 정밀 측정했다. 실험 구성:

- **기하학:** 평판 vs. 구면 렌즈(sphere-plane geometry). 이는 $F_\text{sphere-plane} = 2\pi R \cdot E_\text{Casimir}/A$ (프록시미티 포스 근사, PFA)로 연결된다.
- **측정 범위:** $d = 0.6\,\mu\text{m}$에서 $6\,\mu\text{m}$
- **정확도:** 이론값과 **5% 이내** 일치
- **핵심 도전:** 정전기 패치 전압(electrostatic patch potentials), 표면 거칠기, 온도 효과 등의 계통 오차 보정

이 측정은 진공 영점 에너지가 측정 가능한 힘을 만들어 낸다는 최초의 고정밀 증거였다.

### Mohideen & Roy (1998) — 개선된 측정

원자력 현미경(AFM)을 사용하여 더 작은 거리($d = 0.1\,\mu\text{m}$에서 $0.9\,\mu\text{m}$)에서 측정:

- **정확도:** 이론과 **1% 이내** 일치
- **개선 사항:** 더 작은 표면적으로 패치 효과 감소, AFM의 높은 힘 감도

### Chan et al. (2001) — MEMS 측정

미세전기기계 시스템(MEMS) 비틀림 진동자를 이용:

- 판-판(plate-plate) 기하학에서 직접 측정
- 힘의 $d^{-4}$ 스케일링 법칙을 직접 검증

### 온도 의존성과 Drude 논쟁

현재도 진행 중인 중요한 논쟁이 있다: 실제 금속 도체에서 자유 전자의 분산(Drude 모델)을 어떻게 카시미르 계산에 포함시키느냐에 따라 이론 예측이 달라지며, 어느 모델이 실험과 더 잘 맞는지는 아직 열린 문제이다(→ L3 QFT).

---

## 🔬 경계

카시미르 공식 $F/A = -\pi^2\hbar c/240\,d^4$는 다음 가정들 위에 세워진 이상화다:

**1. 완전 도체 가정($\sigma \to \infty$):**  
실제 금속은 유한 전도도를 갖는다. 플라즈마 주파수 $\omega_p$ 이상에서는 금속이 투명해지므로, 고주파 모드는 경계 조건을 느끼지 못한다. 리프시츠(Lifshitz) 이론은 실제 유전 함수 $\varepsilon(\omega)$를 사용하여 이를 보정한다.

**2. 무한 평판 가정:**  
실제 판은 유한하다. 판 가장자리 효과(edge effects)는 판 크기가 $d$보다 훨씬 클 때 무시 가능하지만, 나노 스케일 구조에서는 중요해진다.

**3. 극소 거리 $d \lesssim 1\,\text{nm}$ 한계:**  
원자 간격에 가까워지면 연속 매질 근사가 깨지고, 개별 원자의 반데르발스 상호작용으로 돌아가야 한다. 카시미르 체계와 반데르발스 체계의 교차는 **지연 길이(retardation length)** $\lambda_0 \sim \hbar c / E_0$ (여기서 $E_0$는 특성 전자 에너지)가 기준이 된다.

**4. 고온 보정($k_BT \gg \hbar c/d$):**  
온도가 높거나 거리가 클 때 열 요동이 양자 요동보다 지배적이 된다. 임계 거리 $d^* = \hbar c / k_BT$는 상온에서 약 $7.6\,\mu\text{m}$이다. 이 거리 이상에서는 고전 열역학 형태의 공식으로 전환된다.

**5. 기하학 의존성:**  
공식은 평행 판에 특화되어 있다. 구-판, 구-구, 원통-판 등 다른 기하학에서는 계수가 달라지며, 프록시미티 포스 근사(PFA)를 통해 근사하거나 수치 계산이 필요하다.

---

## 🧬 횡단 원리

카시미르 효과는 여러 물리 분야를 관통하는 보편적 원리들을 예시한다.

**1. 경계 조건이 진공 구조를 바꾼다**  
이는 양자 장론(QFT) 전반의 원리다: 장의 경계 조건(또는 배경 시공간 기하)이 진공 에너지를 바꾼다. 블랙홀 주위의 하울링(Hawking) 복사도 이와 유사하게, 지평선이라는 경계가 진공 모드 구조를 바꿔 온도를 만든다(→ L4 블랙홀 열역학).

**2. 규격화와 물리적 관측가능량**  
발산하는 양에서 유한한 관측가능량을 추출하는 규격화·재규격화 기법은 현대 QFT의 근간이다. 카시미르 효과는 이 기법이 실험적으로 검증되는 가장 직접적인 사례이다(→ L3 QFT).

**3. 유효 이론의 한계와 교체**  
각 스케일마다 적절한 기술이 있다: $d \gg \lambda_0$이면 카시미르, $d \ll \lambda_0$이면 반데르발스, $d \sim \ell_P$이면 양자 중력이 필요하다. 유효 이론(effective theory) 사고방식은 물리 전반에 걸쳐 중요하다.

**4. 통계역학의 카시미르 유사 현상**  
임계점 근방의 유체나 자성체에서도 유사한 "임계 카시미르 힘(critical Casimir force)"이 나타난다. 여기서는 열 요동(thermal fluctuations)이 진공 요동 대신 역할을 한다. 이는 카시미르 효과가 진공 요동에 특화된 것이 아니라, **요동 + 경계 조건 = 요동 유발 힘**이라는 일반 원리임을 보여 준다.

---

## 🪜 창발

카시미르 효과는 물리학의 위계적 구조에서 어떻게 위치하는가?

**더 미시적 기술에서:** 카시미르 힘은 두 판 구성 원자들 사이의 지연된 반데르발스(런던-반데르발스) 힘의 합산에서 **창발**한다. 개별 원자-원자 상호작용 $U(r) \propto -C_7/r^7$(지연 영역)을 모든 원자 쌍에 대해 더하면 판-판 카시미르 공식이 나온다. 이것이 **리프시츠 이론(Lifshitz theory)**의 관점이다.

**더 거시적 기술로:** 카시미르 힘은 나노 기계 시스템에서 집합적 불안정성—풀인 붕괴(pull-in collapse)—을 낳는다. 이는 단일 분자 힘이 거시 기계 파괴로 이어지는 스케일 횡단이다.

**우주론으로:** 판-판 카시미르 에너지 밀도를 우주적 스케일로 외삽하면 우주론적 상수 $\Lambda$와 연결되지만, 실측 $\Lambda$와의 사이에는 $10^{120}$배의 불일치—**가장 나쁜 이론 예측**이라 불리는—가 있다. 카시미르 효과는 진공 에너지가 실재함을 증명하지만, 왜 그것이 그토록 작은지는 미해결 문제다(→ L5 우주론).

---

## 📐 예측·반증

카시미르 이론이 제출하는 구체적 예측들:

**1. 거리 스케일링:** $F/A \propto d^{-4}$. 거리가 2배 증가하면 힘은 $2^4 = 16$배 감소해야 한다. 이 스케일링은 이미 여러 실험에서 검증되었다.

**2. 플랑크 상수 의존성:** 힘이 $\hbar$에 비례하므로 순수하게 양자 효과임을 나타낸다. $\hbar \to 0$ 고전 극한에서 사라진다.

**3. 물질 의존성(Lifshitz 이론):** 완전 도체가 아닌 실제 물질에서는 유전 함수 $\varepsilon(\omega)$에 따라 힘의 크기가 달라진다. 이는 서로 다른 물질 조합으로 검증 가능하다.

**4. 반발 카시미르 힘:** 특정 물질 조합—$\varepsilon_1 < \varepsilon_3 < \varepsilon_2$인 두 물질이 유전 매질 속에 놓인 경우—에서는 **반발** 카시미르 힘이 예측된다. Munday et al.(2009)이 금(Au)-헬륨II-실리카(SiO₂) 시스템에서 실험적으로 확인했다. 이는 마찰 없는 베어링(frictionless bearing)에 응용될 수 있다.

**반증 가능성:** 만약 $F/A \propto d^{-4}$ 스케일링이 성립하지 않거나, 물질 의존성 예측이 틀리거나, $\hbar = 0$에서도 힘이 존재한다면 이론은 수정되어야 한다. 현재까지 모든 정밀 실험은 이론과 일치한다.

---

## 🤔 다음 질문

카시미르 효과를 이해하고 나면 더 깊은 질문들이 열린다:

**1. 동적 카시미르 효과(Dynamical Casimir Effect):** 판이 빠르게 움직이면 진공에서 실제 광자가 생성된다. 이 현상은 2011년 초전도 회로에서 간접적으로 확인되었다. 진공에서 입자를 어떻게 만드는가?

**2. 진공 에너지와 중력:** 진공 에너지는 아인슈타인 방정식의 오른쪽에 $\Lambda g_{\mu\nu}$ 항으로 들어간다. 그러나 QFT로 예측하는 진공 에너지와 관측된 $\Lambda$ 사이의 불일치는 어디서 오는가? (→ L5)

**3. 카시미르 마찰(Casimir friction):** 두 판이 평행하게 미끄러질 때 진공 요동이 마찰력을 만드는가? 이것은 **진공이 에너지를 소산시킨다**는 의미인가?

**4. 위상학적 카시미르 효과:** 비유클리드 위상을 갖는 공간에서 카시미르 에너지는 어떻게 되는가? 콤팩트 여분 차원을 갖는 끈 이론에서 카시미르 에너지는 여분 차원의 안정화 메커니즘으로 논의된다.

**5. 정보와 진공:** 진공 요동을 정보 이론적으로 기술할 수 있는가? 판 사이의 모드 제한은 정보 엔트로피의 감소인가? (→ L2 ch7 양자 정보)

---

🧩 **Principle** — 카시미르 힘은 진공 영점 에너지의 기하학적 의존성에서 비롯된다: 두 도체 사이의 모드 제한이 $F/A = -\pi^2\hbar c/240\,d^4$ 의 인력을 낳으며, 빈 공간이 힘을 가진다는 것을 측정으로 확인한다.
🔬 **Boundary** — 완전 도체·무한 평판 가정이 깨지는 현실 물질(유전체), 판 분리가 원자 간격에 가까운 극소 거리, 온도 보정이 중요해지는 고온 환경에서 단순 공식은 수정이 필요하다.
🪜 **Emergence** — 카시미르 효과는 양자 전기역학(QED)의 진공 분극으로 더 깊게 기술되고(→ L3 QFT), 나노 기계(MEMS)의 불안정성 원인이 되며, 우주론적 상수(암흑 에너지)와 진공 에너지의 연결을 시사한다(→ L5).

---

### 실험 2 — 카시미르 힘 스케일링 F/A ∝ 1/d⁴ 검증

```python
import numpy as np
import matplotlib.pyplot as plt

# 물리 상수 (SI 단위)
hbar = 1.0546e-34   # J·s
c = 3.0e8           # m/s
pi = np.pi

# 카시미르 압력 공식: P = -π²ℏc/(240 d⁴)
def casimir_pressure(d):
    """카시미르 압력 [Pa] — d: 판 간격 [m]"""
    return -pi**2 * hbar * c / (240 * d**4)

# 판 간격 범위: 10 nm ~ 1 μm
d_vals = np.logspace(-8, -6, 200)  # m
P_vals = np.abs(casimir_pressure(d_vals))  # 인력이므로 절대값

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# 왼쪽: F/A vs d (log-log)
ax1 = axes[0]
ax1.loglog(d_vals * 1e9, P_vals, 'b-', linewidth=2, label='$|F/A| = \\pi^2\\hbar c / 240d^4$')
# 기울기 확인: log(P) = -4 log(d) + const
d_fit = np.array([d_vals[20], d_vals[180]])
P_fit = np.abs(casimir_pressure(d_fit))
slope = np.log10(P_fit[1]/P_fit[0]) / np.log10(d_fit[1]/d_fit[0])
ax1.loglog(d_vals * 1e9, P_vals[100] * (d_vals/d_vals[100])**(-4), 'r--', 
           label=f'기울기 = {slope:.2f} (이론: -4.00)')
ax1.set_xlabel('판 간격 d [nm]')
ax1.set_ylabel('카시미르 압력 |F/A| [Pa]')
ax1.set_title('카시미르 힘 스케일링\n$F/A \\propto d^{-4}$')
ax1.legend()
ax1.grid(True, alpha=0.3)

# 오른쪽: 대표 거리에서 카시미르 압력 값
ax2 = axes[1]
d_specific = np.array([10, 50, 100, 200, 500, 1000]) * 1e-9  # nm → m
P_specific = np.abs(casimir_pressure(d_specific))
labels = [f'{int(d*1e9)} nm' for d in d_specific]
bars = ax2.bar(range(len(d_specific)), np.log10(P_specific), color='steelblue', alpha=0.7)
ax2.set_xticks(range(len(d_specific)))
ax2.set_xticklabels(labels, rotation=45)
ax2.set_ylabel('log₁₀(|F/A|) [Pa]')
ax2.set_title('거리별 카시미르 압력\n(Lamoreaux 1997: d ≈ 600 nm → 측정)')
for i, (bar, P) in enumerate(zip(bars, P_specific)):
    ax2.text(bar.get_x() + bar.get_width()/2, bar.get_height() + 0.1,
             f'{P:.2e}', ha='center', va='bottom', fontsize=7, rotation=45)
plt.tight_layout()
plt.savefig('casimir_force_scaling.png', dpi=100, bbox_inches='tight')
plt.show()

# 대기압과 비교
atm = 1.013e5  # Pa
d_atm_equiv = (pi**2 * hbar * c / (240 * atm))**0.25
print(f"대기압 = {atm:.3e} Pa")
print(f"카시미르 압력이 대기압과 같아지는 거리: d ≈ {d_atm_equiv*1e9:.1f} nm")
print(f"\n실험값 (Lamoreaux 1997, d ≈ 600 nm):")
P_lamoreaux = np.abs(casimir_pressure(600e-9))
print(f"  이론 카시미르 압력: {P_lamoreaux:.4f} Pa")
print(f"  (측정 불확도 5% 이내에서 일치 보고)")

# 지수 법칙 검증: d 두 배 → 압력 1/16 배
d1, d2 = 100e-9, 200e-9
ratio = np.abs(casimir_pressure(d1) / casimir_pressure(d2))
print(f"\n스케일링 검증: d 두 배 시 압력비")
print(f"  |P(100nm)/P(200nm)| = {ratio:.2f}  (이론: 2⁴ = {2**4})")
print(f"  ✓ F/A ∝ 1/d⁴ 확인")
```

---

## 📝 연습문제

**문제 1 (기초):** 1차원 도체 경계 조건에서 허용 모드 $k_n = n\pi/d$를 유도하고, 제타 함수 규격화 $\zeta(-1) = -1/12$를 이용해 단위 길이당 카시미르 에너지

$$\frac{E}{L} = -\frac{\pi \hbar c}{24\, d}$$

를 보여라.

<details><summary>풀이</summary>

**경계 조건에서 모드 유도:**

$x = 0$과 $x = d$에 완전 도체 벽이 있을 때, 전기장은 경계에서 $0$이어야 한다:

$$E(0, t) = E(d, t) = 0$$

정상파 해 $E(x,t) = E_0 \sin(k_n x) e^{-i\omega t}$를 요구하면, $\sin(k_n \cdot 0) = 0$은 자동으로 만족되고, $\sin(k_n d) = 0$에서

$$k_n d = n\pi \implies k_n = \frac{n\pi}{d}, \quad n = 1, 2, 3, \ldots$$

$n = 0$은 자명해(trivial solution, $E = 0$)를 주므로 제외한다. $\square$

**영점 에너지 합:**

각 모드의 각주파수는 $\omega_n = c k_n = c n\pi/d$이므로, 단위 길이당 진공 에너지는

$$\frac{E}{L} = \frac{1}{2}\sum_{n=1}^{\infty} \hbar \omega_n = \frac{\hbar c \pi}{2d} \sum_{n=1}^{\infty} n$$

**제타 함수 규격화:**

$\sum_{n=1}^\infty n$을 직접 다루기 위해 지수 감쇠 인자 $e^{-\epsilon n}$($\epsilon > 0$)을 삽입하고 나중에 $\epsilon \to 0$ 극한을 취한다:

$$\sum_{n=1}^{\infty} n e^{-\epsilon n} = -\frac{d}{d\epsilon} \sum_{n=1}^{\infty} e^{-\epsilon n} = -\frac{d}{d\epsilon} \frac{e^{-\epsilon}}{1 - e^{-\epsilon}} = \frac{e^{-\epsilon}}{(1-e^{-\epsilon})^2}$$

$\epsilon \to 0$으로 전개하면 ($u = e^{-\epsilon} \approx 1 - \epsilon + \epsilon^2/2 - \ldots$):

$$\frac{e^{-\epsilon}}{(1-e^{-\epsilon})^2} = \frac{1 - \epsilon + O(\epsilon^2)}{\epsilon^2(1 - \epsilon/2 + O(\epsilon^2))^2} \approx \frac{1}{\epsilon^2} - \frac{1}{12} + O(\epsilon^2)$$

발산항 $1/\epsilon^2$은 $d$에 무관한 상수로, 힘 계산 시 미분하면 사라진다. **물리적으로 의미 있는 $d$-의존 부분**은

$$\sum_{n=1}^{\infty} n \xrightarrow{\text{규격화}} -\frac{1}{12} = \zeta(-1)$$

따라서

$$\frac{E_\text{Casimir}}{L} = \frac{\hbar c \pi}{2d} \times \left(-\frac{1}{12}\right) = -\frac{\pi \hbar c}{24\, d} \quad \square$$

</details>

---

**문제 2 (심화):** 실온($T = 300\,\text{K}$)에서 열 보정항 $E_\text{thermal} \propto k_BT/d^2$이 카시미르 에너지 $E_\text{Casimir} \propto \hbar c/d^3$에 비해 중요해지는 임계 거리

$$d^* = \frac{\hbar c}{k_BT}$$

를 유도하고, 상온에서 이 거리를 계산하라. 또한 $d > d^*$에서 힘의 스케일링이 어떻게 바뀌는지 논하라.

<details><summary>풀이</summary>

**온도 보정의 물리적 기원:**

유한 온도 $T$에서는 진공 요동(양자 요동)에 더해 열 요동(고전적 요동)이 존재한다. 마츠바라(Matsubara) 형식에서 보손 장의 온도 Green 함수는 이산 진동수 $\xi_n = 2\pi n k_BT/\hbar$(마츠바라 주파수)로 전개된다.

- $n = 0$ 모드 (정적 마츠바라 모드): **고전 열 요동** 기여
- $n \geq 1$ 모드 (동적 마츠바라 모드): **양자 요동** 기여

두 판 사이 단위 면적당 에너지의 고온 전개:

$$\frac{E}{A} = -\frac{\pi^2 \hbar c}{720 d^3} - \frac{k_BT \zeta(3)}{8\pi d^2} + O(e^{-2\pi k_BT d/\hbar c})$$

여기서 첫째 항이 $T=0$ 카시미르 에너지, 둘째 항이 선두 열 보정이다.

**임계 거리 유도:**

두 항의 크기가 같아지는 거리에서:

$$\frac{\pi^2 \hbar c}{720 d^3} \sim \frac{k_BT \zeta(3)}{8\pi d^2}$$

$$d \sim \frac{\pi^3 \hbar c}{90 \zeta(3) k_BT} \sim \frac{\hbar c}{k_BT}$$

(수치 계수를 무시하면)

$$\boxed{d^* = \frac{\hbar c}{k_BT}} \quad \square$$

**상온 계산:**

$$d^* = \frac{1.055\times10^{-34}\,\text{J·s} \times 3.0\times10^8\,\text{m/s}}{1.381\times10^{-23}\,\text{J/K} \times 300\,\text{K}}$$

$$= \frac{3.165\times10^{-26}}{4.143\times10^{-21}} \approx 7.64\,\mu\text{m}$$

즉 **약 $7.6\,\mu\text{m}$** 이상의 거리에서는 열 보정이 지배적이다.

**$d > d^*$에서의 스케일링 변화:**

열이 지배하는 영역($d \gg d^*$)에서 단위 면적당 에너지는 $E/A \propto -k_BT/d^2$이므로 힘은

$$\frac{F}{A} = -\frac{\partial}{\partial d}\left(-\frac{k_BT}{d^2}\right) \propto -\frac{k_BT}{d^3}$$

스케일링이 $d^{-4}$(양자 체계)에서 $d^{-3}$(고전 열 체계)으로 바뀐다. 이는 Lifshitz 이론으로 상세히 기술된다.

</details>

---

**문제 3 (논문 비평):** Lamoreaux(1997)의 실험 설계에서 주요 오차 요인과 보정 방법을 분석하고, 후속 실험(Mohideen & Roy 1998)이 어떻게 개선했는지 논하라.

<details><summary>풀이</summary>

**Lamoreaux (1997) 실험의 주요 오차 요인:**

**(1) 정전기 패치 전압(Electrostatic patch potentials):**  
금속 표면에는 결정 방향, 불순물, 산화층 등에 의해 수 $\mu\text{V}$에서 수십 $\text{mV}$ 수준의 무작위 정전기 전위 분포가 존재한다. 이 패치 전위는 추가적인 정전기 인력/반발력을 만든다:

$$F_\text{patch} \propto \frac{\varepsilon_0 A V_\text{patch}^2}{d^2}$$

거리 의존성이 $d^{-2}$로 카시미르 $d^{-4}$와 다르지만, 절대 크기 보정이 어렵다. Lamoreaux는 접촉 전위차(contact potential)를 외부 전압으로 상쇄시키는 보정을 수행했다.

**(2) 표면 거칠기(Surface roughness):**  
나노미터 수준의 표면 거칠기는 실효 거리를 변화시키고, 거칠기 보정 인자 $\eta_\text{rough} > 1$을 도입하게 만든다. Lamoreaux의 판은 RMS 거칠기 $\sigma \sim 10\text{--}20\,\text{nm}$ 수준이었다.

**(3) 기하학 불완전성:**  
평판 vs. 구면 기하학(PFA 근사 사용)에서의 기하 보정. PFA는

$$F_\text{sphere-plate} \approx 2\pi R \cdot \frac{E_\text{Casimir}(d)}{A}$$

로 주어지며, $R = 11.3\,\text{cm}$ 구를 사용했다.

**(4) 비틀림 진자의 기계적 노이즈:**  
열적 갈색 운동(thermal Brownian motion)에 의한 진자 위치 요동이 힘 측정의 하한선을 설정한다.

**Lamoreaux의 결론:** 이론과 15% 오차 내 일치를 보고했으나, 이후 분석에서 계통 오차의 부분적 과소평가 가능성이 지적되었다.

---

**Mohideen & Roy (1998)의 개선:**

**(1) AFM 사용:**  
원자력 현미경의 캔틸레버(cantilever)를 이용하여, 스프링 상수 $k \sim 0.1\,\text{N/m}$의 매우 부드러운 힘 센서로 작은 거리($d = 100$–$900\,\text{nm}$)에서 측정. 감도가 크게 향상.

**(2) 더 작은 표면적:**  
폴리스티렌 구(반지름 $R \approx 100\,\mu\text{m}$)를 사용, 패치 전압의 총 기여를 줄임.

**(3) 진공 중 측정:**  
잔류 가스에 의한 반데르발스 기여 제거.

**(4) 결과:**  
이론값과 1% 이내 일치, $d^{-4}$ 스케일링 법칙을 더 작은 거리에서 검증.

---

**공통 한계와 후속 연구 방향:**

두 실험 모두 실제 금속의 광학 특성(Drude 모델 vs. 플라즈마 모델)을 어떻게 적용하느냐에 따른 이론 예측의 모호성을 해결하지 못했다. 이 **Drude-plasma 논쟁**은 이후 많은 실험의 주제가 되었으며, 현재도 활발히 연구 중이다.

</details>

---

<div align="center">

[◀ 이전: 양자 요동](./01-quantum-fluctuations.md) · [📚 README](../README.md) · [다음: 양자 정보 맛보기 ▶](./03-quantum-information-taste.md)

</div>
