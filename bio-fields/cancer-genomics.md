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

#### 3.3.1 주요 driver의 분자 기능

**TP53 ("guardian of the genome")**:
- 393 aa, 4-domain: N-term TAD - DBD (DNA-binding domain, residues 94-312) - tetramerization - C-term reg.
- DBD에 변이 집중. **Hotspot codon: 175, 245, 248, 249, 273, 282** (모두 DBD). 248과 273은 DNA 직접 접촉 residue, 175와 245는 구조 안정성 residue.
- 정상 기능: DNA damage → ATM/ATR → p53 phosphorylation/stabilization → *CDKN1A* (p21), *BAX*, *PUMA*, *GADD45* 전사 → cell cycle arrest 또는 apoptosis.
- ~50% 전체 cancer에서 LOF — 단일 missense가 dominant-negative + gain-of-function (mutant aggregation).
- 약물: MDM2 inhibitor (idasanutlin, AMG-232), p53 reactivator (APR-246/eprenetapopt) 임상 진행.

**KRAS — small GTPase**:
- 189 aa, switch I·II + P-loop. GTP-bound = active (RAF-MEK-ERK·PI3K-AKT 활성), GDP-bound = inactive.
- **Hotspot: G12 (~80%), G13, Q61**. G12D > G12V > G12C > G12R 순으로 빈도. 모두 GTPase 활성 ↓ → 영구 GTP-bound → constitutive downstream signaling.
- **G12C** (lung)에만 **sotorasib (Lumakras, 2021)**, **adagrasib (Krazati, 2022)** — covalent cysteine binder. G12D, Q61는 아직 약물 부족(MRTX1133 임상 진행).

**EGFR — receptor tyrosine kinase**:
- Exon 18-21이 kinase domain. **Hotspot: L858R (exon 21, ~40%) + exon 19 deletion (~45%, del E746-A750 등)** = "sensitizing mutation" — gefitinib·erlotinib·osimertinib에 반응.
- **T790M (exon 20)** = "gatekeeper resistance" — 1st gen TKI에 저항, 3rd gen osimertinib에 감수.
- **Exon 20 insertion** — 별도 저항 그룹, mobocertinib·amivantamab.
- 한국 폐선암에서 EGFR mutation 빈도 ~50% (서양 15-20%) — 한국·일본·중국 동아시아 비흡연 여성에서 특히 높음.

**PIK3CA — PI3K catalytic subunit p110α**:
- 1068 aa, helical + kinase domain.
- **Hotspot: E542K, E545K** (helical domain) + **H1047R** (kinase domain). 모두 kinase activity ↑ → PIP2 → PIP3 → AKT 활성.
- Breast cancer ~30%, HR+/HER2−에서 가장 흔함. **Alpelisib (Piqray, 2019)** — PI3Kα selective inhibitor.

**BRCA1/BRCA2 — HR repair**:
- BRCA1 (1863 aa) — BRCT domain, E3 ligase. BRCA2 (3418 aa) — RAD51 binding (BRC repeats), ssDNA binding.
- 두 단백질 모두 **homologous recombination** 의 RAD51 nucleofilament 형성에 필수.
- Germline LOF (PTV) → 50-65% lifetime breast cancer risk (BRCA1), 40-55% (BRCA2). Ovarian 10-40%.
- HR deficient → NHEJ·MMEJ 의존 → mutational signature SBS3, indel signature ID6/ID8.
- **PARPi sensitivity (synthetic lethality)** — PARP1이 BER 차단되면 single-strand break → replication 시 DSB → BRCA-결손 세포는 HR 못 함 → cell death. **Olaparib (Lynparza, 2014), Niraparib, Rucaparib, Talazoparib**.

**BRAF — RAF kinase**:
- **V600E (kinase domain)** — 90% 이상 hotspot. melanoma ~50%, papillary thyroid 50%+, hairy-cell leukemia 100%, colorectal 10%.
- **Vemurafenib (2011), Dabrafenib** + MEK inhibitor (trametinib) — combination 표준.

**APC — Wnt pathway negative regulator**:
- 2843 aa. β-catenin destruction complex 구성요소 (with Axin, GSK3β, CK1).
- LOF → β-catenin 축적 → 핵 진입 → TCF/LEF 전사 → c-MYC, cyclin D1 induction.
- *APC* germline truncating → **FAP (Familial Adenomatous Polyposis)** — 어린 나이부터 수백~수천 폴립, ~100% 대장암.
- Sporadic colon cancer 80%+에서 somatic *APC* mutation.

