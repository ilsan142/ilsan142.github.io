---
title: 대사체학 (Metabolomics)
parent: 생물학 분야별 (Bio Fields)
nav_order: 9
---

# 대사체학 (Metabolomics)
{: .no_toc }

세포·조직·생명체가 만들어내고 소비하는 작은 분자(small molecule)의 종합 — 가장 표현형에 가까운 omics.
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

**대사체학(Metabolomics)** 은 한 생명 시스템(세포·조직·체액·개체)에 존재하는 **모든 작은
분자(metabolite)의 종합(metabolome)** 을 측정·분석하는 학문이다. 여기서 "작은 분자"는
관례적으로 **분자량 1500 Da 미만**(보통 50–1500 Da 범위)을 가리킨다. 단백질·핵산 등의
거대분자가 아니라 이들의 "기질·산물·신호분자"인 작은 화학종들 — 당, 아미노산, 지방산,
핵산 단량체, 비타민, 호르몬, 약물 대사물, 환경 화합물 — 이 대상이다.

### 1-2. 다른 omics와의 위치 — 가장 phenotype에 가까운 층

```
[유전형(genotype) → 표현형(phenotype)]

DNA (Genome)
   │  ── 무엇이 가능한가
   ▼
RNA (Transcriptome)
   │  ── 무엇이 의도되었나
   ▼
Protein (Proteome)
   │  ── 무엇이 만들어졌나
   ▼
Metabolite (Metabolome)   ← 무엇이 실제 일어나고 있나 (현재형)
   │
   ▼
Phenotype (질환·표현형)
```

대사체는 **유전·환경·식이·약물·미생물·시간**의 모든 영향이 누적된 끝점이다. 두
사람의 게놈이 99.9% 같아도, 대사체는 식사·운동·시간대에 따라 시시각각 다르다. 이
"실시간성"이 대사체학의 매력이자 도전.

### 1-3. 단어의 역사

- **1971** — Pauling, Robinson: "Quantitative Analysis of Urine Vapor and Breath by
  Gas-Liquid Partition Chromatography" — 사실상 첫 metabolomic 시도.
- **1998** — Oliver Steve: "metabolome" 단어 처음 사용 (효모 functional genomics
  맥락).
- **1999** — Nicholson et al.: "metabonomics" (NMR 기반, 약리 응용 강조) 단어 등장.
- **2000년대 초** — "metabolomics" 가 표준 단어로 정착.

현재 *metabolomics* 는 일반적인 큰 우산 용어, *metabonomics* 는 약리·임상 응용을 강조할
때 가끔 사용. 학회는 **Metabolomics Society** (2004 설립).

### 1-4. 분야의 도전 — proteomics·transcriptomics와 다른 점

| 차원 | Transcriptomics | Proteomics | **Metabolomics** |
|---|---|---|---|
| 분자 종류 | 4 nt × 위치 | 20 aa × 위치 + PTM | **수백 가지의 화학 구조** (보편 알파벳 없음) |
| 동일성 검증 | 시퀀스 정렬 | peptide 검색 | **표준품(standard)이 있어야 함** |
| 절대 정량 | TPM | TMT/SILAC | mM 단위 절대 정량 가능 (표준 있을 때만) |
| Dynamic range | 10⁵ | 10¹⁰ | 10⁹ |
| 풀 식별 비율 | ~95% | ~70% | **~30%** (untargeted) |

가장 큰 차이는 **알파벳이 없다** 는 것. 단백질은 20종 아미노산의 polymer이고 RNA는 4종
nucleotide의 polymer라서, 시퀀스 정렬이라는 단일한 데이터구조로 거의 모든 분자를
표현·검색할 수 있다. 그러나 metabolite는 작은 화학물질들의 **잡탕**이다 — 당(glucose,
fructose, ...), 아미노산(20+ 비-단백질 아미노산), 지방산(수백 종), 핵산, 호르몬, 약물,
환경 화합물, 미생물 대사물. 각자가 별개의 화학 구조이고, 표준품을 사야 정확히 무엇인지
확신할 수 있다. 이 때문에 **annotation**(peak가 어느 metabolite인지 알아내기) 이
대사체학의 평생 숙제가 되어 있다.

---

## 2. 역사와 이정표

### 2-1. 선사 시대 — 비주얼 대사체학

- **고대 그리스·이집트·인도** — 소변의 색·맛·냄새·결정 형성으로 질병 진단(당뇨의
  단 소변, 단풍시럽뇨병의 단 냄새). 일종의 "감각 대사체학".
- **1857** — Louis Pasteur: 유산균 발효의 lactic acid 생산을 정량.
- **1932** — Hans Krebs: **TCA cycle(citric acid cycle)** 발견 — 대사 경로 연구의
  시작.

### 2-2. 화학·분석 시대 (1950–1990)

- **1948** — Beadle & Tatum: "one gene, one enzyme" 가설. Neurospora의 영양 요구
  돌연변이로 metabolite 합성 경로 추적.
- **1958** — Stein & Moore: amino acid analyzer — 자동화된 amino acid 정량. (1972
  노벨상)
- **1960** — Linus Pauling: orthomolecular medicine 제안, 소변·호흡의 분석.
- **1970년대** — **newborn screening** 시작 — Guthrie test (PKU 진단을 위한
  phenylalanine 측정, 1963년 시작). 지금까지도 가장 성공한 임상 대사체학 응용.
- **1980년대** — GC-MS 가 약물·환경 화합물 분석의 표준이 됨. NMR 기술이 1H, 13C, 31P
  로 확장.

### 2-3. Omics 시대 진입 (1998–2010)

- **1998** — Oliver: "metabolome" 단어.
- **1999** — Nicholson lab: NMR 기반 metabonomics, 약리학 응용.
- **2002–2005** — HMDB (Human Metabolome Database, David Wishart, U Alberta) 시작.
  2007년 정식 출시 — 인간 metabolite의 표준 카탈로그.
- **2005** — **METLIN** (Siuzdak, Scripps) — 대규모 MS² spectrum DB.
- **2007** — Nature Reviews에 "metabolomics" 특집호. 분야의 정착.
- **2009–2010** — **MassBank** (일본), **MoNA**(MassBank of North America), GMD
  (Golm Metabolite Database) 등 동시 부상.

### 2-4. High-resolution MS·integration (2010–2020)

- **2010년대** — Orbitrap, Q-TOF가 대사체학으로 진입. ppm 정확도가 untargeted
  metabolomics를 가능케 함.
