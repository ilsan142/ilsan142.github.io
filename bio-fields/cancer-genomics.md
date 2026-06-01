---
title: 암유전체학 (Cancer Genomics)
parent: 생물학 분야별 (Bio Fields)
nav_order: 16
---

# 암유전체학 (Cancer Genomics)
{: .no_toc }

암(cancer)을 — 본질적으로 게놈의 진화 과정으로 보는 — 21세기 가장 큰 임상 영향을 미친 게놈학 분과.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. 분야 개요

**암유전체학(Cancer Genomics)** 은 종양(tumor)을 일으키는 게놈 변이의 종류, 발생 메커니즘, 진화(evolution), 진단·치료에의 응용을 다루는 분과. 명제는 단순하다 — **암은 본질적으로 유전체 질환(genomic disease)** 이다. 거의 모든 종양은 — 정상 세포의 게놈에 누적된 돌연변이로부터 발생한다.

### 1.1 핵심 명제 — "Cancer is a genomic disease"

이 명제가 본격적으로 받아들여진 결정적 순간들:
- **1976, Nowell** — 종양의 **clonal evolution** 모델
- **1989, Vogelstein** — colon cancer adenoma-carcinoma sequence (Vogelgram)
- **2008** — 첫 cancer whole-genome sequence (AML)
- **2013-2018** — TCGA가 33개 cancer type의 게놈을 공개
- **2020** — PCAWG (Pan-Cancer Analysis of Whole Genomes)가 2,658 게놈 정리

이로써 — 종양의 거의 모든 hallmark이 게놈 변이로 추적 가능함이 입증되었다.

### 1.2 분야가 답하는 핵심 질문

- 어떤 변이가 **driver**(암 유발)이고 어떤 것이 **passenger**(우연)인가
- 어떤 mutational process가 그 변이를 만들었는가 — signature
- 종양 안에 몇 개의 clone이 있고 — 어떻게 분화했는가
- 치료가 어떻게 종양의 진화 방향을 바꾸는가 — resistance
- 환자의 어떤 게놈 특성이 치료 반응을 예측하는가 — biomarker

### 1.3 임상 영향력

- **Targeted therapy** — imatinib (BCR-ABL), trastuzumab (HER2), osimertinib (EGFR), olaparib (BRCA) 등 수십 종
- **Immunotherapy biomarker** — TMB, MSI, neoantigen, HLA LOH
- **Liquid biopsy** — ctDNA로 진단·monitoring
- **MRD (minimal residual disease)** — 치료 후 잔존 종양 감지
- **Multi-cancer early detection** — GRAIL Galleri 등 신생 시장
- **Companion diagnostics** — 약물-진단 동시 승인 paradigm

### 1.4 다른 학문과의 관계

| 분과 | 암유전체학과의 관계 |
|---|---|
| [유전체학](genomics) | 변이 검출의 기반 |
| [기능유전체학](functional-genomics) | regulatory variant, eQTL의 cancer 응용 |
| [후성유전체학](epigenomics) | DNA methylation, chromatin 변화 |
| [단일세포체학](single-cell-omics) | intratumoral heterogeneity |
| [면역유전체학](immunogenomics) | neoantigen, TIL, TME |
| [미생물체학](microbiomics) | tumor microbiome, immunotherapy |

---

## 2. 역사와 이정표

### 2.1 암의 분자적 이해의 시작 (1900-1980)

| 연도 | 사건 |
|---|---|
| 1910 | **Peyton Rous** — Rous sarcoma virus, 바이러스가 암 유발 — 1966 노벨상 |
| 1953 | Watson & Crick — DNA 구조, 분자 종양학의 기반 |
| 1960 | **Nowell & Hungerford** — Philadelphia chromosome (CML) — 최초의 cancer-specific 게놈 변이 |
| 1969 | Huebner & Todaro — oncogene 가설 |
| **1971, Knudson** | **Two-hit hypothesis** — retinoblastoma (Rb) — tumor suppressor 개념 |
| 1975 | Cairns — 환경 발암물질과 cancer 통계 |
| **1976, Nowell** | **Clonal evolution** — Darwin적 진화 모델 |
| 1976 | Bishop & Varmus — **proto-oncogene** — *Src*가 정상 게놈에 — 1989 노벨상 |
| 1979 | Linzer & Levine — p53 발견 (처음엔 oncogene으로 오해) |
| 1982 | **First human oncogene cloned** — RAS (H-RAS) by Weinberg, Wigler, Barbacid |

### 2.2 종양 억제 유전자·driver 발견의 시대 (1980-2000)

| 연도 | 사건 |
|---|---|
| 1986 | Rb1 cloning — Friend, Bookstein, Lee |
| 1989 | **p53 reclassified as tumor suppressor** — Vogelstein lab |
| **1989-1990** | **Vogelgram** — colon cancer adenoma → carcinoma 게놈 진행 모델 |
| 1990s 초 | BRCA1 (1994, King), BRCA2 (1995) cloning — familial breast cancer |
| 1993 | APC — colon polyposis (FAP) |
| 1997 | Knudson, Cairns 등 모델의 종합 |
| 1999 | 첫 cancer genome project 논의 |

### 2.3 Cancer genome project의 시대 (2000-2018)

