---
title: 후성유전체학 (Epigenomics)
parent: 생물학 분야별 (Bio Fields)
nav_order: 10
---

# 후성유전체학 (Epigenomics)
{: .no_toc }

DNA 서열 그 자체가 아니라 — DNA 메틸화, 히스톤 변형, 3D 게놈 구조 등 *서열 위에 얹힌 정보층* 을 다루는 학문.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. 분야 개요

**후성유전학(Epigenetics)** 의 어원은 그리스어 *epi-* (위에, 너머) + *genetics*. 글자 그대로 "*유전(서열) 위* 의 무엇인가" 라는 의미다.

### 한 줄 정의

> 후성유전 = "DNA 서열을 *바꾸지 않으면서* 유전자 발현·세포 상태를 변경하고, 일부는 *세포 분열·세대 간* 전달까지 가능한 정보."

**후성유전체(Epigenome)** = 게놈 위에 얹힌 모든 *수정·표지·구조* 의 총합. DNA 메틸화 패턴, 히스톤 변형 패턴, 크로마틴 접근성, 3D 접힘 — 이 모두가 한 epigenome을 이룬다.

### 좁은 정의 vs 넓은 정의

| 정의 | 강조 |
|---|---|
| **좁은 (Holliday 1987)** | *유사분열·감수분열을 거쳐 유지되는* 변화. 즉 *전달성* 이 핵심. |
| **넓은 (현재 통용)** | DNA 서열 바꾸지 않는 *모든* gene expression 조절 (단기 자극 반응 포함). |
| **Waddington (1942) — epigenetic landscape** | 발달 분화 과정의 *상태 변화* 자체. 개념적 비유. |

오늘날 *논문에서의* 후성유전은 넓은 의미가 더 흔하고, *교과서* 는 두 정의를 모두 다룬다. 단, *transgenerational epigenetic inheritance* 처럼 좁은 정의가 필요한 맥락도 있다.

### 왜 후성유전이 중요한가

- *같은 게놈* 에서 *200+ 다른 세포 유형* 이 나오는 분화의 핵심 메커니즘.
- 발달, 환경 적응, 노화, 암화의 분자 기반.
- *가역적* — DNA 변이와 달리 약물로 되돌릴 수 있다 (현 임상 표적).
- 임프린팅·X 비활성화 같은 *부모유래 차별 발현* 의 원리.

### 유전체학·기능유전체학과의 관계

- **유전체학** = "DNA 서열" — *변하지 않음* (변이 외).
- **기능유전체학** = "DNA 위에서 무엇이 일어나는가" — TF binding, 발현.
- **후성유전체학** = 기능유전체학의 *분자 메커니즘 층* — chromatin이 어떻게 정보를 *유지*·*전달* 하는가.

세 분야는 사실상 중첩이 크다. *Chromatin*, *enhancer*, *gene regulation* 은 양쪽에서 다룬다. 관습적으로:

- ChIP-seq, ATAC-seq의 *데이터 자체* 측면 → functional genomics
- DNA 메틸화·히스톤 변형의 *생화학 메커니즘*·*유지·전달* 측면 → epigenomics

---

## 2. 역사와 이정표 (Milestones)

| 연도 | 사건 | 의의 |
|---|---|---|
| 1942 | **Waddington** — *epigenetic landscape* | 개념적 비유 |
| 1948 | Hotchkiss — DNA에 5-methylcytosine 발견 | |
| 1961 | Mary Lyon — **X 비활성화 가설** | 무작위 침묵의 첫 모델 |
| 1964 | Allfrey — 히스톤 *아세틸화* | 화학적 수정의 시작 |
| 1975 | Holliday, Riggs — DNA 메틸화가 유전 정보를 가질 수 있음 | |
| 1983 | Feinberg & Vogelstein — **암에서 DNA hypomethylation** | 후성유전과 암 |
| 1985 | Bird — **CpG island** 개념 정립 | |
| 1991 | Brockdorff, Brown — **XIST** lncRNA 발견 | |
| 1996 | Brownell, Allis — **HAT (histone acetyltransferase)** 분리 | enzymatic writer |
| 1996 | Taunton, Schreiber — **HDAC1** 분리 | eraser |
| 1998 | Bird — DNA methylation = 'silencing' role | |
| **2000** | Strahl, Allis — **"histone code" 가설** | combinatorial regulation |
| 2001 | Bestor — DNMT family 정리 | |
| 2001 | Jenuwein, Allis — H3K9me + HP1 | heterochromatin 메커니즘 |
| 2003 | Cao, Zhang — **PRC2의 EZH2가 H3K27me3 메틸전이효소** | |
| 2005 | Margueron, Reinberg — Polycomb 작동 모델 | |
| 2007 | Mikkelsen — chromatin state map (ChIP-seq 본격) | |
| 2009 | Ito, Tahiliani — **TET** 효소 → 5hmC 발견 | demethylation 경로 |
| 2009 | Lieberman-Aiden — **Hi-C** 발표 | 3D 게놈 |
| 2010 | ENCODE histone mark 카탈로그 확장 | |
| 2010-2015 | **Roadmap Epigenomics** | 다양 조직·세포의 reference epigenome |
| 2011 | **chromHMM** (Ernst, Kellis) | chromatin state 자동 분류 |
| 2012 | **Horvath clock** (DNA methylation age, 발표는 2013) | epigenetic clock |
| 2014 | **TAD** 개념 정립 (Dixon, Dekker) | |
| 2015 | **IHEC** (International Human Epigenome Consortium) | |
| 2017 | **Loop extrusion** 모델 (Sanborn, Mirny, Fudenberg) | TAD 형성 메커니즘 |
| 2018 | **liquid-liquid phase separation** in chromatin (Strom et al., HP1) | 새 패러다임 |
| 2019 | **CUT&RUN, CUT&Tag** 보편화 | |
| 2020 | **scATAC-seq, scBS-seq** 표준 | single-cell epigenomics |
| 2021 | **4D Nucleome** Phase 2 — 시간 + 3D | |
| 2022 | **EZH2 inhibitor tazemetostat** FDA 승인 (epithelioid sarcoma, FL) | 후성유전 약물 표준 |
| 2023 | **scNanoseq direct methylation** — 단일세포 long-read 메틸화 | |
| 2024 | Single-cell 4D Nucleome | |

