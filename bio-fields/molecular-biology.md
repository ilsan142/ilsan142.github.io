---
title: 분자생물학 (Molecular Biology)
parent: 생물학 분야별 (Bio Fields)
nav_order: 1
---

# 분자생물학 (Molecular Biology)
{: .no_toc }

생명을 **분자(molecule)** 의 언어로 다시 쓴 학문 — DNA·RNA·단백질이 어떻게 정보를 흘리고, 어떻게 그 흐름이 세포의 모든 일을 결정하는가.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. 분야 개요

**분자생물학(Molecular Biology)** 은 생명 현상을 **분자 수준의 정보 흐름** 으로 설명하려는 학문입니다.
"무엇이 살아있다는 것인가" 라는 질문에 대해, 분자생물학은 다음과 같이 답합니다.

> 살아있다는 것은 **DNA에 저장된 정보가 RNA를 거쳐 단백질로 번역되고, 그 단백질이 다시 세포의 모든 화학반응을 매개하면서 자기 자신을 재생산하는** 닫힌 회로다.

이 회로의 중심에 있는 단단한 원리가 바로 **중심원리(Central Dogma)** 입니다.
이 페이지는 모든 후속 챕터 — 유전체학, 전사체학, 단백질체학, 후성유전체학 등 — 가 사용하는 **어휘를 정의하는** 페이지입니다.
여기서 흐릿한 단어가 있으면 omics 페이지가 안 읽힙니다.

{: .important }
> 분자생물학은 "분자들의 카탈로그" 가 아닙니다. **분자들의 관계망(relational network)** 입니다.
> 한 분자가 다른 분자에 어떻게 신호를 보내고, 어떻게 변형되고, 어떻게 분해되는지 — 이 관계가 곧 생명입니다.

### 다른 분야와의 위치

| 분야 | 다루는 스케일 | 분자생물학과의 관계 |
|---|---|---|
| 생화학(Biochemistry) | 분자 + 화학반응 메커니즘 | 분자생물학의 **반응식** 측면 |
| 유전학(Genetics) | 형질의 유전 패턴 | 분자생물학의 **결과** 측면 |
| 세포생물학(Cell Biology) | 세포 단위 구조·기능 | 분자생물학의 **공간적 맥락** |
| 분자생물학 (현재) | DNA→RNA→Protein 정보 흐름 | **정보 흐름 자체** |

---

## 2. 역사와 이정표 (Milestones)

분자생물학의 역사는 곧 **20세기 후반 생명과학의 역사** 와 거의 같습니다.

### 2.1 초기 (1869~1944) — DNA가 유전 물질이라는 충격

| 연도 | 사건 | 의의 |
|---|---|---|
| 1869 | Friedrich Miescher, "nuclein" 분리 | DNA의 첫 분리 (백혈구에서) |
| 1928 | Frederick Griffith, **transformation 실험** | 죽은 균에서 살아있는 균으로 형질 이전 — 어떤 "transforming principle" 존재 |
| 1944 | Avery·MacLeod·McCarty | transforming principle = **DNA** 라고 증명. 하지만 학계는 회의적 (DNA는 너무 단순해 보였음, 단백질이 유전체일 거라 믿었음) |
| 1952 | Hershey-Chase 실험 | 바이러스의 **DNA**만 세포로 들어감 (단백질은 바깥). DNA = 유전 물질 확정 |

{: .note }
> Avery 등의 1944년 논문이 결정적이었음에도 1950년대 초까지 "단백질이 유전 물질" 이라는 입장이 살아남았던 이유: 당시 알려진 단백질은 20종 아미노산 → 거의 무한한 조합 가능, DNA는 4종 염기 → "너무 단순해서 복잡한 유전 정보를 담을 수 없다" 는 직관 때문.
> 이 직관이 깨진 것은 **구조** 가 밝혀지면서.

### 2.2 구조의 시대 (1953~1970) — 이중나선과 코드 해독

| 연도 | 사건 | 의의 |
|---|---|---|
| 1953 | **Watson & Crick**, 이중나선(Double Helix) 구조 | Rosalind Franklin의 X-ray (Photo 51) 데이터 결정적. *Nature* 한 페이지 논문 — "It has not escaped our notice that the specific pairing we have postulated immediately suggests a possible copying mechanism for the genetic material." |
| 1956 | Arthur Kornberg, **DNA polymerase I** 발견 | DNA 복제 효소 분리. 1959년 노벨상 |
| 1958 | Meselson-Stahl 실험 | DNA 복제는 **semiconservative**. ¹⁵N → ¹⁴N 배지 이동으로 증명 |
| 1958 | Francis Crick, **Central Dogma** 정식 발표 | "정보는 DNA → RNA → Protein 으로 흐른다. 단백질에서 핵산으로 거꾸로 흐르지 않는다." |
| 1961 | Jacob & Monod, **lac operon** | 유전자 발현 **조절** 의 첫 모델. *E. coli* 의 lactose 대사 |
| 1961~1966 | Nirenberg·Khorana·Holley, **유전 부호(Genetic Code)** 해독 | 64개 코돈 → 20 아미노산. 1968년 노벨상 |
| 1970 | Howard Temin·David Baltimore, **역전사효소(Reverse Transcriptase)** 발견 | RNA → DNA 가능. Central Dogma 의 첫 균열. retrovirus 이해의 기반 |

### 2.3 재조합 DNA 시대 (1970년대) — 손으로 만져지는 분자생물학

| 연도 | 사건 | 의의 |
|---|---|---|
| 1970 | Hamilton Smith, **제한효소(Restriction Enzyme)** 발견 | DNA를 특정 서열에서 자르는 가위 확보 |
| 1972 | Paul Berg, 첫 **재조합 DNA(Recombinant DNA)** | SV40 + λ 파지 DNA 결합 |
| 1973 | Cohen·Boyer, **첫 클로닝** | *E. coli* 에 외부 유전자 도입 — 생명공학 탄생 |
| 1975 | Asilomar Conference | 재조합 DNA 의 안전성·윤리 논의 (자율 모라토리엄) |
| 1977 | **Sanger sequencing** 발표 (Frederick Sanger) | DNA 서열 결정 — 노벨상 두 번째 |
| 1977 | Sharp·Roberts, **인트론(Intron)·스플라이싱(Splicing)** 발견 | 진핵 유전자가 조각조각 나뉘어 있음! |

### 2.4 PCR · 자동 시퀀싱 · Genome Project (1980~2003)

| 연도 | 사건 | 의의 |
|---|---|---|
| 1983/1985 | **Kary Mullis, PCR(Polymerase Chain Reaction)** | DNA 한 분자 → 수십억 배로 증폭. Cetus 사. 1993년 노벨상 |
| 1986 | Applied Biosystems, **자동 시퀀서** | Sanger 시퀀싱 자동화 |
| 1990 | **Human Genome Project** 시작 | 30억 bp 인간 유전체 해독 프로젝트, 15년·30억 달러 예산 |
| 1995 | Haemophilus influenzae 전유전체 발표 | 첫 생물 전유전체 (Venter, TIGR) |
| 1998 | Caenorhabditis elegans 유전체 | 첫 다세포 생물 유전체 |
| 2001 | **인간 유전체 초안** (HGP + Celera 공동 발표) | 21세기 분자생물학의 출발점 |
| 2003 | HGP 공식 완료 | "워킹 드래프트" → "완성 게놈" |

### 2.5 Post-genome / NGS / 단일세포 / AlphaFold (2003~현재)

| 연도 | 사건 | 의의 |
|---|---|---|
| 2005 | **454 시퀀싱** 출시 (첫 상용 NGS) | Sanger 대비 100배 throughput |
| 2006~2010 | Solexa/Illumina dominance | 시퀀싱 비용 1000배 하락 ("Moore's law보다 빠른 하락") |
| 2006 | Andrew Fire·Craig Mello, **RNAi** 노벨상 | small RNA로 유전자 발현 억제 |
| 2009 | **single-cell RNA-seq** 첫 발표 (Tang et al.) | 한 세포 단위 발현 측정 |
| 2012 | **CRISPR-Cas9** 유전자 편집 (Doudna & Charpentier) | 누구나 유전자를 자유롭게 수정 — 2020년 노벨상 |
| 2013 | Zhang Lab, 인간 세포에서 CRISPR | 의학 응용의 시작 |
| 2014 | Oxford Nanopore MinION | 손바닥만한 long-read 시퀀서 |
| 2020 | **AlphaFold 2** | 단백질 3D 구조 예측 사실상 해결 (Demis Hassabis·John Jumper, 2024년 노벨화학상) |
| 2022 | **T2T-CHM13** (telomere-to-telomere) | 진짜 "완성" 인간 게놈 |
| 2024 | AlphaFold 3 | 단백질-DNA-RNA-리간드 복합체 |

{: .tip }
> **외울 이름 6개**: Watson·Crick (구조), Crick (Central Dogma), Sanger (시퀀싱), Mullis (PCR), Doudna·Charpentier (CRISPR), Jumper·Hassabis (AlphaFold).
> 이 6명만 알면 분자생물학 강의의 절반은 따라갑니다.

더 자세한 분야별 역사 → [유전체학](genomics) (Genome Project 시대), [구조생물학](structural-biology) (X-ray~AlphaFold), [세포생물학](cell-biology) (현미경의 역사).

---

## 3. 핵심 개념 — 중심원리(Central Dogma) 풀어쓰기

분자생물학을 한 그림으로 그리면 다음과 같습니다.

```
                       [Replication]
                            ↻
                          ┌─────┐
                          │ DNA │ ──── Transcription ────→ ┌─────┐
                          └─────┘                          │ RNA │
                            ↑↓                             └─────┘
                       (예외 흐름)                            │
                            │                                 │ Translation
                            │  Reverse                        ↓
                            │  Transcription              ┌────────┐
                            │  (retrovirus, LINE)         │ Protein│
                            │                             └────────┘
                            │                                 │
                            │                            (Folding)
                            ↑                                 ↓
                       [RNA → RNA]                      [3D Structure]
                       (RNA virus,                            ↓
                        RNA-dep RNA pol)                  [Function]
                                                              ↓
                                                          [Phenotype]
```

위 그림이 분자생물학 전체의 **목차** 입니다. 이하 모든 개념은 이 그림의 어느 화살표를 자세히 설명하는가, 로 분류할 수 있습니다.

### 3.1 Central Dogma의 정확한 표현

**흔한 오해**: "Central Dogma = DNA → RNA → Protein."

**Crick의 원래 표현 (1958, 1970 재정리)**:

> "정보(information)는 단백질에서 핵산 또는 다른 단백질로 흐를 수 없다."

핵심은 **정보의 비가역성** 이지, "DNA → RNA → Protein 만이 유일한 흐름" 이 아닙니다.
실제로 Crick은 다음 9가지 가능한 흐름을 분류했습니다.

```
일반(general) 흐름  : DNA → DNA,  DNA → RNA,  RNA → Protein
특수(special) 흐름  : RNA → DNA,  RNA → RNA,  DNA → Protein (직접, 거의 없음)
금지(unknown) 흐름  : Protein → DNA,  Protein → RNA,  Protein → Protein
```

"금지된" 흐름 중에서도 **단백질 → 단백질** 은 **prion(프리온)** 이 사실상 깨고 있습니다.

### 3.2 Central Dogma의 한계와 균열

| 균열 | 사례 | 의의 |
|---|---|---|
| RNA → DNA | 역전사효소 (retrovirus, HIV, telomerase) | 1970년 Temin·Baltimore 노벨상의 핵심 |
| RNA → RNA | RNA-dependent RNA polymerase (코로나·인플루엔자 등 RNA 바이러스) | mRNA 백신 이해의 기초 |
| Protein → Protein (구조 변환 전달) | **prion** (BSE, CJD, kuru), Stanley Prusiner 1997년 노벨상 | 단백질이 단백질의 형태를 바꾸는 "정보" 전달 |
| Non-coding RNA의 기능 | miRNA, lncRNA, circRNA | "단백질이 안 되는 RNA = 쓰레기" 라는 가정이 깨짐 |
| **RNA 세계 가설(RNA World)** | 자기 복제하는 ribozyme | 생명 기원에서 RNA가 DNA·Protein 모두의 역할을 동시에 수행했을 가능성 |
| Epigenetic inheritance | DNA 서열 변화 없이 형질 유전 | 정보의 또 다른 차원 (메틸화, 히스톤 변형) |

{: .important }
> Central Dogma는 **"틀린" 것이 아니라 "불완전"** 합니다. 흐름의 큰 줄기는 옳지만, 가지가 더 많고, 일부 화살표는 양방향입니다. 21세기 분자생물학은 이 가지들을 채우는 작업입니다.

### 3.3 RNA 세계 가설(RNA World Hypothesis)

태초의 생명체는 **DNA도 단백질도 없이, RNA만으로** 작동했을 가능성이 있습니다.

