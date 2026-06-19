# 도깨비가 진 이유

## 🎯 핵심 질문

맥스웰의 도깨비는 왜 졌는가?

단순한 대답: "측정에 에너지가 든다." — **틀렸다** (브릴루앙의 오답).

정확한 대답: **사이클을 닫으려면 기억을 지워야 하고, 기억 소거에 $kT\ln2$의 열이 발생하며, 이것이 도깨비가 뽑은 일을 정확히 상쇄한다.**

이 챕터의 마지막 문서에서 완전한 실라드-란다우어 사이클의 엔트로피 수지를 추적하고, 각 단계에서 무슨 일이 일어나는지 정밀하게 확인한다. 그리고 이 분석이 "정보는 물리다"라는 명제에 어떤 의미를 부여하는지를 종합한다.

> **핵심 등식**:
> $$W_{\text{추출}} = kT\ln2 = Q_{\text{소거}} \quad \Rightarrow \quad W_{\text{순 이득}} = 0 \quad \Rightarrow \quad \Delta S_{\text{total}} \geq 0$$

---

## 🌍 어디서 나타나나

**열역학 제2법칙의 통계적 근거**: 도깨비가 진 이유가 제2법칙의 진정한 원천을 밝힌다 — 미시적 비가역성(정보 소거의 비가역성)이 거시적 비가역성(제2법칙)을 낳는다.

**계산의 에너지 비용**: 현대 컴퓨터가 소비하는 에너지의 근본 원인이 비가역 연산(AND, OR 게이트 등)이다. 도깨비가 진 것과 같은 이유로 컴퓨터가 열을 낸다 (→ Ch5-01).

**생물학적 정보 처리**: 뉴런이 시냅스 신호를 "잊을"(사이냅스 시냅스 강도 감소) 때 에너지를 소비한다. 기억 소거의 란다우어 비용이 생물학에서도 작동한다.

**블랙홀 정보 역설**: 물질이 블랙홀로 떨어지면 정보가 "지워지는"가? 만약 그렇다면 란다우어 원리에 의해 어마어마한 열이 방출돼야 한다 — 하킹 복사의 연결 (→ Ch5-05, L4).

**it-from-bit**: 존 휠러의 "It from Bit" — 물리적 실재가 정보적 기저를 가진다 — 는 도깨비 논의의 철학적 귀결이다. 정보가 열역학에 등장한다는 것은 정보가 물리의 일부임을 의미한다 (→ Ch7-04, L6).

---

## 🔍 직관의 함정

**함정 1 — "도깨비가 이미 측정에서 졌다" (브릴루앙의 설명, 오답)**

94년간 교과서에 실린 오답. 측정은 원리적으로 가역이므로 비용이 없다 (→ Ch4-03). 이 설명을 받아들이면 맥스웰 도깨비 문제의 진짜 교훈 — 소거가 비용이다 — 을 놓친다.

**함정 2 — "도깨비가 사이클을 무한히 반복할 수 있다"**

반복할 수 없다. 각 사이클마다 1비트의 정보가 메모리에 누적된다. 유한 메모리는 결국 가득 찬다. 메모리를 초기화하지 않으면 도깨비는 새로운 정보를 저장할 수 없어 다음 사이클을 수행할 수 없다.

**함정 3 — "소거와 추출이 서로 상쇄된다는 것은 우연이다"**

전혀 우연이 아니다. 이것은 정보의 물리적 등가 관계 $1 \text{ bit} = kT\ln2$의 직접적 결과다. 실라드 엔진이 $kT\ln2$를 뽑고, 란다우어 소거가 $kT\ln2$를 돌려준다. 두 과정은 같은 물리적 통화를 사용한다.

**함정 4 — "메모리를 무한히 늘리면 된다"**

원리적으로 무한 메모리가 허용된다면 도깨비는 영구히 작동할 수 있다 — 하지만 유한한 우주에서 무한 메모리는 불가능하다. 그리고 무한 메모리도 결국 "우주 전체" 수준의 기억이 필요하고, 이 메모리를 초기화하는 것이 우주 열죽음과 연결된다.

---

## ⚙️ 제1원리 유도

### 완전한 실라드-란다우어 사이클

도깨비의 완전한 사이클을 4단계로 추적한다. 각 단계에서 기체 엔트로피, 메모리 엔트로피, 환경 엔트로피, 도깨비의 기억 상태를 명시적으로 추적한다.

**초기 설정**: 부피 $V$의 단열 상자, 1개의 이상기체 분자, 온도 $T$의 열조. 도깨비의 메모리: 상태 $|?\rangle$ (표준 초기화 상태, $|0\rangle$으로 설정).

---

**단계 I — 격벽 삽입 + 위치 측정 (가역, 비용 없음)**

격벽을 삽입해 $V \to V_L + V_R = V/2 + V/2$로 분리. 분자는 왼쪽 또는 오른쪽에 있음 (각 확률 $1/2$). 도깨비가 위치를 측정하고 메모리에 기록.

$$\text{메모리}: |0\rangle \xrightarrow{\text{측정}} |L\rangle \text{ 또는 } |R\rangle$$

엔트로피 변화:
- 기체: $\Delta S_{\text{gas}} = 0$ (격벽 삽입은 등엔트로피, 가역)
- 메모리: 측정 전 $S_{\text{mem}} = 0$ ($|0\rangle$ 확정), 측정 후 $S_{\text{mem}} = k\ln2$ (분자 위치 불확실성 반영). $\Delta S_{\text{mem}} = +k\ln2$
- 환경: $\Delta S_{\text{env}} = 0$ (가역 과정)

단계 I 총 엔트로피 변화:

$$\Delta S_I = 0 + k\ln2 + 0 = k\ln2 > 0 \quad \checkmark$$

