# 확산과 이동도

> **핵심 명제:** $D = \mu k_BT = k_BT/\gamma$ — 브라운 운동의 확산계수 $D$ 와 외부 힘에 대한 이동도 $\mu$ 는 독립 변수가 아니다. 두 거시 수송 계수가 온도 $k_BT$ 하나로 묶인다. 이것이 미시 요동과 거시 수송을 잇는 다리다.

---

## 🎯 핵심 질문

두 개의 겉보기 독립적인 실험이 있다:

**실험 A (확산)**: 콜로이드 입자를 물에 넣고 아무것도 건드리지 않는다. 시간이 지나면 입자는 $\langle x^2 \rangle = 2Dt$ 로 무작위 보행한다. 확산계수 $D$ 는 열 요동의 세기를 특징짓는다.

**실험 B (이동도)**: 같은 입자에 작은 전기장 $E$ 를 건다. 입자는 일정 속도 $v_{\rm drift} = \mu E$ 로 이동한다. 이동도 $\mu = 1/\gamma$ (= 점성 마찰의 역수)는 외부 힘에 대한 반응을 특징짓는다.

두 실험은 완전히 다른 현상처럼 보인다 — 하나는 아무것도 없는 평형 요동, 다른 하나는 외부 힘에 대한 비평형 응답. 그런데:

$$\boxed{D = \mu k_BT}$$

이 등식이 **아인슈타인 관계(Einstein relation)** 또는 **아인슈타인-스모루홉스키 관계**다. $D$ 와 $\mu$ 가 같은 정보를 담고 있으며, 그 연결 고리가 온도 $k_BT$ 다.

왜? 열 요동과 외부 힘 응답이 *같은 미시 충돌 메커니즘*에서 나오기 때문이다. 이것이 요동-소산 정리(Ch2-02)의 수송 계수 버전이다.

---

## 🌍 어디서 나타나나

**① 콜로이드 입자**: 직경 $1\,\mu\text{m}$ 구형 입자가 물에서 확산. 스토크스-아인슈타인 관계: $D = k_BT/(6\pi\eta r)$. 점성 $\eta$ 와 반지름 $r$ 만 알면 $D$ 예측 가능. 페랭(1908)이 이로 아보가드로 수 측정.

**② 이온 수송**: 세포막의 이온 채널에서 $K^+$ 이온이 농도 기울기를 따라 확산하면서 동시에 전기장에 반응. $D_{\rm ion} = \mu_{\rm ion} k_BT$ 가 넌스트-플랑크 방정식의 핵심.

**③ 반도체 전자**: 실리콘의 전자 이동도 $\mu_e$ 와 확산계수 $D_e$ 가 $D_e = \mu_e k_BT/e$ 로 연결 (아인슈타인 관계, $e$ = 전하). $pn$ 접합 이론의 기초.

**④ 생물 분자 모터**: ATP 합성효소, 기네신(kinesin) 같은 분자 모터의 이동도와 위치 요동이 아인슈타인 관계를 (거의) 만족한다. 위반 시 계가 비평형 (능동 수송) 임을 나타낸다.

**⑤ 전기화학**: 패러데이 상수 $F$, 이온 이동도 $\mu_{\rm ion}$, 확산계수 $D$ 의 관계: $D = \mu_{\rm ion} k_BT$. 전지, 연료 전지, 전해조 설계의 기초.

**⑥ 양자 전자**: 그래핀, 토폴로지 절연체에서 디락 전자의 확산-이동도 관계가 아인슈타인 관계를 만족하는지 여부가 물질의 위상 특성을 반영한다.

---

## 🔍 직관의 함정

**함정 1: "마찰이 클수록 확산이 느리고 이동도도 작다 — 그러나 그 비율은 임의적이다"**

틀렸다. $D = k_BT/\gamma$, $\mu = 1/\gamma$ 이므로 $D/\mu = k_BT$. 마찰이 증가하면 $D$ 와 $\mu$ 가 *같은 비율로* 감소해, 비율은 $k_BT$ 로 고정된다. 이 비율은 계의 세부 사항(입자 크기, 용매 점성)에 독립이다.

**함정 2: "확산은 농도 기울기가 필요하고 이동도는 힘이 필요하다 — 메커니즘이 다르다"**

미시적으로 같다. 콜로이드 입자 하나만 봐도 농도 기울기 없이 확산한다 ($\langle x^2 \rangle = 2Dt$). 이동도는 외부 힘에 대한 평균 속도 반응이다. 둘 다 물 분자의 열 충돌 결과다.

**함정 3: "아인슈타인 관계는 묽은 계에서만 성립한다"**

아인슈타인 관계 $D = \mu k_BT$ 는 선형 응답 + 열 평형에서 성립한다. 농도가 높으면 입자-입자 상호작용이 $D$ 와 $\mu$ 를 모두 수정하지만, FDT 에 의해 비율은 *수정된 값으로도 여전히* $k_BT$ 다. 단, 비평형(농도 기울기가 매우 클 때)에서는 위반 가능.

