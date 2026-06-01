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

| 신체 부위 | 추정 cell 수 | 무게 | 대표 phyla |
|---|---|---|---|
| **장(Gut)** | ~3.8 × 10¹³ | **1-2 kg** (성인) | Bacteroidetes, Firmicutes |
| 구강(Oral) | ~1.0 × 10¹² | ~20 g | Streptococcus, Veillonella |
| 피부(Skin) | ~1.0 × 10¹² | ~200 g (표피 ~2 m²) | Cutibacterium, Staphylococcus |
| 질(Vagina) | ~10¹¹ | ~20 g | Lactobacillus dominant |
| 호흡기(Respiratory) | ~10¹⁰-11 | 적음 | 다양 |

#### 정량적 사실들

- 성인 gut: **300-500 species가 빈번**, 한 사람당 detect되는 unique species ~1000+, OTU/ASV 단위로 수만 개.
- Gut microbiome genome 총합 — **microbial gene** 3-10 × 10⁶ unique gene catalogue (사람 게놈 2만 유전자의 ~100-500배 functional repertoire).
- 평균 사람의 gut microbiome 절반은 — 다른 사람과 공유되지 않는 strain.
- 출생 시 무균 → 5세까지 성인-유사 community → 노년기까지 상대적으로 안정.
- 식이 변화 (high-fiber → ketogenic 등) 시 — 24-48시간 안에 community 비율 크게 변동(David et al. 2014 *Nature*).
- Antibiotic 1주 코스 후 — Bifidobacterium·Lactobacillus 회복까지 평균 6-12개월, 일부는 영영 회복 안 됨.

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

**중요 phyla (gut) — 대표 종 + 기능**:

| Phylum (구 → 신) | 대표 family/genus | 대표 종 + 기능 |
|---|---|---|
| **Firmicutes** → Bacillota | Lachnospiraceae, Ruminococcaceae, Lactobacillaceae, Clostridiaceae | *Faecalibacterium prausnitzii* (butyrate producer #1, 항염 — IBD 환자에서 감소) <br> *Roseburia intestinalis* (butyrate) <br> *Lactobacillus rhamnosus, L. plantarum* (probiotic) <br> *Clostridium difficile* (병원성, antibiotic-associated colitis) <br> *Clostridium scindens* (secondary bile acid 7α-dehydroxylation — C. difficile 억제) |
| **Bacteroidetes** → Bacteroidota | Bacteroidaceae, Prevotellaceae | *Bacteroides fragilis* (capsular polysaccharide PSA → Treg induction via TLR2) <br> *B. thetaiotaomicron* (polysaccharide utilization loci, mucus·dietary fiber 분해) <br> *Prevotella copri* (식이섬유 풍부 식이에 우세, 한국·일본 ↑) |
| **Actinobacteria** → Actinomycetota | Bifidobacteriaceae | *Bifidobacterium infantis* (모유 영아 dominant, HMO 분해) <br> *B. longum*, *B. adolescentis* (probiotic) |
| **Proteobacteria** → Pseudomonadota | Enterobacteriaceae | *Escherichia coli* (대부분 commensal; 일부 pathogenic — EHEC O157:H7, ETEC, UPEC) <br> *Salmonella enterica*, *Shigella* (병원성) |
| **Verrucomicrobia** → Verrucomicrobiota | Akkermansiaceae | ***Akkermansia muciniphila*** (mucin 분해, mucus layer 두께 조절, 비만·당뇨 보호, **anti-PD-1 면역치료 반응 예측 인자**) |
| Fusobacteria → Fusobacteriota | Fusobacteriaceae | *Fusobacterium nucleatum* (구강 commensal — 대장암 종양 내 enriched, FadA·Fap2 adhesin이 E-cadherin·Gal-GalNAc receptor 결합) |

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

#### 3.7.1 분자 메커니즘 상세

**SCFA 생산 — 식이섬유 발효 경로**:
- 식이섬유(resistant starch, inulin, β-glucan) → 대장에서 saccharolytic fermentation.
- **Acetate** (C2): 거의 모든 anaerobic 균(Bacteroides, Bifidobacterium). 가장 흔함, 혈중으로 흡수되어 간·근육 대사.
- **Propionate** (C3): Bacteroidetes의 succinate pathway 또는 acrylate pathway. 간 gluconeogenesis 억제 → 인슐린 감수성 ↑.
- **Butyrate** (C4): *Faecalibacterium*, *Roseburia*, *Eubacterium rectale* 의 butyryl-CoA:acetate CoA-transferase 경로. **Colonocyte 에너지의 60-70%**. HDAC inhibitor 작용 → Treg의 *FOXP3* enhancer demethylation → peripheral Treg induction (Arpaia 2013 *Nature*, Furusawa 2013 *Nature*). GPR43/GPR109A G-protein-coupled receptor signal로 anti-inflammatory.

**Bile acid 대사 — primary → secondary**:
```
[Liver]
  Cholesterol
    ↓ (CYP7A1, CYP27A1)
  Primary bile acids: Cholic acid (CA) + Chenodeoxycholic acid (CDCA)
    ↓ (conjugation with glycine/taurine, 담즙 분비)
  Glycocholate / Taurocholate
    ↓ (소장 흡수 95% — enterohepatic circulation)
    ↓ (5% 대장 도달)
[Colon]
  ↓ (BSH = bile salt hydrolase — Lactobacillus, Bifidobacterium)
  Deconjugated: CA, CDCA
    ↓ (7α-dehydroxylation — *Clostridium scindens*,
       *Clostridium hiranonis*, *Eubacterium* spp.
       다단계 — bai operon: baiCD, baiE, baiF, baiH 등 8 gene)
  Secondary bile acids: Deoxycholic acid (DCA), Lithocholic acid (LCA)
    ↓
  FXR (*NR1H4*) ligand → liver bile acid 합성 음성 feedback
  TGR5 (*GPBAR1*) → enteroendocrine L cell의 GLP-1 분비
  DCA/LCA → C. difficile germination 억제 (FMT의 핵심 기전)
```

**TMA → TMAO pathway**:
```
Dietary choline (계란, 간, 유제품)
Dietary L-carnitine (적색육)
Phosphatidylcholine
       ↓
[ Gut microbe — Eggerthella lenta, Clostridium asparagiforme,
                Anaerococcus hydrogenalis, Edwardsiella tarda 등
                CutC/D, CntA/B enzyme ]
       ↓
  TMA (Trimethylamine, 휘발성 — 생선 비린내)
       ↓ (portal vein → liver)
[ Hepatic FMO3 (Flavin Monooxygenase 3) ]
       ↓
  TMAO
       ↓ (혈류 → 신장 배설)
  죽상경화증 (atherosclerosis) 위험 ↑ — Wang et al. 2011 *Nature*
```

**Tryptophan 대사 — 세 갈래**:
1. **Kynurenine pathway** (host IDO1, IDO2 + microbe) — quinolinic acid → NAD+. IDO1은 Treg induction.
2. **Serotonin (5-HT)** — host enterochromaffin cell에서 TPH1으로 합성. Gut 5-HT가 전체의 90%. 일부 microbe (*Clostridium sporogenes*, spore-forming)가 host enterochromaffin의 5-HT 생산 자극.
3. **Indole 경로** — microbe의 tryptophanase (TnaA) → indole. 추가 변환으로 IPA (indole-3-propionic acid), IAA (indole-3-acetic acid), ILA (indole-3-lactic acid). **AhR (Aryl hydrocarbon Receptor)** ligand로 작용 → IL-22 분비 → barrier function 강화 + Reg3γ antimicrobial peptide induction.

### 3.8 Host-microbe 상호작용의 layer

1. **Barrier integrity** — mucin layer (MUC2, goblet cell이 분비, gut에서 두 층 — inner sterile + outer microbe-permissive), tight junction (claudin, occludin, ZO-1).
2. **Immune education** — gut-associated lymphoid tissue (GALT: Peyer's patch, mesenteric LN, lamina propria T/B cell), Treg induction (butyrate → *FOXP3* enhancer).
3. **Metabolic** — SCFA, vitamin K (*Bacteroides*가 menaquinone 합성), vitamin B12 (*Lactobacillus*, *Bifidobacterium* — 사실 인간 흡수 가능량은 회장 distal에서만 — 미생물 합성 vit B12는 대부분 배설), folate, biotin.
4. **Endocrine-like** — enteric nervous system, vagus nerve 직접 연결.
5. **Drug metabolism** — digoxin (Eggerthella), irinotecan, levodopa.
6. **Pathogen exclusion (colonization resistance)** — 분자 기전:
   - **Bile acid 매개**: Clostridium scindens 등이 primary → secondary bile acid 전환 → DCA가 *C. difficile* spore germination 억제. Antibiotic으로 C. scindens 소실 시 → DCA ↓ → C. difficile bloom.
   - **Carbohydrate niche 점유**: Bacteroides가 mucin O-glycan 분해 niche를 점유 → Salmonella 등 invader 점유 차단.
   - **Antimicrobial peptide (Reg3γ, defensin)** — host Paneth cell이 분비, segmented filamentous bacteria 등 commensal에 의해 induction.
   - **pH 조절** — lactate (Lactobacillus가 vaginal에서, gut의 일부) → acidic pH → 병원체 성장 억제.
   - **Type VI secretion system (T6SS)** — Bacteroides 일부가 다른 균을 contact-dependent killing.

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

**임상 응용 — 분자 사례**:

**1. *Clostridioides difficile* infection (CDI)**:
- 항생제 후 colonization resistance 손실 → C. difficile spore germination → vegetative cell이 toxin A (TcdA, enterotoxin) + toxin B (TcdB, cytotoxin) 분비 → Rho-GTPase glucosylation → tight junction 붕괴 + pseudomembranous colitis.
- FMT 효능 ~85-90% (recurrence 환자 RCT, van Nood 2013 *NEJM*). 핵심 mediator: secondary bile acid 복원 (Clostridium scindens) — DCA가 spore germination 차단.
- **Rebyota (RBX2660, 2022 FDA)**: 정제 microbiota suspension, enema 투여.
- **Vowst (SER-109, 2023 FDA)**: spore-forming Firmicutes 30 균주, oral capsule.

**2. IBD (Crohn's, UC)**:
- **Faecalibacterium prausnitzii** ↓ (특히 ileal CD), butyrate ↓ → colonocyte 에너지 부족 + Treg ↓ + Th17 ↑.
- **Adherent-Invasive *E. coli* (AIEC, NRG857c, LF82 strain)** — CD 환자 ileum에서 enriched. CEACAM6 (host glycoprotein) 결합으로 부착.
- **mucin layer thinning** + bacterial translocation → systemic NOD2/CARD15 signaling (CD risk allele *NOD2* R702W·G908R·L1007fs).
- 임상: vedolizumab (anti-α4β7 integrin) — gut-homing T cell 차단.

**3. CRC (colorectal cancer)**:
- ***Fusobacterium nucleatum*** ↑ in tumor — FadA adhesin이 E-cadherin 결합 → β-catenin nuclear translocation → Wnt target induction. Fap2가 Gal-GalNAc (종양 표면 expressed) 결합 → MDSC·TAM recruitment. Castellarin 2012, Kostic 2012 *Genome Res*.
- ***pks*+ E. coli** — **colibactin** (NRPS-PKS hybrid genotoxin) 생산 → DNA crosslink → SBS88 mutational signature → CRC mutation 패턴 (Pleguezuelos-Manzano 2020 *Nature*).
- *Bacteroides fragilis* enterotoxigenic (ETBF) strain — fragilysin (BFT) zinc metalloprotease → E-cadherin cleavage → Wnt + NF-κB 활성.

**4. 면역치료 반응** — Akkermansia, Bifidobacterium, Faecalibacterium (앞서 5.10 참조).

**5. 비만·대사질환**:
- Firmicutes/Bacteroidetes 비율 — 초기 Turnbaugh 2006 *Nature* 보고, 후속에서 일관성 약함 — 식이 confounder.
- 다양성 ↓ + LPS-producing 균 ↑ (Akkermansia ↓) → "metabolic endotoxemia" — TLR4 activation → 저강도 만성 염증.
- **Christensenella minuta** — lean 표현형 연관, heritable.
- TMAO ↑ → 동맥경화 risk.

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

200+ species 보고. 영아 gut의 seeding source.

**HMO (Human Milk Oligosaccharide) 분자**:
- 모유의 lactose, 지방 다음으로 풍부한 성분 — 5-15 g/L. 200+ unique structure.
- **2'-FL (2'-fucosyllactose)**: 가장 흔함, FUT2 (secretor) gene-dependent. *FUT2* nonsecretor (~20% 인구)는 2'-FL 부재.
- **3-FL, LDFT, LNFP**: fucosylated.
- **3'-SL, 6'-SL, LST-a**: sialylated.
- **LNT, LNnT**: type I/II core.

**Bifidobacterium infantis의 진화적 적응**: *B. infantis*는 **HMO 클러스터 (HMO-1, HMO-2)** 라는 35 kb 유전자 cluster — fucosidase, sialidase, N-acetylhexosaminidase, β-galactosidase, HMO transporter (oligosaccharide ABC transporter) — 를 진화시켜 HMO 거의 모든 종류를 분해 가능. **다른 균(B. longum 일부, B. breve)** 은 일부만. 모유 수유 영아의 gut에서 *B. infantis*가 dominant(50%+)인 이유.

**임상 응용 — EVC001**: *B. infantis* EVC001 strain probiotic + 모유 수유 → 영아 gut microbiome 정상화, allergy 예방 시도. Henrick 2021 *Cell* — 산업화 사회 영아의 *B. infantis* 손실(antibiotics, C-section) → re-introduction 효능 보고.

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

**김치 발효 dynamics — 분자 단계**:
1. **Day 0-1** (호기성 단계): 채소 표면의 *Pseudomonas*, *Erwinia* 등 호기성 균이 일시 우세 → 산소 소비.
2. **Day 1-5** (heterolactic fermentation): ***Leuconostoc mesenteroides*** dominant. heterofermentative pathway로 glucose → lactate + acetate + ethanol + CO₂. pH 6.0 → 4.5로 하강. 김치 특유의 신선한 신맛.
3. **Day 5-20** (homolactic fermentation): pH 하강에 적응한 ***Lactobacillus sakei***, ***L. plantarum***, ***Weissella koreensis***(한국 김치 특이) 우세. homofermentative → lactate 위주. pH 4.0 부근.
4. **Long fermentation**: *L. brevis*, *L. acidipiscis*. 과산화 시 — soft, mushy.

> Park et al. (2023) — 한국 김치 156개 sample shotgun metagenomics: *W. koreensis*가 한국 김치 특이 marker. 일본 kimchi(상업), 중국 paocai와는 community structure가 다름.

**된장·청국장 — 콩 발효의 분자생물학**:
- 메주(콩 + Aspergillus, Bacillus mix) → 된장 — *Aspergillus oryzae* 효소 (amylase, protease)가 콩 단백질을 amino acid·peptide로 가수분해 → *Bacillus subtilis*, *B. licheniformis*가 추가 발효 → 발효 amino acid + GABA·polyamine 생산.
- 청국장 (40-50°C 단기 발효): *B. subtilis* var. natto-like → poly-γ-glutamate (점성) + nattokinase (fibrinolytic enzyme).
- Yogurt, cheese, wine, sourdough — 발효 starter culture의 게놈학.

### 4.3 측정 기술 — 깊이 들어가기

#### 4.3.1 16S rRNA gene sequencing

박테리아 모두 가지는 보존된 유전자(rRNA small subunit, ~1542 bp). 보존(conserved) 영역과 가변(variable) 영역이 alternating으로 박혀 있다 — **V1, V2, V3, V4, V5, V6, V7, V8, V9의 9개 variable region**. Conserved region에 universal primer 두고 → variable region 증폭 → sequencing → DB와 비교.

```
5'─ V1 ─ V2 ─ V3 ─ V4 ─ V5 ─ V6 ─ V7 ─ V8 ─ V9 ─3'
   |    ↑       ↑        ↑                    |
   27F  338F    515F     907R               1492R
                 V3-V4 amplicon (~460 bp)
                 V4 amplicon (~253 bp, EMP 표준)
```

| Region | 특성 | 대표 primer |
|---|---|---|
| **V3-V4** | 가장 흔히 사용. ~460 bp. genus-level 분류에 충분. | 341F (CCTACGGGNGGCWGCAG) + 805R (GACTACHVGGGTATCTAATCC) |
| V4 | 짧음(~253 bp), Illumina MiSeq 2×250 single read에 잘 맞음. EMP 표준. | 515F (Parada) + 806R (Apprill) |
| V1-V3 | 충치 (oral) 연구에서 자주 | 27F + 534R |
| V6-V9 | niche, 일부 archaea도 | 928F + 1492R |
| **Full-length 16S** | PacBio HiFi, ONT — species/strain resolution | 27F + 1492R |

**왜 V3-V4가 가장 인기 있나**:
- *E. coli* 좌표 기준 V3 (positions 433-497) + V4 (576-682) 가 보존-가변 균형이 좋음.
- 거의 모든 박테리아 phylum cover.
- Bifidobacterium 같은 일부 균은 V4 single에서 잘 안 잡힘 → V3-V4가 보완.
- MiSeq paired-end 300 (PE300)로 cover 가능.

**여전한 한계**:
- *Lactobacillus*, *Streptococcus* 같이 16S가 매우 비슷한 close species는 V3-V4로도 구분 곤란 → species-level이 모호.
- **Full-length 16S** (PacBio HiFi CCS, ONT R10.4) → ~99% accuracy, species/strain 가능 — 2020년 이후 표준화 진행 중.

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

#### 4.4.2 Gut-brain axis — 분자 layer

**1. Vagus nerve — 가장 직접적**:
- Vagal afferent (gut → brain) — gut의 mechanoreceptor + chemoreceptor.
- Enteroendocrine cell (EEC)이 microbial 신호 sensing → vagal afferent로 전달. Kaelberer et al. 2018 *Science* — EEC가 synapse-like contact를 vagal neuron과 형성 (neuropod cell).
- *Lactobacillus rhamnosus* JB-1 → vagus 통해 mouse anxiety 감소 (Bravo 2011 *PNAS*) — vagotomy 시 효과 사라짐.

**2. Microbial neurotransmitter·precursor**:
- **GABA** — *Lactobacillus brevis*, *L. paracasei*, *Bifidobacterium adolescentis*가 glutamate decarboxylase (gadB)로 합성. 직접 BBB 통과는 미미하나 vagus 매개.
- **Serotonin (5-HT)** — gut의 90%는 EC cell에서 합성 (TPH1). *Clostridium sporogenes* 등 spore-forming 균이 host EC의 5-HT 합성 자극.
- **Dopamine, norepinephrine precursor** — *E. coli*, *Bacillus* 균종.
- **SCFA (butyrate, propionate)** — vagus + 일부 BBB 통과 → microglia 분화에 영향. Erny et al. 2015 *Nat Neurosci* — germ-free mouse는 microglia가 immature.
- **Tryptophan metabolite (kynurenine, indole, IPA)** — kynurenine은 BBB 통과 → quinolinic acid (excitotoxic) → 우울증·인지기능 가설.

**3. LPS → systemic inflammation → BBB → microglia**:
- LPS (gram-negative outer membrane)가 leaky gut에서 systemic으로 → TLR4 → low-grade inflammation.
- 노화·치매에서 BBB integrity 감소 → LPS 통과 → microglia M1-like 활성.

**4. 임상 사례**:
- **Autism** — *Sutterella*, *Clostridia* 차이 보고. Kang 2017 (FMT pilot) — 일부 GI·behavior 호전. 인과는 미입증, ASF (Autism Spectrum Foundation) RCT 진행.
- **Parkinson** — gut symptom (변비)이 운동증상보다 평균 10-20년 선행. **α-synuclein aggregation이 gut enteric nervous system에서 시작** → vagus 통해 brainstem dorsal motor nucleus → SN으로 spread (Braak 가설). Sampson 2016 *Cell* — α-syn transgenic mouse를 PD 환자 stool로 colonization → 운동증상 악화. *Akkermansia*, *Lactobacillus* 비율 차이.
- **Depression** — F. prausnitzii, Coprococcus ↓ 보고 (Valles-Colomer 2019 *Nat Microbiol*, Flemish Gut Flora Project).

#### 4.4.3 Drug metabolism — pharmacomicrobiomics

**구체 분자 메커니즘**:

| Drug | Microbe | 효소 | 효과 |
|---|---|---|---|
| **Digoxin** (CHF) | *Eggerthella lenta* (cgr operon) | Cgr2 reductase | 두 carbon double bond 환원 → dihydrodigoxin (inactive). Haiser 2013 *Science* — arginine으로 cgr 억제. |
| **Irinotecan** (CRC chemo) | *Bacteroides*, *Clostridium* | β-glucuronidase (GUS) | hepatic conjugate (SN-38G inactive) 재가수분해 → SN-38 toxic → 심한 설사. GUS inhibitor (Wallace 2010 *Science*) 시도. |
| **Levodopa** (Parkinson) | *Enterococcus faecalis* (TyrDC), *Lactobacillus brevis* | tyrosine decarboxylase | gut에서 dopamine으로 decarboxylate → BBB 통과 못 → brain 도달 ↓. Carbidopa가 host AADC만 차단하므로 microbial enzyme은 별도 문제. |
| **Brivudine** (HSV) | *Bacteroides thetaiotaomicron* | nucleotide phosphorylase | 5-fluorouracil 형성 → bone marrow toxicity (대만, 일본에서 사망 사례) |
| **Sulfasalazine** (IBD) | *Clostridium*, *Eubacterium* | azoreductase | azo bond 분해 → 5-ASA (active) — prodrug 활성화 — 약효의 핵심 |
| **Acetaminophen** | *Clostridium difficile*, *E. coli* | p-cresol 생성 (tyrosine 분해) | host SULT 효소 inhibition → APAP-S 결합 변화 |
| Anti-PD-1/L1 면역치료 | (앞서 5.10 참조) | — | Akkermansia, Bifidobacterium 등 — 반응 ↑ |

> Zimmermann et al. 2019 *Nature* — 76개 균주 × 271개 oral drug screen → **2/3의 약물이 적어도 한 균에 의해 변환됨**. 약물 반응 variability의 ~30%가 microbiome 기여 추정.

**Pharmacomicrobiomics 임상 도입**: GMRC (Gut Microbiome Reaction Code) 등 prototype — 약물 처방 전 환자 microbiome panel 평가 → 용량·약물 조정. 아직 표준화 미흡.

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

CRISPR (Clustered Regularly Interspaced Short Palindromic Repeats)는 — 박테리아의 phage 방어 시스템.

**역사 단계**:
- **1987, Ishino** — *E. coli iap* gene 옆 비정상 repeat sequence 첫 관찰 (당시 기능 불명).
- **2002, Jansen·Mojica** — 다양한 박테리아·고세균에서 같은 패턴 발견 → CRISPR 명명.
- **2005, Mojica·Pourcel·Bolotin** (각각 독립적으로) — CRISPR **spacer가 phage·plasmid origin** 임을 발견. "박테리아의 면역기억" 가설.
- **2007, Barrangou et al. (Danisco)** — *Streptococcus thermophilus*에서 — phage 노출 후 새 spacer 획득 → 그 phage 저항성 직접 증명.
- **2010-2011, Garneau, Sapranauskas** — Cas9이 spacer-guided DNA endonuclease.
- **2012, Jinek/Charpentier/Doudna *Science*** — Cas9 + tracrRNA + crRNA = sgRNA 단순화, in vitro RNA-guided cleavage 증명. 분자 메커니즘 해독.
- **2013, Cong/Mali/Zhang/Church *Science*** — human cell에서 작동 시연.
- **2020, Doudna & Charpentier 노벨 화학상**.
- **2023, Casgevy (exa-cel)** — 첫 CRISPR-기반 약물 FDA 승인 (sickle cell disease, β-thalassemia — *BCL11A* enhancer KO → fetal hemoglobin reactivation).

**분자 작동 (Type II CRISPR-Cas9)**:
```
[ 박테리아 게놈: CRISPR array ]
   leader - repeat - spacer1 - repeat - spacer2 - ... - cas9 - cas1 - cas2 ...
       ↓ (transcription)
   pre-crRNA → tracrRNA hybridize → RNase III + Cas9 → mature crRNA + tracrRNA
       ↓
   Cas9 + crRNA + tracrRNA ribonucleoprotein
       ↓ (target DNA: protospacer + adjacent PAM = NGG for SpCas9)
   crRNA가 protospacer base-pair → Cas9 활성화 → HNH (target strand) + RuvC (non-target) 절단
       ↓ blunt DSB → host repair (NHEJ → indel, HDR → precise edit)
```

**박테리아 종별 Cas variant**:
- **SpCas9** (*Streptococcus pyogenes*) — 가장 흔히 쓰임, PAM = NGG
- **SaCas9** (*Staphylococcus aureus*) — 작은 size, AAV 가능, PAM = NNGRRT
- **AsCas12a/Cpf1** (*Acidaminococcus*) — sticky end, T-rich PAM (TTTV)
- **CasΦ (Cas12j)** — 700 aa의 mini-Cas, phage origin
- **Cas13** — RNA target (Sherlock 진단)

미생물 게놈학이 인류 유전자 편집 도구를 만들어낸 가장 극적 사례 — **자연 phage-host arms race의 산물이 인류 의학의 도구가 됨**.

### 4.6 항생제 내성(AMR, Antimicrobial Resistance)

WHO가 21세기 최대 보건 위기 중 하나로 지목.

**Resistance mechanism — 분자 단계별**:

**1. Drug 분해 효소**:
- **β-lactamase** — penicillin·cephalosporin의 β-lactam ring 가수분해.
  - Class A (TEM, SHV, CTX-M) — serine active site, plasmid-encoded.
  - Class B (NDM, IMP, VIM) — metallo-β-lactamase (MBL), Zn²⁺ active, carbapenem 무력화.
  - Class C (AmpC) — cephalosporin 광범위.
  - Class D (OXA) — oxacillinase, OXA-48이 carbapenemase로 진화.
- **ESBL (Extended-Spectrum β-Lactamase)** — CTX-M-15가 글로벌 dominant variant. *E. coli*, *K. pneumoniae* 보유.
- **Carbapenemase** — KPC (Klebsiella pneumoniae carbapenemase, Class A), NDM (New Delhi metallo-β-lactamase, Class B). 거의 모든 β-lactam 무력화.
- **AAC, APH, ANT (aminoglycoside-modifying enzyme)** — acetyl/phospho/adenyl transferase로 aminoglycoside (gentamicin, amikacin) 수식.
- **Erm (erythromycin ribosomal methylase)** — 23S rRNA methylation → macrolide·lincosamide·streptogramin (MLSB) 결합 차단.

**2. Drug efflux pump**:
- AcrAB-TolC (RND family, *E. coli*) — broad spectrum.
- MexAB-OprM (*P. aeruginosa*).
- NorA, MepA (*S. aureus*).
- TetA, TetK — tetracycline-specific.

**3. Target modification**:
- **PBP2a** (mecA gene-encoded) → MRSA — methicillin·oxacillin 결합 affinity ↓.
- **23S rRNA point mutation** (A2058G) → macrolide resistance.
- **gyrA·parC mutation** → fluoroquinolone (ciprofloxacin) resistance.
- **rpoB mutation** → rifampin resistance (TB).
- **vanA gene cluster** → D-Ala-D-Lac substitution → vancomycin 친화도 1000배 ↓ → VRE.

**4. Permeability 감소**:
- Porin loss (OmpF, OmpC) → outer membrane 통과 차단 (gram-negative).
- LPS modification (lipid A 변형) — polymyxin (colistin) resistance, *mcr-1* plasmid-encoded.

**Horizontal transfer**: 대부분 위 mechanism은 plasmid·integron·transposon에 코드 → 종간 빠른 전파. **Hospital outbreak** 의 분자 추적 — strain typing (MLST, MLVA), plasmid sequencing.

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

**Gut virome 구성**:
- 박테리아보다 10배 많은 ~10¹⁴ VLP (Virus-Like Particle)/g feces.
- 99%+가 **박테리오파지** (대부분 dsDNA, Caudovirales — Myo·Sipho·Podoviridae).
- 일부 ssDNA (Microviridae), RNA virus (적음), 동물 virus (eukaryotic — picobirnavirus, anellovirus).

**대표 phage**:
- **Crassphage** (Dutilh 2014 *Nat Commun*) — gut의 가장 흔한 phage, ~50% 사람 보유, ~97 kb dsDNA. *Bacteroides* host. 처음에 metagenomic assembly로 발견(이름 = Cross-Assembly).
- **Microviruses (ΦX174-like)** — ssDNA, 5-6 kb.
- **Lambda-like phage** — *E. coli* lysogen.
- **Mu-like, T4-like, P22-like**.

**Phage life cycle**:
- **Lytic** — 빠른 복제 → host lysis. 박테리아 인구 조절.
- **Lysogenic** — host genome에 integration (prophage). Stress 시 induction → lytic. 박테리아 게놈의 10-20%가 prophage 유래.
- **Chronic (filamentous)** — host 없이 분비 (M13).
- **Pseudolysogenic** — 분리된 안정 상태.

**Phage therapy resurgence**: antibiotic resistance 위기 → phage-based therapy 재등장. ESKAPE pathogen 표적. Personalized phage cocktail 임상 사례 — Mallory Smith (CF + B. cepacia), Tom Patterson (multi-drug resistant Acinetobacter, Schooley 2017 *Antimicrob Agents Chemother*). 미국 IPATH, 폴란드 Hirszfeld Institute, Eliava Institute (Georgia)가 phage banking.

**도구**:
- **ICTV** taxonomy (가족·genus 표준)
- **VirSorter, VirSorter2** (Roux), **VIBRANT** (Kieft), **CheckV** (Nayfach) — viral contig identification
- **CrAssphage db**, **IMG/VR** (JGI), **GVD (Gut Virome Database)** — Gregory 2020 *Cell Host Microbe*
- **iPHoP, PhaTYP** — host prediction
- **vConTACT2, ViPTree** — viral cluster, phylogeny

> ~10⁹ VLP/g · 2 kg gut = ~2 × 10¹² phage/사람. 박테리아의 ~10-100배. 매일 ~10¹⁰ phage가 인체 점막을 통과 → gut homeostasis의 보이지 않는 layer.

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
- **KO-Cohort** — KOGES 연계 ~1만명 gut microbiome cohort, 한국인 dysbiosis baseline
- **KOBIC 장내미생물뱅크** — 한국생명공학연구원 운영, 분리 균주 보관
- **한국인 장내미생물 atlas** (KGMP, Korean Gut Microbiome Project) — 16S + shotgun
- **EzBioCloud** — ChunLab(현 EzBiome) 16S/genome DB, 한국 시작 — 100,000+ type strain
- **김치 microbiome** — *Leuconostoc mesenteroides*, *Lactobacillus sakei*, *L. plantarum*, *Weissella koreensis* (한국 김치 특이) 발효 dynamics
- **된장·청국장 microbiome** — *Bacillus subtilis*, *B. licheniformis* dominant
- **한국 발효식품 균주 DB** — 국립농업과학원, 식품안전정보원
- **GutMD-KR** — 한국 대장암 microbiome cohort
- KOGES 연계 gut microbiome 연구 (Seoul National Univ, KAIST, KRIBB)

### 5.10 면역치료 반응과 microbiome — 구체 사례

**3개 동시 *Science* (2018)**:
- **Gopalakrishnan et al.** (MD Anderson) — melanoma 환자 anti-PD-1 반응자에서 *Faecalibacterium* spp. (Ruminococcaceae) 풍부. 비반응자에서 Bacteroidales 풍부.
- **Routy et al.** (France/Gustave Roussy) — NSCLC, RCC 환자 — ***Akkermansia muciniphila*** 가 반응자에서 enriched. 비반응자 germ-free 마우스에 *A. muciniphila* oral 투여 → anti-PD-L1 반응 회복.
- **Matson et al.** (UChicago) — Bifidobacterium longum, Collinsella aerofaciens, Enterococcus faecium 등의 cocktail이 반응 연관.

**Davar 2021 *Science* — FMT RCT**: anti-PD-1 refractory melanoma 15명에 responder donor stool FMT → 6명에서 clinical response 회복. Responder의 microbiome 신호 transfer 확인 — **FMT가 면역치료 sensitivity 회복**.

**기전 가설**:
- *A. muciniphila*가 mucus layer 두께 유지 → barrier integrity → systemic inflammation 감소.
- SCFA (butyrate) → tumor-draining LN의 DC 활성화 → CD8+ T cell priming 강화.
- 일부 균이 cross-reactive antigen mimicry → tumor-reactive T cell 활성 (Bessell 2020 *Cell*).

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
