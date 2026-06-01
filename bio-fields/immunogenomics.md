---
title: 면역유전체학 (Immunogenomics)
parent: 생물학 분야별 (Bio Fields)
nav_order: 14
---

# 면역유전체학 (Immunogenomics)
{: .no_toc }

다양성(diversity)이라는 생물학적 문제를 — 유전자 재조합(somatic recombination)으로 풀어낸 — 면역계의 분자 설계를 게놈 관점에서 읽는 분과.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. 분야 개요

**면역유전체학(Immunogenomics)** 은 면역계(immune system)의 유전적 기반·다양성·기능을 게놈·전사체·repertoire 데이터로 연구하는 분과. 특히 — **항원수용체 다양성(antigen receptor diversity)** 과 **HLA/MHC**, 그리고 면역세포의 발달·분화·상호작용을 정량적으로 다룬다.

### 1.1 왜 면역이 특별한가 — 유전체학의 "예외"

면역계는 다른 분자생물학 시스템과 본질적으로 다른 한 가지 특징이 있다. 다른 모든 세포는 — 모든 분화 단계에서 — **같은 게놈** 을 공유한다. T cell, B cell만이 그 규칙을 깬다.

> **체세포 재조합(somatic recombination)**: T cell·B cell이 성숙하는 과정에서 자기 게놈의 V(D)J 유전자 segment를 무작위로 잘라 붙여 — 한 세포가 하나의 고유한 항원수용체 유전자를 만들어낸다. 그 결과 한 개인의 몸 안에 ~10¹⁰개 서로 다른 T/B cell이 존재한다.

이 사실 때문에 면역유전체학은:
- **Single-cell이 본질적이다** — 모든 면역세포가 게놈 수준에서 다른 세포.
- **Repertoire라는 개념** — 한 개인 안의 receptor 분포 자체가 측정 대상.
- **다양성이 측정의 가장 큰 문제** — 한 sample에 unique sequence가 10⁵-10⁸개.
- **임상 응용이 빠르다** — 백신, 면역치료, 이식 모두 직접 연결.

### 1.2 분야의 두 축

| 축 | 주제 | 대표 기술 |
|---|---|---|
| **Adaptive immunity 다양성** | TCR/BCR repertoire | TCR-seq, BCR-seq, single-cell V(D)J |
| **HLA/MHC** | 항원 제시 | HLA typing, neoantigen prediction |

여기에 **innate immunity**, **immune cell phenotype**, **autoimmunity GWAS**, **infection response**, **immunotherapy genomics** 가 응용으로 따라온다.

### 1.3 임상 직접 응용

- 장기 이식 — HLA matching
- 면역치료(immunotherapy) — checkpoint inhibitor, CAR-T, TIL therapy
- 백신 — mRNA, neoantigen
- 자가면역 진단·예측
- 감염병 — 항체 발견, T cell response

---

## 2. 역사와 이정표

### 2.1 면역계의 발견 (고전기)

| 연도 | 사건 |
|---|---|
| 1796 | Edward Jenner — vaccination (cowpox → smallpox protection). 면역이라는 개념의 시작. |
| 1890 | Behring & Kitasato — antitoxin (이후 antibody) 발견 |
| 1900s | Karl Landsteiner — 혈액형(ABO), 면역 specificity |
| 1948 | Astrid Fagraeus — 항체 생산은 plasma cell이 한다는 증명 |
| 1957 | Burnet — **Clonal Selection Theory** — 한 세포 하나의 receptor 가설 |
| 1960s | Edelman & Porter — 항체 구조 (H chain, L chain) — 1972 노벨상 |
| 1974 | Zinkernagel & Doherty — **MHC restriction** — 1996 노벨상 |
| 1975 | Köhler & Milstein — **monoclonal antibody** — 1984 노벨상 |
| **1976** | **Tonegawa — V(D)J recombination** 증명 — 1987 노벨상 |
| 1986 | Mosmann & Coffman — Th1/Th2 paradigm |
| 1995 | Jeffrey Bluestone, James Allison — **CTLA-4** as inhibitor (later target) |

### 2.2 분자·게놈 시대 (1990-2010)

| 연도 | 사건 |
|---|---|
| 1991 | Bjorkman et al. — HLA class I 구조 (X-ray) |
| 1993 | RAG1/RAG2 발견 — V(D)J recombinase |
| 1999 | AID(Activation-Induced cytidine Deaminase) 발견 — SHM/CSR의 효소 |
| 2003 | 첫 BCR repertoire 분석 (Sanger seq, 작은 규모) |
| 2009 | **High-throughput TCR-seq** (Robins, Carlson — Adaptive Biotechnologies 창업) |
| 2010 | IgBLAST(NCBI) — Ig sequence annotation 표준화 |

### 2.3 면역체학(immune-omics) 시대 (2010-현재)

