---
title: 미생물체학 (Microbiomics)
parent: 생물학 분야별 (Bio Fields)
nav_order: 15
---

# 미생물체학 (Microbiomics)
{: .no_toc }

우리 몸·환경의 미생물 군집을 — 배양하지 않고 — 게놈 시퀀싱으로 읽어내는, 21세기에 비로소 가능해진 분과.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. 분야 개요

**미생물체학(Microbiomics)** 은 한 환경(host 신체부위, 토양, 해양, 식품 등) 안에 공존하는 미생물 군집의 구성, 기능, 동역학, host와의 상호작용을 유전체·전사체·단백체·대사체 수준에서 연구하는 분과. **배양할 수 없는 미생물(unculturable, 추정 ~99%)** 을 시퀀싱으로 발견·정량할 수 있게 되면서 비로소 본격 가능해진 분야.

### 1.1 Microbiome vs Microbiota — 용어의 정확성

자주 혼용되지만 엄밀히 다른 단어:

| 용어 | 의미 |
|---|---|
| **Microbiota** | 미생물 자체의 군집 (the community of microorganisms) |
| **Microbiome** | 그 미생물 + 유전체 + 환경(서식지, 대사물) 전체 |

오리지널 정의(Whipps 1988, Lederberg 2001)에서 microbiome은 broader한 ecological concept였다. 현재는 두 단어가 거의 혼용되지만 — 정확한 사용은 본문에 따라 구분.

### 1.2 왜 미생물체학이 폭발했나

- **시퀀싱 비용 폭락** — 한 sample에 16S amplicon ~$30, shotgun metagenomics ~$100-300
- **배양 한계 극복** — 배양 안 되는 미생물도 16S/genome으로 식별
- **임상 데이터의 강력함** — IBD, C. difficile infection, 면역치료 반응, 비만 등에서 microbiome이 핵심 변수임이 드러남
- **데이터 통합** — host genome·transcriptome·metabolome과 함께 분석 가능
- **AI의 진입** — protein function prediction (ESM, ProteinBERT)이 미생물 대량 unknown protein에 적용

### 1.3 인간 microbiome의 규모

| 신체 부위 | 추정 cell 수 | 대표 phyla |
|---|---|---|
| **장(Gut)** | ~3.8 × 10¹³ | Bacteroidetes, Firmicutes |
| 구강(Oral) | ~1.0 × 10¹² | Streptococcus, Veillonella |
| 피부(Skin) | ~1.0 × 10¹² | Cutibacterium, Staphylococcus |
| 질(Vagina) | ~10¹¹ | Lactobacillus dominant |
| 호흡기(Respiratory) | ~10¹⁰-11 | 다양 |

> "인간 몸의 미생물 세포가 인간 세포보다 10배 많다"는 옛 추정이 — Sender et al. (2016, *PLOS Biol*)의 재계산으로 **약 1:1** 비율(~3.8 × 10¹³ : 3.0 × 10¹³)로 수정됨. 신화 하나가 깨졌지만 — 어쨌든 어마어마한 규모는 변함없다.

### 1.4 분야의 두 큰 측정 패러다임

| Paradigm | 측정 | 강점 | 약점 |
|---|---|---|---|
| **Amplicon (16S/ITS/18S)** | 특정 marker gene만 | 저렴, 빠름 | 종(species) 해상도 ↓, function 모름 |
| **Shotgun metagenomics** | 모든 DNA 무작위 | species·strain·function | 비쌈, host DNA 오염 |

여기에 metatranscriptomics, metaproteomics, metabolomics가 layer로 추가.

---

## 2. 역사와 이정표

### 2.1 미생물학의 고전 (1670-1980)

| 연도 | 사건 |
|---|---|
| 1676 | **Antonie van Leeuwenhoek** — 자신이 만든 현미경으로 박테리아 최초 관찰 ("animalcules") |
| 1859 | Louis Pasteur — 발효(fermentation)가 미생물 작용임을 증명 |
| 1876 | Robert Koch — 박테리아 배양 + 질병 인과 입증 (anthrax) — Koch's postulates |
| 1928 | Alexander Fleming — penicillin 발견 |
| 1944 | Avery, MacLeod, McCarty — 박테리아의 transformation → DNA가 유전물질 |
| 1953 | Hershey-Chase 실험 — phage |
| 1962 | François Jacob & Jacques Monod — lac operon → 분자 조절 |
| 1977 | **Carl Woese** — 16S rRNA sequencing → 세 도메인(Archaea 발견) |

### 2.2 Microbiome 시대의 시작 (1990-2010)

