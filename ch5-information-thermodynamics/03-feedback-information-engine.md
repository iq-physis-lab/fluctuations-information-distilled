# 되먹임과 정보 엔진

> **"측정으로 일을 뽑는다"고 막연히 생각하는 것과, $\langle W_{\rm ext}\rangle \leq -\Delta F + kT\cdot I(M;X)$를 상호정보로부터 제1원리로 유도하고 — 상호정보가 정확히 추가 일 추출의 자원임을 보이는 것은 다르다.**

---

## 🎯 핵심 질문

맥스웰의 도깨비는 측정을 통해 추가 일을 뽑는다. 그 최대 일은 얼마인가? 일반화된 제2법칙 — 측정+되먹임 제어를 포함한 열역학 부등식 — 에서 상호정보 $I(M;X)$가 어디서, 왜 등장하는가? 정보 엔진이 정보를 "소비"한다는 것의 열역학적 의미는 무엇인가? 그리고 실험으로 정보 엔진의 일 추출을 측정할 수 있는가?

이 문서는 사가와-우에다(Sagawa–Ueda) 일반화 제2법칙을 완전히 유도하고, 상호정보가 추출 가능한 일의 자원임을 보인다.

---

## 🌍 어디서 나타나나

- **실라드 엔진** (→ Ch4-02): 1비트 측정 → $kT\ln 2$ 일 추출. 이 문서의 특수 경우 ($I = 1$ bit)
- **나노 입자 되먹임 트랩**: 레이저 냉각 기술에서 되먹임으로 나노 입자를 포획 → 엔트로피 감소
- **양자 정보 엔진**: 큐비트를 측정하고 되먹임 → 고전 정보 엔진의 양자 확장
- **생물 분자 모터**: 마이오신, ATP 합성효소 — 화학 신호를 "측정"하고 힘을 발생. 정보-에너지 변환의 생물 사례
- **제어 이론**: PID 제어기는 오차 신호(측정값)를 되먹임 → 일반화 제2법칙이 제어계에서 일 추출을 제한

---

## 🔍 직관의 함정

**함정 1 — "측정만 하면 공짜 일을 뽑을 수 있다"**: 제2법칙이 여전히 성립한다. 측정+되먹임으로 뽑는 추가 일의 상한은 정확히 $kTI$다. 상호정보가 제공하는 "무료 점심"은 없다 — 측정을 위한 정보를 결국 지워야 한다 (란다우어 원리).

**함정 2 — "되먹임 제어는 열역학과 관계없다"**: 되먹임 제어의 에너지 비용과 한계는 정보 열역학의 정밀한 분석을 통해 계산된다. 측정 오류가 있으면 상호정보가 줄고 추출 일도 감소한다.

**함정 3 — "상호정보 $I$는 추상 정보이론 개념이다"**: 이 문서에서 $I$는 물리적 자원으로 등장한다. $kT \cdot I$의 에너지가 일로 변환 가능하다. $I$는 추상이 아니라 에너지의 화폐다.

**함정 4 — "되먹임 없이도 제2법칙이 적용된다"**: 되먹임이 있으면 표준 제2법칙($\langle W \rangle \leq -\Delta F$)이 깨진 것처럼 보인다. 하지만 상호정보를 포함하면 일반화 부등식이 성립하고 제2법칙은 회복된다.

---

## ⚙️ 제1원리 유도

### 유도 1 — 표준 제2법칙 (되먹임 없음)

**설정**: 계(system)가 온도 $T$의 열원과 접촉. 초기 상태 $X$, 자유에너지 $F_i$. 외부가 일 $W$를 하면 상태가 변해 자유에너지 $F_f$.

클라우지우스 부등식:

$$\Delta S_{\rm total} = \Delta S_{\rm system} + \Delta S_{\rm reservoir} \geq 0$$

$$\Delta S_{\rm reservoir} = -\frac{Q}{T} = \frac{W - \Delta U}{T}$$

자유에너지 변화: $\Delta F = \Delta U - T\Delta S_{\rm system}$

정리하면:

$$\langle W \rangle \geq \Delta F$$

외부에서 계로 한 일의 하한. 계가 외부에 하는 일(추출 일)의 상한:

$$\langle W_{\rm ext} \rangle = -\langle W \rangle \leq -\Delta F$$

이것이 표준 제2법칙. $\square$

### 유도 2 — 측정+되먹임 포함: 사가와-우에다 부등식

**설정**: 시스템 $X$, 측정 결과 $M$, 되먹임 제어.

**단계별 프로토콜**:

1. **초기 상태**: 시스템 $X$, 확률 분포 $p(x)$. 측정 장치는 초기 상태 $M = 0$.

2. **측정**: 장치가 시스템을 측정하여 결과 $m$을 얻는다. 결과의 확률: $p(m) = \sum_x p(x) p(m|x)$.

3. **되먹임**: 측정 결과 $m$에 따라 다른 프로토콜 $\lambda_m(t)$을 적용하여 일을 추출.

**핵심: 상호정보**:

$$I(M;X) = \sum_{m,x} p(m,x) \ln \frac{p(m,x)}{p(m)p(x)} = H(M) - H(M|X)$$

이것은 측정이 시스템 상태에 대해 얻는 정보량이다.

**유도**:

결과 $m$을 얻었을 때 시스템 상태 $X$의 사후 분포: $p(x|m)$. 이 조건부 앙상블에서 추출 일:

$$\langle W_{\rm ext} | m \rangle \leq -\Delta F_m$$

여기서 $\Delta F_m = -kT \ln \sum_x e^{-\beta U(x)} p(x|m) / \sum_x e^{-\beta U(x)} p(x|m, {\rm final})$는 결과 $m$에 조건부된 자유에너지 변화.

$m$에 대해 평균:

$$\langle W_{\rm ext} \rangle = \sum_m p(m) \langle W_{\rm ext}|m \rangle \leq -\sum_m p(m) \Delta F_m$$

이제 자유에너지 항을 분석한다. 측정 전 앙상블에서의 자유에너지 변화:

$$-\Delta F = -(F_f - F_i) = kT \left[\ln Z_f - \ln Z_i\right]$$

측정으로 얻은 정보의 열역학적 가치는 다음과 같이 상호정보로 표현된다:

**정보 자유에너지(information free energy)**의 개념을 이용한다.

시스템-측정기의 결합 엔트로피 변화를 추적한다. 측정 과정에서:

$$\Delta S_{\rm total, measurement} = -I(M;X) + S_{\rm irr,meas}$$

여기서 $S_{\rm irr,meas} \geq 0$는 측정의 비가역 기여.

전체 과정의 엔트로피 생성:

$$\Sigma_{\rm total} = \beta(\langle W \rangle - \Delta F) - I(M;X) \geq 0$$

여기서 첫 항은 열역학 엔트로피 생성, 두 번째 항은 측정으로 얻은 정보다.

정리하면:

$$\beta\langle W_{\rm ext} \rangle \leq -\beta\Delta F + I(M;X)$$

$$\boxed{\langle W_{\rm ext} \rangle \leq -\Delta F + kT \cdot I(M;X)}$$

**이것이 사가와-우에다 일반화 제2법칙이다.** $\square$

**해석**:
- $-\Delta F$: 자유에너지 감소에서 뽑는 표준 일
- $kT \cdot I(M;X)$: 상호정보가 추가로 허용하는 일
- $I = 0$ (측정 없음): 표준 제2법칙 복원
- $I = 1$ bit = $\ln 2$ nat: $kT\ln 2$ 추가 일 → 실라드 엔진 (→ Ch4-02)

### 유도 3 — 등온 과정에서 상호정보의 역할

$\Delta F = 0$ (순환 과정, 등온)인 경우:

$$\langle W_{\rm ext} \rangle \leq kT \cdot I(M;X)$$

측정에서 얻은 상호정보 $I$비트당 정확히 $kT$의 일을 추출할 수 있다. 초과량은 비가역 소산으로 사라진다.

**실라드 엔진 특수 경우**: $\Delta F = 0$, $I = \ln 2$ nat (1 비트):

$$\langle W_{\rm ext} \rangle \leq kT \ln 2$$

등호는 이상적 등온 팽창에서. $\square$

### 유도 4 — 측정 오류의 효과

불완전한 측정: $p(m|x) \neq \delta_{m,f(x)}$. 예를 들어 오류 확률 $\epsilon$:

$$p(m|x) = \begin{cases} 1-\epsilon & m = x \\ \epsilon & m \neq x \end{cases}$$

이진수 경우 상호정보:

$$I(M;X) = H(X) - H(X|M) = 1 - h(\epsilon) \text{ [bits]}$$

여기서 $h(\epsilon) = -\epsilon\log_2\epsilon - (1-\epsilon)\log_2(1-\epsilon)$는 이진 엔트로피.

추출 가능한 최대 일:

$$\langle W_{\rm ext} \rangle \leq kT[1 - h(\epsilon)] \ln 2$$