- **2012** — **XCMS Online** (Siuzdak, Scripps) — untargeted MS 데이터 처리의 웹 표준.
- **2015** — **MetaboAnalyst** (Xia, McGill) — 대사체학 통계·pathway 분석의 표준 웹
  도구.
- **2016–2017** — **GNPS** (Global Natural Product Social Molecular Networking,
  Dorrestein lab) — molecular networking + spectral library 통합 플랫폼.
- **2019** — **SIRIUS + CSI:FingerID** (Böcker, Jena) — in silico fragmentation으로
  unknown metabolite 식별의 정확도 도약.

### 2-5. AI·확장 시대 (2020–현재)

- **2020–2022** — DL 기반 retention time, CCS(collision cross section), MS² 예측 모델
  부상.
- **2023–2024** — **DiffMS** — diffusion model로 spectrum → molecule 직접 생성.
- **2023** — **NMR Biobank** (UK Biobank): 250,000명의 혈장 NMR 측정 공개. 인구
  규모의 대사체 코호트.
- **2024** — **lipidomics atlas** (Cross-tissue), microbiome-derived metabolite 통합
  연구 폭증.
- **2025** — single-cell metabolomics 의 실험 protocol 발표 증가 (SpaceM, scMS).

---

## 3. 핵심 개념

### 3-1. Metabolite의 분류

대사체는 기능·기원으로 다음과 같이 나뉜다.

> 인간 metabolome의 전체 크기는 HMDB 5.0 기준 **~250,000 entry** (이 중 절반 이상은
> microbial·식이·약물 유래). "core" endogenous metabolite는 **~3,000–5,000**으로 추정.
> 비교: 인간 단백질은 ~20,000 유전자 × 평균 50 proteoform, RNA는 ~80,000 transcript.

```
Metabolite
   │
   ├── 1차 대사 (Primary metabolism)
   │     │   ── 생명 유지 필수, 모든 종에 보편
   │     ├── 탄수화물: glucose, fructose, sucrose, lactate
   │     ├── 아미노산: 20 단백질 amino acids + ornithine, citrulline
   │     ├── 지방산: palmitate, oleate, ...
   │     ├── 핵산: ATP, GTP, UDP-glucose, NAD(P)H
   │     ├── 비타민·조효소: FAD, CoA, biotin
   │     └── TCA cycle 중간체: citrate, α-KG, succinate, fumarate, malate
   │
   ├── 2차 대사 (Secondary metabolism)
   │     │   ── 종 특이적, 환경 적응·방어
   │     ├── 식물: alkaloid (caffeine, morphine), terpenoid, flavonoid
   │     ├── 진균: penicillin, aflatoxin
   │     └── 세균: antibiotic, siderophore
   │
   ├── 지질 (Lipid) — 별도 분야 lipidomics
   │     ├── fatty acyl (saturated, mono-/poly-unsaturated)
   │     ├── glycerolipid: TAG, DAG, MAG
   │     ├── glycerophospholipid: PC, PE, PS, PI, PA, PG
   │     ├── sphingolipid: ceramide, SM, GlcCer
   │     ├── sterol: cholesterol, bile acid, steroid hormone
   │     ├── prenol: ubiquinone, vitamin K
   │     ├── saccharolipid: lipid A (LPS)
   │     └── polyketide
   │
   ├── 외인성 (Xenobiotic)
   │     ├── 약물 + 약물 대사물
   │     ├── 환경 오염물(PFAS, PCBs)
   │     └── 식이 화합물 + 식이 metabolite
   │
   └── 미생물 유래 (Microbial)
         ├── SCFA (short-chain fatty acid): acetate, propionate, butyrate
         ├── 담즙산(bile acid) 2차 modification
         ├── TMAO (trimethylamine N-oxide) — 심혈관 위험
         ├── indole 유도체
         └── B vitamin
```

### 3-2. Targeted vs Untargeted

| 차원 | Targeted | Untargeted |
|---|---|---|
| 목적 | 알려진 metabolite의 정확 정량 | discovery, "다 보기" |
| 분자 수 | 수십–수백 | 수천–수만 peak |
| 표준품 | 모두 필요 | 일부만 |
| 정량 | 절대 정량 | 상대 정량 |
| 정확도 / 정밀도 | 매우 ↑ | 보통 |
| 시약 / 시간 | 많음 | 빠른 측정 |
| 도구 | MRM/SRM, Skyline | XCMS, MZmine, MS-DIAL |
| 임상 적용 | 가능 | 어려움 |

가장 흔한 패턴은 "untargeted discovery → targeted validation". untargeted로 후보를
찾고, targeted로 정확히 정량해 임상 변환.

### 3-3. Annotation의 도전 — peak → metabolite

LC-MS untargeted run은 보통 ~5000–20000 **feature**(특정 m/z + RT 의 peak)를 만들지만,
실제로 식별되는 metabolite는 **300–1000**, "확실하게" 식별되는 건 **100–300**.

#### Metabolite Identification Confidence Level (MSI 4단계, Sumner et al. 2007)

```
Level 1: 식별 (Identified)
   - 표준품과 두 가지 직교 정보(m/z + RT, 또는 m/z + MS²) 일치
   - "확실히 이 분자다"

Level 2: 추정 (Putatively annotated)
   - DB의 spectral library와 매칭 (표준품 없이)
   - "아마 이 분자다"

Level 3: 후보 클래스 (Class)
   - chemical class까지만 확신 (예: "이건 어떤 ceramide다")

Level 4: 미상 (Unknown)
   - m/z, formula 정도만 — 식별 불가
```

대규모 untargeted 연구에서 **Level 1로 보고되는 비율은 ~10–30%**. 나머지는 Level 2~4에
머문다. 이 "dark matter" 가 대사체학의 미해결 영역.

#### 3-3-2. Annotation 도구

| 도구 | 방식 | 강점 |
|---|---|---|
| **HMDB**, **MetaboLights**, **METLIN** | 사람·MS² spectrum DB 검색 | 표준 |
| **MoNA**, **MassBank**, **GNPS** | 공동체 spectral library | open, 빠르게 갱신 |
| **MetFrag** | in silico fragmentation (rule-based) | 후보 정렬 |
| **CFM-ID** | 학습된 fragmentation 예측 | 정확도 ↑ |
| **SIRIUS + CSI:FingerID** | molecular formula → fingerprint → DB | 가장 표준 |
| **MS-FINDER** | hybrid, in-house DB 통합 | NEDO/Tsugawa lab |
| **DiffMS** (2024) | diffusion model로 MS² → SMILES 생성 | 새로운 방향, unknown discovery |
| **CANOPUS** (SIRIUS 모듈) | spectrum → chemical class | unknown 의 class 정보 |

