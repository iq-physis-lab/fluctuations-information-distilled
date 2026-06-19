# 양자 요동: 절대영도에서도 떤다

> **Physis Layer 2 — Fluctuations & Information Distilled**  
> 챕터 6 · 문서 01 · 난이도: ★★★☆☆

---

## 🎯 핵심 질문

**왜 절대영도($T = 0$)에서도 입자는 정지하지 않는가?**

고전 통계역학에서는 온도가 내려갈수록 계의 요동이 줄어들고, $T \to 0$ 에서 모든 운동이 멈춘다고 예측한다. 에너지 등분배 정리에 따르면 각 자유도의 평균 운동에너지는 $\frac{1}{2}k_BT$ 이므로, $T = 0$ 에서는 $\langle p^2 \rangle / 2m = 0$, 즉 완전한 정지 상태가 된다. 그러나 양자역학은 이 예측을 정면으로 부정한다.

**양자 요동(quantum fluctuations)**은 온도와 무관하게 존재하는 요동으로, 불확정성 원리 $\Delta x \cdot \Delta p \geq \hbar/2$ 의 직접적 귀결이다. 위치와 운동량을 동시에 정확히 알 수 없으므로, 입자는 절대영도에서도 반드시 흔들린다. 이 문서는 그 이유를 제1원리부터 엄밀하게 추적한다.

---

## 🌍 어디서 나타나나

양자 요동은 물리학 전 영역에 편재한다.

**원자·분자 물리**: 헬륨($^4\text{He}$)은 대기압 아래에서 절대영도까지 냉각해도 액화 상태를 유지하며 고화되지 않는다. 영점 운동에너지 $E_0 = \frac{1}{2}\hbar\omega$ 가 격자 결합 에너지보다 크기 때문이다. 이는 순수한 양자 요동의 거시적 발현이다.

**응집물질 물리**: 초전도체의 쿠퍼쌍 응축, 보즈-아인슈타인 응축(BEC), 양자 스핀 액체 모두 영점 요동이 결정적 역할을 한다. 특히 강유전체-상자성체 경계의 양자 임계점(quantum critical point) 근방에서는 $T = 0$ 에서도 요동이 발산한다.

**양자 광학**: 진공 전자기장도 영점 요동을 지닌다. 각 모드 $(\mathbf{k}, \lambda)$ 의 진공 에너지는 $\frac{1}{2}\hbar\omega_k$ 이며, 이 진공 요동이 카시미르 효과(→ 02), 자발 방출(spontaneous emission)(→ L3 QFT), 램 이동(Lamb shift)을 낳는다.

**우주론**: 인플레이션 이론에서 우주 대규모 구조의 씨앗인 원시 밀도 요동은 인플라톤 장의 양자 요동에서 비롯된다. 진공 에너지의 총합은 우주론적 상수 문제(→ L3, L5)로 이어진다.

**중력파 탐지기**: LIGO는 표준 양자 한계(standard quantum limit, SQL)에 도달했다. 위치 측정의 산탄 잡음(shot noise)과 반작용 잡음(back-action noise)은 모두 양자 요동에서 비롯되며, 이 두 잡음의 곱은 불확정성 원리로 하한이 묶인다.

---

## 🔍 직관의 함정

**함정 1: "절대영도에서 가만히 있으면 안 되나?"**

고전적으로는 $x = 0$, $p = 0$ 인 상태가 허용된다. 그러나 양자역학에서 위치와 운동량이 동시에 확정된 상태는 불확정성 원리를 위반한다. $\Delta x = 0$ 이면 $\Delta p = \infty$ 이어야 하므로, "완전한 정지"는 무한대의 운동량 불확정성을 요구한다. 이는 무한한 에너지를 의미하므로 물리적으로 불가능하다.

**함정 2: "양자 요동은 측정 교란 때문이다"**

흔히 요동을 "측정 행위가 계를 교란시켜 발생한다"고 오해한다. 그러나 영점 요동은 관측 여부와 무관하다. 조화 진동자의 기저 상태 $|0\rangle$ 는 측정 전에도 $\langle \hat{x}^2 \rangle = \hbar/(2m\omega) \neq 0$ 을 만족한다. 이것은 계의 내재적 성질이지, 관측의 부산물이 아니다.

**함정 3: "요동이 크면 에너지도 크다"**

요동의 크기 $\langle x^2 \rangle$ 는 에너지가 아니라 파동함수의 공간적 퍼짐이다. 영점 에너지 $\frac{1}{2}\hbar\omega$ 는 요동의 크기와 관련되지만, 고온 계도 에너지가 높으면서 요동이 특정 방식으로 클 수 있다. 고전-양자 전환의 기준은 $\hbar\omega$ 와 $k_BT$ 의 비교다: $k_BT \ll \hbar\omega$ 이면 양자 체제, $k_BT \gg \hbar\omega$ 이면 고전 체제.

