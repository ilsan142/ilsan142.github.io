---
title: 유전체학 (Genomics)
parent: 생물학 분야별 (Bio Fields)
nav_order: 5
---

# 유전체학 (Genomics)
{: .no_toc }

게놈(genome) 전체의 구조·변이·진화를 다루는 분야 — DNA 한 가닥에서 시작해 인류 전체로 확장된 학문.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. 분야 개요

**유전체학(Genomics)** 은 한 개체(또는 한 종, 한 집단)의 **유전체(genome) 전체** 를 대상으로 그 **구조·서열·변이·기능·진화** 를 연구하는 학문이다. 핵심은 *전체* 라는 단어다. 한 유전자(gene)를 깊이 파는 것이 유전학(Genetics)의 전통이라면, 유전체학은 모든 유전자를 *한 번에* 보겠다는 야심에서 출발했다.

### 한 줄 정의

> 유전체학 = "DNA 정보 전체를 데이터로 다루는 학문" — 서열을 읽고, 구조를 해석하고, 변이를 카탈로그화하며, 종간·개체간 비교를 통해 생명의 설계도를 재구성한다.

### 다른 분야와의 경계

학생들이 자주 헷갈리는 세 단어부터 정리한다.

| 분야 | 시야 | 대표 질문 |
|---|---|---|
| **유전학 (Genetics)** | 유전자 *하나*, 형질 *하나*의 유전 패턴 | "이 가족에서 낭포성 섬유증이 어떻게 유전되는가?" |
| **분자생물학 (Molecular Biology)** | 분자 메커니즘 | "DNA가 어떻게 복제·전사·번역되는가?" |
| **유전체학 (Genomics)** | 게놈 *전체*, 종 *전체*, 인구 *전체* | "3.2 Gb 인간 게놈 안 모든 변이가 형질을 어떻게 결정하는가?" |

유전학은 한 유전자에서 출발해 위로 올라가고, 유전체학은 위에서부터 내려온다. 두 접근은 결국 만난다. 유전체학이 멘델 유전학의 데이터판 확장이라고 봐도 무방하다.

{: .note }
> "Genome" 이라는 단어는 1920년 독일 식물학자 Hans Winkler가 *gene + chromosome* 합성어로 만들었다. 처음엔 한 종이 가진 단상(haploid) 염색체 집합이라는 좁은 의미였지만, 시퀀싱 시대에 들어와 "한 개체의 모든 DNA 정보"로 확장되었다.

### 왜 *전체* 가 필요한가

단일 유전자 접근으로는 보이지 않는 현상들이 있다:

- **연결**: 한 형질은 한 유전자가 아니라 수십, 수천 유전자가 함께 만든다 (polygenic).
- **조절**: 유전자 그 자체보다 *조절 영역(regulatory region)* 의 변이가 표현형을 결정하는 경우가 훨씬 많다.
- **반복서열·구조변이**: 게놈의 절반 이상이 단일 유전자에 속하지 않는 영역인데, 이 영역의 변화가 종 진화를 이끈다.
- **비교**: 한 종만 보고는 *왜 인간만 이런가* 를 알 수 없다. 침팬지·생쥐·효모·박테리아 게놈을 동시에 봐야 보인다.

---

## 2. 역사와 이정표 (Milestones)

유전체학의 역사는 **시퀀싱 기술의 역사** 와 거의 동치다. "읽을 수 있게 된 만큼 학문이 성장했다." 아래 표는 결정적 변곡점만 추렸다.

