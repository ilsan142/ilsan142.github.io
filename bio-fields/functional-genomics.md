---
title: 기능유전체학 (Functional Genomics)
parent: 생물학 분야별 (Bio Fields)
nav_order: 6
---

# 기능유전체학 (Functional Genomics)
{: .no_toc }

게놈 서열이 어떻게 *기능* 으로 발현되는가 — 조절 요소, 전사인자, GWAS, 비코딩의 의미를 다루는 학문.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. 분야 개요

**기능유전체학(Functional Genomics)** 은 게놈의 *서열* 에서 한 걸음 더 나아가, *그 서열이 무엇을 하는가* 를 게놈 전체 규모로 묻는 학문이다.

### 한 줄 정의

> 기능유전체학 = "게놈의 모든 위치에 *기능 주석* 을 다는 일" — 어디가 인핸서이고, 어디가 프로모터이고, 어떤 변이가 발현을 바꾸고, 어떤 유전자가 어떤 표현형에 연결되는지.

### 유전체학과의 차이

[유전체학(Genomics)](genomics)이 *지도(map)* 를 그리는 일이라면, 기능유전체학은 그 지도에 *범례(legend)* 를 채우는 일이다.

| 차원 | 유전체학 | 기능유전체학 |
|---|---|---|
| **서열** | A·C·G·T를 읽는다 | 그 위에 *기능* 표지를 단다 |
| **변이** | 변이 카탈로그 작성 | 변이 → 표현형 인과 |
| **단위** | 위치, 좌표 | 유전자, 인핸서, TAD |
| **질문** | "거기 무엇이 있는가" | "그게 무엇을 하는가" |

### 왜 어려운가

DNA 서열만으로는 *대부분의 영역* 이 무엇을 하는지 알 수 없다.

- 단백질 코딩 영역(1.2%)은 *코돈 규칙* 으로 거의 결정적으로 해석 가능.
- 나머지 98.8%는? *조절요소(cis-regulatory element)*, *비코딩 RNA*, *반복서열*, *기능 미상* 이 섞여 있다.
- 한 인핸서가 어느 유전자를 조절하는지는 *서열만 보고* 알 수 없다. 거리도 멀고(최대 1 Mb), 3D 접힘에 따라 다르다.

따라서 기능유전체학은 *대규모 실험 데이터* 와 *통합 분석* 의 학문이다. ChIP-seq, ATAC-seq, RNA-seq, Hi-C, GWAS, CRISPR screen — 모두 한 게놈 위에 겹쳐 보는 게 핵심이다.

---

## 2. 역사와 이정표 (Milestones)

| 연도 | 사건 | 의의 |
|---|---|---|
| 1961 | Jacob & Monod — *lac* operon | 조절(regulation) 개념 정립 |
| 1967 | Gilbert — *lac* repressor 분리 | 첫 전사인자 분리 |
| 1981 | SV40 enhancer 발견 (Banerji, Schaffner) | 인핸서 개념 등장 |
| 1985 | DNase I hypersensitivity site (DHS) | accessible chromatin 측정 |
| 1996 | ChIP (chromatin immunoprecipitation) — Solomon, Varshavsky | 단백질-DNA 결합 측정 |
| 2002 | International HapMap Project | LD 구조의 게놈 전체 카탈로그 |
| **2003** | **ENCODE pilot phase 시작** | 비코딩 카탈로그의 시작 |
| 2005 | first GWAS — AMD (Klein et al.) | GWA 시대 개막 |
| 2007 | ChIP-seq 등장 (Mikkelsen, Barski) | 게놈 전체 단백질-DNA 지도 |
| 2009 | Hi-C 발표 (Lieberman-Aiden) | 3D genome 측정 가능 |
| **2012** | **ENCODE Phase 2 발표** — "80% functional" 주장 | 큰 논쟁 촉발 |
| 2012 | GTEx 시작 — eQTL 게놈 전체 | tissue-specific 발현 카탈로그 |
| 2013 | ATAC-seq 발표 (Buenrostro) | DHS의 간편 대체 |
| 2014 | TAD 발견 (Dixon, Dekker) | 3D 게놈 단위 |
| 2014 | CRISPR-KO screen — Wang, Shalem | 게놈 전체 perturbation 가능 |
| 2014 | Mendelian Randomization 본격 보급 | causal inference의 새 도구 |
| 2016 | Perturb-seq (Dixit, Adamson) | scRNA + CRISPR screen 통합 |
| 2017 | CUT&RUN (Henikoff) | ChIP-seq의 mild 대안 |
| 2019 | CUT&Tag (Henikoff) | 더 적은 세포로 chromatin profiling |
| 2020 | ENCODE Phase 3 — cCRE 카탈로그 (1M+ regulatory element) | |
| 2020 | UK Biobank WES 50만 / WGS 20만 | rare variant 시대 |
| 2021 | Enformer (DeepMind) — 196 kb DNA → 발현 예측 | regulatory genomics + AI |
| 2022 | PRS clinical implementation guidelines (ACMG, PGS Catalog) | |
| 2023 | 4D Nucleome Phase 2 — 3D + 시간 통합 | |
| 2024 | Variant-to-Function (V2F) pipeline 표준화 | GWAS 해석의 통합 |

{: .important }
> **ENCODE의 "80% functional" 주장 (2012)** 은 기능유전체학 사상 가장 격렬한 논쟁이었다. ENCODE는 "biochemical evidence (전사된다, 결합한다, accessible하다)" 를 기능의 정의로 사용했다. Dan Graur의 반박은 *evolutionary conservation* 을 기능의 정의로 제시했다 — 진정 기능적이라면 selection 압력으로 보존되어야 한다. 그 기준이면 8-15%만 기능적. 두 정의 모두 합리적이지만, 통용되는 용법은 점점 **conservation-based** 쪽으로 수렴 중이다.

### ENCODE — 가장 큰 functional genomics 프로젝트

