---
title: 시스템생물학 (Systems Biology)
parent: 생물학 분야별 (Bio Fields)
nav_order: 12
---

# 시스템생물학 (Systems Biology)
{: .no_toc }

생명을 부분의 합이 아니라 **상호작용하는 네트워크로서의 전체**로 보는 학문.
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

**시스템생물학(Systems Biology)** 은 생명체를 구성하는 분자들(유전자·RNA·단백질·
대사물·이온)이 **상호작용하는 네트워크 전체로서** 어떻게 동작하는지 — 그 시스템의
**구조·동역학·창발성(emergence)·강건성(robustness)** 을 정량적으로 이해하려는 학문이다.

핵심 명제: **"부분을 다 알아도 전체를 모른다(reductionism의 한계)."**

분야의 모토 (Denis Noble, 2006): *"the whole is more than the sum of its parts."*

### 1-2. 환원주의 vs 통합주의

20세기 분자생물학의 큰 성공은 **환원주의(reductionism)** — "유전자 하나하나를 가려서
기능을 밝히자". 그 결과 인간 게놈도 풀고, 단백질도 풀고, 신호경로도 그렸다. 그러나 이걸
다 합쳐도 한 세포가 **왜 그렇게 행동하는지** 가 잘 안 보인다는 점이 1990년대 후반
명확해졌다.

```
[환원주의]                 [시스템적 시각]
유전자 A → 기능 a          A·B·C·D·E의 상호작용 → 행위
유전자 B → 기능 b                  │
유전자 C → 기능 c                  ├── feedback loop
...                                ├── crosstalk
                                   └── 시간 동역학
                          전체로서만 보이는 창발 행동
                          (oscillation, switch, robustness)
```

비유: 자동차의 부품 4000개를 다 알아도 자동차의 운전을 못한다. 부품 간 연결과 제어
시스템(전체) 을 봐야 한다.

### 1-3. Hartwell·Hood·Kitano의 정의

세 명이 분야 정착에 결정적이었다.

- **Leland Hartwell** (1999 Nature, 노벨 2001): "Modular biology" — 생명은 functional
  module의 집합으로 봐야 한다.
- **Leroy Hood** (Institute for Systems Biology 창립자, 2000): "Systems biology is
  about predictive, preventive, personalized, participatory(P4) medicine" 의
  technological basis.
- **Hiroaki Kitano** (Sony CSL): 2002 Science 리뷰 "Systems Biology: A Brief
  Overview" — 분야의 표준 정의 형성.

### 1-4. 왜 별도 학문인가

| 다른 omics | 시스템생물학 |
|---|---|
| 무엇이 있나, 얼마나 (목록) | 그것들이 **어떻게 연결**되어 있나 |
| 한 layer (DNA / RNA / protein / metabolite) | 여러 layer **통합** |
| 정적 snapshot | **동적 모델** (ODE, 시뮬레이션) |
| 통계적 차이 | **인과(causal) 메커니즘** |
| descriptive | **predictive** (가설 → 모델 → 검증) |

또한 시스템생물학은 인접 학문들의 **결합조직(connective tissue)**이다 — proteomics,
metabolomics, 단일세포, structural biology, AI/ML 모두에 걸쳐 있다.

---

## 2. 역사와 이정표

### 2-1. 선사 — Cybernetics와 control theory (1940–1960)

- **1948** — Norbert Wiener: *Cybernetics: Or Control and Communication in the
  Animal and the Machine*. 시스템·feedback·정보의 학문으로서 cybernetics.
- **1952** — Hodgkin & Huxley: 신경세포 활동전위의 ODE 모델 (1963 노벨생리의학상).
  최초의 정량 신경 시스템 모델. 오징어 거대 축삭(*Loligo*) voltage clamp 실험으로
  Na⁺ / K⁺ conductance를 시간·전압의 함수로 측정 → 4개 ODE 시스템 (m, h, n + V) 로
  활동전위 재현. 시스템생물학적 모델링의 원형.
- **1961** — Jacob & Monod: **lac operon** — 첫 유전자 조절 회로(genetic circuit) 가설
  (1965 노벨생리의학상). *E. coli* lactose 대사 유전자 lacZ (β-galactosidase) - lacY
  (permease) - lacA의 polycistronic operon. lac repressor (LacI, homotetramer)가 평소
  promoter 하류 operator (lacO) 결합 → 전사 억제. **lactose → allolactose**가 LacI에
  결합 → conformational change → DNA 해리 → 전사 활성. **glucose가 함께 있으면**
  cAMP 낮음 → CRP (catabolite activator protein) 비활성 → 전사 약함 (catabolite
  repression, 우선순위 결정). 분자 수준 feedback과 logic의 모범 사례. IPTG (isopropyl
  β-D-1-thiogalactopyranoside)가 allolactose mimic, 비대사 inducer로 분자생물학 표준
  도구.

### 2-2. 분자 시스템 모델 (1960–1990)

- **1969** — Stuart Kauffman: random Boolean network — 큰 네트워크의 동역학 일반화.
- **1976** — Goodwin / Tyson: cell cycle의 ODE 모델.
- **1980년대** — Heinrich & Rapoport: **metabolic control analysis (MCA)** — 효소
  flux의 정량 control theory.