### 3-4. 화학 구조 표현

| 표현 | 예시 (caffeine) | 비고 |
|---|---|---|
| SMILES | `CN1C=NC2=C1C(=O)N(C(=O)N2C)C` | text, ML 친화 |
| InChI | `InChI=1S/C8H10N4O2/...` | 표준 화학명 |
| InChIKey | `RYYVLZVUVIJVGH-UHFFFAOYSA-N` | hash, DB join key |
| Molecular formula | C₈H₁₀N₄O₂ | exact mass 계산 |
| Exact mass | 194.0804 Da | MS 식별 |
| SDF/MOL | 2D/3D 좌표 | 시각화·docking |

**InChIKey** 는 metabolomics 데이터베이스를 join할 때 표준 key. HMDB, KEGG, PubChem,
ChEBI 모두 InChIKey로 연결 가능.

### 3-5. 핵심 대사 경로 — 외워두면 평생 쓰는 회로

#### 3-5-1. 해당과정(Glycolysis) — Embden-Meyerhof-Parnas 경로, 10 단계

glucose (6C) → 2 pyruvate (3C) + 2 ATP + 2 NADH. 세포질에서 일어나며, 모든 생명의
가장 보편적 에너지 회로. Embden·Meyerhof·Parnas가 1930년대 단계별로 규명.

```
Glucose (C₆H₁₂O₆, 180 Da)
   │ ① hexokinase (HK) / glucokinase, ATP 소모  ← 비가역
   ▼
Glucose-6-P
   │ ② phosphoglucose isomerase (PGI)
   ▼
Fructose-6-P
   │ ③ phosphofructokinase-1 (PFK-1), ATP 소모  ← 비가역, rate-limiting,
   ▼                                              AMP↑로 활성화/ATP·citrate로 억제
Fructose-1,6-BP
   │ ④ aldolase (cleavage)
   ▼
DHAP ⇌ Glyceraldehyde-3-P (G3P)  (triose phosphate isomerase, TPI)
   │ ⑥ GAPDH, NAD⁺ → NADH
   ▼
1,3-Bisphosphoglycerate
   │ ⑦ phosphoglycerate kinase (PGK), ATP 생산 (substrate-level)
   ▼
3-Phosphoglycerate
   │ ⑧ phosphoglycerate mutase (PGM)
   ▼
2-Phosphoglycerate
   │ ⑨ enolase (Mg²⁺ 필요, fluoride 억제)
   ▼
Phosphoenolpyruvate (PEP)
   │ ⑩ pyruvate kinase (PK), ATP 생산                ← 비가역
   ▼
Pyruvate (C₃H₄O₃, 88 Da)
```

세 비가역 단계 (HK, PFK-1, PK)가 **조절점**. 적혈구에선 미토콘드리아가 없어 해당과정만으로
ATP 공급. **유전성 효소 결핍**: PFK-1 결핍 → Tarui disease (당원병 VII), PK 결핍 →
유전성 용혈빈혈.

#### 3-5-2. TCA cycle (citric acid / Krebs cycle) — 8 효소, 8 중간체

미토콘드리아 matrix. acetyl-CoA (2C) + oxaloacetate (4C) → citrate (6C) → ... → OAA
재생. 1회전당 **3 NADH + 1 FADH₂ + 1 GTP + 2 CO₂**.

```
Acetyl-CoA + OAA ──① citrate synthase──> Citrate
         │
         ② aconitase (Fe-S cluster) ↓
         │
       Isocitrate
         │ ③ isocitrate dehydrogenase (IDH), NAD⁺→NADH, CO₂ 방출   ← rate-limiting
         ▼                                                         IDH1/2 R132H 돌연변이
       α-ketoglutarate (α-KG)                                       → 2-HG 축적, glioma·AML
         │ ④ α-KG dehydrogenase complex (E1·E2·E3), NADH, CO₂
         ▼
       Succinyl-CoA
         │ ⑤ succinyl-CoA synthetase, GTP 생산 (substrate-level)
         ▼
       Succinate ── ⑥ succinate dehydrogenase (SDH, 동시에 complex II), FAD→FADH₂ ──>
                                                                  Fumarate
         │ ⑦ fumarase                       SDH 변이 → paraganglioma
         ▼                                  fumarase 변이 → HLRCC (유전성 평활근종-신세포암)
       Malate
         │ ⑧ malate dehydrogenase (MDH), NAD⁺→NADH
         ▼
       OAA (재생)
```

**암 생물학과의 연결**: IDH1 R132H (glioma 90%, AML 일부)는 α-KG 대신 **D-2-hydroxyglutarate
(D-2HG)** 생산 — TET, KDM 등 α-KG 의존 dioxygenase를 억제 → DNA·histone hypermethylation.
2HG는 임상 진단 metabolite biomarker로 사용 (NMR로 측정 가능).

#### 3-5-3. 산화적 인산화 (Electron Transport Chain + ATP synthase)

내막의 4개 복합체(I-IV) + ATP synthase(complex V).

- Complex I (NADH dehydrogenase, 45 subunit, ~1 MDa): NADH → ubiquinone, 4 H⁺ pump
- Complex II (SDH, TCA와 공유): FADH₂ → ubiquinone
- Complex III (cytochrome bc₁, Q-cycle): ubiquinol → cytochrome c, 4 H⁺ pump
- Complex IV (cytochrome c oxidase): O₂ → 2 H₂O, 2 H⁺ pump
- Complex V (F₁F₀ ATP synthase): proton flow → ATP. **c-ring rotation** (효모 10, 박테리아 c10–c15,
  미토콘드리아 c8) → γ subunit 회전 → α₃β₃ catalytic site의 ADP+Pi → ATP

**ATP 회전수**: 인간 한 명이 하루 ~50 kg ATP 회전 (체중에 가까운 양). 한 분자 ATP는
평균 ~1500회 재활용. cycle 1회당 ~30–32 ATP / glucose.

#### 3-5-4. 요소회로 (Urea cycle) — 5 효소, 간세포