- **Phase 1 (pilot, 2003-2007)**: 게놈의 1%에 대해 *모든* 가능한 assay 적용 — 비코딩의 *transcription·binding* 광범위함을 발견.
- **Phase 2 (2007-2012)**: 게놈 전체로 확장, *"80% functional"* 발표 (Nature, 2012).
- **Phase 3 (2017-2020)**: cCRE (candidate Cis-Regulatory Element) 카탈로그 — 약 100만 개 식별. SCREEN portal.
- **Phase 4 (2020-)**: 단일세포 차원, perturbation 통합.

##### ENCODE Phase 3 (2020) 핵심 수치

- 1,635개 cell type/tissue 실험, 4 organism (인간·생쥐·웜·파리).
- **926,535 인간 cCRE**, **339,815 마우스 cCRE**.
- cCRE 분류: PLS (promoter-like, ~34k), pELS (proximal enhancer-like), dELS (distal enhancer-like, ~720k), CTCF-only, DNase-only.
- ChIP-seq: 1,810 TF / histone target × 다양 세포 = ~14,000 experiments.

##### Roadmap Epigenomics

- 111 *reference epigenome* (정상 1차 조직·세포 위주).
- 각 reference에 6+ core mark (H3K4me1/3, H3K27me3, H3K36me3, H3K9me3, H3K27ac) + DNase + WGBS + RNA-seq.
- chromHMM 18-state segmentation 전체 제공.

핵심 가치 (논쟁과 별개로):

- 모든 데이터·도구 *공개*.
- *통일된 데이터 처리 파이프라인* 제공.
- 다양한 cell line·조직에서 동일 assay 반복.

### 4D Nucleome

NIH 2015 launch. *3D 게놈 구조 + 시간 차원* = 4D. 발달·세포주기·자극 반응 동안 chromatin 구조 변화 카탈로그.

---

## 3. 핵심 개념

### 3.1 조절 요소 (Cis-Regulatory Elements)

DNA 자체에 있는 *조절 시그널* — *cis* 는 "같은 분자 위에 (= 같은 chromosome)" 의미.

#### Promoter (프로모터)

전사 시작 부위 근처 (TSS — Transcription Start Site).

| 부위 | 위치 | 역할 |
|---|---|---|
| **Core promoter** | TSS ± 50 bp | RNA Pol II 결합 (TATA-box, Initiator, TFIIB-recognition) |
| **Proximal promoter** | -250 ~ -50 bp | TF binding site (Sp1, NF-Y 등) |
| **Distal promoter** | -1 kb까지 | 추가 TF |

TATA-box를 가진 promoter는 ~10-20%. CpG island promoter (인간 ~70%)는 TATA가 없는 대신 *broad initiation* 패턴.

##### Pol II 전사 시작의 분자 단계

1. **Pre-initiation complex (PIC) 조립** — TFIID (TBP + TAF1-13)가 TATA-box 또는 INR (Initiator)에 결합 → TFIIA, TFIIB, RNA Pol II + TFIIF 모집 → TFIIE, TFIIH (XPB·XPD helicase + CDK7 kinase) 가입.
2. **Promoter melting** — TFIIH의 XPB가 ATP 가수분해로 DNA 11-15 bp 풀기 (transcription bubble).
3. **Abortive initiation** — 처음 ~10 nt RNA를 *반복* 제작 후 폐기 (~10-15회).
4. **Promoter escape** — TFIIH CDK7이 Pol II CTD의 Ser5를 인산화 → general factor 해리 → elongation 시작.
5. **Promoter-proximal pausing** — Pol II가 TSS +30~+60 bp에서 *멈춤* (DSIF, NELF). 인간 *대부분* 유전자가 이 단계에서 paused 상태로 대기.
6. **Pause release** — P-TEFb (CDK9-CyclinT)이 DSIF·NELF·Pol II Ser2 인산화 → productive elongation.

{: .note }
> **MYC oncogene과 P-TEFb** — MYC가 promoter에 결합한 Pol II의 pause release를 *직접* 가속한다 (Rahl 2010 *Cell*). 이것이 MYC의 광범위한 transcriptional amplifier 역할의 분자 기반.

#### Enhancer (인핸서)

거리에 상관 없이 (수십 kb ~ 1 Mb), 방향에 상관 없이 표적 유전자 발현을 *증가* 시키는 cis-element.

- TF binding cluster이며, *루프 형성* 으로 target promoter와 물리적 접촉.
- 평균 200-2000 bp. 보통 *조직 특이적*.
- 마커: H3K4me1 (poised), H3K4me1 + H3K27ac (active), p300/CBP 결합, DHS / ATAC accessible, **eRNA (enhancer RNA)** 전사.

#### Silencer

표적 유전자 발현을 *억제* 하는 cis-element. 인핸서보다 *덜* 연구됨. 최근 H3K27me3·PRC2 결합과 연관됨이 밝혀짐.

#### Insulator

*경계* 역할. enhancer-promoter 통신을 막거나, heterochromatin spreading을 차단.

- 핵심 단백질: **CTCF** (CCCTC-binding factor).
- TAD 경계의 거의 모든 곳에 CTCF binding이 있음.

#### Super-Enhancer (SE)

여러 enhancer가 *cluster* 된 영역 (보통 8 kb 이상). H3K27ac이 극도로 강함.

- **Master regulator** TF를 cluster로 결합.
- *세포 정체성(cell identity)* 결정 유전자에서 풍부.
- 암세포는 oncogene 위에 SE를 가짐 → **BRD4 inhibitor (JQ1)** 가 표적.

##### Pluripotency super-enhancer — 구체 예