{: .important }
> **"Histone code" 가설 (Strahl & Allis 2000)** 은 *조합으로* 의미가 만들어진다는 발상이었다. H3K4me3 단독, H3K27me3 단독, 그리고 둘 모두(bivalent) — 각각 다른 의미. 20여 년 뒤 이 가설은 단순히 "코드" 라기보다는 *grammatical, context-dependent regulation* 으로 정교화되었지만 핵심 직관은 유지된다.

### Waddington의 epigenetic landscape

볼이 산 정상에서 굴러내려오는 그림 — 발달 분화를 비유. 볼이 어느 골짜기로 가느냐는 분화 운명. 한 번 골짜기에 들어가면 *되돌아가기 어렵다(canalization)*. 야마나카(2006, iPSC)가 이 비유를 *역방향* 으로 깨뜨렸다.

### Yamanaka factors (2006)

Takahashi & Yamanaka — *Oct4, Sox2, Klf4, c-Myc* 네 개 TF로 분화 세포를 다시 줄기세포로 (iPSC). 2012년 Nobel. 이 사건은 *epigenome이 가역적* 임을 결정적으로 보여줬다.

---

## 3. 핵심 개념

### 3.1 DNA 메틸화 (DNA Methylation)

#### 5mC (5-methylcytosine)

- DNA에서 cytosine의 5번 위치에 methyl group 부착.
- 인간에서는 *주로 CpG context* (95% 이상의 5mC가 CpG에). 식물·줄기세포는 non-CpG (CHG, CHH)도 있음.
- **인간 게놈의 CpG 분포**: 평균 빈도가 *기대치의 1/5* — CG → TG 변이(메틸화된 5mC의 deamination)가 진화상 누적된 결과.
- 인간 게놈 약 28M CpG 중 ~70-80%가 *메틸화* 상태 (대부분 transposable element 침묵).

#### CpG island (CGI), shore, shelf

| 영역 | 정의 | 메틸화 상태 |
|---|---|---|
| **CpG island** | ≥ 200 bp, GC ≥ 50%, observed/expected CpG > 0.6 | 대부분 *비메틸화* (보통 promoter) |
| **CpG shore** | CGI 양옆 ~2 kb | 조직 특이적 메틸화 변동 큼 |
| **CpG shelf** | shore의 양옆 ~2 kb | |
| **Open sea** | 그 외 | 보통 *메틸화* 됨 |

인간 게놈에 약 28,000 CGI. 70% 이상이 *promoter* 또는 *근접 promoter*. CGI promoter가 메틸화되면 → 거의 항상 *침묵*.

#### 5hmC (5-hydroxymethylcytosine)

- 5mC를 TET 효소가 산화한 결과.
- 단순 *demethylation 중간체* 라기보다 *독자적 의미를 가질 수 있음* (특히 뇌에서 안정적이고 풍부).
- 측정: TAB-seq, oxBS-seq, ACE-seq.

#### Writers, Erasers, Readers

| 분류 | 효소·단백질 | 역할 |
|---|---|---|
| **Writer (de novo)** | **DNMT3A, DNMT3B** + DNMT3L cofactor | 새 메틸 표지 |
| **Writer (maintenance)** | **DNMT1** + UHRF1 | 복제 후 hemi-methyl → 양가닥 메틸 |
| **Eraser (active)** | **TET1, TET2, TET3** | 5mC → 5hmC → 5fC → 5caC → 무메틸 |
| **Eraser (passive)** | (복제 시 DNMT1 부재로 희석) | |
| **Reader** | MeCP2, MBD1-4 | 메틸 CpG에 결합 → repressor 모음 |