**함정 4: "진공은 텅 비어 있다"**

전자기 진공은 텅 비어 있지 않다. 각 모드의 진공 기대값 $\langle 0 | \hat{E}^2 | 0 \rangle \neq 0$ 은 전기장 요동이 항상 존재함을 뜻한다. 이 진공 요동은 카시미르 힘으로 직접 측정된다(→ 02).

---

## ⚙️ 제1원리 유도

### 1.1 양자 조화 진동자 해밀토니안

질량 $m$, 각진동수 $\omega$ 인 1차원 조화 진동자의 해밀토니안은

$$\hat{H} = \frac{\hat{p}^2}{2m} + \frac{m\omega^2 \hat{x}^2}{2}$$

여기서 $[\hat{x}, \hat{p}] = i\hbar$ 이다.

### 1.2 사다리 연산자

생성·소멸 연산자(ladder operators)를 정의한다:

$$\hat{a} = \sqrt{\frac{m\omega}{2\hbar}}\left(\hat{x} + \frac{i\hat{p}}{m\omega}\right), \qquad \hat{a}^\dagger = \sqrt{\frac{m\omega}{2\hbar}}\left(\hat{x} - \frac{i\hat{p}}{m\omega}\right)$$

교환 관계를 계산하면:

$$[\hat{a}, \hat{a}^\dagger] = \frac{m\omega}{2\hbar}\left[\hat{x} + \frac{i\hat{p}}{m\omega},\, \hat{x} - \frac{i\hat{p}}{m\omega}\right] = \frac{m\omega}{2\hbar}\cdot\frac{2[\hat{p},\hat{x}]}{im\omega} \cdot (-1) = \frac{1}{\hbar}\cdot (-i\hbar)\cdot(-1) = 1$$

즉, $[\hat{a}, \hat{a}^\dagger] = 1$. $\square$

### 1.3 에너지 고유값 유도

$\hat{a}$, $\hat{a}^\dagger$ 로 $\hat{x}$, $\hat{p}$ 를 역표현하면:

$$\hat{x} = \sqrt{\frac{\hbar}{2m\omega}}(\hat{a} + \hat{a}^\dagger), \qquad \hat{p} = i\sqrt{\frac{m\omega\hbar}{2}}(\hat{a}^\dagger - \hat{a})$$

해밀토니안을 사다리 연산자로 쓰면:

$$\hat{H} = \frac{\hat{p}^2}{2m} + \frac{m\omega^2\hat{x}^2}{2} = \hbar\omega\left(\hat{a}^\dagger\hat{a} + \frac{1}{2}\right) = \hbar\omega\left(\hat{N} + \frac{1}{2}\right)$$

여기서 수 연산자(number operator) $\hat{N} = \hat{a}^\dagger\hat{a}$ 를 도입했다. $\hat{N}$ 의 고유값이 $n = 0, 1, 2, \ldots$ 임을 보인다.

$\hat{N}|n\rangle = n|n\rangle$ 으로 정의하면, $\hat{a}|n\rangle = \sqrt{n}|n-1\rangle$, $\hat{a}^\dagger|n\rangle = \sqrt{n+1}|n+1\rangle$ 이 성립한다. 특히 $n \geq 0$ 이어야 하는 이유는 $\langle n|\hat{N}|n\rangle = \|\hat{a}|n\rangle\|^2 \geq 0$ 이기 때문이다. 따라서 에너지 고유값은:

$$\boxed{E_n = \left(n + \frac{1}{2}\right)\hbar\omega, \qquad n = 0, 1, 2, \ldots}$$

$\square$

### 1.4 영점 에너지와 위치 분산

기저 상태 $|0\rangle$ 의 에너지는:

$$E_0 = \frac{1}{2}\hbar\omega$$

이것이 **영점 에너지(zero-point energy)**다. $T = 0$ 에서도 계는 이 에너지를 보유한다.

위치 분산을 계산한다. $\hat{x} = \sqrt{\hbar/(2m\omega)}(\hat{a} + \hat{a}^\dagger)$ 이므로:

$$\langle 0|\hat{x}^2|0\rangle = \frac{\hbar}{2m\omega}\langle 0|(\hat{a} + \hat{a}^\dagger)^2|0\rangle = \frac{\hbar}{2m\omega}\langle 0|\hat{a}\hat{a}^\dagger + \hat{a}^\dagger\hat{a} + \hat{a}^2 + (\hat{a}^\dagger)^2|0\rangle$$