배아줄기세포(ESC)의 SE는 **OCT4 (POU5F1)·SOX2·NANOG·KLF4** 가 cluster로 결합. 핵심 표적: *NANOG*, *ESRRB*, *MYC*, *PRDM14*. OCT4-SOX2 heterodimer는 *CATTTGCATAACAATGG* (composite motif) 에 결합 — 단독 모티프보다 ~100배 강한 affinity. Whyte 2013 *Cell* 에서 인간 ESC SE 카탈로그 발표.

##### BRD4·MED1·LLPS

SE에 BRD4 (acetyl-lysine reader, BD1·BD2 bromodomain), MED1 (Mediator subunit), Pol II가 *liquid condensate* 형성 (Sabari 2018 *Science*; Cho 2018 *Science*). JQ1 (BET inhibitor, +1 µM)이 BRD4-acetyl 결합 차단 → condensate 와해 → SE 의존 유전자 발현 급락. MYC-driven 림프종(BL, MM, DLBCL)에서 효과.

#### 인핸서-프로모터 통신의 분자 메커니즘

- **TF cluster + Mediator (26 subunit)** 가 enhancer에 결합 → Mediator의 tail module이 Pol II CTD에 직접 contact.
- **Cohesin (SMC1A/SMC3/STAG1/2/RAD21)** 가 enhancer-promoter loop 안정화. CTCF가 boundary.
- **eRNA**: enhancer가 양방향 짧은 RNA 전사 (CAGE로 검출). NELF·negative elongation 인자 해제에 기여 (Schaukowitch 2014). 대표 사례: *NRIP1* enhancer에서 ERα-dependent eRNA가 PRR loading 가속.
- **Promoter-proximal pause release** 가 enhancer 효과의 주요 출력 — *발현량* 보다 *pause 해제 속도* 의 차이가 본질.

### 3.2 전사인자 (Transcription Factor, TF)

DNA *특정 서열* 에 결합해 전사를 조절하는 단백질.

| Family | DNA 결합 도메인 | 예시 |
|---|---|---|
| **Zinc finger** | C2H2, GLI-type 등 | CTCF, SP1, GLI1 |
| **bHLH** (basic helix-loop-helix) | basic region | MYC, MAX, MYOD1, ASCL1 |
| **Homeodomain** | 60 aa helix-turn-helix | HOX, OCT4, PDX1 |
| **bZIP** (basic leucine zipper) | basic region + leucine zipper | FOS, JUN, ATF |
| **Nuclear receptor** | zinc finger + LBD | ER, AR, GR, RAR |
| **Forkhead** | winged helix | FOXP3, FOXA1 |
| **T-box** | T-domain | TBX5, EOMES |
| **ETS** | ETS domain | ELK1, ERG |

#### 대표 TF의 motif와 발생학적 역할

| TF | Motif (consensus) | 핵심 역할 |
|---|---|---|
| **OCT4 (POU5F1)** | ATGCAAAT (POU) / 합성 OCT-SOX (CATTTGCATAACAATGG) | pluripotency — Yamanaka factor |
| **SOX2** | (A/T)(A/T)CAA(A/T)G | NSC·pluripotency |
| **NANOG** | TAAT(G/T)(G/T) | pluripotency 유지 |
| **MYC / MAX** | CACGTG (E-box) | 세포 증식·대사 |
| **p53 (TP53)** | RRRCWWGYYY (×2 half-site) | DNA damage response |
| **NF-κB (RELA·p50)** | GGGRNNYYCC | 염증·면역 |
| **GATA1/2/3** | (A/T)GATA(A/G) | 조혈·림프계 |
| **PAX6** | TCACGCWTSA | eye·신경 발달 |
| **HOXA9·HOXB4** | TAATTA core | hematopoietic stem cell, AML |
| **FOXA1/2** ("pioneer") | TGTTTAC | liver·전립선, 닫힌 chromatin 진입 |
| **CTCF** | CCGCGNGGNGGCAG (19 bp) | insulator·TAD boundary |
| **AR (Androgen receptor)** | AGAACA(N)3TGTTCT (palindrome) | 전립선암 driver |
| **ER (Estrogen receptor)** | AGGTCAnnnTGACCT (ERE) | 유방암 |

#### Binding motif

TF는 *짧은 서열 패턴(motif, 보통 6-15 bp)* 을 선호. PWM (Position Weight Matrix) / PFM (Position Frequency Matrix) 으로 표현.

```
A: 10  2  0  8  3
C:  2  1 10  0  4
G:  3  9  0  1  3
T:  5  8 10 11 10   ← consensus는 각 위치 최대
```

- 데이터베이스: **JASPAR**, **HOCOMOCO**, **CIS-BP**.
- 도구: MEME, HOMER, FIMO.

#### Cooperative binding

TF는 *혼자* 보다 *조합* 으로 작동. 다음이 협력의 형태:

- **Composite element**: 두 TF가 인접해 동시에 결합.
- **Pioneer factor**: 닫힌 chromatin에 먼저 진입 (FOXA1, PU.1, OCT4).
- **Settler vs pioneer**: settler는 이미 open된 region에만 들어옴.

### 3.3 GWAS (Genome-Wide Association Study)

게놈 전체에 걸쳐 SNP-표현형 통계 연관을 검정.

#### 원리

```
N명의 cases + N명의 controls
↓
각 SNP에서 case와 control의 allele 빈도 차이 검정
↓
~6-10 million SNP × 검정 = 게놈 전체 association
↓
Manhattan plot: x = 게놈 위치, y = -log10(p)
```

- 통계: logistic regression (case-control), linear regression (양적 형질) + 공변량 (성별, 나이, **principal component** for population stratification).
- **Genome-wide significance threshold**: p < 5×10⁻⁸ (Bonferroni, 약 1M independent tests).
- **Suggestive threshold**: p < 1×10⁻⁵.

##### GWAS Power 직관

표본 크기 N, allele frequency p, effect size β 에서 power ≈ Φ((Z_α/2 + |β|√(2p(1-p)N)) / √var). 실용 근사:

| N (case+control) | MAF | OR | Power (p < 5×10⁻⁸) |
|---|---|---|---|
| 5,000 | 0.20 | 1.5 | ~50% |
| 20,000 | 0.20 | 1.2 | ~90% |
| 100,000 | 0.05 | 1.1 | ~80% |
| 500,000 | 0.01 | 1.1 | ~95% |
| 500,000 | 0.001 | 2.0 | ~40% (rare variant — burden test 권장) |

따라서 *흔한 변이 작은 효과* 는 큰 N (UK Biobank, FinnGen 단위), *드문 변이* 는 WES + burden test (REGENIE, SAIGE-GENE+).

#### 시각화

- **Manhattan plot**: 각 chromosome 색깔 다르게, 점 = SNP. 봉우리 = 연관 hit.
- **QQ plot**: 관측 -log10(p) vs 기대치. 대각선에서 벗어나면 *inflation* (population stratification, kinship 미보정 등).
- **LocusZoom**: 한 locus 줌인, LD 색깔, 인접 유전자.

#### 함정

- **Linkage disequilibrium**: hit SNP는 *causal variant* 가 아니라 *그와 LD가 있는 변이*. fine-mapping이 다음 단계.
- **Population stratification**: 인종이 cases·controls에 불균등 분포면 *가짜 양성*. PC 보정 필수.
- **Winner's curse**: 처음 발견 시 효과 크기 과대 추정. replication 코호트에서 보통 작아진다.
- **Polygenicity**: 한 형질에 *수천 개* SNP가 작은 효과씩 기여. *Omnigenic model* (Boyle et al. 2017) — 모든 발현 유전자가 영향.

#### 대표 GWAS 발견 — 분자 메커니즘까지

| 형질 | 대표 hit | 메커니즘 |
|---|---|---|
| **T2D** | *TCF7L2* intron rs7903146 | 췌장 β cell의 Wnt 신호. risk allele → 인슐린 분비 ↓. 가장 강한 비-드문 T2D risk variant (OR ~1.4). |
| **신장 (height)** | *HMGA2* rs1042725, *GDF5* | 폴리제닉. GIANT consortium (n>700k) — ~12,000 SNP가 신장 분산의 ~40% 설명. |
| **LDL-c / 심혈관** | *PCSK9* LoF (R46L, Y142X 등) | PCSK9이 LDLR 분해 촉진 → LoF → LDLR ↑ → LDL ↓ → MI 위험 ↓ 88% (Cohen 2006 *NEJM*). evolocumab·alirocumab·inclisiran 표적. |
| **조현병** | MHC region (chr6p21), *C4A* | C4A copy/expression ↑ → synaptic pruning 과다 (Sekar 2016 *Nature*). |
| **알츠하이머** | *APOE* ε4 (Cys112Arg, Cys158Arg) | β-amyloid clearance ↓. ε4/ε4 동형접합 시 위험 ~12배. |
| **크론병 / IBD** | *NOD2* (R702W, G908R, 3020insC) | 세포내 박테리아 펩티도글리칸 인식 결손 → 점막 면역 이상. |
| **AMD (황반변성)** | *CFH* Y402H | 보체 H factor 기능 변화 → 망막 면역 조절. 최초 GWAS hit (2005). |
| **루푸스 (SLE)** | *STAT4*, *IRF5* | type I IFN signaling. |
| **유방암** | *FGFR2* intron rs2981582 | enhancer 변이가 *FGFR2* 발현 ↑. |

#### COJO·conditional analysis

GWAS hit locus 안에 *독립적인 신호가 여러 개* 있는지 확인. **GCTA-COJO** (Yang 2012) — summary stats만으로 다중 신호 분리. *APOC1-APOE* locus는 알츠하이머에서 *최소 3개* 독립 신호.

#### Fine-mapping

GWAS hit 영역에서 *진짜 causal* 변이를 좁히는 단계.

- **SUSIE** (Sum of Single Effects) — Bayesian, credible set 계산.
- **FINEMAP** — stochastic search.
- **CAVIAR** — Bayesian, multiple causals.
- 결과는 *credible set* — 95% 확률로 진짜 causal을 포함하는 변이 집합.

### 3.4 QTL — Quantitative Trait Locus

특정 *분자 형질* 과 연관된 게놈 위치.

| 약어 | 측정 형질 | 의미 |
|---|---|---|
| **eQTL** | gene expression (RNA-seq) | 변이 → 발현 차이 |
| **sQTL** | splicing | 변이 → splicing 비율 차이 |
| **pQTL** | protein level (mass spec) | 변이 → 단백질 양 차이 |
| **caQTL** | chromatin accessibility (ATAC) | 변이 → open chromatin |
| **mQTL** | DNA methylation | 변이 → methylation |
| **3D-QTL** | TAD/loop strength (Hi-C) | 변이 → 3D 구조 |

#### cis vs trans

- **cis-QTL**: 변이가 영향을 주는 영역(예: 유전자)에서 가까운 곳 (보통 ± 1 Mb). 거의 *direct regulatory* 효과.
- **trans-QTL**: 다른 chromosome 또는 멀리. *간접* — 보통 TF나 신호전달을 통해.

GTEx (49 tissue), eQTLGen (혈액 전사체 메타분석 32k), CommonMind (뇌) — 주요 자원.

##### GTEx v8 수치

- 838 donors, 17,382 RNA-seq sample, 49 tissue (skin·blood·brain 13 subregion 등).
- *cis-eQTL* (TSS ± 1 Mb) — protein-coding 유전자의 약 95%가 적어도 한 조직에서 cis-eQTL 보유.
- *sQTL* — 약 9-10k 유전자에서 splicing-affecting variant 발견.
- 조직 특이성: 약 50%의 eQTL은 한 조직에서만 *유의*; 나머지는 *광범위*.

##### 한국인 eQTL 자원

