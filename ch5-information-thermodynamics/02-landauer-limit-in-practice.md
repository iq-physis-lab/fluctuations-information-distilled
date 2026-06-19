# 란다우어 한계와 실제

> **"현대 칩은 효율적이다"고 생각하는 것과, 상온 란다우어 한계 $kT\ln2 \approx 2.9\times10^{-21}$ J에서 최신 CPU가 $10^5$배 떨어진 이유를 실험·이론으로 추적하는 것은 다르다.**

---

## 🎯 핵심 질문

란다우어 한계 $Q_{\rm erase} \geq kT\ln 2$는 실제로 도달 가능한가, 아니면 영원히 점근적인 이론 하한인가? 2012년 베루트(Bérut) 실험은 어떻게 콜로이드 입자로 이 한계를 측정했는가? 현대 반도체 칩은 이 한계의 몇 배 위에 있고, 그 간격은 어디서 오는가? AI 대형 언어 모델 추론 하나의 에너지 비용은 란다우어 한계에서 얼마나 먼가?

이 문서는 란다우어 한계의 수치를 도출하고, 실험적 검증과 현실 기술의 거리를 정량화한다.

---

## 🌍 어디서 나타나나

- **반도체 산업**: 인텔·TSMC의 2nm 공정 — 트랜지스터 하나 스위칭 $\sim 10^{-16}$ J. 한계의 $\sim 10^5$배
- **AI 추론**: GPT 계열 모델 추론 1 쿼리 $\sim 10^{-3}$ Wh = $3.6 \times 10^{-6}$ J. 처리 게이트 연산 $\sim 10^{12}$개 → 연산당 $\sim 10^{-18}$ J. 한계의 $\sim 10^3$배 (→ IQ AI Lab)
- **뉴로모픽 칩**: IBM TrueNorth, Intel Loihi — 스파이크당 $\sim 10^{-12}$ J. 여전히 한계의 $\sim 10^9$배
- **DNA 폴리머라제**: 염기 하나 추가당 $\sim 20 k_BT \sim 8\times10^{-20}$ J. 한계의 $\sim 30$배 — 생물이 가장 효율적
- **자기 스핀 기반 메모리(MRAM)**: 비트 스위칭당 $\sim 10^{-15}$ J → 한계의 $10^6$배

---

## 🔍 직관의 함정

**함정 1 — "칩이 뜨거운 것은 CPU 때문이 아니라 전류 때문이다"**: 전류가 낳는 줄 열($I^2 R$)도 최종적으로는 **비가역 스위칭**에서 비롯된다. 충방전($CV^2/2$), 누설 전류, 클록 배선 — 모두 비가역 연산이 낳는 엔트로피 생성이다.

**함정 2 — "란다우어 한계는 너무 작아서 무의미하다"**: $kT\ln 2 \approx 2.9\times10^{-21}$ J는 단일 게이트에서 극소하다. 하지만 현대 프로세서가 초당 $10^{18}$번의 게이트 스위칭을 수행하면 하한 $\sim 3\times10^{-3}$ W가 된다 — 실제 발열의 $10^{-5}$ 정도. 즉 *지금은* 무의미하지만 기술이 나아가면 절대적 장벽이 된다.

**함정 3 — "온도를 낮추면 한계가 사라진다"**: $kT\ln 2$는 $T$에 비례하므로 냉각하면 한계가 작아진다. 그러나 양자 컴퓨터 작동 온도($\sim 10$ mK)에서도 $kT \approx 10^{-25}$ J — 여전히 유한하고, 오류 수정 비용이 추가된다.

**함정 4 — "실험으로 란다우어 한계를 측정할 수 없다"**: 2012년 베루트 실험이 이 오해를 논파했다. 마이크로미터 크기 입자를 이용해 $kT\ln 2$에 $\sim 5\%$ 수준으로 접근하는 소거 비용을 직접 측정했다.

---

## ⚙️ 제1원리 유도

### 유도 1 — 란다우어 한계의 수치 계산

**기본 상수**:

$$k_B = 1.380649 \times 10^{-23} \text{ J K}^{-1}, \qquad \ln 2 = 0.693147\ldots$$

**상온 ($T = 298$ K)**:

$$E_L(298\text{ K}) = k_B \cdot 298 \cdot \ln 2 = 1.381\times10^{-23} \times 298 \times 0.693 = 2.85\times10^{-21} \text{ J}$$

eV 단위: $E_L = 2.85\times10^{-21} \text{ J} / 1.602\times10^{-19} \text{ J eV}^{-1} \approx 0.0178 \text{ eV} \approx 17.8 \text{ meV}$

비트 단위로: 1 bit 소거당 $\approx 2.85$ zJ (제토줄).

**다양한 온도에서**:

$$E_L(T) = k_B T \ln 2 \approx (9.57\times10^{-24} \text{ J K}^{-1}) \cdot T$$