근거:
- **Ribozyme** (RNA 효소): RNA가 단백질 없이 화학반응을 촉매 (Tom Cech·Sidney Altman, 1989년 노벨상)
- **리보솜의 활성 부위**: 단백질이 아니라 **rRNA** 가 peptide bond 형성을 촉매
- **tRNA·rRNA·snRNA** 등 핵심 분자가 모두 RNA
- RNA는 정보 저장(서열) + 촉매(구조) **양쪽** 가능

이 가설은 **약을 만드는 사람들에게도 중요** 합니다 — RNA를 표적으로 한 약물(antisense oligonucleotide, siRNA therapy, mRNA 백신)이 21세기 신약의 큰 축이 된 사상적 배경.

---

## 4. DNA — 정보의 저장소

### 4.1 분자 구조

DNA(deoxyribonucleic acid)는 다음 4가지 구성요소의 사슬:

```
    Phosphate (P)
        |
    Sugar (Deoxyribose, 5탄당)
        |
    Base (4종: A, T, G, C)
```

이 단위(nucleotide)가 **3'~5' 인산다이에스터 결합** 으로 사슬을 이룹니다.

```
   5'-end
     |
  ┌──P──┐
  │   ‖ │
  │   S─── Base (A, T, G, or C)
  │   │ │
  │   3'│
  │   ‖ │
  │ ┌─P─┘   (다음 nucleotide로)
  │ │ ‖
  │ │ S─── Base
  │ │ │
  ...
     |
   3'-end
```

### 4.2 4가지 염기와 상보 결합

| 염기 | 종류 | 수소결합 | 상보 짝 |
|---|---|---|---|
| **A** (Adenine, 아데닌) | Purine (큼, 2-ring) | 2개 | T |
| **T** (Thymine, 티민) | Pyrimidine (작음, 1-ring) | 2개 | A |
| **G** (Guanine, 구아닌) | Purine | 3개 | C |
| **C** (Cytosine, 시토신) | Pyrimidine | 3개 | G |

`A=T` 는 수소결합 2개, `G≡C` 는 수소결합 3개 — 그래서 **GC 함량이 높은 영역은 더 안정** 합니다.
이게 PCR primer 설계 (Tm 계산), 유전체 영역 안정성, evolutionary rate 등 모든 곳에 영향.

### 4.3 이중나선(Double Helix)

- 두 가닥이 **역평행(antiparallel)**: 한쪽은 5'→3', 다른쪽은 3'→5'
- 한 바퀴 회전 = **10.5 bp**, **3.4 nm** 길이, **2 nm** 지름
- B-form (가장 흔함), 그 외 A-form (탈수 시), Z-form (왼손 나선, GC 반복)
- **Major groove (큰 홈)**: 단백질이 염기 식별 가능 — 전사인자가 여기에 접근
- **Minor groove (작은 홈)**: 좁고 깊음 — AT-rich 영역에서 더 좁아짐

```
       Major
       groove
    ╱─────────╲
   ╱           ╲       ← 단백질이 염기 ID 읽는 곳
  ┌─────────────┐
  │   ░░░░░░░   │
  │  ░       ░  │
  │   ░░░░░░░   │  ← 이중나선 단면
  │  ░       ░  │
  │   ░░░░░░░   │
  └─────────────┘
   ╲           ╱
    ╲─────────╱
       Minor
       groove
```

전사인자(Transcription Factor, TF)가 DNA 서열을 인식할 때, 대부분 **major groove의 염기 화학기** 를 읽습니다.
DNA-binding domain 모티프(zinc finger, helix-turn-helix, leucine zipper)는 모두 major groove에 맞게 진화했습니다.

### 4.4 백본(Backbone)과 방향성

- Sugar-phosphate backbone은 **음전하** (인산 그룹) → 히스톤(양전하)에 잘 감김
- **방향성(directionality)**: 시퀀스는 항상 **5' → 3'** 으로 표기
- DNA 합성·RNA 합성은 항상 **5' → 3' 방향으로만** 진행 — 이게 lagging strand 문제의 근본 원인

### 4.5 유전자 구조 (Eukaryotic Gene)

```
5'─[upstream promoter]─[TSS]─[5'UTR]─[Exon1]─[Intron1]─[Exon2]─[Intron2]─[Exon3]─[3'UTR]─[polyA]─3'
                       │                                                              │
                       └──── pre-mRNA (transcript) ──────────────────────────────────┘
                                                  ↓ splicing
                              ┌─[5'UTR]─[Exon1]─[Exon2]─[Exon3]─[3'UTR]─[polyA tail]
                              │
                              │ → mRNA (mature)
                              ↓
                       ┌─[5'UTR][AUG─...─STOP][3'UTR]─┐
                       │       └── CDS (번역 영역) ──┘
                       └──────────── mRNA ────────────┘
                                       ↓ translation
                                   Protein
```

용어:
- **Promoter (프로모터)**: RNA polymerase가 결합하는 부위 (TATA box, CpG island 등)
- **TSS (Transcription Start Site, 전사시작점)**
- **UTR (Untranslated Region, 비번역영역)**: 5'UTR / 3'UTR — 조절·안정성에 관여
- **Exon (엑손)**: mature mRNA에 남는 부분
- **Intron (인트론)**: splicing 으로 제거되는 부분
- **CDS (Coding Sequence)**: 단백질로 번역되는 영역 (start codon ~ stop codon)
- **PolyA tail**: 전사 종결 후 추가되는 ~200개 A — mRNA 안정성·번역 효율

---

## 5. DNA 복제(Replication)

### 5.1 Meselson-Stahl 실험 — Semiconservative

1958년 Matthew Meselson·Frank Stahl이 ¹⁵N (무거운 질소) 배지에서 *E. coli* 를 키운 뒤 ¹⁴N 배지로 옮겨 한 세대마다 DNA 밀도를 측정했습니다.

결과:
- 1세대: 모든 DNA가 중간 밀도 (¹⁵N/¹⁴N 하이브리드)
- 2세대: 절반은 중간, 절반은 가벼움

→ 각 DNA 분자는 **한 가닥은 옛것, 한 가닥은 새것** = **semiconservative replication** 확정.

### 5.2 복제 원점(Origin of Replication)

DNA 복제는 **특정 위치(origin)** 에서 시작됩니다.

- *E. coli*: origin 1개 (**oriC**, ~245 bp) — 9-mer DnaA box × 5개 + 13-mer AT-rich (unwinding 영역). 전체 게놈 4.6 Mb를 양방향으로 동시 복제, ~40분 소요
- 인간 (진핵): origin 수만 개 (~30,000~50,000 추정) — 한 origin이 ~100 kb 책임. 전체 게놈 3 Gb를 6~8시간 안에 복제하려면 다중 origin 필수. 진핵 origin은 명확한 consensus 서열 없음 (chromatin 상태가 더 중요)
- 효모 (*S. cerevisiae*): **ARS (Autonomously Replicating Sequence)** — `WTTTAYRTTTW` (ACS, ARS Consensus Sequence). 효모 origin의 별명, 분자생물학 실험에 자주 등장

#### Licensing — 한 세포주기에 한 번만 복제하는 안전장치

진핵의 복제 시작은 두 단계로 시간적으로 분리됨 (over-replication 방지):

```
G1 phase: ORC (Origin Recognition Complex, 6-subunit) → origin 결합
                ↓
          Cdc6 + Cdt1 동원
                ↓
          MCM2-7 helicase double hexamer 로딩 ("licensing")
                ↓
S phase 시작: CDK + DDK 인산화 → CDC45·GINS 결합 → CMG 활성 → 풀기 시작
                ↓
          한 번 발사된 origin은 그 cycle 내내 재로딩 불가 (Geminin이 Cdt1 억제)
```

**Cancer 연관**: ORC·MCM 발현 증가는 종양 마커. **Geminin loss-of-function** → re-replication → genome instability.

### 5.3 리플리좀(Replisome) — 복제 기계

복제는 단일 효소가 아니라 **여러 단백질의 복합체(replisome)** 가 수행합니다.

| 단백질 | 역할 |
|---|---|
| **Helicase** (헬리카제, *E. coli*: DnaB / 진핵: **MCM2-7 complex + CDC45 + GINS = CMG**) | 이중나선을 풀어 단일가닥으로. CMG는 leading strand를 따라 3'→5' 이동 (Costa·Berger 2020) |
| **SSB / RPA** (Single-Strand Binding Protein) | 풀린 단일가닥이 다시 안 붙게 보호. RPA = 70/32/14 kDa heterotrimer, 한 분자가 ~30 nt ssDNA 덮음 |
| **Topoisomerase I / II (Gyrase)** | 풀림으로 생기는 앞쪽의 (+)supercoil 제거. Topo I = single-strand 절단, Topo II = double-strand. **항암제 표적**: irinotecan/topotecan (Topo I), etoposide/doxorubicin (Topo II) |
| **Primase** (프라이마제, *E. coli*: DnaG / 진핵: **Pol α-primase** 4-subunit) | 8-12 nt RNA primer를 깔아 polymerase의 시작점 제공 |
| **DNA polymerase III** (대장균) / **Pol δ (lagging), Pol ε (leading)** (진핵) | 실제 DNA 합성 (5'→3'). 인간 Pol ε = POLE catalytic, Pol δ = POLD1. 둘 다 3'→5' proofreading exonuclease |
| **DNA polymerase I** (대장균) / **FEN1 + Pol δ** (진핵) | RNA primer 제거 + 그 자리 채움. FEN1 = flap endonuclease |
| **DNA ligase** (대장균: LigA / 진핵: **Lig1**) | Okazaki fragment 끝 연결 (인산다이에스터 결합). NAD⁺ (대장균) 또는 ATP (진핵) 사용 |
| **Sliding clamp** (대장균: β-clamp, 진핵: **PCNA**, homotrimer ring) | polymerase가 DNA에서 떨어지지 않게 잡아줌. PCNA = "유전체의 도구띠" — repair·translesion·재조합 단백질 모두 PIP-box로 결합 |
| **Clamp loader** (**RFC** Replication Factor C, 5-subunit pentamer) | sliding clamp를 DNA에 ATP-dependent로 끼워 넣음 |
| **Telomerase** (TERT 단백질 + **TERC** RNA template + dyskerin) | 텔로미어 연장. TERC의 `CUAACCCUAAC` template로 인간 `TTAGGG` 반복 합성 |

{: .note }
> **인간 Pol α-primase 의 핸드오프**: Pol α-primase가 ~30 nt 만든 후 (RNA 8-12 nt + iDNA 20-30 nt), RFC가 PCNA를 로딩 → Pol α 떨어짐 → Pol ε(leading) 또는 Pol δ(lagging) 가 PCNA에 결합해 elongation. 이게 "polymerase switching" — 진핵 복제의 핵심 정밀 단계.

### 5.4 Leading vs Lagging Strand

DNA 합성은 **5'→3' 방향만** 가능. 그런데 이중나선의 두 가닥은 역평행. 그래서:

```
                  replication fork (복제 분기점)
                          →→→
            5'─────────────────────────3'   (parental top)
              ┃   →→→ leading strand   →
              ┃ 5'─────────────────→ 3'  연속 합성
              ┃
              ┃ 3' ← lagging strand
              ┃     ←Okazaki─←Okazaki─←
            3'─────────────────────────5'   (parental bottom)
```

- **Leading strand**: fork 방향과 합성 방향이 같음 → 한 번에 쭉 (continuous)
- **Lagging strand**: fork 방향과 합성 방향이 반대 → 짧게 끊어서 (**Okazaki fragments**) 만든 뒤 연결

**Okazaki fragment** 크기: 박테리아 ~1000~2000 nt, 진핵 ~100~200 nt. 1968년 Reiji & Tsuneko Okazaki 부부가 발견.

### 5.5 종결과 텔로미어(Telomere)

선형 염색체의 끝은 복제할 때마다 짧아집니다 (**end-replication problem**). 마지막 primer 자리는 채워지지 않기 때문 — DNA polymerase는 **3'-OH만 사용** 하므로, lagging strand 5' 끝의 RNA primer 제거 후 그 자리를 채울 방법이 없음 → 한 분열당 ~50-100 bp 손실.