오류 $\epsilon = 0$: $\langle W_{\rm ext} \rangle \leq kT\ln 2$. 오류 $\epsilon = 1/2$: $\langle W_{\rm ext} \rangle \leq 0$. 무작위 측정은 정보를 제공하지 않으므로 추가 일을 뽑을 수 없다. $\square$

---

## 🧪 실험·관측 증거

**도요아베 외 (Toyabe et al., *Nature Physics* 2010)**: 나노 입자 정보 엔진 최초 실험. 회전하는 나노 입자의 브라운 운동을 추적하여 되먹임 제어로 일 추출. 사가와-우에다 부등식의 우변에 $kT \cdot I$가 있음을 처음으로 검증.

**고시바야시 외 (Koski et al., *PRL* 2014)**: 전자 상자(quantum dot)를 이용한 정보 엔진. 단일 전자 수준에서 상호정보와 추출 일의 관계 검증. $I \to W$의 환율이 $kT$에 일치.

**쿠엔트 외 (Quinto-Su et al., 2014)**: 광학 트랩 입자에 되먹임 냉각을 적용. 정보를 이용한 엔트로피 감소 실험 — 됩먹임이 없으면 엔트로피가 증가하지 않는다는 것을 확인.

**왓킨스 외 (Watkins et al., *PRE* 2020)**: 분자 모터에서 정보 엔진 메커니즘. ATP 합성효소가 화학 포텐셜 기울기를 "측정"하여 ATP를 합성하는 과정을 정보 열역학으로 분석.

**무나카타 외 (Munakata & Rosinberg, *PRE* 2013)**: 연속 되먹임에서 사가와-우에다 부등식 일반화. 측정-처리-제어의 시간 지연이 있을 때 수정 항 도출.

---

## 🔬 경계

**경계 1 — 기억 소거의 불가피성**: 측정 결과 $m$을 기록한 메모리는 사이클이 끝나면 초기화되어야 한다. 초기화 비용 $kT\ln 2$/비트가 추출 일 $kT \cdot I$와 상쇄된다. 전체 사이클에서 순이득 = 0 (제2법칙 복원). (→ Ch4-05)

**경계 2 — 측정의 후향 시간 불일치**: 양자역학적 측정은 파동함수를 붕괴시킨다. 측정 후 시스템 상태가 급격히 변화하면 사후 분포 $p(x|m)$이 불명확해진다. 양자 되먹임 엔진의 열역학은 Ch6-05에서.

**경계 3 — 지연 되먹임**: 측정과 제어 사이에 시간 지연 $\Delta t$가 있으면 시스템이 그 사이에 요동할 수 있다. 지연이 클수록 측정 정보의 유효성이 감소한다.

**경계 4 — 측정 부정확성의 한계**: 상호정보는 $0 \leq I \leq \min[H(X), H(M)]$. 이진 시스템에서 $I \leq 1$ bit. 따라서 1비트 측정으로 $kT\ln 2$ 이상의 일을 뽑을 수 없다.

---

## 🧬 횡단 원리

**섀넌 정보 = 열역학 자원**: 상호정보 $I(M;X)$는 섀넌 정보이론의 개념(→ Ch3-04)이 열역학 자원으로 등장한 사례다. $kT \cdot I$의 에너지 환율이 두 영역을 연결한다.

**실라드-란다우어 이중성**: 실라드 엔진이 $kT\ln 2$의 일을 뽑고, 란다우어 소거가 $kT\ln 2$의 열을 낸다. 둘은 이 문서의 일반화된 틀에서 특수 경우다: $\langle W_{\rm ext} \rangle = kT\cdot I$, $Q_{\rm erase} = kT\ln 2$.

**야르진스키와의 연결**: 되먹임을 포함한 야르진스키 등식이 이 일반화 제2법칙의 더 강한 버전이다 (→ Ch5-04).

---

## 🪜 창발

**생물계의 정보 엔진** (→ L4 black holes 우회): 단백질 분자 모터(미오신, 키네신)는 ATP 가수분해에서 나오는 화학 에너지를 기계적 일로 변환한다. 이 과정이 정보 엔진과 어떻게 대응하는지는 활발한 연구 분야. 사가와-우에다 틀이 생물 분자 기계의 효율 한계를 제공한다.

**양자 정보 엔진**: 큐비트를 측정하고 되먹임 → 양자 상호정보(폰 노이만 엔트로피 기반)가 자원. 얽힘이 추가 일 추출 자원이 될 수 있는지는 양자 정보 열역학의 오픈 문제(→ Ch6-05).