이 시기는 모델은 있지만 **데이터가 부족**했다. 한 회로의 parameter (k, K_m 등) 를
정확히 잴 수 없으니 모델이 사변적.

### 2-3. Omics 도래 (1995–2005)

- **1995** — DNA microarray (Schena, Brown, Davis) — 전사체 측정.
- **1996** — Stan Fields: yeast two-hybrid genome-wide screen — 첫 interactome.
- **2000** — **Institute for Systems Biology** (ISB) 설립 — Lee Hood, Alan Aderem,
  Reudi Aebersold.
- **2000** — Kitano: cell cycle ODE 모델의 표준화 시도.
- **2001** — Human genome — 환원주의의 절정 + 통합의 필요성 부각.
- **2002** — Kitano *Science* 리뷰. Hartwell et al. *Nature*.

### 2-4. 네트워크 생물학 시대 (2002–2010)

- **2002** — Barabási, Oltvai *Nature Reviews Genetics*: **scale-free network** 의
  생물학적 보편성. hub 단백질 = essential gene 가설.
- **2002** — Uri Alon: 신호회로의 **network motif** (FFL, NFB) 통계적 풍부.
- **2005** — Albert: cell cycle Boolean network.
- **2006** — **WGCNA** (Weighted Gene Co-expression Network Analysis, Horvath, UCLA)
  — co-expression network의 표준 도구.

### 2-5. Multi-omics와 single-cell 시대 (2010–현재)

- **2010s** — proteomics + transcriptomics + metabolomics 통합 시도. **MOFA**, **iCluster**,
  **DIABLO** 등 통계적 통합 방법.
- **2012** — Karr et al. *Cell*: **whole-cell model of Mycoplasma genitalium** — 첫
  완전 세포 시뮬레이션.
- **2015–2020** — single-cell RNA-seq + trajectory inference: Monocle, RNA velocity.
  세포 상태의 dynamic 시스템 시각화.
- **2020s** — Foundation model in single cell: **scGPT** (2023), **Geneformer**
  (2023), **UCE** (2024). 시스템생물학의 데이터·통계가 LLM 패러다임으로 통합.

### 2-6. AI · causal · digital twin (2022–현재)

- **2022–2024** — causal representation learning, **perturb-seq** + 인과추론.
- **2024** — **Tahoe-100M** (NewLimit) — 1억 단일세포 perturbation atlas.
- **2024–2025** — **digital twin of cell** — 인공지능으로 세포 시뮬레이션 시도
  (Cellarity, Recursion, NewLimit).

---

## 3. 핵심 개념

### 3-1. 네트워크 — 시스템의 표준 표현

```
G = (V, E)         그래프 = (노드, 엣지)
  V: 분자 (gene, protein, metabolite, ...)
  E: 상호작용 (regulation, binding, reaction)

엣지 속성:
  - 방향성 (directed / undirected)
  - signed (activate / inhibit)
  - 가중치 (strength, kinetic rate)
  - 시점 (when active)
```

### 3-2. 네트워크 종류

#### 3-2-1. 유전자 조절 네트워크 (Gene Regulatory Network, GRN)

```
TF (transcription factor) → target gene
  │
  ├── activation:   →
  ├── repression:   ─┤
  │
  방향성 + signed, 보통 sparse (수십~수백 TF가 수만 target)
```

**측정 방법**:
- ChIP-seq / CUT&Tag — TF의 binding site 직접 측정.
- Perturb-seq — TF knockdown 후 transcriptome 변화 관찰.
- ATAC-seq + footprinting — open chromatin + TF footprint.
- 상관 기반 inference — co-expression (불완전, 인과 X).

**도구**:
- **SCENIC** — TF + target → "regulon".
- **GENIE3** — random forest based inference.
- **CellOracle** — perturbation 시뮬레이션.

#### 3-2-2. 단백질-단백질 상호작용 네트워크 (PPI)

```
Protein A ─── Protein B            (binding)
   │
   └── 일반적으로 undirected
   └── physical contact 또는 functional association
```

**측정**: AP-MS, BioID/APEX, Y2H, XL-MS (proteomics에서 다룸).

**DB**: BioGRID, IntAct, STRING (computed + curated), HuRI (Vidal lab), OpenCell.

#### 3-2-3. 대사 네트워크 (Metabolic Network)

```
metabolite ── enzyme ──> metabolite
         (reaction stoichiometry)

bipartite graph:
  - metabolite node
  - reaction node
  - 엣지: stoichiometric coefficient
```

**DB**: KEGG, MetaCyc, Reactome, Recon3D (genome-scale model).

대사 네트워크는 stoichiometry가 알려져 있어 **FBA** (Flux Balance Analysis) 같은
정량 모델링이 가능.

#### 3-2-4. 신호전달 네트워크 (Signaling Network)

```
extracellular signal → receptor → kinase cascade → effector → response

예: EGF → EGFR → Ras → Raf → MEK → ERK → 전사인자
```

**구체 cascade**: 표피성장인자 (EGF)가 EGFR (170 kDa receptor tyrosine kinase) 결합 →
dimerization → autophosphorylation (Y1068, Y1173 등) → Grb2 SH2가 pY1068 결합 → SOS (Ras
GEF) → Ras-GTP → Raf (Ser/Thr kinase) → MEK1/2 (dual specificity) → ERK1/2 (T-E-Y motif
인산화) → 핵 진입 → Elk-1, c-Fos, c-Myc 등 전사.