#### 메틸화의 역할

- **promoter CGI 메틸화 → 침묵**: 가장 잘 알려진 효과.
- **gene body 메틸화 → 종종 발현 활성화**와 연관 (인과는 복잡).
- **enhancer 메틸화**: 활성 enhancer는 보통 *비메틸화*.
- **transposable element 메틸화 → 침묵**: genome 보호의 핵심.

#### 임프린팅 (Imprinting)

- 약 100여 개 인간 유전자가 *부모 유래 특이적* 발현.
- 한 부모에서만 발현 (다른 쪽은 메틸화로 침묵).
- *Imprinting Control Region (ICR)* 의 메틸화가 결정.
- 대표 사례:
  - **Prader-Willi syndrome** vs **Angelman syndrome** — 둘 다 15q11-q13 imprinted region. PWS는 *부계* 손실, AS는 *모계* 손실. *같은 deletion인데 부모 유래에 따라 다른 증후군*.
  - **IGF2 / H19** locus — IGF2 (부계 발현, 성장 promoter), H19 (모계 발현, lncRNA).
- 임프린팅 해제(Loss of Imprinting, LoI)는 **Beckwith-Wiedemann syndrome**, *암* 의 원인.

#### Epigenetic Clock (메틸화 시계)

특정 CpG 부위의 메틸화 수준이 *연대기적 나이* 와 강하게 상관 → 모델로 *생물학적 나이* 추정.

| Clock | 발표 | 부위 수 | 특징 |
|---|---|---|---|
| **Horvath clock** | 2013 | 353 CpG | 다조직, 가장 유명. r > 0.96 with chronological age |
| **Hannum clock** | 2013 | 71 CpG | 혈액 특이 |
| **PhenoAge** | Levine 2018 | 513 CpG | 임상 biomarker (mortality predictor) |
| **GrimAge** | Lu 2019 | 1030 CpG | 사망률 가장 강력한 예측 |
| **DunedinPACE** | 2022 | longitudinal | 노화 *속도* |

응용: aging research, 노화 개입 시험 (CALERIE study에서 칼로리 제한 → GrimAge 감속).

#### 측정 기술

- **WGBS** (Whole Genome Bisulfite Sequencing) — bisulfite 처리: unmethylated C → U → T로 시퀀싱. 모든 CpG 단일염기 해상도.
- **RRBS** (Reduced Representation BS) — restriction enzyme (MspI) 으로 CpG-rich 영역 enrichment. WGBS의 ~1/10 비용.
- **EM-seq** — bisulfite 대안. 효소 기반, fragment 손실 적음.
- **Methylation arrays** — Illumina EPIC (~865k CpG), MSA (millennium array).
- **Nanopore (ONT)** — direct detection of 5mC, 5hmC, 6mA *동시* (전류 변화).
- **ATAC-Me, ATAC-seq + methyl** — 통합.

### 3.2 히스톤 변형 (Histone Modification)

#### 히스톤 기본

- nucleosome = H2A·H2B·H3·H4 각 2개 (octamer) + 147 bp DNA.
- linker: H1.
- N-terminal tail (특히 H3, H4)에 *수많은 잔기* (K, R, S, T)가 변형 부위.

#### 주요 변형 종류

| 종류 | 부위·기능 (대표) |
|---|---|
| **Methylation (me1/2/3)** | Lys, Arg. 부위마다 의미 다름. |
| **Acetylation (ac)** | Lys. *거의 항상 활성* (음전하 도입 → DNA 친화도 ↓). |
| **Phosphorylation (ph)** | Ser, Thr. DNA damage (γH2AX), 세포주기 (H3S10ph 분열). |
| **Ubiquitination (ub)** | Lys. H2AK119ub (PRC1), H2BK120ub (활성). |
| **SUMOylation, ADP-ribosylation, crotonylation, lactylation 등** | 발견 증가 중. |

#### 주요 히스톤 마크 — 위치별 의미

| 마크 | 위치 | 의미 |
|---|---|---|
| **H3K4me3** | active promoter | 전사 시작 마커 |
| **H3K4me1** | enhancer (poised) | enhancer 마커 |
| **H3K4me1 + H3K27ac** | active enhancer | |
| **H3K27ac** | active promoter / enhancer | acetylation 일반적으로 활성 |
| **H3K36me3** | gene body (active) | elongation 마커, alternative splicing 영향 |
| **H3K9me3** | constitutive heterochromatin | HP1 결합, transposon 침묵 |
| **H3K27me3** | facultative heterochromatin | Polycomb 침묵, developmental gene |
| **H3K9me2** | large heterochromatin block (LAD) | |
| **H4K20me3** | heterochromatin | |
| **H3.3 (variant)** | 활성 영역, telomere | |

#### Bivalent chromatin

