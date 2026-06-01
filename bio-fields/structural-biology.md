---
title: 구조생물학 (Structural Biology)
parent: 생물학 분야별 (Bio Fields)
nav_order: 13
---

# 구조생물학 (Structural Biology)
{: .no_toc }

생체분자가 어떤 3차원 형태(structure)를 갖고, 어떻게 움직이며(dynamics), 누구와 결합하는가(interaction)를 원자 수준에서 본다.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. 분야 개요

### 1-1. 한 문장 정의

**구조생물학(Structural Biology)** 은 생체분자(단백질·핵산·복합체)의 **3차원 원자
좌표·동역학·상호작용**을 결정하고 그 의미를 해석하는 학문이다. "구조가 곧 기능
(structure determines function)" 이라는 명제가 이 분야의 출발점이자 최종 목표다.

> 효소는 왜 그 기질만 자르나? 변이는 왜 그 단백질을 망가뜨리나? 항체는 왜 그
> 항원에만 결합하나? 약물은 왜 표적에만 작동하나? 답은 모두 **구조** 에서 나온다.

### 1-2. 분야의 세 기둥 — 그리고 네 번째

20세기의 구조생물학은 세 가지 실험적 방법으로 정의되었다.

```
[실험]              [샘플 상태]    [해상도]      [노벨상]
X-ray crystallography  결정 (cryst)  ≤1.5 Å      1962, ...
NMR spectroscopy       용액         5–30 kDa     1991, 2002
Cryo-EM                얼린 입자    1.5–4 Å      2017

[계산 — 2020년대 합류]
AlphaFold / RoseTTAFold  in silico    예측 (실험 대체 X) 2024 노벨화학상
```

2020년 11월 AlphaFold 2가 CASP14에서 사실상 인간 수준 단백질 폴딩을 보였고,
2024년 노벨화학상이 Demis Hassabis·John Jumper(AlphaFold) + David Baker(단백질
설계)에게 수여되며 **계산 구조생물학(Computational Structural Biology)** 이 정식
"네 번째 기둥" 으로 인정되었다.

### 1-3. 왜 별도 학문인가

다른 omics는 "**무엇이 있나·얼마나·언제**"를 본다. 구조생물학은 "**어떻게 생겼나·어떻게
움직이나·왜 그렇게 동작하나**"를 본다. 메커니즘(mechanism)의 학문이다.

- 신약개발: structure-based drug design (SBDD)의 핵심.
- 항체공학: epitope 분석, affinity maturation.
- 단백질 설계: de novo design (Baker lab).
- 변이 해석: pathogenic vs benign 의 구조적 근거.
- 진화: fold 보존 → 기능 보존 추론.

### 1-4. 학문의 변곡점

2020년 이전과 이후가 다르다. **AlphaFold 이전** 의 구조생물학은 한 단백질의 구조를
푸는 데 박사과정 전체(3–7년)가 걸리는 일이 흔했다. **AlphaFold 이후** 에는 단일
단백질의 가장 가능성 높은 fold가 **수 분 안에** 예측된다. 분야의 일은 **"구조를 푸는
것"** 에서 **"구조를 가지고 무엇을 할 것인가"** 로 옮겨가고 있다.

다만 이는 "구조생물학이 끝났다"는 의미가 아니다. 다음 영역에서는 실험이 여전히 결정적
이다.

- **복합체 stoichiometry** — 실제로 몇 개가 모이는가
- **Conformational ensemble** — 한 정적 구조가 아니라 동역학
- **막단백질·intrinsically disordered protein**의 detail
- **Cryo-ET** — 세포 안 in situ 구조
- **Ligand-bound 구조** — 정확한 약물 결합 모드

---

## 2. 역사와 이정표

### 2-1. 결정학 여명 (1912–1950)

- **1912** — Max von Laue: X-ray 회절 발견(노벨물리 1914).
- **1913** — Bragg 부자: Bragg's law, NaCl 결정 구조(노벨물리 1915).
- **1934** — Bernal & Crowfoot(Hodgkin): pepsin 단백질의 첫 X-ray 회절. 단백질도
  결정화 가능함을 보임.
- **1937–1941** — Linus Pauling: peptide bond의 planar 특성, α-helix 가설.

### 2-2. 단백질 구조 출생 (1953–1965)

- **1951** — Linus Pauling, Corey, Branson: **α-helix** 모델 (3.6 잔기/turn, i→i+4
  N-H···O=C H-bond) 과 **β-sheet** 제안. 화학 결합·hydrogen bonding의 기하학에서
  연역적으로 유도. 흥미롭게 같은 해 DNA의 helix 구조를 풀려고 시도했으나, Franklin의
  B-form X-ray fiber pattern을 못 보고 3-stranded helix 모델로 실패.
- **1953** — Watson, Crick, Franklin, Wilkins: DNA 이중나선 (Nature, 4월 25일).
  핵산 구조의 출생. Franklin의 Photo 51이 결정적 증거.
- **1958** — Kendrew: **myoglobin** (Mb, 153 aa, 17 kDa, 단일 polypeptide + heme b)의
  첫 단백질 구조 (6 Å, 후에 2 Å). 향유고래(sperm whale) Mb 사용. 8개 α-helix
  (A~H) 가 **globin fold**. heme의 Fe²⁺가 산소 결합.
- **1959** — Perutz: **hemoglobin** (Hb) 구조 — α₂β₂ tetramer, 각 subunit이 Mb와 유사한
  globin fold + heme b. 약 35년 작업의 결실. **cooperative O₂ binding** (R-state vs
  T-state 전이, Bohr effect, 2,3-BPG 결합)이 사대 결합점 사이 quaternary 재배열로
  설명됨. (Kendrew·Perutz 1962 노벨화학상)
  - Hb 농도 ~150 g/L blood (~2.3 mM tetramer), 한 적혈구당 ~2.7×10⁸ Hb 분자.
  - HbA: α₂β₂, HbA₂: α₂δ₂ (minor), HbF: α₂γ₂ (태아). Sickle cell: β-Glu6Val 변이로
    deoxy 상태에서 polymerization → 적혈구 변형.
- **1965** — Phillips: **lysozyme** (HEW, hen egg-white, 129 aa, 14 kDa) — 효소 구조의
  첫 사례, 활성부위의 Glu35·Asp52가 cell wall peptidoglycan 가수분해 (Phillips 메커
  니즘). 효소 작용 메커니즘의 구조적 첫 설명.

### 2-3. NMR 등장과 PDB 시작 (1971–1985)

- **1971** — **Protein Data Bank (PDB)** 설립 (Brookhaven Lab, 7개 구조로 시작).
- **1980년대 초** — Wüthrich: **단백질 NMR** — 용액 상태 구조 결정.
  단백질 NMR로 1985년 첫 구조 출판. (2002 노벨화학상)

### 2-4. 합리적 신약 + 막단백질 (1985–2010)

- **1985** — Deisenhofer, Huber, Michel: **photosynthetic reaction center**
  (*Rhodopseudomonas viridis*, 4 subunit, 10 cofactor 포함) — **막단백질** 의 첫 고해상도
  X-ray 구조 (1988 노벨화학상). LDAO detergent로 정제, 결정화. 막단백질이 X-ray로
  풀릴 수 있음을 증명한 분기점.