도깨비가 결과를 읽으면 조건부 엔트로피: $\Delta S_{\text{mem}|결과} = 0$. 즉, 메모리가 확정 상태 $|L\rangle$ 또는 $|R\rangle$이 됨. $\square$

---

**단계 II — 정보를 이용한 등온 팽창 (일 추출)**

도깨비가 메모리 상태에 따라 피스톤을 조작. 분자가 왼쪽에 있으면 왼쪽 공간 $V/2 \to V$로 팽창. 이상기체 1분자 등온 팽창:

$$W_{\text{추출}} = kT\ln\frac{V}{V/2} = kT\ln2$$

열조에서 흡수한 열: $Q_{\text{흡수}} = kT\ln2$ (내부 에너지 불변).

엔트로피 변화:
- 기체: $\Delta S_{\text{gas}} = k\ln\frac{V}{V/2} = k\ln2$ (부피 증가)
- 메모리: $\Delta S_{\text{mem}} = 0$ (메모리 상태 불변: $|L\rangle$ 유지)
- 환경(열조): $\Delta S_{\text{env}} = -Q_{\text{흡수}}/T = -k\ln2$ (열 방출)

단계 II 총 엔트로피 변화:

$$\Delta S_{II} = k\ln2 + 0 + (-k\ln2) = 0$$

등온 가역 팽창이므로 $\Delta S = 0$. $\square$

---

**단계 III — 격벽 제거 (가역, 무비용)**

격벽을 제거해 원래 부피 $V$로 복귀. 분자는 $V$ 전체에 균일 분포.

엔트로피 변화:
- 기체: $\Delta S_{\text{gas}} = 0$ (격벽 제거는 등엔트로피, 이미 $V$에 있음)
- 기타: 0

$$\Delta S_{III} = 0 \quad \square$$

---

**단계 IV — 메모리 소거 (란다우어 비용)**

사이클을 재시작하려면 메모리를 초기 상태 $|0\rangle$으로 복원해야 한다.

$$\text{메모리}: |L\rangle \text{ 또는 } |R\rangle \xrightarrow{\text{소거}} |0\rangle$$

란다우어 원리: 1비트 소거 → 최소 $kT\ln2$ 열 방출.

엔트로피 변화:
- 메모리: $\Delta S_{\text{mem}} = k\ln(1/2) = -k\ln2$ (확정 상태로 복귀)
- 환경(열조): $\Delta S_{\text{env}} = +Q_{\text{소거}}/T \geq +k\ln2$ (란다우어)
- 기체: $\Delta S_{\text{gas}} = 0$

단계 IV 총 엔트로피 변화:

$$\Delta S_{IV} = -k\ln2 + k\ln2 = 0 \quad (\text{등호: 준정적 소거})$$

또는 비이상적 소거에서 $\Delta S_{IV} > 0$. $\square$

---

### 전체 사이클 엔트로피 수지

$$\Delta S_{\text{total}} = \Delta S_I + \Delta S_{II} + \Delta S_{III} + \Delta S_{IV}$$

$$= k\ln2 + 0 + 0 + 0 = k\ln2 \geq 0 \quad (\text{단계 I에서 측정이 이미 엔트로피를 냄})$$

잠깐. 이 계산은 도깨비가 측정 결과를 읽는 순간을 어떻게 처리하느냐에 따라 달라진다.

보다 주의 깊은 분석:

- 단계 I에서 메모리는 $|L\rangle$ 또는 $|R\rangle$로 도약한다. 단계 I의 엔트로피를 정확히 계산하기 위해, 측정 후 도깨비가 결과를 *읽는* 것과 측정 자체를 분리해야 한다.

**단계 I-a (측정)**: 도깨비 포인터가 분자와 얽힘. 결합 엔트로피 불변. $\Delta S = 0$.

**단계 I-b (결과 읽기/기록)**: 도깨비가 포인터를 "읽어" 고전적 정보로 기록. 이 과정에서 계의 불확실성이 도깨비의 고전 기억으로 이동. 기체 엔트로피는 $-k\ln2$ (조건부 위치 확정), 메모리 엔트로피 $+k\ln2$ (측정값 기록). 총 변화: 0.

**단계 IV (소거)**: 메모리 $-k\ln2$, 환경 $+k\ln2$. 총 변화: 0.

**전체 사이클 정밀 수지**:

| 단계 | $\Delta S_{\text{gas}}$ | $\Delta S_{\text{mem}}$ | $\Delta S_{\text{env}}$ | $\Delta S_{\text{total}}$ |
|------|-----|-----|-----|-----|
| I-a 측정 | 0 | 0 | 0 | 0 |
| I-b 기록 | $-k\ln2$ | $+k\ln2$ | 0 | 0 |
| II 팽창 | $+k\ln2$ | 0 | $-k\ln2$ | 0 |
| III 격벽 제거 | 0 | 0 | 0 | 0 |
| IV 소거 | 0 | $-k\ln2$ | $+k\ln2$ | 0 |
| **합계** | **0** | **0** | **0** | **0** |

**결론**: 완전한 사이클에서 $\Delta S_{\text{total}} = 0$ (가역 사이클). 순 일 이득:

$$W_{\text{순}} = W_{\text{추출}} - W_{\text{소거}} = kT\ln2 - kT\ln2 = 0$$

도깨비는 일을 추출했지만 소거에서 같은 일을 투입했다. **순 이득 없음. 제2법칙 회복.** $\square$

### 비가역 소거일 때

현실의 소거는 비가역이므로 $Q_{\text{소거}} > kT\ln2$:

$$W_{\text{순}} = kT\ln2 - Q_{\text{소거}} < 0$$

실제 사이클에서는 도깨비가 손해를 본다. $\Delta S_{\text{total}} > 0$. $\square$

### 도깨비의 패인 요약