### 3.4 Two-hit hypothesis — Knudson 1971

**Alfred Knudson (1971, *PNAS*)** — Retinoblastoma 환자 48명의 발병 연령 분포를 통계 분석.

**관찰**:
- **Familial RB**: 양안성(bilateral), 평균 발병 ~14개월, 다발성.
- **Sporadic RB**: 단안성(unilateral), 평균 ~30개월, 한 종양.

**추론**: RB이 한 세포에서 발생하려면 — **2번의 mutation event ("hit")이 같은 *RB1* locus의 양쪽 allele에 모두**. Familial은 모든 세포가 germline first hit 보유 → 한쪽 망막 세포에서 second somatic hit만 일어나도 RB → 양쪽 눈, 여러 병소, 빠른 발병. Sporadic은 두 hit 모두 somatic → 통계적으로 한쪽 눈에 한 종양.

**검증**: 1986년 *RB1* gene cloning (Friend, Bookstein, Lee) → 양쪽 allele LOF 직접 확인.

이 logic이 **모든 tumor suppressor의 model**이 되었다. *BRCA1/2*, *APC*, *PTEN*, *VHL*, *NF1*, *NF2* 모두 같은 패턴.

> **Loss of Heterozygosity (LOH)**: second hit이 종종 — point mutation이 아니라 — heterozygous loss (whole chromosome loss + reduplication, mitotic recombination, focal deletion). 그래서 hereditary cancer patient의 종양은 germline mutation allele이 LOH로 homozygous 되는 경우가 흔하다.

### 3.4.1 Vogelgram (1988-1990) — colorectal cancer adenoma-carcinoma sequence

Bert Vogelstein이 **Fearon & Vogelstein 1990 *Cell*** ("A genetic model for colorectal tumorigenesis")에서 정리한 다단계 모델:

```
Normal epithelium
  ↓ ( APC LOF — gatekeeper, Wnt 활성 )
Hyperplastic → Early adenoma
  ↓ ( KRAS G12D/G13D — proliferation 자극 )
Intermediate adenoma
  ↓ ( SMAD4/DCC loss — TGF-β 회피 )
Late adenoma
  ↓ ( TP53 LOF — apoptosis 회피 )
Carcinoma in situ → Invasive carcinoma
  ↓ ( additional genomic instability )
Metastasis
```

각 단계가 — 환자의 식이·시간(~10-15년)에 따라 진행. 이 모델이 **screening colonoscopy의 분자적 정당화** — 가장 흔히 인용되는 cancer progression model.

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

**주요 SBS signature — 분자 메커니즘별**:

| Signature | 분자 메커니즘 | 특징 trinucleotide | 종양 |
|---|---|---|---|
| **SBS1** | **5-methylcytosine spontaneous deamination → T at CpG**. 자발 deamination 속도가 일생 누적 → age-clock. | NCG → NTG | 모든 cancer, age 비례 (Alexandrov 2015 *Nat Genet*) |
| SBS2 | **APOBEC3A/3B cytidine deaminase** — C → U → U-G mismatch repair에서 C → T. TpC motif. | TCW (W=A/T) | bladder, breast, cervical, head/neck |
| **SBS3** | **HRD (BRCA1/2 loss)** — homologous recombination 결함 → NHEJ·MMEJ 의존 → 흩어진 C>G/T transversion + indel. PARPi sensitivity의 marker. | 전반적 dispersed | breast, ovarian, pancreatic, prostate (HBOC) |
| **SBS4** | **Tobacco smoking** — **benzo[a]pyrene** (BaP) → BPDE → guanine N7 alkylation → G:C → T:A transversion. CpG context 약화. | C>A at GpG/GpC | lung adenocarcinoma, head/neck (흡연자) |
| **SBS5** | Clock-like, mechanism 불명. 모든 조직 background. | 분산 | all |
| **SBS6, 15, 21, 26** | **MMR deficiency** — *MLH1*, *MSH2*, *MSH6*, *PMS2* 결손. replication slippage 보정 실패. **Lynch syndrome**. | C>T at NpCpN | colorectal MSI-H, endometrial, gastric |
| **SBS7a/b/c/d** | **UV light** — **cyclobutane pyrimidine dimer (CPD)** + 6-4 photoproduct at TT/CC. 잘못 복제 → C → T at TpC. | TT, TC | melanoma, BCC, SCC (피부) |
| SBS9 | **POL η (TLS polymerase)** — SHM 중 hypermutation. | 가변 | lymphoma (B-cell) |
| **SBS13** | **APOBEC3A/3B → C → G** (REV1 매개). SBS2와 짝. | TCW | bladder, breast |
| SBS18 | **ROS·oxidative damage** (8-oxo-G → T). *MUTYH* 결손에서 강함. | C>A at GG | colorectal (MAP syndrome), neuroblastoma |
| **SBS22** | **Aristolochic acid** (Asian herbal medicine) — N6-purine adduct → A>T. | T>A at CTG | urothelial, hepatocellular (대만·중국 herbal exposure) |
| SBS24 | Aflatoxin B1 → G>T at TGG | TGG context | HCC (sub-Saharan Africa, 동남아) |
| SBS35 | Platinum (cisplatin) | DNA adduct | post-chemo tumor |
| SBS84/85 | **AID (Activation-Induced cytidine Deaminase)** — B cell SHM의 게놈 외 활성. | WRC | B-cell lymphoma |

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