NH₃ 독성 제거 (포유류). 미토콘드리아 + 세포질 걸친 회로.

```
NH₃ + CO₂ + 2 ATP → carbamoyl-P (CPS1, 미토)
   │
   + ornithine → citrulline → (세포질로) → argininosuccinate → arginine → urea + ornithine
```

효소 결핍: OTC deficiency (X-linked, hyperammonemia) — 신생아 선별검사 대상.

#### 3-5-5. β-oxidation — 지방산 분해

acyl-CoA가 미토콘드리아에서 carnitine shuttle을 통과 → 2C씩 짧아지며 acetyl-CoA 생산.
한 회전: FADH₂ + NADH + acetyl-CoA. **MCAD deficiency** (medium-chain acyl-CoA
dehydrogenase, ACADM) — 신생아 선별검사의 대표 표적. 영유아 hypoketotic hypoglycemia로
사망 가능, 진단 후 식이 관리로 정상 생활.

#### 3-5-6. Pentose phosphate pathway (PPP)

해당과정의 분기. **NADPH** (지방산 합성·항산화 glutathione 환원) + **ribose-5-P** (핵산
합성) 생산. G6PD 결핍이 가장 흔한 효소병 — favism, malaria 저항성.

#### 3-5-7. Cori cycle (Cori, 1947 노벨상)

근육 anaerobic glycolysis 산물 **lactate** → 혈액 → 간 → gluconeogenesis로 glucose 재생
→ 근육으로 환원. 운동·shock 시 핵심.

#### 3-5-8. Warburg effect — 암세포의 대사

Otto Warburg 1924: 암세포는 산소가 있어도 lactate 생산을 선호 (aerobic glycolysis).
ATP 효율은 낮지만(2 vs 32) biosynthetic intermediate (ribose, amino acid, lipid 전구체)
공급에 유리. PET-CT의 **¹⁸F-FDG**가 이 원리로 작동 — 암 조직의 glucose 흡수 증가를 시각화.

---

## 4. 세부 영역

### 4-0. 정량 감각 — 인간 대사체의 풍부도 스펙트럼

| 분자 | 농도 (혈장) | 비고 |
|---|---|---|
| Glucose (정상) | ~5 mM (90 mg/dL) | NMR로 손쉽게 측정 |
| Glucose (당뇨) | >7 mM (>126 mg/dL) | 공복혈당 기준 |
| Lactate (안정) | ~1 mM | 운동·shock 시 10 mM 까지 |
| Urea | ~5 mM | 신기능 marker BUN |
| Creatinine | ~0.1 mM | 신기능 |
| Cholesterol total | ~5 mM (200 mg/dL) | statin 표적 |
| Triglyceride | ~1 mM (90 mg/dL) | 식후 ↑ |
| Albumin (단백질이지만) | 0.6 mM | 가장 풍부 |
| Free fatty acid | ~0.5 mM | insulin 억제 |
| Bicarbonate | ~25 mM | 산-염기 |
| Bilirubin | ~10 µM | 간기능 |
| Cortisol | ~0.3 µM (아침), ~0.1 µM (저녁) | 일주기 |
| Vitamin D (25-OH) | ~50–125 nM | 결핍 < 50 nM |
| Estradiol (여성) | ~0.2–1 nM (cycle 따라) | |
| Testosterone (남성) | ~10–30 nM | |
| Vitamin B12 | ~200–900 pM | 결핍 < 150 pM |
| TSH | ~1–4 mIU/L (~10⁻¹¹ M) | 갑상선 |

가장 풍부한 glucose (~5 mM)와 가장 희박한 호르몬 (TSH ~10⁻¹¹ M) 사이 **9 orders of
magnitude** — 이게 metabolomics dynamic range의 본질. LC-MS 단일 run으로 다 잡을 수 없어
class별 분리·농축이 필요.

### 4-1. NMR-based metabolomics

#### 원리

핵 스핀이 자기장 안에서 보이는 화학적 환경(전자 구름) 에 따라 resonance frequency가
달라진다. 1H, 13C, 31P, 19F 등 핵을 사용.

#### 장점·단점

| 장점 | 단점 |
|---|---|
| 정량 정확·재현 ↑ (CV ~5%) | 감도 ↓ (mM 단위 필요) |
| Non-destructive (sample 보존) | 단백질 등 큰 분자 한계 |
| 절대 정량 (internal standard) | 다중 peak overlap |
| Untargeted "fingerprint" 빠름 | 측정 시간 분~시간 |

#### 응용

- **혈장 metabolomic profiling** — UK Biobank의 NMR 패널(Nightingale Health,
  ~250 metabolite, 250,000명).
- **소변·뇌척수액의 fingerprinting**.
- **flux 분석** — ¹³C-tracer + NMR.

### 4-2. LC-MS metabolomics

가장 흔한 platform. LC(액체크로마토그래피)로 분리 후 MS로 m/z 측정.

#### 4-2-1. 컬럼·이온화 모드

| 분자 종류 | 컬럼 | 이온화 모드 |
|---|---|---|
| 극성 metabolite (당, 아미노산) | HILIC, ion-pair RP | ESI± |
| 비극성·중성 (지질, steroid) | C18 reverse phase | ESI+ |
| 산성 (지방산, bile acid) | C18 | ESI− |

untargeted 한 번에 다 보려면 **HILIC + RP 둘 다 + ESI+ / ESI−** = 4 mode로 측정.

#### 4-2-2. 데이터 처리 흐름

```
[Raw .raw/.d/.wiff]
        │
        ▼
[Peak detection]  ── MZmine, XCMS, MS-DIAL, OpenMS
        │
        ▼
[Alignment / RT correction] ── sample 간 RT shift 보정
        │
        ▼
[Feature table]  ── (m/z × RT × sample) 강도 matrix
        │
        ▼
[Annotation]  ── HMDB, MS² library, SIRIUS, MetFrag
        │
        ▼
[Statistics]  ── PCA, OPLS-DA, fold change, FDR
        │
        ▼
[Pathway analysis]  ── MetaboAnalyst, MSEA, KEGG mapper
```

### 4-3. GC-MS metabolomics

#### 원리

GC(기체크로마토그래피)는 휘발성 분자만 분리. 비휘발성 metabolite(대부분)는 **유도체화
(derivatization)** — TMS(trimethylsilyl) 또는 methoxime 처리로 휘발성을 부여.

#### 강점