- **1989** — Navia et al.: **HIV-1 protease** (homodimer, 99 aa × 2, aspartyl protease)
  구조 → HIV/AIDS 약물 saquinavir, ritonavir (1995–96 FDA 승인). **structure-based
  drug design** 의 첫 큰 성공. 활성부위의 Asp25·Asp25' 가 약물과 H-bond.
- **1990** — Henderson: bacteriorhodopsin의 첫 cryo-EM atomic model (3.5 Å) — 막단백질
  + electron crystallography.
- **1998** — MacKinnon: **KcsA K⁺ channel** (Streptomyces, 4 subunit) 구조 — selectivity
  filter의 TVGYG sequence가 carbonyl oxygen으로 K⁺를 정확히 coordinate, Na⁺는 거부.
  ion channel selectivity의 분자 기제. (2003 노벨화학상)
- **2000** — Ramakrishnan, Steitz, Yonath: **ribosome** 구조 (2009 노벨화학상). 거대
  복합체 구조의 시대. **70S ribosome** = 30S (16S rRNA + 21 단백질) + 50S (23S rRNA +
  5S rRNA + 34 단백질). 진핵 80S = 40S (18S rRNA + 33 단백질) + 60S (28S + 5.8S + 5S rRNA +
  47 단백질). 약 2.5 MDa. peptidyl transferase center가 **rRNA로만** 구성 — ribozyme
  본질 확인. 항생제 결합부위 (gentamicin, erythromycin, linezolid 등) 직접 시각화.
- **2000** — McKay·Steitz: 50S + chloramphenicol 등 항생제 결합 구조.
- **2007–2012** — Kobilka, Lefkowitz: **β₂-adrenergic receptor** (β₂AR, 413 aa, 7TM)
  등 **GPCR** 구조 (2012 노벨화학상). GPCR은 인간 신약 표적의 ~34% (Hauser 2017).
  β₂AR-Gs complex 구조 (2011)로 active state 시각화. T4 lysozyme fusion이 결정화
  trick.
- **rhodopsin** (Palczewski 2000) — first GPCR 구조. retinal cofactor의 11-cis ↔
  all-trans 이성화 = visual transduction. light → opsin 활성화 → transducin (Gαt)
  GDP→GTP → PDE → cGMP 가수분해 → CNG channel close → photoreceptor hyperpolarization.

### 2-5. Cryo-EM 혁명 (2013–현재)

- **1981** — Jacques Dubochet: 시료의 **vitrification** (액체 ethane plunge freeze)으로
  얼음 결정 없는 무정형 얼음 안에 분자 보존. cryo-EM 시료 표준화.
- **2013** — "**Resolution revolution**" — Cheng·Henderson·Frank 등이 direct
  electron detector (DDD, K2/K3, Falcon, DE-20) + 신호처리로 cryo-EM 해상도가 ~10 Å에서
  **~3 Å** 으로 도약. TRPV1 ion channel (Cheng·Julius 2013 *Nature*) 3.4 Å이 분기점.
- **2017** — Henderson, Frank, Dubochet **노벨화학상** (cryo-EM 개발 공로).
- **2020** — apoferritin (24-mer cage, 480 kDa) 1.22 Å cryo-EM (Naydenova·Russo 2020,
  Yip 2020 *Nature*) — 결정학을 분해능에서 사실상 따라잡음. 2024년엔 ~1.15 Å까지 도달.
- **2020년 이후** — 결정학·NMR을 빠르게 추월. PDB 신규 구조의 ~40%가 cryo-EM (2024).
- **Cryo-ET** — 세포 안의 in situ 구조 — 분자 cell biology와 구조생물학의 융합. 핵공
  복합체 (NPC, ~1000 단백질, ~120 MDa), 세포 안 ribosome 등 in situ.

### 2-6. AlphaFold 혁명 (2018–현재)

- **2018** — CASP13: AlphaFold 1 — 통계 모델 + DNN, GDT-TS ~58. 최초로 ML 모델이
  CASP 1위.
- **2020.11** — CASP14: **AlphaFold 2** — Transformer + 진화 정보 (MSA) + 기하학적
  attention. GDT-TS ~92 — "단백질 폴딩 문제 사실상 해결" 평가.
- **2021.07** — *Nature* 출판 + open source.
- **2022** — **AlphaFold DB** (EBI): 2.14억 단백질 예측 구조 공개.
- **2022.07** — **ESMFold** (Meta): MSA 없이 단일 시퀀스로 폴딩. 빠른 inference.
- **2024.05** — **AlphaFold 3**: 단백질·DNA·RNA·ligand·ion 복합체 통합 예측. diffusion
  기반 출력 변경.
- **2024.11** — **Boltz-1** (MIT, MIT 라이선스), **Chai-1** (Chai Discovery),
  **Protenix** (ByteDance) — AF3 수준의 오픈 모델.
- **2024.10** — 노벨화학상: Hassabis·Jumper (AlphaFold), Baker (단백질 설계).

### 2-6-1. 분자 카탈로그 — 외워둘 가치 있는 5개 거대 복합체

| 복합체 | 분자량 | 구성 | 기능 |
|---|---|---|---|
| **ATP synthase** (F₁F₀) | ~600 kDa | F₁: α₃β₃γδε (3 catalytic site); F₀: a·b₂·c₈–c₁₅ ring | proton motive force → ATP 합성, c-ring 회전 |
| **Ribosome 70S** | ~2.5 MDa | 30S (16S rRNA + 21 p) + 50S (23S + 5S rRNA + 34 p) | mRNA → 단백질 합성 (20 aa/sec 박테리아) |
| **Proteasome 26S** | ~2.5 MDa | 20S core (α₇β₇β₇α₇, 4 ring) + 19S regulatory | polyUb-K48 단백질 분해 |
| **Spliceosome** | ~4–5 MDa | 5 snRNP (U1, U2, U4, U5, U6) + 50+ 단백질 | pre-mRNA splicing, 2 transesterification step |
| **Nuclear Pore Complex (NPC)** | ~120 MDa | ~30 nucleoporin × 8 (8-fold symmetry) | 핵-세포질 macromolecule 수송, ~30 nm 채널 |

이들이 cryo-EM 혁명으로 ~3 Å 해상도에서 atom 수준으로 풀린 것이 2010년대 후반의 사건.

### 2-7. 단백질 설계 시대 (2018–현재)

- **2018–2020** — Baker lab: Rosetta-based de novo design — TIM-barrel, novel fold.
- **2021** — **RFdiffusion** (Baker lab): diffusion model로 단백질 backbone 생성.
- **2021–2022** — **ProteinMPNN** (Dauparas, Baker lab): 구조 → 시퀀스 역방향 폴딩.
- **2023–2024** — de novo 항체 설계, de novo binder 설계의 상용화 시작 (Generate
  Biomedicines, Cradle, Profluent 등).

---

## 3. 핵심 개념

### 3-0. 단백질 folding의 열역학