#### 4.1.1 Clonal evolution의 대표 임상 사례

- **AML — Ding et al. 2012 *Nature***: 8명의 AML 환자 진단 시 + 재발 시 WGS. 모든 환자가 진단 시 종양과 재발 시 종양이 **다른 dominant subclone**. Founding clone은 같지만 — chemotherapy가 minor subclone을 선택, 그것이 재발 시 majority가 되거나 / 진화 분기.
- **CLL — Landau et al. 2013 *Cell***: 149 CLL 환자. *TP53*, *SF3B1*, *ATM*, *NOTCH1* subclonal driver가 시간 따라 dominant로 부상. Subclonal driver 존재 자체가 — clinical outcome 악화 예측.
- **NSCLC — TRACERx (Jamal-Hanjani et al. 2017 *NEJM*)**: 100명, multi-region. *EGFR*은 clonal trunk, *PIK3CA·NF1·NFE2L2* 는 자주 subclonal. WGD가 trunk evolution의 핵심 사건. Parallel evolution (같은 gene에 다른 mutation이 다른 region에서) 흔함.
- **Glioma — GLASS consortium (2019 *Nature*)**: 222명 primary + recurrence. IDH-mutant glioma의 재발이 *TP53*, *RB1*, *MYC* 등의 secondary driver 획득.
- **Renal cell carcinoma — TRACERx Renal (Turajlic et al. 2018 *Cell*)**: 100명. ccRCC는 single founding event(*VHL* loss + 3p deletion) 후 punctuated SCNA → 진화 패턴이 metastasis potential 예측.

#### 4.1.2 Liquid biopsy의 분자 정밀도

| 응용 | 검출 한계 (VAF) | 기술 |
|---|---|---|
| Established tumor known mutation | 0.1-1% | standard NGS panel, ddPCR |
| MRD (post-surgery) | 0.01-0.05% | **MAESTRO** (Parsons 2024), **Signatera** (tumor-informed personalized panel) |
| MCED (asymptomatic) | <0.01% | methylation 기반 — **GRAIL Galleri**, **DELFI** (fragmentomics) |
| CHIP discrimination | — | tumor-informed panel로만 가능 — clonal hematopoiesis 변이 제외 |

**Methylation-based MCED 분자기전**: ctDNA fragment 끝의 짧은 sequence + **CpG methylation pattern**이 — tissue-of-origin signature를 보존. CCGA study (Liu et al. 2020 *Annals Oncol*)에서 GRAIL Galleri는 50+ cancer type에 대해 sensitivity ~52% (stage I-IV combined), specificity 99.5%, tissue-of-origin 정확도 ~89%.

**Fragmentomics**: 정상 cfDNA는 nucleosome 위치를 반영한 ~167 bp + 다배수 fragment 분포. ctDNA는 chromatin이 종양에서 다르므로 — 짧은(<150 bp) fragment 비율 증가. DELFI (Cristiano 2019 *Nature*)가 이 패턴으로 cancer detection.

### 4.2 Chromothripsis와 Kataegis

**Chromothripsis (Stephens et al. 2011 *Cell*)** — 한 번의 catastrophic event에서 한 chromosome (또는 chromosome 일부)이 수십~수백 조각으로 산산조각 → 무작위 재조립. **분자 트리거 가설**: micronucleus 형성 → mitosis 진행 중 micronucleus 안 DNA가 lagging → premature condensation → pulverization → reincorporation. Hatch & Hetzer 2015, Zhang 2015 *Nature*에서 직접 확인.