$\hat{a}|0\rangle = 0$, $\langle 0|\hat{a}^\dagger = 0$ 이므로 $\hat{a}^2|0\rangle = 0$, $\langle 0|(\hat{a}^\dagger)^2 = 0$ 이고, $[\hat{a},\hat{a}^\dagger] = 1$ 을 이용하면:

$$\langle 0|\hat{x}^2|0\rangle = \frac{\hbar}{2m\omega}\langle 0|\hat{a}\hat{a}^\dagger|0\rangle = \frac{\hbar}{2m\omega}\langle 0|(1 + \hat{a}^\dagger\hat{a})|0\rangle = \frac{\hbar}{2m\omega}$$

$$\boxed{\langle \hat{x}^2 \rangle_0 = \frac{\hbar}{2m\omega}}$$

마찬가지로 $\langle \hat{x} \rangle_0 = 0$ 이므로 $\Delta x = \sqrt{\hbar/(2m\omega)}$. 같은 방법으로 $\Delta p = \sqrt{m\omega\hbar/2}$. 따라서:

$$\Delta x \cdot \Delta p = \sqrt{\frac{\hbar}{2m\omega}} \cdot \sqrt{\frac{m\omega\hbar}{2}} = \frac{\hbar}{2}$$

기저 상태는 불확정성 원리의 **하한을 정확히 달성**한다. $\square$

일반 $n$번째 에너지 준위에서는:

$$\langle n|\hat{x}^2|n\rangle = \frac{\hbar}{2m\omega}(2n+1), \qquad \Delta x \cdot \Delta p = \left(n + \frac{1}{2}\right)\hbar$$

### 1.5 열적 평균: 보즈-아인슈타인 분포

온도 $T$ 의 정준 앙상블에서 평균 점유수는 보즈-아인슈타인 분포를 따른다:

$$\langle \hat{N} \rangle_T = n_B(\omega) = \frac{1}{e^{\hbar\omega/k_BT} - 1}$$

따라서 열적 위치 분산은:

$$\langle \hat{x}^2 \rangle_T = \frac{\hbar}{2m\omega}\coth\!\left(\frac{\hbar\omega}{2k_BT}\right)$$

**두 극한**을 확인한다:

- $T \to 0$: $\coth(\hbar\omega/2k_BT) \to 1$, 따라서 $\langle \hat{x}^2 \rangle_T \to \hbar/(2m\omega)$ — 영점 요동이 남는다.
- $k_BT \gg \hbar\omega$: $\coth(x) \approx 1/x$, 따라서 $\langle \hat{x}^2 \rangle_T \to k_BT/(m\omega^2)$ — 고전 등분배 정리 회복.

### 1.6 양자 요동-소산 정리 (Quantum FDT)

고전 요동-소산 정리(fluctuation-dissipation theorem, FDT)의 양자 확장을 유도한다. 위치의 파워 스펙트럼 밀도(power spectral density, PSD)를 정의한다:

$$S_{xx}(\omega) = \int_{-\infty}^{\infty} \langle \hat{x}(t)\hat{x}(0)\rangle e^{i\omega t}\, dt$$

선형 응답 이론에서 지연 응답 함수(retarded response function) $\chi(\omega)$ 는:

$$\chi(\omega) = \frac{1}{m(\omega_0^2 - \omega^2 - i\gamma\omega)}$$

양자 FDT(Kubo 공식에서 유도):

$$\boxed{S_{xx}(\omega) = \frac{\hbar}{\pi}\,\mathrm{Im}\,\chi(\omega)\left[1 + 2n_B(\omega)\right] = \frac{\hbar}{\pi}\,\mathrm{Im}\,\chi(\omega)\coth\!\left(\frac{\hbar\omega}{2k_BT}\right)}$$

**고온 극한**: $k_BT \gg \hbar\omega$ 에서 $\coth(\hbar\omega/2k_BT) \approx 2k_BT/(\hbar\omega)$ 이므로:

$$S_{xx}(\omega) \xrightarrow{k_BT \gg \hbar\omega} \frac{2k_BT}{\pi\omega}\,\mathrm{Im}\,\chi(\omega)$$

이는 고전 FDT $S_{xx}^{\text{cl}}(\omega) = (2k_BT/\omega)\cdot (-\mathrm{Im}\,\chi(\omega)/\pi)$ 와 일치한다. $\square$

**$T = 0$ 극한**: $n_B(\omega) \to 0$ 이므로:

$$S_{xx}(\omega)\big|_{T=0} = \frac{\hbar}{\pi}\,\mathrm{Im}\,\chi(\omega)$$

이것이 순수한 양자 요동의 스펙트럼이다. 고전 FDT 는 이 항을 완전히 놓친다. $\square$

---

## 🧪 실험·관측 증거