| 연도 | 사건 | 의의 |
|---|---|---|
| 1953 | Watson, Crick, Franklin — DNA 이중나선 | 정보 저장 매체 확인 |
| 1977 | **Sanger sequencing** (Frederick Sanger) | 서열 *읽기* 의 시작 |
| 1977 | Maxam-Gilbert sequencing | 화학적 절단 기반 (현재 거의 사라짐) |
| 1986 | 자동 sequencer (Applied Biosystems) | 처리량 ↑ |
| 1990 | **Human Genome Project** (HGP) 시작 | 30억 달러, 13년 계획 |
| 1995 | *Haemophilus influenzae* — 최초 박테리아 완성 게놈 (1.8 Mb) | shotgun sequencing 가능성 증명 |
| 1996 | *Saccharomyces cerevisiae* — 최초 진핵 (12 Mb) | |
| 1998 | *Caenorhabditis elegans* — 최초 다세포 동물 (97 Mb) | |
| 1998 | **Celera Genomics** (Craig Venter) 설립 | private vs public 경쟁 시작 |
| 2000 | *Drosophila melanogaster* + Arabidopsis 발표 | |
| **2001** | **인간 게놈 초안 (draft)** — Nature(public), Science(Celera) | 통상 "HGP 완료" 라 불리지만 약 90% |
| 2003 | HGP "공식 완료" — 99% 유전자 영역 | 2.7 billion USD |
| 2003 | **ENCODE** 시작 (functional annotation) | "비코딩의 80%가 기능적" → 논쟁 |
| 2005 | **454 sequencing** — 최초 NGS | 한 번에 수십 만 reads |
| 2006-2008 | **Illumina (Solexa)** Genome Analyzer | short-read 시대 개막 |
| 2008 | **1000 Genomes Project** — 인구 다양성 시작 | reference만 보면 안 된다 |
| 2009 | **PacBio** SMRT — long-read 시대 | |
| 2010 | **TCGA** 본격 가동 — 암 유전체 | |
| 2011 | **Oxford Nanopore (ONT)** MinION 출시 | 휴대용 시퀀서 |
| 2013 | **GATK Best Practices** 표준화 | variant calling 워크플로우 정착 |
| 2014 | $1000 genome 도달 (Illumina HiSeq X) | |
| 2015 | **gnomAD** 출시 — 변이 빈도 표준 | |
| 2016 | **DeepVariant** (Google) — CNN으로 variant calling | AI 본격 진입 |
| 2018 | **UK Biobank** WES 50만 공개 | 인구 규모 데이터 |
| 2020 | ENCODE 3 — 비코딩 카탈로그 확장 | |
| **2022** | **T2T-CHM13** — telomere-to-telomere 완전체 | HGP가 남긴 8% 채움 |
| 2023 | **HPRC pangenome** 47개 다양 인간 게놈 | "참조 한 개" 시대의 끝 |
| 2024 | **Evo / Evo-2** — DNA foundation model (1M bp) | 게놈을 통째로 모델링 |
| 2025-2026 | $1 genome 시대 근접, 임상 WGS 보편화 | |

{: .important }
> **HGP의 비용·기간 신화** — 처음 예산은 30억 달러였지만 최종 27억으로 끝났고, 일정도 2003년으로 *조기* 완료되었다. 그러나 그 *완성된 게놈* 은 유클로마틴 영역 약 92%였고, telomere·centromere·rDNA 등 반복 영역은 빠져 있었다. T2T-CHM13 (2022)이 이를 마지막까지 채웠다.

### Celera vs Public — 경쟁의 의미

1998년 Craig Venter가 Celera Genomics를 세우고 **whole genome shotgun (WGS)** 방식으로 *공공 컨소시엄보다 빨리, 더 싸게* 인간 게놈을 완성하겠다고 선언했다. 공공 컨소시엄(NIH·Wellcome Trust·Sanger 등)은 BAC-by-BAC (큰 클론 단위로 자르고 정복) 방식을 고수하던 시기였다.

- Celera는 데이터를 *상용* 으로 사용하려 했다 (database 가입료).
- 공공 컨소시엄은 매일 GenBank에 공개를 원칙으로 했다 (Bermuda Principles, 1996).
- 2000년 6월, Bill Clinton·Tony Blair 공동 발표로 양측 *공동* 발표 합의.
- 2001년 2월, Nature(공공)·Science(Celera) 동시 발표.
- 결과적으로 *경쟁* 이 일정을 2년 앞당겼다는 평가가 일반적.

이 사건은 **공개 과학(open science) vs 상업화** 의 첫 대규모 충돌이었고, 이후 유전체 데이터의 *공개 원칙* 이 거의 표준이 되는 결과를 낳았다.

### T2T-CHM13 의 의미 (2022)

T2T 컨소시엄이 발표한 CHM13는 다음 점에서 새 시대를 열었다:

- **완전성**: 24 chromosome 전부 telomere에서 telomere까지 한 가닥. 갭(N) 0개.
- **새 영역**: 약 200 Mb 새 서열, 그중 99 Mb는 GRCh38에 없거나 잘못된 영역.
- **반복 영역 해석**: rDNA arrays, centromere α-satellite, segmental duplication 영역의 변이가 처음으로 *제대로* 카탈로그됨.
- **기술 조합**: PacBio HiFi + ONT ultra-long + Hi-C + Strand-seq, 그리고 *수동 큐레이션*.
- **단점**: CHM13는 *complete hydatidiform mole* 세포주(난자 1개만의 게놈 복제) — 즉 *단일 haplotype*. 다양성을 담지 못함.