H3K4me3 + H3K27me3 *동시* 보유. 두 마크는 보통 상반된 기능이지만 *함께* 있을 수 있다.

- 줄기세포의 *발달 조절 유전자* 에서 흔히 발견 (Bernstein et al. 2006).
- "poised" 상태 — 어느 방향으로든 빠르게 해결될 준비.
- 분화 시 한 쪽이 *해소(resolution)* 됨.

#### Writers, Readers, Erasers

| 마크 | Writer | Reader | Eraser |
|---|---|---|---|
| **H3K4me3** | MLL/COMPASS (KMT2A-D) | TAF3, BPTF (PHD) | KDM5A-D (JARID1) |
| **H3K27me3** | EZH2/EZH1 (PRC2) | EED (within PRC2), CBX (PRC1) | KDM6A (UTX), KDM6B (JMJD3) |
| **H3K9me3** | SUV39H1/2, SETDB1 | HP1α/β/γ (CBX5/1/3) | KDM4 (JMJD2) |
| **H3K36me3** | SETD2 | LEDGF (PWWP) | KDM4 |
| **H3K27ac** | p300/CBP | BRD2/3/4 (BET, bromodomain) | HDAC1/2/3, SIRT1-7 |
| **H3K4me1** | MLL3/4 (KMT2C/D) | | LSD1 (KDM1A) |

#### Bromodomain (BRD) — Reader of acetylation

acetyl-Lys 인식. **BET (BRD2/3/4)** 가 가장 잘 연구. **JQ1, OTX015** 같은 BET inhibitor는 super-enhancer 의존 종양에 효과.

#### Chromodomain — Reader of methylation

HP1의 chromodomain이 H3K9me3 인식. Polycomb CBX1-8이 다양한 me3 인식.

### 3.3 ChromHMM과 chromatin states

조합 패턴을 자동 분류 (Ernst & Kellis, 2012).

```
입력: 여러 histone mark의 ChIP-seq + 가능 시 DNA methylation, ATAC
↓ Hidden Markov Model
출력: 15-25개 chromatin state 라벨
```

표준 15-state (Roadmap):

| State | 마크 조합 | 라벨 |
|---|---|---|
| 1 | H3K4me3+H3K36me3 | Active TSS |
| 2 | H3K4me3 | Flanking TSS |
| 3 | H3K36me3 | Transcribed |
| 4 | H3K4me1+H3K27ac | Active enhancer |
| 5 | H3K4me1 | Genic enhancer |
| 6 | H3K27me3 | Polycomb |
| 7 | H3K9me3 | Heterochromatin |
| ... | | |

ChromHMM은 *수많은 ENCODE/Roadmap 데이터* 를 *해석 가능한 라벨* 로 환원하는 표준이 되었다.

### 3.4 크로마틴 리모델링 복합체 (Chromatin Remodeling Complex)

ATP-dependent 복합체. nucleosome을 *움직이거나, 제거하거나, 교환* 한다.

| 패밀리 | 대표 복합체 | 기능 | 임상 |
|---|---|---|---|
| **SWI/SNF (BAF)** | BAF, PBAF, ncBAF | nucleosome eviction, *enhancer 접근* | ARID1A·SMARCB1·BRG1 mutation 흔함 — *암* (rhabdoid, ovarian clear cell, synovial sarcoma) |
| **ISWI** | NURF, CHRAC, ACF | spacing | 발달 |
| **CHD** | NuRD, CHD1 | sliding + HDAC | NuRD가 HDAC와 결합 — 침묵 |
| **INO80** | INO80, SWR1 | histone variant 교환 (H2A.Z) | DNA repair, replication |

SWI/SNF 복합체는 인간 암 약 20%에서 *어느 서브유닛이든* 변이. drug target으로 부상.

### 3.5 Polycomb 와 Trithorax

#### Polycomb (PRC1, PRC2)

발생 유전자 *침묵* 의 핵심.

- **PRC2**: EZH2 (또는 EZH1)이 *H3K27me3* 메틸전이. SUZ12, EED, RBBP4/7 보조.
- **PRC1**: H3K27me3을 *읽어* (CBX) 자신을 모집, H2AK119ub 기록 (RING1A/B).
- 결과: chromatin compaction, *발달 시 침묵 유지*.
- 대표 표적: HOX cluster (먼저 발견된 폴리콤 표적).

#### Trithorax

폴리콤의 *대항 시스템*. *활성* 유지.

- **MLL/COMPASS** complex — *H3K4me3* 메틸전이.
- 발달 동안 폴리콤과 길항.

#### Cancer relevance

- **EZH2 gain-of-function** mutation — DLBCL, FL.
- **EZH2 loss-of-function** — myeloid neoplasm.
- **MLL fusion** (KMT2A) — leukemia (infant ALL, t(4;11)).
- **Tazemetostat (EZH2 inhibitor)** — 2020 FDA 승인 (epithelioid sarcoma, FL).
- **Menin inhibitor (revumenib)** — MLL-r leukemia (2024 FDA).