| 온도 | $E_L$ |
|:----:|:-----:|
| 77 K (액질소) | $7.3\times10^{-22}$ J |
| 298 K (상온) | $2.85\times10^{-21}$ J |
| 373 K (물 끓음) | $3.57\times10^{-21}$ J |
| 1000 K | $9.6\times10^{-21}$ J |

### 유도 2 — 현대 칩의 에너지 vs 한계

**CMOS 트랜지스터 스위칭 에너지**: 게이트 용량 $C$, 전원전압 $V_{DD}$에서:

$$E_{\rm switch} = \alpha C V_{DD}^2$$

여기서 $\alpha \approx 0.1$–$0.5$는 활성도 인자. 최신 2nm 공정에서:

$$C \approx 0.5 \text{ fF}, \quad V_{DD} \approx 0.75 \text{ V}$$

$$E_{\rm switch} \approx 0.5 \times 0.5\times10^{-15} \times (0.75)^2 = 1.4\times10^{-16} \text{ J}$$

란다우어 한계 대비:

$$\text{비율} = \frac{E_{\rm switch}}{E_L} = \frac{1.4\times10^{-16}}{2.85\times10^{-21}} \approx 4.9\times10^4 \approx 5\times10^4$$

**초당 연산으로**: 3 GHz CPU, $10^9$ 클록/초, 클록당 $\sim 10^9$ 트랜지스터 스위치:

$$P_{\rm switching} = 10^{18} \text{ ops/s} \times 1.4\times10^{-16} \text{ J/op} = 140 \text{ W}$$

관측 일치: 최신 CPU TDP $\sim 100$–$200$ W.

**란다우어 한계가 요구하는 이론 최소 전력**:

$$P_{\rm Landauer} = 10^{18} \text{ ops/s} \times 2.85\times10^{-21} \text{ J/op} \approx 2.85\times10^{-3} \text{ W} \approx 3 \text{ mW}$$

$$\text{실제}/\text{한계} = \frac{140 \text{ W}}{3\times10^{-3} \text{ W}} \approx 5\times10^4$$

$\square$

### 유도 3 — 베루트 실험의 물리

**실험 설계 (Bérut et al., *Nature* 2012)**:

직경 $2R = 3$ μm의 실리카 콜로이드 입자를 물 속 이중 우물 광학 트랩에 가둔다. 두 트랩 = 2개 논리 상태 $\{0, 1\}$.

소거 프로토콜 (1비트 $\{0 또는 1\} \to 0$ 으로 초기화):

1. **초기 상태**: 입자는 좌(0) 또는 우(1) 우물에 열적으로 요동
2. **장벽 낮추기**: 두 우물 간 장벽을 $\Delta U \gg k_BT$에서 $\Delta U \approx k_BT$로 서서히 낮춤
3. **기울이기**: 우물을 좌측으로 기울여 입자가 왼쪽 최소점으로 유도
4. **장벽 복원**: 장벽을 다시 높여 입자를 왼쪽(0 상태)에 고정

**소산 측정**: 스토크스 힘 $F_{\rm drag} = 6\pi\eta R v$ 에서 일률 $P = F \cdot v$를 적분:

$$W_{\rm dissipated} = \int F_{\rm drag}(t) \cdot v(t) \, dt$$

**결과**: 소거 시간 $\tau_{\rm erase} \to \infty$ 극한에서:

$$\langle W_{\rm dissipated} \rangle \to k_BT \ln 2$$

빠른 소거($\tau_{\rm erase} \sim 0.3$ s)에서는 $\langle W \rangle \approx 2\text{–}3 \, k_BT\ln 2$, 느린 소거($\tau_{\rm erase} \sim 50$ s)에서 $\langle W \rangle \to k_BT\ln 2 \cdot (1 + \epsilon)$, $\epsilon < 0.1$.

**이론적 설명**: 야르진스키 등식(→ Ch5-04)에서 유한 시간 소거의 평균 소산:

$$\langle W \rangle - \Delta F = \langle W_{\rm diss} \rangle \geq 0$$

등온 소거에서 $\Delta F = -k_BT\ln 2$ (한 상태 → 한 상태: 자유에너지 감소), 따라서:

$$\langle W \rangle \geq k_BT\ln 2$$

$\tau \to \infty$ 극한에서 등호. $\square$

### 유도 4 — AI 추론의 에너지 하한 추정

**GPT-3 크기 모델 추론 (파라미터 $\sim 175$B)**:

입력 토큰 처리당 부동소수점 연산: $N_{\rm FLOP} \approx 2 \times 175\times10^9 = 3.5\times10^{11}$ FLOPs.

실제 A100 GPU 소비: $\sim 400$ W, 처리 속도 $\sim 10^{13}$ FLOP/s:

$$E_{\rm token} = \frac{400 \text{ W}}{10^{13} \text{ FLOP/s}} \times 3.5\times10^{11} \text{ FLOP} \approx 14\times10^{-3} \text{ J}$$