$$\boxed{\text{기억을 지워야 사이클이 닫힌다} \quad \Rightarrow \quad Q_{\text{소거}} = kT\ln2 \quad \Rightarrow \quad W_{\text{순}} \leq 0}$$

비용이 측정이 아니라 소거에 있는 이유: **정보를 얻는 것은 가역, 정보를 버리는 것은 비가역.** $\square$

---

## 🧪 실험·관측 증거

**도요베 (2010) + 란다우어 소거 (베뤼 2012)의 통합**: 두 실험을 합치면 완전한 실라드-란다우어 사이클의 실험적 검증이 된다. 일 추출($kT\ln2$)과 소거 비용($kT\ln2$)이 각각 독립적으로 측정됐고, 두 값이 일치함을 확인했다.

**벤넷의 "가역 계산" 정리 (1982)**: 모든 고전 계산은 가역적으로 수행 가능하다 — 즉, 중간 계산 결과를 지우지 않고 유지하면 $kT\ln2$ 비용 없이 계산이 가능하다. 비용은 오직 쓸모없어진 중간 결과(쓰레기 비트)를 지울 때만 발생.

**에릭 루트 등 (Lutz & Ciliberto, Physics Today 2015)**: 실험 결과들의 종합 리뷰. 란다우어 한계 실험 검증의 역사와 현황. 현재 달성된 최저 에너지 소거(란다우어 한계의 $\sim 3$배)까지 소개.

**양자 맥락의 도깨비 (Cottet et al., PNAS 2017)**: 초전도 큐비트를 이용한 양자 실라드 엔진 구현. 1큐비트의 측정 정보로 최대 $kT\ln2$의 일을 추출하고, 큐비트 초기화(소거)에서 같은 에너지가 방출됨을 확인.

---

## 🔬 경계

**무한 메모리의 경우**: 무한 메모리를 허용하면 소거 없이 무한히 사이클을 반복할 수 있는가? 원리적으로 가능하지만, 메모리 자체가 무한한 정보를 담게 되고 결국 메모리도 "열조"가 돼 정보가 흐릿해진다. 무한 메모리를 가진 도깨비는 물리적으로 무한한 자원을 갖는 도깨비 — 이것은 단순히 외부 일을 투입하는 것과 등가다.

**양자 도깨비 (얽힘 활용)**: 얽힌 큐비트를 이용한 도깨비는 고전 $kT\ln2$ 이상을 뽑을 수 있는가? 현재 연구 결과: 얽힘 엔트로피를 포함한 일반화 란다우어 원리에서 등호는 여전히 $kT\ln2$/비트. 얽힘이 도깨비를 이기게 하지는 않는다.

**비평형 도깨비**: 계가 열조와 완전히 평형에 있지 않을 때, 야르진스키 등식을 이용한 일반화가 필요하다. 비평형 상황에서 도깨비는 여전히 제2법칙을 이길 수 없다 — 사가와-우에다의 일반화 제2법칙이 이를 보장한다 (→ Ch5-03).

**다수 도깨비**: 여러 도깨비가 협력하면? 각 도깨비가 독립적으로 측정하고 소거하면 비용은 도깨비 수에 비례해 증가한다. 협력이 비용을 줄일 수 있는지는 상호정보 $I$ 의 공유에 달려 있다.

---

## 🧬 횡단 원리

**정보 = 엔트로피의 역 (→ Ch3-01, Ch3-02)**: 맥스웰 도깨비 사이클의 정밀 분석에서 정보(메모리의 내용)와 기체 엔트로피가 정확한 반대 방향으로 변한다는 것이 드러났다. 정보 $I$비트 획득 → 기체 엔트로피 $-kI\ln2$ → 소거 → 환경 엔트로피 $+kI\ln2$. 정보와 엔트로피는 한 물리량의 두 얼굴이다.

**요동-소산 정리와의 구조 (→ Ch2-02)**: 도깨비 사이클에서 "정보 추출(일 뽑기)"과 "정보 소거(열 방출)"이 정확히 등가인 것은 요동-소산 정리에서 "요동(요동력)"과 "소산(마찰)"이 같은 강도를 가지는 것과 구조적으로 같다. $2\gamma kT$ = 요동 강도 = 소산 강도. $kT\ln2$ = 추출 일 = 소거 열.

**비가역성의 근원 (→ Ch4-04)**: 제2법칙은 정보 소거의 비가역성에서 나온다. 물리 법칙의 미시적 가역성(시간 역전 대칭)이 거시적 비가역성(제2법칙)으로 이어지는 경로가 정보 소거다.

---

## 🪜 창발

**L2 — 사가와-우에다 (→ Ch5-03)**: 도깨비의 패인을 일반화하면 사가와-우에다의 일반화 제2법칙이 된다:

$$\langle W_{\text{ext}} \rangle \leq -\Delta F + kT\,I$$

정보 이득 $I$가 추출 가능한 일을 올려주지만, 이 $I$를 소거하는 데 $kT\,I$가 필요하다. 순수 이득: $\leq 0$. $\square$

**L3 — 양자 정보 열역학 (→ Ch6-05)**: 양자 도깨비에서 폰 노이만 엔트로피 $S = -\text{Tr}\rho\ln\rho$가 도깨비의 메모리 엔트로피를 정의한다. 양자 소거 정리: 1큐비트 소거 → $kT\ln2$ 열. 구조 동일.

**L4 — 블랙홀과 정보 (→ Ch5-05)**: 호킹은 블랙홀이 증발할 때 정보가 손실된다고 주장했다. 란다우어 원리에 의하면 정보 손실은 열 발생을 수반한다 — 이것이 호킹 복사의 열역학적 해석이다. 블랙홀 정보 역설 = 우주 규모의 도깨비 문제 (→ L4 black-holes).