| 연도 | 사건 |
|---|---|
| 2003 | Human Genome Project 완료 — cancer 게놈 참조 |
| **2005** | TCGA(The Cancer Genome Atlas) pilot 시작 — NCI + NHGRI |
| 2006 | ICGC (International Cancer Genome Consortium) 출범 |
| **2008** | **First cancer whole-genome** — AML (Ley et al., *Nature*) |
| 2008 | First glioblastoma genome — TCGA |
| 2009 | First lung cancer, melanoma WGS — smoking, UV signature 가시화 |
| 2010-2014 | TCGA Pan-Cancer 발표 본격화 |
| 2013 | **COSMIC mutational signatures v1** — Alexandrov et al. 22 SBS signatures |
| **2018** | **TCGA 완료** — 33 cancer type, ~11,000 patients |
| 2018 | TRACERx (multi-region NSCLC) — intratumor heterogeneity |
| **2020** | **PCAWG (Pan-Cancer Analysis of Whole Genomes)** — *Nature* 27편 묶음, 2,658 WGS |

### 2.4 임상 응용 시대 (1998-현재)

| 연도 | 사건 |
|---|---|
| 1998 | **Trastuzumab** (HER2) FDA 승인 — 첫 targeted antibody |
| **2001** | **Imatinib (Gleevec)** — BCR-ABL → CML 치료 혁명 |
| 2003-2005 | EGFR mutation → gefitinib·erlotinib 반응 발견 |
| 2009 | KRAS mutation → anti-EGFR 무효 |
| 2010 | Ipilimumab — 첫 immune checkpoint |
| 2014 | Pembrolizumab — anti-PD-1 |
| 2014 | **Olaparib (PARPi)** for BRCA-mutant ovarian — **synthetic lethality** 첫 약물 |
| 2017 | **First tumor-agnostic FDA approval** — pembrolizumab for MSI-H |
| 2017 | **CAR-T (Kymriah)** for B-ALL |
| 2018 | NTRK fusion → larotrectinib, entrectinib — 모든 종양 type |
| 2019 | Erdafitinib — FGFR3-mutant urothelial |
| 2020 | **AlphaMissense, EVE** — variant effect AI |
| 2021 | **GRAIL Galleri** — multi-cancer early detection cfDNA test |
| 2022 | **Owkin, PathAI, UNI** — histology foundation models |
| 2023 | **Virchow** — Mahmood lab, slide-level FM |
| 2024 | Neoantigen mRNA vaccine 임상 데이터 |

### 2.5 데이터 규모

```
1990  : 1 cancer-related gene cloned (Rb)
2000  : ~50 known driver genes
2010  : ~300 driver genes (TCGA initial)
2020  : ~600 driver genes (Cancer Gene Census)
2024  : ~700+ — still discovering
```

---

## 3. 핵심 개념

### 3.1 Hallmarks of Cancer

**Hanahan & Weinberg (2000, 2011, 2022)** — 종양세포의 본질적 특성:

| Hallmark | 게놈적 기반 예 |
|---|---|
| Sustaining proliferative signaling | RAS, EGFR mutation |
| Evading growth suppressors | RB1, TP53 loss |
| Resisting cell death | BCL2 overexpression |
| Enabling replicative immortality | TERT promoter mutation |
| Inducing angiogenesis | VEGF |
| Activating invasion·metastasis | EMT gene expression |
| Reprogramming energy metabolism (2011) | IDH1/2 mutation, MYC |
| Avoiding immune destruction (2011) | HLA LOH, PD-L1 |
| Genome instability and mutation (enabling) | MMR/HR defect |
| Tumor-promoting inflammation (enabling) | — |
| **(2022 추가)** Unlocking phenotypic plasticity | lineage switching |
| Nonmutational epigenetic reprogramming | DNA methylation |
| Polymorphic microbiomes | — |
| Senescent cells | — |

### 3.2 Driver vs Passenger

**Driver mutation** — 종양세포에 선택적 우위(selection advantage)를 부여하는 변이.
**Passenger mutation** — 같이 따라온 우연한 변이. 평균 한 종양에 driver는 ~5-10개, passenger는 수천-수만 개.

#### 3.2.1 발견 방법

- **MutSigCV** (Lawrence 2014) — 배경 mutation rate 보정 후 over-mutated gene 발견
- **MuSiC** (Dees 2012)
- **OncodriveFM/CLUSTL** — functional impact
- **dN/dS in cancer** (Martincorena 2017) — 비동의 변이 비율 분석
- **20/20 rule** (Vogelstein 2013) — oncogene vs TSG 분류 휴리스틱
- **CHASM** (CHASMplus 2019) — ML 기반

#### 3.2.2 카탈로그

- **Cancer Gene Census (CGC)** in COSMIC — ~700+ curated driver
- **IntOGen** — Lopez-Bigas lab
- **OncoKB** — MSKCC, clinically actionable
- **CIViC** — community-curated, open

### 3.3 Oncogene vs Tumor Suppressor

| 특징 | Oncogene | Tumor suppressor |
|---|---|---|
| 작용 방향 | gain-of-function | loss-of-function |
| 하나만 변이? | 보통 한 allele이면 충분 (dominant) | 보통 두 allele 모두 필요 (recessive at cellular level) |
| 변이 패턴 | hotspot (recurrent specific mutation) | 분산 — anywhere truncating/missense |
| Knudson model | — | two-hit |
| 예 | KRAS, EGFR, MYC, BRAF | TP53, RB1, APC, PTEN, BRCA1/2 |
| Therapeutic | 직접 표적 (inhibitor) | 어려움 — 복원 약물 부재 |

