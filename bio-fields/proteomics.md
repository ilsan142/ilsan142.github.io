---
title: 단백질체학 (Proteomics)
parent: 생물학 분야별 (Bio Fields)
nav_order: 8
---

# 단백질체학 (Proteomics)
{: .no_toc }

생명체가 어떤 단백질을 얼마나, 어떤 형태로, 누구와 함께 만들고 있는가를 종합적으로 측정하는 학문.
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

**단백질체학(Proteomics)** 은 한 시점·한 조건에서 한 생명체(또는 조직·세포·세포소기관)가
발현하고 있는 **모든 단백질의 종합(proteome)** 을 측정·분석하는 학문이다. "단백질의 종합" 에는
다음이 포함된다.

- **어떤 단백질이 존재하는가** — identification, 카탈로그
- **얼마나 존재하는가** — quantification, 절대량 / 상대량
- **어떤 형태로 존재하는가** — proteoform (변형, splicing isoform, 절단)
- **누구와 같이 있는가** — interactome, 복합체
- **어디에 있는가** — 세포 내 국재(subcellular localization)
- **얼마나 오래 있는가** — turnover, 반감기
- **언제 변하는가** — 시간 분해(temporal) proteomics

이름은 1994년 호주의 박사과정 학생 Marc Wilkins가 "PROTEin complement expressed by a
genOME" 의 약어로 만들었다고 한다(*Wilkins et al. 1996*). 즉 "유전체가 만들어내는 단백질의
보충물 전체" 라는 의미. genome에 대응하는 proteome.

### 1-2. 왜 별도 학문인가 — 전사체학(Transcriptomics)과 겹치지 않는 이유

같은 세포의 mRNA 양과 단백질 양은 **상관계수가 보통 0.4–0.6** 에 그친다(Vogel & Marcotte
2012, Liu et al. 2016). 즉 RNA-seq을 아무리 잘 해도 단백질의 절반밖에 못 본다.

```
mRNA 양 ┌────── 번역(translation) 효율 ─────┐ 단백질 합성률
        │                                  │
        │     ribosome 점유, codon 사용,    │
        │     5' UTR 구조, IRES, uORF...    │
        └──────────────────────────────────┘
        ┌────── 단백질 분해율 (degradation) ───┐
        │                                    │
        │     ubiquitin-proteasome, autophagy │
        │     반감기 minute ~ year 차이       │
        └────────────────────────────────────┘

                                        → 단백질 정상 상태(steady-state) 양
```

mRNA와 단백질의 불일치는 다음 요인 때문이다.

- **번역 효율의 차이** — 어떤 mRNA는 ribosome이 자주 들르고 어떤 건 거의 무시된다.
- **단백질 반감기의 차이** — 히스톤은 며칠 가는데 일부 전사인자는 수 분.
- **PTM(post-translational modification)** — 같은 단백질이라도 phospho/methyl/acetyl
  형태에 따라 활성이 완전 달라진다. RNA만 보면 보이지 않는다.
- **국재(localization)** — 핵 안의 NF-κB vs 세포질 NF-κB는 기능이 정반대.
- **단백질 간 결합** — 단독 단백질과 복합체 안의 단백질은 다른 분자다.

따라서 "표현형(phenotype)에 가장 가까운" 분자 측정은 사실 transcriptome이 아니라
**proteome** 이다. 그래서 신약·biomarker·임상 진단에서 proteomics의 결과가 가장
"행동"에 가까운 것으로 평가된다.

### 1-3. 도전 — 왜 transcriptomics만큼 표준화되지 못했나

| 차원 | RNA-seq | Proteomics |
|---|---|---|
| 분자 종류 | 4 종류 nucleotide × 4 위치 | 20 종류 아미노산 × proteoform |
| 증폭 | PCR로 무한 가능 | **불가능** (단백질 복제 효소 없음) |
| Dynamic range | 약 10⁵ | **10¹⁰** (혈장 albumin vs 사이토카인) |
| 표준 시약 | dNTP, polymerase | trypsin, 표지 시약(TMT), 표준 펩타이드 |
| 데이터 표현 | 시퀀스 정렬 | spectrum → peptide 검색 |
| 절대 정량 | TPM 정도면 충분 | 표지 정량 또는 LFQ — 어렵다 |
| 단일세포 | 10x로 routine | SCoPE-MS — 여전히 도전 |

특히 **증폭 불가 + dynamic range 10¹⁰** 두 가지가 proteomics를 어렵게 만드는 본질적인
이유다. 혈청(serum) 에서 가장 풍부한 단백질 20종이 전체 질량의 99%를 차지하고, 나머지
20,000+ 단백질이 1%를 나눠 가진다. 이 상태에서 1% 안의 어떤 단백질이 두 배 달라졌는지를
재는 일이다.

### 1-4. 인접 학문과의 관계

```
                  ┌── Genomics ── what genes exist
                  │
DNA ── 전사 ──> mRNA  ── Transcriptomics ── which RNA, how much
                  │
                  └── 번역 + folding + PTM ──> Protein  ← Proteomics
                                                  │
                                                  ├── Structural biology (3D 좌표)
                                                  ├── Interactomics (binding)
                                                  └── 효소 활성 → Metabolomics
```

