---
title: 단일세포체학 (Single-cell Omics)
parent: 생물학 분야별 (Bio Fields)
nav_order: 11
---

# 단일세포체학 (Single-cell Omics)
{: .no_toc }

세포 하나하나의 분자 상태를 직접 측정하는 — 평균(average)의 시대를 종결시킨 — 21세기의 핵심 측정 혁명.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. 분야 개요

**단일세포체학(Single-cell omics)** 은 조직(tissue)·집단(population) 단위로 평균낸 분자 정보가 아니라, **세포 한 개(single cell)** 라는 가장 자연스러운 생물학적 단위에서 게놈·전사체·후성체·단백체·대사체를 측정·분석하는 분과(discipline)이다. 2009년 첫 single-cell mRNA-seq 논문(Tang et al.) 이후 약 15년 만에, 한 실험에서 백만 단위 세포를 동시에 프로파일링하는 시대가 되었다.

### 1.1 왜 단일세포여야 하는가 — 평균의 함정

세포는 **이산적(discrete)** 이고 **이질적(heterogeneous)** 이다. 100,000개 세포가 섞인 조직 RNA-seq을 측정하면, 우리는 그 100,000개의 평균을 본다. 그 평균이 의미하는 바는:

- 80%의 흔한(common) 세포가 끌고 가는 신호
- 20%의 희귀(rare) 세포는 묻혀버림 — **희석(dilution)** 의 문제
- 두 개의 분리된 분포가 한 봉우리(uni-modal)처럼 보일 수 있음 — **Simpson's paradox** 류 통계 왜곡
- 세포 상태 전이(state transition) — 한 시점에서 진행 중인 비동기 과정은 평균이 무의미

> 한 종양에서 채취한 bulk RNA-seq의 `CD8A` 발현이 평균 10 TPM이라는 사실은, 세포 1%만이 1000 TPM으로 발현하고 나머지가 0인 상황과 — 100% 세포가 10 TPM으로 균일하게 발현하는 상황을 — 똑같이 보여준다. 두 시나리오는 면역치료 반응 예측에서 정반대일 수 있다.

### 1.2 단일세포가 답하는 질문

| 질문 | bulk로 가능? | single-cell의 답 |
|---|---|---|
| 이 조직에 어떤 cell type이 있나? | 추정만(deconvolution) | 직접 — clustering + marker |
| 희귀 세포(stem, malignant, infected)는? | 거의 불가능 | 발견 가능(1% 검출) |
| Cell type 비율 변화 vs 세포 내 발현 변화? | 분리 불가 | 분리 가능 |
| 분화·전이 trajectory는? | 시간점 평균만 | pseudotime 재구성 |
| 한 세포 안에서 RNA와 protein이 얼마나 일치? | 불가능 | CITE-seq, SCoPE-MS 직접 측정 |

### 1.3 단일세포가 바꿔 놓은 것

- **세포 분류학(cell taxonomy) 자체의 재정의** — 한 시기에 "B cell"이라 불리던 것이 single-cell 시대에는 12개 이상의 subset으로 쪼개졌다. Naive, transitional, marginal zone, GC dark zone, GC light zone, memory, plasmablast, long-lived plasma cell, IgM/IgG/IgA isotype별 ...
- **희귀 세포 발견** — 폐 alveolar에 0.5% 존재하는 ionocyte의 발견(2018)이 CFTR 발현의 ~50%를 담당함을 밝혀 cystic fibrosis 연구의 패러다임을 바꿨다.
- **종양 이질성(intra-tumor heterogeneity)** — 같은 환자의 같은 종양 안에도 면역치료에 반응하는 subclone과 저항하는 subclone이 공존함이 직접 보였다.
- **발달생물학(developmental biology)** — 수정란부터 성체까지 모든 cell lineage가 single-cell trajectory로 재구성 가능해졌다.

### 1.4 "Omics" 접미사의 단일세포 버전

| 측정 대상 | Bulk | Single-cell |
|---|---|---|
| 게놈(genome) | WGS | scDNA-seq, scWGS |
| 전사체(transcriptome) | RNA-seq | **scRNA-seq** (가장 성숙) |
| Chromatin accessibility | ATAC-seq | scATAC-seq |
| DNA methylation | WGBS, RRBS | scBS-seq, scWGBS |
| Histone mark | ChIP-seq, CUT&Tag | scChIC-seq, CUT&Tag-1cell |
| 단백체(proteome) | LC-MS/MS | SCoPE-MS, nano-PROT |
| 표면 단백질 + RNA | — | **CITE-seq**, REAP-seq |
| 대사체(metabolome) | LC-MS, NMR | single-cell mass spec(가장 도전) |
| 공간(spatial) | bulk slice | **MERFISH**, Visium, Xenium |

각 modality는 자체 페이지의 가치가 있을 정도로 깊지만, 이 분야의 통일성은 — **한 세포(one cell)** 라는 단위에 묶여 있다.

---

## 2. 역사와 이정표 (Milestones)

### 2.1 단일세포 시대 이전 — 단일세포 측정의 선조

- **1665, Robert Hooke** — `Micrographia`에서 처음으로 "cell" 명명. 코르크 조각 안의 작은 방.
- **1838-1839, Schleiden & Schwann** — Cell theory: 모든 생명체는 세포로 구성.
- **1858, Rudolf Virchow** — *Omnis cellula e cellula*. 세포는 세포에서.
- **1969, Leonard Herzenberg** — FACS(Fluorescence-Activated Cell Sorter) 발명. 한 번에 한 세포 단위로 분리 가능해짐. 단일세포 측정의 진정한 기원.
- **1980s** — Single-cell PCR, single-cell qPCR. 한 세포에서 한두 개 유전자 측정.
- **1990s-2000s** — Microarray가 발달했지만 input이 µg 단위로 single-cell 불가.