### 3.4 Two-hit hypothesis — Knudson 1971

Retinoblastoma 관찰: familial type은 어린 나이에 양쪽 눈에 발생, sporadic은 늦은 나이에 한쪽. Knudson은 — **2번의 hit (mutation events)이 모두 일어나야 한다**고 추론. Familial은 germline에서 first hit 보유 → second hit만 필요 → 일찍 발병. Sporadic은 두 hit 모두 somatic → 늦게, 한쪽만.

이 logic이 **모든 tumor suppressor의 model**이 되었다. BRCA1, APC, PTEN 모두 같은 패턴.

### 3.5 변이의 종류

| 종류 | 정의 | 예 |
|---|---|---|
| **SNV** | 단일 염기 변이 | KRAS G12D |
| **Indel** | small insertion/deletion | EGFR exon 19 del |
| **CNV** (Copy Number Variation) | 증폭/결손 | HER2 amplification (2-30x), CDKN2A deletion |
| **SV** (Structural Variant) | 큰 재배열 | translocation (BCR-ABL), inversion |
| **Fusion gene** | 두 유전자 재배열 → 합성 단백질 | BCR-ABL, EML4-ALK, TMPRSS2-ERG |
| **Aneuploidy** | 염색체 수 이상 | trisomy/monosomy |
| **WGD** (Whole Genome Doubling) | 게놈 전체 배가 | ~30% solid tumor에서 |
| **Chromothripsis** | 한순간 chromosome shattering | ~2-3% |
| **Kataegis** | localized hypermutation cluster | APOBEC 매개 |
| **LOH** (Loss of Heterozygosity) | 정상 allele 소실 | BRCA1 LOH, HLA LOH |

### 3.6 Mutational signature — 발암 메커니즘의 지문

각 발암 mechanism은 — 특정 base substitution context의 패턴을 남긴다.

**COSMIC mutational signatures v3.4** (현재 표준):
- **SBS (Single Base Substitution)** — 96-context (6 변이 × 16 trinucleotide context). 80+ signature.
- **DBS (Double Base Substitution)** — 11+ signature
- **ID (Indel)** — 18+ signature
- **CN (Copy Number)** — 24+ signature (v3.3에서 추가)
- **SV** — chromosomal signature

**주요 SBS signature**:

| Signature | 원인 | 종양 |
|---|---|---|
| **SBS1** | 5mC → T deamination, aging | 모든 cancer, age 비례 |
| SBS2 | APOBEC (C → T) | bladder, breast, cervical |
| **SBS3** | HRD (Homologous Recombination Deficiency), BRCA1/2 loss | breast, ovarian, pancreatic |
| **SBS4** | tobacco smoking | lung, head/neck |
| **SBS5** | clock-like, unknown | all |
| **SBS6, 15, 26** | MMR deficiency | MSI-H tumors |
| **SBS7a/b** | UV light | melanoma, skin |
| SBS9 | POL η (SHM) | lymphoma |
| **SBS13** | APOBEC (C → G) | bladder, breast |
| SBS18 | ROS, MUTYH | colorectal |
| SBS22 | aristolochic acid | urothelial (Asia) |

**분석 도구**:
- **SigProfiler** (Alexandrov) — gold standard, COSMIC 표준
- **deconstructSigs** (Rosenthal 2016)
- **MutationalPatterns** (R)
- **HMF Tools** — Hartwig
- **SignatureAnalyzer** — Broad

### 3.7 Clonality와 종양 이질성

종양 안에 여러 subclone이 공존. **Variant Allele Frequency (VAF)** 분포가 clonal structure의 지문.

```
VAF = (variant reads) / (total reads at locus)
순수 clonal heterozygous: VAF ≈ 0.5
종양 purity p, clonal: VAF ≈ p/2 (heterozygous, normal contamination 고려)
subclonal: VAF < p/2 — 일부 세포만 보유
```

**Subclone reconstruction**:
- **PyClone / PyClone-VI** (Roth 2014) — Bayesian, copy number-aware
- **SciClone** (Miller 2014) — VAF clustering
- **DPClust** (Nik-Zainal) — Dirichlet process
- **PhyloWGS** — multi-sample phylogeny

### 3.8 Tumor Mutational Burden (TMB)

종양 1 Mb당 mutation 수. 일반적으로 nonsynonymous TMB가 면역치료 반응 예측에 사용.

- Low TMB: <5/Mb
- Intermediate: 5-20
- High: >20 (cutoff 종양 type별)

**FDA approval**: pembrolizumab tumor-agnostic for TMB ≥ 10/Mb (FoundationOne CDx).

### 3.9 Microsatellite Instability (MSI)

DNA mismatch repair (MMR) deficiency → microsatellite (short tandem repeat) length 변동.
- MSI-H, MSI-L, MSS (stable)
- **dMMR (deficient MMR)** — IHC 표지 (MLH1, MSH2, MSH6, PMS2)
- Lynch syndrome (germline MMR mutation)
- **Pembrolizumab — 첫 tumor-agnostic FDA 승인 (2017)** for MSI-H

### 3.10 Tumor purity와 ploidy