Proteomics는 위쪽에서는 genomics·transcriptomics와, 아래쪽에서는 structural biology·
metabolomics와 직접 닿는다. **"중심 학문" 이라기보단 "경계의 학문"** 이라는 표현이 어울린다.

---

## 2. 역사와 이정표

### 2-1. 2D-PAGE 시대 (1975–1995)

- **1975** — O'Farrell, Klose: **2-dimensional polyacrylamide gel electrophoresis
  (2D-PAGE)**. 1차원은 isoelectric focusing(pI), 2차원은 SDS-PAGE(분자량). 한 gel에
  ~2000 spot. 단백질체학의 진정한 시작.
- **1989** — Fenn: **ESI (Electrospray Ionization)** — 액상의 큰 분자를 부드럽게
  이온화. 1989년 시연, 2002 노벨화학상.
- **1985** — Tanaka, Karas/Hillenkamp: **MALDI (Matrix-Assisted Laser
  Desorption/Ionization)** — laser로 행렬에 묻힌 큰 분자를 이온화. 단일 단백질에
  유리.
- **1993** — peptide mass fingerprinting — 2D-PAGE의 spot을 떼어 trypsin으로 자르고
  mass spec으로 peptide 질량을 측정 후 데이터베이스 검색.

이 시기 proteomics는 사실상 "**gel의 spot 하나하나가 무엇인지 알아내는 학문**" 이었다.
gel 의 한계(재현성 낮음, 막단백질·매우 산성/염기성 단백질 검출 어려움) 가 곧 분야의 한계.

### 2-2. Shotgun proteomics 시대 (1999–2010)

- **1999** — John Yates III: **MudPIT (Multidimensional Protein Identification
  Technology)** — gel 없이 단백질을 전부 trypsin으로 자른 뒤 2차원 액체크로마토그래피로
  분리 + tandem MS 로 식별. "**shotgun proteomics**" 의 시작.
- **2001** — SEQUEST(*Eng et al. 1994*), Mascot(*Perkins et al. 1999*) — MS² spectrum과
  in silico digested peptide library를 매칭하는 검색 엔진 보급.
- **2002** — Aebersold lab의 ICAT (isotope-coded affinity tag) — 화학 표지를 통한 정량.
- **2003** — Olsen, Mann lab: **SILAC** (stable isotope labeling by amino acids in
  cell culture) — 세포 배양 단계에서 ¹³C-Lys/Arg을 먹여 metabolic labeling.
- **2004** — **iTRAQ** (4-plex, 후에 8-plex) — Applied Biosystems.
- **2007–2008** — **TMT** (Tandem Mass Tag, 처음 6-plex, 이후 11-plex, 16-plex, 18-plex
  까지). amine 반응성 등질량 표지로 한 번에 여러 sample을 측정.

이 시기 단백질 식별 깊이는 한 sample당 ~2000개에서 ~5000개로 늘었다. 그러나 정량은
여전히 "**상대** 정량 — 두 조건의 비"가 한계.

### 2-3. Orbitrap / 고분해능 시대 (2005–2015)

- **2005** — Makarov / Thermo: **Orbitrap mass analyzer** 상용화. 고분해능
  (R > 100,000), 정확도 ppm 단위. peptide 식별의 정확도가 폭증.
- **2008** — **Q-Exactive** (Thermo) — quadrupole + Orbitrap. 사실상 단백질체학
  표준 기기로 자리 잡음.
- **2008** — Mann lab: 효모 단백질체 거의 완성("complete proteome") 보고.
- **2014** — **draft human proteome** — Pandey lab(*Kim et al. Nature 2014*),
  Kuster lab(*Wilhelm et al. Nature 2014*) 동시 출판. 인간 단백질 ~85% 검출.

### 2-4. DIA / 데이터 독립 시대 (2012–현재)

- **2012** — Aebersold, Reiter, Tate: **SWATH-MS** — DIA(Data-Independent
  Acquisition)의 본격 시연.
- **2017** — **MaxQuant** (Cox & Mann, Max Planck) — DDA proteomics의 표준 무료 도구.
- **2020** — Demichev, Ralser: **DIA-NN** — 신경망 기반 spectral library 검색. DIA의
  민감도·재현성을 DDA 수준으로 끌어올림. 빠르게 표준으로 자리잡음.
- **2022** — Bruker timsTOF + DIA-PASEF — ion mobility를 추가한 4D proteomics
  (m/z + intensity + retention time + ion mobility). 단일세포 proteomics 실용화.

### 2-5. 단일세포·공간 시대 (2018–현재)

- **2018** — Slavov lab의 **SCoPE-MS** — TMT carrier proteome으로 단일세포의 단백질
  ~1000개 검출.
- **2020** — **SCoPE2**, plexDIA, T-SCP — 단일세포 단백질체학의 정착.
- **2024** — **MS imaging**(MALDI-TOF, DESI) 의 발전 + AI 통합으로 **공간
  proteomics** 확장. CODEX, MIBI 등 multiplexed imaging이 같이 부상.

### 2-6. AI / DL 시대 (2017–현재)

- **2017** — Mann lab: **DeepNovo** — RNN 기반 de novo peptide sequencing.
- **2019** — Kuster lab: **Prosit** — peptide fragment intensity / retention time
  예측 신경망. 검색의 rescoring에 활용.