### 2.2 단일세포 RNA-seq의 탄생 (2009-2015)

| 연도 | 사건 | 의의 |
|---|---|---|
| **2009** | Tang et al., *Nat Methods* — 첫 single-cell mRNA-seq | 1세포에서 transcriptome 측정 증명. 처리량 단위 자릿수. |
| 2011 | STRT-seq (Islam et al.) | 5' tag, multiplexing 도입 |
| **2012** | **Smart-seq** (Ramsköld et al.) | Full-length transcript, sensitive |
| 2013 | CEL-seq (Hashimshony) | 3' tag, UMI 도입 |
| **2014** | **Smart-seq2** (Picelli et al.) | Sensitivity의 표준. 한 세포 ~10,000 유전자. |
| **2015** | **Drop-seq** (Macosko et al., *Cell*) | Droplet microfluidics로 처리량 폭증 — 10,000세포/일 |
| 2015 | InDrops (Klein et al.) | Drop-seq과 동시 발표. 비슷한 원리. |

> Drop-seq 논문이 2015년에 결정적이었던 이유: 그 전까지는 "single-cell이 좋긴 한데 100개 세포 측정에 며칠 걸린다"는 한계가 있었다. Drop-seq은 microfluidic droplet 안에서 세포 + barcoded bead를 캡슐화하여 — **한 droplet 안에서 일어난 reverse transcription의 cDNA에 cell-specific barcode가 붙는다.** 이 원리가 모든 droplet-based 기술의 기반.

### 2.3 산업화와 표준화 (2016-2019)

| 연도 | 사건 |
|---|---|
| **2016** | **Human Cell Atlas (HCA)** 출범 — Aviv Regev, Sarah Teichmann 주도 |
| 2016 | 10x Genomics Chromium 출시 (Drop-seq의 상용화) |
| 2017 | 10x v2 chemistry — 캡쳐 효율 ↑, ~3,000 genes/cell |
| 2017 | **CITE-seq** (Stoeckius et al.) — DNA-barcoded antibody로 단백질 + RNA 동시 |
| 2018 | sci-RNA-seq / SPLiT-seq — combinatorial indexing, 무한 처리량 |
| 2018 | scATAC-seq 상용화 (10x) |
| 2019 | 10x Multiome — ATAC + RNA 한 세포 |
| 2019 | Spatial transcriptomics: Visium 출시 (10x), MERFISH 산업화 |

### 2.4 백만 세포·foundation model 시대 (2020-현재)

| 연도 | 사건 |
|---|---|
| 2020 | Tabula Muris Senis — 23개 mouse organ × 모든 age |
| 2020 | COVID-19 immune atlas — 수개월 만에 수십 편 |
| 2021 | Stereo-seq (BGI) — nanoball + spatial, 도시 단위 해상도 |
| 2022 | Tabula Sapiens — 24개 human tissue, 500,000 세포 |
| 2022 | Xenium (10x), CosMx (NanoString) — *in situ* 차세대 spatial |
| **2023** | **scGPT** (Cui et al.) — 33M 세포로 학습된 transformer |
| 2023 | **Geneformer** (Theodoris et al.) — 30M 세포, MLM-style |
| 2023 | UCE (Universal Cell Embedding, Rosen et al.) — cross-species |
| 2024 | scFoundation, CellPLM, scELMo, scTab — 모델 폭증 |
| 2024 | CZI CELLxGENE Discover — 50M+ 세포 공개 |
| 2024 | Kedzierska et al. — "Foundation model이 진짜 simple PCA·Harmony보다 나은가?" 논쟁 본격화 |

### 2.5 데이터 규모의 변화

```
2009 (Tang et al.)         :          1 cell
2014 (Smart-seq2)          :        ~100 cells
2015 (Drop-seq)            :     ~10,000 cells
2017 (10x v2)              :    ~100,000 cells / experiment
2019 (sci-RNA-seq3)        :  ~2,000,000 cells / experiment
2024 (CELLxGENE)           : 50,000,000+ cells (cumulative public)
```

5년에 한 자릿수 — Moore 법칙보다 빠르다. 가격은 세포당 2014년 ~$50에서 2024년 ~$0.05 수준.

---

## 3. 핵심 개념

### 3.1 세포의 정의와 분류

세포(cell)는 **공간적으로 분리된, 자체 게놈을 가진, 막으로 둘러싸인** 생명의 기본 단위. 그러나 single-cell omics가 발달하면서, 다음 구분이 본질적이 되었다:

- **Cell type** — 안정적 정체성 (T cell vs B cell)
- **Cell state** — 일시적 상태 (activated T cell vs resting T cell)
- **Cell identity** — type + state의 통합

이 구분은 데이터 분석의 핵심이다. clustering으로 발견되는 cluster가 type인지 state인지를 결정해야 생물학적 해석이 가능해진다.

### 3.2 세포 수와 차원의 저주

전형적 scRNA-seq 데이터:
- 세포 수 N: 10,000 ~ 1,000,000
- 유전자 수 G: ~20,000 (human)
- 행렬: `N × G` 의 sparse count matrix
- Sparsity: 90-95% (대부분 0)
- 한 세포당 측정된 unique 유전자: 1,000 ~ 5,000개