### Pangenome — 참조 게놈의 종말

T2T 다음 단계는 **Pangenome** 이다. HPRC(Human Pangenome Reference Consortium, 2023)는 47명의 다양한 조상 (아프리카·아시아·유럽·미주·오세아니아) 의 *각자 완성된 diploid* 게놈을 그래프 구조로 묶었다.

- *왜 그래프인가?* 인간 다양성은 SNP뿐 아니라 *수십 kb 단위 구조변이* 가 흔한데, 한 개의 linear reference에 강제로 정렬하면 안 보인다.
- 도구: `vg`, `Minigraph-Cactus`, `pggb`.
- 효과: 변이 콜링이 더 정확해지고, 특히 *드문 인구* 의 변이가 *artifact* 로 잘못 분류되는 일이 줄어든다.

{: .tip }
> 한국인 게놈은 HPRC에 정식 포함되지 않았지만, **KoGES (한국인 유전체 역학연구)** 와 **K-Pangenome** 프로젝트가 진행 중이다. 임상 적용 시 인종-특이 reference의 중요성은 점점 커진다.

---

## 3. 핵심 개념

### 3.1 게놈의 크기 — C-value paradox

종마다 게놈 크기가 크게 다르다.

| 종 | 게놈 크기 | 유전자 수 (대략) |
|---|---|---|
| φX174 (bacteriophage) | 5.4 kb | 11 |
| *E. coli* | 4.6 Mb | 4,300 |
| *S. cerevisiae* (효모) | 12 Mb | 6,000 |
| *Arabidopsis* | 135 Mb | 27,000 |
| *Drosophila* | 180 Mb | 14,000 |
| *C. elegans* | 100 Mb | 20,000 |
| 인간 (*H. sapiens*) | **3.2 Gb** | ~20,000 (단백질 코딩) |
| 생쥐 | 2.8 Gb | ~22,000 |
| **양파 (*Allium cepa*)** | **16 Gb** | ? |
| 폐어 (*Protopterus*) | 130 Gb | ? |
| *Paris japonica* (식물) | 150 Gb | ? |

이게 **C-value paradox** 다. 양파가 인간보다 5배 큰 게놈을 가지고 있다. 단순히 "복잡할수록 큰 게놈" 이 아니다. 이유는:

- **반복서열 비율**: 게놈의 대부분은 반복서열·transposable element. 종별로 이 비율이 천차만별.
- **polyploidy**: 일부 식물은 4배체·6배체. 양파는 이걸로 일부 설명.
- **junk DNA?**: 한때 "잡종 DNA" 라 불렸지만, 적어도 일부는 기능적 (조절요소, lncRNA 등). 그러나 *대부분이 기능적이라는 주장* 은 여전히 논쟁.

인간 게놈 3.2 Gb 중:
- **단백질 코딩(exons)**: ~1.2% — 약 30 Mb
- **introns + UTR**: ~25%
- **반복서열(repeats)**: ~50% (Alu 11%, L1 17%, LTR 8%, satellite 등)
- **나머지 비코딩**: ~24% — 인핸서, lncRNA, *기능 불명*

### 3.2 코딩 vs 비코딩

```
인간 게놈 (3.2 Gb)
├── 단백질 코딩 영역 (exome) ~ 1-2%
│   └── ~20,000 유전자, 평균 8-9 exons
├── intron + UTR ~ 25%
├── 반복서열 ~ 50%
│   ├── SINE (Alu 등) ~ 13%
│   ├── LINE (L1 등) ~ 21%
│   ├── LTR retrotransposon ~ 8%
│   ├── DNA transposon ~ 3%
│   ├── satellite (centromere, telomere) ~ 5%
│   └── simple repeat ~ 1%
└── 기타 비코딩 ~ 24%
    ├── 인핸서·프로모터 (cis-regulatory)
    ├── lncRNA·miRNA host gene
    └── 기능 불명 ("dark matter")
```

#### Exome (엑솜)

단백질 코딩 영역 전체. 약 1.2% 영역에서 단일 유전자 질환의 **85% 이상** 의 원인 변이가 발견된다. 이 효율 때문에 임상에서는 WGS 전에 **WES (whole exome sequencing)** 가 먼저 보편화되었다.