**Anfinsen dogma** (1957, RNase A refolding 실험, 1972 노벨상): "단백질의 native
structure는 시퀀스에 의해 thermodynamically 결정된다." 즉 변성된 단백질을 환경 회복
시 다시 native fold로 자발적으로 접힘.

```
ΔG_folding = ΔH - TΔS  ≈  -5 ~ -15 kcal/mol  (전형적 globular protein)

  ΔH < 0:  H-bond, van der Waals, salt bridge 형성
  -TΔS > 0:  conformational entropy 손실 (chain 자유도 ↓)
  +TΔS > 0:  hydrophobic effect (물 분자 자유도 ↑) — 사실상 folding의 추진력
```

**Levinthal paradox** (1969): 100 aa 단백질이 임의 conformation 탐색 시 우주 나이보다
오랜 시간 필요. 실제 folding은 µs–s. 답은 **folding funnel** (Wolynes·Onuchic 1990s) —
무한 평탄 random search가 아니라 깔때기 모양 자유에너지 풍경에서 native로 수렴.

**Chaperone**: 단독 folding이 어려운 단백질을 돕는 단백질.
- **HSP70** (DnaK in E. coli, ATP 의존): nascent chain 보호.
- **HSP60 / GroEL-GroES** (E. coli, 14-mer barrel + 7-mer cap, ~800 kDa): 챔버 안에서
  folding. 미스폴딩 단백질의 마지막 기회.
- **HSP90**: 신호 단백질 (steroid receptor, kinase) 의 conformation 유지.

### 3-1. 단백질 구조의 4단계

```
Primary (1°)
   amino acid 시퀀스 (선형)
   예: M-V-H-L-T-P-E-E-K-...

Secondary (2°)
   국소 hydrogen bonding 패턴
   ┌── α-helix      — 3.6 잔기/turn, i to i+4 H-bond
   ├── β-sheet      — parallel / antiparallel
   ├── β-turn       — 4-잔기 reverse turn
   └── coil / loop  — 무규칙

Tertiary (3°)
   전체 3D fold — sec. structure가 공간에서 배치된 형태
   예: TIM barrel, Rossmann fold, β-sandwich

Quaternary (4°)
   여러 polypeptide chain의 복합체 — homodimer, heterotetramer, ...
   예: hemoglobin α₂β₂
```

#### Secondary structure 예측·표기

DSSP (Define Secondary Structure of Proteins) 표기:

| 코드 | 의미 |
|---|---|
| H | α-helix |
| G | 3₁₀ helix |
| I | π-helix |
| E | β-strand |
| B | β-bridge |
| T | turn |
| S | bend |
| C / "−" | coil |

### 3-2. Fold 분류 — SCOP / CATH / ECOD

알려진 단백질 fold는 **유한**(~1500 종 추정). 단백질 시퀀스는 수억 개지만, 3D fold로
보면 비교적 작은 집합이다.

| 분류 | 운영 | 계층 | 특징 |
|---|---|---|---|
| **SCOP** (Structural Classification of Proteins) | MRC-LMB, Murzin | class → fold → superfamily → family → domain | 수동 큐레이션 |
| **SCOP2** | 2014–, graph 기반 | 더 유연 | |
| **CATH** | UCL, Orengo | Class → Architecture → Topology → Homologous superfamily | 반자동 |
| **ECOD** | UTSW, Grishin | 진화 중심, 다단계 | 가장 세밀 |

### 3-3. Domain 과 Motif

#### Domain — 독립적으로 접힐 수 있는 단위

```
한 단백질 = 1개 또는 여러 domain
예: kinase + SH2 domain + SH3 domain
       │          │         │
       └ 70 kDa   └ 10 kDa  └ 7 kDa
```

도메인은 진화의 단위 — 여러 단백질에 재사용된다. **Pfam, InterPro, SMART, CDD**가
도메인 카탈로그.

#### Motif — 짧은 sequence/structure 패턴

| Motif | 구조 | 기능 |
|---|---|---|
| **Zinc finger** | Cys₂-His₂ 등 Zn²⁺ 결합 | DNA 결합 (TF) — Sp1, GLI, ZFP, TFIIIA |
| **Leucine zipper** | 두 α-helix의 Leu 반복 (heptad d position) | dimerization — Fos, Jun, C/EBP, GCN4 |
| **Helix-turn-helix (HTH)** | DNA 결합 | 박테리아 TF — λ repressor, Cro, LacI |
| **β-barrel** | β-strand가 원통 모양 | porin (OmpF, OmpA, 막), GFP (11-strand barrel) |
| **Greek key** | β-sheet의 특정 topology | immunoglobulin fold (Ig domain, ~110 aa) |
| **Rossmann fold** | α/β/α, NAD/FAD 결합 (GxGxxG motif) | dehydrogenase — LDH, MDH, GAPDH |
| **TIM barrel** | (β/α)₈ barrel | 효소의 ~10% — triose-P isomerase (이름 유래), enolase, RuBisCO |
| **WD40 repeat** | 7개 blade β-propeller | scaffold — Gβ, WDR5, COP1 |
| **EF-hand** | helix-loop-helix Ca²⁺ binding | calmodulin, troponin C, parvalbumin |
| **SH2 domain** | phospho-Tyr 결합 (~100 aa) | 신호 전달 — Grb2, Src, STAT |
| **SH3 domain** | proline-rich (PxxP) 결합 (~60 aa) | 신호 전달 — Grb2, Src |
| **PH domain** | phosphoinositide 결합 | 막 표적 — Akt PH (PIP3 binding) |
| **Kringle** | 3 disulfide knot | plasminogen, hepatocyte growth factor |
| **EGF-like** | 6 cysteine, 3 disulfide | Notch, factor IX/X, fibrillin |
| **Death domain** | 6-helix bundle | apoptosis — FADD, TRADD, RIP |

### 3-4. 본질적 무질서 단백질 (Intrinsically Disordered Protein, IDP)

오랜 "**구조 = 기능**" 도그마의 예외. 어떤 단백질은 **고정된 fold 없이도 기능**한다.

- 인간 단백질의 ~30%가 IDP 영역(>30 잔기의 disordered region)을 갖는다.
- 대표 IDP/IDR 예시 (생리·병리):
  - **p53 N-말단 transactivation domain** (TAD, 1–60 aa) — MDM2 결합 시 induced fit으로
    α-helix 형성. p53의 ~37% 가 disordered.
  - **α-synuclein** (140 aa, 14 kDa) — 정상 시 IDP, 응집 시 amyloid fibril → 파킨슨병
    Lewy body. PD 환자 뇌척수액에서 oligomer 검출 가능.
  - **Tau** (4 isoform, 352–441 aa) — microtubule binding, hyperphosphorylation 후
    paired helical filament → 알츠하이머 NFT.
  - **FUS, TDP-43** (RNA-binding proteins) — low-complexity domain이 LLPS의 driver,
    ALS·FTD에서 응집.
  - **histone H1, H3 tail** — 핵 단백질의 IDP 영역.