**Sparsity의 두 원인:**

1. **Biological zero** — 진짜 발현 안 됨
2. **Technical zero (dropout)** — 발현했지만 sampling 실패

이 둘을 구분하는 것이 single-cell 분석 모든 통계의 핵심 문제다. ZINB(zero-inflated negative binomial) 모델, scVI의 학습된 dropout, MAGIC·SAVER 등의 imputation, 그리고 — "imputation을 하면 안 된다"는 반대 진영(이미 정보가 없는데 만들어내는 셈)까지 — 모두 이 sparsity에서 출발.

### 3.3 측정의 기술적 변동성

| 변동성 원천 | 영향 |
|---|---|
| Capture efficiency | 한 세포의 mRNA 중 ~10-20%만 cDNA로 |
| Cell size | 큰 세포는 더 많이 잡힘 — depth bias |
| Cell cycle | S/G2/M phase는 발현 패턴 자체가 다름 |
| Dissociation stress | tissue → single-cell 분리 과정의 ribosomal/heat shock gene 유도 |
| Doublet | 두 세포가 한 droplet → 잘못된 합성 세포 |
| Ambient RNA | dying cell에서 흘러나온 RNA가 다른 droplet 오염 |
| Batch effect | 실험 일자·기기·시약 lot에 따른 systematic shift |

이 모든 것을 적절히 처리하지 않으면 — clustering·trajectory·DE 결과가 생물학적 진실이 아니라 기술적 artifact일 수 있다.

### 3.4 정규화(Normalization)와 변환

**기본 가정**: 세포마다 측정된 총 transcript 수(library size, depth)가 다른데, 이것이 진짜 cell volume 차이를 반영하는지 vs 기술적 sampling 차이인지 불명.

**가장 흔한 절차** (scanpy default):
1. 각 세포의 count를 `target_sum`(보통 1e4)로 scaling
2. `log1p` 변환 — `log(x+1)` (분산 안정화 + 비대칭 완화)

대안: **SCTransform** (Hafemeister & Satija) — Pearson residual 기반, 분산-평균 관계의 정규화를 동시에. 더 정확하지만 무겁다.

### 3.5 차원축소의 두 단계

scRNA-seq에서 차원축소는 항상 **2단계**:
- **PCA → 50 dimension** (linear, noise filtering)
- **UMAP / t-SNE → 2 dimension** (시각화)

UMAP이 2018년 이후 표준이 된 이유:
- t-SNE는 global 구조 보존이 약함
- UMAP은 local + global을 절충
- 그러나 둘 다 — **거리는 신뢰할 수 없다.** 색칠된 cluster를 보는 용도.

### 3.6 Clustering — Leiden vs Louvain

Graph-based clustering이 표준:
1. PCA 공간에서 k-NN graph 구축
2. 그 graph에서 community detection

| 방법 | 특성 |
|---|---|
| **Louvain** (Blondel 2008) | 한 시대를 풍미. modularity maximization. 작은 cluster 못 잡음. |
| **Leiden** (Traag 2019) | Louvain의 결함(disconnected community) 해결. 현재 표준. |

`resolution` parameter가 cluster 수를 좌우. 정답은 없고 — **markerable** 한지(생물학적 marker로 설명 가능한지)가 검증.

### 3.7 Cell type annotation의 3가지 길

1. **Manual marker-based** — 도메인 지식 기반. `CD3D` ↑ → T cell, `MS4A1` ↑ → B cell, ...
2. **Reference-based mapping** — 잘 annotated된 atlas에 query 데이터를 projection
   - Symphony, scArches, Azimuth, CellTypist
3. **Foundation model embedding + label transfer** — scGPT, Geneformer의 임베딩 사용

도메인 전문가의 manual 검증이 여전히 gold standard. 자동 도구는 "잘 모르는 cell state"에 약하다.

### 3.8 Differential Expression (DE)의 함정

Bulk RNA-seq의 DE는 well-defined: 두 sample 그룹 비교. Single-cell은 다르다:

- **Per-cluster DE (vs rest)** — marker 찾기. Wilcoxon이 표준.
- **Between-condition DE within cluster** — 같은 cluster 내에서 condition 비교. 가장 어려움.
- **Pseudobulk** — 세포를 sample 단위로 합쳐서 DESeq2/edgeR 적용. **현재 가장 신뢰받는 방법** (Squair et al. 2021). 이유: 세포 수가 통계 검정의 n이 아니라 sample 수가 n이어야 함.

> 자주 보는 실수: 환자 2명에서 각 5,000세포 측정, condition별 DE를 10,000세포로 적용. → "환자 차이"가 "condition 차이"로 둔갑.

### 3.9 Batch effect와 integration

여러 실험·기증자·기술의 데이터를 합치려면 batch effect 보정이 필수.

| 방법 | 원리 | 강점/약점 |
|---|---|---|
| **Harmony** (Korsunsky 2019) | Iterative soft clustering + linear correction | 빠름, 표준 |
| **scVI** (Lopez 2018) | Variational autoencoder | 강력, GPU 필요 |
| **scANVI** | scVI + cell type label | semi-supervised |
| BBKNN | batch-balanced kNN | 매우 빠름 |
| Combat-seq | linear model | 단순, bulk와 호환 |
| **Mutual nearest neighbors (MNN)** | 두 dataset 간 mutual NN 찾기 | Seurat anchor의 기반 |

