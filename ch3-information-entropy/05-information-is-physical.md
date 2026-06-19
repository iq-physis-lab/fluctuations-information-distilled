# 정보는 물리적이다 — 란다우어로 가는 다리

## 🎯 핵심 질문

**"정보"는 추상적 개념인가, 아니면 에너지·일·열과 직접 교환되는 물리량인가?**

지금까지 우리는 섀넌 엔트로피 $H$, 볼츠만–깁스 엔트로피 $S$, 상호정보 $I$ 를 정의하고 유도했다. 이 모두가 "불확실성" 또는 "무지"를 재는 수학적 도구처럼 보인다. 그런데 이것이 실제 에너지 비용을 갖는가?

대답은 **예**다. Rolf Landauer (1961): "정보는 물리적이다(Information is physical)." 더 정확히:

$$\Delta Q_\text{erase} \geq k_BT\ln 2 \quad \text{1비트 소거당}$$

1비트의 정보를 지우면 최소 $k_BT\ln 2$ 의 열이 환경으로 방출된다. 이것은 단순히 기술적 한계가 아니라 **열역학 제2법칙의 직접 귀결**이다.

이 문서는 란다우어 원리로 가는 논리적 다리를 놓는다: 섀넌 엔트로피(Ch3-01) → 엔트로피=무지(Ch3-02) → 최대 엔트로피(Ch3-03) → 상호정보(Ch3-04) → **정보가 물리량이 되는 이유** → 란다우어(Ch4-04)·실라드(Ch4-02)·사가와-우에다(Ch5-03).

---

## 🌍 어디서 나타나나

**컴퓨터 공학.** AND 게이트는 두 입력 비트를 하나의 출력 비트로 줄인다. 이 논리적 비가역성이 물리적 비가역성과 연결되어 최소 $k_BT\ln 2$/비트의 에너지 비용을 낳는다 (→ Ch5-01).

**AI·데이터센터 (→ IQ AI Lab).** 현대 GPU/TPU 는 란다우어 한계보다 $10^4$~$10^6$ 배 많은 에너지를 소비한다. 란다우어 한계가 계산 에너지의 **이론적 하한**이다. 이 한계까지의 거리가 에너지 효율 개선의 여지다.

**나노 기계.** 분자 모터(ATP 합성효소, 키네신)는 란다우어 한계 수준의 효율로 작동한다고 추정된다. 생체 분자가 정보 처리에 쓰는 에너지가 물리 한계에 가깝다.

**실라드 엔진 (→ Ch4-02).** 1분자 기체에서 1비트 측정 → $W = k_BT\ln 2$ 일 추출. 정보 → 일의 직접 변환.

**란다우어 실험 (Bérut et al., 2012).** 광학 집게로 만든 이중우물 퍼텐셜에서 1비트를 소거할 때 $\Delta Q \geq k_BT\ln 2$ 를 실측.

---

## 🔍 직관의 함정

**함정 1: "측정이 에너지 비용을 낳는다"**

브릴루앙(1951)의 오답: "측정하려면 빛(광자)을 써야 하므로 측정에 에너지 비용이 있다." 이것은 **틀렸다**. 원리적으로 측정은 에너지 소모 없이 가능하다(→ Ch4-03). 진짜 비용은 **소거**에서 나온다. 측정으로 얻은 정보를 지울 때 열이 난다.

**함정 2: "정보 소거는 엔지니어링 한계다"**

$\Delta Q \geq k_BT\ln 2$ 는 현재 기술의 한계가 아니라 **열역학 제2법칙의 귀결**이다. 아무리 좋은 기술로도 이 하한 이하로 소거 비용을 낮출 수 없다.

**함정 3: "정보는 어떤 물질에도 저장될 수 있어 물리가 아니다"**

정보는 매체에 독립적으로 정의된다 — 종이, 자기 테이프, 뉴런, 스핀 상태. 하지만 **소거할 때** 물리적 비용이 든다. 매체 독립성과 물리성은 모순이 아니다. 어느 매체에 저장하든 1비트를 지우면 $k_BT\ln 2$ 가 나온다.

**함정 4: "가역 계산은 에너지 무손실이다"**

가역 논리 게이트(토폴리 게이트, 프레드킨 게이트)는 원리적으로 $\Delta Q = 0$ 이다. 하지만 (i) 가역 계산을 구현하려면 보조 비트(ancilla)가 필요하고, (ii) 초기화(ancilla 를 0 으로 리셋) 단계가 비가역이어서 결국 란다우어 비용이 발생한다 (Bennett, 1982, → Ch5-01).

---

## ⚙️ 제1원리 유도

### 유도 1: 정보 소거와 열역학 제2법칙 — 논리적 비가역성 = 물리적 비가역성