**Genomic signature**:
- 한 chromosome region에 10-수백 개 cluster된 재배열 (translocation, inversion, deletion).
- Copy number가 **2-3 state로 oscillating** (정상 + 한 단계 deletion만 — 산산조각 후 일부만 재조립).
- 결합 시 join 위치가 random — non-homologous end joining.
- 전체 cancer ~2-3%에서 보임, **SHH-medulloblastoma·neuroblastoma의 ~30%**, **acral melanoma 25%**.

**임상 사례**: chromothripsis가 *TP53* 결손과 동반 시 — *MDM2* + *CDK4* + *FRS2* amplification (12q region cluster) — sarcoma의 흔한 사건.

**Kataegis (Nik-Zainal et al. 2012 *Cell*)** — "thunderstorm" — 한 작은 region (수십 kb~수 Mb)에 APOBEC-매개 hypermutation cluster. 대부분 TpCpW context, C→T or C→G. 종종 SV breakpoint 근처에서 발생 — APOBEC의 ssDNA 활성과 일치.

**APOBEC family 분자기전**:
- *APOBEC3A* (APOBEC3A), *APOBEC3B* — cytidine deaminase.
- ssDNA에서 C → U deamination.
- Replication fork stall, DSB end resection, R-loop에서 ssDNA 노출 → APOBEC 활성.
- *APOBEC3B*는 nuclear, *APOBEC3A*는 nuclear+cytoplasm. 발현 자체가 일부 종양에서 dysregulated.

이런 punctuated event들이 — 종양 진화의 "갑작스러운 비약"을 설명. Gradualism이 아니라 — 한 세대에 큰 변화.

### 4.3 Copy Number 변화

- **Focal amplification** — small region 고배수:
  - **HER2/ERBB2** (17q12) — breast (15-20%), gastric (20%). Amplicon 10-100 copy. Trastuzumab·pertuzumab·T-DM1·T-DXd 표적.
  - **MYC** (8q24) — Burkitt lymphoma t(8;14), neuroblastoma (NMYC, 1p32, ~30%), prostate (~30% castration-resistant).
  - **CCND1** (11q13) — mantle cell lymphoma t(11;14), breast 15%.
  - **EGFR** (7p11) — GBM 50%+, NSCLC 일부.
  - **MDM2** (12q15) — sarcoma (well-differentiated liposarcoma 95%), GBM, melanoma.
  - **CDK4** (12q14) — sarcoma, melanoma. MDM2와 같은 amplicon 종종.
- **Broad amplification** — 한 chromosome arm gain (예: trisomy 8 in AML).
- **Focal deletion**:
  - **CDKN2A/B** (9p21) — homozygous deletion in 30%+ GBM, melanoma 25%, urothelial.
  - **PTEN** (10q23) — GBM, prostate, endometrial.
  - **RB1** (13q14) — retinoblastoma, SCLC, sarcoma.
  - **SMAD4** (18q21) — pancreatic 50%.
- **Loss of heterozygosity (LOH)** — copy-neutral loss 포함 (uniparental disomy). BRCA1, MMR gene의 second hit.
- **Chromosome-arm level** — 1q gain·17p loss (TP53 위치, 50%+ solid tumor)·8q gain (MYC)·10q loss (PTEN, GBM 90%+)·1p/19q codeletion (oligodendroglioma, 거의 100% diagnostic).
- **Whole-genome doubling (WGD)** — solid tumor의 ~30%. Bielski 2018 *Nat Genet* — WGD 후 LOH 패턴 → punctuated event. **Cyclin E / CDK2 hyperactivation, cytokinesis failure, slippage** 가 분자 trigger.

**도구**: 
- **GISTIC2** — cohort 수준 amp/del 발견, recurrent peak 통계.
- **ASCAT, Battenberg, FACETS, Sequenza, ASCETS** — sample 수준 allele-specific CN — BAF (B-allele frequency)와 LRR (log R ratio) 모두 사용.
- **CNVkit, CONTRA** — exome 기반 CN.
- **PURPLE** (Hartwig) — purity + ploidy + CN 통합.

### 4.4 Structural variant detection

- Short-read은 SV 검출 한계 — split read, discordant pair만 가능
- **Long-read (PacBio, ONT)** — SV 직접 sequencing
- 도구: **Manta**, **DELLY**, **GRIDSS**, **SvABA**, **SVision** (deep learning)