평가: **scIB benchmark** (Luecken et al. 2022) — batch correction과 biological signal 보존을 동시에 평가.

### 3.10 Doublet의 처리

Doublet = 한 droplet에 두 세포가 들어가서 합쳐진 transcriptome. 10x 8000세포 loading 시 ~6% 발생. 그대로 두면 "두 cell type의 중간"으로 보이는 가짜 cluster를 만든다.

| Tool | 원리 |
|---|---|
| **Scrublet** (Wolock 2019) | In silico doublet 생성 → kNN 분류 |
| **DoubletFinder** | 비슷한 simulation 기반 |
| **scDblFinder** (Bioconductor) | Random forest |

10x v3 chemistry에서 cell hashing(antibody barcode) 사용 시 — 같은 sample의 다른 hash가 한 droplet에 들어오면 직접 detection 가능.

---

## 4. 세부 영역

### 4.1 scRNA-seq — 가장 성숙한 modality

#### 4.1.1 화학(chemistry)의 분기

| 기술 | 원리 | 처리량 | 길이 | 비용 |
|---|---|---|---|---|
| **10x 3' v3** | Droplet, 3' tag, UMI | ~10K cells | 3' end만 | 표준 |
| **10x 5' v2** | Droplet, 5' tag (TCR/BCR도 가능) | ~10K cells | 5' end | 약간 비쌈 |
| **Smart-seq2** | Plate, full-length | ~96-384 cells | Full | 비쌈, 민감 |
| **Smart-seq3** (2020) | Plate, full + UMI | ~96-384 | Full+isoform | 가장 sensitive |
| **Parse Bio Evercode** | Combinatorial indexing | ~100K-1M | 3' | 저렴, fixation 가능 |
| **BD Rhapsody** | Microwell + bead | ~10K | 3' | targeted panel 강점 |
| **Fluent BioSciences PIPseq** | Particle-templated | ~10K | 3' | 작은 lab 친화 |
| **sci-RNA-seq3** | Combinatorial indexing | ~1M | 3' | 학술 표준 |

**선택 기준:**
- 처리량 우선 → 10x or Parse
- Isoform·alternative splicing → Smart-seq2/3
- 큰 cohort, 비용 우선 → Parse, sci-RNA-seq
- TCR/BCR 동시 → 10x 5' V(D)J

#### 4.1.2 UMI (Unique Molecular Identifier)

각 cDNA 분자에 부여되는 random barcode (~10nt). PCR amplification 후 같은 UMI = 같은 원래 분자. PCR 편향을 제거하고 진짜 분자 수를 셀 수 있게 함.

```
세포barcode + UMI + cDNA
   16nt         12nt
   ↓
같은 (cell-barcode, UMI, gene) → 1 count
```

### 4.2 scATAC-seq — chromatin accessibility

ATAC-seq의 single-cell 버전. Tn5 transposase가 열린(open) chromatin에만 끼어들어 sequencing adapter를 삽입.

| 항목 | 특성 |
|---|---|
| 측정 단위 | open chromatin peak (수십~수백 kb 단위 region) |
| 데이터 sparsity | scRNA-seq보다 더 sparse (~99%) — peak당 0 or 1 or 2 |
| 표준 도구 | 10x scATAC, signac, ArchR, snapATAC2 |
| 분석 흐름 | Tile/peak matrix → LSI(latent semantic indexing) → UMAP |
| 활용 | 조절 요소(enhancer) 발견, motif 분석, gene regulatory network |

scATAC는 scRNA-seq보다 cell type 해상도가 종종 떨어지지만 — **조절 메커니즘** 에 대한 정보를 직접 준다.

### 4.3 scBS-seq, scWGBS — DNA methylation

Bisulfite conversion으로 unmethylated C → U → T. 그러나 bisulfite는 DNA를 심각하게 손상시켜서 single-cell에서 효율이 낮음. 보통 한 세포에서 CpG의 20-40%만 cover. Smallwood et al. (2014)이 첫 demonstration.

응용: 발달 단계별 methylation 동역학, primordial germ cell의 epigenetic reprogramming.

### 4.4 scChIC-seq, CUT&Tag-1cell — histone mark

ChIP-seq의 single-cell 버전. H3K4me3 (active promoter), H3K27me3 (repressed), H3K27ac (active enhancer) 등을 한 세포에서 mapping.
- **scCUT&Tag** (Bartosovic et al. 2021) — pA-Tn5 fusion 사용. 가장 실용적.

### 4.5 CITE-seq, REAP-seq — RNA + 표면 단백질

DNA-barcoded antibody panel을 세포에 binding → 같은 droplet에서 RNA와 antibody barcode를 동시에 sequencing. RNA로는 surface protein이 잘 측정 안 되는 문제(낮은 mRNA-protein 상관)를 보완.

| 기술 | 특징 |
|---|---|
| **CITE-seq** (Stoeckius 2017) | 시초. 10x와 호환 |
| REAP-seq | Merck. 비슷한 원리. |
| TotalSeq™ (BioLegend) | 상용 antibody panel — 100+ markers |

표면 단백질은 면역세포 분류의 황금 표준(CD4, CD8, CD19, ...). RNA 측정으로는 약한 신호가 antibody로는 확실. 동시에 — **mRNA-protein discordance** 자체가 흥미로운 정보.

### 4.6 SCoPE-MS, nano-PROT — 단일세포 단백체학