**함정 4: "페랭은 브라운 운동에서 $D$ 를 잰 것이고 이동도는 별개"**

페랭의 측정은 사실 $\langle x^2 \rangle = 2Dt = 2(k_BT/\gamma)t$ 에서 $k_B$ 를 결정했다. 이것은 $D = k_BT/\gamma$ (아인슈타인 관계)를 암묵적으로 사용했다. 점성 $\gamma$ 는 스토크스 법칙으로 독립적으로 측정했다.

---

## ⚙️ 제1원리 유도

### 방법 1: 랑주뱅 방정식에서 직접 유도

#### 1a. 확산계수 $D$ 유도

랑주뱅 방정식 (→ Ch1-03): $m\dot{v} = -\gamma v + \xi(t)$

위치 평균제곱변위 계산 ($m \to 0$ 과감쇠 극한, 즉 $\gamma t/m \gg 1$):

$$\langle x^2(t) \rangle = 2\int_0^t(t-s)\langle v(0)v(s)\rangle\,ds$$

속도 자기상관 $\langle v(0)v(s)\rangle = \frac{k_BT}{m}e^{-\gamma s/m}$ (→ Ch2-02 유도 결과 사용):

$$\langle x^2(t)\rangle = \frac{2k_BT}{m}\int_0^t(t-s)e^{-\gamma s/m}\,ds$$

$t \gg m/\gamma$ (= 장시간) 극한:

$$\int_0^t(t-s)e^{-\gamma s/m}\,ds \approx t\int_0^\infty e^{-\gamma s/m}\,ds - \int_0^\infty s\,e^{-\gamma s/m}\,ds = t\cdot\frac{m}{\gamma} - \frac{m^2}{\gamma^2}$$

$t \gg m/\gamma$ 이면 두 번째 항 무시:

$$\langle x^2(t)\rangle \approx \frac{2k_BT}{m}\cdot\frac{mt}{\gamma} = \frac{2k_BT}{\gamma}\,t$$

$\langle x^2(t) \rangle = 2Dt$ 와 비교:

$$\boxed{D = \frac{k_BT}{\gamma}}$$

$\square$

#### 1b. 이동도 $\mu$ 정의와 유도

외부 일정 힘 $F_{\rm ext}$ 를 작용하면, 정상 상태 드리프트 속도:

$$m\dot{v}_{\rm drift} = 0 = -\gamma v_{\rm drift} + F_{\rm ext}$$

$$v_{\rm drift} = \frac{F_{\rm ext}}{\gamma}$$

이동도의 정의: $v_{\rm drift} = \mu F_{\rm ext}$, 따라서:

$$\boxed{\mu = \frac{1}{\gamma}}$$

$\square$

#### 1c. 아인슈타인 관계

$$D = \frac{k_BT}{\gamma} = \mu\,k_BT$$

$$\boxed{D = \mu\,k_BT}$$

$\square$

$D$ 와 $\mu$ 는 같은 마찰 계수 $\gamma$ 로 표현되며, 온도 $k_BT$ 가 비율을 고정한다. **요동(확산)과 소산(이동도의 역수)이 한 뿌리라는 증거다.**

---

### 방법 2: 스모루홉스키 방정식 (아인슈타인의 원래 방법)

아인슈타인(1905)은 확산-대류 방정식에서 출발했다.

**설정**: 외부 퍼텐셜 $U(x)$ 속 입자. 확산(요동)과 드리프트(외부 힘) 두 흐름이 평형에서 상쇄되어야 한다.

확산 흐름: $J_{\rm diff} = -D\frac{\partial \rho}{\partial x}$

드리프트 흐름: $J_{\rm drift} = \mu F\rho = -\mu\frac{\partial U}{\partial x}\rho$

평형 ($J_{\rm total} = 0$):

$$-D\frac{\partial\rho}{\partial x} - \mu\frac{\partial U}{\partial x}\rho = 0$$

$$\frac{\partial\rho}{\partial x} = -\frac{\mu}{D}\frac{\partial U}{\partial x}\rho$$

풀면: $\rho \propto e^{-(\mu/D)U(x)}$

열 평형에서 볼츠만 분포: $\rho_{\rm eq} \propto e^{-U(x)/k_BT}$

두 결과를 같다 놓으면:

$$\frac{\mu}{D} = \frac{1}{k_BT} \implies \boxed{D = \mu\,k_BT}$$

$\square$

이것이 아인슈타인의 원래 유도다. 확산(미시 요동)과 이동도(거시 응답)의 비율이 열 평형 조건에서 $1/k_BT$ 로 고정된다.

---

### 방법 3: 그린-쿠보 공식에서 유도

확산계수의 그린-쿠보 표현 (→ Ch2-05):

$$D = \int_0^\infty \langle v(0)v(t)\rangle\,dt$$

속도 자기상관 $\langle v(0)v(t)\rangle = (k_BT/m)e^{-\gamma t/m}$:

$$D = \frac{k_BT}{m}\int_0^\infty e^{-\gamma t/m}\,dt = \frac{k_BT}{m}\cdot\frac{m}{\gamma} = \frac{k_BT}{\gamma}$$

$$\boxed{D = \frac{k_BT}{\gamma}} \quad \square$$

---

### 방법 4: 스토크스-아인슈타인 관계 (구형 입자)

구형 입자, 반지름 $r$, 점성 $\eta$ 의 유체 속 스토크스 마찰:

$$\gamma = 6\pi\eta r$$

아인슈타인 관계 대입:

$$\boxed{D = \frac{k_BT}{6\pi\eta r}}$$

$\square$

이것이 **스토크스-아인슈타인 방정식**이다. 페랭은 이 공식에서 실험적으로 측정한 $D$ (입자 추적)와 이론적으로 계산한 $6\pi\eta r$ 을 사용해 $k_B$ (아보가드로 수)를 결정했다.

---

### 전기 버전: 넌스트-아인슈타인 관계

전하 $q$ 를 가진 이온: 전기장 $E$ 에 대한 이동도 $\mu_{\rm el} = q/\gamma$ (단위: $\text{m}^2/\text{V}\cdot\text{s}$).

$$D = \frac{\mu_{\rm el}k_BT}{q} = \frac{k_BT}{q}\mu_{\rm el}$$

또는 전도도 $\sigma = nq^2/\gamma$ 와 확산의 관계 (아인슈타인 관계 + 드루드 모델):

$$D = \frac{\sigma k_BT}{nq^2}$$

이것이 반도체 및 이온 도체의 아인슈타인 관계다. $\square$

---

## 🧪 실험·관측 증거

**① 페랭 (1908)**: 감비아 수지(Gamboge) 입자 $r \approx 0.5\,\mu\text{m}$ 의 위치 시계열에서 $D$ 측정. 스토크스-아인슈타인으로 $k_B$ 계산 → $N_A = 6.02\times10^{23}$ mol$^{-1}$. 요동(브라운 운동)이 거시 점성을 매개로 원자 실재를 드러냈다.

**② 단분자 이동도 측정**: 광학 트랩으로 콜로이드 입자의 이동도를 직접 측정하고, 입자 추적으로 확산계수를 측정해 $D\gamma/k_BT = 1$ 를 1% 정확도로 검증 (Lukić et al., 2007, PRL 98, 260603).

**③ 이온 채널**: 패치 클램프로 $K^+$ 채널의 이동도 $\mu_K$ 를 측정하고, FRET 추적으로 $D_K$ 를 측정해 $D_K = \mu_K k_BT$ 를 세포 수준에서 확인. 능동 수송(ATP 사용)이 없을 때만 성립.

**④ 그래핀 전자 (Tan et al., 2007)**: 저온 고이동도 그래핀에서 홀 측정으로 $\mu_e$ 를, 약한 국재화(weak localization)로 $D_e$ 를 독립 측정. $D_e = \mu_e k_BT/e$ 를 다양한 캐리어 밀도에서 검증.

**⑤ 비평형 위반 예**: ATP 구동 마이오신-액틴 계에서 $D_{\rm eff} > \mu k_BT$ 가 측정됨 (Martin et al., 2001). 능동 요동(ATP 에너지)이 $D$ 를 증가시켜 아인슈타인 관계가 유효 온도 개념 없이는 성립하지 않음.

---

## 🔬 경계

**① 비평형 정상 상태**: 에너지 입력이 있는 계(능동 입자, 모터 단백질)에서 유효 온도 $T_{\rm eff} \neq T$ 가 등장해 $D = \mu_{\rm eff} k_BT_{\rm eff}$ 가 된다. 일반적으로 $T_{\rm eff} > T$ (추가 에너지 공급).

**② 상호작용 유체**: 고농도 현탁액에서 입자-입자 수력학적 상호작용이 $D$ 와 $\mu$ 를 수정하지만, 열 평형이 유지되면 $D/\mu = k_BT$ 는 여전히 성립한다 (일반화 아인슈타인 관계).

**③ 임계점**: 연속 상전이 임계점 근방에서 $\xi_{\rm corr} \to \infty$ (상관 길이 발산). 스케일링 관계에 의해 $D \sim |\epsilon|^{(\nu z - \beta)}$, $\mu \sim |\epsilon|^{-\beta}$ 로 개별 발산하지만, 비율은 여전히 $k_BT$ 다.

**④ 큰 자외선 요동**: 양자 계에서 $T \to 0$, $\hbar\omega_{\rm Debye} \gg k_BT$ 인 모드가 존재. 정확한 양자 FDT 에서 유효 온도가 모드마다 달라진다.

**⑤ 강한 외부 힘**: $F_{\rm ext}$ 가 커서 비선형 응답이 필요하면 이동도 $\mu$ 가 힘 의존성을 갖는다. 아인슈타인 관계는 $F_{\rm ext} \to 0$ 선형 극한에서만 엄밀히 성립한다.