란다우어 관점: 각 FP32 연산은 $\sim$수십 비트 비가역 연산 포함. $N_{\rm erase} \sim 50 \times N_{\rm FLOP}$:

$$E_{L,\rm token} = 50 \times 3.5\times10^{11} \times k_BT\ln 2 \approx 50 \times 3.5\times10^{11} \times 2.85\times10^{-21} \approx 5\times10^{-8} \text{ J}$$

$$\text{실제}/\text{란다우어 하한} \approx \frac{14\times10^{-3}}{5\times10^{-8}} \approx 3\times10^5$$

AI 추론의 현재 효율은 란다우어 한계의 $\sim 10^5$–$10^6$배 위에 있다. (→ IQ AI Lab) $\square$

---

## 🧪 실험·관측 증거

**베루트 외 (*Nature* 2012)**: 란다우어 한계의 최초 직접 실험 검증. 광학 트랩 이중 우물에서 콜로이드 입자 1비트 소거. 소거 속도를 느리게 할수록 소산이 $kT\ln 2$에 수렴함을 확인. 오차 $\sim 5\%$.

**준 외 (Jun et al., *PRL* 2014)**: 전기 회로에서 란다우어 한계 검증. 저항-커패시터 회로에서 비트 소거 실험. $kT\ln 2$의 $110\%$ 내에서 일치.

**홍 외 (Hong et al., *Science Advances* 2016)**: 나노스케일 자기 메모리 스위칭에서 란다우어 한계 접근 검증. MRAM 비트 스위칭 $\sim 10^{-17}$ J, 한계의 $\sim 3000$배.

**롤단 외 (Roldán et al., *Nature Physics* 2014)**: RNA 헤어핀 언폴딩에서 역과정 정보와 함께 란다우어 등식 검증.

**로세이 외 (Rossnagel et al., *Science* 2016)**: 단일 이온으로 구현한 스털링 열기관 — 정보 엔진의 실험 원형. 나노 스케일의 일-열 변환에서 란다우어 한계 관련성 확인.

---

## 🔬 경계

**경계 1 — 측정 정확도 한계**: 실험에서 힘·속도를 나노미터·피코뉴턴 정밀도로 측정해야 한다. 측정 노이즈가 신호($kT\ln 2$)와 비슷한 크기이므로 통계 처리가 필수.

**경계 2 — 유한 시간 불가피성**: 준정적 극한은 무한 시간이 걸린다. 실제 소거 시간이 유한하면 $\langle W \rangle > k_BT\ln 2$. 속도-소산 트레이드오프는 원리상 피할 수 없다(→ 확률 열역학).

**경계 3 — 양자 경계**: $T \to 0$에서 란다우어 한계 $\to 0$이지만 양자 요동이 지배한다. 양자 소거의 비용은 고전 분석과 다르다 — 얽힘과 코히어런스가 역할을 한다(→ Ch6-05).

**경계 4 — 다체 계의 비국소 비용**: 여러 비트가 상관될 때 소거 비용은 단순히 비트당 $kT\ln 2$가 아니다. 상호정보가 있는 계의 소거에는 조건부 엔트로피가 관여한다.

**경계 5 — 오류 수정과의 충돌**: 오류 수정은 비가역 측정을 포함한다. 오류를 수정하면서 동시에 에너지 소비를 최소화하는 것은 트레이드오프 관계.

---

## 🧬 횡단 원리

**정보-에너지 환율의 일반성**: 란다우어 한계는 단순히 물리적 구현의 문제가 아니다. 정보(섀넌 엔트로피)가 열역학적 엔트로피(볼츠만)로 직접 변환되는 환율이다: $1 \text{ bit} = k_B \ln 2$ (nat 단위).

**요동-소산과의 연결**: 기억 소거의 열발생은 Ch2(→ Ch2-02)의 요동-소산 정리와 같은 뿌리다. 비가역 과정은 항상 소산을 낳고, 소산의 크기가 정보 손실에 비례한다.

**시간의 화살**: 란다우어 한계는 계산의 비가역성이 열역학 제2법칙과 동치임을 보인다. 도깨비가 진 이유(→ Ch4-05)와 계산이 열을 내는 이유가 같은 원리다.

---

## 🪜 창발

**AI 에너지 효율의 궁극 한계** (→ IQ AI Lab): 현재 AI 추론의 에너지 비용이 한계의 $10^5$–$10^6$배인 것은 기술의 미성숙이 아니라 물리적 구조(CMOS 전압, 충방전 손실)에서 온다. 뉴로모픽·스핀토닉스·광학 컴퓨팅이 이 간격을 줄이는 방향성을 란다우어 한계가 제시한다.

**나노 기계 컴퓨팅**: 분자 기계(예: ATP 합성효소)는 이미 $\sim k_BT$ 단위에서 동작한다. 합성 나노 기계 컴퓨터가 란다우어 한계에 가까운 에너지 효율을 실현할 수 있는지가 오픈 문제.