**L6 — it-from-bit (→ Ch7-04)**: 도깨비가 진 이유가 "정보는 물리다"의 가장 구체적 증거다. 정보($I$비트)가 에너지($kTI\ln2$)와 환전되고, 이 환율이 보편 상수 $kT$로 고정된다. 정보는 추상이 아니라 열역학의 화폐다 (→ L6 information-everywhere).

---

## 📐 예측·반증

**예측 1 (정량적)**: 완전한 실라드-란다우어 사이클(측정 → 팽창 → 소거)을 수행하는 장치에서 추출 일과 소거 비용이 정확히 $kT\ln2$로 일치해야 한다. 도요베(2010)와 베뤼(2012)를 합치면 이 예측이 각각 검증된다.

**예측 2**: 소거 없이 $n$사이클을 반복하면 메모리에 $n$비트가 쌓이고, 메모리 용량 $N$ 비트를 초과하면 도깨비가 멈춘다. 메모리 소거 없이 반복 가능한 최대 사이클 수 $= N$.

**예측 3 (반증 가능)**: 만약 어떤 장치가 (a) 1비트 정보를 이용해 $kT\ln2$ 이상의 일을 추출하고, (b) 사이클이 닫히며(메모리가 초기 상태로 복귀), (c) 외부에서 일을 투입하지 않는다면 — 제2법칙이 위반된다. 현재까지 그런 장치는 없다.

**예측 4 (AI Lab 관련 → Ch5-02)**: 인공지능 추론 과정에서 비가역 연산(활성화 함수, 드롭아웃, 어텐션의 소프트맥스)이 일어날 때마다 최소 $kT\ln2$의 열이 방출된다. 추론 연산 수를 세면 이론적 에너지 하한을 계산할 수 있다. 현재 AI 시스템은 이 하한의 $10^{10}$ 이상 배를 소비한다.

---

## 🤔 다음 질문

맥스웰의 도깨비가 진 이유를 이해했다. 이제 이 이해를 확장하자:

1. **계산의 열역학**: 모든 컴퓨터는 도깨비다. 비가역 게이트 = 정보 소거 = 란다우어 비용. 가역 계산으로 이 비용을 원리적으로 0으로 만들 수 있는가? (→ Ch5-01)

2. **되먹임 정보 엔진**: 도깨비를 일반화해 다입자, 연속 측정, 부분 정보 경우의 일반화 제2법칙은? (→ Ch5-03, Sagawa-Ueda)

3. **정보의 물리적 한계**: 유한한 공간·에너지에 저장 가능한 정보는 얼마인가 — 베켄슈타인 한계. (→ Ch5-05)

> **다음 챕터**: [계산의 열역학 →](../ch5-information-thermodynamics/01-thermodynamics-of-computation.md): 컴퓨터는 도깨비인가? 가역 계산의 에너지 하한과 현재 기술의 격차.

---

🧩 **Principle** — 도깨비가 진 이유: 사이클을 닫으려면 메모리를 지워야 하고, 란다우어 원리에 의해 1비트 소거는 $kT\ln2$의 열을 방출한다. 이 열이 등온 팽창으로 추출한 일 $kT\ln2$를 정확히 상쇄한다. 순 이득 없음 → 제2법칙 회복. 정보는 물리적 통화다: $1\text{ bit} = kT\ln2$.

🔬 **Boundary** — 무한 메모리 도깨비는 원리적으로 제2법칙을 잠시 우회하지만 물리적으로 불가능한 무한 자원을 필요로 한다. 양자 얽힘을 이용한 도깨비도 일반화 란다우어 원리에서 제2법칙을 이기지 못한다. 비평형 상황은 사가와-우에다 부등식으로 보장된다.

🪜 **Emergence** — 도깨비의 패인 $\to$ 사가와-우에다 일반화 제2법칙($W \leq -\Delta F + kTI$) $\to$ 양자 소거 정리 $\to$ 블랙홀 정보 역설(우주 규모 도깨비) $\to$ it-from-bit. "정보는 물리다"라는 명제가 란다우어-도깨비 논의에서 열역학적으로 확립되고, 위 레이어에서 우주론적으로 완성된다.

---

### 실험 1 — 완전한 실라드-란다우어 사이클 엔트로피 수지 추적