| 연도 | 사건 |
|---|---|
| 1991 | Mullis — PCR Nobel — 16S amplification의 기반 |
| 1998 | **Norman Pace 그룹** — uncultured 환경 미생물 직접 sequencing 개념 정립 |
| 2002 | "metagenomics" 용어 등장 (Handelsman) |
| 2004 | Venter — Sargasso Sea metagenomics, 환경 미생물 다양성 폭발 |
| 2005 | **454 Pyrosequencing** — high-throughput 16S 가능해짐 |
| 2006 | Turnbaugh et al. — *Nature* "Obese microbiome" — host phenotype 연관 본격화 |
| **2007** | **Human Microbiome Project (HMP)** 출범 — NIH 1억$ |
| 2010 | MetaHIT — European gut metagenome catalog |

### 2.3 표준화와 응용 (2010-2020)

| 연도 | 사건 |
|---|---|
| 2010 | **QIIME** 도구 발표 — Caporaso et al. |
| 2012 | HMP first phase 결과 — *Nature* 14편 묶음 |
| 2013 | American Gut Project (AGP) — citizen science |
| 2013 | **FMT(Fecal Microbiota Transplant)** for recurrent C. difficile — NEJM RCT 효능 입증 |
| 2014 | **DADA2** (Callahan), **Deblur** — ASV(amplicon sequence variant) 개념 |
| 2015 | Kraken (Wood) — k-mer based metagenomic classifier |
| 2016 | **MetaPhlAn2** — marker gene 기반 species profiling |
| 2018 | **QIIME2** 출시 — reproducible pipeline |
| 2018 | Gopalakrishnan, Routy, Matson — gut microbiome이 anti-PD-1 반응에 영향 (3개 동시 Science) |
| 2019 | **GTDB** (Genome Taxonomy Database, Parks) — 게놈 기반 새 분류 체계 |
| 2019 | HMP2 (Integrative HMP) — multi-omics for IBD, T2D, pregnancy |

### 2.4 최근 (2020-현재)

| 연도 | 사건 |
|---|---|
| 2020 | **UHGG** (Unified Human Gastrointestinal Genome) — 200K+ MAG |
| 2021 | MetaPhlAn4 — strain-level resolution |
| 2022 | **FMT for melanoma immunotherapy** — Davar, Baruch — Science RCT |
| 2022 | Vesper, OmniGut, etc. — 임상 microbiome 진단 상용화 |
| 2022 | **Rebyota** (RBX2660) — 첫 FDA 승인 FMT-like product (C. difficile) |
| 2023 | **Vowst (SER-109)** — 첫 oral microbiome therapeutic 승인 |
| 2023 | **AI metagenomics** — ESM-1b, GeneBag for microbial protein |
| 2024 | Single-cell microbiome 본격화 — BacDrop, MicroSPLiT |

---

## 3. 핵심 개념

### 3.1 미생물의 분류 — 도메인부터 strain까지

```
Domain (Bacteria, Archaea, Eukarya)
  Kingdom
    Phylum  ← (16S 정도로 구분)
      Class
        Order
          Family
            Genus  ← (16S V3-V4로 보통 여기까지)
              Species  ← (shotgun 또는 full-length 16S로)
                Strain  ← (genome assembly, SNV로)
```

**중요 phyla (gut)**:
- Bacillota (이전 Firmicutes) — 그람양성, Lactobacillus, Clostridium, Faecalibacterium 등
- Bacteroidota (이전 Bacteroidetes) — 그람음성, Bacteroides
- Actinomycetota (이전 Actinobacteria) — Bifidobacterium
- Pseudomonadota (이전 Proteobacteria) — E. coli, Salmonella
- Verrucomicrobiota — **Akkermansia muciniphila**

> **2022년 phylum 명칭 변경** — ICSP가 분류명을 표준화하면서 이름이 바뀌었다. 옛 이름(Firmicutes 등)이 여전히 문헌에 더 흔하지만 — 새 이름이 점차 표준화 중.

### 3.2 GTDB — 게놈 기반 새 분류

전통 분류는 phenotype + 16S 기반. **GTDB (Parks et al. 2018)** 는 ~120 conserved marker gene의 phylogeny로 박테리아·고세균 분류 전면 재편. 일부 species name 변경, 수많은 새 phylum 발견. 점점 더 표준이 되고 있다.

### 3.3 OTU vs ASV — sequence cluster의 진화

| 개념 | 정의 |
|---|---|
| **OTU (Operational Taxonomic Unit)** | 97% identity 이상으로 cluster된 sequence — 옛 표준 |
| **ASV (Amplicon Sequence Variant)** | exact sequence variant — 1nt도 다르면 다른 ASV (DADA2, Deblur) |

ASV가 표준이 된 이유:
- 재현 가능 — 같은 데이터를 같은 결과로
- DB-independent — cluster 기준점 임의성 없음
- Cross-study 비교 가능 — exact sequence이므로 직접 매칭

### 3.4 Compositional data의 특수성

Microbiome 데이터는 **compositional**: 한 sample의 read 수 자체는 sequencing depth에 의존 — 절대 정량 아님. 비율(proportion)만 의미. 합이 1로 제약.