**암 변이의 위치**: EGFR (폐암 L858R, exon 19 del — gefitinib·erlotinib·osimertinib),
KRAS (G12C, G12D, G13D — sotorasib, adagrasib), BRAF (V600E — vemurafenib·dabrafenib),
MEK (trametinib·cobimetinib). 한 cascade에서 여러 결절점이 약물 표적.

**DB**: SIGNOR, OmniPath, Reactome signaling.

#### 3-2-5. Co-expression Network

```
같은 sample에서 발현이 함께 변하는 유전자들을 연결
correlation (Pearson, Spearman) > threshold

undirected, 인과 X — "관련 있다"만 알려줌
```

**도구**: **WGCNA** (Langfelder & Horvath) — co-expression module 발견의 표준.

### 3-3. 네트워크 구조 분석

#### 3-3-1. Topology의 척도

| 척도 | 의미 |
|---|---|
| **degree** | 한 노드의 연결 수 |
| **degree distribution** | 전체 분포. power-law = scale-free |
| **clustering coefficient** | 이웃끼리 서로 연결된 비율 |
| **betweenness centrality** | 노드를 지나는 shortest path 수 |
| **eigenvector centrality** | 영향력 있는 이웃과 연결 정도 (PageRank의 사촌) |
| **path length** | 두 노드 사이 최단 거리 |
| **diameter** | 가장 먼 거리 |

#### 3-3-2. 보편 패턴 — Scale-free, Small-world

- **Scale-free**: degree distribution이 power-law. 소수의 hub + 다수의 leaf.
  생물 네트워크에 보편. essential gene = hub 가설 (Jeong 2001).
- **Small-world**: 평균 path length가 작고 (~6) clustering이 높음. 회로 효율적.

#### 3-3-3. Network Motif (Uri Alon, 2002)

랜덤 네트워크 대비 통계적으로 풍부한 작은 패턴. Shen-Orr·Alon (2002 *Nat Genet*)이
*E. coli* 전사 네트워크 (424 TF, 519 regulation)에서 발견 — random 대비 FFL이 ~40배,
**single-input module (SIM)**이 ~10배, **dense overlapping regulon (DOR)**이 ~5배 enrich.

```
Feed-Forward Loop (FFL):
   X → Y → Z
   X ─────→ Z   (직접 + 간접 두 경로)

Coherent FFL (모든 엣지 + 또는 모두 -): "지속 신호 필터" — 짧은 펄스 차단
Incoherent FFL: 펄스 생성기 (pulse generator)

Negative Feedback Loop (NFB):
   X → Y ─┤ X

   homeostasis, adaptation
   
Positive Feedback Loop (PFB):
   X → Y → X

   bistability, switch behavior
```

이 작은 회로들이 큰 네트워크의 building block. Alon의 *An Introduction to Systems
Biology* 가 표준 교과서.

#### 3-3-4. 모듈·커뮤니티 검출

큰 네트워크에서 기능 module 찾기.

| 도구 | 알고리즘 | 비고 |
|---|---|---|
| **MCODE** | seed + expand | Cytoscape plugin, 표준 |
| **WGCNA** | hierarchical clustering of correlations | 표준 |
| **Louvain / Leiden** | modularity maximization | 큰 graph |
| **Infomap** | random walk based | flow-aware |

#### 3-3-5. FFL의 두 유형 — 구체 회로 예시

**Coherent FFL (C1-FFL, AND logic)** — 박테리아 arabinose operon:
```
AraC → AraBAD            (직접 활성)
   ↘
    cAMP-CRP → AraBAD     (간접 활성, 둘 다 있어야 ON)
```
"지속 입력 필터" — 짧은 arabinose 펄스에서는 cAMP-CRP가 미처 안 모이므로 무반응, 긴
펄스에서만 켜진다.

**Incoherent FFL (I1-FFL)** — Galactose 시스템:
```
GalR → GalETK     (활성)
   ↘
    GalR → GalS → GalETK  (억제)
```
"펄스 발생기" — 입력 시작 시 빠른 활성, 후에 억제 도착으로 감쇠 → 일시적 응답.

이 회로들이 *E. coli*에서 ~30개 (전사 네트워크의 5% 차지), 효모에서도 마찬가지로 풍부.
**즉 Alon의 motif는 진화가 반복적으로 재발견한 회로 디자인**이다.

### 3-4. 강건성(Robustness)과 진화

시스템은 **변이에 강건**해야 살아남는다. Kitano의 핵심 주장: 생물 시스템의 가장 두드러진
성질은 **robust yet evolvable** — 작은 변화에는 안정적이고, 큰 변화로는 적응 가능.

robustness의 메커니즘:

- **Redundancy**: paralogous gene, 여러 경로 평행 존재.
- **Feedback**: NFB의 homeostasis.
- **Modularity**: 한 module의 고장이 다른 module로 번지지 않음.
- **Decoupling**: 시간 / 공간적 분리.

대신 trade-off: 변이에 강건한 시스템은 종종 큰 perturbation (drug, disease) 에 비선형
반응 — *fragility* of robust systems (Csete & Doyle).

---