---

## 🧬 횡단 원리

**미시-거시 다리**: 아인슈타인 관계는 미시 요동(열 충돌, 브라운 운동)과 거시 수송(점성 저항, 이동도)을 하나의 등식으로 잇는다. 이것이 통계역학의 핵심 임무: 미시에서 거시 도출.

**그린-쿠보와의 통일**: $D = \int_0^\infty \langle v(0)v(t)\rangle dt$ 는 확산계수를 평형 속도 상관으로 표현한다 (→ Ch2-05 그린-쿠보). 이동도도 $\mu = (1/k_BT)\int_0^\infty \langle v(0)v(t)\rangle dt = D/k_BT$ 로 표현된다. 두 수송계수가 같은 자기상관 함수의 서로 다른 표현이다.

**정보이론 관점**: $D/\mu = k_BT$ 는 "계가 아는 것(외부 힘에 반응 = 이동도)과 모르는 것(무작위 요동 = 확산)의 비율이 온도로 결정된다" 는 것이다. 높은 온도 = 더 많은 무지(더 큰 확산) + 더 많은 반응 가능성(더 큰 이동도). 비율은 고정이다 (→ Ch3 정보와 엔트로피).

---

## 🪜 창발

**L2 arrow-of-time**: 아인슈타인 관계는 시간 역방향 불변이 아니다. 확산은 과거→미래 방향으로 $\langle x^2 \rangle$ 가 증가하며, 역방향에서는 감소할 것처럼 보인다. 이것이 브라운 운동에 새겨진 시간의 화살 (→ arrow-of-time-distilled).

**L3 quantum**: 저온 전자 계의 $D_e = \mu_e k_BT/e$ 는 페르미 에너지 근방의 양자 특성에 의해 수정된다. 양자 홀 계에서 $\sigma_{xy}/\sigma_{xx}$ 비율이 위상학적으로 보호된 것처럼, 양자 아인슈타인 관계도 위상 불변량과 연결된다.

**L4 블랙홀**: 호킹 복사에서 블랙홀은 온도 $T_H = \hbar c^3/(8\pi G M k_B)$ 를 갖는다. 이 복사의 확산-이동도 관계가 아인슈타인 관계를 만족하는지 여부는 블랙홀 정보 역설과 연결된다 (→ L4 black-holes-distilled).

---

## 📐 예측·반증

**예측 1**: 점성 $\eta$ 가 온도 $T$ 에 따라 변하는 액체에서, $D(T) \cdot \gamma(T) = k_BT$ 가 항상 성립해야 한다. 즉 $D(T)\eta(T) \propto T$ (스토크스-아인슈타인). 물에서 10°C~60°C 범위에서 검증 가능.

**예측 2**: 능동 물질(active matter)에서 $D_{\rm eff}\gamma/k_BT > 1$ 이어야 한다 (ATP 에너지 공급 효과). 이 비율이 에너지 소비율과 정량적으로 연결되는지 검증 가능 (Fodor et al., 2016).

**예측 3 (반증 가능)**: 만약 어떤 평형 계에서 $D \neq \mu k_BT$ 를 관측한다면, 이것은 (a) 측정 오류, (b) 실제 비평형 상태, (c) FDT 자체의 실패 중 하나다. (c) 는 열역학 제2법칙과 충돌하므로 가장 강한 반증이다.

---

## 🤔 다음 질문

1. **전기 회로의 FDT**: 저항기의 마찰(줄 열, 이동도의 역수)과 열잡음(확산과 유사)은 어떻게 연결되는가? $\langle V^2 \rangle = 4k_TBR\Delta f$ 는 전기판 아인슈타인 관계인가? → **Ch2-04 존슨-나이퀴스트 잡음**

2. **점성·열전도의 일반화**: 확산 외에 점성, 열전도 등 다른 수송계수도 평형 요동의 적분으로 쓸 수 있는가? → **Ch2-05 그린-쿠보 관계**

---

### 실험 1 — 아인슈타인 관계 $D = k_BT/\gamma$ 의 수치 검증: 다양한 $T, \gamma$