- **KOREA1K WGS + RNA-seq** (Han et al. 2020) — 한국인 혈액 cis-eQTL 카탈로그.
- **KoGES-derived expression**: 일부 서브샘플 RNA-seq.

### 3.5 Colocalization

GWAS hit과 eQTL이 *같은 causal variant* 에 의한 것인가?

- 가설:
  - H0: 둘 다 association 없음
  - H1: GWAS만
  - H2: eQTL만
  - H3: 둘 다 있지만 *다른* causal variant
  - H4: **둘 다 같은 causal variant** ← colocalization
- 도구: **coloc** (Wallace, R), **eCAVIAR**, **SMR/HEIDI**, **ColocBoost**.

H4 posterior > 0.8 이면 colocalized로 본다.

### 3.6 Mendelian Randomization (MR)

*인과 추론(causal inference)* 의 유전체 도구.

- 발상: 한 SNP는 평생 *무작위* 로 할당된다(부모로부터). 그러므로 instrumental variable로 쓸 수 있다.
- 그래프:

```
[SNP] ──→ [노출(예: LDL)] ──→ [결과(예: 심혈관 질환)]
   ↑ randomization               ↑ 우리가 알고 싶은 인과
```

- 핵심 가정:
  - Relevance: SNP가 노출과 강하게 연관 (강한 instrument).
  - Independence: SNP가 confounder와 독립.
  - Exclusion: SNP는 *오직* 노출을 통해서만 결과에 영향 (pleiotropy 없음).
- 도구: **2-sample MR**, **MR-Egger** (pleiotropy 보정), **MR-PRESSO**, **GSMR**, **CAUSE**.

MR이 *RCT* 의 데이터 기반 근사라고 부르는 이유. 단, *exclusion restriction* 위반 (수평 pleiotropy)이 진짜 문제.

##### MR 성공 사례 — drug target validation

- **PCSK9 LoF → LDL → MI 위험 ↓**: Cohen 2006, Kathiresan 2008 MR. *Evolocumab·alirocumab·inclisiran* 표적 정당화. 임상에서 동일 effect size 확인.
- **IL6R Asp358Ala → CRP·IL-6 신호 ↓ → CAD 위험 ↓**: tocilizumab (anti-IL6R) 표적 정당화.
- **LPA → Lp(a) → CAD**: pelacarsen (anti-LPA ASO) 임상.
- **HMGCR → LDL → CAD**: statin 표적의 *유전적 evidence*.

##### MR 실패 사례 — pleiotropy

- **HDL → CAD**: 관찰적으로는 강한 inverse, MR에서는 *null*. CETP inhibitor (torcetrapib, dalcetrapib) 임상 실패. *Voight 2012 Lancet*.
- **CRP**: MR에서 CAD에 인과 효과 *없음* — CRP는 marker일 뿐.

### 3.7 CRISPR Screen — Functional perturbation

게놈 전체 또는 특정 영역의 *기능* 을 *손상시키며* 확인.

#### Pooled screen 방식

```
세포 풀 + Cas9 + guide RNA library (~수만-수십만)
↓ 각 세포는 평균 1개 guide
선택 압력 (시간, 약물, 분화 등)
↓
NGS로 남은 세포의 guide 빈도 측정
↓
빠지거나 풍부해진 guide → 해당 유전자가 fitness/표현형에 중요
```

#### Modality

| 종류 | Cas9 변이체 | 효과 |
|---|---|---|
| **CRISPR-KO** | 활성 Cas9 | exon에서 indel → frameshift → LoF |
| **CRISPRi** | dCas9-KRAB | promoter 근처에 결합 → 발현 억제 (가역) |
| **CRISPRa** | dCas9-VP64 / SAM | promoter 근처에 결합 → 발현 활성화 |
| **Base editor** | dCas9-deaminase | C→T (CBE), A→G (ABE) |
| **Prime editor** | nCas9-RT | 임의 small edit |

#### Library

- **Genome-wide**: Brunello (인간, 76k guide, ~4 guide/gene), Gattinara (생쥐), GeCKO v2.
- **Regulatory element library**: cCRE library — 인핸서·프로모터 타깃.
- **Sub-pool**: pathway, druggable genome, kinome.

##### 주요 라이브러리의 설계 원칙

| 라이브러리 | 가이드 수 | 특징 |
|---|---|---|
| **GeCKO v2** (Sanjana 2014) | 인간 122,411 (6 guide/gene + 1000 control) | 1세대, 일부 off-target 높음 |
| **Brunello** (Doench 2016) | 인간 76,441 (4 guide/gene) | Rule Set 2 score 기반, 활성·specificity 균형 |
| **Brie** | 생쥐 78,637 | Brunello 자매 |
| **TKOv3** (Hart 2017) | 인간 70,948 | DepMap 표준 |
| **Dolcetto / Calabrese** | CRISPRi/a (~57k, dCas9-KRAB / -VPR) | 발현 조절용 |

##### MAGeCK 분석 흐름

```
fastq → guide count → median normalization → α-RRA test
       → gene-level β·FDR → essentiality / dropout 점수
```

DepMap (Broad, Sanger consortium): 1,100+ cancer cell line × ~18,000 유전자 essentiality score. *Pan-essential* (~1,500), *context-essential* (cancer 의존성, 신약 표적 후보).

##### 대표 CRISPR screen 발견

- **Wang/Sabatini 2015 Science**: KBM7·HCT116에서 1,800개 *fitness gene* 카탈로그.
- **Shalem 2014 Science**: melanoma vemurafenib 저항 → *NF1, NF2, MED12, CUL3, TADA1, TADA2B* hit.
- **Adamson 2016 Cell (Perturb-seq UPR)**: 91 perturbation × scRNA-seq, UPR 경로 fine-grain.
- **Dixit 2016 Cell**: BMDC에서 TF perturbation × LPS 반응, regulatory wiring 재구성.

#### Readout