Slavov lab(Northeastern)의 SCoPE-MS series가 선도. TMT labeling + carrier proteome으로 한 세포에서 ~1,000-3,000 단백질 정량. 진정한 의미의 single-cell proteomics는 아직 mass spec 감도의 한계.

### 4.7 Single-cell metabolomics — 가장 미개척

대사체는 단백질·RNA와 달리 amplification이 불가능(분자 자체를 만들 수 없음). 한 세포의 대사물질 양은 attomole 단위로 LC-MS 감도 한계. Imaging mass spectrometry, secondary ion mass spectrometry (SIMS)가 일부 가능.

### 4.8 Multi-modal — 한 세포에서 여러 modality

진정한 다층 정보(multi-omic) 이해를 위해 한 세포에서 여러 분자 종류를 동시 측정:

| 기술 | 측정 | 출시 |
|---|---|---|
| **10x Multiome** | ATAC + RNA | 2019 |
| SNARE-seq | ATAC + RNA | 2019 |
| **SHARE-seq** | ATAC + RNA | 2020 |
| Paired-Tag | histone + RNA | 2021 |
| **DOGMA-seq** | ATAC + RNA + protein | 2021 |
| **TEA-seq** | ATAC + RNA + protein (Trimodal) | 2021 |
| ASAP-seq | ATAC + protein | 2021 |
| scNMT-seq | methylation + chromatin + RNA | 2018 |
| G&T-seq | genome + transcriptome | 2015 |

Multi-modal 분석의 어려움:
- modality 간 sparsity 정도 다름
- modality 간 정보 양 비대칭
- integration: **MOFA+** (Argelaguet), **WNN** (Weighted Nearest Neighbor, Seurat), **totalVI** (CITE-seq), **MultiVI** (10x Multiome)

### 4.9 Spatial transcriptomics — 위치 정보의 회복

Single-cell의 가장 큰 약점: 세포를 분리(dissociate)하는 순간 — **공간 정보** 가 사라진다. 어느 세포가 어느 세포 옆에 있었는지, tissue architecture가 어떻게 조직되어 있는지 — 모름.

#### 4.9.1 두 가지 접근

**A. Sequencing-based (untargeted, 전체 transcriptome)**

| 기술 | 해상도 | 처리량 | 비고 |
|---|---|---|---|
| **Visium** (10x) | 55 µm spot (1-10 세포) | ~5,000 spots | 가장 흔함, 비교적 쉬움 |
| Visium HD | 2 µm | 더 많음 | 2024 출시. subcellular 근접. |
| **Slide-seq** (Rodriques 2019) | 10 µm bead | ~10,000 | 학술용 |
| Slide-seqV2 (2021) | 10 µm | ↑ | 감도 향상 |
| **Stereo-seq** (BGI) | 0.22 µm spot | million spots | nanoball + DNA, 도시 단위 area |
| DBiT-seq | 25 µm pixel | grid | microfluidic |

**B. Imaging-based (targeted panel, 위치 정확)**

| 기술 | 해상도 | panel 크기 | 비고 |
|---|---|---|---|
| **MERFISH** (Chen 2015) | subcellular | 100-1000 genes | combinatorial code |
| seqFISH+ (Eng 2019) | subcellular | 10,000 genes | 가장 큰 panel |
| **Xenium** (10x, 2022) | subcellular | 300-5000 panel | 상용 |
| **CosMx** (NanoString, 2022) | subcellular | 1,000-6,000 | 단백질도 동시 |
| MERSCOPE (Vizgen) | subcellular | 500-1,000 | MERFISH 상용 |
| ISS (in situ sequencing) | subcellular | ~100s | padlock probe |

#### 4.9.2 Spatial 분석 도구

- **Squidpy** (scanpy extension)
- **Seurat v5 spatial** 
- **STAGATE**, **GraphST** — graph neural network 기반 spatial domain detection
- **Cell2location**, **RCTD**, **CARD** — spot-level deconvolution (Visium은 spot이 다세포이므로)

#### 4.9.3 Spatial이 답하는 질문

- Tumor-immune interface의 공간 구조 — hot vs cold tumor
- Neuronal layer organization (e.g. cortex layer 1-6)
- Liver zonation (periportal vs pericentral)
- Lymph node의 GC(germinal center) 구조 in situ
- Developmental axis (anterior-posterior, dorsal-ventral)

### 4.10 Lineage tracing — 세포 가계도

세포가 어떻게 분열·분화해 왔는지 추적. 이전에는 형광 단백질 + 시간점 다중 sampling이었지만 — single-cell + DNA barcode로 paradigm shift.

| 기술 | 원리 |
|---|---|
| **CRISPR scarring** | Cas9이 동일 DNA target에 무작위 indel — 각 세포 고유 scar |
| LARRY (Weinreb 2020) | Lentiviral barcode library |
| **CARLIN, GESTALT** | embryo 단계 barcoding → 성체에서 lineage 재구성 |
| Polylox (Pei 2017) | Cre-loxP combinatorial recombination |
| Watermelon (Oren 2021) | Functional + lineage barcode |

CRISPR scarring + scRNA-seq → 어느 cell type이 어느 ancestor에서 왔는지 직접 확인 가능.

---

## 5. 주요 연구 방법

### 5.1 표준 분석 파이프라인 (scanpy)

도구별 표준 stack:
- **Python**: scanpy + anndata + scvi-tools + squidpy
- **R**: Seurat / SingleCellExperiment + Bioconductor

#### 5.1.1 12단계 표준 흐름