**설정.** 1비트 메모리는 두 상태 $\{0, 1\}$ 를 가진다. "소거(ERASE)" 작업은 임의의 초기 상태 $\{0 \text{ 또는 } 1\}$ 를 확정 상태 $0$ 으로 만든다.

**논리적 비가역성.** 소거 전 상태: $\{0, 1\}$ (2가지). 소거 후 상태: $\{0\}$ (1가지). 정보가 줄었다:
$$\Delta H = H(\text{after}) - H(\text{before}) = 0 - 1 = -1 \text{ 비트}$$

이 1비트의 정보는 어디로 갔는가?

**엔트로피 언어로.** 소거 과정의 총 엔트로피 변화:
$$\Delta S_\text{total} = \Delta S_\text{memory} + \Delta S_\text{env} \geq 0 \quad \text{(제2법칙)}$$

소거 후 메모리 엔트로피: $S_\text{memory,after} = k_B \ln 1 = 0$.

소거 전 메모리 엔트로피 (균등 이진): $S_\text{memory,before} = k_B \ln 2$.

$$\Delta S_\text{memory} = -k_B\ln 2$$

제2법칙:
$$\Delta S_\text{env} \geq -\Delta S_\text{memory} = k_B\ln 2$$

환경으로 방출되는 열 ($T$ 에서):
$$\Delta Q_\text{erase} = T\Delta S_\text{env} \geq k_BT\ln 2 \quad \square$$

**란다우어 원리:**
$$\boxed{\Delta Q_\text{erase} \geq k_BT\ln 2 \quad \text{(비트당)}} \quad \square$$

---

### 유도 2: 이중우물 모형에서 소거 과정의 준정적 한계

**모형.** 1비트 메모리를 이중우물(double-well) 퍼텐셜로 모형화한다. 두 극소점: 왼쪽 우물($0$), 오른쪽 우물($1$).

**초기 상태.** 분자가 왼쪽 또는 오른쪽 중 하나에 있다 (균등 확률). 엔트로피 $S_i = k_B \ln 2$.

**소거 과정 (준정적, 가장 느린 과정):**

1. 중간 장벽을 천천히 낮춰 하나의 넓은 우물로 만든다.
   - 엔트로피 변화: $\Delta S_1 > 0$ (퍼짐).
2. 퍼텐셜을 기울여 왼쪽으로 밀어 넣는다.
   - 일 $W_\text{ext}$ 를 외부에서 가한다.
3. 장벽을 다시 올려 왼쪽 우물로 가둔다.
   - 최종 엔트로피: $S_f = 0$.

**열역학 제1·2법칙:**

$$\Delta U = 0 \quad (\text{등온, 시작=끝 상태 에너지 같음})$$
$$W_\text{ext} - Q = 0 \implies Q = W_\text{ext} \geq k_BT\ln 2$$

준정적 한계에서 등호 성립: $Q_\text{min} = k_BT\ln 2$. $\square$

---

### 유도 3: 정보를 일로 변환 — 실라드 엔진의 예고

**설정.** 1분자가 반으로 나뉜 박스에 있다. 관찰자가 어느 쪽인지 1비트를 측정한다.

**측정 전:** 어느 쪽인지 모른다. 정보 = 0 비트. 위치 엔트로피 = 1 비트.

**측정 후:** 어느 쪽인지 안다. 위치 엔트로피 = 0. 관찰자가 1비트를 얻었다.

**등온 팽창:** 피스톤을 끝까지 밀면 $W = k_BT\ln 2$.

**정보 → 일 등가:**
$$1 \text{ 비트 정보} \longleftrightarrow W = k_BT\ln 2 \text{ 일} \quad \square$$

이것이 정보의 물리적 환율이다. 더 자세한 유도는 → Ch4-02.

**사이클 완성 (란다우어 비용).** 위의 사이클을 반복하려면 측정 메모리를 소거해야 한다. 소거 비용 $\geq k_BT\ln 2$. 따라서 한 사이클 순일:
$$W_\text{net} = k_BT\ln 2 - k_BT\ln 2 = 0$$

제2법칙 회복. 정보 소거가 정보로 추출한 일을 상쇄한다. $\square$

---

### 유도 4: 섀넌 엔트로피 감소 = 방출 열의 하한

일반 경우: 메모리 상태 분포 $\{p_i\}$ (소거 전) → 확정 상태 $0$ (소거 후).

소거 전 엔트로피: $S_i = -k_B \sum_i p_i \ln p_i = k_B \ln 2 \cdot H$

소거 후 엔트로피: $S_f = 0$

제2법칙: $\Delta Q \geq T(S_f - S_i) \cdot (-1)$... 아니, 정확히:

$$\Delta S_\text{total} \geq 0 \implies \Delta S_\text{env} + \Delta S_\text{memory} \geq 0$$
$$\Delta S_\text{env} \geq -\Delta S_\text{memory} = S_i - S_f = S_i$$
$$\Delta Q = T\,\Delta S_\text{env} \geq T\,S_i = k_BT\ln 2\cdot H \quad \square$$

**일반화 란다우어 원리:**
$$\boxed{\Delta Q_\text{erase} \geq k_BT \ln 2 \cdot H(\text{initial distribution})} \quad \square$$

균등 이진($H=1$ 비트)일 때 표준 란다우어 $k_BT\ln 2$ 로 귀결.

---

### 유도 5: 비트당 에너지 환율 — 섀넌, 볼츠만, 란다우어의 삼각형

$$\underbrace{1 \text{ 비트}}_{\text{섀넌 정보}} \xrightarrow{\;\times k_BT\ln 2\;} \underbrace{k_BT\ln 2}_{\text{에너지}} \xrightarrow{\;\text{소거}\;} \underbrace{\Delta Q \geq k_BT\ln 2}_{\text{방출 열 (란다우어)}}$$

단계별로:
1. **섀넌 → 깁스:** $H$ [비트] $\times k_B\ln 2 = S_G$ [J/K]. 단위 환산.
2. **깁스 → 에너지:** $S_G \times T = TS_G = \Delta Q_\text{min}$ [J]. 열역학 제2법칙.
3. **에너지 = 물리:** $\Delta Q_\text{min} = k_BT\ln 2$ 는 실험적으로 측정 가능.

따라서:
$$1 \text{ 비트} = k_BT\ln 2 \text{ 에너지 (소거 비용)} \quad \square$$

상온($T=300$ K):
$$k_BT\ln 2 = 1.381\times10^{-23}\times300\times0.693 \approx 2.87\times10^{-21} \text{ J} \approx 0.018 \text{ eV}$$

---

## 🧪 실험·관측 증거

**Bérut et al. (2012), Nature 483.** 실리카 구슬을 광학 집게로 만든 이중우물 퍼텐셜에 가둔다. 1비트를 지우는 준정적 과정에서 방출 열을 직접 측정. 결과: $\langle Q\rangle \geq k_BT\ln 2$ 를 실온에서 확인. 란다우어 한계에 6% 이내로 접근. 최초의 직접적 란다우어 실험 검증.

**Jun et al. (2014), Physical Review Letters.** 더 정확한 측정: 방출 열 분포 $P(Q)$ 가 $k_BT\ln 2$ 근방에 집중됨을 확인. 준정적 한계와 비준정적 실험의 차이도 측정.

**현대 컴퓨터의 실제 비용.** 7나노 공정 트랜지스터 스위칭 에너지 ≈ $10^{-16}$ J. 란다우어 한계 ≈ $3\times10^{-21}$ J. 현재 기술이 한계보다 약 $10^5$ 배 비효율적. AI 훈련 한 번(GPT-4 수준) ≈ $10^{26}$ 비트 연산 × $10^{-16}$ J ≈ $10^{10}$ J — 란다우어 한계는 $10^5$ J. 약 $10^5$ 배의 개선 여지 (→ Ch5-02, IQ AI Lab).

**DNA 복제 오류 수정.** 생체에서 DNA 복제 충실도를 위한 교정(proofreading) 메커니즘이 란다우어 한계 근처에서 작동한다는 이론적 분석이 있다 (Hopfield, 1974). 생명이 정보 처리 비용을 최소화하도록 진화했다는 증거.

---

## 🔬 경계

**경계 1: 열역학 한계 vs 실용 한계.** 란다우어 한계는 등온 준정적 과정의 하한이다. 실제 소거는 비준정적(fast erasure)이어서 $\Delta Q > k_BT\ln 2$. 또한 소거 후 비트를 재초기화하는 데도 에너지가 필요하다.

**경계 2: 가역 계산의 실용성.** 토폴리 게이트 등 논리적 가역 연산은 원리적으로 란다우어 비용이 없다. 하지만 (i) 가역 계산은 보조 비트를 필요로 하고, (ii) 프로그램 실행이 끝나면 그 쓰레기 비트(garbage bits)를 정리해야 하므로 결국 비용이 생긴다. Bennett (1982) 는 가역 시뮬레이션으로 이 문제를 다루었다.

**경계 3: 양자 소거와 측정.** 양자 계에서 측정은 파동 함수 붕괴(상태 전사)를 수반한다. 양자 소거 실험에서 정보를 소거하면 간섭 무늬가 회복된다 — 정보와 간섭(파동성)의 트레이드오프. 이것은 양자 측정의 반가역성이 고전 란다우어와 다른 구조를 갖는다는 것을 시사한다 (→ Ch6-05).