- 기능: **transient binding**(여러 partner와 약하게), **regulation hub**, **liquid-
  liquid phase separation (LLPS)** 의 driver. p53 TAD가 MDM2·CBP·TFIIH 등 여러 partner와
  IDR-folding-upon-binding으로 동일 잔기를 다른 binding partner에 재사용.
- 측정: NMR (특히 강함, chemical shift dispersion 좁음), SAXS (radius of gyration 큼),
  single-molecule FRET, predictor (IUPred, PONDR, AlphaFold pLDDT < 50).

> AlphaFold가 어떤 잔기를 disordered로 예측(pLDDT 매우 낮음)하는 것은 "예측 실패"
> 가 아니라 **"여기는 본래 무질서함"** 일 가능성이 크다.

### 3-5. Conformational ensemble — 한 구조가 아니다

단백질은 **하나의 정적 구조** 가 아니라 여러 conformation 의 **앙상블**. PDB의 한
좌표는 그 중 한 snapshot.

- 효소의 substrate binding → conformational change.
- GPCR active vs inactive 상태.
- 알로스테릭(allosteric) 조절.
- IDP의 광범위한 conformation.

이를 보는 방법: MD simulation, NMR (J coupling, RDC, NOE), SAXS, FRET, cryo-EM의
heterogeneity classification (cryoDRGN).

### 3-6. 해상도(resolution) 와 신뢰도

#### 실험 구조

| 지표 | 의미 | 좋은 값 |
|---|---|---|
| **Resolution** | X-ray 회절 분해능 (Å), 작을수록 정밀 | < 2.0 Å good, < 1.5 Å excellent |
| **R-factor / R-free** | model-data 일치도 (0~1) | < 0.25, R-free - R < 0.05 |
| **B-factor** | 원자별 흔들림 (Å²) | < 30 stable |
| **Clashscore** | 원자 충돌 빈도 | < 10 |
| **Ramachandran outlier** | φ/ψ 각이 비정상인 잔기 | < 0.05% |

#### AI 예측 구조

| 지표 | 의미 |
|---|---|
| **pLDDT** | per-residue confidence (0~100). >90 매우 정확, 70~90 backbone OK, 50~70 모호, <50 disordered 가능성 |
| **PAE** (predicted aligned error, Å) | 잔기 i, j 간 상대 배치 오차 |
| **pTM / ipTM** | TM-score 예측 / interface TM-score 예측 |

PDB 형식의 B-factor 컬럼에 AlphaFold 결과의 **pLDDT 값** 이 들어간다(편의를 위해
재활용). 정량 모드가 다른 두 수치이니 주의.

---

## 4. 세부 영역

### 4-1. 실험 구조생물학

#### 4-1-1. X-ray crystallography

```
[단백질 정제 (mg 단위 순도)]
       │
       ▼
[결정화] ── 가장 어려운 단계
       │   조건 매트릭스 (pH × 염 × 침전제 × 온도) 수천 조건 screening
       ▼
[결정 mount, cryo-freeze]
       │
       ▼
[X-ray beam (synchrotron 또는 home source)]
       │
       ▼
[회절 패턴 수집] ── 수천 frame, 0.1–1° 단위 회전
       │
       ▼
[indexing, integration, scaling] ── XDS, DIALS, HKL2000
       │
       ▼
[phasing] ── molecular replacement (homolog 있으면), 또는 MAD/SAD (Se-Met)
       │
       ▼
[전자밀도 map] ── Fourier transform of structure factor
       │
       ▼
[model building] ── Coot, ARP/wARP
       │
       ▼
[refinement] ── PHENIX, REFMAC, BUSTER
       │
       ▼
[validation, deposit to PDB]
```

##### 한계

- 결정 자체가 안 만들어지는 단백질이 많다 (특히 막단백질, IDP).
- 결정 격자는 비생리적 — 인공 packing artifact.
- 정적 snapshot, dynamics 없음.

#### 4-1-2. NMR

용액 상태에서 isotope-label (¹⁵N, ¹³C, ²H) 단백질의 nuclei가 자기장 안에서 보이는
chemical shift, J-coupling, NOE (Nuclear Overhauser Effect) 등을 측정.

```
NMR 실험
   │
   ├── HSQC: ¹H-¹⁵N 또는 ¹H-¹³C 2D, "fingerprint"
   ├── NOESY: 5 Å 이내 ¹H-¹H 거리 정보
   ├── TOCSY: 같은 잔기 내 spin system
   ├── HNCA, HNCO, ...: 시퀀스 backbone assignment 위한 3D
   └── RDC: residual dipolar coupling — long-range orientation
              │
              ▼
[수백~수천 거리 제약 + dihedral 제약]
              │
              ▼
[structure calculation] — Xplor-NIH, CYANA, ARIA
              │
              ▼
[ensemble of 10–20 model]
```

##### 강점

- 용액 상태 — 생리적 조건
- 동역학 정보 (relaxation, μs–ms 운동)
- IDP에 특히 강함
- ligand binding의 chemical shift perturbation (CSP)

##### 한계

- 단백질 크기 ~30 kDa 위로 어려움 (peak overlap, slow tumbling)
- 단백질 등 큰 양 (~1 mM × 0.5 mL) 필요 — 비싸고 시간 ↑

#### 4-1-3. Cryo-EM (Cryo-Electron Microscopy)

```
[정제 단백질 ~0.1 mg/mL]
       │
       ▼
[grid에 spotting → 액체ethane에 plunge freeze] ── vitrification
       │     얇은 얼음에 분자가 무작위 orientation으로 분산
       ▼
[transmission EM imaging] ── direct electron detector, 자동화된 movie collection
       │     수십만 ~ 수백만 particle image
       ▼
[motion correction] ── MotionCor2
       │
       ▼
[CTF estimation] ── CTFFIND, gCTF
       │
       ▼
[particle picking] ── crYOLO, Topaz
       │
       ▼
[2D classification → 3D classification]
       │
       ▼
[3D reconstruction, refinement] ── RELION, cryoSPARC
       │
       ▼
[model building] ── Coot, ModelAngelo (DL automated)
       │
       ▼
[validation, deposit]
```

##### 강점

- 결정 불필요 — 단백질을 그냥 정제만 하면 됨
- 큰 복합체 (>100 kDa 위주, 1 MDa+ 어려움 없음)
- 막단백질, 거대 복합체에 유리
- Heterogeneity classification — 여러 conformation을 한 dataset에서 분리

##### 한계

- 작은 단백질 (<50 kDa) 어려움 (signal-to-noise)
- 해상도가 결정학만큼 높지 않은 경우 多 (~3 Å 표준, ~1.5 Å는 드묾)
- preferred orientation, denaturation at air-water interface

##### Cryo-ET (Cryo-Electron Tomography)

세포·조직의 얇은 절편(<300 nm)을 다각도에서 촬영 → tomogram. **in situ** 단백질
구조 — 살아있는 세포 안의 복합체. 해상도는 보통 ~20 Å, sub-tomogram averaging으로 ~4 Å.

### 4-2. 계산 구조생물학

#### 4-2-1. AlphaFold 2 — 어떻게 작동하나

**입력**: 단백질 시퀀스 + 그 단백질의 MSA(multiple sequence alignment) + template (있다면)