```
1. Raw data 로드 (10x → AnnData)
2. QC 지표 계산 (n_genes, total_counts, percent_mt)
3. Cell filtering (low quality + empty droplet)
4. Doublet 검출·제거 (Scrublet)
5. Ambient RNA 제거 (CellBender, SoupX)
6. Normalization + log1p
7. Highly Variable Gene 선정 (2000-5000개)
8. Scale (optional) + PCA
9. Batch correction (Harmony/scVI)
10. k-NN graph → UMAP → Leiden clustering
11. Marker gene + cell type annotation
12. 다운스트림 (DE, trajectory, ...)
```

각 단계의 파라미터 선택이 결과에 직접 영향. 표준 default가 있지만 — **데이터마다 검증** 필요.

### 5.2 Trajectory analysis — pseudotime

세포가 분화·전이 중일 때, 시간점 데이터가 없어도 **세포 상태의 연속체** 를 발현 패턴에서 재구성. 가장 영향력 있는 single-cell 발견 중 하나.

| 도구 | 모델 | 특성 |
|---|---|---|
| **Monocle 2/3** (Trapnell) | reverse graph embedding | 가장 오래됨, 직관적 |
| **Slingshot** (Street 2018) | principal curves | tree-like trajectory |
| **PAGA** (Wolf 2019) | partition-based graph abstraction | scanpy 기본, robust |
| **Palantir** (Setty 2019) | diffusion + entropy | branching fate prob. |
| **STREAM** | elastic principal graph | spatial + temporal |
| **TI methods benchmark** (Saelens 2019) | 45개 방법 비교 | 종합 평가 |

### 5.3 RNA velocity — 미래 예측의 벡터

La Manno et al. (2018, *Nature*) — splicing의 비평형(non-equilibrium)을 이용해 세포의 "미래 방향" 추정. Unspliced(intron-containing) RNA / spliced RNA 비율이 그 유전자가 늘어나고 있는지(transcription 진행 중) 줄어들고 있는지를 알려준다.

| 도구 | 발전 |
|---|---|
| **velocyto** (2018) | 원조 |
| **scVelo** (Bergen 2020) | dynamical model, 표준화 |
| **UniTVelo** (2022) | unified time, multi-lineage |
| **VeloVI** (Gayoso 2024) | scVI-기반, uncertainty quantification |

논쟁: 가정(equal degradation rate)이 항상 성립하지 않음. 일부 시스템에서 misleading. Bergen et al. (2024)의 "RNA velocity의 비판" 논문이 정직한 자기검열.

### 5.4 Cell type annotation의 reference-based 방법

| 도구 | 원리 |
|---|---|
| **Symphony** (Kang 2021) | Harmony 기반 fast projection |
| **scArches** (Lotfollahi 2022) | transfer learning, 새 dataset 추가 |
| **CellTypist** (Domínguez Conde 2022) | logistic regression, immune 전문 |
| **Azimuth** (Hao 2021) | Seurat workflow, web app |
| **scVI-based label transfer** | scANVI |

### 5.5 Compositional analysis — 세포 비율의 변화

단일세포 데이터는 **compositional**: 한 sample의 cell type 비율은 합이 1로 제약. 단순 t-test는 잘못된 추론을 한다.

| 방법 | 접근 |
|---|---|
| **scCODA** (Büttner 2021) | Bayesian Dirichlet-multinomial |
| **sccomp** (Mangiola 2023) | Beta-binomial, robust |
| **Milo** (Dann 2022) | neighborhood-level, cluster-free |
| **DA-seq** (Zhao 2021) | classifier-based |

특히 **Milo** 는 cluster를 미리 정의하지 않고 — **k-NN graph의 neighborhood 단위** 로 condition 간 cell density 변화를 본다. cluster 경계 모호한 transition 상태에 강하다.

### 5.6 단일세포 변이 검출

scRNA-seq read에서 SNV/variant calling이 가능하다 (정확도는 WGS에 미치지 못함). 활용:

- **mtDNA mutation** — 자연적으로 발생하는 mtDNA 변이를 lineage barcode로 사용 (Ludwig 2019, Lareau 2021)
- **Clonal hematopoiesis** — 혈액 세포의 clone 추적
- **Cancer subclonal structure** — inferCNV (CNV from RNA), CopyKAT
- **Allele-specific expression** — single-cell 단위 imprinting/escape

### 5.7 Gene regulatory network (GRN) 추론

| 도구 | 원리 |
|---|---|
| **SCENIC** (Aibar 2017) | TF + motif + co-expression |
| **GRNBoost2** | gradient boosting |
| **Pando** (Fleck 2023) | multi-omic (RNA + ATAC) GRN |
| **CellOracle** (Kamimoto 2023) | GRN-based perturbation simulation |

### 5.8 Perturbation single-cell — Perturb-seq

Dixit et al. (2016) — CRISPR sgRNA library + scRNA-seq. 한 실험에서 수천 개 유전자의 knockout이 transcriptome에 미치는 영향 동시 측정.

- **Perturb-seq, CROP-seq, CRISP-seq** — 거의 동시 발표(2016)
- **Sci-Plex** — 화학 perturbation (drug)
- **GWPS** (genome-wide Perturb-seq, Replogle 2022) — 모든 유전자 동시
- **MIMOSCA**, **scMAGeCK** — Perturb-seq 분석 도구

### 5.9 Foundation models for single-cell

NLP의 transformer가 single-cell로 — 2023년부터 폭발적.