#### 반복서열의 분류

| 유형 | 길이 | 인간 게놈 비율 | 대표 |
|---|---|---|---|
| **SINE** (Short Interspersed Nuclear Element) | ~300 bp | 13% | **Alu** (영장류 특이, ~1.1M copy) |
| **LINE** (Long Interspersed Nuclear Element) | ~6 kb | 21% | **L1 (LINE-1)**, retrotransposon 능력 |
| **LTR retrotransposon** | ~10 kb | 8% | HERV (human endogenous retrovirus) |
| **DNA transposon** | varies | 3% | 대부분 비활성 |
| **Satellite DNA** | 단위 ~5-200 bp 반복 | 5% | α-satellite (centromere), telomeric repeat (TTAGGG) |
| **Simple repeat (microsatellite, STR)** | 단위 1-6 bp | 3% | (CAG)n, (CA)n; 법의학 활용 |
| **Segmental duplication** | > 1 kb, ≥ 90% 유사 | 5% | 진화·구조변이의 핫스팟 |

{: .note }
> **Barbara McClintock** 이 1940년대 옥수수에서 transposable element 를 발견했을 때 학계는 무시했다. 1983년 Nobel상 수상이 그녀의 늦은 정당화였다. 오늘날 우리는 transposon이 유전체 진화의 *주요 동력* 임을 안다.

#### 가성유전자 (Pseudogene)

원래 기능 유전자였다가 변이 누적으로 *기능을 잃은* 카피. 두 종류:

- **Processed pseudogene**: mRNA가 역전사되어 유전체로 다시 삽입 (intron 없음, polyA tail 흔적).
- **Non-processed pseudogene**: 유전자 중복(duplication) 후 한 카피가 망가짐.

인간에 약 12,000-14,000개. 일부는 *기능을 회복* 했거나(예: lncRNA로 작동), miRNA의 sponge로 작용. "쓸모없다" 라는 단순 분류가 깨지고 있다.

### 3.3 유전체 변이 (Genomic Variation)

#### SNP (Single Nucleotide Polymorphism)

한 염기가 다른 변이. 인구 빈도 ≥ 1% 면 *polymorphism*, < 1% 면 *rare variant* 라 부른다 (관습적 구분; 엄격한 정의는 학자마다 다름).

- 인간 두 사람 간 SNP 차이: 약 4-5 million (게놈의 0.1%).
- 대부분 silent하거나 *효과 미미*.
- *Tag SNP* — LD(linkage disequilibrium) 가 강한 영역에서 한 SNP를 대표로 쓰는 기법 (GWAS 시대 핵심).

#### Indel (insertion-deletion)

1 bp ~ 50 bp 길이의 삽입/결실. 50 bp 이상은 보통 SV로 분류.

- coding 영역의 indel은 *frameshift* 를 일으켜 거의 항상 LoF (loss-of-function).
- 비코딩 indel은 splice site·promoter 영향이 흔함.

#### CNV (Copy Number Variation)

큰 영역(보통 > 1 kb)의 *카피 수 변화*. 0 (homozygous deletion), 1 (hemi-deletion), 2 (normal), 3+ (duplication).

- 예: 22q11.2 deletion → DiGeorge syndrome.
- 정상인도 평균 100여 개 CNV 보유. *유해성은 영역마다*.

#### SV (Structural Variant)

50 bp 이상의 구조 변화. 종류:

| 종류 | 그림 | 효과 |
|---|---|---|
| **Deletion** | `[A B C D] → [A . . D]` | 유전자 결실, 조절 영역 손실 |
| **Duplication** | `[A B C] → [A B C B C]` | dosage effect, 신규 융합 |
| **Inversion** | `[A B C] → [A C' B']` | breakpoint가 유전자 파괴 |
| **Translocation** | chr1 + chr9 → BCR-ABL | 융합 단백질 (CML의 Philadelphia) |
| **Insertion** | retrotransposon 신규 삽입 | 유전자 파괴 |

SV는 short-read로는 *검출 자체가 어렵다*. Long-read·optical mapping·linked-read가 필요.

#### 모자이크 (Mosaicism) 과 키메라 (Chimerism)

한 사람의 세포가 *유전적으로 다르다* 는 사실.