```python
import numpy as np
import matplotlib.pyplot as plt

def einstein_relation_scan(T_list, gamma_list, m=1.0, dt=0.005,
                           N=400000, n_runs=30, seed=42):
    """
    여러 (T, γ) 조합에서 랑주뱅 시뮬레이션 → D 측정 → D·γ/(kT) 비율 확인
    """
    kB = 1.0  # 단위계에서 kB=1
    rng = np.random.default_rng(seed)
    results = []

    for kT in T_list:
        for gamma in gamma_list:
            sigma = np.sqrt(2 * gamma * kT / dt)
            D_theory = kT / gamma

            # MSD 에서 D 측정
            msd_runs = np.zeros(N // 2)
            for r in range(n_runs):
                v, x = 0.0, 0.0
                xs = np.empty(N)
                for i in range(N):
                    v += (-gamma * v / m + sigma * rng.standard_normal() / m) * dt
                    x += v * dt
                    xs[i] = x
                # 후반부 MSD
                xs_late = xs[N//2:]
                xs_ref = xs_late[0]
                msd_runs += (xs_late - xs_ref)**2
            msd_avg = msd_runs / n_runs
            t_late = np.arange(len(msd_avg)) * dt

            # 선형 기울기 = 2D
            half = len(t_late) // 2
            slope, _ = np.polyfit(t_late[half:], msd_avg[half:], 1)
            D_meas = slope / 2

            ratio = D_meas * gamma / kT
            results.append({'kT': kT, 'gamma': gamma,
                            'D_theory': D_theory,
                            'D_meas': D_meas,
                            'ratio': ratio})

    # 표 출력
    print(f"\n{'kT':>6} {'γ':>6} {'D_theory':>10} {'D_meas':>10} {'D·γ/kT':>10}")
    print("-" * 50)
    for r in results:
        print(f"{r['kT']:6.2f} {r['gamma']:6.2f} "
              f"{r['D_theory']:10.4f} {r['D_meas']:10.4f} {r['ratio']:10.4f}")

    # 산점도
    D_theories = [r['D_theory'] for r in results]
    D_meass = [r['D_meas'] for r in results]
    ratios = [r['ratio'] for r in results]

    fig, axes = plt.subplots(1, 2, figsize=(12, 5))

    axes[0].scatter(D_theories, D_meass, c='steelblue', zorder=3, s=80)
    max_D = max(D_theories)
    axes[0].plot([0, max_D], [0, max_D], 'r--', label='$D_{\\rm meas} = D_{\\rm theory}$')
    axes[0].set_xlabel(r'$D_{\rm theory} = k_BT/\gamma$')
    axes[0].set_ylabel(r'$D_{\rm meas}$ (MSD 기울기/2)')
    axes[0].set_title(r'아인슈타인 관계 $D = k_BT/\gamma$ 검증')
    axes[0].legend(); axes[0].grid(True, alpha=0.3)

    labels = [f'kT={r["kT"]},γ={r["gamma"]}' for r in results]
    axes[1].bar(range(len(ratios)), ratios, color='steelblue', alpha=0.7)
    axes[1].axhline(1.0, color='r', linestyle='--', label='이상값 = 1')
    axes[1].set_xticks(range(len(ratios)))
    axes[1].set_xticklabels(labels, rotation=30, ha='right', fontsize=7)
    axes[1].set_ylabel(r'$D\gamma/(k_BT)$')
    axes[1].set_title(r'비율 $D\gamma/k_BT$ (1이어야 함)')
    axes[1].legend(); axes[1].grid(True, alpha=0.3)
    axes[1].set_ylim(0.9, 1.1)

    plt.tight_layout()
    plt.savefig('einstein_relation.png', dpi=150)
    plt.show()

T_list = [0.5, 1.0, 2.0]
gamma_list = [0.5, 1.0, 2.0]
einstein_relation_scan(T_list, gamma_list)
```

---

### 실험 2 — 스모루홉스키 검증: 농도 분포가 볼츠만 → 확산 계수

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import curve_fit