- **2022** — **Casanovo** — Transformer 기반 de novo peptide sequencing, SOTA.
- **2023** — **MS²Rescore**, **MSBooster** — DL rescoring의 표준화.
- **2024** — DIA-NN + GPU + foundation model 결합 — DIA throughput이 시간당 수십 sample.

---

## 3. 핵심 개념

### 3-1. Proteoform — 단백질의 "분자종"

같은 유전자에서 나오는 단백질이 **하나가 아닌 점**이 단백질체학의 핵심 어려움이다.
2013년 Smith·Kelleher가 도입한 **proteoform** 개념은 다음을 모두 한 단위로 본다.

```
유전자 (한 locus)
   │
   ├── 전사 변이체 (alternative splicing): exon 조합 차이
   │       │
   │       ├── isoform A (canonical)
   │       ├── isoform B (exon 5 skip)
   │       └── isoform C (intron retention)
   │
   ├── 번역 시작점 변이 (alternative TIS, uORF)
   │
   ├── 단백질 절단 (proteolytic cleavage): signal peptide, propeptide
   │
   └── 후번역 변형 (PTM)
           │
           ├── phosphorylation (Ser/Thr/Tyr-P)
           ├── ubiquitination (Lys-Ub, K48/K63/...)
           ├── methylation (mono/di/tri)
           ├── acetylation, glycosylation, ...
           └── 조합 ─── proteoform 폭발 ───>
```

인간 유전자 ~20,000개에서 estimated proteoform 수는 보통 **~100만 개** 로 추정된다
(*Smith et al. 2013*; 정확한 수는 측정 한계에 의해 미정). 즉 한 유전자가 평균 50종의
분자 형태로 존재한다.

이게 단순한 통계가 아니라 기능적으로 중요한 이유는,

- **H3K4me3** vs **H3K27me3** — 같은 히스톤 H3의 다른 잔기 변형이 발현 활성화 / 억제로
  정반대 신호.
- **p53 K382 acetyl** vs **K382 methyl** — DNA 결합 활성이 완전히 다름.
- **EGFR phospho-Y1068** — 활성, **phospho-Y1173** — 다른 신호 경로.

같은 "EGFR" 이라도 PTM이 다르면 다른 분자다.

### 3-2. Bottom-up vs Top-down

| 차원 | Bottom-up | Top-down |
|---|---|---|
| 입력 단위 | trypsin으로 자른 peptide | 자르지 않은 intact protein |
| 측정 단위 | peptide → 단백질 추론 | 단백질 그대로 |
| 장점 | 민감도 ↑, 표준화 됨 | proteoform 직접 관찰 |
| 단점 | proteoform 정보 손실 | 큰 분자·복합체 어려움, 분해능 부족 |
| 도구 | MaxQuant, FragPipe, DIA-NN | ProSight, TopPIC, MASH |
| 비중 (2026) | ~95% | ~5% |

대부분의 proteomics 논문은 bottom-up 이다. peptide는 작아서 MS에서 안정적이고 신호가
강하다. 그러나 한 단백질에서 검출되는 peptide는 평균 5–15개에 그치고, 이들이 어느
proteoform에서 왔는지는 잃어버린다.

**Top-down** 은 단백질 통째로 MS에 넣어 isoform·PTM을 직접 관찰하지만, 50 kDa 이상이
되면 fragmentation이 어려워 단백질체 규모로 확장이 곤란하다.

### 3-3. 동적 범위(Dynamic Range)

혈장(human plasma)의 단백질 농도 분포:

```
Albumin            40 mg/mL          ←──── 가장 풍부
Immunoglobulin     10 mg/mL
Transferrin         3 mg/mL
...
Troponin (정상)     1 pg/mL          ←──── 심근경색 biomarker
                        │
                        └── albumin과 4×10¹⁰배 차이
```

이걸 한 측정에 다 잡으려면 dynamic range 10¹⁰ 이 필요하다. 현재 어떤 단일 MS 실행도
10⁵–10⁶ 이 한계. 그래서 **depletion**(top abundant protein 제거 column),
**fractionation**(SCX, basic pH reverse phase 등 다단계 분리), **enrichment**(target
PTM 농축) 등 sample prep 이 결정적이다.

```
혈장 100 µL
   │
   ├── Albumin/IgG depletion (top 14 단백질 제거)
   │
   ├── 단백질 → peptide (trypsin)
   │
   ├── 고pH RP 분획 → 24 fraction
   │
   ├── 각 fraction → LC-MS/MS 90분
   │
   └── 총 측정 시간 ~36시간 → ~5000 단백질
```

DIA + Orbitrap Astral / timsTOF Ultra의 2024년 기준으론 **단일 30분 run에 8000+ 단백질**
까지 검출 가능해졌다. 분야 발전이 빠른 부분.

---

## 4. 세부 영역

### 4-1. Discovery proteomics

일단 **무엇이 변하는지 알아보는 것**. 가설 없이 가능한 한 많은 단백질을 식별·정량.

- 입력: 환자 sample(질병 vs 정상), 처리 시점(약물 전후), 세포주 두 종 등.
- 출력: ~5000–10000 단백질의 fold change + p-value.
- 도구: MaxQuant, FragPipe, DIA-NN.
- 후속 분석: GSEA, STRING network, pathway enrichment.

### 4-2. Targeted proteomics

알려진 단백질·peptide를 **반복적·정확하게 정량**. 임상에 가장 가깝다.