해결책: **텔로미어(Telomere)**
- 끝쪽에 반복 서열 (인간: `TTAGGG` × ~2,500~수천 번, 평균 10-15 kb 신생아 ↓ 5-7 kb 노년) — 잘려도 정보 손실 없음
- **Shelterin 복합체**: TRF1, TRF2, POT1, TIN2, TPP1, RAP1 — 텔로미어를 덮어 **t-loop** (3' overhang이 안으로 접혀 들어감) 형성. DNA repair 기구가 텔로미어를 DSB로 오인하지 못하게 차단
- **Telomerase** (텔로머라제, Carol Greider·Elizabeth Blackburn·Jack Szostak, 2009년 노벨상) — **TERT** (역전사효소) + **TERC** (RNA template, 451 nt) + dyskerin/NOP10/NHP2/GAR1. TERC의 `3'-CCCAAUCCC-5'` template로 인간 `TTAGGG` 합성
- 대부분 체세포(somatic)에서 telomerase 꺼져 있음 → 분열할 때마다 짧아짐 → **세포 노화(senescence)** 의 분자적 시계 (**Hayflick limit**, 1961, ~50-70 분열). 짧아진 텔로미어 → p53 활성 → senescence 또는 apoptosis
- 줄기세포·생식세포·암세포 → telomerase 켜져 있음 → 무한 분열. **TERT promoter mutation** (C228T, C250T) — 흑색종 71%, glioblastoma 83% 등에서 발견, 가장 흔한 non-coding 발암 변이
- **Alternative Lengthening of Telomeres (ALT)**: telomerase 없이 HR로 연장 — sarcoma·일부 glioma. ATRX/DAXX loss와 연관

| 질환 | 메커니즘 |
|---|---|
| **Dyskeratosis congenita** | TERT, TERC, DKC1 (dyskerin) 변이 → 짧은 텔로미어 → 골수부전 |
| **Idiopathic pulmonary fibrosis (IPF)** | TERT/TERC 변이 가족력 ~15% |
| **Aplastic anemia** | 텔로미어 짧음과 연관 |

{: .tip }
> 텔로미어 길이는 노화·암 연구의 핵심 marker. 짧은 텔로미어 = 노화 가속, 긴 텔로미어 = 암 위험. 두 방향 모두 위험하다는 게 함정.

### 5.6 충실도(Fidelity)와 교정(Proofreading)

DNA 복제의 정확도는 **다층 방어** 로 달성:

| 단계 | 오류율 | 메커니즘 |
|---|---|---|
| **Nucleotide selection** (base pairing) | ~10⁻⁴~10⁻⁵ | 올바른 dNTP가 active site에서 더 잘 맞음 (geometric selection) |
| **+ Proofreading (3'→5' exonuclease)** | ~10⁻⁷ | Pol δ·ε의 exo domain이 잘못 들어간 base를 떼어냄. 1000-fold 향상 |
| **+ MMR (mismatch repair)** | ~10⁻⁹~10⁻¹⁰ | MSH2-MSH6 인식 → MLH1-PMS2 절단 → Exo1 제거 → Pol δ 채움. 또 100-fold |

→ 한 세대당 인간 게놈(3×10⁹ bp × 2 strands)에 새 점돌연변이 약 50-100개 (germline mutation rate ~1.2 × 10⁻⁸/bp/generation).

**임상 의의**:
- **POLE/POLD1 exonuclease domain mutation** (P286R, V411L) → "ultramutator" 종양 (대장암, 자궁내막암) — TMB > 100/Mb. 면역치료 매우 잘 반응
- **MMR deficiency** (Lynch syndrome: MLH1/MSH2/MSH6/PMS2 germline LOF) → MSI-high → pembrolizumab 등 첫 "tumor-agnostic" 승인
- **Replication stress** → ATR 활성 → 신약 표적 (berzosertib 등 ATR inhibitor 임상)

이 숫자가 **진화 속도의 분자적 상한** 을 결정.

---

## 6. DNA 손상과 복구 (DNA Damage and Repair)

DNA는 매일 수만 번 손상됩니다 (UV, ROS, 화학물질, 복제 오류, 자연적 deamination). 복구가 없으면 생명체는 며칠 못 버팁니다.

### 6.1 손상의 종류

| 손상 | 원인 | 결과 |
|---|---|---|
| **단일염기 변화** (mismatch) | 복제 오류 | 점돌연변이(SNV) |
| **염기 손상** (deamination, oxidation, alkylation) | ROS, 화학물질 | 8-oxoG (G→T) 등 |
| **자외선 유발 dimer** (pyrimidine dimer, T=T) | UV-B | 복제 불가, skin cancer |
| **Bulky adduct** (큰 화학기 부착) | benzo[a]pyrene 같은 발암물질 | 복제 정지 |
| **Single-strand break (SSB)** | ROS, topoisomerase 오작동 | 복제 분기점 붕괴 위험 |
| **Double-strand break (DSB)** | ionizing radiation, replication collapse | **가장 치명적** — 잘못 복구하면 chromosomal translocation, cancer |

### 6.2 복구 경로

여러 경로가 있고, **어떤 종류의 손상이냐 + 세포주기 어디냐** 에 따라 선택됩니다.

#### (a) Mismatch Repair (MMR) — 복제 직후 짝 잘못 맞은 곳

- **MutSα = MSH2 + MSH6** (single base mismatch, 작은 indel 인식) / **MutSβ = MSH2 + MSH3** (큰 loop)
- **MutLα = MLH1 + PMS2** (nuclease 활성, 절단)
- **Exo1** (5'→3' exonuclease, 잘못된 strand 제거), **PCNA** (어느 strand가 새것인지 표지 — nick 또는 RFC asymmetry)
- 절단된 자리: **Pol δ가 재합성**, ligase가 봉합
- *Lynch syndrome* (HNPCC, 유전성 대장암·자궁내막암) = MLH1·MSH2·MSH6·PMS2 germline 변이. 1 in 279 인구
- 암에서 MMR 결함 → **MSI-high (Microsatellite Instability High)** — repeat 영역 (BAT25, BAT26, NR21, NR24, MONO27 5-marker panel)에서 길이 변화 → **면역치료 (pembrolizumab, dostarlimab) 반응 좋음**. 2017년 첫 "tissue-agnostic" FDA 승인 (any MSI-H solid tumor)
- **Streck criteria**: 대장암 환자 중 dMMR 비율 ~15% (Lynch 3% + sporadic MLH1 hypermethylation 12%)

#### (b) Base Excision Repair (BER) — 작은 염기 손상

- **DNA glycosylase** 가 손상 염기 인식·제거 → AP site (abasic) 생성. 인간 11종 glycosylase, 각각 다른 기질:
  - **OGG1** — 8-oxoG (산화 손상의 대표)
  - **MUTYH** — 8-oxoG와 잘못 짝지은 A 제거 (G:C→T:A 방지). LOF → MUTYH-associated polyposis (대장암)
  - **UNG** — uracil (cytosine deamination 또는 misincorporated U)
  - **MPG/AAG** — alkylated bases (3-methyladenine 등)
  - **TDG, MBD4** — 5mC deamination 산물 T:G mismatch (DNA demethylation 경로의 핵심)
- AP endonuclease (**APE1**) → 5'phosphate 형성 → **Pol β** 가 1 nt 채움 → ligase III/XRCC1 봉합 (short-patch BER) 또는 Pol δ/ε + FEN1 + Lig1 (long-patch)
- 산화 손상의 주된 방어선. 대사 노화·신경퇴행 (Alzheimer 뇌의 OGG1 활성 감소) 연관

#### (c) Nucleotide Excision Repair (NER) — bulky adduct, UV dimer

두 sub-경로:

- **GG-NER (global genome)**: **XPC-RAD23B-CETN2** 가 distortion 인식
- **TC-NER (transcription-coupled)**: stalled Pol II가 trigger, **CSA·CSB** 동원
- 공통 후속: **TFIIH** (XPB·XPD helicase 포함, 전사에도 쓰이는 그 복합체!) 가 ds 풀기 → **XPA + RPA** 안정화 → **XPG (3' 절단), XPF-ERCC1 (5' 절단)** → 24-32 nt 절제 → Pol δ/ε 합성 → ligase
- *Xeroderma pigmentosum* (XP, 7 complementation groups XPA-G) = NER LOF — 햇빛 노출 시 피부암 위험 ~1,000배 증가, 8세 평균 첫 종양 발생
- *Cockayne syndrome* = CSA/CSB 변이 (TC-NER만 손상) — 성장 지연, 신경퇴행, 광민감
- **Cisplatin DNA adduct**도 NER로 제거 → NER 활성 높은 종양은 cisplatin 저항

#### (d) Homologous Recombination (HR) — DSB, 정밀

분자 단계:

```mermaid
flowchart TD
    A([DSB 형성]) --> B[MRN complex<br/>MRE11 · RAD50 · NBS1<br/>인식]
    B --> C[ATM 활성<br/>γH2AX · MDC1 동원]
    C --> D[End resection<br/>CtIP + MRN — 짧은 절제]
    D --> E[BLM·DNA2 또는 EXO1<br/>긴 3′ ssDNA 생성]
    E --> F[RPA가 ssDNA 코팅<br/>secondary structure 방지]
    F --> G[BRCA1 + BRCA2 → RAD51 교체<br/>BRCA2가 핵심 mediator]
    G --> H[RAD51 nucleoprotein filament<br/>homology search<br/>sister chromatid 침투]
    H --> I[D-loop 형성]
    I --> J[Pol δ extension]
    J --> K[Holliday junction]
    K --> L{Resolution}
    L -->|Resolvase 절단| M[MUS81-EME1<br/>SLX1-SLX4<br/>GEN1]
    L -->|Dissolution| N[BLM-TOP3A-RMI1/2<br/>convergent migration]
    M --> O([Crossover 또는 Non-crossover])
    N --> O

    classDef start fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef end_node fill:#c8e6c9,stroke:#1b5e20,stroke-width:2px
    classDef decision fill:#fff3e0,stroke:#e65100,stroke-width:2px
    class A start
    class O end_node
    class L decision
```

- **S/G2 phase** 에서만 (sister가 있어야), G1에는 NHEJ가 우세 — 선택은 **53BP1 (NHEJ 촉진) vs BRCA1 (HR 촉진)** 의 길항
- *BRCA1/2 돌연변이* → HR 결함 (HRD) → **PARP inhibitor (olaparib, talazoparib, niraparib)** 합성치사(synthetic lethality)
- HRD score (LOH + telomeric AI + LST) ≥ 42 → PARPi 반응 예측 marker
- 다른 HR 유전자 LOF도 PARPi 반응: PALB2, RAD51C/D, BARD1, ATM (부분)

#### (e) Non-Homologous End Joining (NHEJ) — DSB, 빠르고 거침

- **Ku70/Ku80 heterodimer** ring이 끝을 잡음 (먼저 도착)
- **DNA-PKcs** (3,000 aa 거대 kinase) 동원 → autophosphorylation
- **Artemis** (endonuclease) 가 끝 trim (hairpin, overhang 처리)
- **Pol μ, Pol λ** (template-independent 또는 short microhomology) 가 채움
- **LIG4 + XRCC4 + XLF (Cernunnos)** 가 봉합
- 부정확 — junction에 자주 1-10 bp indel
- **G1 phase**에서도 작동 (사실상 모든 세포주기) → 진핵의 DSB 주 처리 경로
- **CRISPR-Cas9 knockout** 의 분자적 기반: Cas9가 DSB 만들면 NHEJ가 거칠게 봉합하면서 indel 만듦 → frameshift → KO
- *V(D)J recombination* (lymphocyte receptor diversity) 도 NHEJ에 의존 — LIG4 결함 → SCID (combined immunodeficiency)
- **MMEJ/alt-NHEJ**: 5-25 bp microhomology 사용 — Pol θ (POLQ) 의존. HR 결함 종양이 의존 → POLQ inhibitor (novobiocin 등) 임상 시도

#### (f) Trans-Lesion Synthesis (TLS) — 손상 위를 그냥 지나가기

- 손상된 곳에서 일반 polymerase가 멈춤 → 특수한 **TLS polymerase** (Pol η, Pol κ, Pol ζ, Rev1)가 일단 지나감
- 정확도 낮음 → 점돌연변이 유발하지만 복제 정지(replication fork collapse) 보다는 나음
- "에러를 감수하는" 복구

### 6.3 손상 반응 (DNA Damage Response, DDR)

손상이 감지되면 세포 차원의 신호가 작동:

```
DSB 감지 → ATM 활성 ─────→ p53 → 세포주기 정지 / apoptosis
SSB·stalled fork → ATR ──→ CHK1 → S phase 진행 정지
```

- **ATM·ATR** (kinase) → checkpoint 활성 → 복구할 시간 확보
- 복구 실패 → **apoptosis** (자기파괴) 선택
- p53 = "Guardian of the Genome" — 50% 이상의 인간 암에서 돌연변이

{: .warning }
> DNA repair 결함은 거의 모든 경우 **암 유전성 소인 + 항암제 표적** 양쪽으로 작동합니다. 분자생물학을 임상으로 잇는 가장 중요한 교차로.

더 자세히 → [암유전체학](cancer-genomics) (mutational signatures, BRCA, MMR)

---

## 7. 전사 (Transcription) — DNA → RNA

### 7.1 RNA Polymerase의 세 종류 (진핵)

| RNA pol | 만드는 것 | 특징 |
|---|---|---|
| **Pol I** | rRNA (28S, 18S, 5.8S) | 핵소체(nucleolus)에 위치, 가장 활발 |
| **Pol II** | mRNA, 대부분의 snRNA, lncRNA | **유전자 발현 조절의 중심** — α-amanitin 에 민감 |
| **Pol III** | tRNA, 5S rRNA, 일부 snRNA | 짧고 구조적 RNA |

박테리아는 **단일 RNA polymerase** 가 모든 일을 함 — σ 인자(sigma factor)가 promoter 특이성 결정.

### 7.2 진핵 Pol II 전사 — 단계별

#### 단계 1: Pre-initiation complex (PIC) 구성

```
Promoter:  ...─[TATA box]─[Inr]─[DPE]─[TSS]─→
                  ↑
              TBP (TATA-binding protein) 결합
                  ↑
              TFIID (TBP + TAFs)
                  +
              TFIIA, TFIIB, TFIIF, TFIIE, TFIIH, RNA Pol II
                  ↓
              Pre-initiation Complex (PIC)
```

- **TFIIH** 는 helicase + kinase 활성 (CTD phosphorylation) — DNA 풀기 + Pol II 활성화
- **CTD (C-terminal Domain)**: Pol II 의 꼬리, YSPTSPS 반복 (인간 52회). 인산화 상태에 따라 다른 인자가 결합 — "CTD code"

#### 단계 2: 시작(Initiation)과 promoter escape

- Pol II가 ~10 nt 합성 후 promoter에서 떨어져 나옴 (escape)
- 그 전에는 자주 "abortive initiation" — 짧은 RNA 만들고 떨어졌다 다시 시작

#### 단계 3: Elongation (신장)

- Pol II가 DNA를 따라 이동하며 RNA 합성
- **NELF·DSIF** 가 일단 Pol II 를 멈추게 (**promoter-proximal pausing**) — 인간 유전자의 ~30%가 이렇게 paused 상태로 대기
- **P-TEFb** (CDK9) 가 NELF·DSIF·CTD 를 인산화 → elongation 재개
- 활성화된 enhancer가 P-TEFb 를 끌어와 pausing 해제 → 전사 활성화

#### 단계 4: 종결 (Termination)

- **Cleavage and polyadenylation signal** (consensus: AAUAAA, ~10-30 nt 상류) 인식 → CPSF·CSTF 복합체
- Pre-mRNA 절단 + polyA polymerase 가 ~200개 A 추가
- "Torpedo model": XRN2 라는 5'→3' exonuclease 가 Pol II 뒤를 쫓아가 멈추게 함

### 7.3 전사 조절 (Transcriptional Regulation)

**Promoter** + **Enhancer** + **TF** 의 조합이 결정.

```
   ─────[ enhancer ]──── ... ─[promoter]─[gene]─
              │                    │
              │  ← 3D loop →        │
              │  (mediator,        │
              │   cohesin)         │
              ↓                    ↓
              TF 결합 ──────→ Pol II 동원 / pausing 해제
```

- **Enhancer** 는 promoter에서 수십~수백 kb 떨어져 있어도 작동 — 3D chromatin loop로 가까워짐
- **Mediator complex** (~30 subunit, ~1.5 MDa): enhancer↔promoter 다리. Pol II CTD와 결합
- **Cohesin / CTCF**: TAD (Topologically Associating Domain) 경계 — enhancer가 잘못된 promoter에 못 가게 막음

#### Transcription Factor DNA-binding domain의 분자 구조

TF는 DNA major groove에 들어맞는 특정 fold 가짐 — 진화적으로 잘 보존된 ~50 family:

| Family | 인식 모티프 | 대표 TF |
|---|---|---|
| **Zinc finger (C2H2)** | 각 ZF가 3 bp 인식, tandem array로 ~12-30 bp | SP1, EGR1, GLI, CTCF, ZFP transcription factors. 인간에서 가장 흔한 TF family (~700) |
| **Homeodomain** | TAAT 코어, 60 aa helix-turn-helix | HOX, PAX, NKX2-5, OCT4 |
| **bZIP (basic leucine zipper)** | dimerize, CRE/AP-1 site | c-Fos, c-Jun, CREB, ATF, C/EBP |
| **bHLH** | E-box `CANNTG` | MyoD, c-Myc, MITF, HIF1α, MAX |
| **Forkhead** | `RYAAAYA` | FOXP3 (Treg), FOXA1 (estrogen R 협력), FOXO |
| **Nuclear receptor** | HRE (half-site or palindrome) | ER, AR, GR, PPAR, RAR — ligand 의존 활성 |
| **Rel/NF-κB** | `GGGRNYYYCC` | p65, p50, c-Rel |
| **HMG box** | 휘어진 결합 | SOX2, SRY, LEF1, TCF |
| **MADS box** | CArG box | SRF, MEF2 |
| **ETS** | `GGA(A/T)` core | ELK1, ERG, FLI1, SPI1 (PU.1) |

**Pioneer TF** — 닫힌 chromatin에 직접 결합 가능 (FOXA1, GATA, OCT4, KLF4) — 발생·재프로그래밍의 1차 사건.

**TF의 효과 메커니즘**:
1. **Pol II 동원** (Mediator, TFIID 통해)
2. **Chromatin remodeling 효소** (SWI/SNF, ISWI, CHD, INO80) 모집
3. **Histone modifier** (HAT p300/CBP, HDAC) 모집
4. **DNA methyltransferase·demethylase** 동원 (장기 침묵)
5. **PIC 안정화 + pausing 해제** (BRD4-P-TEFb)

#### Super-enhancer

- **Whyte et al. 2013, Hnisz et al. 2013** (Young Lab): 일반 enhancer 보다 10-100배 큰 enhancer cluster (5-100 kb, 다수 TF + Mediator 밀집)
- 세포 identity 결정 유전자 부근에 위치 (MYC, OCT4, NANOG, ESR1 등)
- **BET inhibitor (JQ1, BMS-986158, OTX015)** 표적 — BRD4가 super-enhancer 활성에 필수
- 임상: midline carcinoma (NUT-BRD4 fusion), AML, multiple myeloma 시험

더 자세히 → [기능유전체학](functional-genomics) (enhancer mapping, ATAC-seq), [후성유전체학](epigenomics) (3D 게놈, Hi-C)

### 7.4 mRNA Capping (5' cap)

전사 후 mRNA 의 5' 끝에 **7-methylguanosine (m⁷G)** 이 5'-5' 삼인산 결합으로 추가됨.

```
m7G──ppp──5'─[mRNA]─3'
```

역할:
- 번역 시작 인자 **eIF4E** 가 cap 인식 → ribosome 동원
- mRNA 안정성 (exonuclease 보호)
- nuclear export 조절

### 7.5 Splicing — 인트론 제거

진핵 유전자는 **인트론(intron)** 을 갖고 있고, 전사 직후 pre-mRNA에서 인트론을 잘라내야 함.

```
Pre-mRNA:    [Exon1]──[GU──Intron1──AG]──[Exon2]──[GU──Intron2──AG]──[Exon3]
                       ↑ 5' splice    ↑ 3' splice
                          ↓
                     Spliceosome 작동
                          ↓
Mature mRNA: [Exon1]──[Exon2]──[Exon3]
```

**Spliceosome** = 5종의 **snRNA (U1, U2, U4, U5, U6)** + 100여 단백질 = **snRNP** 복합체. 크기 ~MDa급, 리보솜에 비견되는 megacomplex.

핵심 신호:
- **5' splice site**: 인트론 시작 `GU...` (consensus: `MAG|GURAGU`, M=A/C, R=A/G)
- **3' splice site**: 인트론 끝 `...YAG` (Y=C/U)
- **Branch point**: 인트론 안쪽 `A` (보통 3' ss 18-40 nt 상류, consensus `YNYURAC`)
- **Polypyrimidine tract**: 3' ss 직전 C/U 반복 (~15-40 nt)

#### Spliceosome 조립 단계 (단계별 snRNP 동원)

```
1. E complex:  U1 snRNP → 5'ss 결합 (U1 RNA의 5' 끝이 GU와 상보결합)
               SF1 → branch point A 결합
               U2AF35/65 → 3'ss + polypyrimidine tract 결합
                  ↓
2. A complex:  U2 snRNP가 SF1을 대체하며 branch point에 결합
               (branch A의 2'-OH가 노출됨)
                  ↓
3. B complex:  U4/U6.U5 tri-snRNP 동원
                  ↓
4. Bact:       U1, U4 방출 → catalytic activation (RNA rearrangement)
                  ↓
5. 1차 반응:   branch point A의 2'-OH가 5'ss phosphate 공격
                  → 5' exon free 3'-OH + **lariat intermediate**
                  ↓
6. 2차 반응:   5' exon의 3'-OH가 3'ss phosphate 공격
                  → exon-exon ligation + lariat intron 방출 (debranching enzyme이 분해)
```

**촉매는 RNA가 한다**: U6 snRNA가 두 금속이온(Mg²⁺) coordinated catalysis 수행 — spliceosome도 **ribozyme**. Group II self-splicing intron과 메커니즘 공유 → 진화적 기원 단서.

#### Splicing factor 변이와 질환

| 변이 | 질환 | 메커니즘 |
|---|---|---|
| **SF3B1 K700E** | MDS·CLL·uveal melanoma | branch point 인식 변화 → cryptic 3'ss 사용 |
| **U2AF1 S34F** | MDS·AML·lung adenocarcinoma | 3'ss 선택 변화 |
| **SRSF2 P95H** | MDS·CMML | ESE 인식 변화 |
| **SMN1 deletion** | Spinal Muscular Atrophy (SMA) | snRNP 조립 결함 → 운동신경 사멸. **Nusinersen** (ASO)이 SMN2 exon 7 inclusion 촉진 |

#### Alternative Splicing (대체 스플라이싱)

같은 pre-mRNA 에서 **다른 exon 조합** 으로 여러 단백질이 만들어짐.

| 종류 | 모식 |
|---|---|
| Exon skipping | E1─E2─E3 → E1─E3 |
| Mutually exclusive exon | E1─E2a or E2b─E3 |
| Alternative 5' / 3' splice site | E1─E2(short or long) |
| Intron retention | 인트론이 mRNA에 남음 |
| Alternative promoter / polyA | 시작·끝 다름 |

**인간 유전자 ~95%** 가 alternative splicing을 거침. 약 2만 유전자 → ~10만 transcripts → ~20만 isoforms 단백질 가능.

**Splicing 조절 인자**: SR proteins (촉진), hnRNPs (억제). 조직·발생 단계마다 다른 splicing.

**질환과 splicing**:
- Spinal Muscular Atrophy (SMA): SMN2 exon 7 skipping → 단백질 부족. 약물 **nusinersen** 이 splice 보정.
- Duchenne Muscular Dystrophy (DMD): exon skipping therapy — 의도적으로 한 exon 건너뛰어 reading frame 복구.

### 7.6 3' Polyadenylation

- CPSF·CSTF 가 AAUAAA 인식 → 절단
- **Poly(A) polymerase** 가 ~200 A 추가
- 짧아지는 polyA tail = mRNA 노화·분해 신호
- Poly(A) tail 짧음 ↔ 안정성·번역 효율 ↑↓ 모두 — 단순하지 않음

### 7.7 mRNA 안정성과 분해

- **5'→3' decay**: decapping → XRN1 exonuclease
- **3'→5' decay**: deadenylation → exosome complex
- **NMD (Nonsense-Mediated Decay)**: premature stop codon 있는 mRNA 검출·분해 — 잘못된 단백질 차단
- **AU-rich element (ARE)** in 3'UTR: 빠른 분해 신호 (사이토카인 mRNA에 흔함)
- **miRNA**: 3'UTR에 결합 → 분해 + 번역 억제

더 자세히 → [전사체학](transcriptomics) (RNA-seq, isoform, ncRNA)

---

## 8. 번역 (Translation) — RNA → Protein

### 8.1 유전 부호 (Genetic Code)

64 코돈(codon) → 20 아미노산 + 1 stop(STOP은 3종: UAA, UAG, UGA).
**Start codon**: AUG (Methionine).

핵심 특징:
- **Degenerate (중복적)**: 한 아미노산 ↔ 여러 코돈 (Leu, Ser, Arg는 각 6 코돈)
- **Universal (거의)**: 거의 모든 생물이 같은 코드 — 단, 미토콘드리아·일부 ciliates·mycoplasma 예외
- **Non-overlapping, comma-less**: 시작점 정해지면 3개씩 끊어 읽음 (frame)
- **Wobble pairing**: 3번째 자리 염기 변화가 자주 silent — tRNA의 첫 anticodon 자리에서 비표준 결합 허용

```
표준 유전 부호 표 (mRNA 5'→3' 기준)

       2nd base
       U       C       A       G
   ┌────────┬────────┬────────┬────────┐
1U │ Phe F  │ Ser S  │ Tyr Y  │ Cys C  │ U
   │ Phe F  │ Ser S  │ Tyr Y  │ Cys C  │ C
   │ Leu L  │ Ser S  │ STOP   │ STOP   │ A
   │ Leu L  │ Ser S  │ STOP   │ Trp W  │ G
   ├────────┼────────┼────────┼────────┤
1C │ Leu L  │ Pro P  │ His H  │ Arg R  │ U
   │ Leu L  │ Pro P  │ His H  │ Arg R  │ C
   │ Leu L  │ Pro P  │ Gln Q  │ Arg R  │ A
   │ Leu L  │ Pro P  │ Gln Q  │ Arg R  │ G
   ├────────┼────────┼────────┼────────┤
1A │ Ile I  │ Thr T  │ Asn N  │ Ser S  │ U
   │ Ile I  │ Thr T  │ Asn N  │ Ser S  │ C
   │ Ile I  │ Thr T  │ Lys K  │ Arg R  │ A
   │ Met M* │ Thr T  │ Lys K  │ Arg R  │ G
   ├────────┼────────┼────────┼────────┤
1G │ Val V  │ Ala A  │ Asp D  │ Gly G  │ U
   │ Val V  │ Ala A  │ Asp D  │ Gly G  │ C
   │ Val V  │ Ala A  │ Glu E  │ Gly G  │ A
   │ Val V  │ Ala A  │ Glu E  │ Gly G  │ G
   └────────┴────────┴────────┴────────┘
* AUG = Start
```

### 8.2 tRNA — 어댑터 분자

tRNA(transfer RNA): ~76 nt, cloverleaf 2차구조, L자 3차구조.

```
            ┌── 3' CCA (아미노산 부착)
            │
        ───┘
       ╱
      ╱
     ┤   ←── 어셉터 줄기
     │
     ┼──── D 루프
     │
     ┼──── 안티코돈 루프
     │       └── 5'──[anticodon 3nt]──3'
     │              (mRNA codon과 상보 결합)
     │
     ┼──── TψC 루프
     │
     ┴── 5'
```

- **3' CCA 끝**에 해당 아미노산이 ester bond로 부착
- **Anticodon** (3 nt) 이 mRNA codon과 상보적 (역방향) 결합
- 인간: ~500개 tRNA 유전자 (중복 많음)

**Aminoacyl-tRNA Synthetase (aaRS)**:
- 20종 (각 아미노산마다 1종) — tRNA에 정확한 아미노산을 붙이는 효소
- "Second genetic code" — 정확도 매우 높음 (오인식 1/10⁴~10⁵)
- 두 부류: **Class I** (10종, Rossmann fold, 단량체, 3' OH 위치 acylation) vs **Class II** (10종, antiparallel β-sheet, 이량체, 2' OH 또는 3' OH)
- **Double sieve proofreading** (Fersht 1977): pre-transfer (잘못된 amino acid-AMP 분해) + post-transfer (잘못된 aa-tRNA 분해). 예: IleRS는 Val을 활성부위에서 분리 못 하지만 editing site에서 가수분해
- **CARS2, AARS2, EARS2** 등 mt-aaRS 변이 → 미토콘드리아 질환 (leukoencephalopathy)
- **Charcot-Marie-Tooth 신경병**: GARS, YARS, AARS, HARS 등 cytoplasmic aaRS 변이

### 8.3 Ribosome — 단백질 합성 공장

**Ribosome (리보솜)** = rRNA + 단백질 복합체.

| 구분 | 작은 subunit | 큰 subunit | 전체 |
|---|---|---|---|
| 박테리아 | 30S (16S rRNA + 21 단백질) | 50S (23S + 5S rRNA + 31 단백질) | **70S** |
| 진핵 | 40S (18S rRNA + 33 단백질) | 60S (28S + 5.8S + 5S rRNA + 49 단백질) | **80S** |
| 미토콘드리아 | 28S | 39S | 55S |

핵심 자리:
- **A site (Aminoacyl)**: 새 aminoacyl-tRNA 들어옴
- **P site (Peptidyl)**: 자라는 펩티드 사슬 보유 tRNA
- **E site (Exit)**: 빈 tRNA 나가는 곳

**Peptidyl transferase activity** 는 **단백질이 아니라 23S/28S rRNA** 가 수행 — **ribozyme** 의 가장 중요한 사례.

### 8.4 번역의 단계

#### Initiation

박테리아:
- **Shine-Dalgarno sequence** (AGGAGG, AUG의 ~8 nt 상류) ↔ 16S rRNA 의 anti-SD 서열 결합
- IF1, IF2, IF3 인자
- fMet-tRNA (formyl-methionine)가 시작 tRNA

진핵:
- mRNA 5' cap ← eIF4E ← eIF4F complex
- 40S + Met-tRNAi 가 mRNA 5' 부터 **스캐닝(scanning)** 하며 첫 AUG 찾음 (**Kozak sequence**: ACCAUGG가 강함)
- 60S 결합 → 80S 활성 ribosome
- IRES (Internal Ribosome Entry Site): cap 없이 시작 — 일부 바이러스, 일부 세포 stress 때

#### Elongation

1. A site에 aminoacyl-tRNA 들어옴 (**EF-Tu/eEF1A** GTPase가 운반, GTP 결합 시 활성)
2. **Initial selection**: codon-anticodon Watson-Crick 결합 → 16S/18S rRNA 의 A1492·A1493·G530 (decoding center, *E. coli* 번호)이 minor groove 형태 인식 (**induced fit**) → EF-Tu의 GTPase 활성
3. **Proofreading**: GTP 가수분해 후 또 한 번 검문 — 잘못 매칭이면 EF-Tu·tRNA 떨어짐 (**kinetic proofreading**, Hopfield 1974)
4. Peptide bond 형성 — **23S/28S rRNA** 가 촉매 (P site tRNA의 ester bond를 A site amino acid의 α-NH₂가 공격 → peptide 이동). 단백질이 아니라 RNA가 효소 — **ribozyme**
5. **Translocation**: ribosome 한 codon 이동 (**EF-G/eEF2** GTPase, GTP 가수분해) — A→P, P→E, E→나감
6. 반복

속도: 박테리아 ~20 aa/s, 진핵 ~5 aa/s.
정확도: ~1/10⁴ (codon misincorporation rate). Initial selection (~1/100) × proofreading (~1/100) = 누적 ~1/10⁴.

**번역 차단 항생제** (모두 ribosome 표적):

| 항생제 | 표적 | 메커니즘 |
|---|---|---|
| **Streptomycin, gentamicin** | 30S decoding center | misreading 유발 |
| **Tetracycline** | 30S A site | aminoacyl-tRNA binding 차단 |
| **Chloramphenicol** | 50S peptidyl transferase | 펩티드 결합 차단 |
| **Erythromycin (macrolide)** | 50S exit tunnel | nascent chain 통과 차단 |
| **Linezolid** | 50S A site | initiation 차단 (Gram(+) 전용) |
| **Puromycin** | A site analog | premature termination (실험 도구) |

→ 박테리아 70S vs 진핵 80S 차이가 항생제 선택성의 분자적 근거.

#### Termination

- Stop codon (UAA/UAG/UGA) → tRNA 없음 → **Release factor (RF1/2 박테리아, eRF1 진핵)** 가 mimic
- 펩티드를 tRNA에서 가수분해로 떨어뜨림
- Ribosome subunit 분리 → 재활용

### 8.5 Codon Usage Bias

같은 아미노산을 코딩하는 여러 코돈 중, **종마다 선호하는 코돈** 이 다름.

원인:
- tRNA 풍부도 차이 (자주 쓰는 codon의 tRNA가 더 많음)
- GC 함량 편향
- 번역 속도·정확도 trade-off

응용:
- **Codon optimization**: 외래 유전자를 다른 종에서 잘 발현시키려고 codon 최적화 (재조합 단백질 생산, mRNA 백신 설계)
- 모더나·화이자 COVID mRNA 백신은 의도적으로 GC 함량·codon usage 최적화

### 8.6 Wobble Pairing

tRNA anticodon의 첫 자리(5')가 mRNA codon의 3번째 자리(3')와 만남 — 여기서 **비표준 결합** 허용:

| Anticodon 5'자리 | Codon 3'자리 (대응) |
|---|---|
| G | C 또는 U |
| U | A 또는 G |
| **I (Inosine)** | A, C, U |

→ 31~46개 tRNA 종류만으로 61개 sense codon 다 읽음.

---

## 9. 단백질 폴딩과 Chaperone

### 9.1 단백질 구조의 4단계

| 단계 | 정의 |
|---|---|
| **1차 (Primary)** | 아미노산 시퀀스 |
| **2차 (Secondary)** | α-helix, β-sheet, loops — 국소 패턴 |
| **3차 (Tertiary)** | 전체 3D 폴드 |
| **4차 (Quaternary)** | 여러 subunit이 모인 복합체 (예: hemoglobin = α₂β₂) |

### 9.2 Anfinsen Dogma — "시퀀스가 구조를 결정"

Christian Anfinsen (1972 노벨상): ribonuclease A를 denature 했다가 다시 native 조건으로 두면 **저절로 정확한 구조로 다시 폴딩** 됨.

→ "시퀀스 → 구조 → 기능" 의 정보 흐름 확정.

하지만 큰 단백질·복잡한 폴딩은 도움이 필요.

### 9.3 Chaperone (샤페론) — 폴딩 도우미

| Chaperone | 역할 |
|---|---|
| **HSP70** (Hsp70/DnaK) | nascent polypeptide 잡아 잘못 응집 방지, ATP 의존 |
| **HSP60** (GroEL/GroES, TRiC/CCT 진핵) | "통(barrel)" 구조 안에 가둬 폴딩 시도 |
| **HSP90** | 신호전달 단백질·steroid receptor 같은 metastable 단백질 안정화 — 항암 표적 |
| **HSP100** (ClpB) | 응집체 풀기 (disaggregase) |
| **Small HSPs** | 응집 방지 holdase |

이들은 **Heat Shock Protein (HSP)** 군 — 열 충격 때 발현 급증 (잘못된 폴딩 단백질 폭증 대응).

### 9.4 잘못된 폴딩과 질환

| 질환 | 분자적 원인 |
|---|---|
| **Alzheimer's** | β-amyloid plaque, tau tangle |
| **Parkinson's** | α-synuclein 응집 (Lewy body) |
| **Huntington's** | polyQ-expanded huntingtin 응집 |
| **ALS** | SOD1, TDP-43, FUS 응집 |
| **Prion 질환** (CJD, BSE) | PrPᶜ → PrPˢᶜ 형태 전환 |
| **Cystic Fibrosis** | ΔF508 CFTR — 폴딩 실패 → ERAD로 분해 |

→ 대부분의 신경퇴행성 질환 = **proteostasis (단백질 항상성) 실패**.

#### Aggregation의 분자 단계 — 공통 구조 amyloid fibril

대부분의 응집 질환은 **공통 구조** 로 수렴 — **cross-β sheet** (β-strand가 fibril 축에 수직, 4.7 Å 간격).

```
Native protein (folded)
       ↓ misfolding (mutation, ROS, aging, seed)
Partially unfolded intermediate (most toxic in many diseases)
       ↓ self-assembly
Oligomer (3-30 mer, soluble, very toxic — 진정한 neurotoxic species)
       ↓
Protofibril
       ↓
Mature amyloid fibril (insoluble, less toxic, sequester other proteins)
       ↓
Plaque / inclusion body
```

**Cryo-EM 시대** (2017~): amyloid fibril atomic structure 직접 결정 — Aβ, tau, α-synuclein, TDP-43, SOD1 등 모두 분해. 같은 단백질이라도 **strain** (다른 fibril 구조)이 다른 질환 표현형 결정 — prion 전파 메커니즘과 같음.

#### 단백질 응집 표적 신약

| 질환 | 약물 | 메커니즘 |
|---|---|---|
| **Alzheimer's** | **Lecanemab (Leqembi, 2023 FDA)**, **donanemab (2024)** | anti-Aβ mAb, plaque 제거 — 인지 감퇴 ~27-35% 둔화 (mild AD) |
| **TTR amyloidosis (ATTR)** | **Tafamidis** (TTR stabilizer), **patisiran/inotersen** (siRNA/ASO) | TTR tetramer 안정화 또는 합성 차단 |
| **Prion** | 임상 약물 없음 (PrP-targeting ASO 임상 시험 중) | |
| **CF (ΔF508)** | **Trikafta** | CFTR corrector + potentiator |
| **Parkinson's** | **Prasinezumab** (anti-αSyn mAb, phase 2/3) | |
| **Huntington's** | **Tominersen** (HTT ASO, phase 3 실패), **AMT-130** (AAV-RNAi) | |

#### Proteostasis network — 단백질 항상성

세포는 **단백질 합성·폴딩·운반·분해의 균형** (Balch et al. 2008):
- **HSF1 (Heat Shock Factor 1)**: HSP 발현 master regulator. stress 시 trimer 형성 → 핵 진입 → HSE 결합
- **NRF2-KEAP1**: 산화 stress 반응
- **UPR pathways** (IRE1, PERK, ATF6): ER stress
- **Autophagy** (mTOR, AMPK 조절)
- **노화**: proteostasis collapse — chaperone 발현 감소, autophagy 효율 저하

**노화의 hallmark "loss of proteostasis"** (López-Otín 2013, 2023): 신경퇴행·암·대사 질환의 공통 원인.

### 9.5 AlphaFold 혁명 (2020~2024)

**AlphaFold 2** (2020): MSA + Transformer + geometric attention → 단백질 3D 구조 예측 사실상 해결 (median GDT-TS > 90 in CASP14).

**AlphaFold DB**: 2억+ 단백질 구조 무료 공개 (전 인류 알려진 단백질 ~80% 커버).

**AlphaFold 3** (2024): 단백질 + DNA + RNA + 리간드 복합체 + PTM까지.

→ Anfinsen dogma가 "딥러닝으로 풀린" 첫 번째 큰 생물학 문제.

더 자세히 → [구조생물학](structural-biology) (X-ray, cryo-EM, AlphaFold 깊이), [for-ai/data/structural](../for-ai/data/structural)

---

## 10. 후번역 변형 (Post-Translational Modification, PTM)

단백질은 합성 직후 다양한 화학 그룹이 부착·제거되며 **기능이 조절** 됩니다.

### 10.1 주요 PTM 종류

| PTM | 부착 부위 | 부착 분자 | 효소 | 의미 |
|---|---|---|---|---|
| **Phosphorylation** (인산화) | Ser/Thr/Tyr (가끔 His) | 인산기 (PO₃²⁻) | Kinase / Phosphatase | 신호전달의 ON/OFF 스위치 — 인간 단백질 ~70%가 인산화됨 |
| **Ubiquitination** | Lys (K) | Ubiquitin (76 aa) | E1·E2·E3 ligase / DUB | 분해 신호(K48), 신호전달(K63), 자가포식 등 |
| **Acetylation** | Lys, N-terminus | Acetyl (CH₃CO) | HAT / HDAC | 히스톤 변형 (chromatin open), 대사 효소 조절 |
| **Methylation** | Lys, Arg | Methyl (CH₃) | HMT / KDM | 히스톤 코드, p53·Rb 조절 |
| **Glycosylation** | N-linked: Asn, O-linked: Ser/Thr | 당사슬 | OST 등 | 단백질 분비·수용체·항체 |
| **SUMOylation** | Lys | SUMO (작은 ubiquitin-like) | SAE1/2, Ubc9, E3 | 핵 운반, 전사 조절, DNA repair |
| **NEDDylation** | Lys | NEDD8 | 전용 enzymes | Cullin-RING ligase 활성화 |
| **Palmitoylation** | Cys | palmitate (C16 지방산) | DHHC PAT | 막 결합 |
| **Prenylation** | Cys (C-term CAAX) | farnesyl/geranylgeranyl | FT, GGT | Ras 등 GTPase 막 결합 |
| **ADP-ribosylation** | Glu, Asp, Arg, Lys | ADP-ribose | PARP | DNA repair 신호 |
| **Hydroxylation** | Pro, Lys | OH | 다양 | 콜라겐, HIF1α (산소 센서) |

### 10.2 PTM "Code" 개념

여러 PTM이 조합되어 **단백질의 기능 상태를 인코딩** 합니다.

#### Histone code 구체적 예 (H3, H4 중심)

| 변형 | 위치/의미 | 기능 |
|---|---|---|
| **H3K4me3** | promoter, 활성 유전자 TSS | active transcription. MLL/SET1 family가 추가, KDM5 family가 제거 |
| **H3K4me1** | enhancer (특히 H3K27ac와 동반) | poised → active enhancer |
| **H3K27me3** | broad domain, Polycomb 표적 (HOX 등) | facultative heterochromatin. **PRC2** (EZH2 + EED + SUZ12)가 추가 |
| **H3K27ac** | active enhancer·promoter | activation, p300/CBP가 추가 |
| **H3K9me3** | constitutive heterochromatin (반복 서열, centromere) | SUV39H1/2가 추가, HP1이 인식 → silencing |
| **H3K36me3** | gene body (활성 유전자) | SETD2가 추가. KO → kidney cancer (SETD2 LOF in ccRCC) |
| **H3S10ph** | mitosis marker | Aurora B kinase. 분열 단계 IF 마커 |
| **H4K20me1** | replication regulation | SET8/PR-Set7 |
| **H4K16ac** | chromatin decompaction | MOF/KAT8. 단일 잔기지만 30nm fiber 풀림에 결정적 |

**암 변이**:
- **EZH2 Y641 GOF** → H3K27me3 과잉 → follicular lymphoma. Tazemetostat (EZH2 inhibitor) FDA 승인
- **H3K27M** (pediatric glioma) → PRC2 억제 → 발생 유전자 탈억제. "oncohistone"
- **H3G34R/V** (giant cell tumor of bone, glioma)
- **DOT1L** (H3K79 methyltransferase) → MLL-rearranged AML 표적

#### Ubiquitin chain의 종류와 의미

Ubiquitin 자체에 7개 Lys (K6, K11, K27, K29, K33, K48, K63) + N-terminal Met (M1) → 8 종류 chain 가능:

| Chain | 신호 | 예 |
|---|---|---|
| **K48** | **proteasomal degradation** (가장 흔함, ~50%) | misfolded protein, cell cycle (cyclin) |
| **K63** | non-degradative — DNA repair, NF-κB, autophagy | TRAF6 signaling, RNF168 in DSB repair |
| **M1 (linear)** | **NF-κB** activation | LUBAC (HOIP+HOIL-1+SHARPIN)이 만듦 |
| **K11** | cell cycle (APC/C 표적) | cyclin B, securin |
| **K6, K27, K29, K33** | DNA repair, mitophagy 등 다양 | Parkin (K6, K11, K63 mix) |

이 "ubiquitin code" 가 같은 분자(Ub)로 완전히 다른 운명을 코딩 — 76 aa 단백질의 놀라운 정보 밀도.

- **Tubulin code**: α/β-tubulin의 C-terminal tail polyglutamylation·detyrosination → kinesin·dynein motor 친화도 결정. 일부 신경퇴행 질환과 연관
- **Phospho-code**: EGFR의 8개 Tyr 인산화 부위 (Y992, Y1045, Y1068, Y1086, Y1148, Y1173, ...) — 각각 다른 SH2/PTB domain 단백질 (Grb2, SHC, PLCγ, Cbl) 동원

→ 인간 게놈에 약 2만 유전자, 단백질 다양성은 splicing × PTM × localization으로 약 백만 단위로 폭발.

### 10.3 Kinase·Phosphatase의 시그널링 회로

```
신호 → Kinase ── 인산화 → 표적 단백질 (활성/억제)
                  ↑
               Phosphatase ── 탈인산화 ─→ 원상복귀
```

인간: ~518 kinase ("kinome"), ~189 phosphatase.
가장 자주 인산화되는 잔기: Ser (~86%) > Thr (~12%) > Tyr (~2%).
하지만 Tyr 인산화는 성장인자 신호의 핵심 — 적지만 영향 큼.

**암 치료**: 가장 큰 표적군 = kinase. Imatinib (BCR-ABL), trastuzumab (HER2), 등 50종 이상의 kinase inhibitor가 임상 승인.

---

## 11. 단백질 분해 (Degradation)

세포 내 모든 단백질은 일정 반감기 후 분해됩니다 (반감기 분~일 단위, 평균 1~2일).

### 11.0 단백질 반감기의 결정

같은 세포 안에서 단백질마다 반감기 ms~hours~days로 차이 큼:
- **Short-lived** (분 ~ 수십 분): cyclin, c-Myc, p53, IκB, HIF1α — 신호·세포주기 조절자
- **Medium** (수 시간 ~ 하루): 대부분 효소·구조 단백질
- **Long-lived** (수일 ~ 수주): histone, hemoglobin, crystallin (눈 lens는 평생), elastin (혈관·피부)

**N-end rule** (Varshavsky 1986): N-terminal 아미노산이 반감기 결정 — Arg, Lys, Phe, Leu, Trp (destabilizing) → 빠른 분해. Met, Gly, Ala (stabilizing) → 안정.

**Degron**: 분해 시그널 시퀀스
- **DSGxxS** phosphodegron — β-TrCP 인식 (예: IκBα Ser32/36, β-catenin S33/37/41/45)
- **D-box (RxxLxxxxN)**: APC/C 표적 (cyclin B)
- **KEN box**: APC/C 표적
- **PEST sequence** (Pro·Glu·Ser·Thr 풍부): 빠른 turnover marker (Cyclin, c-Fos, c-Myc)

### 11.1 Ubiquitin-Proteasome System (UPS)

```
Target protein
     +
ubiquitin ─── E1 (activation) ─── E2 (conjugation) ─── E3 (ligase, 특이성)
                                                          ↓
                                  Target ── (Ub)n ── chain (K48-linked usually)
                                                          ↓
                                                 26S proteasome
                                                          ↓
                                              짧은 펩티드 + ubiquitin 재활용
```

- **E1**: 1종 (UBA1, UBA6)
- **E2**: ~40종
- **E3 ligase**: **>600종** — 기질 특이성 결정. 가장 다양.
- **26S proteasome**: 19S regulatory + 20S core (chymotrypsin-like protease 활성)

**Ubiquitin chain의 의미**:
- K48-linked: 분해 신호
- K63-linked: 신호전달, DNA repair
- K11, K27, K29, K33: 다양한 신호
- M1 (linear): NF-κB 등

**임상**:
- **Proteasome inhibitor**: **bortezomib** (Velcade, β5 subunit covalent binder, boronate) → multiple myeloma 1차 치료. **Carfilzomib** (epoxyketone, β5), **ixazomib** (oral) 후속
- **PROTAC** (PROteolysis TArgeting Chimera): 표적 단백질 binder ─ linker ─ E3 ligase binder (CRBN ligand thalidomide-derived 또는 VHL ligand). 표적과 E3를 강제 연결 → polyub → 분해
  - **ARV-110 (bavdegalutamide)**: AR 표적 (전립선암), CRBN-engaging
  - **ARV-471 (vepdegestrant)**: ER 표적 (유방암), CRBN-engaging — phase 3
  - **DT2216**: BCL-XL 표적, VHL-engaging — 혈소판 보존 (platelet은 VHL 없음)
  - 장점: 촉매적 작용 (한 PROTAC이 여러 표적 분해), "기존엔 약 못 만들던 표적" 도 분해 (scaffold protein, TF)
- **Molecular glue**: 작은 분자가 E3 ligase 기질 특이성을 재프로그래밍
  - **Lenalidomide, pomalidomide** (IMiD): CRBN에 결합 → IKZF1/3 zinc finger 인식 → 분해 (multiple myeloma)
  - **Indisulam**: DCAF15-RBM39 분해 (acute myeloid leukemia 시험)
  - **CR8**: cyclin K 분해
- **Deubiquitinase (DUB) inhibitor**: USP7 (HAUSP) inhibitor — p53 안정화 시도
- **NAE1 inhibitor (pevonedistat)**: cullin neddylation 차단 → CRL E3 ligase 비활성 → 광범위

### 11.2 Autophagy (자가포식)

큰 단백질 응집체·소기관 통째로 분해.

- **Macroautophagy**: 이중막 vesicle(autophagosome)이 단백질·organelle 감싸 → lysosome 융합 → 분해
- **Chaperone-mediated autophagy (CMA)**: HSC70 + LAMP-2A → lysosome으로 직접 운반
- **Selective autophagy**: mitophagy (미토콘드리아), pexophagy (퍼옥시좀), aggrephagy (응집체), xenophagy (병원체)

핵심 인자: **ATG** (autophagy-related) 유전자군 (Yoshinori Ohsumi, 2016 노벨상), **LC3**, p62/SQSTM1.

기아 상태에서 활성화 → 자기 자신 일부를 먹어 에너지·아미노산 확보.

### 11.3 ERAD (ER-Associated Degradation)

소포체(ER)에서 잘못 폴딩된 단백질 → retro-translocation → cytosol의 proteasome으로.

- 만성 ER stress → **UPR (Unfolded Protein Response)**: IRE1, PERK, ATF6 경로 활성
- 회복 못 하면 → apoptosis

→ 당뇨병(β cell), 신경퇴행, 암 등 다양한 질환에서 핵심.

더 자세히 → [세포생물학](cell-biology) (autophagy, lysosome, ER)

---

## 12. 분자생물학의 핵심 실험 기술

### 12.1 PCR (Polymerase Chain Reaction)

1985년 Kary Mullis 발명 (1993 노벨상). 한 DNA 분자를 수십억 배로 증폭.

```
싸이클 (1회):
  1. Denaturation (94~98°C, 30s) — 이중나선 풀림
  2. Annealing (50~65°C, 30s) — primer 결합
  3. Extension (72°C, ~1 kb/min) — Taq polymerase로 신장
   → 25~35 사이클 반복 → 2^n 배 증폭
```

**Taq polymerase**: 온천 박테리아 *Thermus aquaticus* 에서 분리 — 95°C에서도 견딤 (그래서 PCR이 가능).

변형:
- **qPCR (real-time PCR)**: SYBR Green / TaqMan probe로 사이클마다 정량 — 발현 측정
- **RT-PCR**: RNA → cDNA → PCR (역전사 + 증폭)
- **Digital PCR (dPCR, ddPCR)**: 단일 분자 분배 → 절대 정량 (희귀 변이 검출)
- **High-fidelity PCR**: Pfu, Q5 — proofreading 있는 효소 (cloning용)

### 12.2 Sanger Sequencing

1977년 Frederick Sanger 발명 (1980 노벨상, 그의 두 번째 — 인슐린 아미노산 서열로 1958년 첫 노벨상).

원리: **ddNTP (dideoxy)** — 3' OH가 없어 사슬 종결.
4개 색소로 표지된 ddNTP 혼합 PCR → capillary electrophoresis → 색 순서가 시퀀스.

- read length: ~800-1000 bp
- 한 read 정확도: 99.99%+
- throughput: 낮음 (한 번에 수십~수백 reaction)
- 인간 게놈 프로젝트의 작업마(workhorse) — 13년·30억 달러 소요

### 12.3 NGS 혁명 (2005~)

**Illumina (Solexa, 2005~)**: bridge amplification + sequencing by synthesis (SBS) + 가역적 형광 종결제.

```
DNA 단편 → adapter ligation → flow cell 표면에 hybridize → bridge PCR (cluster 형성)
→ cycle: 형광 nucleotide 1개 incorporate → 이미지 캡쳐 → 다음 cycle
→ 동시에 수억 개 cluster 동시 시퀀싱
```

- read length: 짧음 (50~300 bp paired-end)
- throughput: 매우 높음 (한 run에 수십~수백 Gb)
- 비용: 1 Gb 당 $1~$10 (지난 20년간 약 10⁶배 하락)

**기타 NGS**:
- **454 (Roche)**: pyrosequencing — long read였지만 비용·에러 문제로 단종
- **Ion Torrent**: pH 변화 측정 — 시약 단순, 일부 응용
- **PacBio HiFi (Sequel)**: SMRT (Single Molecule Real-Time) — 15~25 kb HiFi reads, 99.9% accuracy
- **Oxford Nanopore (ONT)**: 단일 분자를 nanopore 통과시키며 전류 변화 측정 — 수 kb~Mb 단위 long read, real-time, 휴대 가능 (MinION)

**Sequencing 종류** (입력 분자별):
- **WGS** (Whole Genome Seq): 전체 DNA
- **WES** (Whole Exome Seq): 단백질 코딩 영역만 (~2%) → 비용 절약
- **RNA-seq**: 전사체
- **scRNA-seq**: 세포 단위
- **ChIP-seq**: 특정 단백질 결합 DNA
- **ATAC-seq**: open chromatin
- **Bisulfite-seq / Methyl-seq**: DNA methylation
- **Hi-C**: 3D 게놈 contact

더 자세히 → [for-ai/data/genomics](../for-ai/data/genomics), [전사체학](transcriptomics), [후성유전체학](epigenomics)

### 12.4 Gel Electrophoresis (겔 전기영동)

DNA·RNA·단백질을 크기로 분리.

- **Agarose gel**: 100 bp ~ 수십 kb (DNA, RNA)
- **PAGE (Polyacrylamide)**: < 1 kb DNA, 작은 단백질
- **SDS-PAGE**: 단백질에 SDS (음전하 균일화) + heat denaturation → 크기로만 분리
- **PFGE (Pulsed-field)**: 매우 큰 DNA (~Mb)

### 12.5 Blotting 시리즈

| Blot | 분자 | 검출 |
|---|---|---|
| **Southern blot** | DNA | 라벨된 probe 혼성화 (1975 Ed Southern) |
| **Northern blot** | RNA | 같은 원리, RNA용 |
| **Western blot** | 단백질 | 항체 |

NGS 시대에 Southern·Northern은 사용 줄었지만 Western blot은 여전히 단백질 정량의 표준.

### 12.6 ChIP-seq (Chromatin Immunoprecipitation Sequencing)

특정 단백질이 어느 DNA에 결합했는지 게놈 전체 매핑.

```
세포 → formaldehyde fixation (단백질-DNA crosslink) → DNA 단편화
→ 표적 단백질 항체로 면역침전 (IP) → crosslink reversal → DNA 정제 → NGS
→ peak calling (MACS2 등) → binding site 목록
```

응용: 전사인자 binding site, 히스톤 변형 분포, polymerase 위치.

확장: **CUT&RUN**, **CUT&Tag** — 더 적은 세포로, 더 깨끗하게.

### 12.6.5 단백질 상호작용·구조 분석

| 기법 | 측정 |
|---|---|
| **Y2H (Yeast Two-Hybrid)** | 두 단백질 결합 → 효모 reporter 활성. high-throughput interactome |
| **Co-IP + MS** | 항체로 한 단백질 침전 → 결합 단백질을 MS 동정 (AP-MS) |
| **BioID, TurboID** | promiscuous biotin ligase fusion → 근접 단백질 biotin 표지 (10 nm 반경) |
| **APEX** | engineered peroxidase, biotin-phenol + H₂O₂ → 매우 빠른 표지 (수초) |
| **Crosslinking + MS (XL-MS)** | DSS, BS3 등 chemical crosslink → 거리 제약 |
| **HDX-MS (Hydrogen-Deuterium Exchange)** | 단백질 dynamics, 결합 영역 |
| **SPR (Surface Plasmon Resonance)** | 결합 친화도·dynamics (kon, koff, KD) |
| **ITC (Isothermal Titration Calorimetry)** | 결합 ΔH, ΔS, KD |
| **FRET / smFRET** | 두 형광체 거리 (1-10 nm), 단일분자 dynamics |
| **NMR** | 작은 단백질 구조·dynamics, 약물 binding |
| **X-ray crystallography** | 정적 고해상도 구조 (~1-3 Å) |
| **Cryo-EM** | 큰 복합체 (>50 kDa), 막단백질, dynamics (~2-4 Å with single-particle, ~1 Å에 근접) |
| **MicroED** | 마이크로결정, 작은 분자도 가능 |
| **AlphaFold2/3** | 시퀀스 → 3D 구조 + 복합체 (DeepMind) |

### 12.7 CRISPR-Cas9 — 유전자 편집

2012년 Jennifer Doudna·Emmanuelle Charpentier (*Science*) 가 in vitro 증명, 2013년 Feng Zhang Lab·George Church Lab 이 인간세포 적용. 2020년 노벨화학상 (Doudna·Charpentier).

원리:
- **Cas9**: 박테리아 면역계의 DNA 절단 효소
- **gRNA (guide RNA, sgRNA)**: ~20 nt — 표적 DNA와 상보적
- **PAM (Protospacer Adjacent Motif)**: NGG (SpCas9) — Cas9가 인식 필요한 옆 서열

```
gRNA + Cas9 → 표적 DNA 결합 → DSB 생성
                                    ↓
                       ┌────────────────┐
                       │                │
                     NHEJ            HR (with template)
                       │                │
                     Indel          Precise edit
                  (KO 효과)         (knock-in)
```

응용:
- **Knockout (KO)**: NHEJ로 frameshift 유도 → 기능 상실
- **Knock-in (KI)**: HR template로 정확한 서열 도입
- **Base editing** (David Liu, 2016~): Cas9 nickase + deaminase → C→T 또는 A→G 변환 (DSB 없이)
- **Prime editing** (David Liu, 2019): Cas9 nickase + reverse transcriptase + pegRNA → 모든 종류의 작은 편집
- **CRISPRi / CRISPRa**: dCas9 (catalytically dead) + KRAB (repressor) or VPR (activator) → 발현 조절
- **Screening (CRISPR screen)**: gRNA library로 게놈 전체 KO 후 표현형 선택 → 필수 유전자·약물 표적 발굴

임상: **Casgevy (exa-cel)** — 2023년 FDA 승인 첫 CRISPR 치료제 (sickle cell anemia, β-thalassemia).

더 자세히 → [for-ai/tasks/clinical](../for-ai/tasks/clinical) (genetic medicine), [유전체학](genomics)

---

## 13. 비코딩 RNA (Non-coding RNA, ncRNA)

"단백질을 코딩하지 않는 RNA". 한때 "junk" 로 취급됐지만, **인간 전사체의 ~80%** 가 ncRNA.

### 13.1 종류와 길이

| 종류 | 길이 | 역할 | 발견 시기 |
|---|---|---|---|
| **rRNA** | 18S, 5.8S, 28S, 5S | 리보솜 코어, peptidyl transferase | 1950s |
| **tRNA** | ~76 nt | 아미노산 운반 | 1958 |
| **snRNA** (U1, U2, ...) | ~150 nt | spliceosome 구성 | 1970s |
| **snoRNA** (small nucleolar) | ~70-200 nt | rRNA 변형 가이드 (메틸화, pseudouridylation) | 1980s |
| **miRNA** | ~22 nt | mRNA 3'UTR 결합 → 발현 억제 | 1993 (lin-4 in *C. elegans*) |
| **siRNA** | ~21-23 nt | RNAi, 외래 RNA 방어 | 1998 (Fire & Mello) |
| **piRNA** | ~26-31 nt | 생식세포에서 transposon 억제 | 2006 |
| **lncRNA** (long non-coding) | >200 nt | 다양 — 조절, scaffold, decoy | 2000s~ |
| **circRNA** (circular) | varies | 5'-3' 결합된 원형 — miRNA sponge | 2012~ |
| **tRNA fragment** (tRF) | ~14-30 nt | 발현 조절, stress 반응 | 최근 |
| **eRNA** (enhancer RNA) | varies | enhancer 활성 markeer | 2010 |

### 13.1.5 RNA modification — m⁶A 시스템 외 다른 변형

**rRNA·tRNA의 PTM**:
- rRNA에 ~200 변형 site (인간 28S에 95+ Ψ, 100+ 2'-O-methylation)
- **snoRNA**가 guide: H/ACA snoRNA (Ψ 변환), C/D snoRNA (2'-O-methylation)
- **Dyskerin (DKC1)** 변이 → X-linked dyskeratosis congenita (telomerase complex 결손 같이)
- tRNA: ~50 변형 (m⁶A, Ψ, dihydrouridine, queuosine, mcm⁵s²U at wobble position, ...)
- **TRMT10A** 변이 → microcephaly + diabetes

### 13.2 microRNA (miRNA)

```
miRNA 유전자 → Pri-miRNA → (Drosha) → Pre-miRNA (~70 nt hairpin)
                                          ↓ export (Exportin-5)
                                       세포질
                                          ↓ Dicer 절단
                                       miRNA duplex (~22 nt)
                                          ↓ RISC 로딩 (Argonaute)
                                       Mature miRNA (one strand)
                                          ↓ 표적 mRNA 3'UTR seed match
                                       번역 억제 + 분해
```

- **Seed sequence** (2~8 nt) 가 결정적 — 한 miRNA가 수백 mRNA 조절
- 인간 miRNA ~2,500종, 단백질 코딩 유전자의 ~60% 가 miRNA 표적
- 암·심장·대사 질환의 biomarker로 활발히 연구
- 치료제 시도: miR-122 (HCV), miR-21 등

### 13.3 lncRNA — 가장 다양하고 가장 덜 알려진

- **XIST**: X 염색체 비활성화 (female의 두 X 중 하나 침묵)
- **HOTAIR**: HOX 유전자 클러스터 조절
- **MALAT1**: nuclear speckle, splicing 조절, 암에서 발현 증가
- **NEAT1**: paraspeckle 형성

기능 메커니즘:
- Scaffold (단백질 복합체 조립 platform)
- Decoy (TF 잡아두기)
- Guide (chromatin 변형 효소를 특정 부위로)
- Enhancer RNA / cis-acting (자기 옆 유전자 조절)

### 13.4 RNA 치료제 시대

- **Antisense oligonucleotide (ASO)**: nusinersen (SMA), inotersen (TTR amyloidosis), eteplirsen (DMD)
- **siRNA therapeutic**: patisiran (TTR), lumasiran (hyperoxaluria) — Alnylam
- **mRNA 백신**: Pfizer-BioNTech, Moderna COVID-19 백신 (2020) — RNA biology 의 신약 응용 최대 성과
- **CRISPR-Cas13**: RNA editing — 잠재적 치료

더 자세히 → [전사체학](transcriptomics)

---

## 14. 세부 영역 — 분자생물학의 sub-fields

분자생물학은 다음 세부 분과를 포함합니다.

| 세부 분과 | 초점 |
|---|---|
| **Genome biology** | 유전체 전체 구조·조직 — [유전체학](genomics) 으로 |
| **RNA biology** | ncRNA, splicing, RNA modification (m6A 등) — [전사체학](transcriptomics) |
| **Protein biology / biochemistry** | 효소 동력학, 단백질 상호작용 — [단백질체학](proteomics), [구조생물학](structural-biology) |
| **Chromatin biology / Epigenetics** | DNA 메틸화, 히스톤 변형 — [후성유전체학](epigenomics) |
| **Molecular genetics** | 분자 수준 유전 메커니즘 — [유전학](genetics) |
| **Developmental molecular biology** | 발생 과정의 유전자 발현 조절 |
| **Synthetic biology** | 분자생물학 도구로 새 회로 설계 — [시스템생물학](systems-biology) |
| **Molecular medicine** | 질환의 분자 메커니즘 — [암유전체학](cancer-genomics) 등 |

---

## 15. 주요 연구 방법 — 한눈에

| 카테고리 | 방법 | 측정 대상 |
|---|---|---|
| **DNA 정량/구조** | PCR, qPCR, dPCR, Sanger seq, NGS, long-read seq, FISH, karyotyping | DNA 서열·copy number |
| **RNA 정량** | qRT-PCR, RNA-seq, scRNA-seq, in situ hybridization, smFISH | RNA 발현·위치 |
| **단백질 정량** | Western blot, ELISA, mass spectrometry, flow cytometry, IHC, IF | 단백질 양·위치·PTM |
| **단백질-DNA** | ChIP-seq, CUT&RUN, CUT&Tag, EMSA | TF binding |
| **단백질-단백질** | Co-IP, Y2H, BioID, AP-MS, FRET | 상호작용 |
| **단백질-RNA** | CLIP-seq, RIP-seq, eCLIP | RBP binding sites |
| **염색질 구조** | ATAC-seq, DNase-seq, Hi-C, ChIA-PET, Micro-C | open/3D chromatin |
| **유전자 기능** | KO/KI mouse, CRISPR screen, RNAi screen, transgenic | 유전자 → 표현형 |
| **단백질 구조** | X-ray, NMR, cryo-EM, AlphaFold | 3D 구조 |
| **In vitro 시스템** | recombinant protein, cell-free expression, ribosome display | 분자 단위 정밀 |

상세 도구·코드는 [for-ai/data/](../for-ai/data/) 트랙으로.

---

## 16. 현재 미해결 문제 (Open Questions)

### 16.1 RNA 세계의 첫 출발

- 최초의 자기 복제 RNA가 어떻게 화학적으로 만들어졌는가?
- **Sutherland Lab (Cambridge MRC)**: 한 pre-biotic 화학 경로 제시 (2009~) — 그러나 완전한 그림 미완

### 16.2 단백질 폴딩의 "동역학"

- AlphaFold는 **정적 구조** 를 잘 풀지만 **동역학(conformational dynamics)** 은 못 잡음
- Intrinsically disordered protein (IDP) — 게놈의 ~30%가 IDP 영역을 가짐. 구조가 없는데 기능은 있음?
- **Allostery** 와 동역학 간 관계
- "Conformational ensemble" 예측이 다음 큰 문제

### 16.3 비코딩 게놈의 의미

- 인간 게놈의 ~2% 만 단백질 코딩. 나머지 98%는?
- ENCODE는 "80% 가 어떤 기능을 갖는다" 주장 (2012) — 논쟁 격렬
- **Junk DNA**의 진정한 비율?

### 16.4 PTM-Code의 디코딩

- 한 단백질에 수십~수백 가지 PTM 가능 — 조합의 의미는?
- Histone code는 진정한 "code" 인가, 통계적 마커인가?
- 단일세포·단일분자 수준의 PTM 측정 기술 필요

### 16.5 lncRNA의 진짜 기능 비율

- 인간에 ~2만 lncRNA. 기능 검증된 것은 < 5%
- 나머지는 진정한 기능 vs 전사 노이즈?

### 16.6 RNA 변형 (Epitranscriptome)

- m⁶A (가장 흔함, ~25% mRNA), m⁵C, Ψ (pseudouridine), m¹A, m⁷G ...
- 100+ RNA 변형 종류. 각각의 기능, 조절은?
- "RNA epigenetics" — 신생 분야

#### m⁶A (N⁶-methyladenosine) — 가장 잘 연구된 RNA 변형

- 인간 mRNA에 평균 3-5 m⁶A site, 대부분 `DRACH` motif (D=A/G/U, R=A/G, H=A/C/U) 의 A에 부착
- **Writer**: **METTL3 + METTL14 + WTAP** 복합체가 추가 (METTL3가 catalytic)
- **Eraser**: **FTO** (지방·비만 GWAS hit!), **ALKBH5** 가 제거 — 가역적
- **Reader**: **YTHDF1/2/3** (cytoplasm, 안정성·번역), **YTHDC1** (nucleus, splicing·export), IGF2BP1/2/3 (안정성 향상)
- 기능: mRNA 안정성, 번역 효율, splicing, nuclear export, miRNA processing
- 분포: stop codon 근처·3'UTR·긴 internal exon에 풍부
- 질환: AML에서 METTL3·FTO 과발현, glioblastoma에서 ALKBH5
- 측정: m⁶A-seq, MeRIP-seq, miCLIP (단일 nucleotide 해상도), Nanopore direct RNA-seq

#### 기타 mRNA 변형

| 변형 | 빈도 | 기능 |
|---|---|---|
| **m⁵C** (5-methylcytosine) | rare in mRNA | NSUN2, DNMT2 효소. tRNA에 많음, mRNA에선 적음 |
| **m¹A** | ~10⁻⁴ | TRMT6/61A. structural disruption (Watson-Crick face) |
| **Ψ (pseudouridine)** | ~수십 per mRNA | PUS1-10. RNA 안정성, **mRNA 백신에 N1-methylpseudouridine** 사용 — 면역 반응 감소·번역 효율 증가 (Karikó·Weissman 2005, 2023 노벨생리의학상) |
| **m⁷G** | cap (5' end) + 일부 internal | cap structure, eIF4E 결합 |
| **A-to-I editing** | ADAR1/2, 주로 Alu repeat double-strand 영역 | proteome diversification (GluR2 Q/R site), innate immunity |
| **m⁶Am** | cap에 인접 (first nt after cap) | PCIF1 효소. 안정성 ↑ |

mRNA 백신 (BNT162b2, mRNA-1273) 의 모든 U가 N1-methylpseudouridine으로 대체 — 인체 면역의 TLR·RIG-I 자극을 피하면서 번역은 유지하는 핵심 trick.

### 16.7 Liquid-Liquid Phase Separation (LLPS, 액-액 상분리)

- 세포 내 무막 소기관 (nucleolus, P-body, stress granule)이 LLPS로 형성됨이 2009년경부터 밝혀짐
- ALS, neurodegenerative disease와 직결 (FUS, TDP-43)
- 정상 vs 병적 LLPS의 경계는?

### 16.8 분자생물학의 인과(causation)와 상관(correlation) 분리

- omics 데이터는 **상관관계** 만 보여줌. 인과 추론은?
- Mendelian randomization, perturbation screen (CRISPR), 단일세포 추적 등이 답을 시도

---

## 17. 미래 방향 — AI와 분자생물학

### 17.1 단백질 설계 (Protein Design)

**de novo protein design**: 자연에 없던 단백질을 컴퓨터로 설계.

- **Rosetta** (David Baker Lab, ~2003~)
- **RFdiffusion** (2022): diffusion model로 backbone 생성
- **ProteinMPNN** (2022): 주어진 backbone에 시퀀스 디자인
- **ESM3, ESMFold** (Meta): 단백질 LM

2024 노벨화학상: David Baker (단백질 설계), Demis Hassabis·John Jumper (AlphaFold).

응용: 항체 설계, 효소 공학, 백신 항원 설계, biosensor.

### 17.2 RNA 설계

- mRNA 백신 codon 최적화 → 전체 시퀀스·구조 최적화
- siRNA / ASO 표적 예측
- RNA 3D 구조 예측 (AlphaFold 3, RhoFold)
- Aptamer 설계 (RNA 약물)

### 17.3 단일세포 multi-omics

한 세포에서 **여러 layer 동시 측정**:
- scRNA-seq + scATAC-seq + CITE-seq (단백질) + spatial
- → "세포 atlas" (Human Cell Atlas, HuBMAP)
- foundation model: **scGPT, Geneformer, scFoundation**

→ [단일세포체학](single-cell-omics)

### 17.4 In silico cell

- 세포 전체 시뮬레이션 — Karr et al. *Mycoplasma genitalium* 전체 시뮬레이션 (2012)
- 진핵 세포 전체 시뮬레이션은 아직 멀음
- AI 기반 surrogate model 가능성 (Stanford 등)

### 17.5 Genome-scale 모델

- DNA LM (Evo-2, HyenaDNA) — 게놈을 토큰화하여 학습
- Genome editing outcome 예측 (CRISPR off-target, base editing efficiency)
- Genome-wide perturbation 효과 예측 (PerturbNet, GEARS)

### 17.6 분자생물학 ↔ Generative AI

- "What if" 질문: 이 유전자를 KO하면 transcriptome 어떻게 변할까? (Perturb-seq + foundation model)
- 인공 생명체 설계: synthetic minimal genome (Craig Venter, *Mycoplasma laboratorium*, 2010 / 2016 minimized)
- xenobiology: 비자연 염기 (Romesberg Lab의 X/Y unnatural base pair)

---

## 18. 참고

### 18.1 관련 페이지

**같은 트랙**:
- [세포생물학](cell-biology) — 분자가 모인 단위
- [유전학](genetics) — 형질로 본 결과
- [진화생물학](evolutionary-biology) — 시간축
- [유전체학](genomics) — DNA 전체
- [전사체학](transcriptomics) — RNA 전체
- [단백질체학](proteomics) — 단백질 전체
- [후성유전체학](epigenomics) — DNA 변형·히스톤
- [구조생물학](structural-biology) — 단백질 3D

**다른 트랙**:
- [for-ai/mental-model](../for-ai/mental-model) — AI 엔지니어를 위한 짧은 버전
- [for-ai/data/genomics](../for-ai/data/genomics) — DNA 데이터·도구
- [for-ai/data/transcriptomics](../for-ai/data/transcriptomics) — RNA 데이터·도구
- [for-ai/data/structural](../for-ai/data/structural) — 단백질 구조·AlphaFold

### 18.2 권장 교과서

| 책 | 수준 | 특징 |
|---|---|---|
| **Alberts et al., *Molecular Biology of the Cell* (7th ed., 2022)** | 학부~대학원 | 분자생물학·세포생물학 표준 교과서. 1500쪽. "MBoC" 로 통칭 |
| **Lodish et al., *Molecular Cell Biology* (9th ed., 2021)** | 학부~대학원 | MBoC의 대안, 같은 수준 |
| **Watson et al., *Molecular Biology of the Gene* (7th ed., 2013)** | 학부 | Watson 직접 저자. 역사적 맥락 풍부 |
| **Krebs et al., *Lewin's GENES XII* (2017)** | 학부~대학원 | gene-centric, 유전자 발현 깊이 |
| **Branden & Tooze, *Introduction to Protein Structure* (2nd ed.)** | 대학원 | 단백질 구조 입문 표준 |

### 18.3 핵심 논문 (역사적)

- Watson & Crick (1953) "Molecular Structure of Nucleic Acids" *Nature* — 한 페이지 논문
- Meselson & Stahl (1958) — Semiconservative replication 증명
- Jacob & Monod (1961) "Genetic regulatory mechanisms in the synthesis of proteins" *J Mol Biol* — operon
- Crick (1970) "Central Dogma of Molecular Biology" *Nature* — 12년 후 정리
- Mullis et al. (1986) "Specific enzymatic amplification of DNA in vitro" *Cold Spring Harb Symp Quant Biol* — PCR
- IHGSC (2001) "Initial sequencing and analysis of the human genome" *Nature* — HGP draft
- Jinek et al. (2012) "A programmable dual-RNA–guided DNA endonuclease in adaptive bacterial immunity" *Science* — CRISPR-Cas9
- Jumper et al. (2021) "Highly accurate protein structure prediction with AlphaFold" *Nature*

### 18.4 온라인 자료

- **Nature Education / Scitable** — 분자생물학 무료 교재
- **HHMI BioInteractive** — 시각 자료, animation
- **iBiology** — 학자 직접 강의 영상
- **OpenStax Biology** — 무료 학부 교재

---

*최종 갱신일: 2026-06-01*