WES/WGS 분석에서 핵심 보정 변수:
- **Purity**: tumor sample 내 종양세포 비율 (보통 20-90%, 나머지는 stromal·면역)
- **Ploidy**: 평균 chromosome 복제 수 (정상 2, WGD 시 ~4)

도구: **ABSOLUTE** (Carter 2012), **Sequenza**, **PureCN**, **Battenberg**, **FACETS**.

### 3.11 신호 — Driver gene 발견에서의 statistical power

종양은 — 같은 type 내에서도 — 환자마다 다른 driver mutation을 가질 수 있다. 어떤 driver를 발견하려면:
- 그 종양 type의 충분한 sample (수백-수천)
- 배경 mutation rate에 대비한 excess 검출
- BMR(background mutation rate)이 trinucleotide context, replication timing, expression에 따라 다르다는 점 보정

이것이 MutSigCV가 풀려 한 문제. 그래도 **rare cancer**에서는 driver 발견이 여전히 어렵다.

---

## 4. 세부 영역

### 4.1 Cancer evolution dynamics — 4가지 model

**Nowell (1976)** 이후로 cancer 진화 모델은 확장되어 왔다.

| Model | 특징 |
|---|---|
| **Linear (Clonal succession)** | 한 clone이 다른 clone을 치환 |
| **Branched** (Nowell 1976) | tree 구조, 동시 공존 |
| **Punctuated** | 한순간 큰 변화 (chromothripsis, kataegis, WGD) |
| **Neutral** (Williams 2016) | 새 변이의 대부분은 selection 없이 drift — VAF 분포에서 보임 |

진화 분석은 **multi-region sequencing** 이 필요. **TRACERx (Swanton)** — 한 환자 NSCLC의 여러 부위 sequencing → spatial heterogeneity, parallel evolution 발견.

### 4.2 Chromothripsis와 Kataegis

**Chromothripsis** (Stephens 2011) — 한 번의 catastrophic event에서 한 chromosome이 산산조각 → 재조립. 게놈에서 10-100+ 재배열, copy number alternation 특이 패턴(2-3 state oscillating).

**Kataegis** — 한 region에 APOBEC-매개 hypermutation cluster.

이런 punctuated event들이 — 종양 진화의 "갑작스러운 비약"을 설명.

### 4.3 Copy Number 변화

- **Focal amplification** — small region 고배수 (HER2, MYC, CCND1, EGFR, MDM2)
- **Broad amplification** — 한 chromosome arm
- **Focal deletion** — CDKN2A, PTEN, RB1
- **Loss of heterozygosity (LOH)** — copy-neutral loss 포함
- **Chromosome-arm level** — 1q gain, 17p loss (TP53 위치)
- **Whole-genome doubling (WGD)** — solid tumor의 ~30%

**도구**: GISTIC2 (cohort 수준 amp/del 발견), ASCAT, Battenberg, Facets (sample 수준 allele-specific).

### 4.4 Structural variant detection

- Short-read은 SV 검출 한계 — split read, discordant pair만 가능
- **Long-read (PacBio, ONT)** — SV 직접 sequencing
- 도구: **Manta**, **DELLY**, **GRIDSS**, **SvABA**, **SVision** (deep learning)

**임상 fusion gene 발견**:
- BCR-ABL (CML)
- EML4-ALK (NSCLC, ~5%) → crizotinib, alectinib
- TMPRSS2-ERG (prostate, ~50%)
- ETV6-NTRK3, others (NTRK fusion) → larotrectinib
- FGFR fusion (cholangio, urothelial)
- RET fusion → selpercatinib

### 4.5 Mutation calling — somatic variant 검출

**Tumor-normal paired** 분석이 표준:

```
tumor.bam + normal.bam
  ↓
Mutect2 / Strelka2 / VarScan2 / DeepVariant-Somatic
  ↓
filtering (panel of normals, blacklist, germline DB)
  ↓
annotation (VEP, ANNOVAR, snpEff)
  ↓
clinical interpretation (OncoKB, CIViC)
```

도구별 특성:
- **Mutect2** (GATK) — Bayesian, 표준
- **Strelka2** — Illumina, fast
- **VarDict** — sensitive
- **DeepVariant Somatic** — DL-based, 최신

### 4.6 Germline cancer predisposition

5-10%의 cancer는 — **germline** mutation이 강력한 risk:

| Gene | 증후군 | Cancer |
|---|---|---|
| **BRCA1/2** | HBOC | breast, ovarian, prostate, pancreatic |
| TP53 | Li-Fraumeni | sarcoma, brain, multiple |
| APC | FAP | colon |
| MLH1/MSH2/MSH6/PMS2 | Lynch | colon, endometrial |
| PTEN | Cowden | breast, thyroid |
| **RB1** | retinoblastoma | retinal |
| RET | MEN2 | thyroid, pheochromocytoma |
| VHL | von Hippel-Lindau | kidney, hemangioblastoma |
| ATM, PALB2, CHEK2 | moderate-risk HBOC | breast |

**Hereditary cancer panel** — 임상 standard, 가족력 환자에 적용.

### 4.7 Liquid Biopsy — 비침습적 진단

#### 4.7.1 cfDNA, ctDNA