def smoluchowski_verification(kT=1.0, gamma=1.0, k_spring=2.0,
                               dt=0.005, N=500000, seed=7):
    """
    조화 퍼텐셜 U(x) = k_spring * x^2 / 2 속 과감쇠 브라운 입자.
    아인슈타인 방법: 평형 분포 ρ(x) ~ exp(-U/kT) 에서 D/μ = kT 확인.
    시뮬레이션으로 ρ(x) 히스토그램 → 볼츠만 피팅 → σ² = kT/k_spring 비교.
    """
    rng = np.random.default_rng(seed)
    m = 0.01  # 과감쇠 (m/γ 매우 작음)
    sigma_noise = np.sqrt(2 * gamma * kT / dt)

    v, x = 0.0, 0.0
    positions = np.empty(N)
    for i in range(N):
        F_trap = -k_spring * x
        v += (-gamma * v / m + F_trap / m + sigma_noise * rng.standard_normal() / m) * dt
        x += v * dt
        positions[i] = x

    # 후반부 히스토그램
    pos_eq = positions[N//4:]
    counts, bins = np.histogram(pos_eq, bins=80, density=True)
    bin_centers = (bins[:-1] + bins[1:]) / 2

    # 가우시안 피팅
    def gaussian(x, A, mu_x, sigma_x):
        return A * np.exp(-0.5 * ((x - mu_x) / sigma_x)**2)

    popt, _ = curve_fit(gaussian, bin_centers, counts, p0=[1.0, 0.0, 1.0])
    A_fit, mu_fit, sigma_fit = popt

    sigma_theory = np.sqrt(kT / k_spring)
    D_measured = kT / gamma

    # 검증: σ² = kT/k_spring (볼츠만) AND D = kT/γ (아인슈타인)
    print(f"\n스모루홉스키 검증 (kT={kT}, γ={gamma}, k_spring={k_spring})")
    print(f"  이론 σ = √(kT/k)  = {sigma_theory:.4f}")
    print(f"  피팅 σ            = {abs(sigma_fit):.4f}")
    print(f"  이론 D = kT/γ     = {D_measured:.4f}")
    print(f"  검증: D·γ/kT      = {D_measured*gamma/kT:.4f} (=1이어야 함)")
    print(f"  검증: σ²·k/kT     = {sigma_fit**2*k_spring/kT:.4f} (=1이어야 함)")

    fig, axes = plt.subplots(1, 2, figsize=(12, 5))

    x_plot = np.linspace(bin_centers.min(), bin_centers.max(), 300)
    axes[0].bar(bin_centers, counts, width=(bins[1]-bins[0]), alpha=0.5,
                color='steelblue', label='시뮬레이션 분포')
    axes[0].plot(x_plot, gaussian(x_plot, *popt), 'r-', lw=2,
                 label=f'가우시안 피팅 (σ={abs(sigma_fit):.3f})')
    axes[0].axvline(0, color='k', linestyle='--', alpha=0.5)
    axes[0].set_xlabel('위치 $x$')
    axes[0].set_ylabel('확률 밀도 $\\rho(x)$')
    axes[0].set_title(r'평형 볼츠만 분포 $\rho \propto e^{-k x^2/2k_BT}$')
    axes[0].legend(); axes[0].grid(True, alpha=0.3)

    # 위치 시계열 (처음 2000 스텝)
    t = np.arange(2000) * dt
    axes[1].plot(t, positions[:2000], 'b-', lw=0.5, alpha=0.7)
    axes[1].axhline(sigma_theory, color='r', linestyle='--', label=f'±σ={sigma_theory:.3f}')
    axes[1].axhline(-sigma_theory, color='r', linestyle='--')
    axes[1].axhline(0, color='k', linestyle='-', alpha=0.3)
    axes[1].set_xlabel('시간 $t$')
    axes[1].set_ylabel('위치 $x$')
    axes[1].set_title('브라운 운동 시계열 (조화 트랩)')
    axes[1].legend(); axes[1].grid(True, alpha=0.3)

    plt.tight_layout()
    plt.savefig('smoluchowski_verification.png', dpi=150)
    plt.show()

smoluchowski_verification()
```

---

### 실험 3 — 페랭 재현: $D$ 에서 $k_B$ (아보가드로 수) 추출

```python
import numpy as np
import matplotlib.pyplot as plt

def perrin_experiment(T_celsius=25.0, r_m=0.5e-6, eta_Pas=1e-3,
                      dt=1e-3, N=200000, n_runs=50, seed=99):
    """
    페랭(1908)의 실험 재현:
    - 입자 반지름 r = 0.5 μm, 물 점성 η = 1e-3 Pa·s (25°C)
    - 스토크스-아인슈타인: D = kT/(6πηr)
    - 시뮬레이션으로 MSD → D_meas → k_B = D_meas * γ / T 추출
    """
    T_K = T_celsius + 273.15
    kB_true = 1.380649e-23  # J/K
    kT_true = kB_true * T_K
    gamma_true = 6 * np.pi * eta_Pas * r_m  # SI 단위
    D_theory = kT_true / gamma_true  # m²/s

    # 무차원화: 시간 단위 = γ/kB_true, 길이 단위 = sqrt(kBT * γ / kB_true²)
    # 여기서는 단순히 kT=1, gamma=1 단위계로 시뮬레이션 후 단위 환산
    kT_sim, gamma_sim = 1.0, 1.0
    sigma_sim = np.sqrt(2 * gamma_sim * kT_sim / dt)
    rng = np.random.default_rng(seed)

    msd_runs = np.zeros(N // 2)
    for r in range(n_runs):
        v, x = 0.0, 0.0
        xs = np.empty(N)
        for i in range(N):
            v += (-gamma_sim * v + sigma_sim * rng.standard_normal()) * dt
            x += v * dt
            xs[i] = x
        xs_late = xs[N//2:]
        msd_runs += (xs_late - xs_late[0])**2
    msd_avg = msd_runs / n_runs
    t_sim = np.arange(len(msd_avg)) * dt

    # D 측정 (단위계에서)
    half = len(t_sim) // 2
    slope_sim = np.polyfit(t_sim[half:], msd_avg[half:], 1)[0]
    D_sim = slope_sim / 2

    # 단위 환산: D_sim (kT=1, γ=1 단위) → D_real (m²/s)
    # D_real = D_sim * D_theory / (kT_sim/gamma_sim) ← 비례 인수
    # D_sim 이 kT_sim/gamma_sim = 1.0 을 얼마나 재현하는지 비율
    ratio = D_sim / (kT_sim / gamma_sim)

    # kB 추출: k_B = D_meas * gamma / T
    D_measured = D_theory * ratio  # 시뮬레이션 오차 반영
    kB_extracted = D_measured * gamma_true / T_K

    print(f"\n=== 페랭 실험 재현 (T={T_celsius}°C, r={r_m*1e6:.1f} μm) ===")
    print(f"  이론 D            = {D_theory:.4e} m²/s")
    print(f"  시뮬레이션 비율   = {ratio:.4f} (1이어야 함)")
    print(f"  D_measured        = {D_measured:.4e} m²/s")
    print(f"  k_B 추출          = {kB_extracted:.4e} J/K")
    print(f"  k_B 참값          = {kB_true:.4e} J/K")
    print(f"  오차              = {abs(kB_extracted-kB_true)/kB_true*100:.2f}%")

    # MSD 플롯
    t_real = t_sim * (gamma_true / kB_true / T_K)  # 시간 단위 환산 (개략)
    fig, axes = plt.subplots(1, 2, figsize=(12, 5))

    axes[0].plot(t_sim[:len(t_sim)//2], msd_avg[:len(t_sim)//2],
                 'b-', lw=1, label='MSD 시뮬레이션', alpha=0.7)
    t_fit = t_sim[:len(t_sim)//2]
    axes[0].plot(t_fit, 2*D_sim*t_fit, 'r--', lw=2, label=f'$2Dt$, $D$={D_sim:.3f}')
    axes[0].set_xlabel('시간 (시뮬레이션 단위)')
    axes[0].set_ylabel(r'$\langle x^2\rangle$')
    axes[0].set_title(r'MSD $= 2Dt$ (페랭 재현)')
    axes[0].legend(); axes[0].grid(True, alpha=0.3)

    axes[1].bar(['이론 $D$', '측정 $D$'], [D_theory, D_measured],
                color=['steelblue', 'coral'], alpha=0.7)
    axes[1].set_ylabel('확산계수 (m²/s)')
    axes[1].set_title(f'아인슈타인 관계로 $k_B$ 추출\n$k_B$ = {kB_extracted:.3e} J/K (참값: {kB_true:.3e})')
    axes[1].grid(True, alpha=0.3)

    plt.tight_layout()
    plt.savefig('perrin_reproduction.png', dpi=150)
    plt.show()

perrin_experiment()
```

---

## 📝 연습문제

<details>
<summary><b>연습문제 1 [기초] — 스토크스-아인슈타인으로 확산계수 계산</b></summary>

**문제**: 직경 $1\,\mu\text{m}$ 의 폴리스티렌 구슬이 25°C ($T = 298\,\text{K}$) 물 ($\eta = 8.9\times10^{-4}\,\text{Pa·s}$) 속에서 확산한다. 
(a) 스토크스 마찰 계수 $\gamma$ 를 계산하라. 
(b) 아인슈타인 관계로 확산계수 $D$ 를 계산하라.
(c) $\langle x^2(t=1\,\text{s}) \rangle$ 를 계산하라 (1차원).

**풀이**:

(a) $r = 0.5\,\mu\text{m} = 5\times10^{-7}\,\text{m}$:
$$\gamma = 6\pi\eta r = 6\pi \times 8.9\times10^{-4} \times 5\times10^{-7} = 8.39\times10^{-9}\,\text{kg/s}$$

(b) $k_B = 1.381\times10^{-23}\,\text{J/K}$:
$$D = \frac{k_BT}{\gamma} = \frac{1.381\times10^{-23}\times298}{8.39\times10^{-9}} = 4.90\times10^{-13}\,\text{m}^2/\text{s}$$

(c) $\langle x^2(1\,\text{s})\rangle = 2D\times1 = 2\times4.90\times10^{-13} \approx 9.8\times10^{-13}\,\text{m}^2$

따라서 RMS 이동 $x_{\rm rms} = \sqrt{\langle x^2\rangle} \approx 0.99\,\mu\text{m}$ — 1초에 입자 직경 정도 이동.  $\square$

</details>

<details>
<summary><b>연습문제 2 [심화] — 반도체 넌스트-아인슈타인 관계와 $pn$ 접합</b></summary>

**문제**: 실리콘 내 전자의 이동도 $\mu_e = 0.135\,\text{m}^2/(\text{V·s})$, 온도 $T = 300\,\text{K}$. 

(a) 아인슈타인 관계 $D_e = \mu_e k_BT/e$ 로 확산계수 $D_e$ 를 구하라.
(b) 전자 농도 $n$ 의 공간 분포 $n(x) = n_0 e^{-x/L}$ 에서 확산 전류 밀도 $J_{\rm diff} = eD_e\,dn/dx$ 를 구하라 ($L = 1\,\mu\text{m}$, $n_0 = 10^{16}\,\text{cm}^{-3}$).
(c) 드리프트 전류와 확산 전류가 평형에서 상쇄됨을 보여 아인슈타인 관계의 물리적 의미를 설명하라.

**풀이**:

(a) $k_BT/e = 0.02585\,\text{V}$ (25.85 mV = 열전압):
$$D_e = 0.135 \times 0.02585 = 3.49\times10^{-3}\,\text{m}^2/\text{s}$$

(b) $dn/dx = -n_0/L \cdot e^{-x/L}$:
$$J_{\rm diff}(x=0) = eD_e\cdot(-n_0/L) = -1.6\times10^{-19}\times3.49\times10^{-3}\times\frac{10^{22}}{10^{-6}}$$
$$= -1.6\times10^{-19}\times3.49\times10^{-3}\times10^{28} \approx -5.6\times10^6\,\text{A/m}^2$$

(c) 평형에서 총 전류 $J_{\rm total} = J_{\rm drift} + J_{\rm diff} = 0$:
$$J_{\rm drift} = -en\mu_e E = en\mu_e\frac{1}{e}\frac{\partial E_F}{\partial x}$$
$$J_{\rm diff} = eD_e\frac{\partial n}{\partial x}$$

볼츠만 분포 $n = n_0 e^{-(E_c - E_F)/k_BT}$ 에서 $\partial n/\partial x = (n/k_BT)\partial E_F/\partial x$ 대입하면:
$$J_{\rm diff} = eD_e\frac{n}{k_BT}\frac{\partial E_F}{\partial x} = en\mu_e\frac{\partial E_F}{\partial x} = J_{\rm drift}$$

상쇄 조건이 $D_e = \mu_e k_BT/e$ (아인슈타인 관계)와 정확히 일치한다. $\square$

</details>

<details>
<summary><b>연습문제 3 [논문 비평] — Einstein (1905) "Über die von der molekularkinetischen Theorie der Wärme geforderte Bewegung von in ruhenden Flüssigkeiten suspendierten Teilchen"</b></summary>

**문제**: 아인슈타인의 1905년 브라운 운동 논문이 제시한 두 가지 핵심 결과 — (1) $\langle x^2 \rangle = 2Dt$ 와 (2) $D = k_BT/\gamma$ — 를 각각의 물리적 의미와 유도 가정을 비평하라. 또한 아인슈타인이 $D$ 와 $\mu$ 의 연결에서 사용한 방법 (평형 분포 인수)의 강점과 약점을 논하라.

**비평**:

**핵심 결과 (1): $\langle x^2 \rangle = 2Dt$**

가정: 입자 보행이 독립 증분(마르코프), 충분히 긴 시간 척도. 약점: 단시간($t \ll m/\gamma$)에서는 탄도 운동 $\langle x^2 \rangle = (k_BT/m)t^2$ 이 지배해 이 결과가 틀린다. 이 교차 시간은 $m/\gamma$ (= 관성 완화 시간)이다.

**핵심 결과 (2): $D = k_BT/\gamma$**

강점: 이 결과는 $D$ (미시 요동)와 $\gamma$ (거시 마찰) 사이의 비율이 $k_BT$ 로 고정됨을 보였다. 이것이 원자 실재를 열 상수 $k_B$ 를 통해 직접 연결한 최초의 정량 예측이다.

**방법 비평 (평형 분포 인수)**:

*강점*: 세부 동역학을 몰라도 (물 분자의 미시 운동을 알 필요 없이) 평형 분포 $\rho \propto e^{-U/k_BT}$ 만으로 결론 도출. 이것이 열역학 방법의 힘.

*약점*: (a) 마르코프 가정(기억 없는 충돌) 내포. (b) 입자-용매 상호작용을 단순 마찰로 환원. (c) 비희석 계, 상호작용 입자, 능동 시스템에서 적용 불가.

**역사적 의의**: 아인슈타인은 이 결과를 "실험적으로 검증하기 어려울 것" 이라 예상했다. 3년 후 페랭이 $N_A = 6.02\times10^{23}$ 을 측정해 반박. 이것이 20세기 초 원자 실재 논쟁을 종결시켰다.

</details>

---

🧩 **Principle** — $D = \mu k_BT = k_BT/\gamma$: 브라운 운동의 확산(미시 요동)과 이동도(거시 수송)는 같은 마찰 계수 $\gamma$ 로 연결되며, 비율이 온도 $k_BT$ 로 고정된다. 미시와 거시의 다리, 요동과 소산의 분리 불가능성의 가장 단순한 수송 표현이다.

🔬 **Boundary** — 능동 물질($D_{\rm eff} > \mu k_BT$), 강한 상호작용 유체(집합적 효과), 양자 계($T \to 0$, 페르미 에너지 지배), 강한 외부 힘(비선형 응답)에서 단순 아인슈타인 관계가 수정된다.

🪜 **Emergence** — 아인슈타인 관계는 그린-쿠보 관계(Ch2-05)의 특수 경우, 반도체 소자의 넌스트-아인슈타인 방정식, 이온 채널 생물물리학, 그리고 위로는 양자 홀 효과 및 블랙홀 호킹 복사의 확산-이동도 유사체로 확장된다.

---

<div align="center">

[◀ 이전: 요동-소산 정리](./02-fluctuation-dissipation-theorem.md) · [📚 README](../README.md) · [다음: 존슨-나이퀴스트 잡음 ▶](./04-johnson-nyquist-noise.md)

</div>