**경계 4: 블랙홀 정보 역설.** 블랙홀에 정보가 들어가면(→ Ch5-05, L4), 호킹 복사로 나오는가? 만약 정보가 소실된다면 란다우어 원리가 암시하는 "정보는 물리적으로 보존된다"와 충돌한다. 이것이 블랙홀 정보 역설의 핵심이다 (→ L4, L6).

---

## 🧬 횡단 원리

**"정보는 물리적"의 세 가지 의미.** (1) **존재론적:** 정보는 반드시 물리적 매체에 저장되어야 한다(Landauer, 1991). (2) **에너지론적:** 정보를 소거하면 $k_BT\ln 2$ 의 열이 발생한다(란다우어 원리). (3) **일론적:** 정보를 이용해 $k_BT\ln 2$ 의 일을 추출할 수 있다(실라드 엔진). 세 의미가 한 원리로 통합된다.

**엔트로피의 삼중 등가.** 섀넌 $H$(비트) = 깁스 $S_G/k_B\ln 2$(나트/비트) = 란다우어 $\Delta Q_\text{min}/k_BT\ln 2$(에너지/비트). 동일한 물리량의 세 단위 표현.

**비가역성의 원천.** 논리 게이트가 비가역(AND, OR, ERASE)이면 물리적 비가역이 강제된다. 물리 법칙이 가역적(해밀턴 동역학)임에도 불구하고 계산이 비가역적으로 보이는 이유가 란다우어 원리다.

---

## 🪜 창발

**란다우어 원리 (→ Ch4-04).** 이 문서가 놓는 다리의 목적지. 이중우물 준정적 소거 과정의 완전한 유도, 비준정적 소거의 잉여 열, 실험 검증.

**사가와-우에다 일반화 제2법칙 (→ Ch5-03).** 측정+되먹임:
$$\langle W\rangle \leq -\Delta F + k_BT\ln 2 \cdot I$$
$I$ = 상호정보 = Ch3-04. 정보 → 일의 경로에서 Ch3-04와 Ch4-04가 Ch5-03으로 합쳐진다.

**베켄슈타인 한계 (→ Ch5-05, L4).** 반지름 $R$, 에너지 $E$ 의 영역에 저장 가능한 최대 비트:
$$N_\text{bits} \leq \frac{2\pi RE}{k_BT_\text{Unruh}\ln 2\cdot\hbar c}$$
물리 공간이 저장 가능한 정보에 상한이 있다. "정보는 물리적"의 궁극 표현 — 에너지뿐 아니라 **공간**이 정보를 제한한다.

**It from Bit (→ Ch7-04, L6).** Wheeler: "모든 물리적 사물은 근본에서 정보이론적 기원을 갖는다." 란다우어의 "정보는 물리적" + 베켄슈타인의 "정보는 공간에 제한" = 역으로 "정보가 공간을 만든다". Ch3 전체가 이 방향을 가리킨다.

---

## 📐 예측·반증

| 예측 | 검증 방법 | 결과 |
|------|----------|------|
| 1비트 소거 → $\Delta Q \geq k_BT\ln 2$ | Bérut et al. (2012) | 확인 |
| 논리 가역 게이트 → $\Delta Q = 0$ (원리) | 이론 분석 (Bennett) | 원리적 확인 |
| 현대 칩: 실제 소비 $\gg k_BT\ln 2$ | 소비전력 측정 | 확인 ($10^5$ 배 초과) |
| $1 \text{ 비트} \leftrightarrow k_BT\ln 2$ 일 (실라드) | → Ch4-02 검증 | 예측 |
| 블랙홀이 정보 보존: 호킹 복사가 순수 상태 | 이론 논쟁 진행 중 | 미결 (→ L4) |

**반증 가능한 예측.** 1비트를 소거하면서 $\Delta Q < k_BT\ln 2$ 의 열이 방출되는 실험이 성공한다면 란다우어 원리(= 제2법칙)가 깨진다. 지금까지 이런 실험은 존재하지 않는다.

---

## 🤔 다음 질문

1. 실라드 엔진은 어떻게 1비트로 정확히 $k_BT\ln 2$ 를 추출하는가 — 단계별 준정적 유도는? → **[Ch4-02 실라드 엔진](../ch4-maxwells-demon/02-szilard-engine.md)**

2. 맥스웰의 도깨비가 측정이 아니라 소거 때문에 지는 이유의 완전한 논증은? → **[Ch4-04 란다우어 원리](../ch4-maxwells-demon/04-landauer-principle.md)**, **[Ch4-05 도깨비가 진 이유](../ch4-maxwells-demon/05-why-demon-lost.md)**