- **Mosaicism**: 수정 후 세포 분열 과정에서 변이 발생. 한 사람의 일부 세포만 변이. 예: McCune-Albright (GNAS 모자이크).
- **Chimerism**: 두 개의 수정란이 융합 (이란성 쌍둥이가 한 몸으로). 두 유전체가 공존.
- 임상에서 *vanishing twin*, *blood chimerism* 등의 형태로 자주 발견.

#### Mobile element activity

L1 (LINE-1) 중 약 100개 카피가 *현재도 활성*. 새 세대마다 약 1개 신규 삽입 추정. 일부는 질병 원인 (혈우병 일부 케이스가 L1 삽입).

---

## 4. 세부 영역

### 4.1 비교유전체학 (Comparative Genomics)

여러 종의 게놈을 비교해 *보존*·*혁신*·*손실* 을 식별.

- **Synteny**: 종간에 유전자 순서가 보존된 블록. 닭과 인간의 chr1 일부는 같은 유전자 순서.
- **Ortholog vs Paralog**:
  - Ortholog — speciation으로 갈라진 같은 유전자 (인간 *HBB* vs 침팬지 *HBB*)
  - Paralog — duplication으로 갈라진 같은 유전자 (인간 *HBA* vs *HBB*)
- **Gene gain/loss**: 인간 lineage에서 *추가된* 유전자는 거의 없지만, 유전자가 *잃은* 사례는 많다. *MYH16* loss (4 mya) → 턱 근육 약화 → 두개골 확장 가설.
- **Accelerated regions**: HAR (Human Accelerated Region) — 침팬지까지 보존이었다가 인간에서 급변. HAR1은 뇌 발달 lncRNA.

### 4.2 인구 유전체학 (Population Genomics)

- 1000 Genomes, gnomAD, UK Biobank, All of Us, KoGES 등이 데이터 기반.
- **MAF (minor allele frequency)** 분포: rare (<1%), low-frequency (1-5%), common (>5%).
- **LD (Linkage Disequilibrium)**: 두 변이가 *함께 유전될 확률* — recombination, mutation rate, drift, selection으로 결정. Block 구조가 GWAS의 통계적 기반.
- **F_ST**: 인구 간 분화도. 0 = 동일, 1 = 완전 분리.

### 4.3 메디컬·임상 유전체학 (Clinical / Medical Genomics)

- **단일유전자질환(Mendelian disease)**: WES first. ACMG variant 분류 5-tier (P / LP / VUS / LB / B).
- **다유전자질환(Complex disease)**: GWAS, PRS.
- **약물유전체학(Pharmacogenomics)**: CYP2D6, TPMT, HLA-B*57:01 (abacavir HSR).
- **결핵·코로나 같은 감염병** 도 인간 측 유전체 영향 (예: TLR3 결손 → severe COVID).

### 4.4 메타게놈학 (Metagenomics)

환경(토양·해양·장)에서 추출한 *모든* 미생물 DNA를 한 번에. 자세히는 [microbiomics](microbiomics).

- 16S rRNA 앰플리콘 vs **shotgun metagenomics**
- 도구: Kraken2, MetaPhlAn, MEGAHIT (assembly)
- 단일 종 분리 없이도 *함께 사는 미생물 카탈로그* 작성.

### 4.5 고대 DNA (Ancient DNA, aDNA)

- Svante Pääbo (2022 Nobel) — 네안데르탈인 게놈.
- 인간 비-아프리카 인구의 약 1-2% 네안데르탈 DNA. 멜라네시아인은 4-6% 데니소바.
- aDNA는 매우 단편화 (< 50 bp) 되고 *deamination* (C→T) 패턴이 시그니처.

### 4.6 개인 유전체 (Personal Genomics)

- **23andMe, AncestryDNA**: SNP array (~600k SNP) 기반. WGS 아님.
- **임상 WES/WGS**: 비진단성 케이스에서 약 30% 진단율.
- **DTC (direct-to-consumer)** 의 윤리·과학적 한계: PRS 해석, 친자 확인, 인종 추정 모두 *상당한 불확실성* 포함.

### 4.7 유전체 어셈블리 (Genome Assembly)

**De novo** — 참조 없이 reads만으로 게놈 재구성.

```
[reads] ─→ [overlap detection] ─→ [contig] ─→ [scaffold] ─→ [chromosome]
                                  ↑              ↑              ↑
                                  연속 서열       gap 있지만 순서 정함  최종
```