- EI(electron ionization) 의 표준 fragmentation → **검색 가능한 spectrum library** —
  NIST, Golm Metabolite Database, Fiehn Lab의 보편 GC-MS library.
- 1차 대사물(아미노산, 당, 유기산) 정량에 표준.

#### 한계

- 비휘발성 큰 분자(>500 Da) 어려움.
- 유도체화 단계가 정량 변동 도입.

### 4-4. Lipidomics — 별도 분야로 성장

> 지질은 metabolite 분류 안에 있지만, **양·다양성·생리학적 중요도**가 워낙 커서
> "lipidomics" 라는 별도 분야로 부상.

#### 4-4-1. LIPID MAPS 분류 (8 카테고리, ~47,000 entry)

```
Lipid (8 카테고리)
   │
   ├── Fatty acyl (FA)            — palmitic acid (16:0), stearic (18:0), oleic (18:1n-9),
   │                                linoleic (18:2n-6), α-linolenic (18:3n-3),
   │                                arachidonic (20:4n-6), EPA (20:5n-3), DHA (22:6n-3)
   ├── Glycerolipid (GL)          — MAG, DAG (signaling), TAG (지방 저장)
   ├── Glycerophospholipid (GP)   — PC, PE, PS, PI, PA, PG, CL (cardiolipin, 미토 내막)
   │     │                          ── 세포막 주성분 (인지질 이중층)
   │     │                          ── 적혈구 막 인지질의 ~95%
   │     └── phosphatidyl + 머리(choline/ethanolamine/inositol/serine/glycerol)
   │           PI3K가 PIP₂ → PIP₃ 인산화 (Akt 신호)
   │           PIP₂ → IP₃ + DAG (PLC, 칼슘 신호)
   ├── Sphingolipid (SP)          — ceramide (Cer), sphingomyelin (SM, 세포막 외엽),
   │                                glucosylceramide (Gaucher disease 축적),
   │                                ganglioside (GM1, GM2, GM3 — 신경막)
   ├── Sterol (ST)                — cholesterol (270 mg/dL 혈청, 막 유동성),
   │                                cholesteryl ester (LDL 핵), bile acid (CA, CDCA, DCA, LCA),
   │                                steroid hormone (cortisol, testosterone, estradiol),
   │                                vitamin D, ergosterol (효모·진균)
   ├── Prenol (PR)                — ubiquinone (CoQ10, ETC), vitamin K, dolichol (당단백 합성),
   │                                farnesyl-PP (Ras prenylation)
   ├── Saccharolipid (SL)         — lipid A (LPS의 endotoxin core, TLR4 ligand)
   └── Polyketide (PK)            — erythromycin, rapamycin, lovastatin, aflatoxin
```

**대표 lipid의 임상적 의미**:

- **Cholesterol 200 mg/dL** = 5.2 mM. LDL > 190 mg/dL은 statin 대상 (HMG-CoA reductase
  inhibitor — rosuvastatin·atorvastatin).
- **TAG**: 지방조직 한 사람 ~15 kg, 영양 저장. **CETP**, **APOC3** 변이가 혈중 농도 결정.
- **Arachidonic acid (AA, 20:4 ω-6)**: COX → prostaglandin (PGE₂ 등 염증, 분만), LOX →
  leukotriene (천식). aspirin·NSAID가 COX 억제.
- **EPA·DHA (ω-3)**: 항염, 어유 보충제, 망막·뇌 발달 (DHA가 뇌 인지질의 ~30%).
- **Ceramide**: 세포자살 신호분자, 당뇨·심혈관 위험 marker (Cer 18:1/16:0 등 species
  specific).
- **Sphingomyelin**: myelin 구조 — 그 결핍이 Niemann-Pick disease (SMPD1 결핍).
- **Cardiolipin** (4-acyl, 미토 내막): 미토콘드리아 막 융합·ATP synthase 활성. Barth
  syndrome (TAZ 결핍, X-linked).

#### 4-4-2. Lipidomics 의 어려움

- **Isomer 폭발** — 같은 carbon/double bond 수에 위치/sn 위치/double bond 위치/
  cis-trans 의 isomer가 수많이 — 같은 정확질량 + 같은 RT 가능.
- **이중결합 위치** — n-3 vs n-6 (omega-3 vs omega-6) 구분이 임상적으로 중요한데 MS²
  로는 어려움. **Paternò-Büchi reaction** + ozone-induced dissociation 등 특수 기술
  필요.
- **명명법 복잡** — LIPID MAPS의 표준 nomenclature: `PC(16:0_18:1)` 같은 표기.

#### 4-4-3. 도구

- **LipidSearch** (Thermo), **LipidBlast**, **MS-DIAL** (Tsugawa, 2015), **Lipid
  Annotator** (Agilent), **Lipostar**.
- **LipidMaps** (sandbox.lipidmaps.org) — 표준 DB·tool 모음.

### 4-5. Fluxomics — flow를 본다

농도가 같아도 flux(흐름)는 다를 수 있다. 어떤 metabolite 가 빠르게 만들어지고 빠르게
소모되는지(high flux), 또는 천천히만 흐르는지(low flux) 를 측정.

#### 방법: ¹³C-tracer + MS / NMR

```
세포에 [U-¹³C₆] glucose 투입
   │
   ▼
시간별 metabolite의 ¹³C 도입 분포 (MID, mass isotopomer distribution) 측정
   │
   ▼
isotopomer 분포 → flux 추정 (computational)
```

도구: **INCA** (Vanderbilt), **OpenFLUX**, **iso2flux**, **Metran**.

응용: 암 세포의 Warburg effect, mitochondrial dysfunction, 신약의 대사 영향.

### 4-6. Flux Balance Analysis (FBA) — stoichiometric modeling

대사 network 전체를 연립방정식으로 모델링. 정상상태(steady state)에서 어느 reaction
flux가 최적인가? 선형 계획법(LP)으로 해결.

```
S · v = 0     (S: stoichiometry matrix, v: flux vector)
v_lb ≤ v ≤ v_ub  (flux 상한·하한)
max  c · v     (목적 함수, 예: biomass production)
```

도구: **COBRA Toolbox** (MATLAB), **COBRApy** (Python). 모델: **iML1515** (E. coli),
**iJO1366**, **Recon3D** (human), **Human-GEM**.

[시스템생물학(Systems Biology)](systems-biology) 페이지에서 자세히 다룸.

### 4-7. 임상 대사체학 — 가장 임상에 가까운 omics