```python
"""
실험 1: 완전한 실라드-란다우어 사이클의 엔트로피 수지
각 단계별 기체/메모리/환경 엔트로피 변화를 추적하고
전체 사이클에서 제2법칙이 성립함을 확인
"""
import numpy as np
import matplotlib.pyplot as plt

kB = 1.0  # 볼츠만 상수 (자연 단위)
T = 1.0   # 온도

ln2 = np.log(2)
kT_ln2 = kB * T * ln2

print("=" * 70)
print("맥스웰의 도깨비 — 완전한 사이클 엔트로피 수지")
print("=" * 70)
print(f"kT = {kB*T:.2f},  kT ln2 = {kT_ln2:.4f}")
print()

# 각 단계의 엔트로피 변화 정의
stages = [
    {
        "name": "0. 초기 상태",
        "dS_gas": 0, "dS_mem": 0, "dS_env": 0,
        "comment": "기체(부피 V, 위치 불확실), 메모리|0⟩, 환경 T"
    },
    {
        "name": "I-a. 격벽 삽입 + 가역 측정",
        "dS_gas": 0, "dS_mem": 0, "dS_env": 0,
        "comment": "가역 해밀턴 상호작용 → 기체+메모리 얽힘 (엔트로피 불변)"
    },
    {
        "name": "I-b. 측정 결과 기록 (고전화)",
        "dS_gas": -ln2, "dS_mem": +ln2, "dS_env": 0,
        "comment": "도깨비가 결과 읽음: 기체위치 확정(-kln2), 메모리 정보 획득(+kln2)"
    },
    {
        "name": "II. 등온 팽창 (일 추출 W=kT ln2)",
        "dS_gas": +ln2, "dS_mem": 0, "dS_env": -ln2,
        "comment": f"기체 V/2→V (+k ln2), 열조에서 kT ln2 흡수 (환경 -k ln2)"
    },
    {
        "name": "III. 격벽 제거",
        "dS_gas": 0, "dS_mem": 0, "dS_env": 0,
        "comment": "등엔트로피 과정"
    },
    {
        "name": "IV. 메모리 소거 (란다우어 Q=kT ln2)",
        "dS_gas": 0, "dS_mem": -ln2, "dS_env": +ln2,
        "comment": f"메모리|L/R⟩→|0⟩: 소거 열 kT ln2 방출 (환경 +k ln2)"
    },
]

# 누적 엔트로피 추적
cum_gas, cum_mem, cum_env, cum_total = 0.0, 0.0, 0.0, 0.0
history = []

print(f"{'단계':<35} | {'ΔS_gas':>8} | {'ΔS_mem':>8} | {'ΔS_env':>8} | {'ΔS_tot':>8}")
print("-" * 80)

for stage in stages:
    cum_gas += stage["dS_gas"]
    cum_mem += stage["dS_mem"]
    cum_env += stage["dS_env"]
    dS_tot = stage["dS_gas"] + stage["dS_mem"] + stage["dS_env"]
    cum_total += dS_tot
    
    history.append({
        "cum_gas": cum_gas, "cum_mem": cum_mem,
        "cum_env": cum_env, "cum_total": cum_total
    })
    
    print(f"{stage['name']:<35} | {stage['dS_gas']:>8.4f} | {stage['dS_mem']:>8.4f} | "
          f"{stage['dS_env']:>8.4f} | {dS_tot:>8.4f}")
    print(f"  → {stage['comment']}")
    print()

print("-" * 80)
print(f"{'전체 합계':<35} | {cum_gas:>8.4f} | {cum_mem:>8.4f} | {cum_env:>8.4f} | {cum_total:>8.4f}")
print()

# 순 일 계산
W_extracted = kT_ln2
Q_erasure = kT_ln2
W_net = W_extracted - Q_erasure
print(f"추출 일 W_ext = kT ln2 = {W_extracted:.4f}")
print(f"소거 비용 Q_erase = kT ln2 = {Q_erasure:.4f}")
print(f"순 일 이득 W_net = W_ext - Q_erase = {W_net:.4f}")
print(f"제2법칙: ΔS_total = {cum_total:.4f} ≥ 0: {'✓' if cum_total >= -1e-10 else '✗'}")
print()
print("결론: 도깨비는 일을 추출하지만 소거에서 같은 양을 돌려준다.")
print("순 이득 = 0, 제2법칙 회복. 비용은 측정(0)이 아니라 소거(kT ln2)에 있었다.")

# 시각화: 엔트로피 수지 스택 차트
stage_names = [s["name"].split(". ")[1] for s in stages[1:]]
dS_gas = [s["dS_gas"] for s in stages[1:]]
dS_mem = [s["dS_mem"] for s in stages[1:]]
dS_env = [s["dS_env"] for s in stages[1:]]

fig, axes = plt.subplots(1, 2, figsize=(14, 5))

x = np.arange(len(stage_names))
width = 0.25

ax = axes[0]
bars1 = ax.bar(x - width, dS_gas, width, label='기체 $\\Delta S_{gas}$', color='steelblue', alpha=0.8)
bars2 = ax.bar(x, dS_mem, width, label='메모리 $\\Delta S_{mem}$', color='coral', alpha=0.8)
bars3 = ax.bar(x + width, dS_env, width, label='환경 $\\Delta S_{env}$', color='green', alpha=0.8)

ax.axhline(0, color='black', lw=0.8)
ax.axhline(ln2, color='red', ls='--', lw=1.5, alpha=0.5, label=f'$\\ln2 = {ln2:.3f}$')
ax.axhline(-ln2, color='red', ls='--', lw=1.5, alpha=0.5)
ax.set_xticks(x)
ax.set_xticklabels([f'단계 {s}' for s in ['I-a', 'I-b', 'II', 'III', 'IV']], fontsize=9)
ax.set_ylabel('엔트로피 변화 ($k$ 단위)')
ax.set_title('실라드-란다우어 사이클\n단계별 엔트로피 수지')
ax.legend(fontsize=9)
ax.set_ylim(-1.2, 1.2)
ax.grid(True, alpha=0.3, axis='y')

# 누적 엔트로피
ax2 = axes[1]
stages_for_plot = ['초기', 'I-a', 'I-b', 'II', 'III', 'IV']
cum_g = [0] + [h["cum_gas"] for h in history]
cum_m = [0] + [h["cum_mem"] for h in history]
cum_e = [0] + [h["cum_env"] for h in history]
cum_t = [0] + [h["cum_total"] for h in history]

ax2.plot(cum_g, 'b-o', lw=2, label='기체 (누적)', markersize=7)
ax2.plot(cum_m, 'r-s', lw=2, label='메모리 (누적)', markersize=7)
ax2.plot(cum_e, 'g-^', lw=2, label='환경 (누적)', markersize=7)
ax2.plot(cum_t, 'k--D', lw=2.5, label='합계 (누적)', markersize=7)
ax2.set_xticks(range(len(stages_for_plot)))
ax2.set_xticklabels(stages_for_plot, fontsize=9)
ax2.set_ylabel('누적 엔트로피 변화 ($k$ 단위)')
ax2.set_title('실라드-란다우어 사이클 누적 엔트로피\n(전 단계 완료 후 모두 0으로 복귀)')
ax2.legend(fontsize=9)
ax2.axhline(0, color='gray', ls=':', lw=1)
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('demon_cycle_entropy.png', dpi=120, bbox_inches='tight')
plt.show()
```

