# 실라드 엔진

## 🎯 핵심 질문

맥스웰의 도깨비를 1개의 분자로 단순화하면 무슨 일이 일어나는가?

레오 실라드(1929)는 이 질문에 답했다. 1분자 이상기체를 담은 상자에 격벽을 삽입하고, 분자가 어느 쪽에 있는지 **1비트**의 정보를 측정한 뒤, 그 정보를 이용해 **등온 팽창**으로 정확히 $W = kT\ln 2$의 일을 뽑아낸다.

> **핵심 등식**: 정보 1비트 $\longleftrightarrow$ $kT\ln2$의 일

이 등가 관계가 정보를 물리량으로 만드는 첫 번째 정확한 진술이다.

---

## 🌍 어디서 나타나나

**분자 모터**: 키네신이 ATP를 소비하면서 미세소관을 따라 걸을 때, 각 걸음마다 ATP의 화학 정보(결합/해리 상태)가 역학적 일로 변환된다. 실라드 엔진의 생물학적 아날로그다.

**계산의 에너지 비용**: AND 게이트는 2비트를 1비트로 합치는 비가역 연산이다. 이 과정에서 1비트의 정보가 사라지고 $kT\ln2$의 열이 방출된다 (→ Ch5-01). 실라드 엔진의 역과정이다.

**양자 컴퓨터의 일 추출**: 얽힌 상태의 큐비트에 대한 측정이 정보를 얻고, 그 정보로 일을 추출하는 양자 피드백 제어가 실라드 엔진의 양자 일반화다 (→ Ch6-05).

**열역학적 딥 러닝**: 역전파 알고리즘에서 비가역 연산(비선형 활성화, 드롭아웃)이 일어날 때마다 실라드 비용이 누적된다 (→ Ch5-02).

---

## 🔍 직관의 함정

**함정 1 — "1분자는 온도가 없다"**

통계역학의 온도는 많은 분자의 평균이다. 하지만 1분자 이상기체도 열조(heat bath, 온도 $T$인 환경)와 접촉하면 그 온도를 정의할 수 있다. 단, 이때의 "압력", "온도"는 시간 평균이나 앙상블 평균으로 이해해야 한다.

**함정 2 — "측정으로 얻은 1비트가 즉시 $kT\ln2$의 에너지다"**

아니다. 1비트는 *가능성*이다 — "분자가 왼쪽에 있다"는 정보가 *있으면* 그 분자를 이용해 등온 팽창으로 $kT\ln2$의 일을 뽑을 수 있다. 정보 자체는 에너지가 아니다; 정보를 이용하는 *과정*이 일을 만든다.

**함정 3 — "이것이 영구기관이다"**

실라드 엔진은 완전한 사이클이 아니다. 엔진을 다시 가동하려면 다음 측정을 위해 메모리를 초기화해야 한다. 그 초기화(소거)에 드는 비용 $kT\ln2$가 추출한 일을 정확히 상쇄한다 (→ Ch4-05).

**함정 4 — "등온 팽창이므로 열역학 제1법칙이 위반된다"**

등온 팽창에서 내부 에너지 변화는 0 (이상기체: $\Delta U = 0$). 따라서 추출한 일 $W = kT\ln2$는 **열조에서 흡수한 열** $Q = kT\ln2$와 같다. 에너지 보존은 성립한다. 제2법칙 위반처럼 보이는 이유는 열을 완전히 일로 변환했기 때문이다 — 하지만 소거 비용이 있으므로 사이클 전체로는 위반이 없다.

---

## ⚙️ 제1원리 유도

### 설정

온도 $T$인 열조와 접촉한 부피 $V$의 단열 상자에 1개의 분자가 있다. 초기 위치를 알 수 없다(균일 분포).

**단계 1 — 격벽 삽입 (가역, 무비용)**

상자 중앙에 격벽을 삽입한다. 분자는 왼쪽($L$) 또는 오른쪽($R$)에 있으며, 각 확률은 $p_L = p_R = 1/2$.