## 4. 세부 영역

### 4-0. 미생물 군집 모델 — generalized Lotka-Volterra (gLV)

미생물 (장내, 해양, 토양)의 군집 동역학을 정량 모델로 다루는 표준.

```
dx_i/dt = x_i ( r_i + Σ_j a_ij · x_j )

  r_i: i 종의 단독 증식률
  a_ij: i가 j로부터 받는 영향 (양: 보조, 음: 경쟁)
```

응용: *Clostridium difficile* 감염 (CDI) 후 microbiome 회복 추적, FMT (fecal microbiota
transplant) 효과 예측. Stein et al. 2013 *PLoS Comput Biol*, Bucci·Gerber 2016
*Genome Biol* 등이 Bayesian inference로 a_ij 추정. 인간 장내 미생물 군집 (~1000 종,
total mass 1.5 kg, ~10¹⁴ cell)의 시스템 모델링 표준.

### 4-1. 수학 모델링

#### 4-1-1. Boolean network

```
상태: 각 노드 ∈ {0, 1}    (on/off)
업데이트:  X_i(t+1) = f_i(X_1(t), X_2(t), ..., X_n(t))

예: X_1(t+1) = X_2(t) AND NOT X_3(t)
```

**장점**: 단순, 정량 파라미터 불필요. 큰 네트워크 가능.
**단점**: 거친 정성적. 시간이 discrete.

응용: cell cycle (Albert, 2008), 신호회로 (Saez-Rodriguez).

#### 4-1-2. ODE (Ordinary Differential Equation)

```
dX_i/dt = synthesis - degradation
         = k_i · f([TF])  −  γ_i · X_i

예: Hill function로 TF의 조절 표현
       dX/dt = α · [TF]^n / (K^n + [TF]^n) - γ·X
```

**장점**: 정량적, dynamics 정확.
**단점**: parameter (k, K, n, γ) 가 너무 많음 — fitting 어려움.

도구: **COPASI**, **Tellurium**, **CellNetAnalyzer**, **BioModels** repository.

#### 4-1-3. Stochastic (확률) 모델

세포 안에는 일부 분자가 수십 개에 그친다 (한 mRNA, 한 TF). 확률적 노이즈가 본질적.

```
Gillespie algorithm:
  각 reaction의 propensity 계산
  다음 reaction과 시간을 확률적으로 선택
  분자 수를 정확히 정수 단위로 update
```

응용: bursting transcription, lac operon의 stochastic switch.

도구: **StochKit**, **BioNetGen**, **COPASI**.

#### 4-1-4. Agent-based model

각 세포(또는 분자)를 독립 agent로 시뮬레이션.

응용: tumor growth, immune response, microbial community.

도구: **CompuCell3D**, **PhysiCell**, **NetLogo**.

#### 4-1-5. 정량 감각 — 한 *E. coli* 세포 안의 분자 수

- 게놈: 4.6 Mb dsDNA, 1 copy (replication 시 2 copy)
- mRNA: ~1,500 분자 (~2000 species), 평균 반감기 ~5 분
- 단백질: ~3×10⁶ 분자 (~4000 species). gene별 발현 dynamic range ~10⁴
- ATP: ~10⁹ 분자, 매초 약 ~10⁹회 재합성
- 세포 부피: ~1 µm³, 단백질 농도 ~200 mg/mL (cell crowding 매우 높음)
- ribosome: ~20,000 / cell (단백질의 ~25% 차지)
- 분열 주기: 풍부한 조건에서 ~20 분

이 정량 감각이 ODE 모델의 상수 (k_max, K_m, copy number)에 직결.

### 4-2. Flux Balance Analysis (FBA)

#### 원리

```
정상상태(steady state): dX/dt = 0  →  S · v = 0
  S: stoichiometry matrix (m metabolite × n reaction)
  v: flux vector (n reaction)
  
제약: v_lb ≤ v ≤ v_ub
목적함수: max c · v   (보통 biomass production, ATP 생산 등)

→ 선형계획법 (LP) 으로 해결
```

수십 년 전부터 미생물 metabolic engineering에 사용. genome-scale model로 확장.

#### Genome-scale Metabolic Model (GEM)

| 모델 | 종 | 크기 |
|---|---|---|
| **iML1515** | E. coli | 1515 gene, 2719 reaction |
| **iJO1366** | E. coli (earlier) | |
| **iMM904** | S. cerevisiae | |
| **Recon3D** | Human | 13543 reaction, 8399 metabolite |
| **Human-GEM** | Human (community) | continuously updated |

#### 도구

- **COBRA Toolbox** (MATLAB, Palsson lab) — 표준.
- **COBRApy** (Python).
- **ModelSEED** — 자동 모델 생성.
- **AutoPACMEN** — proteome-constrained.

#### 확장

- **dFBA** (dynamic FBA) — 시간에 따른 flux 변화.
- **FBAwMC** — molecular crowding constraint.
- **iFBA** — boolean regulation 통합.
- **ME-model** — metabolism + expression 통합.

### 4-3. Multi-omics 통합

#### 4-3-1. 통합 방향

**Vertical** — 같은 sample의 여러 layer (DNA + RNA + protein + metabolite).
**Horizontal** — 다른 sample, 같은 layer (여러 dataset 통합).
**Diagonal** — 서로 다른 sample, 다른 layer를 매칭 (예: scRNA + bulk proteomics).