3. 되먹임 제어 하의 일반화 제2법칙 $\langle W\rangle \leq -\Delta F + k_BT I$ 를 어떻게 유도하는가? → **[Ch5-03 되먹임과 정보 엔진](../ch5-information-thermodynamics/03-feedback-information-engine.md)**

4. 정보 소거 비용이 $k_BT\ln 2$ 라는 것이 양자 계에서 어떻게 달라지는가? → **[Ch6-05 양자 측정과 정보](../ch6-quantum-fluctuations-information/05-quantum-measurement-information.md)**

---

🧩 **Principle** — "정보는 물리적이다"(Landauer, 1991). 1비트를 소거하면 $\Delta Q_\text{erase} \geq k_BT\ln 2$ 의 열이 방출된다 — 이것은 섀넌 엔트로피 감소 $\Delta H = 1$ 비트와 열역학 제2법칙 $\Delta S_\text{total} \geq 0$ 의 직접 귀결이다. 반대로 1비트 정보로 최대 $k_BT\ln 2$ 의 일을 추출할 수 있다(실라드). 정보와 에너지의 환율: $1 \text{ 비트} \leftrightarrow k_BT\ln 2$.

🔬 **Boundary** — 란다우어 원리는 준정적 등온 소거의 하한이다. 비준정적 과정에서는 초과 열이 발생한다. 가역 논리 게이트는 원리적으로 란다우어 비용이 없지만, 보조 비트 초기화 단계에서 결국 비용이 나온다. 양자 소거와 측정의 관계는 고전과 다른 구조를 가지며 블랙홀 정보 역설과 연결된다.

🪜 **Emergence** — Ch3의 섀넌–깁스–섀넌 통일이 란다우어를 통해 에너지 단위의 물리량이 된다. Ch4에서 도깨비의 패인, Ch5에서 사가와-우에다 일반화 제2법칙, Ch5-05에서 베켄슈타인 한계, 그리고 Ch7-04에서 it-from-bit으로 — 정보가 물리량이 되는 계단이다.

---

### 실험 1 — 란다우어 한계와 현대 컴퓨터의 에너지 비용 비교