- **SRM/MRM** (Selected/Multiple Reaction Monitoring) — triple quadrupole로 특정
  peptide의 특정 fragment만 측정. 매우 민감, 매우 정확.
- **PRM** (Parallel Reaction Monitoring) — Q-Exactive 위에서 SRM과 비슷한 일을.
- **MS-MRM 표준 패널** — CPTAC, NCI-CPTAC 등에서 임상 변환 시도.
- 도구: **Skyline** (MacCoss lab, UW, 무료, 표준).

```
SRM 측정 원리:
  precursor m/z (Q1) → fragmentation (Q2) → fragment m/z (Q3)
  특정 (Q1, Q3) 쌍 = "transition"
  한 peptide당 3–5 transition을 동시 모니터
```

### 4-3. PTM proteomics

#### 4-3-1. Phosphoproteomics

가장 성숙. ~50,000 phospho-site가 PhosphoSitePlus에 등록.

- **농축(enrichment)** — TiO₂, IMAC(immobilized metal affinity chromatography, Fe³⁺
  또는 Ti⁴⁺), TMT 표지 + phospho enrichment.
- **검색 도구** — MaxQuant, FragPipe(PTM-Shepherd), Spectronaut.
- **응용** — 신호전달(signaling) cascade 매핑, 약물 표적 검증.

#### 4-3-2. Ubiquitinomics

- **di-Gly enrichment** — ubiquitin이 trypsin으로 잘리면 ubiquitin의 마지막 2 잔기
  (Gly-Gly)가 표적 Lys에 남는다. anti-K-ε-GG 항체로 농축.
- 도전: ubiquitin과 NEDD8, ISG15가 같은 di-Gly motif를 남겨 구분 어려움. 화학적
  trapping 필요.

#### 4-3-3. Glycoproteomics

- **N-linked** (Asn-X-Ser/Thr motif) — 가장 흔함.
- **O-linked** — Ser/Thr에 GalNAc 또는 GlcNAc.
- 도전: glycan 자체가 분지(branched)된 polymer라 PTM 자체가 한 sequence가 아닌
  "구조". 도구: pGlyco, GlycoPAT, MSFragger-Glyco.

#### 4-3-4. 기타

- Acetylation — K-Ac, anti-acetyl-Lys 항체로 농축.
- Methylation — K-me1/2/3, R-me1/2.
- SUMOylation, ADP-ribosylation, ...

PTM proteomics 의 보편적 어려움은 **localization** — peptide의 어느 잔기가 변형되었는지
확정하는 일이다. Ascore, PTM-Shepherd, ptmRS 같은 통계가 사용된다.

### 4-4. Interactomics — 단백질-단백질 상호작용

#### 4-4-1. 측정 방법

| 방법 | 원리 | 장점 | 한계 |
|---|---|---|---|
| **Y2H** (yeast two-hybrid) | binding이 있으면 효모 reporter 활성 | 대규모 가능 | 효모 안, false +/− 많음 |
| **AP-MS** | bait를 항체/태그로 끌어와 결합 partner를 MS로 동정 | 생리적 조건 | wash 중 약한 상호작용 손실 |
| **BioID / TurboID** | bait에 promiscuous biotin ligase 융합 → 근접 단백질에 biotin 표지 | 약한·일시적 상호작용 잡음 | 근접(<10 nm) 이지 직접 결합 아님 |
| **APEX2** | peroxidase 융합 → biotin-phenol radical로 표지 | 시간 분해능 ↑ (1분) | H₂O₂ 사용, 약간 perturbative |
| **XL-MS** (cross-linking MS) | DSSO, DSBU 등 cross-linker로 lysine 쌍 묶기 | 거리 제약 정보 | 식별 어려움, false rate |

#### 4-4-2. 데이터베이스

- **BioGRID** — 큐레이션된 PPI (Y2H + AP-MS).
- **IntAct** — EBI, manual curation.
- **STRING** — computed + curated, 노드 간 confidence score.
- **HuRI** — Human Reference Interactome (Vidal lab, 2020).
- **OpenCell** — Allen Institute, 위치 + 상호작용 통합.

#### 4-4-3. 한계

PPI 데이터는 **방향성·정량성·시점성** 이 없다. "A가 B와 binding 한다" 이상으로 가려면
다른 방법(kinetics, structural biology) 이 필요. 또 reproducibility가 낮아서, 두 다른
실험실의 같은 단백질 interactome 겹침이 ~30%에 그치는 경우가 흔하다.

### 4-5. 단백질 분해(Protein Turnover)

단백질의 반감기는 분(min) 부터 년(year) 까지 분포한다. 이를 측정하는 방법:

- **Pulse-chase SILAC** — heavy SILAC media에서 light로 바꾼 뒤 시간별로 측정. heavy
  peak의 감소 = 분해, light의 증가 = 합성.
- **TMT temporal** — 시간 시리즈를 TMT로 multiplex.
- **AHA labeling** — methionine 유사체로 새로 합성된 단백질만 표지.

조직별·세포타입별 turnover 지도는 점차 정착하는 분야(Mathieson et al. 2018, Schwanhausser
et al. 2011).

### 4-6. Structural proteomics

#### 4-6-1. HDX-MS (Hydrogen-Deuterium Exchange)