| 모델 | 학습 데이터 | 학습 방식 | 특이점 |
|---|---|---|---|
| **scBERT** (Yang 2022) | 1M cells | MLM | 첫 본격 transformer |
| **scGPT** (Cui 2023) | 33M cells | Generative + MLM | 가장 인용됨 |
| **Geneformer** (Theodoris 2023) | 30M cells | rank-value encoding + MLM | gene network learning |
| **UCE** (Rosen 2023) | 36M cells, 8 species | contrastive | cross-species |
| **scFoundation** (Hao 2023) | 50M cells | Read-depth-aware | larger context |
| **CellPLM** (Wen 2023) | 11M cells | + spatial | spatial pretraining |
| **scELMo** (Liu 2023) | + LLM gene embedding | text-augmented | LLM 결합 |
| **scTab** (2024) | — | hierarchical cell type | classification |

논쟁: **Kedzierska et al. (2023) "Assessing the limits of zero-shot foundation models in single-cell biology"** — zero-shot로는 Geneformer/scGPT가 단순 baseline(scVI, PCA + kNN)에 종종 패배. **Fine-tuning 시에는 의미가 있음.** 이 논문이 분야의 자기검토를 촉발.

후속 평가: **Kedzierska 2024**, **scEval** benchmark, **scELMo systematic eval**. 결론: foundation model은 만능이 아니라 **특정 task(fine-tuning, transfer learning, atlas integration)에서 유용한 도구**.

### 5.10 Cell atlas와 데이터 공유

| 자원 | 운영 | 규모 |
|---|---|---|
| **Human Cell Atlas (HCA) Data Portal** | HCA consortium | ~tissue별 atlas |
| **CELLxGENE Discover** (CZI) | Chan Zuckerberg | 50M+ 세포 통합 |
| **Single Cell Portal** | Broad Institute | 1000+ studies |
| **PanglaoDB** | KTH Sweden | curated mouse + human |
| **Tabula Sapiens** | CZI Biohub | 500K human cells, 24 tissue |
| **Tabula Muris (Senis)** | Stanford | mouse, age-stratified |
| **Allen Brain Cell Atlas** | Allen Institute | brain 전문 |
| **HuBMAP** | NIH | spatial + single-cell, 인체지도 |

### 5.11 임상 응용

#### 5.11.1 면역 종양학(Immuno-oncology)

- **TIL (Tumor-Infiltrating Lymphocyte) phenotyping** — exhausted T cell, Treg, NK 비율
- **T cell exhaustion 마커** — PD-1, TIM-3, LAG-3, TOX
- **TCR clonality** — 종양 내 expanded clone vs reactive clone
- **Neoantigen-reactive T cell 동정** — TCR + 표면 marker
- **Response prediction** — 면역치료 반응자 vs 비반응자의 TME 차이

#### 5.11.2 발달과 태아 atlas

- **Human Developmental Cell Atlas (HDCA)** — Cao 등 2020-2024
- Embryonic gastrulation, organogenesis의 single-cell timeline
- Pluripotent stem cell → 분화 trajectory in vitro vs in vivo

#### 5.11.3 노화(Aging) atlas

Tabula Muris Senis (2020) — 3-24개월 마우스 23 조직. 노화 hallmark을 cell type별로 quantify. 같은 조직 내에서도 cell type에 따라 노화 속도가 다름.

#### 5.11.4 자가면역·염증성 질환

- IBD, RA, SLE, type 1 diabetes의 affected tissue single-cell atlas
- Disease-associated cell state 발견 (e.g., Disease-Associated Microglia, DAM)

### 5.12 윤리적 고려

- **Human embryo, fetal tissue** — 사용 규제(국가별 차이), informed consent
- **Ancestry diversity** — 대부분 atlas가 유럽 ancestry 편중. Africa, Asia 대표성 부족.
- **Patient privacy** — single-cell + genotype 결합 시 re-identification 위험
- **Indigenous communities and Biobanking** — 시료 동의의 윤리

---

## 6. 현재 미해결 문제

### 6.1 통계의 근본 — 무엇이 진짜 신호인가

- Zero 처리: imputation은 정보 만들기인가, 회복인가?
- Cell type vs cell state의 객관적 정의 — Leiden resolution 선택의 자의성
- **N vs n** 논쟁 — 환자 수가 검정력의 분모인가, 세포 수인가? (pseudobulk vs mixed model)

### 6.2 Foundation model의 진짜 가치

- Zero-shot 성능이 simple baseline에 자주 짐
- 어떤 downstream task에서 정말 유용한가
- 학습 데이터의 batch/protocol bias가 모델에 어떻게 누적되는가
- "in-context learning"이 가능한가? (gene expression의 NLP 유추 한계)

### 6.3 Modality 간 진정한 통합

- ATAC peak ↔ gene 연결: distal enhancer는 종종 100kb+ 떨어짐. correlation 기반은 부족.
- RNA-protein 불일치(scRNA vs CITE-seq protein) — 진짜 생물학 vs 측정 노이즈
- Spatial + scRNA + ATAC 3-way 통합 — 누락된 modality를 어떻게 imputate

### 6.4 인과(causation)와 동역학

- scRNA-seq은 cross-sectional snapshot — 시간 정보 부족
- RNA velocity의 가정이 깨지는 시스템 — 새 framework 필요?
- Live cell tracking + omics — 같은 세포의 시간 추적은 여전히 어렵다

### 6.5 데이터 표준과 재현성