- **De Bruijn graph** (short-read; SPAdes, ABySS) vs **OLC** (long-read; HiCanu, Hifiasm).
- **Scaffold**: Hi-C, BioNano optical map, linked-read로 contig 연결.
- 메트릭: **N50** — contig 길이의 중앙값(누적). 클수록 좋음. T2T 인간은 chromosome-level (N50 = 100+ Mb).

### 4.8 어노테이션 (Genome Annotation)

게놈 위에 *무엇이 어디 있는지* 표시.

- **Gene finding**: *ab initio* (Augustus, GeneMark) + *evidence-based* (cDNA, EST, RNA-seq) + *comparative* (homology).
- **MAKER, BRAKER**: 통합 pipeline.
- **Manual curation**: HAVANA (EBI), RefSeq curators. *AI가 아직 못 따라옴*. GENCODE = automatic + manual.
- **Functional annotation**: GO terms, KEGG, Reactome, InterPro domain.

### 4.9 참조 게놈 빌드 (Reference Genome Builds)

| 빌드 | 출시 | 특징 |
|---|---|---|
| NCBI build 36 / hg18 | 2006 | 옛 자료 |
| GRCh37 / **hg19** | 2009 | 임상 자료 다수 여전히 |
| **GRCh38 / hg38** | 2013 | 현 표준 |
| GRCh38.p14 | 2022 | 패치 누적 |
| **T2T-CHM13 v2.0** | 2022 | 완전체, 단일 haplotype |
| **HPRC pangenome v1.0** | 2023 | 47 다양 haplotype 그래프 |

{: .warning }
> "chr1:12345"는 hg19와 hg38에서 *다른 위치* 다. liftover (CrossMap, UCSC LiftOver) 필수. 한국 임상 데이터에는 아직 hg19가 많이 남아 있다.

---

## 5. 주요 연구 방법

### 5.1 시퀀싱 기술의 진화

#### Sanger sequencing (1977)

dideoxy chain termination. ddNTP가 들어가면 사슬이 멈춤. 4개 lane에서 각 ddNTP 별로 길이를 읽음 → 서열.

- 정확도 매우 높음 (Q40+).
- 길이 ~ 800 bp.
- 비싸고 느림 (한 번에 한 쌍).
- 여전히 임상 *confirmation*, *MLST*, *PCR amplicon 확인* 에서 표준.

#### NGS — short-read (Illumina)

**Sequencing by synthesis (SBS)** with reversible terminator.

```
flowcell → cluster generation (bridge amplification) → SBS cycle:
  [add 4 fluorescent dNTPs, image, cleave, repeat] × 100-300 cycles
```

- read 길이: 50-300 bp.
- error rate: ~0.1% (Q30+).
- throughput: NovaSeq X 한 run = 16 Tb (Tera-base).
- 비용: $1000 / 30x WGS (2024-2025).

#### Long-read — PacBio HiFi

**Single Molecule Real-Time (SMRT)** sequencing.

- DNA가 ZMW (zero-mode waveguide) 안 polymerase에 의해 합성될 때 형광 nucleotide 통합을 실시간 관찰.
- **HiFi reads**: 같은 분자를 여러 번 circular 통과 → consensus → Q30+ 정확도, 평균 15-25 kb.
- 구조변이·반복영역·메틸화(5mC, 6mA) 동시 검출.

#### Long-read — Oxford Nanopore (ONT)

DNA가 protein nanopore를 *통과* 할 때 일어나는 *전류 변화* 를 측정.

- read 길이: 평균 10-50 kb, ultra-long 1+ Mb 가능.
- 정확도: 단일 read Q15-20, 그러나 빠르게 개선 중 (R10.4 kit).
- *장점*: 휴대용 (MinION), 실시간 데이터, 메틸화 동시.
- *단점*: 에러 패턴이 systematic (homopolymer).

| 기술 | 길이 | 정확도 | 비용 / Gb | 강점 |
|---|---|---|---|---|
| Sanger | 800 bp | Q40+ | $$$$ | 정확도 |
| Illumina | 100-300 bp | Q30+ | $ | throughput, 비용 |
| PacBio HiFi | 15-25 kb | Q30+ | $$ | 정확도 + 길이 |
| ONT | 10-1000 kb | Q15-25 | $ | 길이, 실시간, 휴대성 |

### 5.2 비용 곡선