| 연도 | 사건 |
|---|---|
| **2011** | **이piliMumab (anti-CTLA-4)** — 첫 면역치료 FDA 승인 — Allison |
| 2014 | **Pembrolizumab (anti-PD-1)** 승인 — Honjo |
| **2018** | **Allison & Honjo 노벨 생리의학상** — 면역치료 |
| 2017 | **CAR-T (tisagenlecleucel, Kymriah)** 첫 FDA 승인 |
| 2017 | 10x Chromium 5' + V(D)J — single-cell TCR/BCR + transcriptome |
| 2019 | TRUST4, MiXCR 표준화 — RNA-seq에서 V(D)J 추출 |
| 2020 | COVID-19 — 면역체학의 massive deployment, 수개월 만에 백 편 |
| **2020** | **mRNA 백신 (BNT162b2, mRNA-1273)** — 사상 최고속 |
| 2021 | OAS (Observed Antibody Space) — 항체 sequence 통합 |
| 2022 | RFdiffusion, ABlooper — AI 항체 디자인 |
| 2023 | Neoantigen mRNA 백신 임상 결과 발표 (melanoma) |
| 2024 | TCR-pMHC binding prediction AI 모델 발전 (ESM-IF, TCRdock, PanPep) |

### 2.4 면역치료 노벨상 — 분야의 자기인식

2018년 노벨 생리의학상이 **James Allison** (anti-CTLA-4) 과 **Tasuku Honjo** (anti-PD-1) 에게 수여된 것은 면역유전체학·면역치료가 "예측·기초 학문"에서 "주요 암 치료의 한 축"으로 인정받은 결정적 순간이었다. 이후 면역체학 분야 연구비는 폭증.

---

## 3. 핵심 개념

### 3.1 면역계의 두 층 — Innate vs Adaptive

| 항목 | Innate immunity | Adaptive immunity |
|---|---|---|
| 반응 속도 | 분-시간 | 수일-주 |
| Specificity | Pattern-based (PAMP, DAMP) | Antigen-specific |
| Memory | 거의 없음 (논쟁 — "trained immunity") | 있음 |
| Receptor | germline-encoded (TLR, NLR, RLR, CLR) | somatically generated (TCR, BCR) |
| 세포 | macrophage, neutrophil, NK, DC, mast | T cell, B cell |
| 다양성 | 제한적, hard-coded | 거의 무한, somatic |

면역유전체학의 주 무대는 **adaptive immunity** — 그 다양성이 게놈 수준의 사건이기 때문.

### 3.2 Adaptive immunity의 두 arm

| 항목 | Cellular (T cell) | Humoral (B cell) |
|---|---|---|
| Receptor | TCR (T cell receptor) | BCR/Ig (immunoglobulin) |
| Recognition | peptide + MHC | native antigen (3D shape) |
| Effector | killing (CD8), help (CD4) | antibody secretion |
| Affinity maturation | 없음 (germline) | SHM → 친화도 ↑ |
| Class switching | 없음 | IgM → IgG/IgA/IgE |

### 3.3 V(D)J recombination — 다양성의 기원

면역수용체 유전자는 **분리된 segment의 무작위 결합** 으로 만들어진다.

#### 3.3.1 Locus 구조

**TCR β / Ig heavy chain**: V (variable), D (diversity), J (joining), C (constant)
**TCR α / Ig light chain**: V, J, C (D 없음)

> Human IGH locus (chr14)
> - V_H: ~40 functional segment
> - D_H: ~25
> - J_H: ~6
> - C: IgM, IgD, IgG1-4, IgA1-2, IgE

#### 3.3.2 재조합 메커니즘

**효소 복합체**: RAG1, RAG2 (recombination-activating gene) — V(D)J 재조합 자체 수행. RSS(recombination signal sequence) 인식.

**DNA repair 효소들**:
- Ku70/80 — 절단 끝 보호
- DNA-PKcs — 신호 전달, hairpin opening
- Artemis — hairpin 열기
- TdT (Terminal deoxynucleotidyl Transferase) — random N-region 추가
- DNA ligase IV / XRCC4 — 봉합

> 이 효소 중 하나라도 결손 시 **SCID (Severe Combined Immunodeficiency)** — "bubble boy" 질환. RAG1/2 결손은 Omenn syndrome.

#### 3.3.3 다양성의 source

| Source | 기여도 |
|---|---|
| **Combinatorial diversity** (V × D × J 조합) | ~10⁶ |
| **Junctional diversity** (N/P region, exonuclease) | × 10⁵ |
| **Chain pairing** (TCRα + TCRβ, IgH + IgL) | × 10² |
| **Somatic hypermutation** (B cell only, 분화 후) | 추가 곱셈 |

이론적 TCR diversity: **~10¹⁵** ; BCR (after SHM): **~10¹¹**.
실제 한 사람의 spleen/blood: ~10⁷-10⁸ unique TCR clones.