**핵심 아키텍처**:

```
Sequence + MSA + Templates
   │
   ▼
[Evoformer block × 48]      ─── MSA와 pair representation의 attention
   │                          (co-evolution 정보를 통한 distance 추정)
   ▼
Pair representation (L × L × c)
   │
   ▼
[Structure module × 8]      ─── invariant point attention,
   │                          각 잔기의 frame (R, t)를 update
   ▼
3D coordinates + pLDDT + PAE
```

##### MSA의 역할

진화 동안 함께 변하는 잔기 쌍 = 공간적으로 가까울 가능성(co-evolution). 수백~수천 종의
homolog 가 있으면 강한 신호. **Orphan protein** (homolog 없음) 은 AF2가 어려워하는
케이스.

##### CASP14에서의 도약

이전 SOTA: GDT-TS ~60 (Rosetta-based 등). AlphaFold 2: **~92** (실험 구조와 사실상
구별 불가능). 단백질 폴딩 문제의 50년 도전이 일단락.

#### 4-2-2. AlphaFold 3 — 모든 biomolecule

2024년 5월 *Nature* 출판.

- **확장된 입력**: 단백질 + DNA + RNA + 작은 분자(ligand) + 이온
- **출력 변경**: structure module → **diffusion module**. 좌표를 noise에서 denoise.
- **MSA 의존 ↓**: pair representation의 더 강한 사용.

##### 성능

- 단백질-ligand docking: SOTA AutoDock보다 정확.
- 단백질-DNA/RNA 복합체: 첫 통합 모델.
- 단백질-단백질 (Multimer 후속): ipTM 개선.

##### 한계

- ligand는 학습 데이터에 있던 비슷한 화합물에 강함, 진짜 새 분자에선 ↓.
- conformational ensemble 아니라 한 답.
- hallucination 가능 (low confidence 영역).

##### 라이선스 이슈

- AF3 weights: **CC-BY-NC** (학술 전용). 상업 사용 불가.
- 그래서 후속 오픈 모델들이 빠르게 부상.

#### 4-2-3. 오픈 후속 — Boltz, Chai, Protenix, RoseTTAFold All-Atom

| 모델 | 라이선스 | 출시 | 특징 |
|---|---|---|---|
| **AlphaFold 3** | weights CC-BY-NC | 2024.11 | 원조 |
| **Boltz-1** | **MIT** | 2024.11 | MIT, AF3 수준, 가장 자유 |
| **Boltz-2** | MIT | 2025 | + affinity 동시 예측 |
| **Chai-1** | Apache (코드) / non-commercial (weights) | 2024.09 | ESM embedding 옵션 |
| **Protenix** | **Apache 2.0** | 2025 | ByteDance, 학습 코드 공개 |
| **RoseTTAFold All-Atom** | BSD | 2024 | Baker lab, ligand 강점 |

##### 의사결정

- **상업 환경 + ligand**: Boltz-2 또는 Protenix
- **학술 + 가장 정확**: AlphaFold 3
- **빠른 단일 단백질**: ESMFold (MSA 불필요)
- **MSA 있는 정확한 monomer**: AlphaFold 2 (ColabFold)

#### 4-2-4. ESMFold — MSA 없이

Meta의 ESM-2 (15B) protein language model 의 embedding + structure head. **단일
시퀀스**만으로 3D 예측. MSA 만들기를 생략 → ~10초 / 단백질 (AF2의 ~수십 분 대비).

- AlphaFold DB의 보완: **ESM Atlas** — 6.17억 metagenomic 단백질 예측 구조.
- 정확도: AF2 대비 약간 낮음, orphan에 더 강함.

### 4-3. 단백질 설계 (Protein Design)

#### 4-3-1. 역방향 폴딩(Inverse Folding) — 구조 → 시퀀스

| 도구 | 특징 |
|---|---|
| **ProteinMPNN** (Dauparas 2022) | 표준, 무료, fast. 학습 데이터 PDB 전체 |
| **ESM-IF** (Meta) | ESM-2 backbone, in-context |
| **PiFold** | graph attention |
| **LM-Design** | LM과 결합 |

```bash
# ProteinMPNN: 백본 좌표(.pdb) → 새 sequence
python protein_mpnn_run.py \
    --pdb_path target.pdb \
    --num_seq_per_target 32 \
    --sampling_temp 0.1 \
    --out_folder out/
```

#### 4-3-2. De novo design — 시퀀스도 구조도 새로

| 단계 | 도구 |
|---|---|
| 1. backbone 생성 | **RFdiffusion** (Baker lab), Chroma, FrameDiff |
| 2. sequence 설계 | **ProteinMPNN** |
| 3. 평가 / 필터 | AlphaFold 2 self-consistency, Rosetta |
| 4. 실험 검증 | 합성 + binding/activity assay |

##### Baker lab의 대표 성과

- 신규 fold 단백질 (TIM-barrel, β-barrel) — 자연에 없는 새 fold.
- **Top7** (Kuhlman 2003 *Science*) — 자연에 없는 fold, 디자인된 첫 단백질. αβ topology.
- **De novo binder** — 특정 표적에 결합하는 단백질. SARS-CoV-2 spike binder (Cao 2020
  *Science*), IL-2 mimic (Silva 2019 *Nature* — IL-2와 같은 receptor binding이지만
  부작용 적음, "neoleukin-2/15"), TGFβ binder, **mini-protein vaccine**.
- **De novo enzyme** — Kemp eliminase, Diels-Alderase, retro-aldolase (Röthlisberger
  2008 *Nature*) — RosettaDesign 합리적 활성 부위 설계.
- **De novo 항체** — 2023–2024년 본격화 (Bennett·Watson 2024 *Nature*).
- **De novo signaling complex** — co-localized 멀티-subunit binder.

2024년 노벨화학상의 절반이 Baker lab의 단백질 설계 공로.

#### 4-3-3. 상업화

- **Generate Biomedicines** — 단백질 신약 설계 platform.
- **Cradle.bio** — 단백질 최적화 SaaS.
- **Profluent** — protein LM 기반 디자인.
- **Isomorphic Labs** (DeepMind spinout) — AF3 + 디자인 통합.

### 4-4. Docking과 가상 스크리닝(VS)

#### 4-4-1. Protein-ligand docking

작은 분자(ligand)가 단백질의 어디에 어떻게 결합하는지를 예측.

| 도구 | 알고리즘 | 비고 |
|---|---|---|
| **AutoDock Vina** | scoring function + 검색 | 무료, 표준 |
| **Glide** (Schrödinger) | 정밀 scoring | 상용 |
| **GOLD** | genetic algorithm | 상용 |
| **DiffDock** (Corso 2022) | diffusion model | 학습 기반 |
| **Boltz-2** | AF3 풀 model + affinity head | SOTA (2025) |

##### 한계

- scoring function의 정확도가 여전히 부족 (실제 ΔG와 R² ~0.5).
- 단백질 측은 보통 rigid (induced fit 무시).
- 새로운 결합 사이트 발견은 어렵 (allosteric).