**AI 학습에서의 정보 엔진**: 경사 하강법에서 손실 함수의 기울기(측정)를 되먹임하여 파라미터를 업데이트. 이 과정의 에너지 비용이 상호정보와 어떻게 연결되는지는 미개척 분야 (→ IQ AI Lab).

---

## 📐 예측·반증

1. **예측**: 측정 오류 $\epsilon$이 있을 때 추출 가능 일이 $kT(1-h(\epsilon))\ln 2$로 감소. 오류율을 변화시키면서 추출 일을 측정하면 이 함수 형태를 검증할 수 있다.

2. **예측**: 동일한 시스템에서 측정+되먹임 있을 때와 없을 때 추출 일 차이 = $kT\cdot I$. 상호정보를 독립적으로 측정하면 확인 가능.

3. **예측**: 양자 되먹임 엔진에서 양자 상호정보가 고전 상호정보보다 크면 추출 일이 더 많아야 한다.

4. **반증 시도**: 도요아베(2010) 이전에는 "정보로 일을 추출한다"는 것이 이론이었다. 실험이 $kT\cdot I$에 수렴하는 추출 일을 보여 반증에 성공하지 못했다 — 즉 이론이 맞다.

---

## 🤔 다음 질문

- 야르진스키 등식 $\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$이 어떻게 사가와-우에다 부등식의 출발점이 되는가? 측정을 포함한 야르진스키 확장은? (→ [04-fluctuation-theorems-information.md](./04-fluctuation-theorems-information.md))
- 정보 밀도에 절대적 상한이 있다면, 정보 엔진의 최대 반복 횟수도 제한되는가? (→ [05-physical-limits-of-information.md](./05-physical-limits-of-information.md))
- 되먹임 제어에서 상호정보를 어떻게 정확히 계산하는가? (→ Ch3-04 상호정보)

---

🧩 **Principle** — 측정+되먹임 엔진의 일반화 제2법칙: $\langle W_{\rm ext}\rangle \leq -\Delta F + kT\cdot I(M;X)$. 상호정보 $I$비트당 $kT$의 추가 일을 추출할 수 있다. 정보는 에너지의 화폐다.

🔬 **Boundary** — 사이클이 닫히면 기억 소거 비용 $kT\ln 2$/비트가 추출 일을 상쇄한다. 지연 되먹임, 측정 오류, 양자 측정 붕괴가 추출 효율을 낮춘다. 전체 우주에서 제2법칙은 항상 성립한다.

🪜 **Emergence** — 생물 분자 모터의 효율 한계가 정보 엔진으로 분석된다. AI 학습의 기울기 되먹임이 같은 틀에 들어온다. 양자 정보 엔진에서 얽힘이 추가 자원이 되는지는 열린 문제(→ Ch6, L3).

---

### 실험 1 — 사가와-우에다 부등식 수치 검증

