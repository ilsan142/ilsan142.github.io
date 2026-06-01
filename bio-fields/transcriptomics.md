---
title: 전사체학 (Transcriptomics)
parent: 생물학 분야별 (Bio Fields)
nav_order: 7
---

# 전사체학 (Transcriptomics)
{: .no_toc }

세포가 만드는 모든 RNA — 그 종류·양·변형·조절을 게놈 전체 규모로 다루는 학문.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. 분야 개요

**전사체학(Transcriptomics)** 은 한 세포·조직·개체가 *특정 시점에* 가지고 있는 모든 RNA를 *transcript 단위로* 측정·해석하는 학문이다.

### 한 줄 정의

> 전사체(transcriptome) = "DNA에서 *지금 활성으로 전사되고 있는*, 또는 *현재 존재하는* 모든 RNA 분자의 총합."

게놈이 *가능성* 의 집합이라면, 전사체는 *현재 상태* 의 스냅샷이다. 같은 유전자라도 시점·조직·자극에 따라 전사 양상이 달라지므로, 전사체는 *세포 상태의 가장 좋은 대용변수* 중 하나다.

### 분자생물학·기능유전체학과의 경계

| 분야 | 핵심 질문 | 단위 |
|---|---|---|
| **분자생물학** | "전사·번역의 메커니즘은?" | 분자 1개, in vitro |
| **기능유전체학** | "어디서 전사가 시작/조절되는가?" | DNA의 cis-element |
| **전사체학** | "지금 어떤 RNA가 얼마나 있는가?" | RNA molecules, in vivo |

전사체학은 기능유전체학의 *output* 이자, 단백질체학의 *input*. 중간 통과 지점.

### 왜 RNA를 보는가

1. **상태 변별력**: 같은 게놈에서 100가지 다른 세포 유형이 나오는 이유는 *발현 패턴* 차이다.
2. **약물·자극 반응**: 약 처리 후 1-24시간 내 RNA 변화는 단백질보다 *훨씬 빠르고 풍부*.
3. **임상 시그니처**: 암 분자아형(molecular subtype) 의 거의 모두가 *발현 기반*.
4. **비코딩 RNA**: 단백질로 번역되지 않지만 *기능적인* RNA가 게놈 산물의 대부분.

---

## 2. 역사와 이정표 (Milestones)

| 연도 | 사건 | 의의 |
|---|---|---|
| 1956 | Brachet — RNA가 단백질 합성의 매개체일 가능성 | |
| 1961 | Jacob & Monod — **mRNA 가설** | 정보 매개자 개념 정립 |
| 1965 | Holley — tRNA 서열 (최초 nucleic acid 서열) | |
| 1970 | Baltimore, Temin — reverse transcriptase | cDNA 시대 |
| 1977 | Sharp, Roberts — **splicing** 발견 (adenovirus) | "1 gene = 1 mRNA" 신화 깨짐 |
| 1981 | Cech, Altman — **ribozyme** (RNA 촉매) | RNA가 단순 매개체 아님 |
| 1991 | Adams et al. — **EST (Expressed Sequence Tag)** | 전사체 카탈로그의 첫 시도 |
| 1995 | Schena, Brown — **DNA microarray** | 게놈 전체 발현 측정 가능 |
| 1998 | Fire, Mello — **RNA interference (RNAi)** | small RNA의 기능 |
| 1999 | SAGE (Serial Analysis of Gene Expression) | |
| 2001 | **miRNA** 광범위 발견 (lin-4 외) | small RNA의 폭발적 카탈로그 |
| 2005-2008 | NGS 기반 **RNA-seq** 등장 | digital, dynamic range 큰 측정 |
| 2009 | Tang et al. — **최초 single-cell RNA-seq** (1 세포) | |
| 2010 | TCGA RNA-seq 확장 | clinical transcriptomics |
| 2012 | ENCODE — **lncRNA 카탈로그** | |
| 2012 | **Smart-seq** (Picelli) | 풀-length scRNA-seq |
| 2013 | Inhibitor MASS-spec 통합 → ribosome profiling 표준화 | |
| 2014 | **Drop-seq, inDrop** | 수천 세포 단일세포 |
| 2015 | **10X Chromium** 상용화 | scRNA-seq 보편화 |
| 2016 | **m6A 표준 측정 (m6A-seq, MeRIP-seq)** 확장 | epitranscriptomics |
| 2016 | Visium 전신 (Spatial Transcriptomics, Stahl) | 공간 차원 추가 |
| 2017 | **Drop-seq 변형들**: SPLiT-seq, sci-RNA-seq | 10⁶ 세포 규모 |
| 2018 | **PacBio Iso-Seq, ONT direct RNA** | 전체 isoform 시퀀싱 |
| 2019 | **STARsolo, Alevin** — 처리 속도 혁신 | |
| 2020 | **MERFISH, seqFISH+** — sub-cellular spatial | |
| 2021 | **Visium**, **Stereo-seq**, **Slide-seqV2** | 공간 표준화 |
| 2022 | **scGPT, Geneformer** — single-cell foundation model | |
| 2023 | **Xenium (10X), CosMx (NanoString)** — sub-cellular HD spatial | |
| 2024 | **Visium HD** — 2 µm | 진정한 single-cell spatial |
| 2025 | Spatial multi-omics 보편화 (RNA + protein + chromatin) | |

---

## 3. 핵심 개념

### 3.1 RNA의 종류 — 한눈에

세포에 존재하는 RNA를 분류하면 다음과 같다.