#### 4-4-2. Protein-protein docking

| 도구 | 비고 |
|---|---|
| **ClusPro** | 무료 web server, FFT-based |
| **HADDOCK** | 실험 제약 통합 |
| **AlphaFold-Multimer** | DL, 표준 |
| **Boltz** | AF3 수준 + open |

#### 4-4-3. Virtual screening (VS)

수십만~수십억 화합물 라이브러리를 docking으로 빠르게 평가. **Enamine REAL space**
(38B+ compound), **ZINC** (1.4B+) 등 가상 라이브러리.

```
[화합물 DB (1B)]
   │
   ▼
[빠른 docking 또는 ligand-based filter] ──→ top 1M
   │
   ▼
[더 정밀한 docking] ──→ top 10k
   │
   ▼
[MD + free energy 계산] ──→ top 100
   │
   ▼
[실험 검증]
```

### 4-5. 분자 동역학(Molecular Dynamics, MD)

#### 원리

Newton의 운동방정식을 모든 원자에 대해 femtosecond 단위로 적분.

```
F = -∇U(x)     ── potential energy의 gradient = force
m·a = F        ── acceleration
v_t+1 = v_t + a·Δt
x_t+1 = x_t + v_t·Δt
```

force field (U): bond + angle + dihedral + nonbond (electrostatic + van der Waals).

#### 도구

| 도구 | 비고 |
|---|---|
| **GROMACS** | 무료, 가장 빠름 |
| **AMBER** | 표준 force field |
| **NAMD** | 큰 system 강함 |
| **OpenMM** | Python API, ML 통합 친화 |
| **CHARMM** | 클래식 |

#### 시간 스케일

| 운동 | 시간 |
|---|---|
| Bond vibration | ~1 fs |
| Side chain rotation | ~ps |
| Loop motion | ~ns |
| Domain motion | ~µs |
| Folding (작은 단백질) | ~µs–ms |
| Conformational change (큰 복합체) | ~ms–s |

전형적 MD run: 100 ns ~ µs. 표준 GPU 하루 운영으로 100 ns 가 평균.

#### Enhanced sampling — 시간 한계 극복

- **Replica exchange (REMD)** — 여러 온도 ensemble을 교환.
- **Metadynamics** — collective variable 따라 bias 추가.
- **Umbrella sampling** — window별 free energy.
- **Markov state model (MSM)** — 짧은 simulation을 통계로 연결.

#### MLFF (Machine Learning Force Field)

전통 force field는 정확도 한계. 양자역학(QM) 수준 정확도 + classical MD 속도를 노린
ML 기반 force field:

- **ANI** (Roitberg) — 가벼움.
- **NequIP**, **Allegro** (Smidt) — equivariant GNN.
- **MACE** (Csányi, Batatia) — SOTA 정확도.
- **Orb-D3** — Orbital Materials.

생체분자의 양자 수준 정확도 simulation을 가능케 함 — 2026년 frontier.

### 4-6. RNA 구조

RNA도 단백질 못지않게 복잡한 구조를 갖는다. ribosome, riboswitch, IRES, group I/II
intron, tRNA, miRNA precursor 등.

#### 대표 RNA 구조