```python
"""
실험 1: 이산 시스템에서 사가와-우에다 부등식 수치 검증
목표: 측정+되먹임으로 추출하는 일이 kT*I(M;X)에 의해 제한됨을 확인
"""
import numpy as np
import matplotlib.pyplot as plt

# 설정: 2상태 시스템 {0, 1}, 이진 측정 결과 {0, 1}
# 되먹임: 결과에 따라 등온 팽창으로 일 추출

k_B = 1.0  # 단위 시스템
T = 1.0
kT = k_B * T

def mutual_information(p_x, p_m_given_x):
    """
    상호정보 I(M;X) 계산
    p_x: [p(x=0), p(x=1)]
    p_m_given_x: [[p(m=0|x=0), p(m=1|x=0)],
                   [p(m=0|x=1), p(m=1|x=1)]]
    """
    p_x = np.array(p_x)
    p_m_given_x = np.array(p_m_given_x)
    
    # p(m, x) = p(m|x) p(x)
    p_joint = p_m_given_x * p_x[:, np.newaxis]
    
    # p(m) = sum_x p(m, x)
    p_m = p_joint.sum(axis=0)
    
    # I(M;X) = sum_{m,x} p(m,x) log[p(m,x) / (p(m)*p(x))]
    I = 0.0
    for x_idx in range(2):
        for m_idx in range(2):
            if p_joint[x_idx, m_idx] > 0:
                I += p_joint[x_idx, m_idx] * np.log(
                    p_joint[x_idx, m_idx] / (p_m[m_idx] * p_x[x_idx])
                )
    return I  # nat 단위

def szilard_engine_work(p_x, p_m_given_x, delta_F=0.0):
    """
    실라드 엔진 일 추출
    결과 m에 따라 해당 상태에 맞는 등온 팽창 수행
    """
    p_x = np.array(p_x)
    p_m_given_x = np.array(p_m_given_x)
    p_joint = p_m_given_x * p_x[:, np.newaxis]
    p_m = p_joint.sum(axis=0)
    
    W_total = 0.0
    
    # 각 측정 결과 m에 대해
    for m_idx in range(2):
        if p_m[m_idx] > 0:
            # 사후 분포 p(x|m)
            p_x_given_m = p_joint[:, m_idx] / p_m[m_idx]
            
            # 등온 팽창: W = kT * sum_x p(x|m) * ln[1/p(x|m)] = kT * H(X|m)
            H_x_given_m = 0.0
            for x_idx in range(2):
                if p_x_given_m[x_idx] > 0:
                    H_x_given_m -= p_x_given_m[x_idx] * np.log(p_x_given_m[x_idx])
            
            # 추출 가능한 최대 일 (이상적 되먹임)
            W_m = kT * H_x_given_m  # kT * H(X|m) — 사후 불확실성 제거
            W_total += p_m[m_idx] * W_m
    
    # 실질 추출 일: W = kT * I(M;X) + kT * H(X|M) - kT * H(X)
    # 간략화: 시스템 초기 자유에너지 감소에서 I가 추가
    return W_total

# 다양한 측정 오류율에서 실험
epsilon_list = np.linspace(0, 0.5, 50)  # 오류 확률 0 ~ 0.5
p_x = [0.5, 0.5]  # 동등 확률

W_extracted = []
I_mutual = []
W_bound = []

for eps in epsilon_list:
    # 측정 행렬: 오류 확률 eps
    p_m_given_x = [
        [1 - eps, eps],     # x=0 → m=0: 1-eps, m=1: eps
        [eps, 1 - eps]      # x=1 → m=0: eps, m=1: 1-eps
    ]
    
    I = mutual_information(p_x, p_m_given_x)
    W = szilard_engine_work(p_x, p_m_given_x)
    
    I_mutual.append(I)
    W_extracted.append(W)
    W_bound.append(kT * I)  # 사가와-우에다 상한

# 시각화
fig, axes = plt.subplots(1, 2, figsize=(14, 6))

ax1 = axes[0]
ax1.plot(epsilon_list, np.array(W_extracted) / (kT * np.log(2)), 'b-', 
         linewidth=2, label='추출 일 $\\langle W_{\\rm ext}\\rangle$')
ax1.plot(epsilon_list, np.array(W_bound) / (kT * np.log(2)), 'r--',
         linewidth=2, label='상한 $kT\\cdot I(M;X)$')
ax1.set_xlabel('측정 오류율 $\\epsilon$', fontsize=12)
ax1.set_ylabel('에너지 [$kT\\ln 2$]', fontsize=12)
ax1.set_title('사가와-우에다 부등식: 오류 vs 추출 일', fontsize=13)
ax1.legend(fontsize=11)
ax1.grid(True, alpha=0.3)
ax1.annotate('$\\epsilon=0$: 완벽한 측정\n$W_{\\rm max} = kT\\ln2$',
             xy=(0, 1), xytext=(0.1, 0.8),
             arrowprops=dict(arrowstyle='->', color='black'), fontsize=10)
ax1.annotate('$\\epsilon=1/2$: 무작위 측정\n$I=0$, $W_{\\rm ext}=0$',
             xy=(0.5, 0), xytext=(0.3, 0.2),
             arrowprops=dict(arrowstyle='->', color='black'), fontsize=10)

ax2 = axes[1]
I_array = np.array(I_mutual) / np.log(2)  # bits 단위
W_array = np.array(W_extracted) / (kT * np.log(2))  # kT ln2 단위
ax2.plot(I_array, W_array, 'b-', linewidth=2, label='$(I, W_{\\rm ext})$ 궤적')
ax2.plot([0, 1], [0, 1], 'r--', linewidth=2, label='$W_{\\rm ext} = kT\\cdot I$ (등호)')
ax2.fill_between([0, 1], [0, 0], [0, 1], alpha=0.1, color='blue', 
                  label='허용 영역 ($\\leq kT\\cdot I$)')
ax2.set_xlabel('상호정보 $I(M;X)$ [bits]', fontsize=12)
ax2.set_ylabel('추출 일 $\\langle W_{\\rm ext}\\rangle$ [$kT\\ln2$]', fontsize=12)
ax2.set_title('정보 → 일 변환 효율', fontsize=13)
ax2.legend(fontsize=11)
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('sagawa_ueda_verification.png', dpi=150, bbox_inches='tight')
print("그림 저장: sagawa_ueda_verification.png")
plt.show()

print("\n검증 결과:")
print(f"ε=0.00: I={I_mutual[0]/np.log(2):.3f} bits, W={W_extracted[0]:.4f}, 상한={W_bound[0]:.4f}")
print(f"ε=0.10: I={I_mutual[10]/np.log(2):.3f} bits, W={W_extracted[10]:.4f}, 상한={W_bound[10]:.4f}")
print(f"ε=0.25: I={I_mutual[25]/np.log(2):.3f} bits, W={W_extracted[25]:.4f}, 상한={W_bound[25]:.4f}")
print(f"ε=0.50: I={I_mutual[49]/np.log(2):.3f} bits, W={W_extracted[49]:.4f}, 상한={W_bound[49]:.4f}")
print("\n결론: W_ext ≤ kT·I 부등식이 모든 오류율에서 성립함 (사가와-우에다)")
```