```
RNA
├── 코딩 (Coding)
│   └── mRNA (messenger RNA) — 단백질 코드
│
└── 비코딩 (Non-coding RNA, ncRNA)
    │
    ├── House-keeping ncRNA
    │   ├── tRNA (transfer RNA)              # 번역
    │   ├── rRNA (ribosomal RNA)             # 리보솜 골격
    │   ├── snRNA (small nuclear)            # splicing (U1, U2, ...)
    │   ├── snoRNA (small nucleolar)         # rRNA modification
    │   └── 7SL, RNase P, telomerase RNA 등
    │
    ├── 짧은 비코딩 (< 200 nt)
    │   ├── miRNA (microRNA, ~22 nt)         # mRNA 억제
    │   ├── siRNA (small interfering)        # RNAi
    │   ├── piRNA (piwi-interacting, 24-31 nt) # transposon 억제
    │   └── tsRNA, srpRNA fragment 등
    │
    └── 긴 비코딩 (≥ 200 nt, lncRNA)
        ├── lincRNA (long intergenic)
        ├── antisense lncRNA
        ├── intronic lncRNA
        ├── eRNA (enhancer RNA)
        ├── circRNA (circular RNA)
        └── NAT (Natural Antisense Transcript)
```

#### 각 종류의 양과 비율

세포 한 개에서 RNA 비율 (대략):

- **rRNA**: 80-90% (질량 기준)
- **tRNA**: 10-15%
- **mRNA**: 1-5% — *우리가 정량하려는 대상*
- **기타 ncRNA**: 1-2%

이래서 RNA-seq library 만들 때 *rRNA 제거(depletion)* 또는 *polyA selection* 이 필수.

### 3.2 각 RNA 종류 자세히

#### mRNA

- 길이: 평균 ~2 kb (인간), 단백질 코딩.
- 가공 단계:
  1. **5' capping** — m7G cap, 전사 중 첨가. 번역 시작·안정성에 중요.
  2. **Splicing** — intron 제거, exon 연결. spliceosome (snRNP U1·U2·U4·U5·U6).
  3. **3' polyadenylation** — 평균 200 nt poly(A) tail. 안정성·핵 외부 transport·번역.
  4. **Editing** — 일부 부위에서 A→I (ADAR), C→U (APOBEC1).
- 평균 반감기: ~수 시간 (유전자별로 분 단위 ~ 일 단위).

#### miRNA

- 길이: ~22 nt 성숙형.
- 생합성:
  - pri-miRNA (long, capped/polyA) → **Drosha (DGCR8 복합체)** → pre-miRNA (~70 nt hairpin)
  - → 핵 외부 export (**Exportin-5**)
  - → **Dicer** 절단 → ~22 nt duplex
  - → **Argonaute (AGO)** 로드, passenger strand 방출 → **RISC**.
- 기능: 3' UTR seed match (2-8 nt) → mRNA 분해 또는 번역 억제.
- 한 miRNA가 수백 mRNA 표적, 한 mRNA가 여러 miRNA 표적 — *조밀한 네트워크*.
- 데이터베이스: miRBase, TargetScan, miRDB.

##### 주요 miRNA family

| miRNA | 표적·기능 | 임상 |
|---|---|---|
| **let-7 family** (let-7a-i) | *HMGA2, LIN28, MYC, RAS* 억제. 분화 마커. | LIN28-let-7 axis: 줄기세포·종양 dedifferentiation에서 LIN28이 let-7 성숙 차단 → onco-fetal program 활성. |
| **miR-17~92 cluster** ("oncomir-1") | *PTEN, BIM, p21* 억제. 6개 miRNA (17, 18a, 19a, 20a, 19b-1, 92a-1). | B-cell 림프종 amplified locus (13q31). |
| **miR-21** | *PTEN, PDCD4, TPM1* 억제. | 거의 모든 고형암에서 *up-regulated*. |
| **miR-34a** | p53 target, *BCL2, MYCN, CDK4* 억제. | p53 종양억제 회로 일원. |
| **miR-122** | 간 특이, 전체 간 miRNA의 ~70%. *HCV* 복제에 필요 → miravirsen (anti-miR ASO) HCV 임상. |
| **miR-155** | 면역세포 분화, B세포 림프종 매개. |

seed match 종류: 6mer (nt 2-7), 7mer-A1, 7mer-m8, 8mer — 결합 강도와 conservation 모두 다름.

#### siRNA

- 외부 또는 인공 dsRNA에서 유래.
- miRNA와 유사한 RISC 경로지만 *완벽한 base pairing* → cleavage.
- 치료제로 활용: **patisiran** (TTR 아밀로이드증, FDA 승인 첫 siRNA 치료제, 2018), **inclisiran** (LDL).

#### piRNA

- 24-31 nt, 생식세포 우세.
- Piwi family AGO 결합.
- transposon 억제 → genome 보호.
- 대부분 piRNA cluster에서 전사 (예: flamenco locus in fly).

#### snoRNA

- C/D box snoRNA — 2'-O-methylation 가이드.
- H/ACA box snoRNA — pseudouridylation 가이드.
- 표적: 주로 rRNA, 일부 snRNA·mRNA.

#### lncRNA

- 200 nt 이상, 단백질 코드 없음.
- 인간 ~16,000 lncRNA 추정 (GENCODE).
- 매우 다양한 기능 모드:
  - **scaffold** (예: HOTAIR — PRC2 + LSD1을 같은 위치로 모음)
  - **decoy** (TF나 miRNA를 빨아들임)
  - **guide** (chromatin modifier를 특정 위치로 인도)
  - **enhancer-like** (자체가 cis 조절)
- 보존성 낮음, 발현량 낮음 → *기능* vs *transcriptional noise* 논쟁.
- 대표: **XIST** (X 비활성화), **HOTAIR** (HOX cluster trans 조절), **NEAT1** (paraspeckle scaffold), **MALAT1** (splicing 조절).

##### 대표 lncRNA 자세히