**이 제약이 야기하는 문제** (Aitchison 1982, Gloor 2017):
- 한 taxon이 늘면 다른 taxon은 자동으로 감소처럼 보임 — spurious negative correlation
- 표준 Pearson correlation, t-test가 misleading 가능
- log-ratio (CLR, Centered Log Ratio) transformation이 적절한 통계 공간

**대응 방법**:
- **CLR (Centered Log Ratio)** — Aitchison 변환
- **ALR (Additive Log Ratio)** — reference 대비
- **Compositional-aware methods** — **ALDEx2**, **ANCOM**, **ANCOM-BC**, **ZicoSeq**

### 3.5 Alpha vs Beta diversity

| 종류 | 정의 | 측정 |
|---|---|---|
| **Alpha** | 한 sample 안의 다양성 | Shannon, Simpson, Chao1, Faith's PD, ASV count |
| **Beta** | sample 간 차이 | Bray-Curtis, Jaccard, UniFrac (weighted/unweighted), Aitchison |

특히 **UniFrac** (Lozupone & Knight 2005)은 phylogenetic tree를 사용한 distance — 가까운 친척끼리 sample이 다르면 거리가 줄어듦. Microbiome 분석의 milestone metric.

### 3.6 Functional vs Taxonomic profile

같은 microbiome을 두 가지 방식으로 볼 수 있다:

| Profile | 질문 | 측정 |
|---|---|---|
| **Taxonomic** | "누가 있나?" | species/genus 비율 |
| **Functional** | "무엇을 하나?" | KEGG pathway, gene 비율 |

흥미로운 점: **Taxonomic은 사람마다 매우 다르지만 functional은 비슷한 경향**. "Different bugs, same job." 한 환자에서 Bifidobacterium이 하는 일을 다른 환자에서 다른 균이 한다.

도구:
- **PICRUSt2** — 16S에서 functional 추정
- **HUMAnN3** — shotgun에서 직접 pathway abundance
- **MEGAN** — function annotation

### 3.7 SCFA, bile acid, TMAO — 핵심 microbial metabolites

| 대사물 | 생성 | 효과 |
|---|---|---|
| **SCFA (Short-Chain Fatty Acid)** — acetate, propionate, butyrate | 식이섬유 발효 | colonocyte 에너지, Treg induction, anti-inflammatory |
| **Secondary bile acid** — DCA, LCA | primary bile acid의 microbial dehydroxylation | FXR/TGR5 signal, C. difficile 억제 |
| **TMAO (Trimethylamine N-oxide)** | choline/carnitine → TMA (microbe) → TMAO (liver) | 심혈관 위험 ↑ |
| **Indole 유도체** | tryptophan | AhR signal, barrier function |
| **GABA, serotonin precursor** | — | gut-brain axis |

### 3.8 Host-microbe 상호작용의 layer

1. **Barrier integrity** — mucin layer, tight junction
2. **Immune education** — gut-associated lymphoid tissue (GALT), Treg induction
3. **Metabolic** — SCFA, vitamin K/B12 생산
4. **Endocrine-like** — enteric nervous system, vagus
5. **Drug metabolism** — digoxin (inactivated by Eggerthella), irinotecan, levodopa
6. **Pathogen exclusion** — colonization resistance

### 3.9 Germ-free 와 gnotobiotic — 인과 검증의 방법

미생물체학의 핵심 실험 시스템:
- **Germ-free (axenic) mouse** — 미생물 zero 상태
- **Gnotobiotic** — 정의된 미생물 군집만 정해주는 상태
- **FMT humanized mouse** — 인간 microbiome을 germ-free mouse에 이식
- **SPF (Specific Pathogen-Free)** — 일반 실험 마우스 표준

이런 시스템 없이는 microbiome의 인과(causal) 효과를 입증할 수 없다.

### 3.10 Dysbiosis — 정의의 모호함

"Dysbiosis" — 건강하지 않은 microbiome 상태. 그러나 — **건강한 microbiome이 무엇인지 객관적 정의가 없다.** 사람마다 너무 다양. 종종 사용되는 지표:
- Alpha diversity ↓ (예외 많음)
- Pathobionts 증가
- SCFA producer 감소
- 안정성 감소

이 분야의 자기검토 필요한 용어 — Olesen & Alm (2016) 같은 비판 논문 참고.

---

## 4. 세부 영역

### 4.1 인간 신체부위별 microbiome

#### 4.1.1 장(Gut)

가장 잘 연구됨. ~10¹⁴ cells, 1-2 kg. ~500-1000 species/person.

**주요 결정 요인**:
- 식이(diet) — 가장 큰 변수 (1-2일 안에도 변화)
- 항생제 — 지속 영향
- 출산(vaginal vs C-section) — 초기 cluster 결정
- 모유 vs 분유 — Bifidobacterium 차이
- 유전(host genetics) — 작지만 존재(HLA, FUT2 등)
- 지역·문화·연령
- 약물 — PPI, metformin, antipsychotics