#### 4-7-1. 신생아 선별검사 (Newborn screening) — 1960년대~

가장 성공한 임상 대사체학. 미국에서만 연 ~4백만 신생아.

- **PKU** (phenylketonuria) — phenylalanine 측정. 진단 후 식이 조절로 정신지체 예방.
- **MSUD** (단풍시럽뇨병) — branched-chain amino acid.
- **MCAD** 결핍 — medium-chain acyl-carnitine.

현재 한 spot 의 마른 혈액으로 ~50가지 대사 질환을 한 번에 진단.

#### 4-7-2. 질병 biomarker discovery

| 질환 | 대표 metabolite biomarker | 분자·기제 |
|---|---|---|
| 당뇨 (T2D) | **BCAA** (leucine, isoleucine, valine), 2-aminoadipate, ceramide | BCAA catabolism 저하, β-cell stress; Wang et al. 2011 *Nat Med* |
| 당뇨 (혈당 통합 지표) | **HbA1c** (glycated hemoglobin β-Val1, 비효소 Amadori 반응) | 적혈구 수명(~120일) 평균 혈당 |
| 심혈관 | **TMAO**, ceramide (Cer 18:1/16:0, 18:1/18:0, 18:1/24:1), LDL/HDL | TMAO: 장내 미생물이 carnitine·choline·phosphatidylcholine 분해 → TMA → 간 FMO3가 N-산화 |
| 신질환(CKD) | indoxyl sulfate, p-cresyl sulfate, creatinine, cystatin C | tryptophan/tyrosine의 미생물 대사물, 신장으로만 배설 |
| Glioma·AML | **2-hydroxyglutarate (D-2HG)** | IDH1 R132H / IDH2 R140Q·R172K — α-KG → 2HG (oncometabolite) |
| 전립선암 | sarcosine (N-methyl-glycine) | Sreekumar 2009 *Nature* |
| 신경정신 (우울·염증) | **kynurenine / tryptophan ratio**, quinolinic acid, kynurenic acid | IDO1·TDO 효소가 serotonin precursor를 우회시키며 NMDA modulator 생산 |
| 알츠하이머 | plasma p-tau217 (단백질), lipid signature (PE plasmalogen ↓), bile acid 변화 | Mapstone 2014 *Nat Med* |
| 당원병 type I | lactic acidosis, uric acid ↑ | G6Pase deficiency |
| 페닐케톤뇨증 (PKU) | **phenylalanine ↑↑** (>1200 µM), phenylketone | PAH 효소 결핍 (Phe → Tyr 못 함) |
| MSUD (단풍시럽뇨증) | leucine·isoleucine·valine ↑↑, branched α-ketoacid | BCKDH complex 결핍 |
| COVID-19 | tryptophan-kynurenine ↑, citrulline ↓, lysoPC ↓ | 면역·내피 손상 |
| 호모시스틴뇨증 | homocysteine ↑↑ | CBS 결핍, B6·B12·folate 의존 |

#### 4-7-3. Pharmacometabolomics

약물 투여 전 metabolite profile로 약물 반응을 예측. 예: serum 의 glycine·creatinine
ratio가 simvastatin 의 LDL-감소 반응 예측.

#### 4-7-4. 임상 코호트

- **UK Biobank Nightingale NMR** — 250,000명 × ~250 metabolite (혈장 NMR).
- **Framingham Heart Study** — 수십 년 추적 + 대사체.
- **TwinsUK** — 쌍둥이 코호트 + 대사체.
- **EPIC** — 유럽 cohort.

### 4-8. Microbial metabolomics

장내·구강·피부 microbiome이 만들어내는 metabolite는 host의 건강에 깊이 관여.

| Metabolite class | 예시 | 효과 |
|---|---|---|
| **SCFA** (short-chain fatty acid) | acetate (C2), propionate (C3), butyrate (C4) | 결장 상피 영양, 면역 조절 |
| **2차 담즙산** | DCA, LCA (Clostridium 등에 의해) | 신호분자, 일부 발암성 |
| **TMAO** | trimethylamine N-oxide (간에서) | 동맥경화 위험 ↑ |
| **Indole 유도체** | indole-3-propionic acid | barrier function |
| **B vitamin** | 미생물 합성 | host 흡수 |

#### 4-8-1. SCFA 자세히

장내 anaerobe (*Faecalibacterium prausnitzii*, *Roseburia*, *Eubacterium rectale* 등)가
식이 fiber 발효로 생산. 대장 내 농도: 총 SCFA ~100 mM (acetate : propionate : butyrate
= 60 : 20 : 20).

- **Acetate (C2, 60 Da)**: 가장 풍부, 혈류로 흡수되어 간·근육의 에너지원.
- **Propionate (C3, 74 Da)**: 간에서 gluconeogenesis 기질, GPR43 작용제로 식욕 억제.
- **Butyrate (C4, 88 Da)**: 결장 상피세포의 **주 에너지원** (colonocyte ATP의 ~70%).
  HDAC (histone deacetylase) inhibitor — 표적 유전자 발현 epigenetic 조절. 대장암
  보호 효과. Treg 분화 유도 (Arpaia 2013 *Nature*).

#### 4-8-2. 담즙산 (bile acid) 회로 상세

```
콜레스테롤
   │ CYP7A1 (rate-limiting), CYP8B1
   ▼
1차 담즙산 (간에서 합성, glycine·taurine 접합)
   │
   ├── cholic acid (CA, 3α,7α,12α-OH)
   └── chenodeoxycholic acid (CDCA, 3α,7α-OH)
        │
        ▼  소장 분비 → 회장 재흡수 (enterohepatic circulation)
        │  탈락분 → 대장 → 미생물 (Clostridium scindens 등, bile salt hydrolase + 7α-dehydroxylase)
        ▼
2차 담즙산
   ├── deoxycholic acid (DCA, CA에서)        ← 일부 발암성
   └── lithocholic acid (LCA, CDCA에서)      ← 강한 hydrophobicity
        │
        ▼  FXR (NR1H4), TGR5 (GPCR) 신호 — lipid 대사·당대사·면역 조절
```

FXR agonist **obeticholic acid** (PBC 치료) — 담즙산 신호의 약물화.

#### 4-8-3. TMAO 회로