### 3.4 CDR (Complementarity-Determining Region)

항원 결합 부위. 항원수용체의 3개 CDR loop (CDR1, CDR2, CDR3) 중:
- **CDR1, CDR2** — V segment에 encode (덜 가변)
- **CDR3** — V-D-J junction에서 형성 (가장 가변)

CDR3 sequence가 **antigen specificity의 가장 정보적인 부위**. Repertoire 분석은 사실상 CDR3 분석.

### 3.5 Somatic Hypermutation (SHM) — B cell only

B cell이 활성화되어 germinal center(GC)에 들어가면, **AID (Activation-Induced cytidine Deaminase)** 가 IGH/IGL의 V region에 무작위 점돌연변이 도입(~10⁻³/bp/division — 게놈 평균의 10⁶배). 자연선택(antigen에 더 잘 binding하는 clone이 살아남음)으로 **affinity maturation**.

> Class Switch Recombination (CSR) — IgM/IgD → IgG/IgA/IgE도 AID + UNG + AP endonuclease + NHEJ로 같은 GC에서 일어남. Switch region(repetitive sequence)의 deletion으로 다른 C region을 isotype로 사용.

### 3.6 HLA / MHC system

**MHC (Major Histocompatibility Complex)** = 항원 제시 단백질의 유전자 영역. Human에서는 **HLA (Human Leukocyte Antigen)** 라 부름. 6p21 chromosome.

| Class | 유전자 | 발현 | 항원 source | T cell |
|---|---|---|---|---|
| **Class I** | HLA-A, HLA-B, HLA-C | 거의 모든 세포 | endogenous (cytosol, virus) | CD8+ |
| **Class II** | HLA-DR, HLA-DP, HLA-DQ | APC (DC, B, mac) | exogenous (endocytic) | CD4+ |
| Class III | C2, C4, TNF, HSP | — | — | — |

**HLA는 인간 게놈에서 가장 polymorphic한 region** — 한 locus에 수천 개 allele. HLA-B alone: 9,000+ alleles 발견.

### 3.7 항원 제시(Antigen Presentation)

#### 3.7.1 Class I pathway (endogenous)

```
Cytosolic protein
  ↓ (Proteasome 또는 Immunoproteasome)
Peptide (8-11 aa)
  ↓ (TAP1/TAP2 transporter)
ER lumen
  ↓ (binding to MHC-I + β2m, with help from tapasin, calreticulin)
MHC-I + peptide → cell surface → CD8+ T cell
```

#### 3.7.2 Class II pathway (exogenous)

```
Extracellular antigen
  ↓ (Endocytosis → endosome/lysosome)
Peptide (12-25 aa, longer)
  ↓ (CLIP exchange in MIIC, HLA-DM)
MHC-II + peptide → cell surface → CD4+ T cell
```

**Cross-presentation**: DC가 endocytic antigen을 MHC-I로 제시 — CD8+ T cell priming의 핵심.

### 3.8 인종·집단별 HLA 분포

| Allele | 동아시아 빈도 | 유럽인 빈도 | 임상 의미 |
|---|---|---|---|
| HLA-A*02:01 | ~20% | ~25% | melanoma neoantigen common reference |
| HLA-B*46:01 | ~10% (동아시아 고유) | <1% | SARS 중증 연관성 보고 |
| HLA-B*51:01 | 낮음 | 8-15% | Behçet 강력 연관 |
| HLA-B*27 | 동아시아 ~5%, 유럽 ~8% | — | Ankylosing spondylitis |
| HLA-DRB1*15:01 | — | — | MS 강력 |
| HLA-DRB1*04:01 | 낮음 | — | Rheumatoid arthritis |

> 한국인 HLA 분포는 일본·중국과 유사하지만 — 일부 allele(HLA-B*54)이 상대적으로 흔하다. 대규모 한국인 cohort 연구가 한국인유전체사업(KOGES)에서 진행 중.

### 3.9 Epitope — antigen의 작은 조각

- **T cell epitope** — MHC-bound peptide. linear (sequential).
- **B cell epitope** — 항체 binding site. conformational (3D)이 보통.

T cell epitope 예측은 알고리즘적으로 잘 풀려 있다(MHC binding prediction). B cell epitope 예측은 3D 정보 필요로 훨씬 어렵다.

---

## 4. 세부 영역

### 4.1 TCR repertoire — αβ T cell의 다양성

#### 4.1.1 측정 방법