**임상 응용**:
- **C. difficile infection** — FMT 효능 90%+
- **IBD (Crohn's, UC)** — Faecalibacterium prausnitzii 감소
- **CRC (colorectal cancer)** — Fusobacterium nucleatum 증가
- **면역치료 반응** — Akkermansia, Bifidobacterium 연관
- **비만·대사질환** — Firmicutes/Bacteroidetes 비율(논쟁), 다양성 ↓

#### 4.1.2 구강(Oral)

700+ species. 위치별로 매우 다름 (혀, 치아 surface, gingival).

- **Streptococcus salivarius, S. mitis** — 흔한 commensal
- **Porphyromonas gingivalis** — periodontitis 핵심 — Alzheimer 위험과도 연관
- **Fusobacterium nucleatum** — periodontitis + CRC 연결고리
- 충치 — Streptococcus mutans
- HOMD (Human Oral Microbiome Database)

#### 4.1.3 피부(Skin)

- Dry, moist, sebaceous로 site 분리
- **Cutibacterium acnes** — 여드름 핵심 (이전 Propionibacterium)
- **Staphylococcus epidermidis** — 흔한 commensal
- **Malassezia** (yeast) — 비듬, sebaceous site
- 화장품·세제·자외선이 큰 영향

#### 4.1.4 질(Vaginal)

- 건강한 상태 — **Lactobacillus dominance** (L. crispatus, L. iners, L. gasseri, L. jensenii)
- CST (Community State Type) I-V 분류
- BV (Bacterial Vaginosis) — Gardnerella, Atopobium, ↓ Lactobacillus
- 임신 outcome (preterm birth)와 연결

#### 4.1.5 호흡기(Respiratory)

폐 — 옛날에는 sterile이라 믿었으나 — low biomass microbiome 존재. Asthma, COPD, ventilator-associated pneumonia에서 연구. 비강·인두는 다른 community.

#### 4.1.6 모유(Breast Milk)

200+ species 보고. 영아 gut의 seeding source. HMOs (human milk oligosaccharides)가 Bifidobacterium infantis 등을 선택적으로 키움.

### 4.2 환경 microbiome

#### 4.2.1 토양(Soil)

지구 미생물 다양성의 가장 큰 reservoir. 1 g 토양에 10⁹ cells, 수만 species. **Earth Microbiome Project (EMP)** — 30,000+ sample 통합.

#### 4.2.2 해양(Marine)

- **TARA Oceans** project — 전 세계 해양 systematic sequencing
- Cyanobacteria가 ~50% 산소 생산
- Viral genome diversity의 보고

#### 4.2.3 도시·built environment

- **MetaSUB** — 지하철·공항·도시 표면 microbiome
- 병원 — antibiotic resistance gene reservoir

#### 4.2.4 식품·발효

- 김치, 된장, 청국장 — 한국 발효식품의 microbiome 연구
- Yogurt, cheese, wine, sourdough — 발효 starter culture의 게놈학

### 4.3 측정 기술 — 깊이 들어가기

#### 4.3.1 16S rRNA gene sequencing

박테리아 모두 가지는 보존된 유전자. 9개 가변 영역(V1-V9)이 박혀 있어서 — 보존된 영역에 primer를 두고 가변 부분을 증폭 → sequencing.

| Region | 특성 |
|---|---|
| **V3-V4** | 가장 흔히 사용. ~460 bp. 27F-805R 등 primer set. |
| V4 | 짧음(~250 bp), Illumina 하나에 잘 맞음. EMP 표준. |
| V1-V3 | 충치 연구에서 자주 |
| V6-V9 | 일부 niche |
| **Full-length 16S** | PacBio HiFi, ONT — species/strain resolution |

**한계**:
- **PCR bias** — primer가 모든 박테리아에 똑같이 binding 안 함
- **Copy number variation** — 균마다 16S copy 1-15개로 다름 → 비율 왜곡
- **Species 해상도 한계** — 가까운 species는 16S로 구분 안 됨
- **Function 정보 없음**

**Database**:
- **SILVA** — Quast et al., 가장 큰 16S DB
- **Greengenes 2** (2022 업데이트) — Phylogenetic 기반 정렬
- **RDP** (Ribosomal Database Project)
- **NCBI 16S**

**Pipeline**:
```
Raw read (paired-end 250)
  ↓
Quality + primer trim
  ↓
Merge paired-end
  ↓
DADA2 / Deblur → ASV
  ↓
Taxonomic assignment (SILVA + Naive Bayes)
  ↓
Phylogenetic tree
  ↓
Diversity (alpha, beta)
  ↓
Differential abundance
```

#### 4.3.2 Shotgun metagenomic sequencing

모든 DNA 무작위 sequencing. 한 sample 보통 5-30 Gbp.

**장점**:
- Species·strain 해상도
- Functional gene (CAZyme, antibiotic resistance, virulence)
- Phage, fungi, archaea 포함
- MAG (Metagenome-Assembled Genome) 추출 가능

**도전**:
- Host DNA 오염 (gut에서 5-20%, mucosa biopsy에서 90%+)
- 분석이 무거움
- 비쌈 (sample당 $200-500)

**도구**:
- **Kraken2 + Bracken** (Wood, Lu) — k-mer 기반, 빠름
- **MetaPhlAn4** (Blanco-Míguez 2023) — clade-specific marker gene, 표준
- **HUMAnN3** — functional profiling (gene family, pathway)
- **Centrifuge**, **CLARK**, **Kaiju** (protein-level)
- **MEGAHIT, metaSPAdes** — assembly
- **MetaBAT2, CONCOCT, MaxBin2** — binning (MAG 추출)
- **CheckM2** — MAG quality assessment
- **GTDB-Tk** — MAG taxonomy assignment

#### 4.3.3 Metatranscriptomics

RNA → 누가 active하게 발현하고 있는가. rRNA depletion 후 sequencing. SAMSA, SqueezeMeta.

#### 4.3.4 Metaproteomics

LC-MS/MS로 microbial protein 직접 검출. Functional state 직접 측정. 한계: protein DB가 metagenome 기반이어야 함.

#### 4.3.5 Microbial metabolomics

LC-MS, NMR. SCFA, bile acid, indole, polyamine 등. Untargeted vs targeted.

#### 4.3.6 Single-cell microbiome

박테리아 single-cell은 mRNA가 적고 polyA tail 없어서 어렵다.
- **BacDrop** (Kuchina 2021) — droplet, randomly hexamer
- **MicroSPLiT** — combinatorial barcoding for bacteria
- **PETRI-seq** — fixation + indexing

### 4.4 Host-microbe 상호작용 — 깊이

#### 4.4.1 면역계와 microbiome

- **Treg induction** — butyrate (Clostridia subset)가 Foxp3+ Treg 유도
- **Th17** — SFB (Segmented Filamentous Bacteria, mouse)
- **IgA** — gut commensal-specific IgA가 mucus layer를 형성
- **AhR signaling** — tryptophan metabolite (indole) → IL-22 → barrier
- **Germ-free 면역 결함** — GALT 미발달, Th1/Th2 균형 깨짐

#### 4.4.2 Gut-brain axis

- Vagus nerve — gut → brain 직접 신호
- Microbial neurotransmitter — GABA (Lactobacillus), serotonin precursor
- LPS → systemic inflammation → BBB
- **Autism** — Sutterella, Clostridia 차이 보고 (논쟁)
- **Parkinson** — gut symptom이 운동증상보다 수년 선행, α-syn aggregation

#### 4.4.3 Drug metabolism — pharmacomicrobiomics

- **Digoxin** — Eggerthella lenta가 inactivate
- **Irinotecan** — β-glucuronidase가 toxic intermediate 재활성 → diarrhea
- **Levodopa** — Enterococcus faecalis가 decarboxylate
- **Brivudine** — uracil 유도체로 변환되어 toxicity
- 약물 반응 variability의 ~30%가 microbiome 기여 추정

### 4.5 미생물 진화

#### 4.5.1 박테리아 계통수 — Carl Woese의 혁명

1977년 Woese가 16S rRNA로 — Archaea를 박테리아와 별개 도메인으로 분리 → 생명의 3 도메인(Bacteria, Archaea, Eukarya).

#### 4.5.2 HGT (Horizontal Gene Transfer)

미생물 진화의 vertical(자손)이 아닌 horizontal 정보 흐름:
- **Conjugation** — pilus를 통한 plasmid 전달
- **Transformation** — 환경에서 DNA 흡수
- **Transduction** — phage 매개
- Antibiotic resistance gene 전파의 주 경로

#### 4.5.3 CRISPR-Cas — microbiome 기원

CRISPR (Clustered Regularly Interspaced Short Palindromic Repeats)는 — 박테리아의 phage 방어 시스템. 박테리아 게놈에서 발견됨(Ishino 1987, 명명 2002, 기능 2005-2007). **Doudna & Charpentier (2012)** 가 분자 메커니즘 해독, **Zhang et al. (2013)** 가 인간 세포 적용. 2020년 노벨화학상.

미생물 게놈학이 인류 유전자 편집 도구를 만들어낸 가장 극적 사례.

### 4.6 항생제 내성(AMR, Antimicrobial Resistance)

WHO가 21세기 최대 보건 위기 중 하나로 지목.

**Resistance mechanism**:
- Drug 분해 효소 (β-lactamase, carbapenemase)
- Drug efflux pump
- Target modification (penicillin-binding protein mutation, ribosome mutation)
- Permeability 감소

**Tools**:
- **CARD (Comprehensive Antibiotic Resistance Database)**
- **ResFinder** — Center for Genomic Epidemiology
- **AMRFinderPlus** — NCBI
- **DeepARG** — deep learning ARG 예측

**임상 위협**:
- MRSA, VRE, CRE
- ESBL E. coli — community 단위 확산
- Tuberculosis — XDR-TB

### 4.7 Virome — 미생물체학의 dark matter

박테리오파지(phage), 동물 바이러스가 microbiome의 한 축. 그러나 — **reference DB가 박테리아보다 훨씬 부족**. 발견되는 sequence의 80%+가 "viral dark matter."

- **ICTV** taxonomy
- **VirSorter**, **VIBRANT**, **CheckV** — viral contig identification
- **Crassphage** — gut의 가장 흔한 phage, 2014 첫 보고

### 4.8 Mycobiome — fungal microbiome

- **Candida** (oral, gut, vagina)
- **Malassezia** (skin)
- **Saccharomyces** (gut, food)
- 16S 대신 **ITS (Internal Transcribed Spacer)** sequencing
- DB: UNITE

### 4.9 임상·산업 응용

#### 4.9.1 Microbiome 진단·치료 제품

| 분류 | 예시 |
|---|---|
| Stool test (consumer) | uBiome (defunct), Viome, ZOE, MyMicrobiome, ezbiome |
| Clinical FMT | OpenBiome, Finch, Seres |
| **Rebyota** (RBX2660) | 2022 첫 FDA 승인 FMT 유도 product |
| **Vowst** (SER-109) | 2023 oral 승인 — 진정한 첫 microbiome 약물 |
| Probiotic (전통) | Lactobacillus, Bifidobacterium |
| **Next-gen probiotic** | Akkermansia muciniphila (Pendulum), Faecalibacterium |
| Postbiotic | inactivated cell + 대사물 |
| Synbiotic | prebiotic + probiotic |

#### 4.9.2 식이와 microbiome

- **High-fiber** → SCFA producer 증가
- **Low-FODMAP** → IBS 증상 완화, 일부 균종 감소
- **Ketogenic** → ketone body 영향, 다양성 변화
- **Mediterranean** → 다양성과 SCFA producer 증가
- **Western diet** → 다양성 ↓, inflammation 표지자 ↑

### 4.10 AI 응용

- **ESM-2, ProteinBERT** — microbial protein function prediction의 unknown protein 대량 annotation
- **DeepARG** — antibiotic resistance prediction
- **DeepMicro** — microbiome → disease classifier
- **MetaPhlAn4** 자체가 ML 활용 (marker gene selection)
- **MetaCerberus** — pathway 예측 deep learning
- **GenSLM** — microbial gene language model

### 4.11 데이터 자원

| 자원 | 내용 |
|---|---|
| **NCBI Taxonomy** | 표준 박테리아 분류 |
| **GTDB** | 게놈 기반 새 분류, 최신 |
| **SILVA** | 16S rRNA DB |
| **Greengenes 2** | 16S, ITS, 18S |
| **MGnify** (EBI) | metagenomic 통합 분석 platform |
| **HMP / HMP2 Data Portal** | NIH HMP data |
| **AGP (American Gut Project)** | citizen 11,000+ samples |
| **EMP (Earth Microbiome Project)** | 30,000+ environmental |
| **UHGG** | Unified Human Gut Genome catalog |
| **CARD** | resistance gene |
| **HOMD** | oral microbiome |
| **MGnify Genomes** | MAG repository |
| **ICTV, IMG/VR** | virome |

---

## 5. 주요 연구 방법

### 5.1 표준 16S 분석 — QIIME2 pipeline

```python
# QIIME2 CLI 예시 흐름
# 1. Import
qiime tools import --type 'SampleData[PairedEndSequencesWithQuality]' ...

# 2. DADA2 denoise
qiime dada2 denoise-paired \
  --p-trunc-len-f 250 --p-trunc-len-r 220 \
  --o-representative-sequences rep-seqs.qza \
  --o-table table.qza

# 3. Taxonomy (Naive Bayes against SILVA)
qiime feature-classifier classify-sklearn \
  --i-classifier silva-138-classifier.qza \
  --i-reads rep-seqs.qza --o-classification taxonomy.qza

# 4. Phylogenetic tree
qiime phylogeny align-to-tree-mafft-fasttree ...

# 5. Diversity
qiime diversity core-metrics-phylogenetic \
  --p-sampling-depth 10000 --i-table table.qza ...

# 6. Differential abundance
qiime composition ancombc --i-table ...
```

### 5.2 Shotgun pipeline

```
Raw read (FASTQ)
  ↓
Quality trim (fastp, Trimmomatic)
  ↓
Host read removal (KneadData, bowtie2 to human genome)
  ↓
Taxonomic profiling (Kraken2/Bracken, MetaPhlAn4)
  ↓
Functional profiling (HUMAnN3 → KEGG, MetaCyc)
  ↓
ARG profiling (CARD, ResFinder)
  ↓
(선택) Assembly (MEGAHIT)
  ↓
(선택) Binning (MetaBAT2) → MAG
  ↓
MAG quality (CheckM2) + taxonomy (GTDB-Tk)
```

### 5.3 Differential abundance — compositional aware

| 방법 | 특성 |
|---|---|
| **ALDEx2** (Fernandes 2014) | CLR + Bayesian estimation, Wilcoxon |
| **ANCOM-BC2** (Lin & Peddada 2020) | bias correction |
| **ZicoSeq** (Yang 2022) | zero-inflated, robust |
| LEfSe | LDA-based, 시각화 좋음 (한계 있음) |
| MaAsLin 2 | mixed effects, longitudinal |
| DESeq2/edgeR | 종종 사용되지만 compositional-unaware (논쟁) |

**Nearing et al. (2022, Nat Comm)** "Microbiome differential abundance methods produce different results across 38 datasets" — 방법별 일치도 낮음을 보여 신중한 다중 방법 사용 권장.

### 5.4 Co-occurrence network

미생물 간 상관관계 → 직접 상호작용 vs 환경 공유의 간접 효과 구분 어려움.
- **SparCC** — sparse correlation
- **SPIEC-EASI** — graphical model
- **FlashWeave** — 빠른 conditional dependency
- **NetCoMi** — comparison framework

### 5.5 Causality inference

- **Mendelian randomization** with microbiome QTL — host genetics → microbiome → disease
- **Mediation analysis**
- **FMT animal experiment** — gold standard
- **Single-strain colonization** in gnotobiotic

### 5.6 Longitudinal·time-series

Microbiome은 시간에 따라 변화 — 정태(snapshot) 분석 한계. 도구:
- MaAsLin 2 (mixed effects)
- ARIMA / state-space 모델
- mLLMM (multivariate longitudinal logistic mixed model)

### 5.7 Multi-omic integration

Microbiome × host transcriptome × metabolome → MOFA+, mixOmics. HMP2 (IBD, T2D, pregnancy)가 대표 사례.

### 5.8 정량 절대 vs 상대

대부분 microbiome 데이터는 상대(relative). 절대 정량을 위해:
- **qPCR** — total 16S copy number
- **Spike-in** — known internal standard
- **Flow cytometry**
- **DNA mass measurement**

상대 → 절대 변환이 가능해지면 — compositional 통계 문제 일부 완화.

### 5.9 한국 microbiome 자원

- **KMMR (Korean Microbiome Project)**
- **EzBioCloud** — ChunLab(현 EzBiome) 16S/genome DB, 한국 시작
- 김치·발효식품 microbiome 연구
- 한국인 cohort gut microbiome 연구 (KOGES 연계)

---

## 6. 현재 미해결 문제

### 6.1 인과(causality)의 어려움

Microbiome 연관 연구의 90%+가 cross-sectional, observational. **연관(association) ≠ 인과(causation)**. 어떤 균이 질병의 원인인가 vs 결과인가 — 종종 풀리지 않음.

### 6.2 "건강한" microbiome의 정의

사람마다 너무 다양. Universal biomarker 부재. enterotype(Arumugam 2011)도 후속 재현 약함. Personalized 기준이 필요할 가능성.

### 6.3 Strain-level resolution

같은 species라도 strain에 따라 — 병원성, 유전자 함량, 표현형 매우 다름. E. coli K-12 vs O157:H7. Shotgun으로 strain 분리는 가능하지만 — clinical actionable인지 미해결.

### 6.4 Cultivation의 회복

"~99% unculturable"는 옛 표현. **Culturomics** (Lagier, Raoult) — 다양한 매체로 의도적 대량 배양 — 이 정설을 깨고 있다. 배양된 균만이 — 진짜 phenotype 검증 + therapeutic 가능.

### 6.5 Compositional 통계의 합의

ALDEx2 vs ANCOM-BC vs ZicoSeq vs DESeq2 — 결과 일치도 낮음. 무엇이 정답인가에 대한 분야 합의 미흡.

### 6.6 Multi-kingdom 통합

박테리아 외 — virome, mycobiome, archaea, protist — 모두 host와 상호작용. Reference DB와 도구가 박테리아 외에서 부실.

### 6.7 Probiotic의 진짜 효능

상업 probiotic의 임상 효능 RCT 결과는 mixed/약함. 한 균종이 사람마다 다른 효과 — colonization resistance에 의해 자리잡지 못함. **Personalized probiotic** 시도 (Zmora 2018).

### 6.8 임상 도입의 장벽

- 진단으로서 microbiome panel의 actionability 부족
- 표준화 — sample collection, DNA extraction이 결과에 큰 영향
- Regulatory framework — FMT의 IND status, microbiome drug 정의
- Reimbursement

### 6.9 FMT의 메커니즘

C. difficile recurrence에는 90%+ 효능이지만 — **누가, 무엇이, 왜 작용하는가** 정확히 모름. Strain transfer vs metabolite vs immune 효과 — 모두 가설.

### 6.10 환경·산업 microbiome의 활용

토양 microbiome 엔지니어링 — 작물 생산성, 탄소 격리. Wastewater treatment, biogas. 학술 → 산업 transition 진행 중.

---

## 7. 미래 방향

### 7.1 Synthetic community (SynComm)

명확히 정의된 균주 칵테일 — 효능과 안전성 표준화 가능. SER-109 (Vowst)의 성공 모델 확장.

### 7.2 Engineered microbe (Live Biotherapeutic Product, LBP)

특정 기능을 위해 genetically engineered 균 — Synthetic biology의 microbiome 응용. Synlogic, Novome 같은 회사. PKU treatment (SYNB1934) 등.

### 7.3 Pharmacomicrobiomics 임상 도입

약물 처방 전 microbiome 평가 → 약물·용량 조정. 아직 학술 단계, 임상 표준 미정.

### 7.4 AI-driven 신약 발견

Microbial unknown protein → ESM 같은 PLM으로 function 예측 → 새 enzyme, 새 natural product 발견.

### 7.5 Pangenome / strain-aware reference

지금 reference는 single representative genome. **Microbial pangenome** + variation graph (vg, minigraph)로 strain diversity 직접 표현.

### 7.6 Spatial microbiome

Tissue 내 미생물의 공간 분포 측정 — MERFISH for microbes, HiPR-FISH (Shi 2020). Crypt, lumen, mucus layer의 미생물이 다름.

### 7.7 Cross-omic causal modeling

Mendelian randomization, instrumental variable, multi-omic Bayesian network — 인과 도출의 통계 발전.

### 7.8 Climate·sustainability와 microbiome

- 탄소 격리(soil microbiome)
- 메탄 발생(rumen)
- Plastic 분해 미생물 발견
- Bioremediation

### 7.9 Global microbiome equity

대부분 microbiome 데이터가 서구·산업화 인구 — Hadza, Yanomami, Matses 같은 hunter-gatherer 데이터는 매우 다름. Global diversity reference 필요.

---

## 8. 참고

### 8.1 교과서·리뷰

- Knight R et al., **Best practices for analysing microbiomes** (Nat Rev Microbiol 2018)
- Gilbert JA et al., **Current understanding of the human microbiome** (Nat Med 2018)
- Quince C et al., **Shotgun metagenomics** (Nat Biotechnol 2017)
- Lloyd-Price J et al., **The healthy human microbiome** (Genome Med 2016)
- Gloor GB et al., **Microbiome datasets are compositional** (Front Microbiol 2017) — 통계 핵심
- Foster KR et al., **The evolution of the host microbiome** (Nature 2017)
- 책: Rob Knight, *Follow Your Gut*; Ed Yong, *I Contain Multitudes* (일반 독자)

### 8.2 주요 도구

- **QIIME2** — <https://qiime2.org>
- **DADA2** — <https://benjjneb.github.io/dada2>
- **MetaPhlAn4 / HUMAnN3** — bioBakery suite
- **Kraken2** — <https://ccb.jhu.edu/software/kraken2>
- **MEGAHIT, metaSPAdes** — assembly
- **MetaBAT2, CONCOCT** — binning
- **GTDB-Tk** — MAG taxonomy
- **scikit-bio** (Python)
- **phyloseq** (R)

### 8.3 핵심 논문

- Woese CR & Fox GE (1977) — 16S phylogeny
- Turnbaugh PJ et al. *Nature* (2006) — obese microbiome
- HMP Consortium (2012) — *Nature* 14편
- Caporaso JG et al. *Nat Methods* (2010) — QIIME
- Callahan B et al. *Nat Methods* (2016) — DADA2
- Parks D et al. *Nat Biotechnol* (2018) — GTDB
- Gopalakrishnan, Routy, Matson — *Science* (2018) — gut & immunotherapy
- Davar D et al. *Science* (2021) — FMT for anti-PD-1 melanoma

### 8.4 연결된 페이지

- [bio-fields/immunogenomics](immunogenomics) — gut-immune axis
- [bio-fields/cancer-genomics](cancer-genomics) — microbiome × immunotherapy
- [bio-fields/genetics](genetics) — host genetics × microbiome
- [for-ai/data/sequence](../for-ai/data/sequence) — 16S, shotgun 데이터 핸들링
- [for-ai/tasks/clinical](../for-ai/tasks/clinical) — 임상 적용

### 8.5 추천 학습 순서

1. **Knight 2018 Nat Rev Microbiol** — 분야 전체 정리
2. **Gloor 2017 Front Microbiol** — compositional data 통계
3. QIIME2 tutorial (Moving Pictures) — 16S 한 번 실습
4. bioBakery tutorial (HMP) — shotgun 실습
5. **Davar 2021 Science** + **Routy 2018 Science** — 임상 응용 사례
6. CARD, ResFinder로 AMR profiling 한 번

---

*최종 갱신: 2026-06-01*