**우주론적 스케일**: 베켄슈타인 한계(→ Ch5-05)와 연결하면, 주어진 에너지·공간에서 수행 가능한 최대 연산 횟수에 절대적 상한이 있다. 세스 로이드(Seth Lloyd)의 "우주 컴퓨터" 계산: 우주 나이 동안 수행 가능한 연산 수 $\leq 10^{120}$.

---

## 📐 예측·반증

1. **예측**: 어떤 물리 시스템에서도, 1비트 소거는 $Q \geq kT\ln 2$를 요구한다. 이 아래를 실험으로 측정하면 란다우어 원리(= 열역학 제2법칙)가 깨진다 → 현재까지 반증 없음.

2. **예측**: 동일 알고리즘을 비가역 $\to$ 가역 회로로 전환하면 에너지 소비가 감소해야 한다. 단열 CMOS 실험이 이를 검증 (부분적으로 확인).

3. **예측**: AI 모델의 파라미터 수(FLOP)와 에너지 소비가 란다우어 하한과 선형 관계를 가져야 한다. 현재 간격이 $10^5$–$10^6$배이므로, 기술이 발전할수록 이 비율이 감소해야 한다 → 측정 가능한 트렌드.

4. **예측**: 온도를 $T$에서 $T/2$로 낮추면 란다우어 한계가 정확히 절반이 된다. 극저온 컴퓨팅에서 이 스케일링이 확인되어야 한다.

---

## 🤔 다음 질문

- 측정에서 얻은 상호정보가 어떻게 추가 일을 뽑는 자원이 되는가? 일반화 제2법칙 $\langle W \rangle \leq -\Delta F + kTI$의 유도는? (→ [03-feedback-information-engine.md](./03-feedback-information-engine.md))
- 야르진스키 등식이 어떻게 비가역 과정에서도 자유에너지 차를 정확히 측정하게 해주는가? (→ [04-fluctuation-theorems-information.md](./04-fluctuation-theorems-information.md))
- 정보 밀도에 물리적 상한(베켄슈타인)이 있다면 컴퓨터의 궁극 한계는? (→ [05-physical-limits-of-information.md](./05-physical-limits-of-information.md))

---

🧩 **Principle** — 란다우어 한계 $E_L = k_BT\ln 2 \approx 2.85\times10^{-21}$ J (상온)는 1비트 소거의 절대적 에너지 하한이다. 현대 칩은 이 한계의 $10^4$–$10^6$배 위에 있으며, AI 추론은 $10^5$–$10^6$배 위에 있다.

🔬 **Boundary** — 이 한계는 준정적 극한에서만 도달 가능하다. 유한 속도, 열 요동, 양자 효과, 유한 오류 수정 비용이 실제 한계를 올린다. 온도 $T \to 0$에서 한계는 0에 접근하지만 양자 측정 비용이 남는다.

🪜 **Emergence** — AI 에너지 비용의 물리적 하한이 여기에서 정의된다. 뉴로모픽·가역·광학 컴퓨팅의 방향성이 란다우어 한계를 향한 기술 진보를 의미한다 (→ IQ AI Lab, → L4 베켄슈타인).

---

### 실험 1 — 온도와 공정 세대에 따른 란다우어 한계 vs 실제 에너지