#### 4-3-2. 통계적 통합 방법

| 방법 | 원리 |
|---|---|
| **iCluster** | joint factorization, latent factor |
| **MOFA / MOFA+** | factor analysis 일반화, missing data 허용, sparse |
| **DIABLO** | multi-block sparse PLS-DA |
| **intNMF** | non-negative matrix factorization 통합 |
| **JIVE** | joint + individual variation explained |
| **MOGSA** | gene set analysis 다중 omics |
| **scanpy.ingest** | scRNA-seq integration |
| **Harmony / Seurat CCA** | batch correction + integration |

#### 4-3-3. DL 기반 통합

- **totalVI** — RNA + ADT (CITE-seq) variational autoencoder.
- **MultiVI** — RNA + ATAC.
- **scVI / scANVI** — single-cell의 표준 generative model.
- **MultiMAP** — UMAP 의 multi-modal 확장.

### 4-4. 인과추론 (Causal Inference)

상관 vs 인과는 시스템생물학의 영원한 과제.

#### 4-4-1. Pearl의 causal DAG

```
[X] → [Y] → [Z]
   ╲     ╱
    [W]      ← confounder

intervention do(X = x) 이 Y에 미치는 효과를 추정
```

도구: **dowhy**, **CausalNex**, **EconML**.

#### 4-4-2. Mendelian Randomization (MR)

유전자형(SNP) 을 자연 무작위배정으로 사용 → 인과 효과 추정.

```
SNP → exposure (단백질, 대사물) → outcome (질환)
  │
  └── SNP가 다른 경로 없이 작용한다는 가정 (no pleiotropy)
```

응용: LDL → coronary heart disease 의 인과성 확인. HDL → CHD 는 MR로 부정됨 →
HDL-raising drug 의 실패 예측.

도구: **TwoSampleMR**, **MR-PRESSO**, **MR-Egger**.

#### 4-4-3. Perturb-seq + 인과 모델

CRISPR로 유전자 하나하나 knockout/down → 단일세포 transcriptome 측정. 직접 intervention
→ 인과 방향 결정. 대규모 atlas: Replogle 2022, Tahoe-100M (NewLimit).

### 4-5. 단일세포 시스템생물학

#### 4-5-1. Trajectory inference

세포 분화·전이를 pseudo-time으로 정렬.

| 도구 | 특징 |
|---|---|
| **Monocle / Monocle3** | tree, principal graph |
| **Slingshot** | curve fitting |
| **PAGA** | partition-based graph abstraction |
| **scVelo** | RNA velocity 기반 |
| **CellRank** | velocity + Markov |

#### 4-5-2. RNA velocity

unspliced (intron 포함) vs spliced mRNA 비율로 단기적 발현 변화 방향을 추정.
La Manno 2018 *Nature*. scVelo (Bergen 2020) 가 dynamical model 표준화.

```
ds/dt = β · u − γ · s   (spliced mRNA의 변화)
du/dt = α(t) − β · u     (unspliced의 변화)
   │
   └── velocity = ds/dt 의 부호로 "위로 갈지 아래로 갈지" 결정
```

한계: degradation rate (γ) 의 추정이 어려움, neuron 등에서 misleading.

#### 4-5-3. 단일세포 foundation model

| 모델 | 출시 | 특징 |
|---|---|---|
| **scBERT** | 2022 | BERT for cells |
| **Geneformer** | 2023 (Nature) | 30M cells 사전학습 |
| **scGPT** | 2024 (Nature Methods) | GPT-style, generative |
| **UCE** (Universal Cell Embedding) | 2024 | cross-species |
| **scFoundation** | 2024 | task-general |

scaling law의 단일세포 적용 — 데이터가 충분히 많으면 발현 패턴의 universal
representation을 학습한다는 가설.

### 4-6. 합성생물학(Synthetic Biology) 접점

시스템생물학이 "이해" 라면, 합성생물학은 "설계" — 같은 동전의 양면.

#### 클래식 회로

- **Toggle switch** (Gardner, Cantor, Collins 2000 *Nature*) — 두 repressor (LacI ↔
  TetR or λcI ↔ LacI)의 상호 억제. **bistable switch** (두 안정상태) — IPTG / aTc 펄스로
  상태 flip. 처음으로 designed gene circuit. *E. coli*에서 시연.
- **Repressilator** (Elowitz, Leibler 2000 *Nature*) — 세 repressor의 cycle:
  LacI ─┤ TetR ─┤ λcI ─┤ LacI ─→ ...
  → 자가 진동 (oscillation), 주기 ~150 분. GFP reporter로 단일세포 진동 관찰.
- **Synthetic feedback** — 인공 NFB로 noise 감소 (Becskei·Serrano 2000 *Nature*).

#### 자연계의 oscillator·switch 사례

- **p53–MDM2 negative feedback oscillation**: DNA damage 후 p53 상승 → MDM2 전사 ↑
  → MDM2가 p53을 ubiquitinate → 분해 → 다시 상승. 주기 ~5h, 단일세포 추적으로 확인
  (Lahav 2004 *Nat Genet*). 진동 횟수가 세포 운명 결정 (반복적 진동 → 생존, 지속 상승 →
  apoptosis).