### 3.6 3D Genome (3D 게놈)

#### 핵 내 영역 — 계층 구조

```
Chromosome territories (chr 전체)
 └── A/B compartment (~5 Mb, active vs inactive)
      └── TAD (~0.2-1 Mb, CTCF/cohesin 경계)
           └── Sub-TAD, contact domain
                └── Loop (enhancer-promoter, ~50-500 kb)
                     └── Nucleosome / phase-separated cluster
```

#### A/B compartment

Hi-C principal component로 식별. 같은 compartment끼리 *3D 공간에서* 모임.

- **A compartment**: gene-rich, active, euchromatin, early replication.
- **B compartment**: gene-poor, repressive, heterochromatin, late replication, lamin-associated.

발달·암화에서 A↔B 전환이 흔히 관찰됨.

#### TAD (Topologically Associating Domain)

게놈을 따라 *내부 contact가 외부보다 강한* 영역. 평균 0.2-1 Mb.

- 경계에 **CTCF + cohesin** 풍부.
- TAD 내부에서 enhancer-promoter 작용이 *우세*.
- TAD 경계가 깨지면 (예: structural variant) → *enhancer hijacking* 으로 인접 oncogene 활성 (예: TAL1 in T-ALL, MYC in 다양한 종양).

#### Loop extrusion 모델 (Sanborn, Fudenberg, Mirny 2017)

```
cohesin이 DNA에 올라타 → 양방향 extrusion 시작
                       → CTCF (convergent 방향) 에서 멈춤
                       → loop 형성 + TAD 정의
```

- 분자 모터 (cohesin ATPase) 가 *능동적으로* DNA를 끌어들임.
- *Single-molecule* 실험 (Davidson, Bhatt) 으로 직접 관찰됨 (2019).

#### Liquid-liquid phase separation (LLPS, biomolecular condensate)

- 일부 chromatin 영역은 *분리된 상(liquid droplet)* 으로 행동.
- HP1 (Strom et al. 2017), MED1 (super-enhancer), Pol II CTD cluster.
- transcription factory, paraspeckle, nucleolus 모두 condensate.
- *새로운 패러다임* — chromatin organization을 화학적 *상* 으로 이해.

#### 측정 방법

| 방법 | 출력 | 강점 |
|---|---|---|
| **Hi-C** | all-to-all contact | 무편향, 전체 게놈 |
| **Capture Hi-C** | 특정 영역 enrichment | promoter 등 표적 |
| **Micro-C** | nucleosome 해상도 | MNase 사용 |
| **HiChIP / PLAC-seq** | 특정 단백질 매개 contact | YY1, H3K27ac 등 |
| **ChIA-PET** | RNA Pol II / CTCF 매개 long-range | |
| **GAM (Genome Architecture Mapping)** | crosslink-free | |
| **SPRITE** | multi-way contact | |
| **OligoFISH, Hi-M** | single-cell imaging | |

### 3.7 비코딩 RNA의 후성유전 역할

#### X 비활성화 (X-inactivation, XCI)

암컷 포유류는 X 두 개 → 한 쪽을 *침묵* 으로 만들어 dosage 균형.

- **XIST** lncRNA가 한쪽 X 전체를 *코팅* → PRC2·H3K27me3·DNA 메틸화 도입 → Barr body.
- **TSIX** 는 XIST antisense, 활성 X에서 XIST 억제.
- 무작위 선택 (random XCI) — 모든 세포에서 동일 X는 아님. 일부 escape gene.

#### HOTAIR

- 12 kb lncRNA, HOXC locus에서 전사 → *HOXD locus에 trans-acting*.
- 5'은 PRC2 결합, 3'은 LSD1 결합 → 두 침묵 기계를 scaffold로 모음.
- 유방암 metastasis에서 prognostic biomarker.

#### NEAT1, MALAT1

- 핵 내 *paraspeckle* 의 scaffold (NEAT1).
- splicing factor speckle 조절 (MALAT1).
- 다양한 암에서 발현 변동.

### 3.8 환경과 후성유전

- **영양**: B vitamin (folate, B12) → SAM (S-adenosyl methionine) → 메틸화 자원. 임신 중 folate 결핍 → 후성유전 변화.
- **스트레스**: 어머니 스트레스 → 자손 후성유전 (홀로코스트, 1944 네덜란드 기근 코호트).
- **흡연**: AHRR locus의 메틸화 변화 — 인간 epigenome에서 가장 강한 환경 시그니처.
- **연령**: Horvath/GrimAge clock.
- **운동·식이**: 가역적 변화 가능.

### 3.9 전세대 유전 (Transgenerational Epigenetic Inheritance)

부모의 환경 노출이 *손자 세대* 까지 전달?