**카시미르 효과 (1948, 1997 실험 검증)**: 두 도체 평판 사이의 진공 에너지 밀도는 바깥보다 낮다. 진공 요동의 파장 중 두 판 사이에 들어맞는 것만 허용되기 때문이다. Lamoreaux (1997)는 $1\,\mu\text{m}$ 간격에서 카시미르 힘을 5% 정밀도로 측정했다(→ 02).

**헬륨의 초유동성**: $^4\text{He}$ 는 대기압에서 $T \to 0$ 까지 액체로 남는다. He-4 원자의 질량이 작아 영점 운동에너지 $\frac{1}{2}\hbar\omega \approx 80\,\text{K}$ 가 격자화 에너지보다 크기 때문이다. 반면 $^3\text{He}$ 도 같은 이유로 초유동 전이를 보인다.

**램 이동 (Lamb Shift, 1947)**: 수소 원자 $2S_{1/2}$와 $2P_{1/2}$ 준위는 디랙 방정식으로는 겹쳐 있어야 한다. 그러나 전자와 전자기 진공 요동의 상호작용(자기 에너지 보정)이 약 $1058\,\text{MHz}$ 의 분리를 만든다. 이 램 이동은 양자전기역학(QED)의 가장 정밀한 검증 중 하나다(→ L3 QFT).

**LIGO의 표준 양자 한계**: 2015년 이후 LIGO는 팔 길이 $4\,\text{km}$ 의 간섭계로 $10^{-19}\,\text{m}$ 수준의 변위를 측정한다. 광자 수 요동(산탄 잡음)과 복사압 요동(반작용 잡음)의 곱은 하이젠베르크 불확정성 원리로 하한이 묶인다. 스퀴징(squeezing) 기술로 한 잡음 성분을 줄이면 다른 성분이 늘어나는, 요동 교환의 실험적 증거다.

**Josephson 접합의 영점 요동**: 초전도 큐비트(transmon)에서 약한 무선주파수 마이크로파 장과의 결합이 가능한 것은 Josephson 접합의 양자 요동이 회로 QED 를 가능하게 하기 때문이다.

---

## 🔬 경계

**1. 강비선형 계**: 본 문서의 유도는 이차(harmonic) 포텐셜 가정에 기반한다. 쌍중 우물 포텐셜(double-well), 다항식 비선형 항이 있을 때는 WKB 근사 또는 경로 적분 방법이 필요하며, 단순한 $\langle \hat{x}^2 \rangle = \hbar/(2m\omega)$ 공식이 성립하지 않는다.

**2. 강결합 다체 계**: 전자-전자 상관이 지배적인 모트 절연체, 카고메 격자 양자 스핀 액체 등에서는 단입자 기술이 붕괴한다. 양자 몬테카를로나 DMRG(밀도행렬 재규격화군)가 필요하다.

**3. 양자 측정 한계**: 계속적인 측정(continuous measurement)은 계에 역반작용(back-action)을 가하여 요동을 교란한다. 이 측정-유도 요동은 본래의 영점 요동과 구분해야 하며, 약한 측정(weak measurement) 이론(→ L3 quantum-information)이 이를 다룬다.

**4. 상대론적 체제**: $\hbar\omega \gtrsim mc^2$ 에서는 비상대론적 조화 진동자 모델이 깨지고 양자장 이론(QFT)으로 이행해야 한다. 쌍생성·쌍소멸이 가능해지므로 입자수 보존이 깨진다(→ L3 QFT).

**5. 중력과의 결합**: 양자 요동과 중력의 결합에서 일관된 이론이 아직 없다. 우주론적 상수 $\Lambda$ 의 관측값과 진공 에너지 기대값 사이의 $10^{120}$ 불일치는 현대 물리학 최대 미해결 문제 중 하나다(→ L5).

---

## 🧬 횡단 원리

**불확정성 원리 ↔ 요동**: $\Delta x \cdot \Delta p \geq \hbar/2$ 는 단순히 측정 정밀도의 한계가 아니라, 위치와 운동량 고유 상태가 공존할 수 없다는 계의 본질적 속성이다. 이 비가환성이 곧 요동의 원천이다. (→ L3 quantum-information)

**엔트로피와 정보**: 영점 요동 상태 $|0\rangle$ 는 순수 상태(pure state)이므로 폰 노이만 엔트로피 $S = -\text{Tr}(\rho \ln \rho) = 0$ 이다. 그러나 환경과 결합(개방 계)하면 얽힘에 의해 엔트로피가 생겨난다. 요동과 정보 손실의 관계는 린드블라드 방정식(→ L3 quantum-information)으로 기술된다.