- **Survival / proliferation**: drug 반응 등.
- **FACS-sort**: 마커 발현 high/low 비교.
- **scRNA-seq → Perturb-seq**: 각 세포에 *어떤 guide가 들어갔나* + *transcriptome* 동시.

### 3.8 Synthetic Lethality

두 유전자 *각각* 망가뜨리면 살지만 *둘 다* 망가뜨리면 죽는 관계.

- 임상 응용: 암세포가 한 유전자 변이가 있다면, *합성치사 파트너* 를 약물로 막으면 암만 죽는다.
- 가장 성공한 사례: **BRCA1/2 mutation** + **PARP inhibitor** (olaparib, talazoparib). HRD (Homologous Recombination Deficiency)가 있는 종양에서.
- CRISPR screen으로 새 합성치사 쌍 발굴 활발.

##### PARPi 작용의 분자 메커니즘

PARP1이 single-strand break (SSB) 인식 → PAR chain 합성 → repair factor 모집. PARPi (olaparib, niraparib, rucaparib, talazoparib): 
1. 촉매 차단으로 SSB 미수복 → replication fork 만남 → **double-strand break (DSB)**.
2. *Trapping*: PARP1이 DNA에 갇혀 *toxic intermediate*.

정상 cell: HRR(BRCA1·BRCA2·RAD51·PALB2)로 DSB 수복 → 생존. *BRCA-deficient* tumor: HRR 결손 → NHEJ로 강제 수복 → genome instability → 사멸.

확장: ATR inhibitor + ATM-deficient, WEE1 inhibitor + p53-deficient, USP1 inhibitor + BRCA-deficient.

##### 다른 합성치사 사례

| 변이 | 합성치사 표적 | 약물 / 단계 |
|---|---|---|
| **BRCA1/2 LoF** | PARP1 | olaparib (2014), talazoparib, niraparib, rucaparib |
| **MTAP deletion** (CDKN2A 인접 deletion 60% 동반) | PRMT5, MAT2A | MRTX1719 (PRMT5·MTA cooperative), AG-270 |
| **VHL LoF (ccRCC)** | GLS, HIF2α | belzutifan (PT2977, 2021 FDA) |
| **STAG2 LoF** | STAG1 | preclinical |
| **SMARCA4 LoF** | SMARCA2 | preclinical |
| **TP53 LoF** | WEE1, ATR | adavosertib, ceralasertib |
| **MLL-r** | DOT1L, Menin | revumenib (2024) |

### 3.9 Perturb-seq, CROP-seq

CRISPR screen + scRNA-seq.

- 한 세포의 transcriptome + 어떤 guide가 들어갔는지를 동시에 읽음.
- 한 번에 수십~수백 perturbation의 *유전자별 fingerprint* 측정.
- 응용: TF 기능 매핑, 신호전달 경로 재구성, 약물 mimicry.
- 도구: Mixscape (Seurat), scKINETICS, GEARS.

### 3.10 비코딩 변이(Non-coding variant) 해석

GWAS hit의 *90% 이상* 이 비코딩 영역에 있다. 어려운 이유:

1. *어느 유전자* 를 조절하는지 불명 (가장 가까운 ≠ 진짜 target).
2. *어느 조직·세포 상태* 에서 영향 주는지 모름.
3. *direction of effect* (활성↑ vs 억제↑) 가 motif disruption인지 creation인지 별도 추론 필요.

해결 접근:

- **eQTL/sQTL colocalization** — 변이가 어느 유전자 발현에 영향?
- **HiC / promoter capture** — 물리적으로 어느 promoter와 연결?
- **MPRA (Massively Parallel Reporter Assay)** — 수만 개 변이의 활성을 *직접 측정*.
- **CRISPRi screen** — *기능적* 으로 어느 promoter가 표적인지 확인.
- **AI (Enformer, Borzoi, AlphaGenome 등)** — 서열 → 발현 예측 → 변이 효과 in silico.

---

## 4. 세부 영역

### 4.1 조절 게놈학 (Regulatory Genomics)

- 핵심: cis-element 카탈로그, TF binding, chromatin state, enhancer-promoter mapping.
- 자원: **ENCODE SCREEN**, **FANTOM5/6** (CAGE 기반 promoter/enhancer), **Roadmap Epigenomics**.

### 4.2 통계 유전학 (Statistical Genetics)

- GWAS, fine-mapping, heritability estimation (LDSC, GREML).
- Polygenic Risk Score (다음 절).
- Mendelian Randomization.

### 4.3 Polygenic Risk Score (PRS)

수천 SNP의 효과 크기 합산으로 개인의 *유전적 위험* 추정.

```
PRS_i = Σ_j β_j × dosage_ij
```

- β_j: SNP j의 GWAS effect size.
- dosage_ij: 개체 i의 SNP j allele 수 (0, 1, 2).

#### 방법론 발전

| 방법 | 핵심 아이디어 |
|---|---|
| **Clumping + Thresholding (C+T)** | LD pruning + p-value cutoff. 단순. baseline. |
| **LDpred / LDpred2** | Bayesian, LD reference 사용해 β 보정. |
| **PRS-CS** | continuous shrinkage prior. 강건. |
| **PRS-CSx** | 다인종 통합. |
| **SBayesR** | summary stats 기반 Bayesian. |
| **MegaPRS** | mixed models. |
| **Deep learning PRS** | 비선형, 아직 표준 아님. |

#### 한계

- **인종 편향**: 대부분 GWAS가 유럽계. 동아시아·아프리카계에서 정확도 *반토막*.
- **임상 효용**: 위험 *층화* 는 가능하나, *개인 결정* 으로 옮기기엔 effect size가 작음.
- **윤리**: PGT-P (배아 PRS 선택) 논쟁.

##### PRS 임상 성적 예