- **식물·꼬마선충 (C. elegans)**: 명확한 사례 다수. piRNA, small RNA matters.
- **포유류**: 논쟁.
  - 마우스 *agouti* (Aᵛʸ allele) — 어머니 식단(메틸 donor)이 자손 표현형 변화.
  - 사람 — Dutch Hunger Winter (1944-45) — 임신 초기 기근 → 자손·손주 대사 영향. 메커니즘은 *불완전한* 메틸화 reset 가설.
- *germline reset* — 수정 후·원시생식세포(PGC)에서 메틸화 대부분 지워짐. *imprinted loci, transposon*만 일부 escape. 그래서 진정한 transgenerational은 어려움.

논쟁 진행 중. 일부 발견은 *transgenerational* 보다 *transient parental effect* 로 재해석되기도.

### 3.10 암 후성유전 (Cancer Epigenomics)

#### Global hypomethylation + focal hypermethylation

암의 *고전적 epigenetic feature*.

- *전역적* 5mC 감소 → genome instability, transposon 활성.
- *국소* CpG island hypermethylation → tumor suppressor 침묵 (예: *CDKN2A*, *MLH1*, *BRCA1*).

#### CIMP (CpG Island Methylator Phenotype)

특정 암에서 *과도한* CGI hypermethylation 표현형.

- **CIMP-high 결장암** — 우측 결장, BRAF V600E, MSI 흔히 동반. CRC 분자아형의 하나.
- 신경교종 (glioma) CIMP — IDH1 R132H mutation과 강하게 연관.

#### IDH mutation → 메틸화 변화

- IDH1/2 mutation → α-KG 대신 *2-hydroxyglutarate (2HG)* 생성.
- 2HG가 *α-KG 의존 효소 (TET, KDM)* 를 억제 → hypermethylation.
- AML·glioma·chondrosarcoma 등.
- **ivosidenib, enasidenib** (IDH1/2 inhibitor) FDA 승인.

#### EZH2 gain-of-function

- DLBCL의 ~20% 에서 EZH2 Y641 mutation → catalytic 향상 → H3K27me3 과다.
- **Tazemetostat** FDA 승인.

#### SWI/SNF 변이

- ARID1A, SMARCB1 mutation → enhancer dysregulation.
- *Synthetic lethality* 전략 활발 (EZH2 inhibitor가 SMARCB1-null tumor에 효과).

### 3.11 면역 후성유전 — Trained Immunity

선천 면역 세포 (단핵구, NK) 가 자극 후 *epigenetic memory* 를 가짐.

- BCG 백신 → H3K4me3·H3K27ac 변화 → 두 번째 자극 시 *더 강한* cytokine 반응.
- Beta-glucan, 콜레스테롤도 trained immunity 유도.
- 임상 의미: 비특이적 백신 효과, 자가면역 진행.

---

## 4. 세부 영역

### 4.1 발달 후성유전체학 (Developmental Epigenomics)

- 수정 후 zygote 단계: 부계 대규모 *active demethylation*, 모계는 *passive demethylation*.
- 착상 후 *de novo methylation*.
- 분화 동안 chromatin state landscape 변화.
- iPSC reprogramming 시 *반대 방향* 변화.

### 4.2 단일세포 후성유전체학

- **scATAC-seq** — 단일세포 chromatin accessibility.
- **scBS-seq, snmC-seq** — 단일세포 메틸화.
- **scNanome** — long-read 단일세포 메틸화 (2023).
- **single-cell Hi-C** — 3D 구조의 세포간 변동.
- **CITE-ATAC, 10X Multiome** — multi-modal.

### 4.3 임상 후성유전체학

- **DNA methylation biomarker** — tissue origin, tumor type 분류 (예: brain tumor classifier, Capper et al. 2018, 91 brain tumor subtypes).
- **Cell-free methylation (cfDNA methylation)** — *liquid biopsy*. Grail Galleri test (multi-cancer early detection).
- **약물 epigenetic biomarker** — IDH mutation → ivosidenib.

### 4.4 후성유전 약물 (Epigenetic Drugs)

| 클래스 | 약물 | 표적 / 적응증 |
|---|---|---|
| **DNMT inhibitor** | Azacitidine, Decitabine | MDS, AML |
| **HDAC inhibitor** | Vorinostat (SAHA), Romidepsin, Panobinostat, Entinostat | CTCL, MM |
| **EZH2 inhibitor** | Tazemetostat | Epithelioid sarcoma, FL |
| **IDH1/2 inhibitor** | Ivosidenib, Enasidenib | AML (IDH-mutant), glioma |
| **BET inhibitor** | (clinical) various | NUT carcinoma, MM, leukemia |
| **LSD1 (KDM1A) inhibitor** | (clinical) | AML, SCLC |
| **DOT1L inhibitor** | (clinical) | MLL-r leukemia |
| **Menin inhibitor** | Revumenib | MLL-r leukemia (2024) |

### 4.5 Aging 후성유전체학