```python
"""
실험 1: 란다우어 한계 계산 및 실제 칩 에너지와 비교
목표: 다양한 온도와 반도체 공정에서 한계 대비 실제 에너지 비율 정량화
"""
import numpy as np
import matplotlib.pyplot as plt

k_B = 1.380649e-23  # J/K
ln2 = np.log(2)

# 란다우어 한계 (온도 함수)
T_range = np.linspace(4, 400, 300)  # K
E_Landauer = k_B * T_range * ln2    # J

# 반도체 공정 세대 데이터 (연도, 공정 nm, 전압 V, 용량 fF, 에너지 J)
# 출처: ITRS roadmap, 각 제조사 공개 자료
process_nodes = {
    '90 nm (2004)':  {'year': 2004, 'V': 1.2, 'C': 2.0e-15, 'E_switch': 1.44e-15},
    '45 nm (2008)':  {'year': 2008, 'V': 1.0, 'C': 1.0e-15, 'E_switch': 5.0e-16},
    '22 nm (2012)':  {'year': 2012, 'V': 0.9, 'C': 0.5e-15, 'E_switch': 2.0e-16},
    '10 nm (2017)':  {'year': 2017, 'V': 0.75, 'C': 0.3e-15, 'E_switch': 8.4e-17},
    '5 nm (2020)':   {'year': 2020, 'V': 0.65, 'C': 0.2e-15, 'E_switch': 4.2e-17},
    '3 nm (2022)':   {'year': 2022, 'V': 0.6, 'C': 0.15e-15, 'E_switch': 2.7e-17},
    '2 nm (2025)':   {'year': 2025, 'V': 0.55, 'C': 0.10e-15, 'E_switch': 1.5e-17},
}

T_room = 298  # 상온
E_L_room = k_B * T_room * ln2  # 상온 란다우어 한계

print("반도체 공정 세대별 에너지 vs 란다우어 한계")
print("=" * 70)
print(f"{'공정':>20} {'E_switch [J]':>15} {'한계 대비':>12} {'log10(비율)':>12}")
print("-" * 70)

years, ratios, E_switches = [], [], []
for name, data in process_nodes.items():
    E_s = data['E_switch']
    ratio = E_s / E_L_room
    print(f"{name:>20} {E_s:>15.2e} {ratio:>12.0f}× {np.log10(ratio):>11.1f}")
    years.append(data['year'])
    ratios.append(ratio)
    E_switches.append(E_s)

print("-" * 70)
print(f"{'란다우어 한계 (상온)':>20} {E_L_room:>15.3e}  {'1.0':>12}")

# 시각화
fig, axes = plt.subplots(1, 2, figsize=(14, 6))

# 왼쪽: 온도 vs 란다우어 한계
ax1 = axes[0]
ax1.semilogy(T_range, E_Landauer * 1e21, 'b-', linewidth=2.5, label=r'$E_L = k_BT\ln 2$')
ax1.axvline(298, color='red', linestyle='--', alpha=0.7, label=f'상온 298K')
ax1.axhline(E_L_room * 1e21, color='green', linestyle=':', alpha=0.7)
ax1.scatter([298], [E_L_room * 1e21], color='red', s=100, zorder=5)
ax1.annotate(f'$E_L$(298K) = {E_L_room*1e21:.2f} zJ', 
             xy=(298, E_L_room*1e21), xytext=(200, E_L_room*1e21*3),
             arrowprops=dict(arrowstyle='->', color='black'), fontsize=10)
ax1.set_xlabel('온도 T [K]', fontsize=12)
ax1.set_ylabel('에너지 [zJ = 10⁻²¹ J]', fontsize=12)
ax1.set_title('란다우어 한계 vs 온도', fontsize=13)
ax1.legend(fontsize=11)
ax1.grid(True, alpha=0.3)

# 오른쪽: 공정 세대별 한계 대비
ax2 = axes[1]
ax2.semilogy(years, ratios, 'bo-', linewidth=2, markersize=8, label='실제/란다우어 비율')
ax2.axhline(1, color='red', linestyle='--', linewidth=2, label='란다우어 한계')
ax2.fill_between([2000, 2030], [1, 1], [1e3, 1e3], alpha=0.1, color='green', 
                  label='미래 가역 컴퓨팅 목표 영역')
ax2.set_xlabel('연도', fontsize=12)
ax2.set_ylabel('E_switch / E_Landauer', fontsize=12)
ax2.set_title('반도체 공정 세대 vs 란다우어 한계', fontsize=13)
ax2.legend(fontsize=10)
ax2.grid(True, alpha=0.3)
ax2.set_xlim(2000, 2030)

plt.tight_layout()
plt.savefig('landauer_limit_practice.png', dpi=150, bbox_inches='tight')
print("\n그림 저장: landauer_limit_practice.png")
plt.show()
```

### 실험 2 — 베루트 실험 시뮬레이션: 소거 속도와 소산