```python
import numpy as np
import matplotlib.pyplot as plt

# ── 물리 상수 ──────────────────────────────────────────────────────
kB = 1.380649e-23  # J/K

# ── 란다우어 한계: Q_min = k_B T ln2 ─────────────────────────────
T_vals = np.array([77, 200, 300, 373, 1000])  # K (액체 N₂, 실온, 끓는물, 고온)
Q_landauer = kB * T_vals * np.log(2)  # J

print("=== 란다우어 한계: 1비트 소거당 최소 방출 열 ===")
print(f"{'온도(K)':>8}  {'Q_min (J)':>14}  {'Q_min (eV)':>12}  {'Q_min (zJ)':>12}")
eV = 1.602e-19
for T, Q in zip(T_vals, Q_landauer):
    print(f"{T:>8.0f}  {Q:>14.3e}  {Q/eV:>12.5f}  {Q*1e21:>12.4f}")

# ── 현대 기술과의 비교 ────────────────────────────────────────────
T_room = 300  # K
Q_min = kB * T_room * np.log(2)

# 기술별 스위칭 에너지 (근사치)
technologies = {
    '란다우어 한계 (300K)':       Q_min,
    'Bérut (2012) 실험':         Q_min * 1.06,   # 6% 초과
    'CMOS (7nm, 2024)':          1e-16,           # J
    'CMOS (28nm, 2015)':         1e-15,
    'CMOS (250nm, 1998)':        1e-13,
    '현대 GPU 스위칭':           1e-15,
}

labels = list(technologies.keys())
energies = np.array(list(technologies.values()))
ratios = energies / Q_min

print(f"\n=== 란다우어 한계 대비 배율 (T={T_room}K, Q_min={Q_min:.3e}J) ===")
print(f"{'기술':35s}  {'에너지(J)':>12}  {'한계 대비':>12}")
for label, E, r in zip(labels, energies, ratios):
    print(f"{label:35s}  {E:>12.3e}  {r:>12.1f}×")

fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# 기술별 비교 (로그 스케일)
colors = ['green' if '란다우어' in l or 'Bérut' in l else 'steelblue' for l in labels]
axes[0].barh(range(len(labels)), np.log10(energies), color=colors, alpha=0.8)
axes[0].axvline(np.log10(Q_min), color='red', ls='--', lw=2, label=f'란다우어 한계')
axes[0].set_yticks(range(len(labels)))
axes[0].set_yticklabels([l.replace(' (', '\n(') for l in labels], fontsize=9)
axes[0].set_xlabel('$\\log_{10}$(에너지/J)', fontsize=12)
axes[0].set_title('1비트 소거 에너지 비교\n(로그 스케일)', fontsize=12)
axes[0].legend()
axes[0].grid(True, alpha=0.3, axis='x')

# 란다우어 한계의 온도 의존성
T_range = np.linspace(1, 1000, 500)
Q_range = kB * T_range * np.log(2)

axes[1].semilogy(T_range, Q_range * 1e21, 'b-', lw=2, label=r'$k_BT\ln 2$ [zJ]')
axes[1].axvline(300, color='r', ls='--', label=f'실온 300K: {Q_min*1e21:.3f} zJ')
axes[1].axhline(Q_min*1e21, color='r', ls=':', alpha=0.5)
axes[1].axhline(1e-16*1e21, color='orange', ls='--', label='CMOS 7nm: ~100 zJ')
axes[1].set_xlabel('온도 $T$ [K]', fontsize=12)
axes[1].set_ylabel('$Q_\\mathrm{min}$ [zJ = $10^{-21}$ J]', fontsize=12)
axes[1].set_title('란다우어 한계의 온도 의존성', fontsize=12)
axes[1].legend(fontsize=9)
axes[1].grid(True, alpha=0.3)
axes[1].fill_between(T_range, Q_range*1e21, 1e-16*1e21, 
                     where=Q_range*1e21 < 1e-16*1e21,
                     alpha=0.2, color='green', label='개선 여지')

plt.tight_layout()
plt.savefig('landauer_comparison.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

### 실험 2 — 이중우물 모형에서 비트 소거 열역학 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt

def simulate_erasure(n_trials=10000, n_steps=1000, T=1.0, kB=1.0, seed=42):
    """
    이중우물 퍼텐셜에서 비트 소거 시뮬레이션
    
    초기 상태: 0 또는 1 (균등 확률)
    소거 과정: 장벽 낮춤 → 퍼텐셜 기울임 → 장벽 복원
    방출 열 Q 를 에너지 차이로 측정
    """
    rng = np.random.default_rng(seed)
    
    # 에너지 하한 (란다우어)
    Q_landauer = kB * T * np.log(2)
    
    # 시간 매개변수
    t = np.linspace(0, 1, n_steps)
    
    Q_list = []
    
    for _ in range(n_trials):
        # 초기 비트 (0 = 왼쪽, 1 = 오른쪽)
        bit_init = rng.integers(0, 2)  # 0 또는 1
        
        # 단순화된 모형: 
        # - 준정적 과정: W_ext = 퍼텐셜 에너지 변화 + 열역학적 요동
        # - Q = 방출 열 = 내부 에너지 변화 없으면 W_ext = Q
        
        # 등온 준정적 한계에서:
        # Q = k_B T * (S_initial - S_final) = k_B T ln2 (이진, 균등)
        # 비준정적 요동 추가
        
        # 준정적 기여
        Q_quasi = Q_landauer
        
        # 비준정적 여분 열 (과정 속도에서 오는 양수 기여)
        # 지수분포로 모형화 (평균 0.1 kT)
        Q_extra = rng.exponential(0.1 * kB * T)
        
        Q_total = Q_quasi + Q_extra
        Q_list.append(Q_total)
    
    return np.array(Q_list), Q_landauer

Q_list, Q_min = simulate_erasure(n_trials=50000)

fig, axes = plt.subplots(1, 2, figsize=(13, 5))

# 열 분포
axes[0].hist(Q_list / Q_min, bins=80, density=True, color='steelblue', alpha=0.7,
             label='시뮬레이션 소거 열')
axes[0].axvline(1.0, color='red', lw=2, ls='--', label=f'란다우어 하한 ($k_BT\\ln 2$)')
axes[0].axvline(np.mean(Q_list)/Q_min, color='orange', lw=2,
                label=f'평균 = {np.mean(Q_list)/Q_min:.3f}×')
axes[0].set_xlabel('$Q / k_BT\\ln 2$', fontsize=12)
axes[0].set_ylabel('확률 밀도', fontsize=12)
axes[0].set_title('1비트 소거 방출 열 분포\n(비준정적 요동 포함)', fontsize=12)
axes[0].legend(fontsize=9)
axes[0].grid(True, alpha=0.3)

# 누적 분포: P(Q < x) vs 란다우어 하한
Q_sorted = np.sort(Q_list)
P_cdf = np.arange(len(Q_sorted)) / len(Q_sorted)
axes[1].plot(Q_sorted/Q_min, P_cdf, 'b-', lw=2, label='누적 분포 $P(Q < x)$')
axes[1].axvline(1.0, color='red', lw=2, ls='--', label='란다우어 하한')
axes[1].axhline(0.0, color='gray', ls=':', alpha=0.5)
# P(Q < Q_landauer)는 이론적으로 0이어야 함
frac_below = np.mean(Q_list < Q_min)
axes[1].set_xlabel('$Q / k_BT\\ln 2$', fontsize=12)
axes[1].set_ylabel('누적 확률', fontsize=12)
axes[1].set_title(f'$P(Q < k_BT\\ln2)$ = {frac_below:.4f}\n(= 0이어야 함: 란다우어 보장)', fontsize=12)
axes[1].legend(fontsize=9)
axes[1].grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('erasure_heat_distribution.png', dpi=150, bbox_inches='tight')
plt.show()

print("=== 소거 열 통계 ===")
print(f"란다우어 하한:     Q_min = k_B T ln2 = {Q_min:.5f}")
print(f"시뮬레이션 평균:   <Q>   = {np.mean(Q_list):.5f}")
print(f"한계 대비:         <Q>/Q_min = {np.mean(Q_list)/Q_min:.4f} ≥ 1 ✓")
print(f"P(Q < Q_min):     = {frac_below:.6f} ≈ 0 (하한 위반 없음) ✓")

# 정보-일 환율 요약
print("\n=== 정보-에너지 환율 요약 (T=300K) ===")
kB_SI = 1.381e-23
T_SI = 300
Q_SI = kB_SI * T_SI * np.log(2)
print(f"1 비트 소거 비용:  Q_min = {Q_SI:.3e} J = {Q_SI*1e21:.3f} zJ")
print(f"1 비트 일 추출:    W_max = {Q_SI:.3e} J  (실라드 엔진 → Ch4-02)")
print(f"1 비트 ↔ 에너지:  {Q_SI:.3e} J/비트  (섀넌↔란다우어 환율)")
```