단백질을 D₂O에 담그면 표면 아미드의 H가 D로 교환된다. 시간별 MS로 어느 부위가 빨리/늦게
교환되는지 → 단백질 표면(노출) vs 코어(매장)·dynamics 정보. 신약·항체 epitope mapping의
표준.

#### 4-6-2. Native MS

비-변성 조건에서 복합체 그대로 ESI 이온화. 큰 복합체(>1 MDa)의 stoichiometry,
subunit 조성 측정. ribosome, GroEL, virus capsid 연구에 사용.

#### 4-6-3. Crosslinking MS

위에서 다뤘듯이 cross-linker로 가까운 잔기 쌍을 묶은 후 MS. 30 Å 이내의 거리 제약이
나와 AlphaFold-Multimer / RoseTTAFold All-Atom의 docking을 가이드.

### 4-7. 항체 기반·affinity proteomics

MS 대신 항체·aptamer로 정량.

| 플랫폼 | 원리 | multiplexing | 강·약 |
|---|---|---|---|
| **ELISA** | 항체 sandwich | 1 (단일) | 임상 표준, 절대량 |
| **Luminex** | 항체-coated 비드 + flow | ~50 | 다중, 빠름 |
| **Olink** | proximity extension assay (PEA) — 두 항체가 가까이 binding 시에만 PCR 증폭 | **~3000** (Olink Explore) | 매우 민감, 혈장 적합 |
| **SOMAscan** | aptamer (single-stranded DNA) + array | **~7000** | aptamer specificity 논란 |
| **RPPA** (reverse phase protein array) | sample을 array에 점적, 항체로 검출 | ~300 | 임상 코호트 |
| **CyTOF** | metal-tagged 항체, mass cytometry | ~50 | 단일세포 |
| **CODEX / MIBI / IMC** | iterative cycling, metal/oligo tag | ~50–100 | spatial, 조직 |

**Olink** 와 **SOMAscan** 은 2020년대 임상 proteomics의 게임체인저. UK Biobank가 2023년
Olink 3000-plex 패널을 50,000 명에 적용해 거대 코호트 형성.

### 4-8. 단일세포 proteomics

| 방법 | 검출 단백질 / 세포 | 비고 |
|---|---|---|
| **SCoPE-MS / SCoPE2** | ~1000 | TMT carrier로 신호 증폭 |
| **plexDIA** | ~1500 | mTRAQ + DIA |
| **T-SCP** (Truncated Single-Cell Proteomics) | ~3000 | EvoSep + timsTOF SCP |
| **CyTOF / mass cytometry** | ~50 (선택된) | flow의 단백질판 |
| **CODEX / MIBI** | ~50 | 조직, 공간 정보 포함 |

scRNA-seq의 ~10,000 유전자에 비하면 양으로는 적지만, **단백질이 phenotype에 더
가깝기에** 발견되는 사실의 비중은 크다. 단일세포 proteomics는 2026년 현재 가장
빠르게 발전 중인 분야 중 하나.

### 4-9. 임상 proteomics — biomarker 발굴

미국 NCI의 **CPTAC** (Clinical Proteomic Tumor Analysis Consortium, 2011~)이 표준.
proteogenomics — genome + transcriptome + proteome + phosphoproteome 통합.

**Biomarker 개발 단계** (FDA 분류):

```
Phase 1: Discovery        — untargeted MS, 수십 sample, ~수천 후보
Phase 2: Qualification    — 의미 있는 후보 선별, ~수백 sample
Phase 3: Verification     — MRM/PRM으로 ~수백 sample 검증
Phase 4: Validation       — 큰 코호트(수천), 표준 assay
Phase 5: Clinical assay   — ELISA 또는 LC-MS 임상 도입
```

대부분 discovery에서 멈춘다. 임상까지 갈 확률 < 1%. 그러나 **PSA**(전립선암), **CA125**
(난소암), **troponin**(심근경색), **BNP**(심부전) 등 임상에 정착한 것도 있다.

---

## 5. 주요 연구 방법

### 5-1. 질량분석(Mass Spectrometry, MS) — 원리

MS는 세 부분으로 나뉜다.

```
[Sample] → [Ionization] → [Mass analyzer] → [Detector]
                                │
                                └── m/z (mass-to-charge ratio) 측정
```

#### 5-1-1. Ionization

| 기법 | 적합한 분자 | 원리 |
|---|---|---|
| **ESI** (Electrospray Ionization) | 펩타이드·단백질 (액상에서) | 용액을 high voltage 바늘에서 분사 → 작은 droplet → 용매 증발 → 다중 charged ion |
| **MALDI** | 단백질 (고체 표면) | 행렬(matrix)에 묻혀 laser 조사 → 1+ charged ion |
| **APCI** | 작은 분자 | metabolomics에서 더 흔함 |

ESI는 multiply charged ions ([M+nH]ⁿ⁺)이 생성되어 큰 분자도 (m/z 범위 안에) 잡힌다.
이 때문에 단백질체학에선 ESI가 주류.

#### 5-1-2. Mass analyzer — m/z를 어떻게 측정하나