**cfDNA (cell-free DNA)** — 혈장에 떠다니는 짧은(~160 bp) DNA fragment. 모든 사람의 혈액에 존재.
**ctDNA (circulating tumor DNA)** — 그 중 종양에서 유래한 fraction. 보통 cfDNA의 0.01-10%.

#### 4.7.2 응용

| 응용 | 설명 | 상용 |
|---|---|---|
| **Companion diagnostic** | 알려진 mutation 검출 → 약물 선택 | Guardant360, FoundationOne Liquid |
| **MRD (Minimal Residual Disease)** | 수술 후 잔존 종양 monitoring | Signatera (personalized), Reveal |
| **Multi-cancer early detection (MCED)** | 무증상 시 다양한 cancer 조기 발견 | GRAIL Galleri, Helio, Exact |
| **Treatment monitoring** | 치료 중 ctDNA 동역학 → 효능 | 다수 |
| **Tissue-of-origin** | metastasis인데 origin 모를 때 | methylation 기반 |

#### 4.7.3 기술적 특징

- 매우 낮은 VAF (0.01-1%) → ultra-deep sequencing (~30,000-100,000x) 또는 panel
- UMI(unique molecular identifier) + duplex sequencing — error suppression
- Methylation 기반 — MCED의 핵심 (Galleri는 methylation pattern)
- Fragment length, end-motif도 정보적

#### 4.7.4 한계

- Sensitivity (early stage cancer는 ctDNA 매우 낮음)
- Specificity (CHIP - clonal hematopoiesis가 ctDNA-mimic 변이 생성)
- Tissue-of-origin 정확도
- 가격, reimbursement

### 4.8 Single-cell cancer genomics

#### 4.8.1 scRNA-seq

- Tumor cell vs immune vs stromal 분리
- Cell state heterogeneity within tumor
- **inferCNV**, **CopyKAT** — RNA에서 large CNV 추론
- T cell exhaustion, CAF subtype 발견

#### 4.8.2 scDNA-seq

- 직접 mutation·CNV 검출
- 10x scCNV, MissionBio Tapestri (targeted), DLP+ (Lansdorp)
- 종양 phylogeny 직접 재구성

#### 4.8.3 Combined modalities

- DLP+/scRNA-seq integration
- G&T-seq — same cell genome + transcriptome

### 4.9 Tumor Microenvironment (TME) — 게놈 외 layer

- **Immune contexture** — CD8+ T cell density, exhaustion state, Treg
- **CAF (Cancer-Associated Fibroblast)** — heterogeneous, supportive vs antagonistic
- **Endothelial cells, vasculature** — angiogenesis
- **ECM** — stiffness, hyaluronic acid (pancreatic 특히)
- **Spatial 분석** — Visium, Xenium으로 immune-tumor interface 직접 시각화
- **Tertiary lymphoid structure (TLS)** — favorable prognostic marker

### 4.10 Treatment context — 게놈 정보의 임상 적용

#### 4.10.1 Targeted therapy의 진화

| Year | Drug | Target | Cancer |
|---|---|---|---|
| 1998 | trastuzumab | HER2 | breast |
| **2001** | **imatinib** | BCR-ABL | CML |
| 2003 | gefitinib | EGFR | NSCLC (sensitizing mutation) |
| 2011 | crizotinib | ALK | NSCLC (EML4-ALK) |
| 2011 | vemurafenib | BRAF V600E | melanoma |
| 2014 | olaparib | PARP1/2 (BRCA mut) | ovarian |
| 2014 | ibrutinib | BTK | CLL |
| 2017 | osimertinib | EGFR T790M | NSCLC resistance |
| 2018 | larotrectinib | NTRK fusion | tumor-agnostic |
| 2020 | sotorasib | KRAS G12C | NSCLC |
| 2021 | adagrasib | KRAS G12C | NSCLC |

#### 4.10.2 Synthetic lethality

두 유전자가 동시에 결손되었을 때만 lethal — **PARP1/2 inhibitor + BRCA mutation** 이 paradigm.

원리: BRCA loss → HR deficient → 다른 repair 경로(BER, NHEJ) 의존. PARPi가 BER 차단 → cell death.

**PARP inhibitor**:
- Olaparib (Lynparza, 2014)
- Rucaparib, Niraparib, Talazoparib
- 적응증 확대: ovarian → breast → prostate → pancreatic
- HRD score (genome-wide HR deficiency) — BRCA 외 환자도 식별

기타 synthetic lethal:
- WEE1 inhibitor + TP53 mutation
- ATR inhibitor + ATM loss
- SMARCA2 + SMARCA4 loss (SWI/SNF)

#### 4.10.3 Resistance mechanism

- **Secondary mutation** — EGFR T790M (gefitinib resistance) → osimertinib
- **MET amplification** — bypass signaling
- **Lineage switching** — NSCLC adeno → small cell (RB1 + TP53 loss)
- **Phenotypic plasticity** — EMT, drug-tolerant persister
- **Pharmacokinetic** — efflux pump
- **Microenvironment-mediated**

#### 4.10.4 면역치료 게놈 biomarker

| Biomarker | 평가 | 응용 |
|---|---|---|
| **PD-L1 IHC** | ≥1%, ≥50% cutoff | 표준 |
| **TMB (high)** | ≥10/Mb (FoundationOne) | tumor-agnostic 승인 |
| **MSI-H/dMMR** | IHC + PCR | tumor-agnostic 승인 |
| **HLA LOH** | tumor의 HLA 결손 → escape | 예측 marker |
| **Neoantigen burden** | TMB의 정제된 버전 | 연구 |
| **GEP (gene expression profile)** | IFN-γ signature | 임상 |
| **Antigen presentation 결손** | B2M, HLA mutation | resistance |