| 형질 | PRS 도구 | 효과 (top 5% vs 평균) |
|---|---|---|
| **관상동맥질환 (CAD)** | Khera 2018 (6.6M SNP) | OR ~3-5 (가족력 단일 mutation에 비견) |
| **T2D** | Mahajan 2022 (multi-ancestry) | OR ~2.5, BMI·HbA1c 통합 시 ↑ |
| **유방암** | BCAC PRS 313 SNP + BRCA1/2 | lifetime risk 12% → ~30% (top decile) |
| **AF (심방세동)** | Choi 2020 | OR ~3 |
| **알츠하이머** | Stocker 2018 (APOE 포함) | OR ~5 |

##### 다인종 PRS — PRS-CSx

PRS-CSx (Ruan 2022) — Bayesian continuous shrinkage, *여러 인구 GWAS 동시 통합*. 한국인 임상 적용 시 BBJ + KoGES + UKB 통합 PRS가 *유럽-only* 보다 정확도 ~30-50% 향상.

### 4.4 비교 기능유전체학 (Comparative Functional Genomics)

- ENCODE comparative panel — 인간·생쥐·돼지·닭 등 정렬.
- *enhancer turnover* — 인핸서는 진화적으로 빠르게 변함.

### 4.5 임상 기능유전체학

- ClinGen — 유전자/변이의 임상적 의미 큐레이션.
- ACMG 5-tier 분류 (P/LP/VUS/LB/B).
- ClinVar — 30M+ 변이 분류 데이터베이스.

---

## 5. 주요 연구 방법

### 5.1 ChIP-seq

특정 단백질(TF 또는 modified histone)이 결합한 DNA를 IP → 시퀀싱.

```
crosslink (formaldehyde) → sonication → IP with antibody → DNA 회수 → seq
```

- 출력: peak (bp 영역). MACS2 / MACS3가 표준 caller.
- 강점: *결합 위치 직접 측정*.
- 약점: 많은 세포 필요 (10⁶+), 항체 의존, 노이즈.

### 5.2 ATAC-seq

Tn5 transposase가 open chromatin에 *우선 삽입*. 짧은 fragment = accessible region.

- 50,000 세포로 충분, 1일 protocol.
- 출력: DHS와 거의 동등한 정보.
- 변형: **omni-ATAC** (mitochondrial 감소), **scATAC-seq** (단일세포).

### 5.3 CUT&RUN, CUT&Tag

- **CUT&RUN** (Henikoff 2017): 항체 결합 후 *MNase* 가 근처 DNA 절단. 더 적은 background.
- **CUT&Tag** (2019): MNase 대신 *Tn5* — 한 단계로 fragmentation + adapter.
- 장점: 500-5000 세포로 가능, ChIP보다 신호:노이즈 좋음.
- 단점: 항체 일부에서는 ChIP보다 약함.

### 5.4 Hi-C와 3D genome

#### Hi-C 원리

```
crosslink → restriction enzyme cut → 끝 biotinylate → ligation (가까운 끝끼리)
→ shearing → biotin pulldown → paired-end seq
```

- 두 read의 위치 → contact map (게놈 × 게놈 행렬).
- 해상도: 1 kb-1 Mb (시퀀싱 깊이에 따라).

#### 추출되는 구조

| 단위 | 크기 | 의미 |
|---|---|---|
| **Chromosome territory** | 전체 chr | 핵 내 별도 영역 차지 |
| **Compartment (A/B)** | ~5 Mb | A = active euchromatin, B = inactive heterochromatin |
| **TAD** (Topologically Associating Domain) | ~0.2-1 Mb | CTCF/cohesin loop으로 정의되는 영역 |
| **Loop** | ~50-500 kb | enhancer-promoter 등 specific contact |

#### 변형

- **Capture Hi-C** — promoter 등 특정 영역 enrichment.
- **Micro-C** — MNase 사용, nucleosome 해상도.
- **HiChIP / PLAC-seq** — Hi-C + ChIP combined.

### 5.5 MPRA (Massively Parallel Reporter Assay)

수만 개 *짧은 DNA 서열* 의 enhancer 활성을 *동시에* 측정.

```
DNA pool (각 변이체) → barcode 부착 → reporter vector
→ 세포에 transfection → RNA-seq → barcode count
```

- RNA / DNA ratio = 활성도.
- 변이 효과를 직접 측정 가능.

##### MPRA 변형

| 방법 | 특징 |
|---|---|
| **lentiMPRA** (Inoue 2017) | lentivirus genome integration → endogenous-like context |
| **STARR-seq** (Arnold 2013) | self-transcribing — enhancer 자체가 reporter, barcode 불필요 |
| **CRE-seq** | promoter activity |
| **SuRE** (van Arensbergen 2017) | genomic shotgun → genome-wide promoter atlas |
| **saturation mutagenesis MPRA** | 한 enhancer의 *모든* single-nt variant → variant effect map |

대표 결과: Tewhey 2016 — 32,373 GWAS-hit + LD SNP의 MPRA → ~3% 변이가 *유의한 expression-modulating activity*. fine-mapping의 직접 검증 도구.

### 5.6 GWAS workflow

```
genotyping (array or imputed from WES/WGS)
↓
QC: call rate, HWE, MAF filter, sample QC
↓
PCA → population stratification 보정
↓
imputation (TOPMed, 1000G+, HRC)
↓
association test (PLINK, REGENIE, SAIGE, BOLT-LMM)
↓
manhattan, QQ, fine-mapping, colocalization
```

도구·코드는 [for-ai/data/genomics](../for-ai/data/genomics) 참조.

### 5.7 Perturb-seq workflow

```
세포 (예: K562, induced pluripotent) + Cas9
↓
guide library (10X-compatible vector with capture sequence)
↓
infection (MOI < 0.3, 1 guide / cell)
↓
selection (puromycin)
↓
10X scRNA-seq (CITE-seq style guide capture or direct)
↓
guide demultiplex → cell × gene matrix + perturbation label
↓
DEG per perturbation, network reconstruction
```

---