- **Circadian clock** (Konopka, Hall, Rosbash, Young — 2017 노벨생리의학상): 초파리·포유류
  의 PER/CRY 단백질 negative feedback. 약 24시간 주기. 포유류는 BMAL1·CLOCK
  heterodimer가 E-box에서 *Per1/2*, *Cry1/2* 전사 → PER·CRY 단백질이 핵 진입 후
  BMAL1·CLOCK 억제 → 자기 발현 차단.
- **E. coli chemotaxis** (Berg, Bourret, Stock): **CheY–CheY-P** 시스템. ligand
  (aspartate 등) → MCP receptor → CheA kinase → CheY 인산화 → CheY-P가 flagellar motor
  의 FliM에 결합 → **CW (clockwise) rotation → tumble**. CheZ가 CheY-P 탈인산화 →
  CCW → smooth swim. **adaptation**은 receptor methylation (CheR/CheB)으로 — 자극이
  지속되면 baseline 재설정. 분자 수준 음성 피드백 정밀 적응의 표준 사례.
- **Cdc/cyclin oscillator** (Hartwell, Hunt, Nurse — 2001 노벨생리의학상): 세포주기
  CDK1-cyclin B의 진동. 비가역적 cyclin 분해 (APC/C 매개 ubiquitin) → mitotic exit.

이 회로들은 자연 회로의 분석 → 설계로의 전환을 보여줌. 시스템생물학적 사고의 검증.

#### 응용

- **Logic gate** (AND, OR, NOT) in cells.
- **Sensor circuit** — 환경 신호 → reporter.
- **Therapeutic circuit** — CAR-T의 logic-gated activation, 종양 환경 sensing.
- **Metabolic engineering** — artemisinin, insulin, 한 효소 경로의 미생물 합성.

도구: **iGEM** (학생 합성생물학 대회), Cello (회로 설계 자동화), Genetic circuit
design tool들.

### 4-7. Whole-cell model

#### Karr et al. 2012 — Mycoplasma genitalium

525 유전자의 가장 작은 자유 생활 세균 *Mycoplasma genitalium* (게놈 580 kb)의 전체 세포
모델 (*Cell* 2012, Covert lab). 28 sub-model (transcription, translation, replication,
metabolism, ...) 의 통합 시뮬레이션. 한 세포 주기를 ~10시간 컴퓨터 시간으로 시뮬레이션.
새 phenotype 예측 (예: DNA polymerase 결손의 시점별 영향) 및 실험 검증.

#### E. coli 시도

- **iJO1366** (Orth, Conrad, Palsson 2011 *MSB*): *E. coli* K-12 MG1655의 genome-scale
  metabolic model — **1366 gene, 2251 reaction, 1136 metabolite**. COBRApy의 표준
  교재. 후속 **iML1515** (Monk 2017): 1515 gene, 2719 reaction.
- **EcoCyc**의 metabolic + regulatory model.
- **WCM E. coli** (Covert lab) — 진행 중.

#### Yeast cell cycle Boolean model — 고전 사례

Li et al. 2004 *PNAS*: *S. cerevisiae* 세포주기 11-node Boolean network (Cln1/2, Clb1/2,
Clb5/6, Sic1, Cdc20, Cdh1, Mcm1/SFF, SBF, MBF, Cln3, cell size). 2^11 = 2048 가능
상태 중 86%가 동일한 stationary attractor (G1)로 수렴 → **시스템의 robustness가 회로
topology에 내재**됨을 증명. 한 노드 knockout 시 70% 이상이 여전히 G1 도달.

#### Cancer signaling: PI3K-AKT-mTOR

- 입력: insulin, growth factor → IRS1 phosphorylation
- PI3K가 PIP₂ → PIP₃ (PTEN이 역반응 — 종양억제 유전자)
- PIP₃에 PH 도메인을 통해 AKT 결합 → PDK1·mTORC2가 인산화
- AKT가 TSC1/2 억제 → Rheb-GTP → mTORC1 활성 → S6K1, 4E-BP1 인산화 → 단백질 합성↑
- **negative feedback**: S6K1이 IRS1을 인산화 분해 → 신호 감쇠. 이 feedback이 mTOR 억제
  약물 (rapamycin·everolimus)의 paradoxical AKT activation의 분자 기제.

#### Human cell — 야심차고 아직 멀다

- **Allen Cell** (Allen Institute) — single-cell imaging + modeling, 30+ endogenous
  GFP-tag cell line (Allen Cell Collection).
- **Human-GEM**: human genome-scale metabolic model (community-maintained).
- **Recon3D**: 13543 reaction, 8399 metabolite, 4140 protein.
- **Recursion**, **Cellarity**, **NewLimit** — AI 기반 cell digital twin.

#### Waddington landscape의 수학적 표현

Conrad Waddington (1957)이 epigenetic landscape를 비유적으로 그린 이래, 현대 시스템
생물학은 이를 정량적으로 다룬다. 세포 상태를 high-dim gene expression vector로 두고,
가능한 상태 공간의 quasi-potential landscape U(x) 추정:

```
dx/dt = -∇U(x) + noise        (Langevin equation)
```