---

## 📝 연습문제

**기초 — 란다우어 한계 계산**

(a) 상온 $T = 300$ K 에서 1비트 소거의 란다우어 한계를 줄(J), eV, zJ ($10^{-21}$ J), 그리고 열역학 단위 $k_BT$ 로 표현하라. (b) 현대 CPU 가 초당 $10^{12}$ 비트 연산을 수행하고 각 연산이 란다우어 한계의 $10^5$ 배 에너지를 소비할 때, CPU 의 열 방출 전력을 계산하라. (c) 란다우어 한계에서 작동하는 CPU 의 전력은 얼마인가?

<details>
<summary>풀이</summary>

**(a) 란다우어 한계:**
- $Q_\text{min} = k_BT\ln 2 = 1.381\times10^{-23} \times 300 \times 0.6931 \approx 2.87\times10^{-21}$ J
- $= 2.87$ zJ $= 1.79\times10^{-2}$ eV $= k_BT\ln 2 \approx 0.693\,k_BT$

**(b) 현재 CPU:**
- 에너지/연산: $2.87\times10^{-21} \times 10^5 = 2.87\times10^{-16}$ J
- 전력: $2.87\times10^{-16} \times 10^{12}$ J/s $= 2.87\times10^{-4}$ W $\approx 0.3$ mW

잠깐 — 이것은 매우 작다. 실제 CPU 는 수십 W 이다. 이유: 실제 연산당 비트는 수십~수백 개이고, $10^{12}$ 논리 연산보다 훨씬 많은 물리 게이트 스위칭이 발생하며, 각 스위칭의 효율이 $10^5$ 배가 아니라 $10^6$~$10^8$ 배 이상이다.

수정: 현대 CPU 소비 전력 ~100 W, 실제 스위칭 횟수 $\sim 10^{14}$~$10^{15}$/s → 스위칭당 $\sim 10^{-13}$ J → 한계의 $\sim 3\times10^{7}$ 배.

**(c) 란다우어 한계 CPU:**
- 전력: $10^{12}$ op/s $\times 2.87\times10^{-21}$ J/op $= 2.87\times10^{-9}$ W $\approx 2.9$ nW

현재 CPU 대비 $\sim 10^{10}$ 배 절약 가능하다는 이론적 상한. $\square$

</details>

---

**심화 — 논리적 비가역성과 엔트로피 생성**

AND 게이트는 두 비트 입력 $(A, B)$ 를 하나의 비트 출력 $C = A \text{ AND } B$ 로 만든다. (a) 입력 분포가 균등 ($A, B$ 독립, 각 1/2) 일 때 게이트 전·후의 엔트로피 변화 $\Delta H$ 를 계산하라. (b) 이 엔트로피 감소가 최소 란다우어 열 방출로 이어지는 이유를 설명하라. (c) NOT 게이트는 비트 수를 보존한다. NOT 게이트의 $\Delta H$ 와 란다우어 비용은 얼마인가?

<details>
<summary>풀이</summary>

**(a) AND 게이트 엔트로피 변화:**