| Analyzer | 원리 | 분해능 R | 정확도 |
|---|---|---|---|
| **Quadrupole (Q)** | 사극 RF field로 m/z 필터 | ~1000 | 단순, 빠름, MS²의 Q1 |
| **TOF** (Time-of-flight) | 일정 운동에너지 부여 후 비행 시간 측정 | ~10,000–60,000 | MALDI-TOF, timsTOF |
| **Orbitrap** | 중심 spindle 주위 ion이 진동 → image current FT | **~100,000–500,000** | 표준 고분해능, ppm 정확 |
| **FT-ICR** | 자석 안에서 cyclotron 운동 | **>1,000,000** | 최고 분해능, 비싸고 느림 |
| **Ion trap** | 3D/linear trap 안에 ion 가둠 | ~5000 | MS², MSⁿ에 강함 |

#### 5-1-3. MS¹ vs MS²

```
MS¹ (precursor scan):
  [전체 peptide ion의 m/z spectrum 측정]
                     │
                     └── 가장 강한 peak 선택
                                  │
                                  ▼
MS² (fragment scan):
  [선택된 peptide을 충돌(CID/HCD/ETD)로 쪼개기]
                     │
                     └── fragment ion의 m/z spectrum
                                  │
                                  └── peptide 시퀀스 추론
```

**Fragmentation 모드**:

- **CID** (Collision-Induced Dissociation) — Ar 가스와 충돌, b/y ion 생성. 가장 흔함.
- **HCD** (Higher-energy Collisional Dissociation) — Orbitrap에서 표준, b/y ion +
  immonium ion.
- **ETD** (Electron Transfer Dissociation) — c/z ion. PTM(특히 phospho) 보존에 유리.
- **EThcD** — ETD + HCD 결합. PTM proteomics의 표준.

### 5-2. DDA vs DIA

#### 5-2-1. DDA (Data-Dependent Acquisition)

```
MS¹ scan (전체) → top N(예: 20) 가장 강한 peak 선택
                          │
                          └── 각각 isolation + fragmentation → MS² spectrum

장점: 단순, 검색 표준
단점: 약한 peak이 미스 → run마다 다른 peptide 선택(stochastic)
       즉 재현성 ↓
```

#### 5-2-2. DIA (Data-Independent Acquisition)

```
MS¹ scan
   │
   └── 전체 m/z 범위를 일정 폭(예: 20 Th)으로 슬라이스
              │
              └── 각 슬라이스 전체를 한꺼번에 fragmentation → MS² spectrum
                          │
                          └── spectral library로 deconvolution

장점: 모든 m/z 잡음 → 재현성 ↑, 정량 ↑
단점: spectrum이 chimeric (여러 peptide 섞임) → deconvolution이 핵심
```

DIA-NN (2020-) 이 신경망 기반 deconvolution으로 DIA를 표준으로 만들었다. 2026년 현재
정량 proteomics의 90%가 DIA로 옮겨가는 중.

### 5-3. 정량 방법

#### 5-3-1. Label-free quantification (LFQ)

표지 없이 두 sample을 따로 측정한 뒤 정량 비교. MaxQuant의 LFQ 알고리즘이 표준.

- 장점: 추가 시약 불필요, 비용 ↓
- 단점: technical variance ↑, 정량 정확도 ↓ (CV ~20%)

#### 5-3-2. SILAC (Stable Isotope Labeling by Amino acids in Cell culture)

세포 배양 단계에서 ¹³C-Lys / ¹³C-Arg 동위원소 amino acid를 먹임. 두 sample (light vs
heavy) 을 섞은 뒤 한 번에 측정 → MS¹에서 peak 쌍의 비율로 정량.

- 장점: 정량 정확도 매우 ↑ (CV <10%)
- 단점: 세포배양에 한정, 두 조건만 (3-plex가 한계), 임상 sample 적용 불가

#### 5-3-3. TMT (Tandem Mass Tag)

화학 표지. 각 sample을 다른 TMT 시약(같은 질량, 다른 reporter ion)으로 표지 → 섞어서
측정. MS²에서 reporter ion peak(126, 127, 128, ... Da)의 강도로 정량.

```
TMT 11-plex 또는 18-plex (TMTpro)
   │
   ├── sample 1 → TMT-126
   ├── sample 2 → TMT-127
   ├── sample 3 → TMT-128
   ├── ...
   └── sample 18 → TMT-134
              │
              └── 모두 섞어 한 번에 LC-MS/MS
                       │
                       └── MS² spectrum의 reporter ion 강도로 정량
```

- 장점: high multiplex, 정량 정확
- 단점: ratio compression(낮은 ratio가 1로 수렴) 문제 — SPS-MS³(synchronous precursor
  selection) 로 완화.

#### 5-3-4. DIA-LFQ

DIA + label-free. **DIA-NN**, **Spectronaut** (Biognosys 상용). 2026년 표준.

### 5-4. 도구 — 검색·정량 소프트웨어

| 도구 | 검색 방식 | 정량 | 비용 |
|---|---|---|---|
| **MaxQuant** | DDA, Andromeda 검색 | LFQ, SILAC, TMT | 무료 |
| **FragPipe** + **MSFragger** | DDA + open search | LFQ, TMT, DIA | 무료 |
| **DIA-NN** | DIA, 신경망 기반 | LFQ, plexDIA | 무료 |
| **Spectronaut** | DIA | 모두 | 상용 (Biognosys) |
| **Proteome Discoverer** | DDA + DIA | 모두 | 상용 (Thermo) |
| **Skyline** | targeted (SRM/PRM) | 절대 정량 | 무료 (MacCoss lab) |
| **Mascot** | DDA, 시초 검색 엔진 | 제한적 | 상용 (Matrix Science) |