NIH NHGRI의 cost-per-genome 그래프는 *Moore's Law보다 빠르게* 떨어진다. 2001년 $100M → 2007년 $10M → 2014년 $1000 → 2025년 $200 (consumer-facing). $1 genome은 2026-2028년 도달 예상.

{: .tip }
> 비용이 떨어진다고 *모든 임상 문제가 해결되지는 않는다*. 시퀀싱 자체는 cheap이지만, **해석** 의 비용·시간·전문성은 그대로다. 변이 1개에 *임상적 의미* 부여하기까지 큐레이터 1명-시간 단위.

### 5.3 게놈 변이 카탈로그 — Variant Calling

워크플로우 표준:

```
FASTQ ─→ BWA-MEM2 / minimap2 ─→ BAM
                                ├→ GATK Best Practices
                                │   ├→ MarkDuplicates
                                │   ├→ BQSR
                                │   └→ HaplotypeCaller → GVCF → JointGenotyping → VCF
                                ├→ DeepVariant (CNN) → VCF
                                └→ SV calling: Manta, Delly, GRIDSS
```

자세한 도구·코드는 [for-ai/data/genomics](../for-ai/data/genomics) 와 [for-ai/tasks/variant-calling](../for-ai/tasks/variant-calling) 참조.

### 5.4 게놈 단위 비교 — Alignment, Liftover

- **whole-genome alignment**: LAST, Cactus (HAL), Minimap2 (asm5/asm10/asm20 모드).
- **Liftover**: UCSC LiftOver (chain file 기반), CrossMap.
- **graph-based 비교**: vg, Minigraph.

### 5.5 어노테이션 도구

| 도구 | 용도 |
|---|---|
| Augustus, GeneMark, SNAP | *ab initio* gene finder |
| MAKER, BRAKER, FunGAP | 통합 pipeline |
| Ensembl/VEP, SnpEff, ANNOVAR | 변이 영향 예측 |
| InterProScan | 단백질 도메인 |

---

## 6. 현재 미해결 문제

### 6.1 "비코딩 80%가 기능적인가?"

ENCODE 2012 발표: "비코딩 영역의 80%가 적어도 한 생화학적 기능 (예: 전사된다, 단백질이 결합한다)". Dan Graur의 반론: "*biochemical function* ≠ *evolutionary function*. 진화 보존을 기준으로 보면 약 8-9% 만 진정한 기능적."

20년 가까운 논쟁이지만 핵심은 **기능의 정의** 문제다. 자세히는 [functional-genomics](functional-genomics).

### 6.2 dark matter — 기능 미상 영역

게놈의 상당 부분은 *조절요소도 아니고 코딩도 아닌* 영역이다. 단순 junk인지, 우리가 아직 모르는 기능이 있는지 미해결.

### 6.3 구조변이의 임상 영향

short-read 시대에는 SV가 *놓쳐졌다*. long-read·pangenome 시대에 들어와 일반인의 SV 짐(burden)이 이전 추정보다 *훨씬 큼* 이 밝혀지는 중. 임상적 의미 부여는 아직 초기.

### 6.4 인종 다양성 — Reference bias

GRCh38은 주로 유럽계 게놈 기반. 비유럽 인구에서 *artifact variant* 가 흔히 발견된다. Pangenome이 해결책이지만 임상 채택은 더디다.

### 6.5 Missing heritability

GWAS가 발굴한 변이로 설명되는 형질 분산은 *기대치보다 훨씬 적다*. 예: 키는 heritability ~80%인데 GWAS hits로는 ~25%만 설명. *rare variant*, *epistasis*, *GxE*, *epigenetic*, *데이터 양*, *모델 부족* 등 후보 가설.

### 6.6 데이터 통합·접근

UK Biobank, All of Us, gnomAD 등 거대 코호트가 등장했지만 *국가별 데이터 주권*, *개인정보 보호*, *동의 범위* 등 윤리·법적 문제. 한국에서는 **KoGES, K-CURE, NBK** 가 진행 중.

### 6.7 GINA·생명윤리법

- **GINA** (Genetic Information Nondiscrimination Act, 2008, 미국): 고용·건강보험에서 유전 정보 차별 금지. 단 *생명보험·장애보험* 은 미포함.
- **한국 생명윤리 및 안전에 관한 법률**: 유전자 검사기관 등록, 동의 의무, 잔존 검체 활용 규정.
- 임상·소비자 유전체의 경계가 모호해지면서 *재해석 통지 의무* 등 새 문제 부상.

---