골짜기 = attractor (세포 type), 능선 = unstable state (transition). Saez-Rodriguez,
Klein, Wagner 등이 single-cell RNA-seq에서 추정 알고리즘 개발. **RNA velocity + CellRank**
가 흐름을 시각화.

### 4-8. AI / ML 응용

#### 4-8-1. Graph Neural Network (GNN) on biological networks

PPI, GRN, metabolic network에 GNN을 적용 → 노드 기능 예측, edge 예측.

- **DeepGO** — 유전자 ontology 예측.
- **GraphSAGE on PPI** — 단백질 기능 / disease association.
- **GraphMask, GNNExplainer** — interpretable.

#### 4-8-2. Foundation model in single cell

이미 4-5-3에서 다룸. **scaling** 가정에 기댄 시도. 평가 benchmark가 아직 발전 중.

#### 4-8-3. Causal representation learning

CRISPRi/a perturbation data + ML로 인과 그래프 학습. **GEARS** (Roohani 2024) — Perturb-
seq에서 새로운 조합 효과 예측.

#### 4-8-4. Reinforcement learning for drug perturbation

세포를 환경으로 보고, drug perturbation을 action으로 보는 RL framework. Insitro, Recursion
등 시도.

---

## 5. 주요 연구 방법

### 5-1. 데이터 통합 platform

| Platform | 출처 | 무엇 |
|---|---|---|
| **KEGG** | Kanehisa lab | pathway, reaction, disease |
| **Reactome** | EBI, OICR | 사람 중심 pathway DB |
| **WikiPathways** | community | open, 편집 가능 |
| **STRING** | EMBL | PPI + computed, confidence score |
| **BioGRID** | Tyers | manual + HTP PPI |
| **IntAct** | EBI | PPI |
| **OmniPath** | Saez-Rodriguez | signaling + regulation 통합 |
| **SIGNOR** | Cesareni | causal 신호 회로 |

### 5-2. 시각화

| 도구 | 용도 |
|---|---|
| **Cytoscape** | 데스크탑 표준 |
| **Cytoscape.js** | 웹 |
| **Gephi** | 큰 graph |
| **igraph** (R/Python) | scripting |
| **Pathway Commons** | 표준 포맷 |

### 5-3. 모델 표준

- **SBML** (Systems Biology Markup Language) — ODE 모델의 XML 표준.
- **CellML** — cell physiology 표준.
- **SBOL** (Synthetic Biology Open Language) — 회로 설계 표준.
- **BioModels Repository** (EBI) — 큐레이션된 SBML 모델 모음.

### 5-4. 시뮬레이션 도구

| 도구 | 용도 |
|---|---|
| **COPASI** | ODE / stochastic, GUI |
| **Tellurium** | Python, libsbml + libroadrunner |
| **PySB** | rule-based modeling |
| **CellNetAnalyzer** | metabolic + regulatory |
| **GINsim** | logical (Boolean) |
| **Virtual Cell** (VCell) | spatial + cellular |

### 5-5. 통계 / 분석

- **MetaboAnalyst** — 대사체 통계 + pathway.
- **GSEA** — gene set enrichment.
- **WGCNA** — co-expression module.
- **DIABLO / MOFA+** — multi-omics 통합.
- **scanpy / Seurat** — single-cell.

---

## 6. 현재 미해결 문제

### 6-1. Parameter explosion

ODE 모델은 빠르게 parameter 수가 늘어난다 (각 reaction k, K, n). genome-scale 모델은
parameter가 ~10⁵–10⁶. **모두 측정 불가** — 실제로 측정된 건 ~1%. 나머지는 fitting 또는
가정. 이게 모델의 신뢰도를 깎는다.

### 6-2. Identifiability

같은 데이터에 여러 parameter set이 잘 맞는 경우 — model이 underdetermined.
"이 회로의 dynamics를 정말 이 parameter가 만드는가?"의 답이 불확실.

### 6-3. 인과 vs 상관

대부분의 PPI·co-expression 네트워크는 **상관**. 인과 방향은 강한 가정 없이는 결정 불가.
Perturb-seq + MR이 답이지만 여전히 cover 범위 제한적.

### 6-4. Scale mismatch

molecular network는 nanometer + microsecond, 조직·organ은 millimeter + minute, 개체는
meter + year. 다른 scale의 동역학을 한 모델에 통합하는 일은 거의 미해결.

### 6-5. Heterogeneity — 평균의 위험