#### 5-4-1. MaxQuant — 한 시대의 표준

Jürgen Cox & Matthias Mann (Max Planck Institute of Biochemistry) 의 결과.
2008년 첫 출판 이후 100,000+ 인용. Andromeda 검색 엔진 + LFQ + match-between-runs 기능.
무료지만 Windows 전용(.NET 의존)이 오랜 단점이었음. 최근 Linux 포팅 진행 중.

#### 5-4-2. FragPipe + MSFragger — fragment-ion indexing의 혁명

Nesvizhskii lab (UMich). MSFragger는 **fragment-ion indexing**이라는 알고리즘으로
MaxQuant보다 10–100배 빠르다. open search (modification mass를 사전에 모르고 검색) 가
표준화되어 새로운 PTM 발견에 강하다.

#### 5-4-3. DIA-NN — 신경망 기반

Vadim Demichev (Charité, Ralser lab). 2020년 출판. spectrum-spectrum matching에 RNN을
도입해 DIA의 정량·식별을 크게 개선. 2026년 현재 DIA proteomics의 사실상 표준.

### 5-5. AI in proteomics

#### 5-5-1. De novo peptide sequencing

데이터베이스 없이 MS² spectrum만으로 peptide 시퀀스를 출력.

| 모델 | 출시 | 아키텍처 |
|---|---|---|
| **DeepNovo** | 2017 | RNN |
| **PointNovo** | 2021 | Transformer |
| **Casanovo** | 2022 | Transformer encoder-decoder |
| **InstaNovo** | 2024 | Transformer + diffusion |

응용: 항체 시퀀싱 (특히 비-인간), metaproteomics, 신종 단백질.

#### 5-5-2. Spectrum / RT 예측

- **Prosit** (Wilhelm/Kuster 2019) — peptide → MS² fragment intensity, RT 예측.
- **DeepRT** — retention time 예측.
- **DeepMass:Prism** — Mann lab.
- **AlphaPeptDeep** (Mann lab, 2022) — 통합 framework.

이 예측들은 **search rescoring** 에 사용된다. 실험 spectrum과 예측 spectrum의 유사도가
PSM의 confidence를 보완.

#### 5-5-3. Rescoring

- **Percolator** (2007–) — SVM 기반 PSM rescoring. 전통적인 표준.
- **MS²Rescore** (2019–) — Prosit 등 DL 예측을 feature로 추가.
- **MSBooster** (2023) — FragPipe 안에서.

#### 5-5-4. 새 방향 — DL 직접 식별

- **Casanovo + DIA-NN** 조합 — de novo + library 통합.
- **PepNet** — graph neural network on spectrum.
- 2024–2025: spectrum foundation model 시도 (대규모 사전학습 + downstream task).

---

## 6. 현재 미해결 문제

### 6-1. Dark proteome — 검출되지 않는 단백질

인간 단백질의 ~10%는 어떤 MS 실험에서도 잘 검출되지 않는다. 이유:

- **막단백질**(membrane protein) — trypsin 자리 부족, 소수성으로 LC에서 elution 어려움.
- **매우 짧은 단백질**(<50 aa, **microprotein / sORF**) — trypsin 후 peptide가 1–2개에
  그쳐 식별 불가.
- **매우 산성/염기성**(pI 극단) — IEF에서 한쪽 끝으로 몰림.
- **극저 발현**(<10 copies/cell).

새 단백질 발견의 frontier. Ribo-seq + proteomics 통합으로 sORF microprotein이 2020년대에
대거 발견됨.

### 6-2. Proteoform 분해능

bottom-up 으로는 proteoform을 직접 보지 못한다. top-down은 50 kDa 위로 어렵다. 그
중간을 메우는 방법(middle-down, native MS, 단일분자 protein sequencing)이 개발 중.

**Quantum-Si**, **Nautilus Biotech**, **Erisyon** 같은 회사들이 **단일분자 단백질
시퀀싱**을 추진 중. 만약 성공한다면 proteomics는 다시 한 번 혁명을 맞을 것.

### 6-3. 정량의 절대값

대부분 정량은 **상대** 정량(A/B ratio). 절대 정량(copy / cell)은 표준 peptide spike-in
(AQUA, QconCAT) 또는 intensity-based absolute quantification (iBAQ) 정도. 두 방법의
일치도가 낮음. "이 단백질이 한 세포에 정확히 몇 개 있나?"가 여전히 합의 안 됨.

### 6-4. 단일세포 proteomics의 깊이

scRNA-seq이 ~10,000 유전자를 잡는데, 단일세포 proteomics는 ~1000–3000. 5–10배의 격차.
주된 이유는 **증폭 불가** — 한 세포의 단백질 절대량이 너무 작음. 광학 단일분자 검출 등
새 기술이 필요.

### 6-5. PTM cross-talk

같은 단백질의 여러 PTM이 동시에 있을 때 기능이 단순 합이 아니다. **histone code** 가
대표 예: H3K9me3 + H3S10ph 조합이 K9me3 단독과 다른 신호. bottom-up은 다른 peptide에
나오는 PTM 조합 정보를 잃는다.

### 6-6. 임상 변환의 깊은 골