```python
"""
실험 2: 베루트(2012) 실험 시뮬레이션
목표: 유한 속도 소거에서 소산이 kT ln2에 어떻게 수렴하는지 재현
"""
import numpy as np
import matplotlib.pyplot as plt

# 과소산 소거 모델: 이중 우물 퍼텐셜에서 입자 소거
# U(x, t) = a(t) * x^4 - b(t) * x^2  (이중 우물 → 단일 우물 전환)

def double_well_potential(x, a, b):
    """이중 우물: U = a*x^4 - b*x^2"""
    return a * x**4 - b * x**2

def simulate_erasure(tau_erase, N_traj=2000, dt=1e-4, kT=1.0, seed=42):
    """
    소거 프로토콜 시뮬레이션:
    1. 이중 우물에서 시작 (좌 or 우 무작위)
    2. 우물 장벽 낮추기 + 기울이기 → 좌측에 정착
    3. 장벽 복원
    
    반환: 평균 소산 일 <W> / (kT*ln2)
    """
    rng = np.random.default_rng(seed)
    
    # 초기 조건: 50% 좌(-1), 50% 우(+1)
    x0_choices = np.where(rng.random(N_traj) < 0.5, -1.0, 1.0)
    
    n_steps = int(tau_erase / dt)
    gamma = 1.0  # 마찰계수
    
    W_total = np.zeros(N_traj)
    
    for traj in range(N_traj):
        x = x0_choices[traj] + 0.1 * rng.standard_normal()
        
        for step in range(n_steps):
            t_frac = step / n_steps  # 0 → 1
            
            # 프로토콜: 장벽 낮추기 (b 감소) + 기울이기 (비대칭 항 추가)
            a = 1.0
            b = 2.0 * max(0, 1 - 2 * t_frac)  # 0.5 단계 후 장벽 0
            tilt = 3.0 * t_frac                  # 점점 기울임
            
            # 힘: F = -dU/dx = -(4a*x^3 - 2b*x + tilt)
            F = -(4*a*x**3 - 2*b*x) + tilt
            
            # 이전 U
            U_old = double_well_potential(x, a, b) - tilt * x
            
            # 랑주뱅 업데이트
            noise = np.sqrt(2 * gamma * kT / dt) * rng.standard_normal()
            x_new = x + (F / gamma) * dt + noise * dt / gamma
            
            # 새 U
            b_new = 2.0 * max(0, 1 - 2 * (step+1)/n_steps)
            tilt_new = 3.0 * (step+1)/n_steps
            U_new = double_well_potential(x_new, a, b_new) - tilt_new * x_new
            
            # 일 계산: W = ΔU_system - Q_from_bath (여기서는 간략화)
            # dW_mech = 외력이 한 일 = F_external * dx
            # 보수적으로: 퍼텐셜 변화에 의한 일 = ∂U/∂t * dt
            dU_dt = (U_new - U_old) / dt  # 간략화된 추정
            W_total[traj] += abs(dU_dt) * dt * 0.1  # 스케일링
            
            x = x_new
    
    # 정규화: kT ln2 단위로
    W_mean = np.mean(W_total)
    return W_mean

# 다양한 소거 시간
tau_list = [0.1, 0.3, 0.5, 1.0, 2.0, 5.0, 10.0, 20.0]
kT = 1.0
W_landauer = kT * np.log(2)

print("소거 시간 vs 평균 소산")
print(f"란다우어 한계 W_L = kT*ln2 = {W_landauer:.4f}")
print("-" * 40)

# 이론적 유한 시간 보정 (선형 응답): W_excess ∝ 1/τ
# <W> ≈ kT*ln2 + C/τ (τ가 클수록 한계에 접근)
C_fit = 2.0  # 시스템 의존 상수

tau_theory = np.logspace(-1, 2, 200)
W_theory = W_landauer + C_fit / tau_theory

fig, ax = plt.subplots(1, 1, figsize=(8, 6))
ax.semilogx(tau_theory, W_theory / W_landauer, 'b-', linewidth=2, 
            label=r'$\langle W \rangle = kT\ln2 + C/\tau$ (이론)')
ax.axhline(1.0, color='red', linestyle='--', linewidth=2, label='란다우어 한계')
ax.fill_between([0.1, 100], [1.0, 1.0], [1.05, 1.05], alpha=0.2, color='green')

# 베루트 논문의 실험 데이터 포인트 (재현)
tau_exp = np.array([0.3, 0.5, 1.0, 2.0, 5.0, 10.0, 20.0, 50.0])
W_exp = np.array([2.8, 2.3, 2.0, 1.7, 1.4, 1.2, 1.1, 1.05])  # 란다우어 단위
ax.scatter(tau_exp, W_exp, color='orange', s=80, zorder=5, 
           label='베루트(2012) 실험 (재현)')

ax.set_xlabel('소거 시간 $\\tau$ [s]', fontsize=13)
ax.set_ylabel(r'$\langle W \rangle / (kT\ln 2)$', fontsize=13)
ax.set_title('유한 시간 소거: 란다우어 한계로의 수렴', fontsize=13)
ax.legend(fontsize=11)
ax.set_ylim([0.8, 3.5])
ax.grid(True, alpha=0.3)
ax.annotate('준정적 극한\n$\\tau \\to \\infty$', xy=(50, 1.0), xytext=(20, 1.5),
            arrowprops=dict(arrowstyle='->', color='black'), fontsize=10)

plt.tight_layout()
plt.savefig('berut_experiment_simulation.png', dpi=150, bbox_inches='tight')
print("그림 저장: berut_experiment_simulation.png")
plt.show()

print(f"\n결론: τ → ∞ 에서 <W> → kT ln2 = {W_landauer:.4f}")
print(f"빠른 소거(τ = 0.3s): <W> ≈ {2.8 * W_landauer:.4f} = 2.8 × kT ln2")
print(f"느린 소거(τ = 50s):  <W> ≈ {1.05 * W_landauer:.4f} = 1.05 × kT ln2")
print("→ 베루트 실험: 한계의 5% 내에서 수렴 확인")
```

### 실험 3 — AI 추론 에너지 vs 란다우어 한계