**임상 fusion gene — 분자 메커니즘**:

| Fusion | 종양 | 분자 mechanism | 표적 약물 |
|---|---|---|---|
| **BCR-ABL** t(9;22) "Philadelphia chromosome" | CML 95%, 일부 ALL | BCR의 oligomerization domain + ABL kinase의 dimerization → constitutive kinase 활성 (p210 또는 p190 isoform) | Imatinib (1st), Dasatinib·Nilotinib (2nd), Ponatinib (3rd, T315I 극복) |
| **EML4-ALK** inv(2)(p21p23) | NSCLC ~5% | EML4 coiled-coil → ALK kinase dimerization → constitutive activation | Crizotinib (1st), Alectinib·Brigatinib (2nd), Lorlatinib (3rd) |
| **ROS1 fusion** | NSCLC ~1-2% | ROS1 RTK dimerization | Crizotinib, Entrectinib, Repotrectinib |
| **TMPRSS2-ERG** del(21)(q22.2q22.3) | Prostate ~50% | AR-responsive TMPRSS2 promoter가 ERG (ETS TF) 발현 driver — androgen 자극 시 ERG ↑ | — (직접 약물 부재, AR axis 표적) |
| **PML-RARA** t(15;17) | APL (acute promyelocytic leukemia) | PML의 RING domain + RARA → 비정상 retinoid signaling, granulocytic 분화 정지 | ATRA (all-trans retinoic acid) + ATO (arsenic trioxide) — APL은 90%+ cure |
| **NPM1-ALK** t(2;5) | ALCL (anaplastic large cell lymphoma) | NPM1 oligomerization + ALK | Crizotinib |
| **ETV6-NTRK3, TPM3-NTRK1, others (NTRK fusion)** | tumor-agnostic ~1% (infantile fibrosarcoma 90%+) | NTRK kinase dimerization | **Larotrectinib (2018, first tumor-agnostic)** , Entrectinib |
| **FGFR fusion** (FGFR3-TACC3, FGFR2-BICC1) | Cholangiocarcinoma 10-15%, urothelial | FGFR kinase dimerization | Pemigatinib, Infigratinib, Erdafitinib |
| **RET fusion** (KIF5B-RET, CCDC6-RET) | NSCLC 1-2%, papillary thyroid 10-20% | RET kinase dimerization | Selpercatinib (Retevmo, 2020), Pralsetinib |
| **MYC translocation** (IGH-MYC) t(8;14) | Burkitt lymphoma | IGH enhancer가 MYC 발현 driver — Ig class switch 사고 | — (직접 표적 부재) |
| **BCL2 translocation** (IGH-BCL2) t(14;18) | Follicular lymphoma | IGH가 anti-apoptotic BCL2 발현 driver | Venetoclax (BCL2 inhibitor) |
| **MLL/KMT2A rearrangement** | infant AML, t-AML | MLL N-term + various partner → 발달 gene 비정상 활성 | Menin inhibitor (revumenib, 2024 승인) |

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

**1. Immune contexture**:
- **CD8+ T cell density·distribution** — Galon et al. 2006 *Science* "Immunoscore" — center of tumor + invasive margin의 CD3+/CD8+ density가 stage·grade보다 강한 colorectal 예후 인자.
- **Exhaustion state** — *PDCD1*+ *HAVCR2*+ *LAG3*+ TOX+ → 활성 회복 어려움 (앞서 single-cell 페이지).
- **Treg infiltration** — FOXP3+ density. tumor antigen tolerance 유지. Treg high → 면역치료 반응 ↓.
- **TIL clonality (TCR-seq)** — 종양 내 expanded clone이 antigen-specific 가능성. Bystander vs reactive 구분.
- **MAIT, γδ T, ILC** — 새로 주목.

**2. CAF (Cancer-Associated Fibroblast) — heterogeneous spectrum**:
- **myCAF** (myofibroblastic, *ACTA2*+ *POSTN*+ *MMP11*+) — collagen·ECM 생산, TGF-β 신호.
- **iCAF** (inflammatory, *IL6*+ *CXCL1*+ *CXCL12*+) — cytokine 분비, immune recruit.
- **apCAF** (antigen-presenting, *CD74*+ *MHC-II*+) — Treg induction 가능성 (췌장암).
- Elyada et al. 2019 *Cancer Discov*, Dominguez et al. 2020 *Cancer Discov* — pancreatic CAF heterogeneity 정립.