| 방법 | 입력 | 장단점 |
|---|---|---|
| **immunoSEQ** (Adaptive) | gDNA, multiplex PCR | TCRβ만, 정확, 표준 |
| **5' RACE / RT-PCR** | RNA | full V-J recovery |
| **MiXCR, TRUST4** | bulk RNA-seq | 추가 cost 없음, 민감도 ↓ |
| **10x V(D)J (5' chemistry)** | single-cell | TCR α+β pair, transcriptome 동시 |

#### 4.1.2 분석 metric

- **Clonality** (1 - normalized Shannon entropy) — 얼마나 한 clone이 dominant인가
- **Diversity** (Shannon, Simpson, Hill numbers)
- **Public vs private TCR** — 여러 사람에서 발견되는 sequence vs 한 명만의 sequence
- **V/J gene usage** — segment 사용 빈도 (HLA, age, disease 영향)
- **Clonal sharing** — sample 간 sharing
- **Convergent recombination** — 다른 V(D)J segment 조합이 같은 amino acid CDR3로 수렴

#### 4.1.3 TCR specificity prediction — 미해결의 큰 문제

"이 CDR3가 어떤 epitope에 binding하나?"는 단순 sequence로 풀기 어렵다. 데이터베이스:
- **VDJdb** (Shugay 2018) — curated TCR-pMHC pairs
- **McPAS-TCR** — disease, pathology focus
- **IEDB** — 종합 immune epitope db
- **TCRdb** — large-scale repertoire

예측 모델:
- TCRdist (Dash 2017) — biophysical distance
- NetTCR (Montemurro 2021)
- TCRBert, TCR-BERT
- **PanPep** (Gao 2023), **TCRdock** (Bradley 2023), **ESM-IF** — 2023년 이후 deep learning 폭증
- 한계: known epitope subset 외에서는 성능 ↓

### 4.2 BCR / Antibody repertoire

#### 4.2.1 측정·분석

- 5' RACE → MiXCR, IgBLAST
- 10x V(D)J — BCR α+β pair (실제는 IgH + IgL chain)
- **AIRR-seq** (Adaptive Immune Receptor Repertoire) — 표준 format

#### 4.2.2 분석 특이성

- **SHM 정량** — V region의 germline 대비 mutation count
- **Clonal lineage 재구성** — 같은 ancestor에서 유래한 clone들의 phylogeny
- **Class (isotype) switching** — IgM → IgG/IgA — antigen exposure 표지
- **Heavy/light chain pairing** — single-cell이 필수

#### 4.2.3 Antibody discovery

- **Phage display** (Sir Greg Winter, 2018 노벨화학상) — synthetic library에서 binder 선택
- **B cell sorting** — antigen-specific B cell을 FACS로 단리 후 single-cell BCR sequencing
- **HIV broadly neutralizing antibody (bnAb) discovery** — VRC01, 3BNC117 등의 발견 paradigm
- **SARS-CoV-2** — 수개월 만에 수천 개 후보 항체 — sotrovimab, casirivimab/imdevimab

#### 4.2.4 In silico antibody design

| 도구 | 기능 |
|---|---|
| **AlphaFold-Multimer** | antibody-antigen 구조 예측 |
| **IgFold** (Ruffolo 2023) | 빠른 antibody 구조 예측 |
| **ABlooper** | CDR loop modeling |
| **RFdiffusion** | de novo antibody/binder design |
| **DiffAb, dyMEAN** | antibody design generative |
| **AbLang, AntiBERTa** | antibody language model |

대규모 데이터: **OAS (Observed Antibody Space)** — ~2B antibody sequence.

### 4.3 HLA typing

| 방법 | 해상도 | 비고 |
|---|---|---|
| Serological | low (broad) | 옛 방법 |
| PCR-SSP/SSO | 2-digit | 임상 standard였음 |
| **SBT (Sequencing-Based Typing)** | 4-digit | Sanger seq |
| **NGS-based typing** | 6-8 digit | 표준화 진행 |
| WGS / WES에서 추출 | variable | tool 의존 |

도구:
- **OptiType** (Szolek 2014) — class I, RNA-seq/WES에서
- **HLA-LA** — graph-based, long read 잘 처리
- **xHLA**, **POLYSOLVER**, **arcasHLA**
- **HLA*PRG**, **HISAT-genotype**

해상도 표기:
```
HLA-A*02:01:01:01
       └─ allele family (serological → first 2 digit)
          └─ protein variant
             └─ synonymous variant
                └─ intronic / non-coding variant
```

이식에서는 high-resolution(6-8 digit) matching이 graft 생존에 중요.

### 4.4 Neoantigen 예측

종양 mutation으로 생긴 neoepitope을 환자 HLA에 맞춰 예측:

```
WES (tumor + normal)
  ↓
Somatic variant (SNV, indel, fusion, ...)
  ↓
Mutated peptide 생성 (in silico translation)
  ↓
HLA binding prediction (NetMHCpan, MHCflurry)
  ↓
Expression filter (RNA-seq TPM)
  ↓
TCR recognition prediction (선택)
  ↓
Candidate neoantigen 우선순위
```

도구:
- **pVACtools** (Hundal 2020) — Griffith lab, 통합
- **NeoPredPipe**, **MuPeXI**, **TIminer**
- **NetMHCpan-4.1** (Reynisson 2020) — class I, 표준
- **MHCflurry 2.0** (O'Donnell 2020)
- **MHCnuggets**, **MARIA**

도전:
- HLA-II prediction은 I보다 어려움 (peptide length 가변)
- Indel·fusion neoantigen이 SNV 보다 immunogenic할 가능성
- Anchor residue 외에 TCR contact residue도 중요
- 실제 immunogenicity는 binding보다 훨씬 복잡

### 4.5 면역세포 분류 — single-cell 시대의 marker

#### 4.5.1 T cell subsets

| Subset | 핵심 marker | 기능 |
|---|---|---|
| Naive CD8 | CD8+CD45RA+CCR7+ | 미경험 |
| Effector CD8 | CD8+GZMB+PRF1+ | killing |
| Memory CD8 (TM) | CD8+CD45RO+ | 재반응 |
| Tissue-resident memory (TRM) | CD69+CD103+ | 조직 거주 |
| Exhausted CD8 | PD-1+TIM-3+TOX+ | 종양·만성감염 |
| Th1 (CD4) | T-bet+IFNG+ | intracellular |
| Th2 | GATA3+IL4+ | parasite, allergy |
| Th17 | RORγT+IL17A+ | 점막, autoimmune |
| Treg | FOXP3+CD25+ | suppression |
| Tfh | BCL6+CXCR5+PD-1+ | B cell help in GC |
| γδ T cell | TRGV/TRDV gene | barrier defense |

#### 4.5.2 B cell stages

Naive → Activated → GC (dark zone, light zone) → Memory B / Plasmablast / Plasma cell.

Marker: CD19, CD20 (B cell 전반), CD27 (memory), CD138 (plasma), IgD (naive), IgG/A/E isotype.

#### 4.5.3 Innate

- **NK cell** (CD56, CD16) — natural killer
- **NKT cell** — TCR + NK marker
- **MAIT** — MR1-restricted, riboflavin metabolite
- **ILC1/2/3** — innate lymphoid cell, cytokine 생산
- **DC subset** — cDC1 (cross-presentation), cDC2 (Th help), pDC (IFN), moDC
- **Macrophage** — M1 (proinflammatory) vs M2 (anti-inflammatory) — 단순화. 실제는 spectrum.
- **Monocyte** — classical (CD14+CD16-), non-classical (CD14-CD16+), intermediate
- **Neutrophil** — 가장 흔한 leukocyte, NETs
- **Mast cell, basophil, eosinophil** — granulocyte

### 4.6 면역 노화 (Immunosenescence)

- **Thymic involution** — 흉선 위축, naive T cell 생산 감소 (어린이 → 노인 100배 차이)
- **TCR/BCR diversity 감소** — clonal expansion, oligoclonal 상태
- **Inflammaging** — chronic low-grade inflammation (IL-6, TNF)
- **Memory bias** — memory > naive 비율 역전
- **CMV의 영향** — CMV 양성자에서 거대한 CMV-specific T cell clone(전체의 10-20%)

### 4.7 자가면역(Autoimmunity)의 면역유전체학

#### 4.7.1 HLA 연관성

가장 강한 disease 연관 유전자는 거의 HLA. 표적 질환:

| 질환 | 주요 HLA |
|---|---|
| Type 1 diabetes | HLA-DR3, DR4 |
| Ankylosing spondylitis | HLA-B*27 |
| Celiac disease | HLA-DQ2, DQ8 |
| MS (multiple sclerosis) | HLA-DRB1*15:01 |
| Narcolepsy | HLA-DQB1*06:02 |
| Behçet | HLA-B*51 |
| Rheumatoid arthritis | HLA-DRB1 shared epitope |

#### 4.7.2 Non-HLA risk

GWAS로 100+ loci 발견 (PTPN22, STAT4, CTLA4, ...). HLA 외에서는 effect size 작음. 대부분 regulatory variant — non-coding region. 면역세포에서의 eQTL이 핵심.

### 4.8 면역치료 (Immunotherapy)

#### 4.8.1 Checkpoint inhibitor

| 표적 | Drug | 첫 승인 | 핵심 응용 |
|---|---|---|---|
| **CTLA-4** | ipilimumab | 2011 | melanoma → expanding |
| **PD-1** | pembrolizumab, nivolumab | 2014 | many tumors |
| **PD-L1** | atezolizumab, durvalumab, avelumab | 2016 | bladder, NSCLC |
| LAG-3 | relatlimab | 2022 (combo) | melanoma |
| TIGIT, TIM-3 | (clinical trials) | — | combination |

#### 4.8.2 CAR-T cell therapy

- Patient T cell 추출 → **Chimeric Antigen Receptor**(CAR: scFv + costimulation + CD3ζ) 유전자 도입 → 환자에게 다시 주입
- 최초 승인: 2017 tisagenlecleucel (Kymriah, CD19 CAR-T) for B-ALL
- 그 외: axicabtagene (Yescarta), brexucabtagene (Tecartus), idecabtagene (Abecma, BCMA for myeloma), ciltacabtagene (Carvykti, BCMA)
- 부작용: CRS (cytokine release syndrome), neurotoxicity (ICANS)
- 한계: solid tumor에서 어려움, antigen escape

#### 4.8.3 TIL therapy

Tumor에서 분리한 T cell을 ex vivo expansion 후 reinfusion. **Lifileucel (Amtagvi)** — 첫 TIL 제품 2024 승인 (melanoma).

#### 4.8.4 mRNA / Neoantigen vaccine

- **COVID-19 mRNA 백신** (BNT162b2, mRNA-1273) — 사상 최단 개발
- Personalized neoantigen vaccine — patient WES → neoantigen 예측 → mRNA 합성 → 투여
- BioNTech, Moderna 임상 진행 (melanoma, pancreatic 등)
- 2023 KEYNOTE-942 (Moderna + Merck): melanoma adjuvant에서 효능 시그널

#### 4.8.5 Bispecific antibody (BiTE)

T cell engager — 한 arm CD3 (T cell), 다른 arm tumor antigen. T cell을 강제 brought.
- Blinatumomab (CD19 × CD3) — B-ALL
- Tebentafusp (gp100/HLA × CD3) — uveal melanoma, **첫 TCR-mimic**

### 4.9 Tumor immunology

#### 4.9.1 TME (Tumor Microenvironment)

- **Hot vs Cold tumor**
- Hot: T cell infiltrated, IFN signature, immunotherapy 반응 ↑
- Cold: immune-excluded or desert, 반응 ↓
- **Spatial 분석**으로 직접 시각화 가능

#### 4.9.2 T cell exhaustion

만성 antigen 자극 → progressive functional loss. PD-1 → TIM-3, LAG-3, TIGIT 동시 발현. **TOX** transcription factor가 master regulator (Khan 2019, Scott 2019).

#### 4.9.3 면역치료 반응 biomarker

| Biomarker | 의미 | 한계 |
|---|---|---|
| **PD-L1 IHC** | tumor의 PD-L1 발현 | cutoff 논란, 종양마다 다름 |
| **TMB** (Tumor Mutational Burden) | 변이 수 ≈ neoantigen ↑ | 절단값 모호 |
| **MSI-H** (microsatellite instability-high) | MMR 결함, neoantigen 다량 | 강력 |
| **dMMR** (deficient mismatch repair) | MSI-H의 IHC 버전 | |
| **TIL density** | 침윤 T cell 정량 | 객관화 어려움 |
| **GEP/Immune signature** | RNA 기반 score | 다양 |
| **Neoantigen burden** | 예측된 neoantigen 수 | prediction error |
| **HLA LOH** | 종양의 HLA 결손 → escape | 자주 발생 |

### 4.10 항체 발견·디자인의 산업

- Bispecific, ADC (antibody-drug conjugate), CAR — 모두 항체 공학 기반
- **Patent landscape** — humanized antibody의 IP 게임, biosimilar
- **In silico → wet lab feedback loop** — Generate Biomedicines, Absci 같은 AI-first 회사

### 4.11 감염병의 면역체학

- **HIV** — broadly neutralizing antibody discovery, vaccine 어려움 (env protein의 다양성)
- **Influenza** — HA stem 표적 universal vaccine 시도
- **SARS-CoV-2** — repertoire의 sub-second mobilization, memory persistence
- **Hepatitis B/C** — HCV는 직접작용제로 cure, HBV는 여전히 어려움
- **Tuberculosis** — innate + T cell 복합 면역

### 4.12 데이터 자원

| 자원 | 내용 |
|---|---|
| **IMGT** | immunogenetics reference — V/D/J segment 표준 nomenclature |
| **IEDB** | epitope database |
| **VDJdb** | TCR-pMHC pairs |
| **McPAS-TCR** | disease-associated TCR |
| **OAS** | Observed Antibody Space — 2B sequences |
| **TCRdb** | repertoire summaries |
| **iReceptor** | AIRR-seq federation |
| **HLA Allele Database (IPD-IMGT/HLA)** | HLA reference |
| **Adaptive immunoSEQ public** | curated repertoires |
| **TCRdock, SAbDab** | structural databases |

---

## 5. 주요 연구 방법

### 5.1 Repertoire-seq workflow

```
Sample (PBMC, tissue)
  ↓
T or B cell isolation (선택)
  ↓
RNA 또는 gDNA 추출
  ↓
TCR/BCR-specific amplification (multiplex PCR or 5' RACE)
  ↓
Library prep + UMI
  ↓
Sequencing (Illumina paired-end 250+250 보통)
  ↓
V(D)J annotation (MiXCR, IgBLAST, TRUST4)
  ↓
Clone aggregation, error correction (UMI consensus)
  ↓
Downstream: diversity, sharing, lineage
```

### 5.2 Single-cell V(D)J + transcriptome (10x 5')

한 세포에서 동시에:
- Full TCR α+β (정확한 pair)
- Full BCR IgH + IgL
- 5' transcriptome (gene expression)
- 선택적으로 surface protein (Feature Barcoding/CITE-seq-like)

분석: scirpy (scanpy ext), Seurat + Dandelion, scRepertoire.

### 5.3 면역세포 분류의 표준 — flow cytometry, mass cytometry

- **FACS/Flow** — 5-20 fluorescent marker, ~10⁶ event/sample
- **CyTOF / Mass cytometry** — 40+ metal-tagged antibody, no spectral overlap
- **Spectral flow** — Aurora, 30+ marker
- **Single-cell omics가 점점 대체** 중이지만 — flow는 여전히 표준 (속도, 비용)

### 5.4 HLA binding 실험 측정

- **Mass spectrometry immunopeptidomics** — MHC에 실제 binding된 peptide를 IP 후 LC-MS/MS — "MHC ligandome"
- **Binding assay** — recombinant MHC + peptide → competition
- **Tetramer staining** — MHC + peptide tetramer로 antigen-specific T cell detection

### 5.5 면역세포 기능 시험

- **ELISpot** — single-cell cytokine 분비 검출
- **Intracellular cytokine staining (ICS)** — flow
- **Killing assay** — Cr-release, LDH, fluorescent
- **In vivo adoptive transfer** — mouse model

### 5.6 In silico — AI for immunology

| 영역 | 도구 |
|---|---|
| MHC binding | NetMHCpan, MHCflurry, MARIA |
| TCR-pMHC | TCRdock, PanPep, ESM-based |
| Antibody design | RFdiffusion, IgFold, ABlooper, AntiBERTa |
| Repertoire embedding | ImmunoML, DeepRC |
| Cell type | Azimuth, CellTypist (immune-tuned) |
| Disease classifier from repertoire | DeepCAT, TCR-classifier |

### 5.7 임상 측정 — 표준화의 노력

- AIRR Community minimal information standard
- HIPC (Human Immunology Project Consortium)
- ImmGen (mouse immunology)
- ImmuneSpace — 임상 immune data 공유

### 5.8 한국·아시아 자원

- **KOGES** (Korean Genome and Epidemiology Study) — 한국인 HLA 분포
- **K-MAP** — Korean HLA reference
- **KCDC, KDCA** 산하 immune resource
- Asian cancer immunology consortium

---

## 6. 현재 미해결 문제

### 6.1 TCR-antigen specificity의 일반 prediction

알려진 epitope-TCR pair는 ~수만 개에 불과(VDJdb). 그 외에서 — 임의의 CDR3 + 임의의 epitope의 binding을 예측하는 일반 모델은 — 여전히 어렵다. 2024년 모델들도 in-distribution에서만 잘함.

### 6.2 Class II prediction의 어려움

MHC-II peptide는 가변 길이(12-25aa), open-ended binding cleft → binding core 모호. Prediction 성능이 Class I보다 현저히 낮다.

### 6.3 Repertoire diversity의 sampling

한 사람의 ~10⁷ unique TCR clone을 ~10⁶ read로 측정 → undersampling. 진짜 diversity 추정에 통계적 가정 필요. Chao1, iChao 추정이 사용되지만 limitation.

### 6.4 Allele 다양성과 reference

HLA의 9000+ allele — reference genome 1개로 표현 불가. Pangenome approach 필요. HLA-LA, GraphTyper 같은 시도.

### 6.5 면역치료 반응자/비반응자 구분

PD-L1, TMB, MSI 모두 imperfect predictor. 진짜 답은 multi-modal — single-cell + spatial + repertoire + germline + microbiome 통합 시그니처가 필요하다.

### 6.6 자가면역의 인과 변이

GWAS hit이 100+ 있지만 — 대부분 non-coding regulatory variant. 어느 cell type, 어느 enhancer를 통해 작용하는지 — 면역세포의 eQTL/caQTL이 풀어야 할 숙제.

### 6.7 Innate immune memory ("trained immunity")

오랜 dogma인 "innate immunity는 memory 없음"이 깨지고 있음. BCG vaccination이 비특이적으로 다른 감염 보호 → epigenetic reprogramming. 메커니즘과 게놈 흔적은 진행 중인 연구.

### 6.8 종양의 면역 evasion 메커니즘 다양성

HLA LOH, β2m mutation, antigen presentation defect, immune-excluded TME, T cell exhaustion ... 환자별로 escape route가 다른데, biomarker로 layer-by-layer 진단하는 체계가 부족.

### 6.9 CAR-T의 solid tumor 적용

Blood cancer에서는 극적 효과지만 — solid tumor에서는 fizzle. 이유: antigen heterogeneity, TME hostility, trafficking 부족. 현재 가장 큰 미해결.

### 6.10 면역 다양성과 윤리·정의(equity)

대부분 면역체학 데이터·도구가 유럽인 ancestry에 편중. 아시아·아프리카 ancestry의 HLA allele frequency·repertoire base가 reference에 부족 → underserved population에서 prediction 성능 저하.

---

## 7. 미래 방향

### 7.1 Universal vaccine

Universal flu vaccine, pan-coronavirus vaccine — broadly neutralizing antibody와 conserved epitope 활용. AI-designed antigen이 후보 platform.

### 7.2 In silico antibody/TCR design 산업화

- RFdiffusion-based de novo binder
- AI-first biotech (Generate, Absci, Recursion Therapeutics)
- Wet-lab validation의 자동화 (DNA synthesis → expression → assay automation)

### 7.3 Personalized neoantigen therapy

- Patient WES → AI neoantigen 예측 → personalized mRNA vaccine
- 비용·시간 단축이 관건 (현재 6-12주 → 1-2주 목표)

### 7.4 Single-cell + spatial + repertoire 통합

한 환자의 종양 한 단면에서 — 세포 종류, 위치, 발현, TCR 모두 동시 측정 → 진정한 immune contexture mapping. STARmap-PLUS, HD spatial + TCR.

### 7.5 Patient-specific immune digital twin

면역세포 dynamics 모델 + 환자 데이터 → 치료 반응 예측 simulation. ODE, agent-based, neural ODE — 융합 중.

### 7.6 Trained immunity의 임상 응용

BCG, β-glucan 같은 trained immunity inducer가 노화, 비특이적 보호에 임상 활용 가능성.

### 7.7 Microbiome-immunity 통합

장내 microbiome이 면역치료 반응에 영향 (Akkermansia, Faecalibacterium 등). FMT + immunotherapy 시도.

### 7.8 Pan-ancestry 면역 reference

다인종 cohort — Asian, African, Indigenous — 의 HLA·repertoire reference 구축.

---

## 8. 참고

### 8.1 교과서·리뷰

- **Murphy K & Weaver C, *Janeway's Immunobiology*** — 면역학 표준 교과서, 10판
- **Abbas, Lichtman, Pillai, *Cellular and Molecular Immunology*** — 의학 중심
- **Paul WE, *Fundamental Immunology*** — encyclopedic, 7판
- Sharpe & Pauken, "The diverse functions of the PD1 inhibitory pathway" (Nat Rev Immunol 2018)
- Mardis, "Neoantigen approaches to cancer vaccines" (Nat Rev Cancer 2019)
- Greiff et al., "Mining adaptive immune receptor repertoires" (Trends Immunol 2015)

### 8.2 핵심 논문

- Tonegawa S, *Nature* (1983) — V(D)J 정리
- Davis MM & Bjorkman PJ, *Nature* (1988) — TCR 구조
- Robins HS et al., *Blood* (2009) — first HTS TCR-seq
- Stoeckius et al., *Nat Methods* (2017) — CITE-seq
- Khan O et al., *Nature* (2019) — TOX in exhaustion
- Theodoris CV et al., *Nature* (2023) — Geneformer
- Reynisson B et al., *NAR* (2020) — NetMHCpan-4.1
- Bradley P, *eLife* (2023) — TCRdock

### 8.3 도구

- **MiXCR**, **TRUST4**, **IgBLAST** — V(D)J annotation
- **OptiType, HLA-LA** — HLA typing
- **NetMHCpan, MHCflurry** — MHC binding
- **pVACtools** — neoantigen pipeline
- **scRepertoire**, **Dandelion**, **scirpy** — single-cell repertoire
- **immunarch**, **Alakazam** (R) — repertoire analysis
- **AbLang, AntiBERTa, IgFold** — antibody AI

### 8.4 연결된 페이지

- [bio-fields/single-cell-omics](single-cell-omics) — single-cell V(D)J 기반
- [bio-fields/cancer-genomics](cancer-genomics) — neoantigen, TME
- [for-ai/data/proteomics](../for-ai/data/proteomics) — antibody가 단백질
- [for-ai/tasks/clinical](../for-ai/tasks/clinical) — 임상 적용

### 8.5 추천 학습 순서

1. **Janeway's Immunobiology** 처음 5장 (면역 개요·V(D)J·MHC)
2. 한 dataset 실습: 10x PBMC + V(D)J → scirpy/Dandelion
3. NetMHCpan + pVACtools tutorial — neoantigen pipeline 한 번
4. **AlphaFold-Multimer + IgFold** — 항체 구조 한 번
5. Checkpoint inhibitor 임상 trial 결과 paper 몇 편

---

*최종 갱신: 2026-06-01*