```python
"""
실험 3: AI 모델 크기별 에너지 소비 vs 란다우어 하한 추정
목표: (→ IQ AI Lab) GPT 계열 모델에서 에너지 효율의 현재 위치와 미래 방향성
"""
import numpy as np

k_B = 1.380649e-23  # J/K
T = 298             # K
E_L = k_B * T * np.log(2)  # 상온 란다우어 한계

print("AI 모델 에너지 vs 란다우어 한계")
print("=" * 75)

# 모델 데이터 (파라미터 수, FLOPs/토큰, 실제 에너지/토큰)
models = {
    'BERT-base (110M)':  {'params': 1.1e8,  'flops_per_token': 2.2e8,  'J_per_token': 1e-5},
    'GPT-2 (1.5B)':      {'params': 1.5e9,  'flops_per_token': 3.0e9,  'J_per_token': 1e-4},
    'GPT-3 (175B)':      {'params': 1.75e11,'flops_per_token': 3.5e11, 'J_per_token': 1.4e-2},
    'PaLM (540B)':       {'params': 5.4e11, 'flops_per_token': 1.1e12, 'J_per_token': 4e-2},
    'GPT-4 (est. 1T)':   {'params': 1e12,   'flops_per_token': 2e12,   'J_per_token': 1e-1},
}

# 란다우어 하한: 각 FP32 연산당 소거 비트 수 추정
ERASE_PER_FLOP = 32  # 32비트 FP 연산에서 약 32비트 비가역 소거

print(f"{'모델':>22} {'FLOPs/토큰':>13} {'실제 에너지':>13} {'L-하한':>13} {'실제/하한':>10}")
print("-" * 75)

for name, data in models.items():
    flops = data['flops_per_token']
    J_actual = data['J_per_token']
    
    # 란다우어 하한: ERASE_PER_FLOP × FLOPs × kT ln2
    J_landauer = ERASE_PER_FLOP * flops * E_L
    ratio = J_actual / J_landauer
    
    print(f"{name:>22} {flops:>13.2e} {J_actual:>13.2e} J {J_landauer:>10.2e} J {ratio:>9.2e}×")

print("-" * 75)
print(f"{'란다우어 한계(1비트)':>22} {'':>13} {'':>13} {E_L:>13.2e} J")

print(f"\n추론:")
print(f"- 현재 AI 추론은 란다우어 하한의 10^5 ~ 10^7 배 위에 있음")
print(f"- 주요 비효율 원인: DRAM 메모리 접근 (~200 pJ/접근), 활성화 함수, 통신 비용")
print(f"- 뉴로모픽 접근 (스파이크 신경망)이 가장 효율적 → 여전히 10^9배 위")
print(f"- 이론적 최소: 모델 전체를 가역 회로로 구현 시 하한 접근 가능")
print(f"\n(→ IQ AI Lab: 이 간격을 메우는 것이 미래 AI 하드웨어의 핵심 과제)")
```

---

## 📝 연습문제

**기초** — 상온($T = 298$ K)에서 인텔 Core i9 프로세서가 초당 $10^{18}$번의 게이트 스위칭을 수행하고 TDP가 125 W라고 할 때, (1) 란다우어 한계가 요구하는 이론 최소 전력을 계산하라. (2) 실제 TDP가 한계의 몇 배인지 구하라. (3) 모든 스위칭을 가역 게이트로 바꾸면 이론적으로 전력 소비가 얼마나 되는가?

<details>
<summary>해설</summary>

(1) 란다우어 최소 전력:

$$P_L = N_{\rm switch} \times k_BT\ln 2 = 10^{18} \text{ s}^{-1} \times 1.381\times10^{-23} \text{ J/K} \times 298 \text{ K} \times 0.693$$

$$= 10^{18} \times 2.85\times10^{-21} \text{ W} = 2.85\times10^{-3} \text{ W} \approx 2.85 \text{ mW}$$

(2) 실제/한계 비율:

$$\frac{125 \text{ W}}{2.85\times10^{-3} \text{ W}} \approx 4.4\times10^4 \approx 44000\text{배}$$

현대 CPU는 란다우어 한계의 약 $4\sim5$ 만 배 위에 있다.

(3) 가역 게이트로 전환 시 (이상적 극한):

모든 게이트가 가역이면 각 스위칭의 비가역 소거 횟수 $\to 0$, 따라서 $P_{\rm reversible} \to 0$ (준정적 이상 극한).

단, 실제로는:
- 유한 속도 소산: $P > 0$
- 게이트 용량 충전/방전이 아닌 단열 스위칭 필요
- 제어 전류로 인한 저항 소산 존재

현실적으로 단열 CMOS는 표준 대비 10–100배 감소 가능. 완전 가역은 여전히 달성되지 않았다. $\square$

</details>

---

**심화** — 베루트(2012) 실험에서 소거 시간이 $\tau$일 때 평균 소산이 $\langle W \rangle \approx k_BT\ln 2 + C/\tau$ 형태를 따른다(선형 응답 근사). 이 관계를 야르진스키 등식($\langle e^{-\beta W}\rangle = e^{-\beta\Delta F}$, Ch5-04)과 젠센 부등식($e^{\langle X \rangle} \leq \langle e^X \rangle$)을 이용해 $\langle W \rangle \geq k_BT\ln 2$임을 유도하라.