**3. Endothelial cells, vasculature — angiogenesis**:
- VEGF-A·B·C (gene *VEGFA*) → VEGFR2 (KDR) → tumor neovascularization. **Bevacizumab (Avastin, 2004)** — first anti-angiogenic.
- Tip cell vs stalk cell, lymphangiogenesis VEGF-C → VEGFR3.

**4. ECM (Extracellular Matrix)**:
- **Hyaluronic acid (HA)** — pancreatic ductal adenocarcinoma (PDAC)에 매우 풍부 → high interstitial pressure → drug delivery 방해. PEGPH20 (hyaluronidase) 임상 시도.
- **Collagen crosslinking** (LOX, LOXL2) — tissue stiffness ↑ → mechano-signaling → invasion 촉진.
- **Integrin signaling** — α5β1, αvβ3 등.

**5. MDSC (Myeloid-Derived Suppressor Cell)**:
- Granulocytic (G-MDSC: *CD11B*+ *LY6G*+ in mouse, *CD15*+ *CD33*+ in human) vs Monocytic (M-MDSC: *LY6C*+ in mouse, *CD14*+ *HLA-DR*low in human).
- ARG1 (arginine 고갈), iNOS (NO 생성), ROS — T cell 억제.

**6. TAM (Tumor-Associated Macrophage)**:
- M1-like (proinflammatory) vs M2-like (immunosuppressive, *MRC1*/CD206+, *CD163*+, *ARG1*+) — 종양에서 M2-skewed 우세.
- CSF1R inhibitor (pexidartinib, 2019 TGCT 승인) — TAM 표적.

**7. Spatial 분석** — Visium, Xenium, CosMx로 immune-tumor interface 직접 시각화. **Cell2location, RCTD** 로 spot-level deconvolution.

**8. Tertiary Lymphoid Structure (TLS)** — favorable prognostic:
- B cell follicle (CD20+, CXCR5+) + T cell zone (CD3+) + HEV (high endothelial venule, MECA-79+) 구성.
- DC-LAMP+ mature DC.
- TLS 존재 → anti-PD-1 반응 강력 예측 (Helmink 2020 *Nature*, Cabrita 2020 *Nature*, Petitprez 2020 *Nature* — melanoma, sarcoma, RCC).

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

**분자 원리**:
```
정상 세포:
  Replication 중 single-strand break (SSB) 발생 (매일 ~10,000 SSB/cell)
    ↓ PARP1이 SSB 감지 → PAR (poly-ADP-ribose) 부착 → BER (base excision repair) 활성
  SSB 미수복 시 → replication fork 충돌 → DSB (double-strand break)
    ↓ HR (homologous recombination) — BRCA1/RAD51 mediated → 정확 복구

BRCA1/2 결손 세포 + PARPi:
  SSB 발생 → PARPi가 PARP1 trap (PARP1이 DNA에 잡힌 채로 stuck)
    ↓ Replication fork 충돌 → DSB
    ↓ HR 결손 → DSB 복구 못 → genomic catastrophe → cell death
```
PARP1은 PARP catalytic activity 차단 + DNA trapping의 두 mechanism. **Talazoparib** > olaparib > niraparib > rucaparib 순으로 trapping potency 높음.

**PARP inhibitor 임상 데이터**:

| Drug | 승인 | 적응증 | 핵심 trial |
|---|---|---|---|
| **Olaparib** (Lynparza, AstraZeneca) | 2014 | germline BRCA-mut ovarian | SOLO-1, SOLO-2 |
| | 2018 | germline BRCA-mut breast (HER2−) | OlympiAD |
| | 2019 | germline BRCA-mut pancreatic | POLO |
| | 2020 | HRR-mut metastatic CRPC | PROfound |
| **Rucaparib** (Rubraca) | 2016 | BRCA-mut ovarian | ARIEL3 |
| **Niraparib** (Zejula) | 2017 | ovarian maintenance | NOVA |
| **Talazoparib** (Talzenna) | 2018 | germline BRCA-mut breast | EMBRACA |

**HRD score** — genome-wide HR deficiency proxy. 3 component:
- **LOH (Loss of Heterozygosity)** — telomeric LOH ≥ 15Mb 수
- **TAI (Telomeric Allelic Imbalance)** — chromosome end imbalance
- **LST (Large-scale State Transition)** — chromosome arm boundary CN 변화
3 score sum ≥ 42가 HRD-positive (Myriad myChoice). BRCA-mut 외 환자에서도 PARPi sensitivity 예측.