**대칭성 깨짐과 요동**: 골드스톤 정리에 따르면 연속 대칭성 자발 깨짐은 질량 없는 골드스톤 보손을 낳고, 이 보손의 영점 요동이 질서 매개변수를 교란한다. 2차원 이하에서는 이 요동이 장거리 질서를 파괴한다(Mermin-Wagner 정리).

**정보와 열역학**: 양자 FDT 는 $S_{xx}(\omega)$ 와 응답함수 $\mathrm{Im}\,\chi(\omega)$ 를 연결한다. 이는 요동(물리적 정보)과 소산(에너지 흐름) 사이의 깊은 대응이다. 란다우어 원리(→ ch5)의 양자 버전에서는 지우기 작업이 영점 에너지와 어떻게 연결되는지가 활발히 연구된다.

---

## 🪜 창발

**카시미르 효과 (거시적 진공 요동)**: 두 도체 판 사이의 진공 요동은 거시적 힘으로 창발한다. 판 간격 $d$ 에서 단위 면적당 힘은 $F/A = -\pi^2\hbar c/(240 d^4)$. 이것은 미시적 진공 요동이 거시적 역학으로 창발하는 전형적 사례다(→ 02).

**자발 방출 (QED 창발)**: 원자가 들뜬 상태에서 자발적으로 광자를 방출하는 이유는 진공 전자기 요동이 원자를 교란하기 때문이다. 아인슈타인 $A$ 계수는 양자 FDT 와 연결된다(→ L3 QFT).

**우주 구조 형성**: 인플레이션 기간 스칼라장의 양자 요동이 팽창에 의해 증폭되어 고전적 밀도 요동이 된다. 이 창발 과정은 양자-고전 전이(quantum-to-classical transition)의 우주론적 실현이다(→ L5).

**고체의 데바이 온도**: 결정 격자의 영점 요동은 저온 비열 $C_V \propto T^3$ 의 데바이 법칙을 수정한다. 영점 에너지가 $T = 0$ 에서도 결정 구조와 포논 스펙트럼에 영향을 미친다.

---

## 📐 예측·반증

**예측 1**: 원자 질량이 작은 물질일수록 영점 운동이 크므로, 수소·헬륨 결정의 격자 상수는 양자 요동 보정 없이 계산한 값보다 크다. 중수소($D_2$) 결정의 격자 상수가 경수소($H_2$)보다 작은 것으로 검증 가능하다.

**예측 2**: 양자 FDT 로부터, 극저온 전기 회로의 잡음 스펙트럼은 $S_V(\omega) = (2\hbar\omega R/\pi)\coth(\hbar\omega/2k_BT)$ 형태여야 한다. $k_BT \ll \hbar\omega$ 에서 잡음은 온도와 무관하고 $S_V \approx 2\hbar\omega R/\pi$ 에 수렴한다. 이것은 마이크로파 진동수에서 초전도 회로 실험으로 측정 가능하다.

**반증 조건**: 만약 어떤 계에서 $T \to 0$ 극한에 $\langle \hat{x}^2 \rangle \to 0$ 가 관측된다면 — 즉 절대영도에서 위치가 완전히 확정된다면 — 이는 표준 양자역학을 반증한다. 현재까지 그런 사례는 없다.

**스퀴즈드 상태 (Squeezed States)**: 한 방향 요동을 $\Delta x < \sqrt{\hbar/(2m\omega)}$ 로 줄이면, 불확정성 원리에 의해 다른 방향 $\Delta p > \sqrt{m\omega\hbar/2}$ 이 커진다. 광학 스퀴징은 LIGO 에서 이미 구현되었으며, 이것은 영점 요동의 비등방적 재분배가 가능함을 예측한다.

---

## 🤔 다음 질문

1. **두 도체판 사이의 진공 요동은 측정 가능한 힘을 낳는가?** → 02 (카시미르 효과)에서 정규화 방법과 함께 정밀 계산을 다룬다.

2. **양자 요동과 고전 열 요동은 어떻게 구분하는가?** 스펙트럼 분석과 온도 의존성을 통해 $\hbar\omega \sim k_BT$ 교차 온도 근방에서 두 기여를 분리할 수 있다.

3. **인플레이션 중 양자 요동은 어떻게 고전 요동이 되는가?** 결어긋남(decoherence)과 환경과의 얽힘이 순수 상태를 혼합 상태로 만들며, 이 과정에서 양자 위상 정보가 사라진다(→ L3 quantum-information, L5).

4. **양자 컴퓨터에서 영점 요동은 오류 원천인가?** 초전도 큐비트의 $T_1$, $T_2$ 이완은 영점 요동 및 열 요동 모두와 결합하며, 회로 QED 의 양자 FDT 분석이 오류율 예측에 쓰인다.

5. **강결합 계에서 영점 요동은 어떻게 달라지는가?** Hubbard 모형의 강결합 극한에서 영점 요동은 스핀 교환 상호작용을 통해 다체 요동으로 재포장된다.