bulk omics는 평균. 그 평균이 실제로 그런 행동을 하는 단일세포가 존재한다는 보장 없음
(Simpson's paradox 위험). single-cell이 답이지만 sample 수·비용 한계.

### 6-6. 모델 검증

복잡한 시스템 모델을 어떻게 검증할 것인가? 실험 데이터의 일부를 fitting에 쓰고 나머지로
검증해도, 시스템의 진짜 robustness/prediction은 새로운 조건에서만 보인다.

### 6-7. Foundation model의 의미

scGPT, Geneformer가 무엇을 학습했나? down-stream task에 도움 되는가? evaluation
benchmark가 아직 발전 중. zero-shot perturbation prediction이 정말 가능한가는 논쟁
중 (Kedzierska 2023).

---

## 7. 미래 방향

### 7-1. Digital twin of cell

세포를 컴퓨터 안에 통째로 시뮬레이션. 약물 perturbation 효과를 시뮬레이션으로 예측 →
실험 부담 감소. NewLimit, Recursion, Cellarity 등의 시도. Tahoe-100M (1억 단일세포
perturbation) 같은 대규모 데이터 + foundation model이 기반.

### 7-2. Foundation model + causal

scGPT 같은 표현 학습 + Perturb-seq 같은 intervention 데이터의 결합. **인과 representation
learning** 이 단일세포로 확장.

### 7-3. Multi-scale integration

molecule → cell → tissue → organ → organism의 multi-scale 모델. EU의 Human Brain
Project, Virtual Physiological Human이 시도. 아직 fragmentary.

### 7-4. Spatial + temporal omics

조직 안의 공간 + 시간 정보가 system dynamics를 직접 보여줌. Visium / MERFISH / CosMx
+ live imaging의 조합.

### 7-5. AI agent for biology

LLM agent가 시스템 모델 생성·검증·explanation 자동화. **CRISPR-GPT**, **BioGPT**,
**Coscientist** 등 초기 시도. 2024–2025 frontier.

### 7-6. Engineering biology

systems → synthetic 의 본격 융합. **CRISPR-based gene circuit**, **synthetic cell**,
**xeno-DNA** 같은 합성생물학 발전이 systems의 통찰을 검증.

### 7-7. Disease module · personalized

각 환자의 multi-omics → 개인의 network → 개인 맞춤 약물·진단. P4 medicine의 본격화.
UK Biobank·All of Us·CPTAC 같은 대규모 코호트가 기반.

---

## 8. 참고

### 8-1. 교과서

- **Uri Alon, *An Introduction to Systems Biology: Design Principles of Biological
  Circuits*** (2nd ed., 2019) — 표준 입문. network motif·design principle 의 첫
  강의.
- **Bernhard Palsson, *Systems Biology: Properties of Reconstructed Networks***
  (2006) + *Systems Biology: Simulation of Dynamic Network States* (2011) —
  metabolic network 표준.
- **Eberhard Voit, *A First Course in Systems Biology*** (2nd ed., 2017) — 학부 입문.
- **Brian Ingalls, *Mathematical Modelling in Systems Biology***  (2013) — 수학적
  기초 친절.
- **Hiroaki Kitano, *Foundations of Systems Biology*** (편저, 2001) — 분야 시작점.

### 8-2. 데이터·도구 자원

| 자원 | 무엇 |
|---|---|
| **KEGG / Reactome / WikiPathways** | pathway DB |
| **BioGRID / IntAct / STRING** | PPI |
| **BioModels** (EBI) | SBML 모델 repository |
| **OmniPath** | signaling + regulation 통합 |
| **CellMap / OpenCell** | spatial PPI |
| **scGPT / Geneformer** | single-cell foundation model |
| **Tahoe-100M** | 1억 perturbation atlas |

### 8-3. 관련 트랙

- 인접 분야: [대사체학(Metabolomics)](metabolomics), [단백질체학(Proteomics)](
  proteomics), [전사체학(Transcriptomics)](transcriptomics), [단일세포체학(Single-
  cell Omics)](single-cell-omics), [구조생물학(Structural Biology)](structural-
  biology)
- 응용: [암유전체학(Cancer Genomics)](cancer-genomics)
- AI 측: foundation model in biology

### 8-4. 학회·저널

- **ICSB** (International Conference on Systems Biology) — 연간.
- **SBI** (Systems Biology Institute, 도쿄).
- **ISB** (Institute for Systems Biology, 시애틀).
- 저널: *Molecular Systems Biology*, *Cell Systems*, *npj Systems Biology and
  Applications*, *PLoS Computational Biology*, *Nature*, *Cell*.

### 8-5. 온라인 자원

- **Uri Alon's lecture series** (YouTube) — 분야의 표준 강의.
- **Coursera "Introduction to Systems Biology"** (Mt. Sinai) — 입문.
- **EMBL-EBI training** — multi-omics 모듈.
- **iGEM** — 학생 합성생물학 대회, 시스템적 사고 훈련.
- **NewLimit · Recursion · Cellarity** 블로그 — AI × systems의 frontier.

### 8-6. 한국 시스템생물학

- **KAIST 시스템생물학 연구실** — 조광현 lab (cancer systems biology, attractor
  landscape), 김유식 lab.
- **POSTECH** — Hyun-Seok Park 시스템생물학.
- **KBSI**, **KRIBB** — 미생물 시스템생물학 (Sang-Yup Lee, KAIST + 한국 산업화).
- **KAIST Sang Yup Lee lab** — 미생물 metabolic engineering의 세계적 그룹, *E. coli*
  기반 1,4-butanediol·putrescine·putrescine·인공 amino acid 생산.
- **KMS** (한국대사체학회), **KSBN** (한국시스템생물학회) — 연간 학회.

---

*"환원주의의 끝은 시스템이다. 부분을 다 알면 다음 질문은 '그래서 어떻게 모여 작동
하나' 다."* — Lee Hood (paraphrase).

*"생물 시스템의 가장 두드러진 성질은 robustness이다. 그러나 robustness는 곧 fragility
를 동반한다 — robust한 시스템은 robustness의 메커니즘이 무너지는 perturbation에
극도로 취약하다."* — Hiroaki Kitano (paraphrase, 2004).