**기타 synthetic lethal**:
- **WEE1 inhibitor (adavosertib) + TP53 mutation** — G1 checkpoint loss → G2 checkpoint(WEE1 매개) 의존성 ↑.
- **ATR inhibitor (ceralasertib, elimusertib) + ATM loss** — replication stress checkpoint 양손 차단.
- **SMARCA2 + SMARCA4 loss (SWI/SNF complex)** — paralog redundancy. SMARCA4-null cancer에서 SMARCA2 inhibitor 임상 (rhabdoid tumor).
- **PRMT5 + MTAP deletion** — methylthioadenosine 누적 → PRMT5 dependency ↑. 9p21 deletion 환자.
- **WRN helicase + MSI-H** — MSI tumor가 WRN에 의존. WRN inhibitor 임상 진행.
- **KRAS G12C + SHP2 inhibitor** — RAS reactivation cycle 차단.
- **EZH2 inhibitor + ARID1A loss** (ovarian clear cell) — SWI/SNF·polycomb antagonism.

#### 4.10.3 Resistance mechanism — 분자 사례

**1. Secondary mutation (gatekeeper)**:
- **EGFR T790M** — 1st gen TKI (gefitinib, erlotinib) 사용 환자 60% 재발 시 검출. 790 threonine → methionine으로 large side chain → ATP-binding pocket의 affinity 회복 → drug 무력화. **Osimertinib** (3rd gen) covalent C797 binding으로 극복.
- **EGFR C797S** — osimertinib 저항. C797이 covalent binding site이므로 — Ser 치환 시 약물 결합 불가. 차세대 약물 개발 중.
- **ABL T315I** (imatinib resistance in CML) — gatekeeper threonine → isoleucine. **Ponatinib** (3rd gen)로 극복.

**2. Bypass signaling**:
- **MET amplification** (EGFR-TKI 저항의 ~20%) — MET-RTK가 ERBB3 dimerization 통해 downstream PI3K-AKT signaling 회복. Osimertinib + savolitinib combination.
- **HER2 amplification** — EGFR pathway bypass.
- **KRAS amplification or new mutation** — downstream bypass.