- **tRNA** (~76 nt, L-shape) — 1974 Kim·Rich, Klug. 첫 핵산 3D 구조. anticodon loop +
  acceptor stem (CCA-3'). 20+ modified base (m1A, ψ, D, m5C 등).
- **Hammerhead ribozyme** — 자기 절단 RNA, 50 nt. ribozyme의 첫 구조.
- **Group I intron** (Tetrahymena, Cech 1989 노벨화학상) — RNA self-splicing.
- **Riboswitch** — 5'UTR이 ligand 직접 결합 (FMN, TPP, lysine, glycine 등) → 구조
  변화로 전사·번역 조절. 박테리아 약물 표적.
- **HIV TAR**, **HIV RRE** — 바이러스 조절 RNA.
- **HOTAIR**, **NEAT1**, **MALAT1** — 긴 비코딩 RNA (lncRNA), 핵 구조·암.

#### Secondary 구조 vs Tertiary

- **Secondary**: stem-loop, hairpin, internal loop, bulge — Watson-Crick + G-U
  wobble.
- **Tertiary**: pseudoknot, kissing loop, A-minor motif.

#### 예측 도구

- **RNAfold** (Vienna package) — secondary 예측의 표준.
- **mfold** — 클래식.
- **RoseTTAFold-NA** (Baker) — secondary + 3D.
- **AlphaFold 3** — RNA 3D.
- **RhoFold** — DL.

CASP15 (2022) 부터 RNA structure가 별도 카테고리. 단백질만큼 성숙하진 않음.

### 4-7. 막단백질 (Membrane Protein)

생리적으로 가장 중요하지만 (신약 표적의 ~60%) 구조 결정이 가장 어려운 부류.

#### 어려움

- 결정화: 친수성 표면이 없어 결정 안 만들어짐. detergent micelle 안에서 정제.
- NMR: 막 환경 reconstitute 어려움.
- Cryo-EM: 막단백질 cryo-EM이 결정학 이전을 추월 (2017+).

#### GPCR — 구조 혁명

- **2000** — rhodopsin (Palczewski) — 첫 GPCR 구조. retinal cofactor 가 Schiff base로
  Lys296 결합. light가 11-cis → all-trans 이성화를 trigger.
- **2007** — **β₂-adrenergic** 첫 구조 (Kobilka). T4 lysozyme fusion으로 결정화 trick.
  adrenaline·albuterol 등 β-agonist의 분자 기제 규명.
- **2011** — Rasmussen·Kobilka: β₂AR–Gs 복합체 활성상태 구조. nanobody Nb35 사용.
- **2011** — A2A adenosine, 다른 GPCR 줄지어 풀림. opioid receptor (μ, δ, κ), CXCR4,
  dopamine D3, histamine H1, M2/M3 muscarinic 등.
- **2017** — Cryo-EM이 GPCR-G protein 복합체 routine 풀이. calcitonin receptor-Gs
  (Liang 2017 *Nature*) 가 분기점.
- **2024** — AF3로 GPCR-ligand prediction.

##### GPCR의 7TM 구조

7개 trans-membrane α-helix (TM1–TM7) + intracellular loop (ICL1–3) + extracellular
loop (ECL1–3). 활성화 시 **TM6 cytoplasmic end가 14 Å 바깥쪽으로 회전** — Gα subunit
binding site 노출. ligand → conformational change → Gα GDP→GTP → downstream
(adenylate cyclase / PLC / Rho 등).

**약물 표적으로서**: FDA 승인 약물의 ~34%가 GPCR 표적 (Hauser 2017 *Nat Rev Drug Discov*).
β-blocker (propranolol, metoprolol, atenolol — β-adrenergic), AT1R blocker (losartan,
valsartan — 혈압), antihistamine (loratadine, cetirizine — H1), antipsychotic
(haloperidol, clozapine — D2, 5-HT2A), opioid (morphine, fentanyl — μ-OR).

##### GPCR DB

- **GPCRdb** — 모든 GPCR 시퀀스·구조·ligand·신약.
- **Protein Data Bank** — 수백 GPCR 구조.

#### Ion channel, transporter

- **K⁺ channel (KcsA, Kv1.2, hERG 등)**: MacKinnon 노벨화학상 2003. **TVGYG selectivity
  filter** 가 K⁺ (~2.8 Å)을 dehydrate 후 carbonyl O로 정확히 fit; Na⁺ (~1.9 Å)은 너무
  작아 거부. K⁺ 흐름속도 ~10⁸/sec — diffusion limit에 가까움. hERG K⁺ channel 차단
  신약은 QT prolongation 부작용 → FDA hERG screening 의무.
- **Na⁺ channel (Nav1.1–1.9)**: 활동전위, 국소 마취제(lidocaine), 진통제(carbamazepine).
- **Ca²⁺ channel (Cav)**: nifedipine·amlodipine (혈압).
- **ABC transporter**: ATP-binding cassette. 인간 49개. CFTR (cystic fibrosis,
  ΔF508 변이가 백인 발생률 1/2500), MDR1/P-gp (다제내성), ABCA1 (HDL formation).
- **GLUT** (SLC2 family, MFS fold): glucose transporter. GLUT1 (적혈구·BBB),
  GLUT2 (간·췌장 β-cell), GLUT4 (근육·지방, insulin-responsive).
- **Aquaporin** (Agre 2003 노벨화학상): 물 분자 transport, NPA motif.

### 4-8. 생체분자 응축물 (Biomolecular Condensate)

LLPS (liquid-liquid phase separation) — 단백질·RNA 가 막 없이 액상 응축물 형성.

- **P-body, stress granule, nucleolus, Cajal body, PML body** 등.
- 주된 driver: IDP + RNA 결합 + multivalent interaction. low-complexity domain
  (LCD), prion-like domain (PLD), Arg/Tyr rich tract, polyQ/polyG tract.
- 대표 인자: **FUS** (526 aa, ALS 변이), **TDP-43** (414 aa, ALS·FTD), **hnRNPA1**,
  **EWS·FLI1** (Ewing sarcoma fusion), **MED1·BRD4** (transcriptional condensate),
  **G3BP1·2** (stress granule), **NPM1** (nucleolus의 amphiphilic scaffold).
- Hyman, Brangwynne, Rosen 등이 2010년대 중반부터 부상시킴.
- 신호전달·전사·스트레스 응답에 중요. CSK·SOS-RAS 응축물, T cell receptor (TCR)
  signaling cluster (LAT condensate, Rosen).

#### 단백질 구조의 정량 감각

- Globular 단백질 평균 밀도: ~1.35 g/cm³ (소금기 있는 결정 ~1.2 g/cm³).
- 단백질 1 nm³당 평균 ~1 잔기. 50 kDa 단백질의 부피 ~60 nm³ (~5 nm 지름의 구).
- 활성부위 pocket: 평균 ~500 Å³, druggable threshold 200–800 Å³.
- 친수성/소수성 분포: globular 단백질 표면의 ~80%는 친수성, 코어는 ~80% 소수성
  (Lys/Arg/Asp/Glu/Asn/Gln/Ser/Thr → 표면, Val/Leu/Ile/Phe/Met → 코어).

구조생물학 입장에선 새로운 분야 — "구조 없는 응집(condensate)" 이 어떻게 기능하나.

---

## 5. 주요 연구 방법

### 5-1. PDB — 데이터 표준

**Protein Data Bank** (1971–), 22만+ 구조 (2026).

- 운영: RCSB (US), PDBe (EBI, EU), PDBj (Japan), BMRB (NMR).
- 라이선스: CC0 (public domain).
- 형식: `.pdb` (옛), `.cif` / `.mmCIF` (새 표준), `.bcif` (binary, 빠른 로드).

### 5-2. AlphaFold DB

EBI 운영. UniProt의 거의 모든 단백질에 대한 AF2 예측. **2.14억 구조**.

```bash
# UniProt ID로 다운로드
curl -O https://alphafold.ebi.ac.uk/files/AF-P68871-F1-model_v4.cif
```

각 구조의 B-factor 자리에 **pLDDT** 값이 들어가 있음.

### 5-3. ESM Atlas

Meta의 ESM Atlas. metagenome 단백질의 ESMFold 예측 구조 — **6.17억** (2023).

### 5-4. 시각화 도구

| 도구 | 용도 | 강점 |
|---|---|---|
| **PyMOL** | 데스크탑 표준, 논문 그림 | scripting |
| **ChimeraX** | UCSF, cryo-EM 강함 | 큰 system |
| **Coot** | model building | 결정학자 표준 |
| **Mol*** | 웹 표준 (PDB site) | embed 친화 |
| **py3Dmol / nglview** | Jupyter 안 | 노트북 통합 |
| **VMD** | MD 시각화 | trajectory |

### 5-5. 구조 비교·검색

| 도구 | 용도 |
|---|---|
| **Foldseek** | 구조 기반 fast search — BLAST의 구조판, 3Di alphabet |
| **DALI** | 클래식 구조 정렬, 정확 but 느림 |
| **TM-align** | pairwise, TM-score 표준 |
| **US-align** | 후속, 복합체·RNA |
| **MASTER** | sub-structure motif 검색 |
| **GeSS** | geometric structure search |

**Foldseek** (Steinegger 2022)는 구조를 글자 시퀀스로 인코딩(3Di)해서 BLAST 속도로 구조
search. AlphaFold DB의 2.14억 구조를 며칠 안에 클러스터링 가능 → "**structure space**의
새 지도".

### 5-6. 측정값

| 지표 | 의미 | 좋은 값 |
|---|---|---|
| **RMSD** | 원자 좌표 평균 제곱근 차 (Å) | < 2 similar |
| **TM-score** | 길이 정규화 fold similarity (0–1) | > 0.5 same fold, > 0.8 same family |
| **GDT-TS, GDT-HA** | global distance test | > 70 good |
| **lDDT** | local distance difference test | > 70 good |
| **DockQ** | docking 품질 | > 0.49 acceptable, > 0.8 high |

---

## 6. 현재 미해결 문제

### 6-1. Conformational ensemble — 한 답이 아니라 여러 답

AlphaFold는 single best guess를 출력. 그러나 단백질은 여러 conformation의 ensemble.
GPCR active/inactive, IDP의 광범위한 ensemble, allosteric site의 동적 변화 — 모두 한
구조로 표현 불가. 이를 보는 방법: AF2 with masked MSA, cryoDRGN, MD + ML.

### 6-2. 거대 복합체 + dynamics

ribosome, replisome, spliceosome 같은 거대 복합체의 동적 작동. cryo-EM이 정적 상태는
풀지만 전이 상태는 미흡. **시간 분해(time-resolved)** cryo-EM (mix-and-spray)이 신
방법.

### 6-3. 막단백질 ligand binding accuracy

GPCR-ligand, ion channel의 ligand-bound 상태 예측은 AF3로도 RMSD ~2–3 Å 정도. 신약
설계에 필요한 <1 Å 정확도는 아직.

### 6-4. IDP·LLPS

IDP의 ensemble 표현·예측 자체가 아직 표준화 안 됨. LLPS condensate의 분자 구성·동역학
분석은 새로운 frontier — single-molecule, super-resolution + MD가 통합돼야.

### 6-5. RNA structure

CASP15 RNA 카테고리는 protein만큼 못 푼다. RNA 학습 데이터 (~5000 PDB) 가 단백질
(~22만) 대비 너무 적음. 합성 RNA structure data 확장이 필요.

### 6-6. Catalytic mechanism

효소의 transition state, proton transfer 같은 catalytic step은 양자역학 수준이 필요.
classical MD로는 부정확. QM/MM, neural network potential의 정밀화가 필요.

### 6-7. Cell context

PDB·AF DB의 구조는 isolated single protein. 실제 세포 안의 **crowding, post-
translational modification, complex partner** 영향이 보이지 않음. Cryo-ET + in-cell
NMR + spatial proteomics 통합이 답.

---

## 7. 미래 방향

### 7-1. AF3-level open models의 확산

Boltz, Chai, Protenix 등의 오픈 모델이 AF3와 격차를 빠르게 좁히는 중. 2026년 표준은
**오픈 + 무료 + 상업 가능**으로 옮겨갈 것.

### 7-2. Diffusion + protein design

RFdiffusion, Chroma 같은 diffusion이 단백질 설계의 표준. 다음 단계:
- **target-conditioned design** — "이 단백질에 binding하는 새 단백질을 만들어줘"
- **function-conditioned** — "이런 활성을 가진 효소를 만들어줘"
- **multi-target / antifragile** — 변이에 강한 설계

### 7-3. Protein LM의 확장

ESM-2/3, ProGen, ProtGPT 등 protein LM이 시퀀스 생성 + 표현 학습. structure-aware LM
(SaProt, ESM3) 의 부상.

### 7-4. Cryo-ET와 in-cell 구조

세포 안의 분자 visualization이 점차 표준으로. Sub-tomogram averaging + DL로 ~3 Å 해상도.
"분자 cell biology" 의 시대.

### 7-5. AI agent for structural biology

LLM agent가 단백질 정제 protocol 작성, 결정화 조건 추천, model building 자동화. 2024–
2025 시범 단계.

### 7-6. MLFF의 보편화

NequIP, MACE 같은 ML force field가 일반 MD를 대체하기 시작. QM 수준 정확도 + classical
속도 — 효소 catalysis, ligand binding free energy 의 정확도 도약.

### 7-7. 합성생물학 통합

de novo design + 합성생물학 — 새 효소·새 신호경로·새 진단 도구 설계. Baker lab과
Voigt lab의 융합 방향.

---

## 8. 참고

### 8-1. 교과서

- **Branden & Tooze, *Introduction to Protein Structure*** (2판, 1999) — 입문 표준.
- **Petsko & Ringe, *Protein Structure and Function*** — 간결한 입문.
- **Lesk, *Introduction to Protein Architecture*** — fold·domain 중심.
- **Drenth, *Principles of Protein X-Ray Crystallography*** — 결정학 표준.
- **Cavanagh, *Protein NMR Spectroscopy*** — NMR 표준.
- **Frank, *Three-Dimensional Electron Microscopy of Macromolecular Assemblies***
  — cryo-EM 표준.

### 8-2. 데이터·도구 자원

| 자원 | 무엇 |
|---|---|
| **RCSB PDB** | 실험 결정 구조 |
| **AlphaFold DB** | AF2 예측, 2.14억 구조 |
| **ESM Atlas** | ESMFold 예측, 6.17억 구조 |
| **SCOPe / CATH / ECOD** | fold 분류 |
| **Pfam / InterPro** | 도메인 |
| **GPCRdb** | GPCR 전용 |
| **EMDB** | cryo-EM map |
| **BMRB** | NMR data |
| **OPM** | Orientations of Proteins in Membranes |

### 8-3. 관련 트랙

- 데이터·도구 측: [for-ai/data/structural](../for-ai/data/structural)
- 작업: [for-ai/tasks/structure-prediction](../for-ai/tasks/structure-prediction),
  [for-ai/tasks/docking](../for-ai/tasks/docking)
- 인접 분야: [단백질체학(Proteomics)](proteomics), [시스템생물학(Systems
  Biology)](systems-biology)

### 8-4. 학회·저널

- **ACA** (American Crystallographic Association).
- **3DEM Gordon Conference** — cryo-EM.
- **ENC** (Experimental NMR Conference).
- **CASP** (Critical Assessment of Structure Prediction) — 격년, 표준 평가.
- 저널: *Nature Structural & Molecular Biology*, *Structure*, *Acta Crystallogr D*,
  *J Mol Biol*, *Protein Science*, *Nature*, *Science*.

### 8-5. 온라인 자원

- **PDB-101** — PDB의 입문 자료.
- **Cryo-EM Tutorials** (cryoSPARC, RELION 사이트).
- **AlphaFold tutorials** (DeepMind, ColabFold).
- **CCP4 school** — 결정학 표준 교육.
- **Rosetta Commons workshop** — 단백질 설계.

---

### 8-6. 구조생물학의 분자 카탈로그 (외워두면 좋은 12개)

| 분자 | 크기 | 첫 구조 / 인물 | 의의 |
|---|---|---|---|
| **Myoglobin** | 153 aa | 1958 Kendrew (1962 노벨) | 첫 단백질 구조 |
| **Hemoglobin** | α₂β₂, 574 aa | 1959 Perutz (1962 노벨) | 알로스테릭 cooperative |
| **Lysozyme** | 129 aa | 1965 Phillips | 첫 효소 메커니즘 |
| **DNA double helix** | 2 strand | 1953 Watson·Crick·Franklin | 유전 분자 |
| **tRNA** | 76 nt | 1974 Kim·Rich·Klug | L-shape, 첫 핵산 3D |
| **Photosynthetic RC** | 4 subunit | 1985 Deisenhofer (1988 노벨) | 첫 막단백질 |
| **HIV protease** | 99 aa × 2 | 1989 Navia | SBDD 시작 |
| **Bacteriorhodopsin** | 248 aa | 1990 Henderson | 첫 EM atomic model |
| **K⁺ channel (KcsA)** | 4-mer | 1998 MacKinnon (2003 노벨) | ion selectivity |
| **Rhodopsin / β₂AR** | 7TM | 2000/2007 (2012 노벨) | GPCR의 시작 |
| **Ribosome 70S** | ~2.5 MDa | 2000 Ramakrishnan·Steitz·Yonath (2009 노벨) | rRNA catalysis |
| **ATP synthase F₁** | α₃β₃γ | 1994 Walker (1997 노벨) | 회전형 nano-motor |

*"우리는 구조를 보지 않고는 생명을 이해할 수 없다. 화학은 본질적으로 3차원이다."*
— Linus Pauling (paraphrase, 1939).

*"AlphaFold는 답을 준 게 아니라 새로운 질문을 던졌다. 이제 우리는 '구조' 가 아니라
'행위'를 봐야 한다."* — Demis Hassabis (paraphrase, 2024 Nobel lecture).