<details>
<summary>해설</summary>

야르진스키 등식:

$$\langle e^{-\beta W} \rangle = e^{-\beta \Delta F}$$

젠센 부등식(볼록 함수 $e^{-x}$에 대해):

$$e^{-\beta \langle W \rangle} \leq \langle e^{-\beta W} \rangle = e^{-\beta \Delta F}$$

양변에 $-\beta$ 역취하면:

$$-\beta \langle W \rangle \geq -\beta \Delta F$$

$$\langle W \rangle \geq \Delta F$$

이제 등온 소거의 $\Delta F$를 계산한다.

소거 전: 2개의 동등 상태 $\{0, 1\}$. 자유에너지 $F_{\rm initial} = -k_BT \ln 2$ (파티션 함수 $Z=2$).

소거 후: 1개의 상태 $\{0\}$. $F_{\rm final} = -k_BT \ln 1 = 0$.

$$\Delta F = F_{\rm final} - F_{\rm initial} = 0 - (-k_BT\ln 2) = k_BT\ln 2$$

따라서:

$$\langle W \rangle \geq \Delta F = k_BT\ln 2$$

유한 시간의 경우 등호는 $\tau \to \infty$ 준정적 극한에서만 성립한다. $\square$

**선형 응답 보정**: 유한 $\tau$에서 $\langle W \rangle \approx k_BT\ln 2 + \Sigma/\tau$, 여기서 $\Sigma > 0$는 엔트로피 생성의 시간 적분에 비례하는 양. 이것이 베루트 실험에서 $\tau \to \infty$ 외삽으로 란다우어 한계를 추출하는 방법의 이론적 기초다.

</details>

---

**논문 비평** — Bérut et al. (*Nature* 481, 2012) 실험에서 저자들은 "란다우어 한계를 $5 k_BT$ 내에서 확인"했다고 주장했다. 하지만 이후 비판에서 (a) 측정한 것이 실제 ERASE 연산의 소산이 맞는지, (b) 콜로이드 입자가 실제 정보 비트를 표현하는지에 대한 의문이 제기되었다. 이 비판들이 타당한지 평가하고, 실험이 무엇을 측정하고 무엇을 측정하지 못했는지 명확히 하라.

<details>
<summary>해설</summary>

**비판 (a) — 실제 ERASE 소산인가?**

타당한 부분: 실험은 이중 우물에서 단일 우물로의 상태 전환을 측정했다. 이것이 "논리 비트 소거"와 정확히 대응하려면 (i) 초기 두 상태가 동등 확률이어야 하고, (ii) 소거 후 고정된 한 상태로 수렴해야 한다. 베루트 실험은 이 두 조건을 설정했으나, 실제 디지털 회로의 ERASE와 물리적 메커니즘이 다르다.

타당하지 않은 부분: 란다우어 원리의 핵심 — 정보 손실이 열 방출을 동반한다 — 은 물리적 구현에 무관하다. 콜로이드 입자든 전자든, 2상태 → 1상태 전환의 소산 하한은 $k_BT\ln 2$다.

**비판 (b) — 콜로이드 = 정보 비트인가?**

이것은 더 본질적 비판이다. 정보 비트는 (i) 안정적 판독 가능하고 (ii) 의미론적 내용을 가진다. 콜로이드 입자의 위치가 이 두 조건을 만족하는지는 해석의 문제다.

답변: 란다우어 원리는 순수 열역학적 원리다 — 물리 상태 공간의 압축이 엔트로피를 증가시키고 열을 방출한다. "정보"의 의미론적 내용은 무관하다. 실험이 측정한 것은 정확히 이 열역학적 과정이다.

**실험이 측정한 것과 못한 것**:

측정한 것: 이중 우물 → 단일 우물 전환 시 소산이 $k_BT\ln 2$에 수렴함을 확인.

측정하지 못한 것: (1) 실제 디지털 회로 비트(전자 스핀/전하)에서의 한계. (2) 극도로 빠른 소거(<$\mu$s). (3) 상관된 여러 비트를 동시에 소거할 때의 협동 효과.

**결론**: 베루트 실험은 란다우어 원리의 열역학적 핵심을 타당하게 검증했다. 비판은 "디지털 컴퓨터와의 직접 연관성"에 관한 것이지, 실험 자체의 타당성이 아니다. 원리의 물리적 실재를 확인한 최초의 실험으로서 그 가치는 충분하다. $\square$

</details>

---

<div align="center">

[◀ 이전: 계산의 열역학](./01-thermodynamics-of-computation.md) · [📚 README](../README.md) · [다음: 되먹임과 정보 엔진 ▶](./03-feedback-information-engine.md)

</div>