## 7. 미래 방향

### 7.1 DNA Foundation Model 시대

Evo, Evo-2, Nucleotide Transformer, HyenaDNA, Caduceus 등이 *게놈 전체를 한 model로* 학습하기 시작. 자세한 모델 비교는 [for-ai/data/genomics](../for-ai/data/genomics).

- 응용: 변이 효과 zero-shot 예측, 비코딩 변이 해석, *synthetic biology* 디자인.
- 한계: 컨텍스트 길이 vs 메모리, *진화* 정보를 어떻게 통합할지.

### 7.2 Pangenome → Personal Reference

장기적으로는 각자 *자기 자신의* diploid pangenome을 갖게 될 가능성. *상대적 변이* 라는 개념 자체가 약화.

### 7.3 임상 WGS 보편화

- 신생아 스크리닝(NBS)이 PKU·galactosemia 같은 ~50개 질환 패널에서 *WGS-based* 로 전환 중 (NIH Bridge2AI, NSIGHT).
- *Trio WGS* 가 mendelian 진단의 표준.
- 약물 PGx WGS 통합 보고서가 처방 시점에 *결정 지원*.

### 7.4 Long-read 표준화

PacBio HiFi + ONT R10이 *Illumina를 대체* 할 가능성. 특히 임상 SV·메틸화 시장에서.

### 7.5 합성 게놈 (Synthetic Genomics)

- 2010 *Mycoplasma mycoides* 합성 게놈 (Venter group).
- 2023 효모 *Sc2.0* — 합성 효모 16 chromosome 완성.
- 장기적으로 *디자인된 미생물* 산업 진입.

### 7.6 AI와 임상 의사결정

AlphaMissense (DeepMind, 2023) — 미세 변이 71M개 pathogenicity 예측. ACMG 분류와 통합 시점이 도전.

### 7.7 윤리·정책

- *Genetic privacy* — gnomAD에 본인 정보가 있을 수 있다.
- *Genomic discrimination* — 보험·고용에서의 새로운 형태.
- *Embryo screening (PGT-P)* — IVF에서 polygenic score 기반 배아 선택, *eugenics* 우려.
- *Germline editing* — He Jiankui (2018) 사건 이후 모라토리엄 지속.

---

## 8. 참고

### 교과서

- **Strachan & Read, *Human Molecular Genetics*** (5th ed.) — 인간 유전체학 표준 교재.
- **Lewin's *Genes XII*** — 분자 + 유전체 통합 교과서.
- **Brown, *Genomes 4*** — 유전체학 입문, 잘 정리됨.
- **Hartl & Clark, *Principles of Population Genetics*** — 인구 유전 통계 기초.

### 핵심 논문·자료

- International Human Genome Sequencing Consortium. *Nature* (2001). — HGP draft.
- Venter et al. *Science* (2001). — Celera draft.
- Nurk et al. *Science* (2022). — T2T-CHM13 complete genome.
- Liao et al. *Nature* (2023). — HPRC pangenome.
- ENCODE Project Consortium. *Nature* (2012, 2020). — ENCODE summary.
- Karczewski et al. *Nature* (2020). — gnomAD v2.

### 데이터·도구

- **NCBI / ENA / DDBJ** — 1차 sequence 저장소
- **Ensembl, UCSC Genome Browser, RefSeq, GENCODE** — annotation
- **gnomAD, dbSNP, ClinVar, OMIM** — 변이·임상
- **UK Biobank, All of Us, KoGES, NBK** — 코호트

### 사이트 내 관련 페이지

- [분자생물학 (Molecular Biology)](molecular-biology) — DNA 복제·전사·번역 기초
- [유전학 (Genetics)](genetics) — 단일유전자, 멘델
- [기능유전체학 (Functional Genomics)](functional-genomics) — 비코딩 기능·GWAS
- [전사체학 (Transcriptomics)](transcriptomics) — RNA 측면
- [후성유전체학 (Epigenomics)](epigenomics) — DNA 메틸화·히스톤
- [암유전체학 (Cancer Genomics)](cancer-genomics) — 종양 측면
- [미생물체학 (Microbiomics)](microbiomics) — 메타게놈
- [for-ai/data/genomics](../for-ai/data/genomics) — 도구·코드·AI 모델
- [for-ai/tasks/variant-calling](../for-ai/tasks/variant-calling) — variant calling 실전

---

*최종 갱신: 2026-06-01*