---

🧩 **Principle** — 양자 요동은 불확정성 원리의 필연적 귀결이다: $\Delta x \cdot \Delta p \geq \hbar/2$ 가 $T=0$ 에서도 $\langle x^2 \rangle = \hbar/(2m\omega)$ 를 강제한다.
🔬 **Boundary** — 고조파 근사가 깨지는 강비선형 계, 다체 상호작용이 지배적인 강결합 영역, 측정이 계를 교란하는 양자 측정 한계에서 기술이 달라진다.
🪜 **Emergence** — 영점 요동은 카시미르 효과로 진공 에너지를 측정 가능하게 하고(→ 02), 양자 FDT 는 양자 전기역학의 자발 방출로 이어지며(→ L3 QFT), 진공 요동의 합산이 우주론적 상수 문제를 낳는다(→ L3, L5).

---

### 실험 1 — 양자 조화 진동자 영점 에너지와 위치 분산

```python
import numpy as np
import matplotlib.pyplot as plt

# 무차원 단위: ℏ = m = ω = 1
# 양자 조화 진동자: E_n = (n + 1/2)ℏω
hbar = 1.0
m = 1.0
omega = 1.0

# 에너지 준위
n_levels = 6
E_n = np.array([(n + 0.5) * hbar * omega for n in range(n_levels)])
print("에너지 준위 E_n = (n + 1/2)ℏω:")
for n, E in enumerate(E_n):
    print(f"  n={n}: E_{n} = {E:.2f} (영점 에너지 = {E_n[0]:.2f})")

# 위치 분산 ⟨x²⟩_n = (2n+1)ℏ/(2mω)
var_x = np.array([(2*n + 1) * hbar / (2 * m * omega) for n in range(n_levels)])
print("\n위치 분산 ⟨x²⟩_n = (2n+1)ℏ/(2mω):")
for n, vx in enumerate(var_x):
    print(f"  n={n}: ⟨x²⟩ = {vx:.4f}  Δx = {np.sqrt(vx):.4f}")

# 불확정성 원리 ΔxΔp ≥ ℏ/2 검증
# ⟨p²⟩_n = (2n+1)mωℏ/2
var_p = np.array([(2*n + 1) * m * omega * hbar / 2 for n in range(n_levels)])
uncertainty = np.sqrt(var_x * var_p)
print("\n불확정성 원리 Δx·Δp ≥ ℏ/2 검증:")
for n in range(n_levels):
    print(f"  n={n}: Δx·Δp = {uncertainty[n]:.4f} ≥ ℏ/2 = {hbar/2:.4f}  (등호 달성: {np.isclose(uncertainty[n], (n+0.5)*hbar/2)})")

# 시각화: 에너지 준위와 파동함수
fig, axes = plt.subplots(1, 2, figsize=(12, 5))

# 왼쪽: 에너지 준위 다이어그램
ax1 = axes[0]
x_range = np.linspace(-4, 4, 300)
V = 0.5 * m * omega**2 * x_range**2
ax1.plot(x_range, V, 'b-', linewidth=2, label='V(x) = ½mω²x²')
for n, E in enumerate(E_n):
    x_classical = np.sqrt(2*E/(m*omega**2))
    ax1.hlines(E, -x_classical, x_classical, colors='r', linewidths=1.5)
    ax1.text(x_classical + 0.1, E, f'n={n}, E={E:.1f}', fontsize=9)
ax1.set_xlabel('위치 x (무차원)')
ax1.set_ylabel('에너지 E')
ax1.set_title('양자 조화 진동자 에너지 준위\n(빨간선: 영점 에너지 ½ℏω)')
ax1.legend()
ax1.set_ylim(-0.5, 7)

# 오른쪽: 위치 분산 vs 온도 비교 (고전 vs 양자)
ax2 = axes[1]
kT_vals = np.linspace(0.01, 5, 100)
# 고전: ⟨x²⟩_classical = kT/(mω²)
var_x_classical = kT_vals / (m * omega**2)
# 양자 (보즈-아인슈타인 분포): ⟨x²⟩ = ℏ/(2mω) × coth(ℏω/2kT)
var_x_quantum = hbar / (2 * m * omega) / np.tanh(hbar * omega / (2 * kT_vals))
ax2.plot(kT_vals, var_x_classical, 'b--', label='고전: kT/mω²')
ax2.plot(kT_vals, var_x_quantum, 'r-', label='양자: (ℏ/2mω)coth(ℏω/2kT)')
ax2.axhline(y=hbar/(2*m*omega), color='green', linestyle=':', label=f'영점: ℏ/(2mω) = {hbar/(2*m*omega):.2f}')
ax2.set_xlabel('온도 kT')
ax2.set_ylabel('위치 분산 ⟨x²⟩')
ax2.set_title('고전 vs 양자 위치 분산\n(T→0 에서도 영점 요동 잔존)')
ax2.legend()
ax2.set_ylim(0, 3)
plt.tight_layout()
plt.savefig('quantum_fluctuations_zpe.png', dpi=100, bbox_inches='tight')
plt.show()
print("\n[그림] 저장: quantum_fluctuations_zpe.png")
print(f"T→0 한계: 고전 ⟨x²⟩ → 0, 양자 ⟨x²⟩ → {hbar/(2*m*omega):.4f} (영점 요동)")
```