- **XIST** (X-inactive specific transcript, 17 kb, Xq13.2): 발현된 X 한 쪽을 *코팅* (cis-acting) → PRC2 모집 → H3K27me3 도배 → DNA 메틸화 → Barr body. *Repeat A* (5' 8.5 repeat) 가 침묵 활성에 핵심. **TSIX** (반대 strand) 가 활성 X에서 XIST 억제.
- **HOTAIR** (HOX Antisense Intergenic RNA, 2.2 kb, HOXC locus): trans-acting. 5' end가 *PRC2* (SUZ12) 결합, 3' end가 *LSD1/CoREST* 결합 → 두 침묵 기계를 *HOXD locus*·다른 표적으로 운반. 유방암 전이에서 prognostic biomarker (Gupta 2010 *Nature*).
- **NEAT1** (Nuclear Enriched Abundant Transcript 1, 3.7/22 kb 두 isoform): paraspeckle의 *architectural* lncRNA. SFPQ·NONO·PSPC1 등 RBP scaffold. p53 stress response에 유도.
- **MALAT1** (Metastasis-associated lung adenocarcinoma transcript 1, ~8 kb): nuclear speckle에 풍부. splicing factor SR family 조절. KO 마우스는 *생존* — 보존성 vs 기능 강도 논쟁.
- **H19** (2.3 kb, imprinted, 모계 발현): 처음 발견된 lncRNA 중 하나 (1990). IGF2/H19 imprinting cluster. Beckwith-Wiedemann syndrome 관련.
- **LINC-PINT, NORAD, FIRRE** — 보다 최근 분자 메커니즘 규명된 사례.

#### circRNA

- 환형 RNA, 5'-3' 결합 (back-splicing).
- exonuclease 저항 → 매우 안정.
- 기능: miRNA sponge (예: CDR1as가 miR-7 70개 binding site), 단백질 binding.
- 검출: linear-resistant, 또는 RNase R 처리 후 RNA-seq.

##### 대표 circRNA

- **CDR1as / ciRS-7** (~1.5 kb, X 염색체): **miR-7** sponge — 70개 binding site 클러스터. AGO2와 함께. KO 마우스는 *흥분/감정 조절 결함*. Piwecka 2017 *Science*.
- **circHIPK3**: miR-124 sponge. 종양 progression.
- **circFOXO3**: cell cycle regulator. p21·CDK2 단백질 결합 → senescence 유도.
- **ciRNA (intronic circular RNA)**: lariat-derived, 핵 잔존, parent gene 전사 활성화.

#### m6A 메커니즘 자세히

가장 많이 연구된 mRNA 변형. mRNA 1개에 평균 3-5 m6A site, DRACH (D=A/G/U, R=A/G, H=A/C/U) 컨센서스에서 *stop codon 근처·last exon·3' UTR* 에 풍부.

| 분류 | 단백질 | 기능 |
|---|---|---|
| **Writer** | **METTL3 (catalytic) – METTL14 (RNA binding) – WTAP – VIRMA – ZC3H13** complex | SAM을 donor로 m6A 부착 |
| | METTL16 | U6 snRNA·일부 mRNA |
| **Eraser** | **FTO** (지방 관련 obesity GWAS hit) | m6A → m6A-hydroxylated → A |
| | **ALKBH5** | testis enriched |
| **Reader (cytoplasmic)** | **YTHDF1** | 번역 활성 |
| | **YTHDF2** | mRNA 분해 (CCR4-NOT 모집) |
| | **YTHDF3** | YTHDF1/2 협조 |
| **Reader (nuclear)** | **YTHDC1** | splicing, nuclear export |
| | **YTHDC2** | meiosis (testis) |

임상: **METTL3 inhibitor STM2457** — AML 표적 (Yankova 2021 *Nature*). FTO inhibitor FB23-2 — AML.

#### eRNA

- enhancer로부터 전사되는 짧은(<2 kb), 양방향 RNA. 대부분 capped, polyA 약함.
- 보통 비안정 (몇 분 반감기).
- 인핸서 활성의 marker 또는 자체 기능 (이론적).

#### NAT (Natural Antisense Transcript)

- 한 유전자의 반대 strand에서 전사되는 RNA.
- 시스 작용 (cis-NAT) 또는 trans.
- HOTAIR도 NAT의 일종으로 분류 가능.

### 3.3 mRNA 가공 (Processing) 자세히

#### 5' capping

전사 시작 ~25 nt 시점에 5' cap (m7G, 7-methylguanosine)이 5'-5' 연결.

- 번역 시작에 필수 (eIF4E가 cap 인식).
- mRNA 안정성 핵심 (exonuclease 차단).
- 측정: **CAGE (Cap Analysis of Gene Expression)** — TSS 정확히 매핑 (FANTOM 프로젝트).

#### Splicing

intron 제거 + exon 연결. 인간 mRNA의 평균 exon 수 ~ 9개.

- **spliceosome** = snRNP (U1, U2, U4, U5, U6) + 백여 개 단백질.
- *intron 경계*: GT...AG (canonical), GC...AG (1%), AT...AC (minor).
- *branch point*, *polypyrimidine tract* 도 인식.
- 인간 *minor spliceosome* — U12-type intron (<1%).

#### Alternative splicing

한 유전자에서 *여러* mRNA를 만들어내는 핵심 메커니즘.

| 유형 | 그림 | 인간 빈도 |
|---|---|---|
| **Cassette (skipped) exon** | exon1-[exon2?]-exon3 | 가장 흔함 |
| **Alternative 5' SS** | exon 끝 위치 변동 | |
| **Alternative 3' SS** | exon 시작 위치 변동 | |
| **Intron retention** | intron이 mRNA에 남음 | 식물에서 흔함, 인간 비코딩에 많음 |
| **Mutually exclusive exons** | 두 exon 중 하나만 (예: DSCAM in *Drosophila* 38,000 isoform) | 드묾 |
| **Alternative TSS/polyA** | 시작·끝 위치 변동 | tissue 특이 |

인간 multi-exon 유전자의 **>95%** 가 alternative splicing 적용. 종양에서 흔히 *misregulated*.

##### Alternative splicing 실제 사례

- **Dscam (Drosophila)**: 24 exons에서 alternative cassette 95개 — 최대 **38,016 isoform** 가능. 신경 wiring 자기-인식의 분자 기반.
- **CD45 (PTPRC)**: T cell의 활성화 상태에 따라 exon 4/5/6 (RA, RB, RC) 조합 — naive (CD45RA), memory (CD45RO).
- **BCL-X**: 5' splice site 선택으로 *BCL-XL* (anti-apoptotic) vs *BCL-XS* (pro-apoptotic) 결정 — 종양 sensitivity 결정.
- **TPM1, TPM2** — 근육 vs 비근육 isoform.
- **SMN1/SMN2 exon 7 skipping** → SMN 단백질 부족 → spinal muscular atrophy. **Nusinersen** (ASO, exon 7 inclusion 유도) FDA 승인 (2016).
- **MAPT exon 10 inclusion** — 3R/4R tau 비율 — frontotemporal dementia (FTD-MAPT).
- **U2AF1 S34F / SRSF2 P95H / SF3B1 K700E** mutation → MDS·AML 60% 환자에서 splicing factor 변이 → aberrant splicing landscape.

##### Splicing 조절 인자

- **SR family** (SRSF1-12): ESE (Exonic Splicing Enhancer) 인식, U1·U2AF 모집 → exon inclusion.
- **hnRNP family** (hnRNPA1, PTB/PTBP1, hnRNPK): ESS/ISS 인식 → exon skipping.
- **Branch point sequence**: 인간 평균 YNYURAC, A가 branch nucleophile.
- **GC content·exon length**: 인간 exon 평균 ~150 nt — *exon definition* model (intron이 길수록 두드러짐).

#### 3' polyadenylation

cleavage and polyadenylation specificity factor (CPSF), CstF, CPA factor가 *AAUAAA + downstream U-rich* signal 인식.

- 평균 200 nt poly(A) tail (효모는 ~70, 인간은 150-250).
- *alternative polyadenylation (APA)* — 동일 유전자에서 다른 poly(A) site → 3' UTR 길이 변동 → miRNA target site·안정성 차이.
- 측정: 3'-end seq, QuantSeq 등.

#### RNA editing

- **A-to-I editing (by ADAR)** — 인간 가장 흔함, 주로 Alu repeats in introns/UTR. 일부 coding (GluR2 Q/R site).
- **C-to-U editing (by APOBEC1)** — 작은 단백질 그룹.
- 면역 회피, 신경계 다양성에 기여.

##### A-to-I editing 자세히

- **ADAR1 (p110 nuclear, p150 IFN-induced cytoplasmic)** — 면역, dsRNA 자가 인식 차단.
- **ADAR2 (ADARB1)** — 신경 중심. GluR2 (GRIA2) Q/R site editing >99% (미편집 시 Ca2+ 투과성 ↑ → 흥분독성·발작).
- **인간 게놈 A-to-I site**: ~100 million Alu 내, 코딩에는 ~수백.
- **임상**: ADAR1 mutation → Aicardi-Goutières syndrome (자가면역, type-I IFN signature). ADAR1 KO 마우스는 배아 치사.
- **치료적 RNA editing**: ADAR-recruiting guide RNA (RESTORE, LEAPER) — endogenous ADAR로 A→I → G로 읽혀 *targeted protein recoding*. Wave Life Sciences·Korro Bio 임상 진입.

##### Splicing factor mutation in cancer

MDS·AML 환자 ~60%에서 spliceosome 단백질 변이 — *상호 배타* 양상.

| 유전자 | 변이 핫스팟 | 결과 |
|---|---|---|
| **SF3B1** | K700E, K666N | aberrant 3' SS — short downstream cryptic. MDS-RS, CLL. **Eltrombopag, H3B-8800 (modulator)** 임상. |
| **SRSF2** | P95H/L/R | ESE 인식 변경 → exon inclusion 변화. CMML, AML. |
| **U2AF1** | S34F, Q157P/R | 3' SS recognition 변화. MDS, AML, lung adeno. |
| **ZRSR2** | LoF (X-linked) | minor (U12) spliceosome 결손. MDS 남성. |

### 3.4 mRNA 안정성과 분해

#### NMD — Nonsense-Mediated Decay

PTC (premature termination codon) — 정상 stop보다 *50 nt 이상 앞* 의 stop. EJC (exon junction complex) 가 ribosome과 만나면 NMD trigger.

- 효과: LoF 유전자의 mRNA 대부분이 분해되어 protein이 안 생김.
- *치료적 활용*: NMD inhibitor → readthrough 약물 + 본래 단백질 일부 복구.

##### NMD 분자 기전 — "50 nt rule"

1. Splicing 중 spliceosome이 각 exon-exon 경계 ~20-24 nt upstream에 **EJC (eIF4A3·MAGOH·Y14·MLN51)** 도장.
2. 정상 mRNA: 마지막 EJC가 stop codon *3'* 에 위치 → 첫 ribosome이 EJC를 *밀어내며* 번역 → 깨끗.
3. PTC mRNA: stop codon이 마지막 EJC보다 *50+ nt upstream* → ribosome stop 후 EJC가 *여전히 남음* → SURF complex (SMG1·UPF1·eRF1·eRF3) 형성 → UPF1 phospho → SMG6 endonuclease 절단 또는 deadenylation.

치료제: **ataluren (Translarna)** — DMD nonsense mutation readthrough (EMA 허가); **eteplirsen** — exon 51 skipping ASO (DMD).

#### Decay 경로

| 경로 | 인식 | 기전 |
|---|---|---|
| **Deadenylation-dependent** | poly(A) 단축 (CCR4-NOT) | 가장 흔함, decapping or 3'-5' exonuclease (exosome) |
| **NMD** | PTC | UPF1·UPF2·UPF3 |
| **No-go decay** | ribosome stall | endonucleolytic |
| **Non-stop decay** | stop codon 없음 | |
| **AU-rich element decay** | 3' UTR ARE | TTP·HuR 등 |

### 3.5 번역 조절 (Translation Regulation)

전사된 mRNA가 *바로* 번역되는 건 아니다.

#### 5' UTR feature

- **uORF (upstream ORF)** — main ORF 앞의 작은 ORF. 평균 인간 5' UTR에 1-2개. 대부분 main 번역 *억제* 효과.
- **IRES (Internal Ribosome Entry Site)** — cap-independent 번역 시작 위치. picornavirus, 일부 stress 조건 인간 mRNA.
- **G-quadruplex** — 4본쇄 구조, 번역 억제.

##### uORF의 분자 기전과 GCN2 stress response

main ORF 앞의 uORF에서 ribosome이 번역·해리 → main ORF reinitiation 효율 *감소*. 인간 *>50%* mRNA에 적어도 하나 uORF. 대표 사례:

- **ATF4**: 5' UTR에 2개 uORF. 정상 조건에서 uORF1 → uORF2 (overlap with main ATF4 ORF) → main 번역 억제. **eIF2α 인산화** (PERK, GCN2, PKR, HRI 등 stress kinase) → ternary complex 감소 → uORF2 skip → ATF4 번역 ↑ → ISR (Integrated Stress Response).
- **GADD34, CHOP, BiP**: ISR target.

##### IRES 자세히

- **Type I/II IRES** — picornavirus (poliovirus, EMCV), L1 의존, eIF4G binding.
- **Type III** — HCV, ribosome subunit 직접 모집.
- **Cellular IRES**: BAG1, p53, MYC, VEGF, FGF2 등 약 100여 개 후보 — apoptosis·hypoxia·G2/M에서 cap-independent 번역.

#### Codon usage

서로 다른 코돈이 같은 amino acid를 부호화하지만 *번역 속도* 다름.

- *Codon Adaptation Index (CAI)*, *tRNA Adaptation Index (tAI)*.
- **codon optimality**가 mRNA 안정성과도 강하게 연동 (Coller, Friedrich, 2015).

#### Ribosome profiling (Ribo-seq)

translating ribosome이 *덮고 있는* mRNA 조각(~28-30 nt)을 RNase digest 후 seq.

- 위치 해상도: codon 단위.
- 응용: *번역 효율(translation efficiency)* 측정, *uORF* 검출, *neoORF* (작은 ORF, 비코딩 RNA에서 잠재 펩티드).
- 변형: TI-seq (initiation), QTI-seq, Disome-seq (ribosome collision).

##### Ribo-seq의 분자생물학적 발견

- 인간 ORF 카탈로그 *재확장*: 기존 ~20k 코딩 + Ribo-seq 기반 **smORF (small ORF, <100 aa)** 약 7,000개 추가 후보 — *microprotein, SEP (sORF-encoded peptide)*. **MOTS-c, Humanin** (미토콘드리아 유래 펩티드).
- **lncRNA 일부가 번역**: LINC00961 → SPAR (m-TORC1 조절 펩티드), LINC00908 → ASRPS (TNBC 억제).
- **3-codon periodicity**: ribosome P/A site가 codon 단위로 이동 → Ribo-seq read 시작이 codon 1, 2, 3 위치에서 *3-주기성*. 진짜 translated ORF 식별 통계 기준.

#### Codon optimality와 mRNA 안정성

각 코돈은 *해당 tRNA의 abundance* 에 따라 번역 속도 차이. **Codon Adaptation Index (CAI)** 0-1.

- "최적 codon"이 많은 mRNA → ribosome 빠른 진행 → 안정 (Coller, Friedrich 2015 *Cell*).
- "비최적 codon" 풍부 mRNA → 정체 → CCR4-NOT deadenylation → 분해.
- 인간에서 codon optimality와 mRNA 반감기 r ~ 0.4-0.6 (Wu 2019).
- 응용: *mRNA 치료제 (BNT162b2, mRNA-1273) 의 codon optimization* — pseudouridine + GC-rich codon으로 안정성·번역 효율 모두 향상.

---

## 4. 세부 영역

### 4.1 Bulk RNA-seq

평균 발현 측정의 표준. [for-ai/data/transcriptomics](../for-ai/data/transcriptomics) 에 실전 워크플로우.

핵심:

- *raw count* 가 통계 분석의 입력. 정규화 단위는 *시각화* 용.
- 도구: STAR/HISAT2 → featureCounts/Salmon → DESeq2/edgeR.

### 4.2 Single-cell RNA-seq

세포 단위 측정. 자세히는 [single-cell-omics](single-cell-omics).

- 한 세포의 mRNA → barcode + UMI → 시퀀싱 → cell × gene 매트릭스.
- 기술 분류:
  - **Plate-based** (Smart-seq2/3) — full-length, 수십-수천 세포.
  - **Droplet** (10X Chromium, Drop-seq) — 3'-end, 수만-수십만 세포.
  - **Combinatorial** (SPLiT-seq, sci-RNA-seq) — 백만 세포 가능.
- 어려움: dropout (실제로 있지만 안 잡힌 transcript), batch, *기술적 noise vs 생물학적 변동* 구분.

### 4.3 Spatial Transcriptomics

조직 슬라이드의 *공간 좌표* 와 전사체를 함께.

| 플랫폼 | 해상도 | 방식 |
|---|---|---|
| **Visium (10X)** | 55 µm spot, ~10 cells | sequencing-based |
| **Visium HD** | 2 µm | sequencing-based |
| **Slide-seqV2** | 10 µm | bead-based |
| **Stereo-seq (BGI)** | sub-µm | DNB array |
| **MERFISH** | sub-cellular | imaging-based, ~10k gene |
| **seqFISH+** | sub-cellular | imaging-based, ~10k gene |
| **Xenium (10X)** | sub-cellular | imaging-based, ~500 gene |
| **CosMx (NanoString)** | sub-cellular | imaging-based, ~1k gene |

선택: sequencing-based는 *gene 수* 강점, imaging은 *해상도* 강점.

### 4.4 Long-read RNA-seq

PacBio Iso-Seq, ONT direct RNA — *isoform 수준 직접 측정*.

- 전체 transcript를 한 read로 → splicing 변형, polyA tail 길이, isoform proportion 정확.
- **ONT direct RNA** — cDNA 단계 *없이* RNA 직접 → modification (m6A, m5C, Ψ) 동시 검출.
- 도구: FLAIR, IsoQuant, IsoTools, TALON.

##### Long-read RNA-seq 발견 사례

- **Glinos 2022 *Nature*** (ENCODE4 Iso-Seq): 88 human tissue × Iso-Seq → 700,000+ unique isoform, 그중 약 *반* 이 기존 어노테이션에 없음.
- **PacBio MAS-seq** (Al'Khafaji 2023): 단일세포 + 전체 isoform — 한 cell당 ~7,000 isoform 회수.
- **ONT direct RNA + nanopolish**: poly(A) tail 길이 측정 (mRNA 안정성 indicator), m6A·Ψ 통합.

### 4.5 Epitranscriptomics — RNA 변형

RNA에 약 170 종 화학적 변형이 알려짐 (MODOMICS DB). 주요:

| 변형 | 위치·역할 |
|---|---|
| **m6A (N6-methyladenosine)** | 가장 흔한 mRNA 변형 (mRNA 당 평균 3-5개). DRACH motif. Writers: METTL3/14, Readers: YTHDF/YTHDC, Erasers: FTO·ALKBH5. 안정성·번역·splicing 영향. |
| **m5C (5-methylcytosine)** | NSUN2, DNMT2가 writer. tRNA에 많음. mRNA에는 적음. |
| **Ψ (pseudouridine)** | rRNA·snRNA·tRNA에 풍부. mRNA에도 PUS·DKC1로 일부. |
| **m1A (N1-methyladenosine)** | tRNA·rRNA. mRNA에는 매우 드묾, 5' UTR 일부. |
| **inosine (A-to-I editing)** | ADAR. Alu repeat 흔함. |
| **m7G** | cap + 내부 일부 (METTL1). |

측정 방법: m6A-seq / MeRIP-seq, miCLIP, DART-seq, nanopore direct RNA detection.

### 4.6 Co-expression network

여러 sample의 발현 패턴 유사도로 *유전자 모듈* 식별.

- **WGCNA** (Weighted Gene Co-expression Network Analysis): scale-free network, soft threshold, module eigengene.
- 응용: module–trait correlation, hub gene, GO enrichment.
- 한계: causality 없음, sample 수 영향 큼.

### 4.7 Gene Set Enrichment

발현 변화 *세트 단위* 해석.

- **GSEA** (Subramanian et al. 2005): ranking + Kolmogorov-Smirnov.
- **clusterProfiler** (R): ORA + GSEA, 시각화.
- **Enrichr** (web): 200+ DB.
- **MSigDB**: Hallmark (50 set), C2 curated, C5 GO, C7 immune 등.

##### MSigDB Hallmark — 핵심 50 set 분류

- **Cell cycle/proliferation**: E2F_TARGETS, G2M_CHECKPOINT, MITOTIC_SPINDLE, MYC_TARGETS_V1/V2.
- **Apoptosis/p53**: APOPTOSIS, P53_PATHWAY.
- **Metabolism**: OXIDATIVE_PHOSPHORYLATION, GLYCOLYSIS, FATTY_ACID_METABOLISM, HEME_METABOLISM.
- **DNA damage**: DNA_REPAIR, UV_RESPONSE_UP/DN.
- **Immune**: INFLAMMATORY_RESPONSE, INTERFERON_ALPHA/GAMMA_RESPONSE, COMPLEMENT, ALLOGRAFT_REJECTION.
- **Signaling**: TNFA_SIGNALING_VIA_NFKB, IL6_JAK_STAT3, PI3K_AKT_MTOR, NOTCH, WNT, TGF_BETA, HEDGEHOG.
- **Development**: EPITHELIAL_MESENCHYMAL_TRANSITION, ANGIOGENESIS, MYOGENESIS, ADIPOGENESIS.

암 분석에서 *EMT signature*, *MYC targets*, *IFN-γ response* 는 가장 자주 enriched되는 hallmark.

### 4.8 임상 전사체학 (Clinical Transcriptomics)

#### 유방암 — PAM50

50개 유전자 발현으로 4-5개 분자 아형 분류 (Luminal A, Luminal B, HER2-enriched, Basal-like, Normal-like). 예후·치료 결정.

| Subtype | 대표 marker | 치료 |
|---|---|---|
| **Luminal A** | ESR1↑, PGR↑, MKI67↓, ERBB2− | 호르몬요법 (tamoxifen, AI) |
| **Luminal B** | ESR1↑, MKI67↑ | 호르몬 + 화학요법 |
| **HER2-enriched** | ERBB2↑, GRB7↑ | trastuzumab, pertuzumab, T-DXd |
| **Basal-like (TNBC 다수)** | KRT5/6↑, KRT17↑, EGFR↑, ER−PR−HER2− | 화학요법, PARPi (BRCA1/2 mut), pembrolizumab |
| **Normal-like** | 정상 유방조직 닮음 — artifact 의심 | |

PAM50 50개 유전자에는 *MKI67, ESR1, PGR, ERBB2, FOXA1, GATA3, MYC, BIRC5, CCNB1, CDC20, MELK, CEP55, UBE2C, KIF2C* 등 cell-cycle·hormone receptor 마커가 포함된다.

#### MammaPrint (70-gene), Oncotype DX (21-gene)

소량 유전자로 *재발 위험* 예측. 미국·유럽 임상 표준.

#### 결장암 — ColonClass / CMS

CMS1-4 — *consensus molecular subtype*.

#### Tumor mutational burden (TMB) + 발현 시그니처 → 면역치료 반응 예측

PD-L1 단독은 한계. *IFN-γ 발현 시그니처*, *exhausted T cell signature* 등 통합.

### 4.9 발달·시간 transcriptome

- **단일세포 trajectory** — Monocle, Slingshot, RNA velocity (La Manno 2018).
- **RNA velocity**: spliced vs unspliced ratio로 미래 상태 예측.
- **Embryo atlas**: Mouse Organogenesis Atlas (MOCA), Human Cell Atlas (HCA).

##### RNA velocity의 직관

scRNA-seq read에서 *intronic read* 비율이 보이면 — 그 mRNA는 *최근 전사된* 분자. unspliced(u) → spliced(s) 변환 속도 γ가 알려져 있다고 가정:

```
ds/dt = β·u − γ·s
```

steady-state 가정 시 *β = 1*. 한 세포에서 (u, s) 점이 *steady-state 선* 위에 있으면 induction (β·u > γ·s, 미래에 s ↑), 아래면 repression. 이로써 미래 transcriptional state 추정.

- **scVelo** (Bergen 2020) — dynamical model, transient state도 포착.
- 한계: 짧은 시간 스케일 (1-2h), low-throughput 종에서 dropout 영향 큼.

##### Human Cell Atlas / Tabula Sapiens

- HCA Phase 1 — *50 million* cell 목표 (현재 ~80M 게재). 25 ethnic groups.
- **Tabula Sapiens v1** (Tabula Sapiens Consortium 2022 *Science*) — 24 tissue, 15 donor, 480k cell.
- **Tabula Muris** + **Tabula Muris Senis** — 마우스, 노화 시계.
- **Human Lung Cell Atlas (HLCA)** — 2.4M cell, 486 donor (Sikkema 2023 *Nat Med*).
- **DISCO, CELLxGENE** — 공개 portal.

---

## 5. 주요 연구 방법

### 5.1 측정 기술 비교

| 기술 | 출시 | 강점 | 약점 |
|---|---|---|---|
| Northern blot | 1977 | 정량·크기 동시 | 1 gene씩 |
| RT-qPCR | 1992 | 정확·민감 | 수십 gene 한계 |
| **Microarray** | 1995 | 게놈 전체, 안정 | 동적 범위 좁음, 알려진 probe만 |
| **Bulk RNA-seq** | 2008 | 동적 범위 ↑, 신규 transcript 발견 | 평균 |
| **scRNA-seq** | 2009- | 세포 단위 | dropout, 비용 |
| **Spatial** | 2016- | 위치 | 해상도·throughput tradeoff |
| **Long-read RNA-seq** | 2014- | isoform | 비용·throughput |
| **Direct RNA-seq (ONT)** | 2017- | modification | accuracy |

### 5.2 Microarray vs RNA-seq

Microarray (예: Affymetrix HG-U133, Agilent SureSelect):

- 사전 정의된 probe와 hybridization.
- *알려진* transcript만 측정.
- Dynamic range ~ 10³.
- Cross-hybridization noise.

RNA-seq:

- 어떤 transcript든 시퀀싱 가능 (de novo).
- Dynamic range ~ 10⁵+.
- isoform-resolution (read length 한계 내).
- 절대 정량 vs 상대 정량 — 정규화 필수.

### 5.3 발현 분석 통계

RNA-seq count의 통계 특성:

- 정수 카운트, *non-negative*.
- 평균 ≠ 분산 — *overdispersion* (생물학적 변동 > Poisson).
- 모델: **Negative Binomial** (NB).

```
Y_ij ~ NB(mean=μ_ij, dispersion=α_i)
log(μ_ij) = log(s_j) + β_i^T x_j   (s_j = size factor)
```

#### 도구 비교

| 도구 | 모델 | 강점 |
|---|---|---|
| **DESeq2** | NB GLM + Wald, shrinkage prior (apeglm) | 가장 널리 사용, robust |
| **edgeR** | NB GLM + quasi-likelihood F | small sample 강함 |
| **limma-voom** | log-CPM → linear model + variance weight | 빠르고 유연한 design |
| **NOISeq** | non-parametric | 가정 최소 |
| **DESeq2 LRT** | likelihood ratio test | multi-factor design |

### 5.4 발현 단위 — 다시 한 번

| 단위 | 의미 | 언제 |
|---|---|---|
| **Counts (raw)** | read 수 | **DEG 통계 분석 입력** |
| **CPM** | 백만 read당 | 도구별 normalization 간 비교 |
| **TPM** | 길이 + 라이브러리 보정, 비율로 합 = 10⁶ | sample 내 *상대* 비교, 시각화 |
| **FPKM / RPKM** | TPM 이전 표준, 합 ≠ 일정 | *현재 비추천*, 옛 자료 호환 |

{: .warning }
> DEG에 TPM이나 FPKM을 입력하면 안 된다. DESeq2·edgeR은 *integer count* 와 *raw library size* 를 모두 필요로 한다. 임상 시그니처 비교 시 *공통 정규화* 필수 (예: ComBat-seq, TMM, RUVseq).

### 5.5 단일세포 워크플로우 (간략)

자세히는 [single-cell-omics](single-cell-omics).

```
sample → tissue dissociation → 10X / Smart-seq
→ raw fastq → STARsolo/CellRanger/Alevin
→ filtered cell × gene matrix
→ QC (mito %, n_gene, doublet detection)
→ normalize + log → HVG → PCA → UMAP
→ clustering (Leiden / Louvain)
→ marker genes → 세포 유형 annotation
→ DEG / trajectory / cell-cell communication
```

도구: **Scanpy** (Python), **Seurat** (R), **scvi-tools** (deep learning).

---

## 6. 현재 미해결 문제

### 6.1 lncRNA 기능 검증

수만 lncRNA 중 *진짜 기능* 이 검증된 건 백여 개 수준. 발현이 낮고 보존성도 약해 functional screen이 어려움.

### 6.2 Isoform-level 정량

short-read RNA-seq는 *isoform-level* 정량이 본질적으로 불확실 (multi-mapped reads). long-read가 답이지만 throughput 부족.

### 6.3 Modification의 기능적 의미

m6A의 *어느 site* 가 *어떤 조건* 에서 *기능적* 인가? 거의 모든 mRNA에 몇 개씩 있지만 *전부가 기능적은 아닐* 것.

### 6.4 노이즈 vs 신호

특히 단일세포에서, *transcriptional bursting* 으로 인한 *짧은 시간 스케일 noise* 와 *세포 상태 차이* 를 구분하기 어렵다.

### 6.5 reference-free transcript annotation

새 isoform·새 transcript 발견이 *automated annotation* 으로는 한계. 수동 큐레이션 필요. 그런데 큐레이터 인력은 한정.

### 6.6 임상 deployment의 표준화

같은 환자, 다른 실험실 → 다른 결과의 사례 흔함. CLIA·CAP 표준화 진행 중.

### 6.7 AI/foundation model

scGPT, Geneformer 등이 등장했지만 *어떤 task에서 진짜 더 나은가* 의 체계적 benchmark 부족 (cf. scEval).

---

## 7. 미래 방향

### 7.1 Single-cell multiomics

한 세포에서 *RNA + ATAC + protein* (CITE-seq + 10X Multiome 등). 자세히는 [single-cell-omics](single-cell-omics).

### 7.2 Spatial multi-omics

- Visium HD + immunofluorescence
- Stereo-seq + spatial CITE
- DBiT-seq (Yale) — multi-modal spatial.

### 7.3 Long-read scRNA-seq

PacBio MAS-seq, ONT scNanoRanger — single-cell + isoform.

### 7.4 RNA-based therapy

- siRNA: patisiran, inclisiran.
- ASO (antisense oligonucleotide): nusinersen (SMA), inotersen (TTR).
- mRNA vaccine: COVID-19 (Pfizer-BioNTech, Moderna) → 암 백신.
- RNA editing: ADAR-recruiting guide RNA.

##### 승인 RNA 치료제 상세

| 약물 | 종류 | 표적 | 적응증 | 승인 |
|---|---|---|---|---|
| **fomivirsen** | ASO | CMV IE2 | CMV 망막염 | 1998 (시장 철수) |
| **mipomersen** | ASO | APOB | familial hypercholesterolemia | 2013 |
| **nusinersen (Spinraza)** | ASO (steric block) | SMN2 intron 7 ISS-N1 | SMA | 2016 |
| **eteplirsen** | PMO ASO | DMD exon 51 skip | DMD | 2016 |
| **patisiran (Onpattro)** | siRNA + LNP | TTR (hepatocyte) | hATTR amyloidosis | 2018 |
| **givosiran (Givlaari)** | siRNA + GalNAc | ALAS1 | acute hepatic porphyria | 2019 |
| **inclisiran (Leqvio)** | siRNA + GalNAc | PCSK9 | hypercholesterolemia | 2021 (2회/년 주사) |
| **vutrisiran** | siRNA + GalNAc | TTR | hATTR | 2022 |
| **BNT162b2, mRNA-1273** | mRNA + LNP | SARS-CoV-2 spike | COVID-19 백신 | 2020 |
| **Casgevy (exa-cel)** | CRISPR + sgRNA | BCL11A enhancer | sickle cell, β-thal | 2023 |

LNP 구성: ionizable lipid (MC3, SM-102, ALC-0315) + PEG-lipid + cholesterol + helper lipid. GalNAc 결합체는 hepatocyte ASGPR 수용체로 *간 특이* delivery.

##### Cancer mRNA vaccine

- **BNT122 (autogene cevumeran)** — pancreatic ductal adenocarcinoma personalized neoantigen mRNA (Rojas 2023 *Nature*; vs adjuvant chemo, 8/16 환자에서 T cell 반응 + 재발 지연).
- **mRNA-4157 (Moderna) + pembrolizumab** — 흑색종, KEYNOTE-942 (재발 ↓ 44%).

### 7.5 Foundation model

- **scGPT, Geneformer, scFoundation, UCE** — single-cell.
- **Borzoi** — bulk RNA-seq coverage.
- **CodonBERT** — codon-level.
- 응용: zero-shot cell type, in silico perturbation.

### 7.6 Cellular reprogramming

발현 시그니처를 *모니터* 로 사용해 *desired cell state* 로 reprogramming. **Mogrify, Cell-net**, 그리고 AI 기반 후보 (BFG).

### 7.7 Aging transcriptome

장기·세포별 노화 시그니처 — **GTEx aging**, **Tabula Muris Senis**. 노화 시계의 RNA 버전.

---

## 8. 참고

### 교과서

- **Lewin's *Genes XII*** — RNA 가공·번역 챕터.
- **Krebs, Goldstein, Kilpatrick, *Lewin's CELLS*** — RNA biology.
- **Mata, *RNA biology*** — 좋은 비교적 최근 입문서.
- **Strachan & Read** — 임상 transcriptomics 부분.

### 핵심 논문·자료

- Wang et al. *Nat Rev Genet* (2009). "RNA-Seq: a revolutionary tool for transcriptomics".
- Stark et al. *Nat Rev Genet* (2019). "RNA sequencing: the teenage years".
- Tang et al. *Nat Methods* (2009). first scRNA-seq.
- Macosko et al. *Cell* (2015). Drop-seq.
- Stuart, Satija et al. *Cell* (2019). Seurat v3.
- La Manno et al. *Nature* (2018). RNA velocity.
- Dominissini et al. *Nature* (2012). m6A landscape.
- Subramanian et al. *PNAS* (2005). GSEA.

### 데이터·자원

- **GEO, ArrayExpress** — 모든 발표 RNA-seq.
- **GTEx** — 49개 정상 조직, ~17k sample.
- **TCGA / GDC** — 33 cancer types, RNA + clinical.
- **recount3** — 750k uniform-processed sample.
- **CCLE (Cancer Cell Line Encyclopedia)** — 1100+ cell line.
- **Human Cell Atlas (HCA)** — single-cell atlas.
- **Tabula Sapiens / Tabula Muris** — 다중 조직 atlas.
- **CELLxGENE** (CZI) — single-cell explorer.
- **MODOMICS** — RNA modification DB.
- **miRBase, TargetScan** — miRNA.
- **NONCODE, LNCipedia** — lncRNA.

### 사이트 내 관련 페이지

- [분자생물학 (Molecular Biology)](molecular-biology) — 전사·번역 기초
- [유전체학 (Genomics)](genomics) — DNA 측면
- [기능유전체학 (Functional Genomics)](functional-genomics) — 조절·eQTL
- [후성유전체학 (Epigenomics)](epigenomics) — 전사 조절의 chromatin 층
- [단백질체학 (Proteomics)](proteomics) — 번역 후 단계
- [단일세포체학 (Single-cell Omics)](single-cell-omics) — scRNA-seq 자세히
- [for-ai/data/transcriptomics](../for-ai/data/transcriptomics) — 도구·코드·DEG
- [for-ai/tasks/expression-analysis](../for-ai/tasks/expression-analysis)

---

*최종 갱신: 2026-06-01*