이 삽입 과정은 원리적으로 가역이므로 열역학적 비용이 없다. $\square$

**단계 2 — 측정 (1비트 획득)**

도깨비가 분자의 위치를 측정한다: 결과는 $L$ 또는 $R$ 중 하나. 이 측정으로 얻은 정보는 정확히 **1비트**:

$$I = -\sum_{i \in \{L,R\}} p_i \log_2 p_i = -2 \times \frac{1}{2}\log_2\frac{1}{2} = 1 \text{ bit} = \ln 2 \text{ nats}$$

$\square$

**단계 3 — 등온 팽창 (일 추출)**

측정 결과에 따라 피스톤의 위치를 결정한다. 분자가 왼쪽에 있으면, 오른쪽 격벽을 천천히 오른쪽으로 밀어 분자를 등온 팽창시킨다. 부피는 $V/2$에서 $V$로 증가한다.

이상기체 1분자의 등온 팽창 (온도 $T$ 고정, 열조에서 열 흡수):

$$W = \int_{V/2}^{V} P\, dV$$

1분자 이상기체의 상태방정식: $PV = kT$ (볼츠만 상수 $k$를 쓴 단일 분자 버전).

$$\boxed{W = \int_{V/2}^{V} \frac{kT}{V'}\, dV' = kT \left[\ln V'\right]_{V/2}^{V} = kT\ln\frac{V}{V/2} = kT\ln 2}$$

$\square$

**에너지 수지**:
- 이상기체 내부 에너지: $\Delta U = 0$ (등온 과정)
- 열조에서 흡수한 열: $Q = W = kT\ln 2$ (열역학 제1법칙)
- 환경 엔트로피 변화: $\Delta S_{\text{env}} = -Q/T = -k\ln 2$

**기체 엔트로피 변화**:

초기 상태: 분자가 왼쪽 또는 오른쪽에 있을 확률 각각 $1/2$ → 엔트로피 $k\ln 2$.  
최종 상태: 격벽 제거 후 부피 $V$에 균일 분포 → 엔트로피 $k\ln 2 \times 2 = 0$보다 높음.

정확하게는: 부피가 $V/2 \to V$로 늘었으므로 기체 엔트로피 증가:

$$\Delta S_{\text{gas}} = k\ln\frac{V}{V/2} = k\ln 2$$

**총 엔트로피 변화**:

$$\Delta S_{\text{total}} = \Delta S_{\text{gas}} + \Delta S_{\text{env}} = k\ln 2 + (-k\ln 2) = 0$$

등온 가역 팽창이므로 $\Delta S_{\text{total}} = 0$, 제2법칙 경계에 정확히 닿는다. $\square$

### 1비트 = $kT\ln 2$ 일의 등가

위 유도를 요약하면:

$$\underbrace{1\text{ bit 측정}}_{\text{정보 획득}} \xrightarrow{\text{등온 팽창}} \underbrace{W = kT\ln 2}_{\text{일 추출}} \xleftarrow{\text{열조에서}} Q = kT\ln 2$$

이것이 **정보와 일의 환율**이다:

$$\boxed{1 \text{ bit} = kT\ln 2 \text{ (일 단위)}}$$

자연단위(nats)로 쓰면 $1 \text{ nat} = kT$ (일 단위). $\square$

### 일반화: $n$비트 측정

$n$비트의 정보를 측정하면 최대 $n \times kT\ln 2$의 일을 뽑을 수 있다. 이것이 사가와-우에다 부등식의 기초가 되는 직관이다 (→ Ch5-03):

$$W_{\text{max}} = kT\,I\ln 2 \quad (\text{bits 단위 상호정보 }I)$$

또는 nats 단위 상호정보 $I_{\text{nats}}$에 대해:

$$W_{\text{max}} = kT\,I_{\text{nats}}$$

$\square$

### 측정 오류가 있을 때

도깨비의 측정이 오류율 $\epsilon$을 가진다면 ($p(\text{오류}) = \epsilon$), 측정에서 얻는 실제 상호정보는:

$$I(\text{실제}) = \ln 2 - H_b(\epsilon)$$

여기서 $H_b(\epsilon) = -\epsilon\ln\epsilon - (1-\epsilon)\ln(1-\epsilon)$은 이진 엔트로피다. 최대 추출 일은:

$$W_{\text{max}} = kT(\ln 2 - H_b(\epsilon))$$

$\epsilon = 0$이면 $W_{\text{max}} = kT\ln 2$, $\epsilon = 1/2$이면 $W_{\text{max}} = 0$. 무작위 추측으로는 일을 뽑지 못한다. $\square$

---

## 🧪 실험·관측 증거

**도요베 등 (Toyabe et al., Nature Physics 2010)**: 회전식 전기 퍼텐셜 에너지 언덕과 피드백 제어를 이용해 콜로이드 입자를 중력을 거슬러 올렸다. 추출 일: $\langle W \rangle \approx kT\ln 2$. 이는 실라드 엔진의 역학적 구현이며, 정보가 일로 직접 변환됨을 확인한 첫 실험이다.

**구체적 측정값**: 도요베 실험에서 $k_BT \approx 4.1$ pN·nm (상온), 측정된 일은 $\approx 2.8$ pN·nm = $0.68\, k_BT$. 이론값 $k_BT\ln 2 \approx 0.693\, k_BT$에 $\sim$2% 이내로 일치.

**로렌스버그 등 (Roldán et al., Nature Physics 2014)**: 정보 엔진의 효율이 사가와-우에다 한계 $W \leq kTI$에 정확히 닿음을 확인. 최적 피드백 프로토콜에서 등호가 달성된다.

**역사적 맥락**: 실라드의 1929년 독일어 논문 "Über die Entropieverminderung in einem thermodynamischen System bei Eingriffen intelligenter Wesen"이 최초 제안. 이 논문에서 실라드는 이미 "1비트 측정 → $kT\ln2$ 일"의 등가를 인식했으나, 비용의 위치를 측정에 있다고 잘못 귀속했다 — 이것이 나중에 브릴루앙의 오해의 원천이 됐다.

---

## 🔬 경계

**준정적 가정의 한계**: 위 유도는 등온 **준정적** 팽창(매 순간 평형)을 가정한다. 실제 팽창이 빠를수록 불가역 손실이 생기고 추출 일은 $kT\ln2$보다 작아진다:

$$W_{\text{actual}} \leq kT\ln 2 \quad \text{(등호: 준정적 한계)}$$

야르진스키 등식 (→ Ch5-04)이 이 일반화를 다룬다.

**열적 요동의 크기**: 상온에서 $kT\ln2 \approx 2.87 \times 10^{-21}$ J. 이것은 나노 스케일의 매우 작은 에너지다. 거시적 장치에서는 이 에너지가 의미 없지만, 분자 기계, 나노 소자, 양자 컴퓨터에서는 임계적이다.

**양자 한계**: 분자의 위치를 양자 역학적으로 측정하면 파동함수 붕괴가 일어난다. 양자 측정은 고전 측정과 달리 에너지가 교환될 수 있다. 그러나 란다우어 원리의 양자 버전에서도 소거 비용은 여전히 $kT\ln2$/비트다 (→ Ch6-05).

**다분자 상자**: $N$개의 분자로 구성된 상자에서 각 분자의 위치를 측정하면 $N$비트의 정보를 얻고 최대 $NkT\ln2$의 일을 추출할 수 있다. 하지만 이 $N$비트를 소거하는 데도 $NkT\ln2$의 열이 방출된다.

---

## 🧬 횡단 원리

**섀넌 엔트로피와의 통일 (→ Ch3-01)**: 도깨비의 1비트 측정이 얻는 정보 $I = \ln2$ nats는 정확히 섀넌의 $H = -\sum p_i\ln p_i$로부터 나온다. 두 가능성이 균등할 때 엔트로피(불확실성)가 최대이고, 측정으로 이것을 완전히 해소하면 얻는 정보가 $\ln2$ nats.

**아인슈타인 관계와의 구조적 유사 (→ Ch2-03)**: 확산계수 $D = kT/\gamma$에서 $kT$가 요동의 에너지 스케일을 정하듯이, 실라드 엔진에서도 $kT$가 정보-일 변환의 에너지 스케일을 정한다. 두 경우 모두 온도 $T$가 핵심 매개변수다.

**상호정보의 역할 (→ Ch3-04)**: 측정 결과 $Y$와 분자 위치 $X$ 사이의 상호정보 $I(X;Y)$가 추출 가능한 일을 결정한다. 완벽한 측정에서 $I(X;Y) = H(X) = \ln2$, 오류 있는 측정에서 $I(X;Y) < \ln2$.

---

## 🪜 창발

**L2 — 사가와-우에다 일반화 (→ Ch5-03)**: 실라드 엔진을 다분자, 연속 측정, 부분 피드백으로 일반화하면 $\langle W \rangle \leq -\Delta F + kT\,I$의 사가와-우에다 부등식이 된다. 실라드 엔진은 이 부등식의 최대 효율 달성 케이스다.

**L3 — 양자 실라드 엔진 (→ Ch6-03)**: 1큐비트 측정에서도 동일한 등가 관계가 성립한다. 단, 얽힘 상태에서는 추출 가능한 일이 고전 한계를 초과할 수 있는가? 이것이 양자 정보 열역학의 열린 문제 중 하나다.

**L6 — it-from-bit**: 실라드 엔진은 "정보가 물리량"이라는 명제의 가장 직접적인 예시다. 비트가 줄(일)로 변환되고, 줄이 비트로 변환된다. 정보와 에너지는 $kT$를 매개로 환전된다 (→ Ch7-04, L6).

---

## 📐 예측·반증

**예측 1**: 도요베 형태의 피드백 제어 실험에서, 피드백 게인(정보 이용 효율) $\eta_{\text{info}} \leq 1$로 정의하면, 추출 일은 $W = \eta_{\text{info}} \times kT\ln2$를 초과할 수 없다. 이것이 실험적으로 검증됐다.

**예측 2**: 측정 오류율 $\epsilon$이 증가하면 추출 가능한 일은 $W(\epsilon) = kT(\ln2 - H_b(\epsilon))$의 형태로 감소한다. $\epsilon = 0.5$에서 $W = 0$.

**예측 3 (반증 가능)**: 어떤 장치도 1비트의 정보를 이용해 $kT\ln2$를 초과하는 일을 반복적으로 추출할 수 없다. 만약 초과한다면 란다우어 원리가 틀린 것이다.

**예측 4**: 온도를 낮추면 $kT\ln2$도 비례해 감소한다. $T \to 0$에서 실라드 엔진의 추출 일도 0이 된다. 이것은 열역학 제3법칙과 일치한다.

---

## 🤔 다음 질문

실라드 엔진은 "1비트 측정 → $kT\ln2$ 일"을 보였다. 하지만 측정 자체는 비용을 치르는가? 브릴루앙은 "예"라고 했다 — 분자를 보려면 광자가 필요하고 그 광자의 에너지가 비용이라고. 이 주장을 검증하자.

> **다음 문서**: [측정의 비용? →](./03-cost-of-measurement.md): 브릴루앙의 "측정이 비용"이라는 주장을 정밀하게 분석하고, 왜 이것이 틀렸는지 — 그리고 진짜 비용이 어디에 있는지 — 를 밝힌다.

---

🧩 **Principle** — 실라드 엔진은 1비트 정보와 $kT\ln2$ 일이 물리적으로 등가임을 보인다. 온도 $T$에서 1분자의 위치를 측정해 얻은 1비트의 정보로, 등온 팽창을 통해 정확히 $W = kT\ln2$의 일이 열조로부터 추출된다. 정보의 물리적 환율: $1 \text{ bit} = kT\ln2$ (일 단위).

🔬 **Boundary** — 준정적 가정 하에서만 등호가 성립. 빠른 팽창에서는 $W < kT\ln2$. 양자 측정에서는 파동함수 붕괴가 추가 고려 요소가 된다. $kT\ln2 \approx 2.87\times10^{-21}$ J (상온)는 거시계에서 무시 가능하지만 나노 소자에서는 임계적이다.

🪜 **Emergence** — 실라드 엔진 $\to$ 사가와-우에다 일반화 제2법칙($W \leq -\Delta F + kTI$) $\to$ 양자 정보 엔진 $\to$ it-from-bit. 이 사슬을 통해 "정보는 추상"이라는 통념이 "정보는 $kT$로 환전되는 물리량"으로 바뀐다.

---

### 실험 1 — 실라드 엔진 사이클 수치 시뮬레이션

```python
"""
실험 1: 실라드 엔진 — 1비트 측정에서 kT ln2 일 추출 수치 검증
- 격벽 삽입, 위치 측정, 등온 팽창, 격벽 제거의 완전한 사이클
- 추출 일 vs kT ln2 비교
"""
import numpy as np
import matplotlib.pyplot as plt

def szilard_engine_cycle(kT=1.0, n_cycles=10000, expansion_steps=1000):
    """
    실라드 엔진 단일 사이클:
    1. 격벽 삽입 (V → V/2)
    2. 위치 측정 (1비트: Left or Right)
    3. 등온 팽창 (V/2 → V), 피스톤 반대쪽에
    4. 격벽 제거
    
    등온 팽창 일: W = ∫ P dV = kT ln(V / V_0) = kT ln(2)
    """
    W_theoretical = kT * np.log(2)
    
    # 각 사이클에서 추출한 일 기록
    works = []
    
    for cycle in range(n_cycles):
        # 격벽 삽입 후 측정: 분자가 왼쪽이면 True, 오른쪽이면 False
        # 완벽한 측정 가정 (오류율 0)
        molecule_left = np.random.random() < 0.5
        
        # 등온 팽창: V/2 → V (1분자 이상기체 PV = kT)
        # W = ∫_{V/2}^{V} (kT/V') dV' = kT ln(2)
        # 수치 적분으로 검증
        V_start = 0.5  # 정규화: V = 1
        V_end = 1.0
        
        # 리만 합으로 일 계산
        V_array = np.linspace(V_start, V_end, expansion_steps)
        dV = V_array[1] - V_array[0]
        P_array = kT / V_array  # PV = kT (1분자 이상기체)
        W_numerical = np.sum(P_array * dV)
        
        works.append(W_numerical)
    
    works = np.array(works)
    
    print("=" * 55)
    print("실라드 엔진 수치 시뮬레이션")
    print("=" * 55)
    print(f"사이클 수: {n_cycles}")
    print(f"팽창 단계: {expansion_steps}")
    print()
    print(f"이론값:  W_theory = kT ln2 = {W_theoretical:.6f}")
    print(f"수치값:  W_mean   = {np.mean(works):.6f}  ± {np.std(works):.6f}")
    print(f"상대 오차: {abs(np.mean(works) - W_theoretical)/W_theoretical*100:.4f}%")
    print()
    
    # 팽창 단계 수에 따른 정확도
    print("팽창 단계 수에 따른 수치 정확도:")
    for steps in [10, 100, 1000, 10000]:
        V_arr = np.linspace(0.5, 1.0, steps)
        dV = V_arr[1] - V_arr[0]
        W_num = np.sum((kT / V_arr) * dV)
        err = abs(W_num - W_theoretical) / W_theoretical * 100
        print(f"  steps={steps:6d}: W = {W_num:.6f}, 오차 = {err:.4f}%")
    
    return works, W_theoretical

works, W_theory = szilard_engine_cycle(kT=1.0, n_cycles=10000)

# 시각화
fig, axes = plt.subplots(1, 2, figsize=(12, 4))

# 왼쪽: 등온 팽창 PV 다이어그램
ax = axes[0]
V = np.linspace(0.5, 1.0, 500)
P = 1.0 / V  # kT=1, PV=kT
ax.plot(V, P, 'b-', lw=2.5, label='등온 팽창 $PV = kT$')
ax.fill_between(V, P, alpha=0.25, color='blue', label=f'일 $W = kT\\ln2 = {W_theory:.4f}$')
ax.axvline(0.5, color='gray', ls='--', lw=1, alpha=0.7, label='$V_0 = V/2$')
ax.axvline(1.0, color='gray', ls=':', lw=1, alpha=0.7, label='$V_f = V$')
ax.set_xlabel('부피 $V$ (정규화)')
ax.set_ylabel('압력 $P = kT/V$')
ax.set_title('1분자 이상기체 등온 팽창')
ax.legend(fontsize=9)
ax.set_xlim(0.3, 1.2)

# 오른쪽: 수치 적분 오차 vs 단계 수
ax2 = axes[1]
steps_list = [5, 10, 20, 50, 100, 200, 500, 1000, 5000]
errors = []
for steps in steps_list:
    V_arr = np.linspace(0.5, 1.0, steps)
    dV = V_arr[1] - V_arr[0]
    W_num = np.sum((1.0 / V_arr) * dV)
    errors.append(abs(W_num - np.log(2)) / np.log(2) * 100)

ax2.loglog(steps_list, errors, 'ro-', lw=2, markersize=6)
ax2.set_xlabel('팽창 단계 수')
ax2.set_ylabel('수치 오차 (%)')
ax2.set_title('리만 합 정확도: $\\sim 1/N$ 수렴')
ax2.grid(True, alpha=0.4)
ax2.set_xlim(4, 6000)

plt.tight_layout()
plt.savefig('szilard_engine.png', dpi=120, bbox_inches='tight')
plt.show()
print("\n[완료] 실라드 엔진 수치 시뮬레이션")
```

### 실험 2 — 측정 오류율과 추출 가능 일의 관계

```python
"""
실험 2: 측정 오류율 ε에 따른 추출 가능 일
W(ε) = kT(ln2 - H_b(ε))
- ε=0: 완벽한 측정 → W = kT ln2
- ε=0.5: 무작위 추측 → W = 0
"""
import numpy as np
import matplotlib.pyplot as plt

kT = 1.0

def binary_entropy(eps):
    """이진 엔트로피 H_b(ε) = -ε ln ε - (1-ε) ln(1-ε)"""
    if eps <= 0 or eps >= 1:
        return 0.0
    return -eps * np.log(eps) - (1 - eps) * np.log(1 - eps)

# 오류율 범위
epsilons = np.linspace(0.001, 0.499, 300)
H_b = np.array([binary_entropy(e) for e in epsilons])
W_extractable = kT * (np.log(2) - H_b)

print("측정 오류율 ε에 따른 추출 가능 일 W(ε) = kT(ln2 - H_b(ε)):")
print(f"{'ε':>8} | {'H_b(ε)':>10} | {'W(ε)':>10} | {'W/kTln2':>10}")
print("-" * 46)
for eps in [0.0, 0.05, 0.1, 0.2, 0.3, 0.4, 0.5]:
    hb = binary_entropy(eps)
    w = kT * (np.log(2) - hb)
    ratio = w / (kT * np.log(2))
    print(f"{eps:>8.2f} | {hb:>10.4f} | {w:>10.4f} | {ratio:>10.4f}")

# 시각화
fig, ax = plt.subplots(figsize=(8, 5))
ax.plot(epsilons, W_extractable / (kT * np.log(2)), 'b-', lw=2.5,
        label=r'$W(\epsilon)/kT\ln2 = 1 - H_b(\epsilon)/\ln2$')
ax.axhline(1.0, color='green', ls='--', lw=1.5, alpha=0.7, label='완벽한 측정 (ε=0)')
ax.axhline(0.0, color='red', ls='--', lw=1.5, alpha=0.7, label='무작위 추측 (ε=0.5)')
ax.fill_between(epsilons, W_extractable / (kT * np.log(2)), 0, alpha=0.2, color='blue')
ax.set_xlabel('측정 오류율 $\\epsilon$')
ax.set_ylabel('$W(\\epsilon) / kT\\ln2$')
ax.set_title('측정 오류율과 추출 가능 일\n$W(\\epsilon) = kT(\\ln2 - H_b(\\epsilon))$')
ax.legend()
ax.set_xlim(0, 0.5)
ax.set_ylim(-0.05, 1.1)
ax.grid(True, alpha=0.3)

# 특정 오류율 표시
for eps_mark in [0.1, 0.3]:
    hb = binary_entropy(eps_mark)
    w = kT * (np.log(2) - hb)
    ax.plot(eps_mark, w / (kT * np.log(2)), 'ro', markersize=8)
    ax.annotate(f'ε={eps_mark}\nW={w:.3f}', 
                xy=(eps_mark, w/(kT*np.log(2))),
                xytext=(eps_mark + 0.03, w/(kT*np.log(2)) + 0.08),
                fontsize=9, arrowprops=dict(arrowstyle='->', color='black'))

plt.tight_layout()
plt.savefig('szilard_error_rate.png', dpi=120, bbox_inches='tight')
plt.show()
```

---

## 📝 연습문제

**[기초] 문제 1**: 실라드 엔진의 등온 팽창 과정을 단계적으로 유도하라. (a) 1분자 이상기체의 상태방정식 $PV = kT$를 쓰고, 이것이 왜 $N$분자의 $PV = NkT$와 같은 형태인지 설명하라. (b) $V_0 = V/2$에서 $V_f = V$까지의 등온 팽창에서 일 $W = \int_{V_0}^{V_f} P\,dV$를 계산하라. (c) 이 과정에서 열조에서 흡수한 열 $Q$와 기체 내부 에너지 변화 $\Delta U$를 구하라. 이상기체의 내부 에너지가 온도만의 함수임을 이용하라.

<details>
<summary>풀이</summary>

**(a)** 1분자 이상기체 상태방정식:

$$PV = kT \quad (N=1 \text{의 경우})$$

$N$분자 이상기체 $PV = NkT$에서 $N=1$을 대입한 것. 볼츠만 상수 $k = R/N_A$이므로 $kT$는 단일 분자의 열에너지 스케일.

**(b)** 등온 팽창 일:

$$W = \int_{V/2}^{V} P\,dV = \int_{V/2}^{V} \frac{kT}{V'}\,dV' = kT\left[\ln V'\right]_{V/2}^{V} = kT\left(\ln V - \ln\frac{V}{2}\right) = kT\ln 2 \quad \square$$

**(c)** 이상기체 내부 에너지는 온도만의 함수: $U = U(T)$. 등온 과정($T = \text{const}$)에서 $\Delta U = 0$.

열역학 제1법칙: $Q = \Delta U + W = 0 + kT\ln 2 = kT\ln 2$.

열조에서 $kT\ln2$의 열을 흡수해 전부 일로 변환 — 이것이 켈빈-플랑크 제2법칙의 "위반처럼 보임"이다. 하지만 이 과정은 1회에 그치고 사이클이 아니다.
</details>

---

**[심화] 문제 2**: 부피 $V$의 상자에 분자 2개가 있고, 도깨비가 각 분자의 위치를 독립적으로 측정한다. (a) 격벽 삽입 후 가능한 상태는 $(LL, LR, RL, RR)$, 각 확률 $1/4$. 도깨비가 측정으로 얻는 정보는 몇 비트인가? (b) 각 측정 결과에 대해 최적의 팽창 전략은 무엇이며, 각 경우의 추출 일은 얼마인가? (c) 2분자 사이클의 평균 추출 일을 계산하고, 1분자 사이클 2개의 합과 비교하라.

<details>
<summary>풀이</summary>

**(a)** 4가지 상태가 각 확률 $1/4$이므로:

$$I = -4 \times \frac{1}{4}\log_2\frac{1}{4} = 2 \text{ bits}$$

2분자 시스템은 2비트의 정보를 제공한다.

**(b)** 각 상태의 최적 팽창 전략:
- $(LL)$: 왼쪽에 분자 2개. 왼쪽 격벽을 제거하고 오른쪽 격벽만 씀. 유효 부피: $V/2 \to V$. $W_{LL} = 2 \times \frac{kT}{2}\ln2\cdot... $

  더 정확하게: 2분자 이상기체 상태방정식 $PV = 2kT$. 팽창: $V/2 \to V$에서 $W = \int_{V/2}^V \frac{2kT}{V'}dV' = 2kT\ln2$.

- $(LR)$ 또는 $(RL)$: 분자가 각 쪽에 1개씩. 격벽을 그대로 두면 팽창 불가 (이미 평형). 대신 각 분자를 독립적으로 팽창: $W = 0$ (이 경우 더 이상 팽창할 수 없음) — 또는 격벽을 바꿔 넣어 한 쪽으로 몰 수 있다. 최적 전략은 두 분자를 한 쪽으로 몰아 $(LL)$ 또는 $(RR)$ 상태를 만드는 것. 이 경우 추가 비용이 든다.
  
  단순화: 각 분자를 독립 실라드 엔진으로 취급하면, $W = kT\ln2 + kT\ln2 = 2kT\ln2$... 하지만 이것은 측정을 2번 하는 것.

**(c)** 2비트의 완벽한 측정 정보로 추출 가능한 최대 일:

$$W_{\text{max}} = 2kT\ln2 = 2 \times W_{\text{1-molecule}}$$

이는 1분자 사이클 2번의 합과 정확히 일치한다: $n$비트 = $n \times kT\ln2$의 일. $\square$
</details>

---

**[논문 비평] 문제 3**: 실라드의 1929년 논문에서 그는 "측정이 엔트로피를 감소시키는 것을 보상한다"고 주장했다. 반면 벤넷(1982)은 "측정은 원리적으로 가역이며 비용이 없다"고 수정했다. (a) 두 주장의 핵심 차이를 설명하라. (b) 도요베(2010) 실험이 어느 주장을 지지하는가, 그 이유는? (c) 실라드가 1929년에 란다우어 원리를 이미 예견했다고 볼 수 있는가 — 그가 논문에서 "사이클이 닫히려면..."이라는 조건을 어떻게 취급했는지를 중심으로 논하라.

<details>
<summary>풀이</summary>

**(a) 핵심 차이**:
- **실라드(1929)**: 측정이 열역학적 비용(엔트로피 생성)을 수반한다고 암시. "측정이 제2법칙을 보장하는 비용"이라는 관점. 비용의 위치를 명확히 하지 않았지만 측정 행위에 있다는 인상을 줌.
- **벤넷(1982)**: 측정은 가역 물리 과정(복사 없이 물리적 접촉으로 분자 위치 감지)으로 원리적으로 열역학적 비용이 없다. 비용은 사이클을 닫기 위한 **메모리 소거**에 있다.

**(b) 도요베(2010)**: 벤넷의 주장 지지. 실험에서 피드백 제어(측정 + 전기장 조작)로 $kT\ln2$의 일을 추출했다. 측정 자체에 에너지를 투입하지 않았고, 추출 일이 이론값과 일치. 측정이 공짜임을 실험적으로 확인.

**(c) 사이클 닫힘**: 실라드의 논문을 자세히 보면 "사이클을 닫으려면 초기 상태로 돌아가야 한다"는 요건을 인식했다. 하지만 이 초기화(메모리 소거)의 비용을 명시적으로 계산하지 않았다. 란다우어 원리의 씨앗은 있었지만 명시적 계산은 1961년을 기다려야 했다. 의미: 실라드는 "사이클이 닫혀야 한다"는 구조적 요건을 인식했으나, 닫는 **비용**이 란다우어 한계임을 도출하지 못했다.
</details>

---

<div align="center">

[◀ 이전: 맥스웰의 도깨비](./01-maxwells-demon.md) · [📚 README](../README.md) · [다음: 측정의 비용? ▶](./03-cost-of-measurement.md)

</div>