연간 proteomics 논문은 수천 편이지만, 임상 assay로 정착한 biomarker는 손가락에 꼽힌다.
- 검출 한계의 dynamic range
- 재현성·표준화 부족
- 항체-기반 ELISA로의 변환 실패율
- regulatory hurdle

OLink·SOMAscan의 부상으로 새로운 시도가 진행 중이지만, "MS biomarker → ELISA 임상"의
변환은 여전히 불확실.

---

## 7. 미래 방향

### 7-1. Foundation models for proteomics

- **AlphaPeptDeep** (Mann 2022) — peptide의 MS², RT, CCS(collision cross section) 등을
  통합 예측하는 transformer.
- **PeptideBERT**, **MS-BERT** 등 — spectrum/peptide의 사전학습 표현.
- 2025–2026: ESM-2/3 같은 단백질 LM과 MS data를 통합한 foundation model 시도.

### 7-2. 단일분자 단백질 시퀀싱

- **Quantum-Si** — Edman degradation 변형 + 형광.
- **Nautilus** — 단일분자 affinity reagent cycling.
- **Erisyon** (formerly Encodia) — peptide의 fluorosequencing.
- **Oxford Nanopore** — protein nanopore (ProteinNano Project, 2024–).

성공 시 dynamic range·민감도·proteoform 분해능 모두 quantum leap. 2030년 전후가 전망.

### 7-3. Spatial proteomics

CODEX, MIBI, IMC, CyCIF 등 multiplexed imaging이 ~50 단백질의 조직 내 분포를 측정.
2024–2026년에 **공간 + 단일세포 + multi-omics 통합**이 주제. Human Cell Atlas의 단백질
파트로.

### 7-4. 임상 cohort scale-up

- **UK Biobank Olink** — 50,000명 × 3000 단백질.
- **deCODE / UK BB / FinnGen** — proteome × genome 결합 → pQTL.
- **All of Us** (NIH) — 100만 명 코호트, proteomics 도입 계획.

대규모 pQTL이 신약 표적 검증의 표준 도구로 부상.

### 7-5. AI agent for MS analysis

Spectrum 해석, 검색 파라미터 튜닝, FDR 조정, 결과 해석까지 자동화하는 LLM agent. 2024
부터 시도(MSAgent, AutoMS 등). 도메인 지식의 양이 LLM이 학습하기 좋은 형태가 아니어서
아직 초기.

### 7-6. Top-down의 scale-up

Northwestern Kelleher lab, FT-ICR 의 발전과 21T FT-ICR 등장으로 top-down의 mass
범위·throughput이 점차 늘어남. proteoform-resolved 단백질체 측정의 야망.

---

## 8. 참고

### 8-1. 교과서

- **Liebler, *Introduction to Proteomics: Tools for the New Biology*** (2002) — 입문
  표준.
- **Aebersold & Mann, "Mass-spectrometric exploration of proteome structure and
  function"** *Nature* 537, 347 (2016) — 분야 리뷰의 표준.
- **Macklin et al., *Mass Spectrometry-Based Proteomics*** (Cold Spring Harbor
  Perspectives, 2020).
- **Mann, Hendrickson, Pandey, "Analysis of proteins and proteomes by mass
  spectrometry"** *Annu Rev Biochem* 70 (2001) — 클래식.

### 8-2. 데이터·도구 자원

| 자원 | 무엇 |
|---|---|
| **UniProt** | 단백질 시퀀스·기능 어노테이션 표준 |
| **PRIDE** (EBI) | proteomics raw + processed data 저장소 |
| **MassIVE** (UCSD) | 미국 mass spec 저장소 |
| **PeptideAtlas** | 검출 peptide 카탈로그 |
| **ProteomicsDB** | TUM, baseline proteome |
| **Human Protein Atlas** | 항체 기반 조직 발현 + IHC |
| **CPTAC** | 임상 proteogenomics |
| **PhosphoSitePlus** | PTM site 데이터베이스 |
| **STRING / BioGRID / IntAct** | PPI |

### 8-3. 관련 트랙

- 데이터·도구 측: [for-ai/data/proteomics](../for-ai/data/proteomics)
- 인접 분야: [전사체학(Transcriptomics)](transcriptomics), [구조생물학(Structural
  Biology)](structural-biology), [대사체학(Metabolomics)](metabolomics)
- 응용: [단일세포체학(Single-cell Omics)](single-cell-omics), [암유전체학(Cancer
  Genomics)](cancer-genomics)

### 8-4. 학회·저널

- **HUPO** (Human Proteome Organization) — 연간 World Congress.
- **US HUPO** — 미국 학회.
- **ASMS** (American Society for Mass Spectrometry) — MS 전반.
- 저널: *Molecular & Cellular Proteomics*, *Journal of Proteome Research*, *Nature
  Methods*, *Nature Biotechnology*.

### 8-5. 온라인 학습

- **May Institute** (Northeastern, Olga Vitek lab) — 매년 여름, proteomics
  computational training.
- **EMBL-EBI online courses** — proteomics 모듈 무료.
- **MaxQuant Summer School** — Max Planck.

---

*"단백질이 진짜 일을 한다(Proteins do the work). 게놈은 책이고, 전사체는 책을 읽는
지시고, 단백질체는 실제 동작하는 기계다."* — Matthias Mann (paraphrase).