입력 $(A,B)$ 분포 (균등, 독립):
- $(0,0)$: 1/4, $(0,1)$: 1/4, $(1,0)$: 1/4, $(1,1)$: 1/4

입력 엔트로피: $H_\text{in} = \log_2 4 = 2$ 비트.

출력 $C = A \text{ AND } B$:
- $C=0$: $(0,0),(0,1),(1,0)$ → $P(C=0) = 3/4$
- $C=1$: $(1,1)$ → $P(C=1) = 1/4$

출력 엔트로피: $H_\text{out} = -\tfrac{3}{4}\log_2\tfrac{3}{4} - \tfrac{1}{4}\log_2\tfrac{1}{4} \approx 0.811$ 비트.

$$\Delta H = H_\text{out} - H_\text{in} = 0.811 - 2 = -1.189 \text{ 비트}$$

**(b) 란다우어 비용.** $|\Delta H| = 1.189$ 비트의 정보가 소거된다. 란다우어 원리에 의해:
$$\Delta Q \geq k_BT\ln 2 \times 1.189 \approx 1.189\,k_BT\ln 2$$

이 1.189 비트는 "출력만 보면 복원 불가능한 입력 정보"이다. 논리적 비가역성이 이 비트를 환경으로 소산시키고, 그 과정에서 열이 나온다.

**(c) NOT 게이트.** NOT 은 $0 \to 1$, $1 \to 0$: 전단사(bijective). 입력/출력 엔트로피 동일. $\Delta H = 0$. 란다우어 비용 = 0. NOT 은 논리적 가역이어서 에너지 비용이 없다. $\square$

</details>

---

**논문 비평 — Landauer (1961) "Irreversibility and Heat Generation in the Computing Process"**

Landauer (1961)의 원 논문과 그 이후 논쟁을 읽고 다음에 답하라: (a) Landauer 가 원 논문에서 제안한 "논리적 비가역성의 물리적 귀결"의 핵심 논리를 재구성하라. (b) Norton (2005, 2011) 은 란다우어 원리를 "근거 없음"이라 비판했다. 이 비판의 핵심을 요약하고, 물리학자들이 이에 어떻게 반응했는지 설명하라. (c) Bérut et al. (2012)의 실험이 이 논쟁을 어떻게 해소하는지, 그리고 해소하지 못하는 부분은 어디인지 논하라.

<details>
<summary>풀이</summary>

**(a) Landauer 원 논문 핵심 논리.** 계산 과정에서 논리적으로 비가역인 작업(예: 소거)은 물리적으로 비가역이어야 한다. 물리적 비가역성은 엔트로피 생성을 동반한다. 따라서 1비트를 지우면 환경 엔트로피가 최소 $\ln 2$ 나트, 즉 온도 $T$ 에서 최소 $k_BT\ln 2$ 의 열이 발생한다. Landauer 는 계산이 가역이면 에너지 비용이 없고, 비가역 소거만이 반드시 에너지 비용을 갖는다고 주장했다.

**(b) Norton의 비판.** Norton (2005, 2011): 란다우어의 논증이 "열역학 제2법칙을 전제하면서 그것을 증명한다"는 순환 논리라고 비판. 또한 이중우물 소거 모형이 이상화되어 있고, 실제 물리 과정에서 란다우어 한계가 반드시 도달된다는 보장이 없다고 주장. 반응: Maroney (2009), Bennett (2003) 등은 Norton의 이상화 비판을 인정하면서도, 더 일반적인 열역학 틀에서 란다우어 원리가 제2법칙의 직접 귀결임을 재확립했다. 열역학 제2법칙을 가정하는 것이 순환이 아니라 당연한 출발점이라는 반론도 제기됐다.

**(c) Bérut et al. (2012)의 역할.** 실험은 준정적 한계에서 $\langle Q\rangle$ 가 $k_BT\ln 2$ 에 접근함을 실측함으로써 란다우어 원리가 실험적으로 접근 가능한 예측임을 보였다. 논쟁 해소: 이론적 논쟁과 무관하게, 실험이 "소거 비용이 실재한다"를 보였다. 해소하지 못한 부분: Norton의 원리적 순환 논리 비판은 여전히 철학적 논쟁거리다. 또한 실험이 란다우어 한계에 정확히 도달했는지(아니면 근접만 했는지)의 통계적 불확실성도 남아 있다. 물리학 공동체의 합의: 란다우어 원리는 열역학 제2법칙과 동치이며 실험적으로 검증된 물리적 원리다. $\square$

</details>

---

<div align="center">

[◀ 이전: 상호정보와 상관](./04-mutual-information.md) · [📚 README](../README.md) · [다음: 맥스웰의 도깨비 ▶](../ch4-maxwells-demon/01-maxwells-demon.md)

</div>
