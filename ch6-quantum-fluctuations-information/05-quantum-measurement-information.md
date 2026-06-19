# 양자 측정과 정보: 측정이 상태를 바꾼다

> **Fluctuations & Information Distilled** — Physis Layer 2 · Chapter 6

---

## 🎯 핵심 질문

**측정한다는 것은 무엇인가?** 고전 물리에서 측정은 이미 존재하는 값을 수동적으로 읽어내는 행위다. 그러나 양자역학에서 측정은 능동적 개입이다 — 측정 행위 자체가 계의 상태를 불가역적으로 변화시킨다.

이 장은 세 가지 근본 질문을 다룬다:

1. **측정은 얼마나 많은 정보를 가져다주는가?** 사영 측정이 계의 폰 노이만 엔트로피를 얼마나 감소시키는지 정량화할 수 있다.

2. **측정으로 일을 추출할 수 있는가?** 양자 도깨비(Quantum Maxwell's Demon)는 측정으로 얻은 정보를 이용해 열에서 일을 추출한다. 이것이 열역학 제2법칙을 위반하는가?

3. **란다우어 원리는 양자 영역에서도 유효한가?** 정보 소거의 불가역성은 양자 정보에서도 동일한 열역학적 비용을 요구하는가?

핵심 답변: **측정 = 정보 획득 + 상태 붕괴 + 엔트로피 감소**. 그리고 얻은 정보는 반드시 나중에 열역학적 비용을 치른다.

---

## 🌍 어디서 나타나나

양자 측정의 열역학은 다양한 물리·공학 시스템에서 실제로 작동한다:

- **초전도 큐비트 회로**: Cottet et al. (2017)은 초전도 회로에서 양자 맥스웰 도깨비를 구현해 측정 기반 일 추출을 실험적으로 확인했다. 측정 결과를 피드백해 $kT \ln 2$ 수준의 일을 추출하고, 메모리 소거 비용을 측정함으로써 란다우어 원리를 검증했다.

- **광학 포획 이온**: 이온 트랩 계에서 강한 사영 측정을 통해 큐비트의 스핀 상태를 판독하고, 측정 전후의 엔트로피 변화를 직접 추적할 수 있다 (→ L3 quantum-information).

- **나노 기계 시스템**: 나노 규모의 캔틸레버에 양자 백 액션(back-action)이 발생하며, 약 측정(weak measurement)으로 운동 상태를 부분적으로 추출한다.

- **양자 에러 정정**: 오류 증후군(error syndrome)을 측정하는 행위는 정확히 사영 측정의 열역학을 따른다 — 논리 큐비트 상태를 건드리지 않고 오류 정보를 추출한다 (→ L3 quantum-information).

- **블랙홀 정보 역설**: 호킹 복사를 관측하는 것은 블랙홀 내부 상태를 측정하는 것과 관련되며, 정보 손실 문제는 양자 측정 열역학의 극한적 버전이다 (→ L4).

---

## 🔍 직관의 함정

**함정 1: "측정은 단순히 값을 읽는 것이다"**

고전적 직관에서는 측정이 이미 확정된 값을 수동적으로 확인하는 행위다. 그러나 양자역학에서 측정 전 상태 $|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$ 은 어느 결과도 확정되어 있지 않다. 측정은 중첩을 붕괴시키고 새로운 상태를 만들어낸다.

**함정 2: "측정이 엔트로피를 증가시킨다"**

직관적으로 측정은 계를 더 "교란"하므로 엔트로피가 늘어날 것 같다. 그러나 정반대다. 조건부 엔트로피 $\sum_m p_m S(\rho_m) \leq S(\rho)$ — 측정은 엔트로피를 **감소**시킨다. 이것이 정보 획득의 본질이다.

**함정 3: "양자 도깨비가 제2법칙을 위반한다"**

도깨비가 측정으로 정보를 얻어 일을 추출하는 것은 제2법칙 위반처럼 보인다. 핵심은 측정 결과를 저장하는 도깨비의 메모리다 — 나중에 메모리를 소거해야 하며, 이 소거 과정에서 정확히 $kT \ln 2$ 의 열이 방출된다. 회계는 정확히 맞아떨어진다.

**함정 4: "폰 노이만 엔트로피와 열역학적 엔트로피는 다르다"**

폰 노이만 엔트로피 $S(\rho) = -\text{Tr}(\rho \ln \rho)$ 는 단순히 정보이론적 양이 아니다 — 열역학적 균형 상태에서 이것은 정확히 볼츠만 엔트로피 $S = k_B \ln \Omega$ 와 일치하며, 란다우어 원리를 통해 물리적 일·열과 직접 연결된다.

---

## ⚙️ 제1원리 유도

### 1. 사영 측정과 파동함수 붕괴

관측 가능량 $\hat{M}$ 을 스펙트럼 분해로 표현하자:

$$\hat{M} = \sum_m m \, \hat{P}_m$$

여기서 $m$ 은 고유값, $\hat{P}_m$ 은 해당 고유공간으로의 사영 연산자다. 완비성 조건

$$\sum_m \hat{P}_m = \hat{\mathbb{I}}, \qquad \hat{P}_m \hat{P}_{m'} = \delta_{mm'} \hat{P}_m$$

을 만족한다. 계의 초기 밀도 행렬이 $\rho$ 일 때, 결과 $m$ 을 얻을 확률은 Born 법칙으로:

$$p_m = \langle \hat{P}_m \rangle = \text{Tr}(\hat{P}_m \rho)$$

측정 결과 $m$ 을 얻은 후의 **조건부 사후 상태**는:

$$\rho_m = \frac{\hat{P}_m \rho \hat{P}_m}{p_m}$$

이 상태는 归一化된 밀도 행렬 $\text{Tr}(\rho_m) = 1$ 을 만족한다. 결과를 무시(trace over)하면 비조건부 사후 상태는:

$$\rho' = \sum_m p_m \rho_m = \sum_m \hat{P}_m \rho \hat{P}_m$$

이를 **탈결맞음**(dephasing)이라 한다 — 비대각 성분이 소거된다. $\square$

### 2. 측정에 의한 엔트로피 변화

**정리**: 사영 측정 후 폰 노이만 엔트로피는 감소하지 않는다. 즉,

$$S(\rho') = S\!\left(\sum_m \hat{P}_m \rho \hat{P}_m\right) \geq S(\rho)$$

**증명**: Klein 부등식에 의해 $S(\rho \| \sigma) = \text{Tr}(\rho \ln \rho - \rho \ln \sigma) \geq 0$ 이다. $\sigma = \rho'$ 로 설정하면 $S(\rho') \geq S(\rho)$ 를 유도할 수 있다. 직관적으로, 탈결맞음은 비대각 정보를 제거하므로 불확실성이 증가한다. $\square$

그러나 **조건부** 엔트로피는 반드시 감소한다:

$$\sum_m p_m S(\rho_m) \leq S(\rho)$$

**증명**: 결합 계(system + measurement record $M$)를 생각하자. 측정 전 결합 상태는 $\rho_{SM} = \rho \otimes |?\rangle\langle?|$ 이고, 측정 후:

$$\rho_{SM}' = \sum_m p_m \, \rho_m \otimes |m\rangle\langle m|$$

강부가성(strong subadditivity) 또는 데이터 처리 부등식으로부터:

$$S(\rho_{SM}') = H(\{p_m\}) + \sum_m p_m S(\rho_m)$$

여기서 $H(\{p_m\}) = -\sum_m p_m \ln p_m$ 은 섀넌 엔트로피다. 측정이 엔트로피를 생성하지 않으므로 (양자 채널은 엔트로피를 증가시킴) $\sum_m p_m S(\rho_m) \leq S(\rho)$ 가 성립한다. $\square$

### 3. 측정으로 획득하는 정보량

**측정 정보** $I$ 를 다음과 같이 정의한다:

$$I = S(\rho) - \sum_m p_m \, S(\rho_m) \geq 0$$

이것은 계의 초기 엔트로피와 측정 후 **평균** 조건부 엔트로피의 차이다. 정보이론적으로, $I$ 는 계 $S$ 와 측정 기록 $M$ 사이의 **상호 정보**(mutual information)와 동일하다:

$$I = I(S : M) = S(\rho_S) + S(\rho_M) - S(\rho_{SM})$$

여기서 $\rho_M = \sum_m p_m |m\rangle\langle m|$ 이므로 $S(\rho_M) = H(\{p_m\})$ 이고:

$$I(S:M) = S(\rho) + H(\{p_m\}) - \left[H(\{p_m\}) + \sum_m p_m S(\rho_m)\right] = S(\rho) - \sum_m p_m S(\rho_m)$$

계산 기저 $\{|0\rangle, |1\rangle\}$ 으로 완전 혼합 큐비트 $\rho = \frac{\mathbb{I}}{2}$ 를 측정하면:

$$p_0 = p_1 = \frac{1}{2}, \quad \rho_0 = |0\rangle\langle 0|, \quad \rho_1 = |1\rangle\langle 1|$$

$$S(\rho) = \ln 2, \quad S(\rho_0) = S(\rho_1) = 0$$

$$\therefore I = \ln 2 - 0 = \ln 2 \approx 0.693 \text{ [nat]}$$

완전 혼합 큐비트를 한 번 측정하면 정확히 1비트($= \ln 2$ nat)의 정보를 얻는다. $\square$

### 4. 양자 맥스웰 도깨비

**설정**: 열저장소 온도 $T$ 에 있는 큐비트 계를 생각하자. 도깨비가 큐비트를 측정하고 결과를 이용해 일을 추출한 후, 메모리를 초기화한다.

**단계 1 — 측정**: 도깨비가 큐비트 상태를 측정하여 1비트 정보를 획득한다:

$$I_{\text{측정}} = \ln 2 \quad [\text{nat}]$$

도깨비의 메모리는 $|0\rangle_D$ 또는 $|1\rangle_D$ 중 하나가 된다.

**단계 2 — 피드백 및 일 추출**: 측정 결과에 따라 큐비트를 기저 상태로 유도하는 유니터리 연산을 수행한다. Szilard 엔진과 유사하게, 얻을 수 있는 최대 일은:

$$W_{\text{추출}} \leq k_B T \cdot I_{\text{측정}} = k_B T \ln 2$$

등호는 등온 준정적 과정에서 달성된다.

**단계 3 — 메모리 소거 (양자 란다우어 원리)**: 도깨비의 메모리에는 측정 결과 정보가 저장되어 있다. 사이클을 반복하려면 메모리를 초기 상태 $|0\rangle_D$ 로 되돌려야 한다. 이 소거 과정에서 방출해야 하는 열은:

$$\Delta Q_{\text{소거}} \geq k_B T \ln 2$$

이는 **양자 란다우어 원리**다: 1큐비트의 정보를 소거하면 적어도 $k_B T \ln 2$ 의 열을 환경으로 방출해야 한다.

**에너지 수지**:

$$W_{\text{순}} = W_{\text{추출}} - \Delta Q_{\text{소거}} \leq k_B T \ln 2 - k_B T \ln 2 = 0$$

순 일 추출은 불가능하다 — 제2법칙이 보존된다. $\square$

### 5. 양자 란다우어 원리의 유도

큐비트 메모리의 초기 상태가 $\rho_D$ 이고 폰 노이만 엔트로피가 $S(\rho_D) = \ln 2$ (완전 혼합)라 하자. 소거 후 상태는 순수 상태 $|0\rangle\langle 0|$ 이므로 $S = 0$ 이다. 상태 변화:

$$\Delta S_D = 0 - \ln 2 = -\ln 2$$

열저장소는 이에 상응하는 엔트로피를 흡수해야 한다. 온도 $T$ 에서 열 $\Delta Q$ 방출 시 저장소의 엔트로피 변화:

$$\Delta S_{\text{bath}} = \frac{\Delta Q}{k_B T}$$

비가역 소거 과정의 제2법칙 ($\Delta S_{\text{total}} \geq 0$):

$$\Delta S_D + \Delta S_{\text{bath}} \geq 0 \implies -\ln 2 + \frac{\Delta Q}{k_B T} \geq 0$$

$$\therefore \Delta Q \geq k_B T \ln 2 \qquad \square$$

고전 란다우어 원리와 동일한 공식이지만, 여기서 엔트로피는 폰 노이만 엔트로피 $S(\rho) = -\text{Tr}(\rho \ln \rho)$ 다.

### 6. 측정 피드백과 일반화 제2법칙

**일반화 제2법칙 (Sagawa-Ueda, 2008)**은 측정 피드백 제어를 포함하는 열역학 사이클에 적용된다:

$$\Delta S_{\text{total}} = \Delta S_{\text{system}} + \Delta S_{\text{bath}} \geq -I$$

여기서 $I$ 는 측정으로 획득한 정보량이다. 표준 제2법칙 $\Delta S_{\text{total}} \geq 0$ 은 $I = 0$ 인 특수 경우다.

**의미**: 측정으로 $I$ 의 정보를 얻으면, 계의 엔트로피를 최대 $I$ 만큼 감소시킬 수 있다. 그러나 전체 사이클(소거 포함)에서는:

$$\Delta S_{\text{total, cycle}} = \underbrace{(-I)}_{\text{측정 기여}} + \underbrace{(+I)}_{\text{소거 기여}} = 0 \geq 0$$

등호 달성 — 가역 한계. $\square$

**양자 채널 표현**: 측정 후 피드백 없는 상태 변화를 완전 양성 추적 보존 사상(CPTP map)으로 쓰면:

$$\mathcal{E}(\rho) = \sum_m \hat{K}_m \rho \hat{K}_m^\dagger$$

사영 측정의 경우 Kraus 연산자 $\hat{K}_m = \hat{P}_m$ 이다. 데이터 처리 부등식:

$$S\!\left(\mathcal{E}(\rho) \| \mathcal{E}(\sigma)\right) \leq S(\rho \| \sigma)$$

는 측정 채널이 양자 상대 엔트로피를 감소시킴을 보장한다 — 측정이 두 상태를 구분하기 어렵게 만들 수 없음을 의미한다. $\square$

---

## 🧪 실험·관측 증거

**Cottet et al. (2017) — 초전도 회로의 양자 도깨비**:
Nature지에 발표된 이 실험은 초전도 큐비트(트랜스몬)를 측정하고 실시간 피드백으로 일을 추출했다. 측정 충실도 $\eta \approx 0.9$ 에서 추출 일 $W \approx 0.9 \, k_B T \ln 2$ 를 달성했다 — 정보 획득에 비례하는 일 추출이 정량적으로 확인되었다.

**Masuyama et al. (2018) — 이온 트랩의 란다우어 원리**:
단일 이온을 이용해 란다우어 한계 $k_B T \ln 2 \approx 2.87 \times 10^{-21}$ J 에 접근하는 실험적 검증. 소거 과정의 비가역 열 방출이 직접 측정되었다.

**Hofmann et al. (2012) — 약 측정과 양자 궤도**:
광자 시스템에서 약 값(weak value) 측정을 통해 파동함수를 교란 없이 부분적으로 추적했다. 교란-정보 교환 관계가 실험적으로 확인되었다.

**Koski et al. (2014) — 나노 전자 소자에서의 란다우어**:
단일 전자 트랜지스터를 이용해 란다우어 한계의 0.3 $k_B T$ 내에서 소거 과정을 구현했다 — 열역학과 정보의 직결을 고체물리학 실험으로 입증했다.

---

## 🔬 경계

**이상적 사영 측정의 한계**: 실제 측정은 완벽한 사영 측정 $\hat{P}_m$ 이 아닌 POVM(Positive Operator-Valued Measure)으로 기술된다:

$$\hat{E}_m \geq 0, \qquad \sum_m \hat{E}_m = \hat{\mathbb{I}}$$

약 측정(weak measurement)에서는 정보 획득이 줄어드는 대신 교란도 감소한다. 정보-교란 교환 관계:

$$I \cdot D \leq C$$

는 일반적으로 성립하지만, 특정 POVM에서는 두 양 사이의 상쇄가 발생한다.

**비마코프적 환경**: 메모리가 있는 환경(non-Markovian bath)에서는 과거 측정 결과가 현재 계의 동역학에 되먹임된다. Lindblad 마스터 방정식이 성립하지 않으며, 엔트로피 단조성이 파괴될 수 있다. 일반화 제2법칙의 적용 범위가 제한된다.

**연속 측정과 Lindblad 방정식**: 지속적 모니터링 하의 시스템은 확률적 마스터 방정식(SME)을 따른다:

$$d\rho = -i[\hat{H}, \rho]\,dt + \sum_k \mathcal{D}[\hat{L}_k]\rho\,dt + \sqrt{\eta}\,\mathcal{H}[\hat{L}_k]\rho\,dW_k$$

여기서 $\mathcal{D}[\hat{L}]\rho = \hat{L}\rho\hat{L}^\dagger - \frac{1}{2}\{\hat{L}^\dagger\hat{L}, \rho\}$ 는 Lindblad 감쇠 항, $dW_k$ 는 위너 과정이다. 앙상블 평균에서는 엔트로피가 단조 증가하지만, 개별 궤도에서는 측정으로 인해 엔트로피가 감소하는 사건이 발생한다.

**양자 불확정성 원리와 측정**: 위치-운동량 교환 관계 $[\hat{x}, \hat{p}] = i\hbar$ 는 두 관측량을 동시에 정밀하게 측정할 수 없음을 보장한다. 하나를 측정하면 다른 하나의 분산이 증가한다 — 이것이 측정 백 액션(back-action)이다.

---

## 🧬 횡단 원리

**정보-열역학 대응**: 란다우어 원리는 정보와 물리적 에너지의 심층적 동등성을 드러낸다. 1비트의 정보 = $k_B T \ln 2$ 의 자유 에너지. 이 원리는 계산의 물리학(→ L3 quantum-information)에서 역계산(reversible computing)의 기반이 된다.

**엔트로피 생성과 측정**: 측정 과정의 비가역성은 엔트로피 생성 $\sigma = \Delta S_{\text{total}} \geq 0$ 과 직접 연결된다. 가역 한계($\sigma = 0$)에서 등온 측정은 자유 에너지를 최대한 추출한다 (→ L2 arrow-of-time).

**얽힘과 측정**: 계와 측정 장치 사이의 얽힘이 파동함수 붕괴의 기원이다. 디코히어런스 이론에서 환경이 계를 연속 측정함으로써 중첩이 붕괴된다 — 이것이 고전성의 출현을 설명한다 (→ L2 ch6 entanglement).

**블랙홀 정보**: 호킹 복사는 블랙홀이 주변 공간을 "측정"하는 것으로 볼 수 있으며, 방출 복사에는 $\ln 2$ 당 한 비트의 정보가 인코딩된다 (→ L4). 정보 보존(unitarity)과 열복사(thermality)의 긴장이 바로 블랙홀 정보 역설이다.

**양자 오류 정정**: 오류 정정 코드에서 증후군 측정은 논리 큐비트를 교란하지 않고 오류 정보를 추출한다. 이는 정보 획득(오류 위치 파악)과 상태 보존(논리 큐비트 무결성)이 공존하는 정교한 측정 설계다 (→ L3 quantum-information).

---

## 🪜 창발

**고전성의 창발**: 미시적 수준에서 모든 측정은 양자적이다. 거시적 장치에서는 환경에 의한 연속 측정(디코히어런스)이 너무 빠르게 일어나 중첩이 관측 불가능해진다. "파동함수 붕괴"는 완전 양자 계에서 환경과의 얽힘으로부터 창발하는 현상이다.

**열역학 제2법칙의 창발**: 미시적 양자 동역학은 시간 역전 대칭(유니터리)이지만, 측정과 정보 소거의 불가역성이 거시적 제2법칙을 창발시킨다. 란다우어 원리는 이 창발의 핵심 메커니즘이다.

**계산의 한계**: 튜링 기계에서 비가역 연산(메모리 덮어쓰기, AND 게이트 등)은 모두 란다우어 비용을 지불한다. 가역 계산(Toffoli 게이트, 프레드킨 게이트)은 원리적으로 열을 발생시키지 않는다. 이것이 양자 컴퓨터가 에너지 효율을 높일 수 있는 이론적 근거다 (→ L3 quantum-information).

---

## 📐 예측·반증

**예측 1**: 측정 충실도 $\eta$ (0에서 1)에 따라 일 추출량이 $W = \eta \, k_B T \ln 2$ 로 스케일링되어야 한다. Cottet et al. 실험에서 $\eta \approx 0.9$ 일 때 $W \approx 0.9 k_B T \ln 2$ 로 확인됨.

**예측 2**: POVM 측정에서 정보 획득 $I$ 가 감소하면 추출 가능 일도 정확히 $k_B T \cdot I$ 만큼 감소해야 한다. 이는 약 측정 실험으로 연속적으로 검증 가능하다.

**예측 3**: 비마코프적 환경에서는 란다우어 한계가 수정되어야 한다:

$$\Delta Q \geq k_B T \ln 2 + \Delta Q_{\text{non-Markov}}$$

$\Delta Q_{\text{non-Markov}}$ 는 환경 메모리 효과에서 오는 추가 비용이다. 이 수정항은 아직 실험적으로 완전히 검증되지 않았다.

**반증 가능성**: 만약 어떤 측정 과정에서 $W_{\text{순}} > 0$ (메모리 소거 비용 포함)이 관측된다면 일반화 제2법칙이 위반된다. 이는 현재 이론의 근본 가정 — 폰 노이만 엔트로피와 열역학적 엔트로피의 동일성 — 을 무너뜨린다.

---

## 🤔 다음 질문

1. **약 측정(weak measurement)의 최적화**: 정보 획득과 상태 교란의 교환 관계에서 최적 측정 전략은 무엇인가? POVM 설계를 통해 최대 정보를 최소 교란으로 추출할 수 있는가?

2. **양자 열기관의 효율 한계**: 측정 기반 피드백 제어를 갖춘 양자 열기관의 카르노 효율은 고전 한계를 초과할 수 있는가? 양자 간섭이 효율에 기여하는가?

3. **다체 계의 측정 열역학**: 많은 입자로 이루어진 계에서 국소 측정의 총 정보 획득이 전체 계의 폰 노이만 엔트로피와 어떻게 관계되는가? 얽힘 구조가 측정 전략을 제약하는가?

4. **블랙홀과 정보 소거**: 블랙홀의 증발이 최종적으로 정보를 복원한다면, 이는 유효적 란다우어 소거가 아니다 — 가역 과정이다. 그렇다면 호킹 복사의 열적 성질은 어디서 오는가? (→ L4)

5. **양자 도깨비의 스케일업**: 다큐비트 시스템에서 집단 측정(collective measurement)이 국소 측정의 합보다 더 많은 일을 추출할 수 있는가? 얽힘이 도깨비를 "강화"하는가?

---

🧩 **Principle** — 양자 측정은 정보를 얻는 동시에 상태를 붕괴시킨다: 측정으로 얻는 정보량 $I = S(\rho) - \sum_m p_m S(\rho_m)$ 만큼 계의 폰 노이만 엔트로피가 감소하고, 이 정보는 $kT \ln 2$ 의 일로 전환될 수 있지만 메모리 소거 비용으로 돌아온다.
🔬 **Boundary** — 이상적 사영 측정이 아닌 POVM(약 측정)에서는 정보 획득과 교란이 교환 관계에 놓이며, 연속 측정(Lindblad 방정식)에서는 엔트로피가 단조적으로 변하지 않을 수 있다. 비마코프적 환경에서는 과거 상태가 현재 측정에 영향을 미친다.
🪜 **Emergence** — 양자 측정의 열역학은 양자 정보 열역학(→ L3 quantum-information)의 핵심 주제로, 양자 도깨비 실험(→ Cottet et al. 2017)이 구현되었으며, 블랙홀 정보 역설(→ L4)에서 호킹 복사가 정보를 어떻게 전달하는지와 연결된다.

---

### 실험 5 — 양자 측정: 엔트로피 변화와 정보 획득

```python
import numpy as np
from scipy.linalg import eigvalsh
import matplotlib.pyplot as plt

def von_neumann_entropy(rho, eps=1e-12):
    """폰 노이만 엔트로피 S = -Tr(ρ ln ρ)"""
    eigenvalues = eigvalsh(rho)
    eigenvalues = eigenvalues[eigenvalues > eps]
    return -np.sum(eigenvalues * np.log(eigenvalues))

def projective_measurement(rho, basis_states):
    """사영 측정: 각 기저 상태 |i⟩⟨i| 로 사영
    Returns: (outcomes, probabilities, post-measurement states)
    """
    outcomes = []
    probs = []
    post_states = []
    for state in basis_states:
        P = np.outer(state, state.conj())  # 사영 연산자 P_m
        p = np.real(np.trace(P @ rho))    # p_m = Tr(P_m ρ)
        if p > 1e-12:
            rho_post = P @ rho @ P / p    # ρ_m = P_m ρ P_m / p_m
        else:
            rho_post = P
        outcomes.append(state)
        probs.append(p)
        post_states.append(rho_post)
    return outcomes, np.array(probs), post_states

# === 예시 1: 계산 기저 측정 ===
print("=== 사영 측정과 엔트로피 변화 ===\n")

# 초기 상태: 완전 혼합 큐비트
rho_mixed = np.eye(2) / 2  # S = ln2
S_before = von_neumann_entropy(rho_mixed)
print(f"초기 상태 (완전 혼합): S = {S_before:.4f} = ln2 = {np.log(2):.4f}")

# 계산 기저 측정: {|0⟩, |1⟩}
basis_comp = [np.array([1, 0]), np.array([0, 1])]
_, probs, post_states = projective_measurement(rho_mixed, basis_comp)
S_after = sum(p * von_neumann_entropy(rho_m) for p, rho_m in zip(probs, post_states))
I_gained = S_before - S_after
print(f"계산 기저 측정 후:")
print(f"  측정 확률: p_0 = {probs[0]:.4f}, p_1 = {probs[1]:.4f}")
print(f"  조건부 엔트로피 Σ p_m S(ρ_m) = {S_after:.4f}")
print(f"  획득 정보량 I = S - Σ p S_m = {I_gained:.4f} = ln2 = {np.log(2):.4f}")

# 초기 순수 큐비트: |+⟩
psi_plus = np.array([1, 1]) / np.sqrt(2)
rho_pure = np.outer(psi_plus, psi_plus.conj())
S_pure_before = von_neumann_entropy(rho_pure)
print(f"\n초기 순수 상태 |+⟩: S = {S_pure_before:.4f}")
_, probs_pure, post_pure = projective_measurement(rho_pure, basis_comp)
S_after_pure = sum(p * von_neumann_entropy(rho_m) for p, rho_m in zip(probs_pure, post_pure))
I_gained_pure = S_pure_before - S_after_pure
print(f"계산 기저 측정 후: I = {I_gained_pure:.4f}")
print(f"  (순수 → 혼합 ensemble: 측정이 앙상블 엔트로피를 만들지 않음)")

# 일반 큐비트 ρ(p) = diag(p, 1-p) 의 측정 정보 획득
p_vals = np.linspace(0.01, 0.99, 100)
S_initial = np.array([-p*np.log(p) - (1-p)*np.log(1-p) for p in p_vals])
# 계산 기저 측정: 항상 결과 확정 → 조건부 S = 0
I_measurement = S_initial  # I = S_before - 0

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

ax1 = axes[0]
ax1.plot(p_vals, S_initial, 'b-', linewidth=2, label='초기 S(ρ)')
ax1.plot(p_vals, I_measurement, 'r--', linewidth=2, label='측정 정보 획득 I = S(ρ)')
ax1.axhline(y=np.log(2), color='green', linestyle=':', label=f'ln2 = {np.log(2):.3f}')
ax1.set_xlabel('혼합 확률 p')
ax1.set_ylabel('엔트로피 / 정보 [nat]')
ax1.set_title('계산 기저 측정의 정보 획득\n(계산기저 측정: I = S(ρ) — 완전 정보)')
ax1.legend()
ax1.grid(True, alpha=0.3)

# 오른쪽: 양자 도깨비 사이클 다이어그램
ax2 = axes[1]
kT = 1.0
cycle_stages = ['초기\n(혼합상태\nS=ln2)', '측정\n(I=ln2\n획득)', '일 추출\n(W=kTln2)', '메모리\n소거\n(Q=kTln2)', '사이클\n완성']
energy_vals = [0, -np.log(2), -np.log(2) + np.log(2), 0, 0]  # 상대 에너지
x_positions = range(len(cycle_stages))
ax2.bar(x_positions, [abs(e) + 0.1 for e in energy_vals],
        color=['blue', 'green', 'orange', 'red', 'purple'],
        alpha=0.6, width=0.6)
for i, (x, stage) in enumerate(zip(x_positions, cycle_stages)):
    ax2.text(x, 0.05, stage, ha='center', va='bottom', fontsize=9, fontweight='bold')
arrows = [(0.6, 0.5, '측정\nI=ln2↑'), (1.6, 0.5, '일 추출\nW=kTln2'), (2.6, 0.5, '메모리\n소거'), (3.6, 0.5, '사이클')]
ax2.set_xticks([])
ax2.set_ylabel('엔트로피 변화량 [nat]')
ax2.set_title('양자 도깨비 사이클\n(측정 → 일 추출 → 소거 → 제2법칙 회복)')
plt.tight_layout()
plt.savefig('quantum_measurement_entropy.png', dpi=100, bbox_inches='tight')
plt.show()

print(f"\n=== 양자 도깨비 에너지 수지 ===")
kT = 1.0
W_extract = kT * np.log(2)
Q_erase = kT * np.log(2)
W_net = W_extract - Q_erase
print(f"일 추출 W = kTln2 = {W_extract:.4f}")
print(f"소거 비용 Q = kTln2 = {Q_erase:.4f}")
print(f"순 일 = {W_net:.6f} ≈ 0  (제2법칙 위반 없음)")
```

---

## 📝 연습문제

**문제 1 (기초)**: 상태 $\rho = \text{diag}(3/4, \, 1/4)$ 를 계산 기저로 측정했을 때 폰 노이만 엔트로피의 변화량과 획득 정보량 $I$ 를 계산하라. 측정이 엔트로피를 어떻게 변화시켰는지 설명하라.

<details><summary>풀이</summary>

**초기 엔트로피 계산**:

$$S(\rho) = -\text{Tr}(\rho \ln \rho) = -\frac{3}{4}\ln\frac{3}{4} - \frac{1}{4}\ln\frac{1}{4}$$

$$= \frac{3}{4}\ln\frac{4}{3} + \frac{1}{4}\ln 4 = \frac{3}{4}(\ln 4 - \ln 3) + \frac{1}{4}\ln 4$$

$$= \ln 4 - \frac{3}{4}\ln 3 = \ln 4 - \frac{3}{4}\ln 3 \approx 1.3863 - 0.8239 = 0.5623 \text{ [nat]}$$

**계산 기저 측정**: $\hat{P}_0 = |0\rangle\langle 0|$, $\hat{P}_1 = |1\rangle\langle 1|$

$$p_0 = \text{Tr}(\hat{P}_0 \rho) = \frac{3}{4}, \quad p_1 = \text{Tr}(\hat{P}_1 \rho) = \frac{1}{4}$$

사후 상태:

$$\rho_0 = \frac{\hat{P}_0 \rho \hat{P}_0}{p_0} = |0\rangle\langle 0|, \qquad \rho_1 = \frac{\hat{P}_1 \rho \hat{P}_1}{p_1} = |1\rangle\langle 1|$$

둘 다 순수 상태이므로 $S(\rho_0) = S(\rho_1) = 0$.

**조건부 엔트로피와 정보 획득**:

$$\sum_m p_m S(\rho_m) = \frac{3}{4} \cdot 0 + \frac{1}{4} \cdot 0 = 0$$

$$I = S(\rho) - \sum_m p_m S(\rho_m) = 0.5623 - 0 = 0.5623 \text{ [nat]}$$

**엔트로피 변화**: 측정 기록을 모르는 상태(비조건부)에서의 사후 상태는 $\rho' = \hat{P}_0\rho\hat{P}_0 + \hat{P}_1\rho\hat{P}_1 = \rho$ (이 경우 $\rho$ 가 이미 대각 행렬이므로 변화 없음). 그러나 조건부 엔트로피는 $0$ 으로 감소 — 측정 결과를 알면 상태가 확정되므로 불확실성이 완전히 제거된다. 획득 정보량은 초기 엔트로피 전체와 같다: $I = S(\rho) \approx 0.562$ nat.

</details>

---

**문제 2 (심화)**: 양자 도깨비가 2준위 계를 측정해 $W = k_B T \ln 2$ 의 일을 추출한 후, 메모리를 소거하는 전체 사이클의 엔트로피 수지를 명시적으로 계산하라. 일반화 제2법칙 $\Delta S_{\text{total}} \geq -I$ 가 등호로 달성됨을 보여라.

<details><summary>풀이</summary>

**단계별 엔트로피 수지**:

계(system $S$), 열저장소(bath $B$), 도깨비 메모리($D$)를 명시적으로 추적한다. 온도 $T$, $k_B = 1$.

**단계 1 — 측정** ($S + D$ 상호작용):

- 계 초기 상태: $\rho_S = \mathbb{I}/2$, $S(\rho_S) = \ln 2$
- 도깨비 메모리 초기: $|0\rangle_D$ (순수), $S(\rho_D) = 0$
- 측정 결합 상태(측정 후):

$$\rho_{SD} = \frac{1}{2}|0\rangle\langle 0|_S \otimes |0\rangle\langle 0|_D + \frac{1}{2}|1\rangle\langle 1|_S \otimes |1\rangle\langle 1|_D$$

$$S(\rho_{SD}) = \ln 2$$

- 주목: $S(\rho_S) + S(\rho_D) = \ln 2 + 0 = \ln 2 = S(\rho_{SD})$ — 측정에서 엔트로피 생성 없음 (가역 측정).
- 저장소 엔트로피 변화: $\Delta S_B^{(1)} = 0$ (측정에 열 교환 없음)
- 획득 정보: $I = \ln 2$

**단계 2 — 피드백으로 일 추출** ($S + B$ 상호작용):

측정 결과에 따라 큐비트를 기저 상태 $|0\rangle$ 으로 등온 유도. 계의 자유 에너지 변화:

$$\Delta F_S = -T \Delta S_S = -T(0 - \ln 2) = T \ln 2$$

추출 일: $W = T \ln 2$, 저장소에서 흡수한 열: $Q = 0$ (내부 에너지 변화 없음이라 가정).

저장소 엔트로피: $\Delta S_B^{(2)} = -W/T = -\ln 2$ (일 추출에 해당하는 저장소 엔트로피 감소).

계의 엔트로피: $\Delta S_S^{(2)} = 0 - \ln 2 = -\ln 2$ (순수 상태로 확정).

**단계 3 — 메모리 소거** ($D + B$ 상호작용):

메모리 $|0\rangle_D$ 또는 $|1\rangle_D \to |0\rangle_D$ (초기화). 메모리 초기 엔트로피 $S(\rho_D) = \ln 2$ (앙상블 평균).

란다우어: 방출 열 $Q_{\text{erase}} \geq T \ln 2$. 가역 한계: $Q_{\text{erase}} = T \ln 2$.

$$\Delta S_B^{(3)} = +\frac{Q_{\text{erase}}}{T} = +\ln 2$$

**전체 사이클 엔트로피 수지**:

$$\Delta S_S^{\text{total}} = (-\ln 2)^{(2)} + (+\ln 2)^{(\text{초기→측정})} = 0$$

(사이클이므로 계는 원상 복귀)

$$\Delta S_B^{\text{total}} = 0 + (-\ln 2) + (+\ln 2) = 0$$

$$\Delta S_D^{\text{total}} = (+\ln 2)^{(\text{측정})} + (-\ln 2)^{(\text{소거})} = 0$$

$$\Delta S_{\text{total}} = 0 \geq -I = -\ln 2 \quad \checkmark$$

등호 달성 조건: 측정과 소거 모두 가역 한계에서 수행. 이로써 일반화 제2법칙이 등호로 달성된다. $\square$

</details>

---

**문제 3 (논문 비평)**: Cottet et al. (2017, Nature) 의 양자 맥스웰 도깨비 실험은 어떻게 초전도 회로에서 정보를 이용한 일 추출을 구현했는가? 실험에서 란다우어 원리를 검증하는 데 어떤 어려움이 있었는지 논하라.

<details><summary>풀이</summary>

**실험 구성**:

Cottet et al. (2017, Nature 549, 339)은 초전도 트랜스몬 큐비트와 마이크로파 공진기를 이용해 양자 맥스웰 도깨비를 구현했다. 핵심 구성요소:

1. **큐비트**: 트랜스몬 큐비트가 계(system) 역할. $|g\rangle$ (기저) 와 $|e\rangle$ (들뜬) 두 준위.

2. **측정 장치**: 마이크로파 공진기가 큐비트 상태를 분산 판독(dispersive readout)으로 측정. 공진기의 위상 응답이 큐비트 상태에 의존하므로 $|g\rangle$ 과 $|e\rangle$ 을 구분 가능.

3. **피드백 제어**: 실시간 측정 결과를 FPGA 피드백 회로로 처리해 마이크로 초 내에 조건부 큐비트 회전 수행.

4. **일 추출**: 큐비트의 진폭을 아단바틱하게 변조해 Jarzynski-Crooks 관계를 이용한 일 추출.

**핵심 결과**: 측정 충실도 $\eta = 0.9$ 에서 추출 일 $W \approx 0.9 k_B T \ln 2$ 측정. 이는 이론적 한계 $k_B T \ln 2 \cdot \eta$ 와 정합.

**란다우어 원리 검증의 어려움**:

1. **메모리 소거의 열 측정**: 마이크로파 광자 수준의 열 방출을 직접 측정하기 매우 어렵다. 실험에서는 메모리 소거 비용을 직접 열량계로 측정하지 않고, 이론적 예측과 에너지 수지로 추론했다.

2. **비이상적 측정**: 완벽한 사영 측정($\eta = 1$)이 불가능하다. 실제 충실도 $\eta < 1$ 에서는 란다우어 원리가 $\Delta Q \geq \eta k_B T \ln 2$ 로 수정된다. 이 수정된 형태의 검증이 필요했다.

3. **열저장소 온도의 불확실성**: 마이크로파 광자 환경의 유효 온도 $T$ 가 명확히 정의되지 않을 수 있다. 의도치 않은 열적 여기가 실험적 오차를 유발한다.

4. **피드백 지연**: FPGA 피드백 지연 동안 큐비트 상태가 디코히어된다. 유효 란다우어 비용이 디코히어런스로 인해 변화한다.

**의의**: 이 실험은 양자 정보와 열역학의 연결을 최초로 실험실에서 정량적으로 구현했으며, 란다우어 원리가 양자 영역에서 유효함을 간접적으로 확인했다. 직접적 메모리 소거 비용 측정은 후속 연구(Masuyama et al. 2018, 이온 트랩)에서 보완되었다.

</details>

---

<div align="center">

[◀ 이전: 얽힘 엔트로피](./04-entanglement-entropy.md) · [📚 README](../README.md) · [다음: 브라운 운동 시뮬레이션 ▶](../ch7-synthesis-computation/01-brownian-simulation.md)

</div>