식이 phosphatidylcholine·carnitine (붉은 고기·계란) → 미생물 (CutC/D 등 enzyme)에서 TMA
생성 → 간 FMO3가 N-산화 → TMAO. 동맥경화·심부전 위험과 상관 (Wang 2011 *Nature*,
Tang 2013 *NEJM*).

이 영역은 [미생물체학(Microbiomics)](microbiomics) + metabolomics의 교차점.

### 4-9. Spatial metabolomics — 조직 내 분포

#### MALDI imaging

조직 절편 위에 matrix를 spray → laser로 grid 단위로 ionize → 각 픽셀의 mass spectrum
획득. **공간 분해능** 10–100 µm, ~100–1000 metabolite map 가능.

#### DESI imaging

ambient ionization — matrix 불필요. 신선 조직에서도 가능.

#### SIMS imaging

이차이온질량분석. 더 높은 해상도(<1 µm)지만 큰 분자 어려움.

#### 응용

- 종양 vs 정상 조직의 경계 — 외과 수술 가이드.
- 뇌의 부위별 신경전달물질·lipid 분포.
- **iKnife** (Zoltan Takats) — 외과 cautery + REIMS(real-time MS).

### 4-10. Single-cell metabolomics — 가장 도전적

scRNA-seq, single-cell proteomics에 비해 한참 뒤져 있다. 이유: **metabolite는 증폭 불가
+ 단일세포의 metabolite 절대량 극소량 + 빠르게 동적 변화**.

방법:

- **SpaceM** (Alexandrov, EMBL, 2021) — MALDI + microscopy의 좌표 매칭.
- **scMS** — single-cell mass spec.
- **CyTOF + heavy-metal labeled metabolite probe**.

2025년 현재 한 cell당 ~50–100 metabolite 검출이 SOTA. 향후 5–10년 의 핵심 frontier.

---

## 5. 주요 연구 방법

### 5-1. 측정 platform 비교

| Platform | 분해능 | Throughput | 정량 정확 | 식별 | 비용 |
|---|---|---|---|---|---|
| **¹H NMR** (500–800 MHz) | 낮음(peak overlap) | 빠름 | 매우 ↑ | 어렵 | ↑ (기기) |
| **LC-MS** (Orbitrap, Q-TOF) | 중–고(ppm) | 보통 | ↑ | 보통 | ↑↑ |
| **GC-MS** | 중(EI fragmentation 풍부) | 보통 | ↑ | ↑ (library) | ↑ |
| **CE-MS** (capillary electrophoresis) | 고 (극성 분자) | 느림 | 보통 | 보통 | ↑↑ |
| **MALDI imaging** | 공간 ↑ | 느림 | 어려움 | 어려움 | ↑↑ |
| **DESI** | 중 | 보통 | 보통 | 보통 | ↑↑ |

대부분의 실험은 **LC-MS + NMR** 또는 **LC-MS + GC-MS** 의 조합으로 coverage 를 늘림.

### 5-2. Sample preparation

대사체학의 결과는 sample prep에서 결정된다. metabolite는 **빠르게 변한다** — quenching
(급속 동결)의 timing 이 ms 단위로 중요.

```
샘플 채취 (혈액·조직)
   │
   ▼
Quenching (액체질소, methanol)  ← 0.5초 안에
   │
   ▼
Extraction (methanol/MeCN/H₂O 또는 MTBE/MeOH/H₂O biphasic)
   │
   ├── polar phase  → HILIC LC-MS
   ├── nonpolar phase → C18 RP LC-MS (lipid)
   │
   ▼
Centrifuge, dry, redissolve
   │
   ▼
LC-MS / NMR
```

흔한 함정:
- 채혈 후 너무 늦은 quenching → glucose 가 빠르게 감소
- Heparin tube vs EDTA tube — anticoagulant가 NMR/MS에 영향
- 동결-해동 사이클 — 일부 metabolite 분해

### 5-3. 통계 분석

| 분석 | 목적 |
|---|---|
| **PCA** | sample-level 패턴, outlier 감지 |
| **OPLS-DA** | 그룹 분류 + 기여 metabolite (VIP) |
| **fold change + t-test/Wilcoxon + FDR** | 단일 metabolite 차이 |
| **PLS-DA / Random Forest / XGBoost** | 분류 + feature importance |
| **MetaboAnalyst** | 위 모두 + pathway enrichment |
| **MSEA** (Metabolite Set Enrichment Analysis) | GSEA의 metabolite 판 |
| **mummichog** | mass + KEGG → pathway 예측 (annotation 없이) |

### 5-4. Pathway·network 분석

#### Pathway DB

| DB | 강점 |
|---|---|
| **KEGG** | 가장 표준, 5000+ pathway, 시각화 |
| **MetaCyc / BioCyc** | 가장 큰 효소-반응 DB |
| **Reactome** | 시각화·계층화 ↑, 동물 중심 |
| **HumanCyc** | human 전용 |
| **SMPDB** (Small Molecule Pathway DB) | metabolomics 친화 |
| **WikiPathways** | community-curated |

#### 분석 도구

- **MetaboAnalyst** — pathway enrichment + topology analysis (impact)
- **Mummichog** — KEGG-based, mass만으로 pathway 추정 (annotation 부족 시)
- **PaintOmics** — multi-omics + KEGG visualization

### 5-5. AI / ML 응용

#### 5-5-1. Spectrum 예측

- **CFM-ID 4** (Wishart) — peptide·metabolite MS² 예측.
- **DeepEI** — GC-MS EI spectrum 예측.
- **CCS predictor** — DeepCCS, IM-CCS — collision cross section 예측 (ion mobility +
  MS).

#### 5-5-2. Annotation

- **SIRIUS + CSI:FingerID** — formula → fingerprint → DB match. SOTA.
- **CANOPUS** — chemical class 직접 예측 (unknown에 강함).
- **MIST** (MS Insights from a Spectral Transformer, 2023) — Transformer
  fingerprint.

#### 5-5-3. De novo molecule generation from spectrum

- **MSNovelist** (2022) — spectrum → SMILES.
- **MS2Mol** (2023) — Transformer.
- **DiffMS** (2024) — diffusion model로 MS² → molecule. unknown discovery 의 새로운
  지평.

#### 5-5-4. Foundation models

- **METASPACE**, **CMM-Net** 등 spatial metabolomics 용 DL.
- 2025–2026: spectrum-foundation model 시도 (대규모 MS² 사전학습).

---

## 6. 현재 미해결 문제

### 6-1. Dark metabolome — 미식별 화학 우주