---

## 📝 연습문제

**문제 1 (기초)**: 양자 조화 진동자의 영점 에너지 $\frac{1}{2}\hbar\omega$ 를 사다리 연산자로 유도하라.

<details>
<summary>풀이</summary>

해밀토니안을 사다리 연산자로 쓰면:

$$\hat{H} = \frac{\hat{p}^2}{2m} + \frac{m\omega^2\hat{x}^2}{2}$$

$\hat{x} = \sqrt{\hbar/(2m\omega)}(\hat{a} + \hat{a}^\dagger)$, $\hat{p} = i\sqrt{m\omega\hbar/2}(\hat{a}^\dagger - \hat{a})$ 를 대입하면:

$$\frac{\hat{p}^2}{2m} = -\frac{\hbar\omega}{4}(\hat{a}^\dagger - \hat{a})^2 = \frac{\hbar\omega}{4}(\hat{a}^2 + (\hat{a}^\dagger)^2 - \hat{a}\hat{a}^\dagger - \hat{a}^\dagger\hat{a})$$

단, $(\hat{a}^\dagger - \hat{a})^2 = (\hat{a}^\dagger)^2 - \hat{a}^\dagger\hat{a} - \hat{a}\hat{a}^\dagger + \hat{a}^2$ 이므로,

$$\frac{\hat{p}^2}{2m} = \frac{\hbar\omega}{4}[(\hat{a}\hat{a}^\dagger + \hat{a}^\dagger\hat{a}) - \hat{a}^2 - (\hat{a}^\dagger)^2]$$

같은 방법으로:

$$\frac{m\omega^2\hat{x}^2}{2} = \frac{\hbar\omega}{4}(\hat{a} + \hat{a}^\dagger)^2 = \frac{\hbar\omega}{4}[\hat{a}\hat{a}^\dagger + \hat{a}^\dagger\hat{a} + \hat{a}^2 + (\hat{a}^\dagger)^2]$$

두 항을 더하면 $\hat{a}^2$, $(\hat{a}^\dagger)^2$ 항이 소거되어:

$$\hat{H} = \frac{\hbar\omega}{2}(\hat{a}\hat{a}^\dagger + \hat{a}^\dagger\hat{a})$$

$[\hat{a}, \hat{a}^\dagger] = 1$, 즉 $\hat{a}\hat{a}^\dagger = \hat{a}^\dagger\hat{a} + 1 = \hat{N} + 1$ 을 이용하면:

$$\hat{H} = \frac{\hbar\omega}{2}(2\hat{N} + 1) = \hbar\omega\left(\hat{N} + \frac{1}{2}\right)$$

기저 상태 $|0\rangle$ 에 작용하면 $\hat{N}|0\rangle = 0$ 이므로:

$$E_0 = \langle 0|\hat{H}|0\rangle = \hbar\omega\cdot\frac{1}{2} = \frac{1}{2}\hbar\omega \qquad \square$$

이 결과는 포텐셜 우물의 깊이나 온도와 무관하며, 교환 관계 $[\hat{a}, \hat{a}^\dagger] = 1$, 즉 $[\hat{x}, \hat{p}] = i\hbar$ 로부터 직접 나온다.

</details>

---

**문제 2 (심화)**: 양자 요동-소산 정리 $S_{xx}(\omega) = \frac{\hbar}{\pi}\,\mathrm{Im}\,\chi(\omega)\coth\!\left(\frac{\hbar\omega}{2k_BT}\right)$ 를 고온 극한에서 고전 FDT 로 환원하는 과정을 보여라.

<details>
<summary>풀이</summary>

**고온 극한**: $k_BT \gg \hbar\omega$, 즉 $x \equiv \hbar\omega/(2k_BT) \ll 1$ 으로 정의한다.

$\coth$ 함수의 소인수 전개를 적용한다:

$$\coth(x) = \frac{e^x + e^{-x}}{e^x - e^{-x}} = \frac{1 + x^2/2! + \ldots}{x + x^3/3! + \ldots} \approx \frac{1}{x}\left(1 + \frac{x^2}{3} + \ldots\right)$$