### 실험 2 — 메모리 누적과 소거 불가 피할 수 없음 시뮬레이션

```python
"""
실험 2: 메모리 용량 한계와 사이클 중단 시뮬레이션
- 유한 메모리를 가진 도깨비가 소거 없이 반복
- 메모리가 가득 차면 멈추는 지점 추적
- 소거를 포함할 때 vs 없을 때 비교
"""
import numpy as np
import matplotlib.pyplot as plt

kT = 1.0
ln2 = np.log(2)
W_per_cycle = kT * ln2  # 사이클당 추출 일

def demon_with_finite_memory(memory_bits, n_max_cycles, erase=True, seed=42):
    """
    유한 메모리 도깨비 시뮬레이션
    - erase=True: 소거 포함 (란다우어 비용 지불)
    - erase=False: 소거 없이 진행 (메모리 가득 차면 멈춤)
    """
    rng = np.random.default_rng(seed)
    memory_used = 0
    total_work = 0.0
    total_erasure_cost = 0.0
    
    work_history = [0.0]
    net_work_history = [0.0]
    memory_history = [0]
    
    cycles_completed = 0
    
    for cycle in range(n_max_cycles):
        # 측정: 1비트 필요
        if memory_used >= memory_bits:
            if not erase:
                # 메모리 가득 참 → 멈춤
                break
            else:
                # 소거: 한 비트 소거, 란다우어 비용 지불
                erasure_cost = kT * ln2
                total_erasure_cost += erasure_cost
                memory_used -= 1
        
        # 1비트 측정: 분자 위치
        molecule_left = rng.random() < 0.5
        memory_used += 1
        
        # 등온 팽창: 일 추출
        work = kT * ln2
        total_work += work
        
        cycles_completed += 1
        work_history.append(total_work)
        net_work_history.append(total_work - total_erasure_cost)
        memory_history.append(memory_used)
    
    # 남은 메모리 소거 (사이클 종료 후)
    if erase and memory_used > 0:
        final_erasure = memory_used * kT * ln2
        total_erasure_cost += final_erasure
    
    return {
        'cycles': cycles_completed,
        'total_work': total_work,
        'total_erasure': total_erasure_cost,
        'net_work': total_work - total_erasure_cost,
        'work_history': work_history,
        'net_work_history': net_work_history,
        'memory_history': memory_history
    }

memory_bits = 10
n_cycles = 50

result_with_erase = demon_with_finite_memory(memory_bits, n_cycles, erase=True)
result_no_erase = demon_with_finite_memory(memory_bits, n_cycles, erase=False)

print("=" * 65)
print("유한 메모리 도깨비 시뮬레이션")
print("=" * 65)
print(f"메모리 용량: {memory_bits} bits")
print(f"최대 시도 사이클: {n_cycles}")
print()
print("[소거 포함 (란다우어 비용 지불)]")
print(f"  완료 사이클: {result_with_erase['cycles']}")
print(f"  추출 일: {result_with_erase['total_work']:.4f} kT")
print(f"  소거 비용: {result_with_erase['total_erasure']:.4f} kT")
print(f"  순 일 이득: {result_with_erase['net_work']:.4f} kT")
print(f"  사이클당 순 이득: {result_with_erase['net_work']/max(result_with_erase['cycles'],1):.4f} kT")

print()
print("[소거 없음 (메모리 가득 차면 멈춤)]")
print(f"  완료 사이클: {result_no_erase['cycles']} (메모리 용량 = {memory_bits} bits에서 멈춤)")
print(f"  추출 일: {result_no_erase['total_work']:.4f} kT")
print(f"  소거 비용: 0 (소거 안 함)")
print(f"  표면적 순 이득: {result_no_erase['net_work']:.4f} kT")
print(f"  → 하지만 메모리 엔트로피 증가 = {memory_bits * ln2:.4f} kT 이므로 실제 이득 = 0!")

# 시각화
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# 왼쪽: 소거 포함 vs 없음 비교
ax = axes[0]
cycles_e = range(len(result_with_erase['net_work_history']))
cycles_ne = range(len(result_no_erase['net_work_history']))

ax.plot(list(cycles_e), result_with_erase['work_history'][:len(cycles_e)],
        'b--', lw=1.5, alpha=0.7, label='추출 일 (소거 포함)')
ax.plot(list(cycles_e), result_with_erase['net_work_history'],
        'b-', lw=2.5, label='순 이득 (소거 포함)')
ax.plot(list(cycles_ne), result_no_erase['work_history'][:len(cycles_ne)],
        'r--', lw=1.5, alpha=0.7, label='추출 일 (소거 없음)')
ax.plot(list(cycles_ne), result_no_erase['net_work_history'],
        'r-', lw=2.5, label='표면적 이득 (소거 없음)')
ax.axhline(0, color='gray', ls=':', lw=1)
ax.axvline(memory_bits, color='orange', ls='--', lw=2,
           label=f'메모리 한계 ({memory_bits} 사이클)')
ax.set_xlabel('사이클 수')
ax.set_ylabel('일 ($kT$ 단위)')
ax.set_title('유한 메모리 도깨비\n소거 포함 vs 소거 없음')
ax.legend(fontsize=9)
ax.grid(True, alpha=0.3)

# 오른쪽: 메모리 사용량과 엔트로피 부채
ax2 = axes[1]
ax2.plot(list(cycles_e), result_with_erase['memory_history'],
         'b-', lw=2, label='메모리 사용량 (소거 포함)')
ax2.plot(list(cycles_ne), result_no_erase['memory_history'],
         'r-', lw=2, label='메모리 사용량 (소거 없음)')
ax2.axhline(memory_bits, color='orange', ls='--', lw=2, label=f'메모리 한계 {memory_bits}')

# 메모리 엔트로피 부채 (소거 없음)
entropy_debt = [m * ln2 for m in result_no_erase['memory_history']]
ax2_twin = ax2.twinx()
ax2_twin.plot(list(cycles_ne), entropy_debt, 'r:', lw=2, alpha=0.7,
              label='메모리 엔트로피 부채 ($k$)')
ax2_twin.set_ylabel('엔트로피 부채 ($k$ 단위)', color='red')
ax2_twin.tick_params(axis='y', labelcolor='red')

ax2.set_xlabel('사이클 수')
ax2.set_ylabel('메모리 사용량 (비트)')
ax2.set_title('메모리 누적과 엔트로피 부채\n소거 없이는 메모리가 가득 참')
ax2.legend(fontsize=9, loc='upper left')
ax2_twin.legend(fontsize=9, loc='lower right')
ax2.grid(True, alpha=0.3)

plt.tight_layout()
plt.savefig('demon_memory_limit.png', dpi=120, bbox_inches='tight')
plt.show()

print(f"\n핵심 결론:")
print(f"소거 없음: {memory_bits}번 후 도깨비 멈춤. 표면적 이득 {memory_bits * kT * ln2:.3f} kT.")
print(f"하지만 메모리 엔트로피 부채 = {memory_bits * ln2:.3f} k = {memory_bits * kT * ln2:.3f} kT.")
print(f"실제 순 이득 = 0. 제2법칙 회복!")
```