untargeted run에서 보이는 peak의 ~70%는 어떤 DB에도 매칭되지 않는다. 이 "dark
metabolome" 의 정체:

- 알려지지 않은 자연 화합물.
- 미생물 유래 새 분자.
- 약물·식이의 새로운 대사물.
- Contaminant·artifact.

**unknown unknown** 의 양이 알려진 metabolite보다 훨씬 많을 가능성. 추정 인간 대사체
크기 — **~20,000 ~ 수십만 metabolite** 까지 보는 의견(자연 화합물 + 외인성 포함).

### 6-2. 표준화·재현성 부족

같은 sample을 두 실험실에서 측정해 비교하면 fold change 일치도가 낮다. 이유: column,
gradient, ionization 효율, internal standard 차이. Metabolomics QA/QC consortium
(mQACC) 가 표준화 노력 중이지만 proteomics만큼도 정착 안 됨.

### 6-3. 절대 정량의 어려움

표준품이 없는 metabolite는 절대 정량 불가. **isotopologue ratio**(SIL-IS, stable
isotope labeled internal standard) 가 가장 정확하지만 시약 부담. UK Biobank NMR은
절대 정량 가능 (mmol/L) 한 ~250 metabolite만 보고.

### 6-4. Lipidomics의 isomer 분해

같은 정확질량 + 같은 RT 의 isomer를 구분하지 못함. ion mobility + new fragmentation
(OzID, EAD) 가 해결책이지만 표준화 부족.

### 6-5. Single-cell metabolomics의 절대 한계

증폭 불가 + 너무 작은 양 + 매우 빠르게 변하는 시점. 현재 기술로 한 세포의 metabolite는
대부분 측정 임계 아래. **단일분자 spectroscopy / nano-MS** 같은 신기술이 필요.

### 6-6. 임상 변환

대사체 biomarker 후보는 매년 수천 개 보고되지만 임상 assay로 정착하는 것은 극소수.
표준화, regulatory, ELISA-equivalent 검사 부재가 장벽.

---

## 7. 미래 방향

### 7-1. AI-driven metabolite discovery

DiffMS 같은 생성 모델이 spectrum에서 직접 새 화합물을 제안. 자연 화합물 발견 + 신약
탐색의 가속.

### 7-2. Foundation model for metabolomics

대규모 spectrum 사전학습 + downstream task (annotation, classification, biomarker
discovery). 시작 단계.

### 7-3. 인구 규모 대사체

UK Biobank NMR (250K), Saudi Genome Program, FinnGen 등 100k–1M 규모 코호트. mGWAS
(metabolite GWAS) 가 새로운 inference 방법으로 부상.

### 7-4. Multi-omics integration

대사체는 phenotype에 가까운 끝점 → **mediator analysis**: gene → expr → protein →
metabolite → phenotype 의 인과 chain.

### 7-5. Spatial + single-cell + temporal

조직 안에서 시간에 따라 변하는 단일세포 단위 대사체. 가장 야심찬 frontier. SpaceM,
microMS, scMS 의 융합.

### 7-6. Personalized metabolomics

개인의 baseline metabolite profile을 매년 측정 → 변화로 조기 질환 발견. Eric Topol,
Mike Snyder lab의 N=1 연구가 시범.

### 7-7. Synthetic biology 응용

대사 경로 설계로 화합물 생산 — 항생제, biopharmaceutical, biofuel. Engineering
microbe + flux analysis + design loop.

---

## 8. 참고

### 8-1. 교과서

- **Wishart, D. *Metabolomics: The Complete Overview*** (편저, 2022) — 입문·표준.
- **Lindon, Holmes, Nicholson, *The Handbook of Metabonomics and Metabolomics*** —
  학문 표준.
- **Berg, Tymoczko, Stryer, *Biochemistry*** — 대사 경로의 표준 교과서. 모든
  metabolomics 학생의 기초.

### 8-2. 데이터·도구 자원

| 자원 | 무엇 |
|---|---|
| **HMDB** | Human Metabolome Database, 250K+ entry |
| **METLIN** (Scripps) | 대규모 MS² spectrum library |
| **MassBank / MoNA** | open spectrum DB |
| **GNPS** | molecular networking + library |
| **MetaboLights** (EBI) | raw + processed data 저장소 |
| **Metabolomics Workbench** (UCSD) | 미국 저장소 |
| **KEGG** | pathway DB 표준 |
| **MetaCyc / BioCyc** | 효소-반응 DB |
| **LIPID MAPS** | lipid 표준 분류 + DB |
| **ChEBI** (EBI) | 화학 entity, ontology |

### 8-3. 관련 트랙

- 인접 분야: [단백질체학(Proteomics)](proteomics), [시스템생물학(Systems
  Biology)](systems-biology), [미생물체학(Microbiomics)](microbiomics)
- 데이터·도구 측: 별도 트랙(향후 추가)

### 8-4. 학회·저널

- **Metabolomics Society** — 연간 학회.
- **MANA** (Metabolomics Association of North America).
- 저널: *Metabolomics*, *Journal of Proteome Research*, *Analytical Chemistry*,
  *Nature Metabolism*.

### 8-5. 교육 자원

- **Metabolomics Workbench** — 무료 튜토리얼.
- **MetaboAnalyst tutorial** (xialab.ca) — 통계 분석 표준.
- **Fiehn Lab** (UC Davis) — GC-MS training.
- **EMBL-EBI** training — Metabolomics 모듈.

### 8-6. 한국 대사체학 자원

- **KARP** (Korea Advanced Research Platform for metabolomics) — 한국기초과학지원
  연구원(KBSI) 중심.
- **강북삼성병원 코호트(KSHS, Kangbuk Samsung Health Study)** — 정기 건강검진 기반
  종단 코호트, NMR/LC-MS 대사체 측정.
- **KoGES** (Korean Genome and Epidemiology Study), **HEXA** — 한국인 대규모 코호트
  + 대사체 데이터.
- **한국대사체학회(KMS)** — 연간 학회.
- KAIST, 서울대, 연세대, KIST, KRIBB의 대사체 시설.

---

*"대사체학은 가장 가까운 ground truth다. DNA가 무엇이 가능한지 말하고, RNA가 무엇이
의도되었는지 말하고, 단백질이 무엇이 만들어졌는지 말한다면, 대사체는 **무엇이 실제
일어나고 있는지** 말한다."* — Eric Lander (paraphrase).