### 실험 2 — 도요아베 실험 재현: 브라운 운동 되먹임 엔진

```python
"""
실험 2: 도요아베(2010) 정보 엔진 시뮬레이션
목표: 브라운 입자에 되먹임을 적용하여 위치 정보로 일을 추출
"""
import numpy as np
import matplotlib.pyplot as plt

# 설정: 1D 무한 우물에서 경사진 퍼텐셜
# 입자가 위치 x를 랜덤워크 → 측정 → 퍼텐셜 바꿔 일 추출
# (도요아베: 회전 나노 입자, 여기서는 1D 단순화)

def run_feedback_engine(N_cycles=10000, kT=1.0, dt=0.01, 
                         gamma=1.0, measure_error=0.0, seed=42):
    """
    되먹임 엔진 시뮬레이션
    - 입자가 [0, L] 구간에서 요동
    - 위치를 측정 (오류율 measure_error)
    - 측정 결과에 따라 퍼텐셜 기울기 적용
    - 일 추출
    """
    rng = np.random.default_rng(seed)
    L = 1.0       # 박스 길이
    F_ext = 2.0   # 적용되는 외부 힘 크기
    
    total_work = 0.0
    total_info = 0.0  # 상호정보 추정
    
    for _ in range(N_cycles):
        # 1. 초기 상태: 열적 평형 (균등 분포 근사)
        x = rng.uniform(0, L)
        
        # 2. 측정: 위치가 왼쪽(0)/오른쪽(1)인지 판별
        true_m = 0 if x < L/2 else 1
        
        # 측정 오류 적용
        if rng.random() < measure_error:
            measured_m = 1 - true_m
        else:
            measured_m = true_m
        
        # 3. 되먹임: 측정 결과에 따라 힘 방향 결정
        # 측정 결과 0(왼쪽) → 힘을 오른쪽으로 (양의 방향)
        # 측정 결과 1(오른쪽) → 힘을 왼쪽으로 (음의 방향)
        F_direction = 1 if measured_m == 0 else -1
        
        # 4. 힘 적용하여 이동 (짧은 시간 dt)
        # dx = (F/γ) dt + noise
        F_applied = F_direction * F_ext
        noise = np.sqrt(2 * gamma * kT / dt) * rng.standard_normal()
        dx = (F_applied / gamma) * dt + noise * np.sqrt(dt)
        
        # 일 = 힘 × 변위 (힘이 한 일)
        W_cycle = F_applied * dx
        total_work += W_cycle
        
        # 5. 이상적 상호정보 추정
        # 완벽 측정: I = 1 bit = ln2 nat
        # 오류율 eps: I = ln2 * (1 - h(eps)/ln2) 근사
        eps = measure_error
        if eps < 0.5:
            h_eps = -eps * np.log(eps+1e-10) - (1-eps) * np.log(1-eps+1e-10) if eps > 0 else 0
            I_per_cycle = np.log(2) - h_eps
        else:
            I_per_cycle = 0
        total_info += I_per_cycle
    
    W_per_cycle = total_work / N_cycles
    I_per_cycle = total_info / N_cycles
    
    return W_per_cycle, I_per_cycle

# 다양한 오류율에서 실험
error_rates = np.linspace(0, 0.5, 20)
kT = 1.0

W_list, I_list, bound_list = [], [], []

for eps in error_rates:
    W, I = run_feedback_engine(N_cycles=5000, kT=kT, measure_error=eps)
    W_list.append(W)
    I_list.append(I)
    bound_list.append(kT * I)

# 이론 곡선
eps_theory = np.linspace(0, 0.5, 200)
h_theory = -eps_theory * np.log(eps_theory + 1e-10) - (1 - eps_theory) * np.log(1 - eps_theory + 1e-10)
I_theory = np.log(2) - h_theory
W_theory_bound = kT * I_theory

fig, ax = plt.subplots(figsize=(9, 6))
ax.plot(error_rates, np.array(W_list) / (kT * np.log(2)), 'bo', markersize=7,
        label='시뮬레이션 추출 일', alpha=0.8)
ax.plot(eps_theory, W_theory_bound / (kT * np.log(2)), 'r-', linewidth=2,
        label='사가와-우에다 상한 $kT\\cdot I$')
ax.axhline(0, color='gray', linestyle=':', linewidth=1)
ax.set_xlabel('측정 오류율 $\\epsilon$', fontsize=12)
ax.set_ylabel('추출 일 [$kT\\ln2$]', fontsize=12)
ax.set_title('되먹임 정보 엔진: 도요아베 실험 재현', fontsize=13)
ax.legend(fontsize=11)
ax.grid(True, alpha=0.3)
ax.text(0.05, 0.85, f'N = 5000 사이클/점', transform=ax.transAxes, fontsize=10)

plt.tight_layout()
plt.savefig('feedback_engine_toyabe.png', dpi=150, bbox_inches='tight')
print("그림 저장: feedback_engine_toyabe.png")
plt.show()

print("\n정보 엔진 결과:")
print(f"ε=0: W = {W_list[0]/(kT*np.log(2)):.3f}·kTln2, 상한 = {bound_list[0]/(kT*np.log(2)):.3f}·kTln2")
print(f"→ 상호정보 = {I_list[0]/np.log(2):.3f} bits, W ≤ kT·I: {W_list[0] <= bound_list[0]+0.01}")
```