### 4.11 Pan-cancer 분석

**PCAWG (2020, Nature 27편 묶음)** 의 발견:
- WGS에서 평균 4-5개 driver per tumor — exome에서 보다 많이
- non-coding driver (TERT promoter 등) 확인
- 47 distinct mutational signature
- WGD가 종양 진화의 주요 event
- chromothripsis 흔함 (전체의 22%, 일부 type에서 50%+)

**Pan-cancer atlas**: TCGA Pan-Cancer Initiative (33 cancer type 통합 분석), cBioPortal에서 인터랙티브 탐색.

### 4.12 AI in cancer genomics

#### 4.12.1 Variant effect prediction

| 도구 | 원리 | 영역 |
|---|---|---|
| **AlphaMissense** (Cheng 2023, Science) | structure + evolutionary | missense |
| **EVE** (Frazer 2021) | evolutionary VAE | missense |
| **ESM1v** | PLM zero-shot | missense |
| **PrimateAI-3D** (Gao 2023) | primate-trained | missense |
| **CADD, REVEL** | 전통 score combiners | 다양 |
| **SpliceAI** (Jaganathan 2019) | DL splice prediction | splicing |

#### 4.12.2 Histology AI

- **PathAI**, **Owkin** — biopharma 공급자
- **UNI** (Chen et al. 2024, Nat Med) — 100M+ image patch foundation model
- **Virchow** (Vorontsov et al.) — Mahmood lab, slide-level
- **CHIEF** (Wang 2024, Nature) — clinical histology + foundation
- 임상 응용: prognosis prediction, biomarker inference from H&E

#### 4.12.3 Multi-modal

- **AACR Project GENIE** — 100K+ patient real-world data
- GENIE Biopharma Collaborative
- LLM for clinical genomic report interpretation
- multi-omics + clinical fusion network

### 4.13 한국 암유전체

- **K-MASTER** — 한국형 cancer precision medicine cohort
- **KOGES** — Korean Genome Epidemiology Study (배경)
- 한국인 cancer panel — Onconext, Selumetinib panel 등
- 한국인 특이 발암 요인 — 위암 H. pylori, B형 간염, 한국 폐선암 EGFR mutation 빈도 높음 (~50% vs 서양 15%)

### 4.14 임상 자원

| 자원 | 용도 |
|---|---|
| **OncoKB** (MSKCC) | 약물-변이 actionability — FDA-level annotation |
| **CIViC** | community-curated clinical variant |
| **MyCancerGenome** | Vanderbilt, clinical context |
| **JAX-CKB** | Jackson lab clinical knowledgebase |
| **PharmGKB** | pharmacogenomics 일반 |
| **dbNSFP** | aggregated variant scores |
| **ClinVar** | germline (NCBI), cancer predisposition 포함 |

---

## 5. 주요 연구 방법

### 5.1 표준 cancer genomic analysis pipeline

```
1. Sample (tumor + matched normal, blood이 보통)
2. DNA 추출 + library prep (WES, WGS, panel)
3. Sequencing
4. Alignment (BWA-MEM, DRAGEN)
5. Pre-processing (mark duplicates, BQSR)
6. Somatic variant calling (Mutect2/Strelka2)
   + Germline calling (DeepVariant/HaplotypeCaller)
7. CNV / SV detection (FACETS, GRIDSS)
8. Tumor purity·ploidy (ABSOLUTE, PureCN)
9. Subclonal reconstruction (PyClone)
10. Mutational signature (SigProfiler)
11. Driver gene 분석 (MutSigCV, dN/dS)
12. Annotation (VEP, OncoKB, CIViC)
13. Clinical reporting
```

### 5.2 변이 priority 의 임상 framework

- **AMP/ASCO/CAP guideline (2017)** — 변이를 Tier I-IV로 분류
  - Tier I: strong clinical significance
  - Tier II: potential
  - Tier III: unknown
  - Tier IV: benign
- **ESMO ESCAT** — actionability scale
- **OncoKB level** — 1-4 + R1-R2 (resistance)

### 5.3 종양 진화 분석

- **Multi-region sampling** — 한 환자에서 여러 부위 (primary + metastases)
- **Subclonal reconstruction** — PyClone, PhyloWGS
- **Phylogenetic tree** — Treeomics, LICHeE
- **Temporal sampling** — 진단 시 vs 재발 시 → 진화 방향
- **TRACERx, GLASS (glioma)** — multi-region cohort

### 5.4 Spatial genomics for cancer

- **Visium** (10x) — H&E + transcriptome
- **GeoMx** (NanoString) — region of interest selection
- **Xenium, CosMx** — subcellular, panel
- **Spatial DNA** — slide-DNA-seq (Zhao 2022) — emerging
- 임상 응용: tumor-immune-stroma 공간 구조 → 면역치료 반응

### 5.5 Functional genomics in cancer