Horvath/Hannum/GrimAge clock; *epigenetic age acceleration* 이 sm오킹·BMI·만성질환과 연관. 노화 개입 임상 시험에서 outcome으로 사용.

### 4.6 환경 후성유전체학 (Environmental Epigenetics)

- 공해, 스트레스, 식이.
- *EWAS* (Epigenome-Wide Association Study) — GWAS의 메틸화 버전.

---

## 5. 주요 연구 방법

### 5.1 측정 기술 비교

| 측정 대상 | 주요 방법 |
|---|---|
| DNA 메틸화 | WGBS, RRBS, EM-seq, EPIC array, Nanopore |
| 5hmC | TAB-seq, oxBS-seq, ACE-seq, Nanopore |
| 히스톤 변형 | ChIP-seq, CUT&RUN, CUT&Tag, MINUTE-ChIP |
| 크로마틴 접근성 | ATAC-seq, DNase-seq, FAIRE-seq |
| 3D 구조 | Hi-C, Micro-C, HiChIP, ChIA-PET, GAM |
| Nucleosome 위치 | MNase-seq, NOMe-seq |
| TF binding | ChIP-seq, CUT&RUN |
| Single-cell | scATAC, scBS, snmC, scHi-C, sci-fate |

### 5.2 WGBS workflow

```
DNA → bisulfite 처리 (unmethylated C → U → T)
→ library 준비 (post-bisulfite better)
→ short-read seq
→ alignment: Bismark, BWA-meth (special — bisulfite-converted reference)
→ methylation calling: 각 CpG의 meth read / total read
→ DMR (Differentially Methylated Region) calling: methylKit, DSS, metilene
```

### 5.3 ChIP-seq vs CUT&RUN vs CUT&Tag

| 항목 | ChIP-seq | CUT&RUN | CUT&Tag |
|---|---|---|---|
| 세포 수 | 10⁶+ | 10⁴-10⁵ | 10³-10⁴ |
| 백그라운드 | 높음 | 낮음 | 매우 낮음 |
| 단계 수 | 많음 (crosslink, sonication, IP, library) | 중간 | 적음 (one-tube) |
| 단일세포 | 어려움 | 가능 | scCUT&Tag 활발 |
| 단점 | 항체 의존, 비효율 | MNase artifact 가능 | 일부 항체 부진 |

### 5.4 Hi-C 분석

```
fastq → BWA / Bowtie2 alignment (pair 따로)
→ pair classification (cis vs trans, valid pair)
→ binning (1 kb-1 Mb)
→ matrix construction
→ normalization (ICE, Knight-Ruiz)
→ compartment calling (PC1)
→ TAD calling (Insulation Score, TopDom, Arrowhead)
→ loop calling (HiCCUPS, Mustache, SIP)
```

도구: Juicer, cooler / cooltools, HiC-Pro, distiller.

### 5.5 chromHMM 사용

```
입력: 여러 ChIP-seq + ATAC bam 파일
→ binarize (BinarizeBam) 
→ LearnModel (15-25 state)
→ output: state segmentation BED + emission matrix
```

ENCODE/Roadmap 모델 *재사용* 가능 (transfer learning).

---

## 6. 현재 미해결 문제

### 6.1 메틸화의 "원인 vs 결과"

특정 메틸화 변화가 *발현 변화의 원인* 인지 *결과* 인지 단순히 ChIP/BS-seq만으로는 알기 어렵다. CRISPR-based epigenome editing이 답을 일부 제공.

### 6.2 Histone code의 진짜 grammar

어떤 조합이 *기능적으로* 결정적인가? 모든 조합이 동등하지 않다. 머신러닝 (예: chromHMM, EpiGePT)이 단서를 주지만 *causal* 매핑은 어렵다.

### 6.3 Transgenerational inheritance — 포유류

포유류에서 *진짜* 세대간 후성유전 inheritance 사례는 *드물게* 검증. 메커니즘 (germline reset escape, small RNA, 메틸화 잔존) 불완전.

### 6.4 LLPS의 진짜 역할

condensate가 *기능적 단위* 인가, *부산물* 인가? 실험적 구별이 어려움.

### 6.5 Aging clock의 인과성

Horvath/GrimAge clock이 *나이를 측정* 하는가, *aging의 원인* 인가? 약리적 노화 감속 시험에서 clock이 *반응* 한다는 것은 인과성을 지지하지만 결정적 아님.

### 6.6 단일세포 후성유전의 sparsity

scATAC, scBS는 *극도로* sparse (cell당 1-2x coverage). 통계가 어려움. 통합 (RNA + ATAC + methyl multi-omics) 으로 부분 해결.

### 6.7 후성유전 약물의 specificity

대부분 후성유전 효소(HDAC, KDM)는 *광범위 기질*. specificity 부족이 부작용의 원인. *isoform-selective* 차세대 약물 개발 중.

---

## 7. 미래 방향

### 7.1 Epigenome editing

CRISPR-기반 *targeted* epigenetic 변경.