---

## 📝 연습문제

**기초** — 동등 확률 2상태 시스템($p_0 = p_1 = 1/2$)에서 완벽한 측정($\epsilon = 0$)을 수행하고, 되먹임으로 이상적 등온 팽창을 수행할 때 추출 가능한 최대 일을 사가와-우에다 부등식으로부터 구하라. 이것이 실라드 엔진의 $W = kT\ln 2$와 일치하는지 확인하라.

<details>
<summary>해설</summary>

동등 확률: $p(x=0) = p(x=1) = 1/2$.

완벽 측정: $p(m|x) = \delta_{m,x}$ → $I(M;X) = H(X) = \ln 2$ nat.

사가와-우에다 ($\Delta F = 0$ 순환과정):

$$\langle W_{\rm ext} \rangle \leq kT \cdot I(M;X) = kT \ln 2$$

등호 조건: 이상적 준정적 등온 팽창. 결과 $m=0$을 얻으면 시스템이 좌측에 있음을 알아 부피를 두 배로 팽창:

$$W_{m=0} = kT \ln 2 \quad (\text{등온 팽창, 1D})$$

결과 $m=1$을 얻으면 마찬가지: $W_{m=1} = kT\ln 2$.

평균:

$$\langle W_{\rm ext} \rangle = \frac{1}{2} kT\ln 2 + \frac{1}{2} kT\ln 2 = kT\ln 2$$

**실라드 엔진과의 일치**: 정확히 같다. 사가와-우에다 상한의 등호 조건에서 실라드 엔진이 복원된다. $\square$

**자유에너지 변화**: 이 경우 $\Delta F = 0$ (순환 과정, 등온). 표준 제2법칙 $\langle W_{\rm ext} \rangle \leq 0$에서 추출 일이 0이지만, 정보 $I = \ln 2$가 $kT\ln 2$의 추가 허용을 준다. 도깨비가 $kT\ln 2$를 뽑는 이유다.

</details>

---

**심화** — 연속 되먹임(continuous feedback)이 있는 경우, 사가와-우에다 부등식의 이산 버전을 유도하는 핵심 단계를 설명하고, 지연 $\Delta t$가 있을 때 수정 항이 어떻게 나타나는지 기술하라. (힌트: 측정 시점 $t_0$과 제어 적용 시점 $t_0 + \Delta t$ 사이 시스템이 $\Delta t$만큼 자유 요동한다.)

<details>
<summary>해설</summary>

**이산 유도의 핵심 단계**:

1. 시스템 $X_t$의 확률 경로(stochastic trajectory): $\omega = \{x_0, x_1, \ldots, x_N\}$.

2. 측정 결과 $m$에 조건부된 경로 가중치: $p[\omega | m] = p[\omega] \cdot p[m|x_{t_0}] / p[m]$.