- **CRISPR screen** — 모든 유전자 KO → drop-out screen → essential gene 발견
- **DepMap** (Broad) — 1000+ cancer cell line × genome-wide screen → dependency 지도
- **Perturb-seq** — CRISPR + scRNA-seq → expression effect
- **Project Score** (Sanger)
- **Achilles, DEMETER** — 옛 RNAi era

### 5.6 Drug response prediction

- **CCLE** (Cancer Cell Line Encyclopedia) — cell line × drug × genome
- **GDSC** (Genomics of Drug Sensitivity in Cancer)
- **PRISM** (Broad) — 4500+ compound × 500+ cell line
- **Pre-clinical model** — PDX (patient-derived xenograft), organoid
- ML-based response prediction (DRP) — 여전히 active area

### 5.7 Drug screening의 진화

- **2D cell line** → **3D organoid** → **PDX**
- Patient-derived organoid biobank — HUB, Marie Curie
- 임상 — co-clinical trial (환자와 organoid 동시 치료)

### 5.8 종양 evolution 시뮬레이션

- **CSITE**, **TumorEv** — 진화 simulator
- **SCITE** — single-cell tumor evolution
- Cancer atlas projects의 모델링 기반

### 5.9 임상-게놈 통합 데이터

- **AACR Project GENIE** — 100K+ patient real-world (multi-institution)
- **GENIE BPC** (Biopharma Collaborative) — annotated outcomes
- **MSK-IMPACT** — MSKCC clinical sequencing > 50K cases
- **Foundation Medicine FoundationCORE** — RWE
- **All of Us** (US), **Genomics England**, **K-MASTER** (Korea)

### 5.10 Clinical trial 디자인의 게놈학적 진화

- **Basket trial** — 같은 mutation, 다른 cancer (e.g., BRAF V600E across cancers)
- **Umbrella trial** — 같은 cancer, 여러 mutation arm
- **Master protocol** — adaptive
- **NCI-MATCH, ASCO TAPUR** — 대규모 매칭 trial
- **Drug Rediscovery Protocol (DRUP)** — Netherlands

---

## 6. 현재 미해결 문제

### 6.1 비코딩(non-coding) driver

WGS로 검출되는 non-coding driver — TERT promoter 외에 — 진정한 driver를 발견하기 어렵다. Background mutation rate 모델이 non-coding region에 부정확.

### 6.2 Rare cancer

Sample 수가 적은 종양(GIST, neuroendocrine 등)에서 driver discovery는 statistical power 부족. Pan-cancer 통합으로 일부 보완.

### 6.3 Tumor evolution prediction

미래 progression·resistance를 — 진단 시점 게놈으로 예측하기는 어렵다. **fitness landscape** 모델링이 어려운 문제.

### 6.4 Drug-tolerant persister (DTP)

치료 직후 — 변이 없이 — 약물 견디는 cell state. Epigenetic·non-genetic resistance. 어떻게 detect하고 막을지 불명.

### 6.5 Immunotherapy biomarker — 정밀화

PD-L1, TMB, MSI 모두 imperfect. Spatial · multi-modal · single-cell 통합 시그니처가 필요. 한 환자의 반응 예측 정확도가 임상에서 충분히 높지 않음.

### 6.6 KRAS와 TP53 — 가장 흔한 driver의 약물화

KRAS는 ~30% solid tumor에서 발견되지만 — G12C에만 약물(2020 sotorasib). G12D, G12V, Q61X에는 효과적 약물 부족. TP53은 — 약 50% cancer driver이지만 — restoring agent 부재.

### 6.7 Tumor-microbiome 인과

종양 내 미생물(intratumoral microbiome) 보고가 — 최근 contamination 논쟁(Gihawi 2023 — Poore 2020 데이터 재분석 비판). 진짜 신호 vs reagent 오염 구분이 어려움.

### 6.8 Multi-cancer early detection 정확도

GRAIL Galleri 등 — sensitivity는 종양 type·stage 의존. Stage I에서 ~17%, stage IV에서 ~93%. False positive와 reflexive workup 부담.

### 6.9 Equity와 representation

대부분 cancer genome data는 European ancestry. African, Asian ancestry의 driver discovery, drug response 일반화에 한계.

### 6.10 Cost-effectiveness

WGS routine clinical use — 비용·해석 burden. Panel(targeted) vs WES/WGS의 임상 효용 비교 연구 진행 중.

---

## 7. 미래 방향

### 7.1 WGS routine clinical adoption

- 가격: WGS ~$500 (2025 추정) → routine 가능 영역
- 분석·해석의 표준화 (clinical reporting)
- 100,000 Genomes Project (UK), All of Us 등의 cohort에서 lessons

### 7.2 Tumor evolution-aware treatment

- 진화의 방향을 예측해서 — sequential therapy 디자인
- **Evolutionary therapy** — adaptive trial, intermittent dosing
- Mathematical oncology 학파의 부상

### 7.3 Spatial + Single-cell tumor atlas

- 모든 주요 cancer type의 spatial atlas
- HTAN (Human Tumor Atlas Network) — NIH, 진행 중
- 임상 cohort + spatial 결합

### 7.4 AI integration

- **Foundation model for cancer** — pathology (UNI, Virchow), multi-modal
- **LLM for clinical decision support**
- Variant interpretation 자동화 (AlphaMissense 등)
- Synthetic data로 rare cancer 보강

### 7.5 Liquid biopsy의 성숙