- 같은 sample을 다른 lab에서 한 결과의 일치도가 낮은 문제
- HCA의 데이터 standard (CELLxGENE schema) 보급 정도
- 분석 파이프라인 버전·파라미터 보고의 미흡

### 6.6 임상에서 single-cell이 실용화될 수 있는가

- 비용: 환자당 여전히 $1,000-5,000 (panel + sequencing + 분석)
- 시간: turnaround 1-2주
- 진단·치료 결정에 정말 actionable한가?
- Single-cell biomarker가 bulk biomarker보다 임상에서 우위인 증거 부족

### 6.7 인간 외 종(non-model organisms)

- Non-model species의 reference genome quality 낮음
- Cross-species cell type homology — UCE 같은 시도가 있지만 미성숙

### 6.8 측정 자체의 한계

- mRNA capture efficiency가 여전히 ~10-20%
- 단백질 absolute quantification — antibody panel 제한
- Metabolite, lipid의 single-cell 측정은 아직 toy
- Live → fixed의 정보 손실

---

## 7. 미래 방향

### 7.1 Pan-tissue, pan-disease atlas의 통합

- HCA v1 완성 (2025-2027 예상)
- 100M+ 세포 통합 통계 모델
- Cross-tissue, cross-disease, cross-species의 unified representation

### 7.2 Foundation model의 성숙

- 더 큰 모델 + 더 많은 데이터가 정말 도움이 되는가
- Multi-modal foundation (RNA + ATAC + protein + spatial)
- In-context perturbation prediction
- Patient-specific fine-tuning

### 7.3 Spatial의 폭발적 성장

- Visium HD, Xenium 5K가 보편화
- **Whole organ atlas with spatial** — 인체 한 장기를 µm 해상도로 통째 mapping
- 3D spatial — serial section stacking, lightsheet + transcriptomics

### 7.4 Live-cell omics — 시간 차원

- Live cell + nondestructive readout (e.g., 단일세포 fluorescence reporter + sc-omics 결합)
- LIFE-seq, NICHE-seq 같은 시도
- Lineage tracing + functional state의 통합

### 7.5 임상 실용화 (Clinical single-cell)

- Tumor profiling at diagnosis
- 면역치료 반응 예측 biomarker
- Rare disease 진단 (희귀 cell state 발견)
- Single-cell-guided drug repurposing

### 7.6 합성생물학·세포공학과의 만남

- Cell type 만들기(direct conversion) → scRNA-seq로 확인
- Designer cell therapy의 quality control
- Organoid의 cell composition 표준화

### 7.7 AI for experimental design

- Active learning — 다음 sample을 어디서 채취할지 모델이 제안
- Perturbation prediction — knockout 효과 예측 후 실제 실험
- Self-driving lab + single-cell

---

## 8. 참고

### 8.1 교과서·리뷰

- **Aviv Regev et al., "The Human Cell Atlas"** (eLife 2017) — 분야 manifesto
- **Wagner et al., "Lineage tracing meets single-cell omics"** (Nat Rev Genet 2020)
- **Stuart & Satija, "Integrative single-cell analysis"** (Nat Rev Genet 2019)
- **Heumos et al., "Best practices for single-cell analysis across modalities"** (Nat Rev Genet 2023) — 최신 모범사례
- **Luecken & Theis, "Current best practices in single-cell RNA-seq analysis"** (Mol Syst Biol 2019) — tutorial로도

### 8.2 도구·튜토리얼

- **scanpy tutorials** — <https://scanpy.readthedocs.io>
- **Single-cell best practices book** — <https://www.sc-best-practices.org>
- **Seurat vignettes** — Satija lab
- **scvi-tools** — <https://scvi-tools.org>
- **CELLxGENE** — <https://cellxgene.cziscience.com>

### 8.3 핵심 논문 (시대별)

- Tang F et al. *Nat Methods* (2009) — first single-cell mRNA-seq
- Macosko E et al. *Cell* (2015) — **Drop-seq**
- Klein A et al. *Cell* (2015) — InDrops
- Stoeckius M et al. *Nat Methods* (2017) — **CITE-seq**
- Buenrostro et al. *Nature* (2015) — single-cell ATAC
- La Manno G et al. *Nature* (2018) — **RNA velocity**
- Cao J et al. *Nature* (2019) — sci-RNA-seq3, 2M cells
- Tabula Sapiens Consortium (2022) — pan-tissue human atlas
- Cui et al. *Nat Methods* (2024) — **scGPT**
- Theodoris CV et al. *Nature* (2023) — **Geneformer**

### 8.4 연결된 페이지

- [for-ai/data/single-cell](../for-ai/data/single-cell) — scRNA-seq 데이터 핸들링 실전
- [for-ai/data/spatial](../for-ai/data/spatial) — Spatial transcriptomics 실전
- [bio-fields/transcriptomics](transcriptomics) — Bulk 시대의 전사체학
- [bio-fields/epigenomics](epigenomics) — scATAC, scBS의 기반
- [bio-fields/cancer-genomics](cancer-genomics) — 단일세포 종양학
- [bio-fields/immunogenomics](immunogenomics) — TCR/BCR single-cell

### 8.5 추천 학습 순서

1. **Heumos et al. 2023 (Nat Rev Genet)** 리뷰 읽기
2. **scanpy PBMC 3K tutorial** 실습
3. **CITE-seq + Multiome** 데이터 한 번씩
4. **scGPT/Geneformer paper + Kedzierska critique** 묶음
5. Spatial은 별도 — Visium 데이터로 시작

---

*최종 갱신: 2026-06-01*