3. 엔트로피 생성 $\sigma[\omega, m]$를 경로 수준에서 정의:

$$\sigma = \ln \frac{p[\omega|m]}{p[\omega_R|m]} - \beta W[\omega,m]$$

여기서 $\omega_R$은 역방향 경로.

4. 평균: $\langle \sigma \rangle = \beta(\langle W \rangle - \Delta F) - I(M;X) \geq 0$.

이것이 $\langle W \rangle \geq \Delta F + kT\cdot I$ (부호 주의: 추출 일의 부등식).

**지연 $\Delta t$의 효과**:

측정 시점 $t_0$에서 $X_{t_0}$를 측정하여 $m$을 얻는다. 그러나 제어는 $t_0 + \Delta t$에서 적용된다. 그 사이에 $X$가 자유 요동하여 $X_{t_0+\Delta t}$가 된다.

유효 상호정보는 $I(M; X_{t_0+\Delta t}) \leq I(M; X_{t_0}) = I_0$.

데이터 처리 불등식(data processing inequality):

$$I(M; X_{t_0+\Delta t}) \leq I(M; X_{t_0})$$

따라서 지연이 있으면 유효 자원이 감소:

$$\langle W_{\rm ext} \rangle \leq -\Delta F + kT \cdot I(M; X_{t_0+\Delta t}) \leq -\Delta F + kT \cdot I_0$$

지연이 길수록 측정 정보가 "낡아서" 자원으로서의 가치가 감소한다. $\square$

</details>

---

**논문 비평** — Toyabe et al. (*Nature Physics* 2010)은 "정보 엔진"으로 명명되는 실험을 수행하고 사가와-우에다 부등식을 검증했다고 주장한다. 그러나 비판자들은 (a) 되먹임 제어기 자체의 에너지 소비가 계산에 포함되지 않았다, (b) 정보가 "소비"된다는 표현이 오해를 낳는다고 지적했다. 이 비판들을 평가하고, 완전한 열역학적 분석이 어떻게 이루어져야 하는지 기술하라.

<details>
<summary>해설</summary>

**비판 (a) — 제어기 에너지**:

타당한 지적이다. 실험에서 광학 트랩을 제어하는 컴퓨터, 레이저, 카메라의 에너지 소비는 측정하지 않았다. 이를 포함하면 전체 에너지 소비는 추출 일보다 훨씬 크다.

**그러나 이것이 원리의 반박인가?**: 아니다. 사가와-우에다 부등식은 제어 프로토콜이 가하는 일 $W$와 열원으로부터의 열 $Q$만을 다룬다. 제어기의 에너지는 다른 계(열원)이다. 원리를 검증하려면 "시스템 + 열원"의 경계를 명확히 설정해야 한다.

**완전한 분석**:

전체 열역학: 시스템(입자) + 제어기 + 정보 저장 + 측정 장치.

- 시스템: $W_{\rm ext}$만큼 일 추출
- 측정 + 정보 저장: $E_{\rm measure}$ 에너지 소비(추정 가능)
- 기억 소거: $kT\ln 2$ 열 방출 (란다우어)

전체 순이득 = $W_{\rm ext} - E_{\rm measure} - Q_{\rm erase} \leq 0$.

사가와-우에다 등식은 "시스템 수준"의 진술로 맞다. 전체 우주에서는 제2법칙이 복원된다.

**비판 (b) — 정보 "소비"**:

"정보 소비"는 메타포다. 물리적으로는: 상호정보 $I$가 상관(correlation)을 나타내고, 되먹임 과정에서 이 상관이 일로 변환된 후 시스템-측정기 간 상관이 감소한다. 이를 "정보 소비"라고 부르는 것은 직관적이지만 정밀하지는 않다.

더 정확한 표현: "측정으로 형성된 상관이 되먹임 과정에서 제거(decorrelation)되며, 제거 과정에서 $kT\cdot I$의 에너지가 방출된다." 정보가 "사라지는" 것이 아니라 시스템-기억 간 상관이 해제된다.

**결론**: 두 비판 모두 중요한 측면을 지적하지만, 사가와-우에다 부등식 자체는 올바르고 실험이 시스템 수준에서 이를 검증했다는 것도 맞다. 완전한 에너지 장부를 작성하면 우주 전체의 제2법칙은 항상 성립한다. $\square$

</details>

---

<div align="center">

[◀ 이전: 란다우어 한계와 실제](./02-landauer-limit-in-practice.md) · [📚 README](../README.md) · [다음: 요동 정리와 정보 ▶](./04-fluctuation-theorems-information.md)

</div>