| 도구 | 효과 |
|---|---|
| dCas9-DNMT3A | 표적 부위 메틸화 추가 |
| dCas9-TET1 | 표적 부위 demethylation |
| dCas9-p300 | acetylation 추가 (활성화) |
| dCas9-KRAB | H3K9me3 + heterochromatin (CRISPRi) |
| dCas9-LSD1 | enhancer 비활성화 |
| **CRISPRoff / CRISPRon** (Nuñez 2021) | *유전* 가능한 침묵·활성 |

치료적 응용: CRISPRoff로 *PCSK9* 침묵 → LDL 강하 (마우스, 영구).

### 7.2 단일세포 multi-omics 통합

- 10X Multiome (RNA + ATAC), scNMT (RNA + ATAC + methyl), scChaRM-seq.
- 한 세포의 *완전한* 분자 상태 캡처.

### 7.3 4D Nucleome — 시간 차원

- 세포주기, 분화, 자극 반응 동안 3D 구조의 동적 변화.
- live-cell imaging + Hi-C → 시간 해상도.

### 7.4 AI 통합

- **DeepCpG**, **MethylNet** — methylation 예측.
- **Enformer, AlphaGenome** — chromatin track 예측 포함.
- **scGPT, Geneformer** + epigenome 통합.
- *cross-modality* — 한 epigenome → 다른 epigenome 예측 (BPNet 등).

### 7.5 Cell-free epigenomics (liquid biopsy)

- cfDNA fragmentation pattern, nucleosome positioning, methylation → tumor origin·burden 추정.
- **Grail Galleri**, **Guardant Reveal**.
- 비침습적 multi-cancer detection.

### 7.6 Epigenetic aging interventions

- *Reprogramming* (partial OSKM) — 노화 마우스에서 epigenetic age reversal (Sinclair lab, Ocampo).
- 인체 임상은 초기.

### 7.7 합성 후성유전체 (Synthetic Epigenome)

- 합성 chromatin에 *원하는 마크* 직접 추가.
- 합성 nucleosome으로 chromatin biophysics 연구.

---

## 8. 참고

### 교과서

- **Allis, Caparros, Jenuwein, Reinberg, *Epigenetics*** (3rd ed.) — *표준* 교재.
- **Strachan & Read, *Human Molecular Genetics*** — 임상 후성유전 챕터.
- **Lewin's *Genes XII*** — chromatin·DNA modification 챕터.
- **Misteli, *The Cell* — special issue on chromatin** — 자주 인용.

### 핵심 논문·자료

- Strahl & Allis. *Nature* (2000). "Histone code" 가설.
- Bernstein et al. *Cell* (2006). Bivalent chromatin.
- Ernst & Kellis. *Nat Methods* (2012). chromHMM.
- Lieberman-Aiden et al. *Science* (2009). Hi-C.
- Dixon et al. *Nature* (2012). TAD.
- Horvath. *Genome Biology* (2013). Epigenetic clock.
- Lu et al. *Aging* (2019). GrimAge.
- Sanborn et al. *PNAS* (2015); Fudenberg et al. *Cell Reports* (2016). Loop extrusion.
- Strom et al. *Nature* (2017). HP1 phase separation.
- Takahashi & Yamanaka. *Cell* (2006). iPSC.
- Capper et al. *Nature* (2018). Methylation-based brain tumor classifier.
- Nuñez et al. *Cell* (2021). CRISPRoff.

### 데이터·도구

- **ENCODE** — ChIP-seq, ATAC-seq, methylation 등.
- **Roadmap Epigenomics** — 100+ tissue reference epigenomes.
- **IHEC (International Human Epigenome Consortium)** — global epigenome.
- **4D Nucleome (4DN)** — 3D 구조 portal.
- **GTEx Methylation** — 조직별 메틸화.
- **TCGA methylation** — 암 epigenome.
- **MethBank, MethBase** — 메틸화 reference.
- **ChromHMM, Segway** — chromatin state.
- **Bismark, BWA-meth, methylKit, DSS** — 메틸화 분석.
- **MACS2/3, SEACR, GoPeaks** — peak calling.
- **Juicer, cooltools, HiC-Pro** — Hi-C.

### 사이트 내 관련 페이지

- [유전체학 (Genomics)](genomics) — DNA 서열 layer
- [기능유전체학 (Functional Genomics)](functional-genomics) — 조절·GWAS·ChIP/ATAC
- [전사체학 (Transcriptomics)](transcriptomics) — 발현 측면
- [단일세포체학 (Single-cell Omics)](single-cell-omics) — scATAC·scBS
- [암유전체학 (Cancer Genomics)](cancer-genomics) — 암 후성유전 자세히
- [발달생물학·세포생물학 (Cell Biology)](cell-biology) — 분화·발달 맥락
- [for-ai/data/genomics](../for-ai/data/genomics) — 도구·코드

---

*최종 갱신: 2026-06-01*