### 실험 3 — 정보와 일의 환율 $1\text{ bit} = kT\ln2$ 통합 확인

```python
"""
실험 3: 다양한 온도에서 1비트 = kT ln2 환율 확인
+ 실라드 추출 일과 란다우어 소거 비용의 등가성
"""
import numpy as np

kB = 1.380649e-23  # SI 단위 볼츠만 상수

print("=" * 70)
print("정보-에너지 환율: 1 bit = kT ln2")
print("=" * 70)
print()
print(f"{'온도 (K)':>12} | {'kT (J)':>12} | {'kT ln2 (J)':>14} | {'kT ln2 (eV)':>14} | {'kT ln2 (meV)':>14}")
print("-" * 75)

temperatures = [0.01, 0.3, 4.2, 77, 300, 1000]
for T in temperatures:
    kT = kB * T
    kT_ln2 = kT * np.log(2)
    kT_ln2_eV = kT_ln2 / 1.602e-19
    print(f"{T:>12.3f} | {kT:>12.4e} | {kT_ln2:>14.4e} | {kT_ln2_eV:>14.6f} | {kT_ln2_eV*1000:>14.4f}")

print()
print("실용적 함의 (상온 T=300K):")
kT_room = kB * 300
kT_ln2_room = kT_room * np.log(2)
print(f"  란다우어 한계: kT ln2 = {kT_ln2_room:.4e} J = {kT_ln2_room/1.602e-19*1000:.4f} meV")

# 비교: 현재 기술의 에너지 소비
operations = {
    "현대 CMOS 게이트 (2024)": 1e-15,
    "최첨단 실험 칩 (2023)": 1e-17,
    "ATP 가수분해 (생물학적 게이트)": 1e-20,
    "란다우어 한계 (300K)": kT_ln2_room,
}

print(f"\n{'연산 단위':<35} | {'에너지 (J)':>12} | {'란다우어 배수':>14}")
print("-" * 68)
for name, E in operations.items():
    ratio = E / kT_ln2_room
    print(f"{name:<35} | {E:>12.4e} | {ratio:>14.2e}")

print()
print(f"결론: 현재 기술은 란다우어 한계에서 10^4 ~ 10^6 배 떨어져 있다.")
print(f"정보-에너지 환율 1 bit = kT ln2는 컴퓨팅 에너지의 궁극적 하한이다.")
```

---

## 📝 연습문제

**[기초] 문제 1**: 완전한 실라드-란다우어 사이클의 각 단계에서 엔트로피 수지를 표로 정리하라. (a) 아래 표를 완성하라:

| 단계 | $\Delta S_{\text{gas}}$ | $\Delta S_{\text{mem}}$ | $\Delta S_{\text{env}}$ | $\Delta S_{\text{total}}$ |
|------|-----|-----|-----|-----|
| 격벽 삽입 + 측정 | ? | ? | ? | ? |
| 등온 팽창 (W 추출) | ? | ? | ? | ? |
| 격벽 제거 | ? | ? | ? | ? |
| 메모리 소거 | ? | ? | ? | ? |
| **합계** | **?** | **?** | **?** | **?** |

(b) 순 일 이득 $W_{\text{net}} = W_{\text{추출}} - Q_{\text{소거}}$를 계산하라. (c) "도깨비가 졌다"는 말의 열역학적 의미를 정확히 서술하라.

<details>
<summary>풀이</summary>

**(a) 엔트로피 수지**:

| 단계 | $\Delta S_{\text{gas}}$ | $\Delta S_{\text{mem}}$ | $\Delta S_{\text{env}}$ | $\Delta S_{\text{total}}$ |
|------|-----|-----|-----|-----|
| 격벽 삽입 + 측정 | $-k\ln2$ | $+k\ln2$ | $0$ | $0$ |
| 등온 팽창 | $+k\ln2$ | $0$ | $-k\ln2$ | $0$ |
| 격벽 제거 | $0$ | $0$ | $0$ | $0$ |
| 메모리 소거 | $0$ | $-k\ln2$ | $+k\ln2$ | $0$ |
| **합계** | **0** | **0** | **0** | **0** |

(측정 단계를 더 세분화해 "격벽 삽입"과 "측정"을 분리하면 각 단계 $\Delta S = 0$로 더 명확해짐)

**(b)** $W_{\text{net}} = kT\ln2 - kT\ln2 = 0$.