## 6. 현재 미해결 문제

### 6.1 기능의 정의

"functional" 의 의미가 *biochemical*, *genetic*, *evolutionary* 셋 중 무엇인지 합의 부족.

### 6.2 Enhancer → Target gene mapping

가까운 promoter ≠ 진짜 표적. 평균 enhancer는 *3-7 개* gene을 조절할 수 있고, 한 gene은 *수십 enhancer* 의 input을 받는다. 매핑이 *조직별* 로 달라 더 복잡.

### 6.3 비코딩 변이의 직접 효과 측정

MPRA가 답을 일부 주지만, *내인성(endogenous) context* 와 *MPRA의 episome* 은 다르다. CRISPR 기반 *내인성 perturbation* 이 필요하지만 throughput 낮음.

### 6.4 Polygenic Score의 임종성 활용

- *임상적 utility* 가 어디서 시작되는가?
- *equity* — 비유럽계에서의 부정확성을 어떻게 해결할까?
- *re-identification risk*.

### 6.5 Causal inference의 한계

MR은 강력하지만 *pleiotropy* 가 widespread. 새로운 *cis-MR* (cis instruments만 사용)·*colocalization-guided MR* 이 부상 중이지만 표준 미정착.

### 6.6 비유럽계 데이터 부족

GWAS Catalog의 80% 이상이 European ancestry. 보편적 의학 적용에 큰 장벽.

### 6.7 AI 모델 — Enformer / Borzoi의 한계

- 모델이 *발현* 은 잘 예측해도 *변이 효과* 는 약하다 (recent benchmarks).
- *unseen cell type / state* 일반화 어려움.
- *비코딩 변이 효과* 예측은 여전히 *empirical* (MPRA) vs *모델 예측* 의 격차가 큼.

---

## 7. 미래 방향

### 7.1 단일세포 functional genomics

scATAC + scRNA + Perturb-seq + spatial → 세포 상태 × perturbation × 위치의 4D 데이터.

### 7.2 Variant-to-Function (V2F) integration

- GWAS → fine-mapping → eQTL coloc → enhancer-promoter mapping → CRISPRi 검증 → 기능적 메커니즘.
- AMP-CMD (AMP Common Metabolic Diseases), Open Targets Genetics, GTEx V8+.

### 7.3 AI Foundation Model

- **Enformer** (2021) — 196 kb context, multi-task 발현 예측.
- **Borzoi** (2024) — Enformer 확장, RNA-seq coverage 예측.
- **AlphaGenome** (DeepMind, 2024-2025) — 1 Mb context, 다중 modality.
- **scGPT, Geneformer** — single-cell foundation models.
- 한계와 평가는 [for-ai/data/genomics](../for-ai/data/genomics).

### 7.4 Massively multiplexed perturbation

- *Variant CRISPR* (saturation mutagenesis of regulatory elements).
- **Tap-seq, ECCITE-seq** — multi-modal perturbation readout.
- ~수십만 perturbation × 100만 cells 규모 곧 도달.

### 7.5 Clinical PRS deployment

UK NHS, Geisinger, Mayo Clinic 등에서 임상 PRS 시범. *심혈관·유방암* 부터.

### 7.6 Multi-omics 통합

DNA + RNA + protein + epigenome + spatial → 시스템 단위 통합. 자세히는 [systems-biology](systems-biology).

### 7.7 Open Targets, Genebass, Pan-UKB

거대 코호트 데이터를 *지속적으로* 통합·공개하는 portal들 — 신약 표적 발굴의 새 표준.

---

## 8. 참고

### 교과서

- **Carey, *RNA Polymerase II Transcription Mechanism*** — 전사 메커니즘.
- **Strachan & Read, *Human Molecular Genetics*** — GWAS·PRS 챕터 충실.
- **Lynch, *The Origins of Genome Architecture*** — 기능·진화 통합.
- **Hartl & Clark, *Principles of Population Genetics*** — GWAS 통계 기반.

### 핵심 논문·자료

- ENCODE Project Consortium. *Nature* (2012, 2020).
- Visscher et al. *AJHG* (2017). "10 Years of GWAS Discovery".
- Boyle et al. *Cell* (2017). "An Expanded View of Complex Traits: From Polygenic to Omnigenic".
- The GTEx Consortium. *Science* (2020).
- Avsec et al. (Enformer). *Nature Methods* (2021).
- Wang et al. (Perturb-seq). *Nature Methods* (2014); Dixit et al. *Cell* (2016).
- Khera et al. *Nature Genetics* (2018). "Genome-wide polygenic scores for common diseases identify individuals at risk levels equivalent to monogenic mutations".

### 데이터·도구

- **ENCODE SCREEN** — cCRE 카탈로그
- **GTEx** — tissue eQTL
- **eQTLGen** — 32k blood eQTL
- **FANTOM5/6** — CAGE-based promoter/enhancer
- **GWAS Catalog (EBI-NHGRI)** — 모든 발표 GWAS hits
- **PGS Catalog** — published PRS
- **Open Targets Genetics** — V2F portal
- **JASPAR / HOCOMOCO** — TF motif DB
- **MAGeCK, drugZ, BAGEL** — CRISPR screen 분석

### 사이트 내 관련 페이지

- [유전체학 (Genomics)](genomics) — 게놈 구조·변이 기초
- [전사체학 (Transcriptomics)](transcriptomics) — 발현 측정
- [후성유전체학 (Epigenomics)](epigenomics) — chromatin·메틸화
- [단일세포체학 (Single-cell Omics)](single-cell-omics) — Perturb-seq, scATAC
- [시스템생물학 (Systems Biology)](systems-biology) — 통합·네트워크
- [for-ai/data/genomics](../for-ai/data/genomics) — DNA LM, Enformer 등
- [for-ai/tasks/variant-calling](../for-ai/tasks/variant-calling)

---

*최종 갱신: 2026-06-01*