$x \ll 1$ 극한에서 $\coth(x) \approx 1/x$ 이므로:

$$\coth\!\left(\frac{\hbar\omega}{2k_BT}\right) \approx \frac{2k_BT}{\hbar\omega}$$

이를 양자 FDT 에 대입하면:

$$S_{xx}(\omega) = \frac{\hbar}{\pi}\,\mathrm{Im}\,\chi(\omega) \cdot \frac{2k_BT}{\hbar\omega} = \frac{2k_BT}{\pi\omega}\,\mathrm{Im}\,\chi(\omega)$$

고전 FDT (위너-힌친 정리 + 고전 쿠보 공식)는:

$$S_{xx}^{\text{cl}}(\omega) = \frac{2k_BT}{\omega}\cdot\frac{-\mathrm{Im}\,\chi(\omega)}{\pi}$$

단, 인과율에 의해 $\mathrm{Im}\,\chi(\omega) < 0$ ($\omega > 0$) 이므로 부호 규약에 주의하면 두 표현이 일치한다.

이는 플랑크 상수 $\hbar$ 가 소거되어 고전 한계가 되는 **보어 대응 원리(correspondence principle)**의 구체적 실현이다.

**정확도 추정**: 다음 보정 항은:

$$\coth(x) - \frac{1}{x} = \frac{x}{3} - \frac{x^3}{45} + \ldots$$

따라서 고전 FDT 의 상대 오차는 $\sim (\hbar\omega/k_BT)^2/3$ 으로, 저주파수·고온에서 빠르게 0 으로 간다. 실온($k_BT \approx 25\,\text{meV}$)에서 $\omega/2\pi = 100\,\text{GHz}$ ($\hbar\omega \approx 0.4\,\text{meV}$) 이면 오차 $\sim 2\times10^{-4}$ 수준이다. $\square$

</details>

---

**문제 3 (논문 비평)**: Aspect et al. (1982) 벨 부등식 실험은 진공 요동의 실재를 어떻게 지지하는가?

<details>
<summary>풀이</summary>

**배경**: Aspect et al. (1982, Phys. Rev. Lett. 49, 91; 1804)는 칼슘 원자의 광자쌍 방출을 이용해 CH-CHSH 부등식을 위반함을 확인했다. 검출 효율, 공간적 분리, 설정 변경 시간 등을 개선하여 지역 숨은 변수 이론을 실험적으로 배제했다.

**진공 요동과의 연결**: 벨 부등식 위반은 직접적으로 "진공 요동의 실재"를 증명하지는 않지만, 다음 경로로 연결된다:

1. **국소 숨은 변수 이론 배제**: 국소 실재론적 이론에서는 양자 상관을 재현하기 위해 광자에 숨은 국소 변수가 있어야 한다. Aspect 실험의 위반은 이러한 이론이 불가능함을 보여준다.

2. **진공 요동의 필요성**: 자발 방출(원자가 광자쌍을 방출하는 과정)은 QED 에서 진공 전자기 요동에 의한 유도 방출로 이해된다. 진공 요동 없이는 자발 방출률이 설명되지 않으며(아인슈타인 $A$ 계수), 따라서 Aspect 실험에 쓰인 광자쌍 자체가 진공 요동의 실재를 전제한다.

3. **스토캐스틱 전기역학(SED)과의 비교**: SED 는 진공 요동을 고전 배경 잡음으로 모델링하려 한다. 그러나 SED 는 벨 부등식 위반을 재현할 수 없다 — 국소 고전 잡음 모델은 CHSH 부등식을 위반할 수 없기 때문이다(Clauser-Shimony 1978). 따라서 Aspect 결과는 진공 요동이 **고전적 국소 잡음**으로 환원될 수 없음을 보여준다.

**비판적 평가**: 엄밀히 말하면 Aspect 실험은 "진공 요동이 존재한다"는 명제를 직접 검증하지 않는다. 그것은 국소 실재론을 반증한다. 진공 요동의 직접적 증거는 카시미르 효과, 램 이동, 자발 방출률 측정 등에서 나온다. 그러나 비국소 양자 상관의 존재는 고전 잡음 모델의 불가능성을 통해 진공 요동의 비고전적 본질을 간접 지지한다. $\square$

**참고 문헌**: A. Aspect, P. Grangier, G. Roger, Phys. Rev. Lett. 47, 460 (1981); 49, 91 (1982); 49, 1804 (1982).

</details>

---

<div align="center">

[◀ 이전: 정보의 물리적 한계](../ch5-information-thermodynamics/05-physical-limits-of-information.md) · [📚 README](../README.md) · [다음: 카시미르 효과 ▶](./02-casimir-effect.md)

</div>