**(c)** "도깨비가 졌다"는 것은 완전한 사이클에서 순 일 이득이 0이라는 것. 즉, 도깨비는 정보를 이용해 일을 추출할 수 있지만, 사이클을 완성하기 위해 기억을 지우는 데 같은 양의 일(또는 에너지)이 필요하다. 제2법칙 $\Delta S_{\text{total}} \geq 0$은 사이클 전체에서 성립한다.
</details>

---

**[심화] 문제 2**: 도깨비가 측정 결과를 잊지 않고 누적하는 경우를 분석하라. (a) $N$번의 사이클 후 도깨비의 메모리는 $N$비트를 저장한다. 메모리 엔트로피는 얼마인가? (b) 이 $N$비트를 소거하지 않은 채 추출한 "순 일"은 $NkT\ln2$지만, 메모리에 저장된 정보의 자유 에너지가 $NkT\ln2$임을 보여라. (c) 메모리를 소거할 때 방출하는 총 열을 계산하고, 이것이 추출한 일과 정확히 같음을 보여라. (d) 이 분석에서 "정보는 자유 에너지다"라는 명제가 어떻게 나타나는지 설명하라.

<details>
<summary>풀이</summary>

**(a)** $N$비트 메모리 엔트로피: 각 비트가 $L$ 또는 $R$의 결과를 기록하므로, $S_{\text{mem}} = Nk\ln2$.

**(b)** 메모리의 자유 에너지: 메모리 비트 하나가 ($L$ 또는 $R$) 중 하나로 확정 상태에 있다고 하자. 이 1비트를 지우면(확정 상태 → 불확실) 란다우어 비용 $kT\ln2$. 반대로, 이 1비트를 이용해 실라드 엔진을 돌리면 $kT\ln2$의 일을 뽑을 수 있다. 따라서 1비트 정보의 자유 에너지 가치 = $kT\ln2$. $N$비트: 자유 에너지 $\Delta F_{\text{mem}} = NkT\ln2$.

**(c)** $N$비트 소거 비용: $Q_{\text{erase}} = NkT\ln2 = W_{\text{추출}}$. 정확히 같다. $\square$

**(d)** "정보는 자유 에너지": 도깨비가 $N$비트의 정보를 축적하는 것은 자유 에너지 $NkT\ln2$를 저장하는 것과 같다. 정보를 이용해 일을 뽑고($+NkT\ln2$), 정보를 소거해 자유 에너지를 방출($-NkT\ln2$). 정보는 자유 에너지의 한 형태다. 이것이 "정보는 물리다"의 가장 구체적 의미다.
</details>

---

**[논문 비평] 문제 3**: 찰스 베넷의 1982년 논문 "The Thermodynamics of Computation"과 에두아르도 롤단 등의 2014년 Nature Physics 논문 "Universal features in the energetics of symmetry breaking"을 비교하라. (a) 벤넷이 "가역 계산으로 란다우어 비용을 0으로 만들 수 있다"고 주장할 때, 그 대가로 무엇이 늘어나는지 설명하라. (b) 롤단 등의 실험이 "최적 소거 프로토콜"을 찾는 데 어떻게 기여했는지 설명하라. (c) "도깨비가 진 이유 = 정보가 물리다"라는 명제를 AI와 컴퓨팅의 에너지 효율 문제에 어떻게 적용할 수 있는지 논하라. 현재 AI 시스템의 에너지 소비와 란다우어 한계의 격차를 추정하고 그 함의를 논하라.

<details>
<summary>풀이</summary>

**(a) 가역 계산의 대가**: 벤넷의 주장: 모든 계산을 가역 게이트(Toffoli, Fredkin 등)로 구현하면 중간 과정에서 비트 소거가 없으므로 란다우어 비용이 0이다. 대가: 중간 계산 결과(쓰레기 비트)를 모두 보관해야 한다. $N$단계 계산에 $O(N)$ 추가 메모리가 필요. 이 쓰레기 비트를 소거하는 순간 비용이 발생 — 단지 비용을 미루는 것이지 없애는 것이 아니다.

**(b) 최적 소거 프로토콜**: 롤단 등은 이중우물에서 최적 소거 프로토콜(장벽 낮추기 → 기울이기 → 장벽 복원의 최적 속도)을 찾아 란다우어 한계에 가장 가깝게 도달하는 방법을 실험적으로 탐구했다. 이를 통해 소거 속도와 에너지 비용의 정확한 관계를 규명했고, 느린 프로토콜(준정적)이 한계에 수렴함을 정량화했다.

**(c) AI와 컴퓨팅의 함의**:
- GPT-4 추론 하나: $\sim\mu$J 소비. 란다우어 한계(상온): $kT\ln2 \approx 2.87 \times 10^{-21}$ J/비트.
- GPT-4 추론에 포함된 비가역 연산 수 추정: $\sim 10^{12}$회. 란다우어 한계 총 에너지: $\sim 10^{12} \times 2.87 \times 10^{-21} \approx 2.87 \times 10^{-9}$ J = 2.87 nJ.
- 실제 소비: $\sim\mu$J. 란다우어 한계 대비 $\sim 10^5$배 초과.
- 함의: (1) 에너지 효율 개선의 이론적 여지가 $10^5$배 있다. (2) 가역 AI 계산(양자 컴퓨팅 활용)으로 에너지를 근본적으로 줄일 수 있다. (3) 그러나 현재 기술 한계(냉각, 오류 수정 등)가 실용적 한계를 결정한다. 란다우어 한계는 물리적 하한이지 가까운 미래의 공학적 목표는 아니다.
</details>

---

<div align="center">

[◀ 이전: 란다우어 원리](./04-landauer-principle.md) · [📚 README](../README.md) · [다음: 계산의 열역학 ▶](../ch5-information-thermodynamics/01-thermodynamics-of-computation.md)

</div>