- MRD 임상 의사결정 표준화 (Signatera 등의 임상 가이드라인 진입)
- MCED screening의 cost-effectiveness 검증
- Methylation·fragmentomics의 통합

### 7.6 Personalized neoantigen vaccine

- WES → neoantigen → mRNA vaccine — 표준화·비용 절감
- Adjuvant setting에서의 효능 확립 (mRNA-4157/V940 KEYNOTE-942)
- 다른 cancer로 확장 (pancreatic, NSCLC)

### 7.7 Cell-of-origin과 차세대 lineage tracing

CRISPR lineage tracing + tumor 진화 — 직접 추적. Mouse cancer model에서 시작, 인간 종양에서는 mitochondrial mutation으로 surrogate.

### 7.8 Pan-cancer foundation model

- 모든 종양 type을 한 모델로
- Multi-modal: WES + RNA + WSI + clinical
- Few-shot transfer to rare cancer

### 7.9 Open data와 federated learning

- 환자 privacy 유지하며 multi-institution model 학습
- 한국·아시아 cohort 포함 cross-ancestry 모델

---

## 8. 참고

### 8.1 교과서·리뷰

- **Weinberg RA, *The Biology of Cancer*** (3판, 2023) — 표준 교과서, 분자생물학·게놈 통합
- DeVita VT et al., *Cancer: Principles and Practice of Oncology* — 임상 oncology bible
- Hanahan D & Weinberg RA, "Hallmarks of Cancer: The Next Generation" (Cell 2011); "Hallmarks: New Dimensions" (Cancer Discov 2022)
- Vogelstein B & Kinzler KW, "Cancer genes and the pathways they control" (Nat Med 2004)
- Stratton MR, Campbell PJ, Futreal PA, "The cancer genome" (Nature 2009) — paradigm-setting review
- Alexandrov LB et al., "The repertoire of mutational signatures in human cancer" (Nature 2020)
- Greaves M & Maley CC, "Clonal evolution in cancer" (Nature 2012)

### 8.2 핵심 논문

- Ley TJ et al., *Nature* (2008) — first cancer WGS (AML)
- Stephens PJ et al., *Cell* (2011) — chromothripsis
- TCGA — *Nature*, *NEJM* 등 (2008-2018) 다수
- Alexandrov LB et al., *Nature* (2013) — first mutational signatures
- **ICGC/TCGA PCAWG**, *Nature* (2020) — 27편 묶음
- Martincorena I et al., *Cell* (2017) — dN/dS in cancer
- Cheng J et al., *Science* (2023) — AlphaMissense
- TRACERx Renal — *Cell* (2018)
- Williams MJ et al., *Nat Genet* (2016) — neutral tumor evolution

### 8.3 도구

- **Mutect2** (GATK) — somatic variant
- **Strelka2** (Illumina) — somatic
- **SigProfiler** — mutational signatures (COSMIC 표준)
- **PyClone-VI** — subclonal reconstruction
- **ABSOLUTE, Sequenza, FACETS** — purity/ploidy
- **GRIDSS, Manta** — SV
- **CNVkit, FACETS, ASCAT** — CNV
- **inferCNV, CopyKAT** — scRNA에서 CNV
- **VEP, ANNOVAR** — annotation
- **OncoKB, CIViC** — clinical interpretation

### 8.4 데이터 자원

- **TCGA / GDC** (Genomic Data Commons) — <https://portal.gdc.cancer.gov>
- **ICGC / PCAWG** — <https://dcc.icgc.org>
- **cBioPortal** — interactive exploration — <https://www.cbioportal.org>
- **COSMIC** — 변이·signature·CGC — <https://cancer.sanger.ac.uk>
- **AACR Project GENIE** — <https://www.aacr.org/professionals/research/aacr-project-genie/>
- **DepMap** — <https://depmap.org>
- **CCLE / GDSC** — cell line × drug
- **HTAN** — Human Tumor Atlas Network — spatial tumor atlas

### 8.5 연결된 페이지

- [bio-fields/genomics](genomics) — 변이의 게놈 일반론
- [bio-fields/single-cell-omics](single-cell-omics) — intratumoral heterogeneity
- [bio-fields/immunogenomics](immunogenomics) — neoantigen, TME
- [bio-fields/epigenomics](epigenomics) — DNA methylation in cancer
- [bio-fields/microbiomics](microbiomics) — gut microbiome × immunotherapy
- [for-ai/data/variants](../for-ai/data/variants) — VCF, variant calling 실전
- [for-ai/tasks/variant-calling](../for-ai/tasks/variant-calling) — pipeline
- [for-ai/tasks/clinical](../for-ai/tasks/clinical) — 임상 적용

### 8.6 추천 학습 순서

1. **Weinberg, *Biology of Cancer*** 처음 10장 — 종양생물학 기초
2. **Hanahan & Weinberg 2022 Cancer Discov** — hallmarks 갱신
3. **Stratton, Campbell, Futreal 2009 Nature** — cancer genome 패러다임
4. TCGA portal에서 한 cancer type (예: BRCA, COAD) 직접 탐색
5. **Alexandrov 2020 Nature** + SigProfiler tutorial — mutational signature
6. **PCAWG 27편 묶음** — pan-cancer 통찰
7. cBioPortal로 한 환자 case study 만들어보기
8. **OncoKB level system** — clinical actionability

---

*최종 갱신: 2026-06-01*