**3. Lineage switching (phenotypic plasticity)**:
- **NSCLC adenocarcinoma → small cell transformation**: EGFR-TKI 또는 osimertinib 치료 중 ~5-15%에서 — adenocarcinoma가 neuroendocrine small cell 표현형으로 전환. *RB1* + *TP53* double loss가 필요조건. EGFR mutation은 유지하지만 — small cell phenotype은 EGFR 의존성 잃음 → TKI 무효. Chemotherapy(etoposide + platinum)로 변경.
- **AR-driven prostate cancer → AR-null neuroendocrine prostate cancer (NEPC)** — enzalutamide·abiraterone 저항. *RB1*/*TP53* loss + chromatin reprogramming.

**4. Drug-tolerant persister (DTP)** — 변이 없이 약물 견디는 cell state. KDM6A/B histone demethylase 활성, GPX4 dependency (ferroptosis-sensitive). 일부 약물 중단 시 회복 → DTP는 reservoir.

**5. EMT (Epithelial-Mesenchymal Transition)**:
- E-cadherin loss + Vimentin gain + ZEB1/2, SNAI1/2, TWIST1 induction.
- Stem-like 표현형, drug efflux pump 증가, invasion·metastasis.

**6. Pharmacokinetic resistance**:
- **MDR1 (*ABCB1*) P-glycoprotein** — multi-drug efflux pump.
- **BCRP (*ABCG2*), MRP (*ABCC1*)** — 다른 ABC family.
- Cytochrome P450 (CYP3A4 등) induction.

**7. TME-mediated**:
- CAF (cancer-associated fibroblast)이 분비하는 HGF·FGF로 RTK 활성 회복.
- ECM-mediated integrin signaling으로 anoikis 회피.
- Hypoxia + HIF1α → resistance gene 발현.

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

**TCGA (The Cancer Genome Atlas, 2005-2018, NCI + NHGRI)**:
- **11,000+ 환자, 33 cancer type** (BRCA breast, LUAD lung adeno, COAD colon, GBM glioblastoma, ...)
- 측정: WES + RNA-seq + miRNA + methylation 450K array + RPPA (protein) + copy number array + 일부 WGS
- 총 **2.5 PB 데이터** 공개 (GDC, Genomic Data Commons)
- Pan-Cancer Atlas (2018) — 27편 *Cell* 묶음 — cancer type 횡단 통합 분석

**PCAWG (Pan-Cancer Analysis of Whole Genomes, 2020 *Nature* 27편 묶음)**:
- **2,658 환자 WGS** + matched normal — TCGA + ICGC 통합.
- WGS에서 평균 4-5개 driver per tumor (exome에서 보던 것보다 많이) — non-coding driver 발견 덕분.
- **Non-coding driver**: *TERT* promoter (chr5 1,295,228-1,295,250) C→T mutation in 71% melanoma, 50%+ glioblastoma — 두 hotspot C228T·C250T가 ETS family transcription factor binding 생성 → TERT 전사 ↑ → replicative immortality.
- **47 distinct mutational signature** (SBS, DBS, ID, SV) catalogued in COSMIC v3.
- **WGD (Whole Genome Doubling)** — 전체 solid tumor의 ~30%에서 검출, 종양 진화의 주요 punctuated event. Bielski et al. 2018 *Nat Genet* — WGD 후 LOH 패턴이 unique mutational footprint 남김.
- **Chromothripsis** 흔함 (전체의 22%, SHH-medulloblastoma·neuroblastoma 50%+, acral melanoma 25%).
- **Kataegis** 13% 전체.
- 평균 종양 게놈에 ~4-5 fusion event, ~1 large SV.

**Pan-cancer atlas**: TCGA Pan-Cancer Initiative (33 cancer type 통합), cBioPortal (MSKCC + Dana-Farber 운영)에서 인터랙티브 탐색 — clinician 친화적 UI로 변이 시각화.

**MSK-IMPACT (Memorial Sloan Kettering)**: 50,000+ 환자 임상 panel (505 cancer gene). 임상 결정에 routine 사용 — clinical actionability의 real-world reference.

**AACR Project GENIE**: 100,000+ 환자 multi-institution panel data — clinical outcome 연계 RWE (real-world evidence).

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

> **AlphaMissense** (Cheng et al. 2023 *Science*) — Google DeepMind. AlphaFold backbone에 weak supervision (human + primate variant frequency) + protein language model (MSA + structural context) 결합. **71M missense variant (전체 19,233 human gene의 가능한 모든 missense)** 에 대해 pathogenicity score 출력. ClinVar benchmark에서 AUC ~0.94. 32% likely pathogenic, 57% likely benign 분류. 발표와 동시 — public release로 임상 variant interpretation에 빠르게 적용.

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

- **K-MASTER** — 한국형 cancer precision medicine cohort, ~1만 환자 panel sequencing + 매칭 trial
- **KOGES** — Korean Genome Epidemiology Study (germline 배경, 21만명)
- **KCDB (Korea Cancer Big Data Platform)** — 임상-유전체 통합
- **KOMERI** — 한국임상의학연구소 분자진단 panel
- **OncoPro / OncoSeq** — 한국형 다중 driver panel
- **한국인 cancer cell line atlas** — KCLB (한국세포주은행) + 분석
- 한국인 cancer panel — Onconext, Caris(국내 배포), FoundationOne(국내 보험 일부) 등
- **Severance 종양 cohort**, **삼성서울 cancer genome cohort**, **서울대병원 K-MASTER 코어**

> **한국인 특이 발암 요인 & 변이 spectrum**:
> - 위암: *H. pylori* CagA+ 균주가 chronic inflammation 유도, ~80% 한국 위암과 연관. **EBV-associated gastric cancer**도 ~10% — *PIK3CA* mutation, PD-L1 amplification, methylator phenotype.
> - 폐선암 EGFR mutation 빈도 ~50% (서양 15-20%) — 비흡연 여성에서 80% 이상. *EGFR* exon 19 deletion, L858R이 dominant.
> - 간암(HCC): B형 간염 (HBV) integration 후 chronic inflammation — *TERT promoter*, *TP53*, *CTNNB1* mutation 패턴. 한국 HCC의 70%는 HBV 연관(서양은 HCV 또는 NASH 우세).
> - **Aristolochic acid signature (SBS22)**: 한방 약재(*Aristolochia*) 노출 → urothelial·HCC mutation. 대만·중국에서 강하고, 한국도 일부 관찰.
> - 자궁경부암 HPV 연관 — 한국 women 자궁경부암 dramatic 감소(HPV 백신 + screening) — 게놈학적으로 HPV integration 위치·copy number 분석.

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
