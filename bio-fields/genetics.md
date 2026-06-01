---
title: 유전학 (Genetics)
parent: 생물학 분야별 (Bio Fields)
nav_order: 3
---

# 유전학 (Genetics)
{: .no_toc }

형질(trait)은 어떻게 부모에서 자식으로 전달되는가 — 그리고 그 전달의 통계가 어떻게 집단·진화·질환을 결정하는가.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. 분야 개요

**유전학(Genetics)** 은 **형질의 유전 패턴** 을 다룹니다.
[분자생물학](molecular-biology) 이 DNA의 분자 구조와 작동을 다룬다면, 유전학은 그 한 단계 위 — **변이(variation)와 그 변이가 다음 세대로 어떻게 전달되는지** 를 다룹니다.

> "한 형질의 변이가 부모 집단과 자식 집단에서 어떻게 분포하는가" — 이것이 유전학의 정량적 골격.

유전학은 두 큰 흐름이 만나는 자리입니다.
1. **분자 유전학(Molecular Genetics)** — 변이가 분자적으로 무엇인지 (점돌연변이, indel, CNV, ...)
2. **집단·계량 유전학(Population & Quantitative Genetics)** — 집단 안에서 변이가 어떻게 흐르고 형질이 어떻게 예측되는지

### 다른 분야와의 관계

| 분야 | 다루는 단위 |
|---|---|
| [분자생물학](molecular-biology) | DNA·RNA·단백질 분자 자체 |
| 유전학 (현재) | **유전자 ↔ 형질** 의 통계적 관계, 변이의 전달 |
| [유전체학](genomics) | 게놈 전체 (변이 카탈로그 + 구조) |
| [진화생물학](evolutionary-biology) | 시간축 — 변이가 종 사이에서 어떻게 누적되나 |
| [기능유전체학](functional-genomics) | 변이가 어떻게 기능에 영향 (GWAS, eQTL) |

{: .important }
> 21세기 유전학은 분자생물학과 통계학의 합작입니다. 멘델의 완두콩에서 출발해 백만 명 GWAS와 polygenic score 까지 — 같은 분야인지 의심스러울 만큼 도구는 다르지만, 질문의 본질은 같습니다: **"변이가 어떻게 형질을 만드는가."**

---

## 2. 역사와 이정표 (Milestones)

### 2.1 멘델 이전 (~1900)

| 연도 | 사건 |
|---|---|
| 1865 | **Gregor Mendel**, 완두콩 교배 결과 발표 *Versuche über Pflanzen-Hybriden* — 묻혔다 |
| 1866 | 학회지 출판, 35년간 무시 |
| 1900 | de Vries, Correns, Tschermak 가 **동시에 멘델 재발견** — 유전학의 진짜 시작 |

### 2.2 고전 유전학 (1900~1953)

| 연도 | 사건 |
|---|---|
| 1902 | Walter Sutton·Theodor Boveri, **염색체 유전설(Chromosome Theory)** — 멘델의 "factor" = 염색체 |
| 1909 | Wilhelm Johannsen, **유전자(gene)** 용어 도입 (genotype vs phenotype 구분도) |
| 1910 | Thomas Hunt Morgan, *Drosophila* 흰눈 돌연변이 — **유전자가 염색체 위에 있다** 증명. 1933 노벨상 |
| 1911 | Alfred Sturtevant, **첫 유전자 지도 (linkage map)** — 학부생이었음 |
| 1927 | Hermann Muller, **X선이 돌연변이 유발** — 1946 노벨상 |
| 1928 | Griffith의 **transformation** — 유전 정보의 물질적 본질 단서 |
| 1941 | Beadle·Tatum, **"One gene, one enzyme"** *Neurospora* — 1958 노벨상 |
| 1944 | **Avery·MacLeod·McCarty** — 유전 물질 = DNA |
| 1953 | **Watson·Crick** 이중나선 (분자 유전학의 출발) |

### 2.3 분자 유전학 시대 (1953~2000)

| 연도 | 사건 |
|---|---|
| 1956 | Tjio·Levan, 인간 염색체 수 = **46개** 확정 |
| 1959 | Jérôme Lejeune, **trisomy 21 = Down syndrome** |
| 1961 | Jacob·Monod, **lac operon** — 유전자 발현 조절 |
| 1966 | 유전 부호 해독 완료 |
| 1973 | Cohen·Boyer, 첫 클로닝 |
| 1977 | Sanger sequencing |
| 1980 | David Botstein 등, **RFLP** 를 유전자 지도용 marker로 — 첫 인간 linkage map의 시작 |
| 1983 | James Gusella 등, **Huntington's disease** 가 chromosome 4에 — 첫 인간 유전 질환 mapping |
| 1989 | Lap-Chee Tsui·Francis Collins, **CFTR (cystic fibrosis)** — positional cloning의 표준 사례 |
| 1990~2003 | **Human Genome Project** |
| 1996 | 첫 **HapMap** 발상 — 인구별 LD block |
| 2001 | 인간 게놈 초안 |

### 2.4 Post-genomic Era (2000~현재)

| 연도 | 사건 |
|---|---|
| 2002~2005 | **HapMap Project** — SNP 빈도·LD 카탈로그 |
| 2005 | **첫 GWAS** (AMD, complement factor H) — *Science* 본문 1쪽 |
| 2007 | Wellcome Trust Case Control Consortium (WTCCC) — 7개 질환 첫 대규모 GWAS |
| 2008~ | **1000 Genomes Project** — 전 세계 인구 sequencing 데이터 공개 |
| 2012 | **ENCODE** — non-coding regulatory 영역 카탈로그 |
| 2016 | **gnomAD (ExAC 후속)** — 수십만 인간 exome/genome 변이 빈도 |
| 2017 | **CRISPR base editing** (David Liu) |
| 2018 | UK Biobank 500k WES/SNP data 공개 |
| 2020s | Polygenic Risk Score (PRS) 임상 가능성 논의 |
| 2022 | **T2T-CHM13** — 완성된 인간 게놈 |

{: .tip }
> **유전학의 큰 변곡점 3가지**: 1900 (멘델 재발견), 1953 (DNA 구조), 2003 (HGP 완료). 각각 약 50년 간격. 다음 변곡점이 무엇이 될지가 현재 연구의 주제.

---

## 3. 핵심 개념 — 어휘 정의

### 3.1 기본 용어

| 용어 | 정의 |
|---|---|
| **Gene (유전자)** | 보통 한 단백질·기능적 RNA 코딩 단위. 정의는 시대마다 변화 |
| **Allele (대립유전자)** | 한 유전자의 변이형 (예: AA, Aa, aa의 A·a) |
| **Locus (좌)** | 게놈 상의 특정 위치 (유전자일 필요 없음) |
| **Genotype (유전형)** | 개체의 allele 조합 (AA, Aa, aa) |
| **Phenotype (표현형)** | 관찰되는 형질 (키, 색, 질환 유무 등) |
| **Homozygous (동형접합)** | 두 allele 같음 (AA, aa) |
| **Heterozygous (이형접합)** | 두 allele 다름 (Aa) |
| **Hemizygous** | 한 쪽 만 (남성의 X chromosome 유전자, X-linked) |
| **Wild type (WT)** | 자연 빈도가 높은 표준형 |
| **Mutant** | 변이형 |
| **Dominant (우성)** | 이형접합 시 표현형 결정하는 allele |
| **Recessive (열성)** | 이형접합 시 표현형 안 나타나는 allele |
| **Penetrance (침투도)** | 같은 genotype 가진 사람 중 phenotype 나타나는 비율 (0~100%) |
| **Expressivity (표현도)** | 표현형의 강도/정도 (같은 변이가 가벼울 수도, 심할 수도) |
| **Pleiotropy** | 한 유전자가 여러 형질에 영향 |
| **Epistasis** | 한 유전자의 효과가 다른 유전자에 따라 달라짐 |

### 3.2 표기법 (HGVS Nomenclature)

| 수준 | 표기 | 예 |
|---|---|---|
| **Genomic** | `g.` | `NC_000007.14:g.117559590G>A` |
| **Coding (cDNA)** | `c.` | `NM_000492.4:c.1521_1523delCTT` (ΔF508 in CFTR) |
| **Protein** | `p.` | `NP_000483.3:p.Phe508del` |
| **Mitochondrial** | `m.` | `m.3243A>G` (MELAS) |

좌표:
- `c.` (CDS): start codon A가 +1 (그 앞은 −1, −2, ... 음수 / UTR 영역)
- `g.` (genomic): reference 좌표 그대로

변이 종류:
- `>` substitution (`c.1A>G`)
- `del` deletion (`c.1521_1523del`)
- `ins` insertion (`c.4insG`)
- `delins` (= indel)
- `dup` duplication
- `inv` inversion
- `fs` frameshift (`p.Glu5fs`)
- `*` stop codon (`p.Arg128*` = nonsense)

→ 변이 표기는 항상 **transcript ID + version** 필수 (NM_000492.**4** 의 4번 — 버전 바뀌면 좌표 바뀜).

---

## 4. 멘델 유전학 (Mendelian Genetics)

### 4.1 멘델의 법칙

Mendel은 1856~1863년 sweet pea 7가지 형질을 교배하며 다음 법칙을 발견했습니다.

#### 제1법칙: 분리의 법칙 (Law of Segregation)

> "한 형질을 결정하는 한 쌍의 factor (= allele) 는 생식세포 형성 시 무작위로 분리되어 각 생식세포에 하나씩 들어간다."

```
부모: Aa  ×  Aa
        │
   생식세포: A 또는 a (50:50)
        │
   자손: AA : Aa : aA : aa = 1 : 2 : 1
                            (표현형 비 3:1 if A dominant)
```

#### 제2법칙: 독립의 법칙 (Law of Independent Assortment)

> "두 형질의 allele는 생식세포 형성 시 서로 독립적으로 분리된다."

```
AaBb × AaBb → 9 A_B_ : 3 A_bb : 3 aaB_ : 1 aabb  (표현형 9:3:3:1)
```

단, 이 법칙은 **두 유전자가 다른 염색체에 있거나 멀리 떨어진 경우** 만 성립.
→ **연관(Linkage)** 의 발견 (Morgan, 1910) 으로 제2법칙의 예외 인식.

### 4.2 우성·열성 — 단순하지 않음

#### Complete Dominance (완전우성)

- Aa = AA 의 표현형
- 멘델 완두콩의 모든 형질

#### Incomplete Dominance (불완전우성)

- Aa = AA와 aa의 중간 표현형
- 예: snapdragon 빨강(RR) × 흰색(rr) → Rr 분홍

#### Codominance (공우성)

- Aa = AA + aa 두 표현형 모두 나타남
- 예: 인간 ABO 혈액형 IᴬIᴮ → AB 표현형 (A·B 항원 둘 다)
- 예: 적혈구 sickle cell trait HbA/HbS → 정상 + sickle 적혈구 공존

#### Multiple Alleles

- 한 유전자에 **2개 이상의 allele**
- ABO 혈액형: Iᴬ, Iᴮ, i — 3 allele, 6 genotype, 4 phenotype (A, B, AB, O)
- HLA 유전자: 수천 allele — 세계에서 가장 다형성 (polymorphic) 유전자

### 4.3 멘델리안 질환 — 대표 사례

#### Autosomal Recessive (상염색체 열성)

| 질환 | 유전자 | 빈도 | 특징 |
|---|---|---|---|
| **Cystic Fibrosis (CF, 낭포성섬유증)** | **CFTR** (chr 7q31) | 유럽계 1/2,500, carrier 1/25 | 점막 분비물 점성↑. ΔF508 변이가 70% |
| **Sickle Cell Anemia (겸상적혈구)** | **HBB** (chr 11p15) | 아프리카계에서 흔함 | β-globin Glu6Val. 말라리아 저항성으로 heterozygous advantage |
| **Phenylketonuria (PKU)** | **PAH** (chr 12q23) | 1/10,000~50,000 | 페닐알라닌 대사 결손 → 신경 손상. 신생아 스크리닝 |
| **Tay-Sachs disease** | **HEXA** (chr 15q23) | Ashkenazi Jews에서 ~1/3,600 | hexosaminidase A 결손 |
| **β-thalassemia** | **HBB** | 지중해·동남아 흔함 | β-globin 부족, 빈혈 |

→ 부모가 모두 carrier (Aa) 면 자손 1/4이 환자, 2/4 carrier, 1/4 정상.

#### 대표 질환의 분자 메커니즘 — "왜 왜 발병하는가"

**Cystic Fibrosis — CFTR ΔF508 (p.Phe508del)**:
- CFTR = cAMP 의존 Cl⁻ channel (ABC transporter family). 폐·췌장·생식관 상피 정점부
- ΔF508 = NBD1 (nucleotide binding domain 1) 의 Phe508 잔기 결손 → **folding defect** → ER에서 ERAD로 분해 → 막에 도달하는 단백질 거의 없음
- Class I-VI 변이 분류:
  - Class I (G542X 등): nonsense → no protein
  - Class II (ΔF508): folding/trafficking 결함 (가장 흔함)
  - Class III (G551D): gating 결함 (열려도 닫혀 있음)
  - Class IV (R117H): conductance 감소
  - Class V (splicing): 양 감소
  - Class VI: stability 감소
- 임상 약물: **Ivacaftor** (CFTR potentiator, Class III에 효과), **Lumacaftor·Tezacaftor** (corrector, ΔF508 folding 일부 회복), **Trikafta = elexacaftor+tezacaftor+ivacaftor** (2019) — ΔF508 homo·hetero 양쪽에 효과, 폐기능 ~14% 개선

**Sickle Cell — HBB c.20A>T (p.Glu6Val, "E6V")**:
- β-globin의 6번째 아미노산 Glu(전하) → Val(소수성) — 단일 점돌연변이
- 탈산소화 시 HbS가 hydrophobic patch로 polymerize → 14-strand fiber → 적혈구 sickle 모양 → 작은 혈관 폐색·용혈
- **Heterozygote advantage**: HbA/HbS는 sickle 적혈구 부분 형성 → *Plasmodium falciparum* 감염된 RBC가 빨리 제거 → 말라리아 저항. 사하라 이남 아프리카·중동·인도에서 HbS allele 빈도 5-25%
- 치료: hydroxyurea (HbF 유도), **Casgevy (exa-cel, 2023 FDA)** — CRISPR로 BCL11A 침묵 → fetal hemoglobin 재활성

**Phenylketonuria — PAH 변이 (>1000종)**:
- PAH (phenylalanine hydroxylase) + BH4 cofactor → Phe → Tyr 대사
- LOF → Phe 축적 → 뇌 발달 손상 (Phe가 LAT1으로 BBB 통과해 다른 aa import 차단)
- 신생아 스크리닝 (Guthrie test, 1960s) — 평생 저Phe 식이로 정상 발달 가능. 한국 신생아 스크리닝 표준 포함
- **Sapropterin (Kuvan)**: BH4 보충 — 일부 missense에 효과
- **Pegvaliase**: phenylalanine ammonia lyase 효소요법

**Tay-Sachs — HEXA c.1278+1G>C (Ashkenazi 1278insTATC), p.Pro51Ser 등**:
- Hexosaminidase A (αβ heterodimer) 결손 → GM2 ganglioside 축적 → 신경세포 사멸
- 영아 발병형: 6개월 정상 발달 후 퇴행, ~4세 사망. 안저에 cherry-red spot
- Ashkenazi Jews에서 carrier 1/30 (founder mutation) — Bnei Brak/Dor Yeshorim 등 종교적 carrier screening

#### Autosomal Dominant (상염색체 우성)

| 질환 | 유전자 | 특징 |
|---|---|---|
| **Huntington's disease (HD)** | **HTT** (chr 4p16.3) | CAG 반복 확장 (>40 = 발병). 중년 발병, 가차없이 진행 |
| **Achondroplasia** (왜소증) | **FGFR3** (chr 4p16) | 가장 흔한 왜소증. 점돌연변이 G380R |
| **Marfan syndrome** | **FBN1** (chr 15q21) | fibrillin-1, 연결조직 |
| **Familial Hypercholesterolemia (FH)** | **LDLR** (chr 19p13) | LDL receptor — 콜레스테롤 항상 높음 |
| **BRCA1/BRCA2** | 17q21 / 13q12 | 유방암·난소암 유전적 소인. 침투도 ~60-80% |
| **Neurofibromatosis 1 (NF1)** | **NF1** (chr 17q11) | café-au-lait spot, neurofibroma |
| **Polycystic Kidney Disease (ADPKD)** | **PKD1·PKD2** | 신장 낭종 |

부모 한 명만 환자 (Aa) 여도 자손 1/2이 환자.

#### Dominant 질환 분자 메커니즘 예시

**Huntington's disease — HTT CAG repeat expansion**:
- HTT (Huntingtin) exon 1의 CAG 반복 (polyQ 코딩) 길이가 결정적:
  - <27: 정상
  - 27-35: intermediate (자식에서 확장 위험)
  - 36-39: reduced penetrance (일부만 발병, 늦게)
  - **≥40: full penetrance, 평균 ~45세 발병**
  - 60+: juvenile HD (<20세)
- 발병 연령은 CAG 길이와 강한 역상관 (R² ~70%)
- 메커니즘: 확장된 polyQ → 응집·toxic gain-of-function → 신경세포 (특히 striatum의 medium spiny neuron) 사멸. wild-type HTT 기능 자체도 일부 손실
- **Anticipation**: 부계 유전 시 더 확장 (정자 생성 시 mismatch repair 실패) — 같은 가족 내에서 세대마다 발병 빨라짐
- 치료 시도: **Tominersen** (HTT 표적 ASO, Roche·Ionis) — phase 3 실패 (2021), 후속 분석 중. **AMT-130** (AAV-RNAi) 임상

**Achondroplasia — FGFR3 c.1138G>A (p.Gly380Arg)**:
- FGFR3 transmembrane domain 점돌연변이 (CpG site의 G>A) — **가장 흔한 단일 점돌연변이 질환**, 인간 단일 nucleotide 중 가장 높은 mutation rate site
- ~80%가 de novo (father의 정자에서, 부계 나이 의존)
- GOF: 활성 정지 안 됨 → 연골세포 분화 차단 → 사지 짧음
- **Vosoritide** (CNP analog, 2021 FDA) — FGFR3 신호 길항

**Marfan syndrome — FBN1 (>1800 변이)**:
- Fibrillin-1 미세섬유 → ECM 구조 + TGF-β sequester
- LOF → TGF-β 과활성 → 대동맥 dilation, aortic dissection
- **Losartan** (AT1R blocker) — 임상시험에서 TGF-β 감소

**BRCA1/BRCA2 — DSB repair 매개자**:
- Knudson two-hit: germline LOF (heterozygous 출생) + somatic LOH → tumor
- BRCA1 lifetime risk: 유방암 ~72%, 난소암 ~44%
- BRCA2: 유방암 ~69%, 난소암 ~17%, 췌장암·전립선암 증가
- **PARP inhibitor** (olaparib, talazoparib) 합성치사 — 정상세포는 BRCA wild-type 한 카피로 살아남고 종양은 둘 다 없어 사멸
- 한국인 흔한 founder variant: BRCA1 c.5470_5471del, BRCA2 c.7480C>T (홍은희·서울대 연구)

#### X-linked Recessive (X 연관 열성)

| 질환 | 유전자 | 특징 |
|---|---|---|
| **Duchenne Muscular Dystrophy (DMD)** | **DMD** (chr Xp21) — 가장 큰 인간 유전자 (2.4 Mb) | 남아 1/3,500 |
| **Hemophilia A** | **F8** (chr Xq28) | factor VIII 결손 |
| **Color blindness** (red-green) | **OPN1LW/MW** | 남성 ~8%, 여성 ~0.5% |
| **Fragile X syndrome** | **FMR1** (chr Xq27) | CGG 반복 확장. 가장 흔한 유전적 지적장애 |

남성(XY)은 X 하나라서 한 변이만 있어도 환자. 여성(XX)은 한쪽만 변이면 carrier (대부분 정상).

#### X-linked Dominant

| 질환 | 유전자 | 특징 |
|---|---|---|
| **Rett syndrome** | **MECP2** | 거의 모두 여아 (남아는 보통 자궁 내 사망) |
| **Vitamin D-resistant rickets** | **PHEX** | |
| **Incontinentia pigmenti** | **IKBKG** | |

### 4.4 Pedigree (가계도) 분석

```
표준 기호:
   ☐  남성 정상         ☐─○   부부
   ○  여성 정상         │
   ■  남성 환자        ┴──┴
   ●  여성 환자       자손
   ⊠  사망
   ◐  carrier         더블 라인: 근친혼
```

유전 양식 추론:

| 패턴 | 양식 |
|---|---|
| 모든 세대 환자 + 부모 한 명 항상 환자 | Autosomal dominant |
| 부모 정상 + 자손에서 등장, 양성 모두 영향 | Autosomal recessive |
| 남성에 편중, 환자 어머니는 carrier | X-linked recessive |
| 남성에서 더 심함, 부자 전달 없음 (father → son 없음) | X-linked dominant |
| 어머니에서만 자식으로 (남녀 모두) | Mitochondrial |

---

## 5. 비멘델리안 유전 (Non-Mendelian Inheritance)

멘델의 깔끔한 법칙이 깨지는 경우들.

### 5.1 Mitochondrial Inheritance (모성 유전)

- 수정 시 정자의 미토콘드리아는 분해 → **어머니의 mtDNA만 전달**
- 모든 자녀(남녀)에게 전달, 그러나 다음 세대 전달은 **딸만** 가능
- 가계도: 어머니 → 모든 자녀, 아버지 → 자녀 0

질환:
- **MELAS** (m.3243A>G), **MERRF**, **LHON** (Leber's optic neuropathy)
- 표현형 다양 (heteroplasmy threshold)

### 5.2 Genomic Imprinting (각인)

같은 유전자라도 **부모 어느 쪽에서 왔는지에 따라 발현 패턴이 다름**.

DNA methylation·histone modification로 한쪽 allele만 발현 (parent-of-origin specific).

**Prader-Willi vs Angelman syndrome** — 둘 다 15q11-q13 deletion, 그러나 어느 쪽 부모 유래냐에 따라 완전히 다른 표현형:

| 결실 유래 | 질환 | 표현형 |
|---|---|---|
| 아버지 chr15 결실 (모성 allele만 남음, 모성 allele는 imprinted off) | **Prader-Willi** | 비만, 지적장애, 근긴장저하 |
| 어머니 chr15 결실 (부성 allele만 남음, 부성 allele는 imprinted off) | **Angelman** | 지적장애, 운동실조, 잦은 웃음 |

같은 결실, 부모만 다르면 표현형이 다름 — Mendel의 가정 (allele은 부모 유래와 무관) 완전히 깨짐.

#### 주요 imprinted cluster의 분자 구조

**11p15.5 cluster (IGF2/H19)**:
- 부성: IGF2 (성장인자) 발현, H19 (lncRNA) 침묵
- 모성: IGF2 침묵, H19 발현
- ICR1 (imprinting control region) 의 CpG island: 부성은 methylated → CTCF 결합 못 함 → enhancer가 IGF2 도달. 모성은 unmethylated → CTCF 결합 → insulator → IGF2 차단
- **Beckwith-Wiedemann syndrome (BWS)**: 모성 ICR1 hypermethylation 또는 부성 UPD → IGF2 과발현. 거대증, Wilms tumor 위험. 1/13,700
- **Silver-Russell syndrome (SRS)**: 반대로 부성 ICR1 hypomethylation → IGF2 발현 감소 → 성장 지연

**15q11-q13 cluster (Prader-Willi / Angelman)**:
- **부성 발현 유전자**: SNRPN, NDN, MAGEL2, MKRN3, snoRNA (SNORD116)
- **모성 발현 유전자**: UBE3A (E3 ubiquitin ligase, 뇌에서만 imprinted)
- PWS-IC, AS-IC (각각 differentially methylated region)
- 4가지 발병 메커니즘 (PWS): (1) 부성 결실 ~70%, (2) 모성 UPD ~25%, (3) imprinting defect ~3%, (4) translocation 1%
- **Topotecan, artesunate** 시도 — UBE3A paternal silenced copy 재활성 (AS 치료)

**14q32 cluster (DLK1-DIO3)**, **7q32 (MEST)**, **6q24 (PLAGL1)**, **20q13 (GNAS)** 등 ~100 imprinted 유전자. 대부분 lncRNA 또는 발생·성장 인자.

**임상 의의**:
- **ART (assisted reproductive technology) → imprinting disorder 위험 약간 증가** (BWS, AS) — IVF의 epigenetic reprogramming 영향 가능성
- Brain-specific imprinting (UBE3A in neurons only)
- **Conflict theory** (David Haig): 부성 allele은 자원 더 빼내려는 방향 (IGF2 ↑), 모성 allele은 후속 자식과 균형 (H19, IGF2 ↓) → imprinting 진화 동력

### 5.3 Anticipation (선행)

세대를 거치며 **발병이 더 일찍, 더 심하게**.

원인: **Triplet repeat expansion** (반복 서열이 세대마다 늘어남)
- Huntington's: CAG 반복 (10~35 정상, 40+ 발병)
- Fragile X: CGG (5~44 정상, 200+ 발병)
- Myotonic dystrophy: CTG (50+ 발병)

#### 반복 서열 확장 질환의 분류 — 메커니즘별

| 카테고리 | 위치 | 질환·반복 |
|---|---|---|
| **PolyQ (CAG in CDS)** | exon, 단백질 polyQ tract | **Huntington's (HTT)**, SCA1 (ATXN1), SCA2 (ATXN2), SCA3 (ATXN3), SCA6 (CACNA1A), SCA7 (ATXN7), SCA17 (TBP), SBMA (AR), DRPLA — 모두 단백질 응집 |
| **PolyA (GCN expansion)** | exon | OPMD (PABPN1), SPD |
| **5' UTR (CGG)** | 전사 후 hairpin, methylation·silencing | **Fragile X (FMR1)** — CGG > 200, FMR1 침묵, FMRP 없음, 지적장애 |
| **3' UTR (CTG)** | nuclear RNA foci, splicing regulator sequester | **Myotonic dystrophy 1 (DM1, DMPK)** — CUG repeat이 MBNL1 sequester |
| **Intronic (CCTG, GGGGCC)** | RNA foci + RAN translation | **DM2 (CNBP)**, **C9orf72 (ALS/FTD)** — GGGGCC, 가장 흔한 가족성 ALS 원인 |
| **Promoter/non-coding** | gene silencing | **Friedreich's ataxia (FXN)** — GAA, 110~1700 repeat |

**확장 메커니즘**:
- DNA replication slippage (especially in lagging strand)
- MMR이 역설적으로 확장 촉진 (OGG1·MSH2/3)
- Hairpin·G-quadruplex·triplex 형성 → polymerase stall → 확장

**RAN translation (Repeat-Associated Non-AUG)**:
- start codon 없이 모든 frame에서 번역
- C9orf72 GGGGCC: poly-GA, GP, GR, PR, PA — 모두 toxic dipeptide
- 신생 분야, 거의 모든 repeat expansion 질환에 적용

**진단**: Southern blot (long repeats), repeat-primed PCR (large CGG·CTG·GAA), long-read seq (PacBio·ONT) — Nanopore가 표준이 되는 추세.

**FMR1 premutation**: 50-200 CGG — 정신지체 아님, 그러나 **FXTAS (Fragile X-associated tremor/ataxia syndrome)** 위험 (남성 노년) + **POI (premature ovarian insufficiency)** 위험 (여성). RNA gain-of-function 메커니즘.

### 5.4 Mosaicism (모자이크)

한 개체 안에 **유전적으로 다른 세포 집단** 공존.
- Somatic mosaicism: 발생 중 돌연변이 (분열하는 세포의 일부에만)
- Germline mosaicism: 생식세포 일부만 변이 → 가계도가 anomalous
- **Chimerism**: 두 수정란이 융합 → 두 zygote의 세포가 한 개체 안에

암은 본질적으로 somatic mosaicism (clonal expansion).

#### X-inactivation — 여성의 모자이크

여성 (XX) 의 두 X 중 하나가 **무작위로** 침묵 → 한 X allele만 발현 (dosage compensation).

- **XIST** lncRNA (Xq13) 가 자기 chromosome 전체를 코팅 → Polycomb 동원 → H3K27me3 + H2AK119ub → heterochromatin → **Barr body** 형성
- 발생 초기 (~배아 100세포 단계)에 결정, 이후 그 세포 후손은 같은 X 침묵 유지
- **Tortoiseshell cat**: 한 X에 orange allele, 다른 X에 black allele — X-inactivation으로 patch pattern. 거의 모두 암컷 (XX), 가끔 XXY 수컷
- **여성 X-linked recessive carrier**의 모자이크 발현:
  - Hemophilia A carrier: 일부 세포만 정상 F8 → 출혈 위험 변동
  - DMD carrier: 일부 근육 섬유 dystrophin 결손 → mild myopathy 가능
- **Escape genes**: X 비활성에서 벗어나는 ~15% 유전자 (XIST, KDM6A, USP9X 등) — Turner 증후군에서 haploinsufficient
- **Skewed inactivation**: 무작위가 아닌 한쪽 편향 → X-linked 질환 carrier가 환자처럼 발현

#### De novo mutation의 분포·속도

- 한 인간 zygote 당 평균 ~70-80개 새 점돌연변이 (Kong et al. 2012, Jonsson 2017)
- ~75-80%가 부계 유래 (정자 줄기세포의 평생 분열)
- 아버지 1년 나이 → +1.5 mutations
- de novo CNV: ~0.01-0.02 / zygote
- de novo SV: 매우 드물지만 큰 영향 (Williams syndrome 등)
- **자폐 (ASD)**: de novo LGD (likely gene disrupting) 변이가 ~30% 기여, 평균 ~1-2/sample (SFARI)
- **정신분열병**: de novo CNV (22q11.2 deletion 등), de novo missense 일부 기여
- **지적장애 (severe ID)**: de novo가 가장 큰 원인 (~50%)
- 부계 나이 효과 (Paternal Age Effect, PAE) 질환: achondroplasia (FGFR3), Apert (FGFR2), MEN2 (RET) — 정자줄기세포 PAE 변이의 positive selection

### 5.5 Uniparental Disomy (UPD)

두 chr이 한쪽 부모에서만 유래 — meiotic error의 한 결과.
- Imprinting disorder의 원인 중 하나

---

## 6. 염색체 (Chromosome) 구조와 이상

### 6.1 인간 염색체

- **22 쌍 상염색체 (autosome)** + **1 쌍 성염색체 (sex chromosome)**
- 총 23 쌍 = 46개 (diploid, 2n)
- 생식세포는 23개 (haploid, n)

### 6.2 Karyotype (핵형)

염색체를 크기·band 패턴으로 배열한 그림.

```
표기: 46,XX (정상 여성), 46,XY (정상 남성)
       45,X (Turner)
       47,XXY (Klinefelter)
       47,XX,+21 (Down syndrome, female)
       46,XY,t(9;22)(q34;q11) (BCR-ABL translocation)
       46,XX,del(5)(q31) (5q minus)
```

**G-banding**: Giemsa 염색 → 어두운/밝은 띠 패턴. 각 chromosome에 고유 패턴 → 식별 가능.

### 6.3 염색체 수적 이상 (Aneuploidy)

| 이상 | 표기 | 질환 | 빈도 |
|---|---|---|---|
| **Trisomy 21** | 47,+21 | **Down syndrome** | 1/700 (산모 나이 의존) |
| **Trisomy 18** | 47,+18 | **Edwards syndrome** | 1/5,000, 대부분 1세 전 사망 |
| **Trisomy 13** | 47,+13 | **Patau syndrome** | 1/16,000, 대부분 신생아 사망 |
| **Monosomy X** | 45,X | **Turner syndrome** | 여성 1/2,500. 키 작음, 무월경 |
| **47,XXY** | 47,XXY | **Klinefelter syndrome** | 남성 1/1,000. 키 큼, 불임 |
| **47,XYY** | 47,XYY | XYY syndrome | 1/1,000. 대개 표현형 미미 |
| **47,XXX** | 47,XXX | Triple X | 1/1,000 |

**Trisomy 16**: 가장 흔한 trisomy. 대부분 자궁 내 사망 (전체 1/3 분기 유산의 ~15%).

### 6.4 구조적 이상 (Structural Aberration)

| 종류 | 모식 | 예 |
|---|---|---|
| **Deletion** | abcd**efg**h → abcdh | 5q minus (MDS), DiGeorge (22q11.2 del), Williams (7q11.23 del) |
| **Duplication** | abcd → abcdcd | 7q11.23 dup (Williams 반대) |
| **Inversion** | abcd**efg**h → abcd**gfe**h | pericentric (centromere 포함), paracentric (포함 안 함) |
| **Translocation** | t(9;22): chr 9 + chr 22 일부 교환 | **Philadelphia chromosome** = BCR-ABL fusion → CML, ALL. imatinib 표적 |
| **Robertsonian translocation** | 두 acrocentric chr가 short arm 결손 후 융합 | ~3-4% Down syndrome은 t(14;21) |
| **Isochromosome** | 한 arm이 두 copy, 다른 arm 결손 | i(Xq) Turner의 변형 |
| **Ring chromosome** | 양 끝 결손 후 원형 | 매우 드뭄 |

### 6.5 Polyploidy

- **2n** (diploid): 정상 인간
- **3n** (triploid), **4n** (tetraploid): 인간에서는 치명적, 식물에서는 흔함 (밀 6n, 딸기 8n)
- 일부 어류·양서류는 polyploid가 정상

---

## 7. 연관과 재조합 (Linkage & Recombination)

### 7.1 Linkage — 멘델 제2법칙의 예외

같은 염색체에 가까이 있는 유전자들은 함께 유전됨 (= linkage).
1910 Morgan, 1911 Sturtevant.

```
부모 1: AB/AB           부모 2: ab/ab
                  │
            F1: AB/ab (heterozygous)
                  │
   생식세포 (decussate 시):
   - Non-recombinant (NR): AB, ab    ← 흔함
   - Recombinant (R):       Ab, aB    ← 드뭄 (crossover 시에만)
```

### 7.2 Recombination Frequency

```
recombination frequency = (# recombinant offspring) / (total offspring)
```

- 두 유전자가 매우 가까우면 → frequency ~0
- 두 유전자가 멀거나 다른 chr → frequency 0.5 (= 50% = 무관)

### 7.3 Centimorgan (cM)

유전자 거리의 단위. **1 cM = 1% recombination frequency**.

- 인간 전체 genetic map: ~3,500 cM
- 인간 genome 물리적 크기: ~3,000 Mb
- 평균: **1 cM ≈ 1 Mb** (그러나 영역마다 다름, recombination hotspot 존재)

### 7.4 Linkage Map vs Physical Map

| 지도 | 단위 | 측정 |
|---|---|---|
| **Genetic (linkage) map** | cM | recombination frequency |
| **Physical map** | bp, Mb | DNA 거리 |
| **Cytogenetic map** | band | karyotype band |

### 7.5 Crossover (교차) 메커니즘

Prophase I of meiosis 에서:
1. Homolog 쌍 정렬 (synapsis, Synaptonemal Complex)
2. **SPO11** 이 DSB 생성
3. resection (5'→3' 절단)
4. ssDNA가 homolog로 침투 (RAD51 mediated)
5. Holliday junction 형성
6. **Resolvase** 가 잘라 crossover or non-crossover 결과

**Recombination hotspot**: PRDM9 (zinc finger TF) 가 결합하는 부위가 hotspot 형성 — 인간 hotspot 위치는 PRDM9 allele 따라 달라짐 (개인차).

#### PRDM9 — 인간 meiotic hotspot의 master

- PRDM9 = SET domain (H3K4me3, H3K36me3 추가) + KRAB + SSXRD + C-terminal zinc finger array
- **Zinc finger array가 매우 다형성**: 13-fold tandem repeat, 각 finger 가 3 bp 인식 → ~39 bp DNA 모티프
- 인간 PRDM9 A allele 표적 motif: `CCNCCNTNNCCNC` (consensus, Baudat et al. 2010 *Science*)
- 인구·개인마다 PRDM9 allele 다름 → hotspot 위치 다름 (~40% 일치, ~60% 개인 특이)
- **Hotspot 분포**: 인간 genome의 ~1% 영역에 60%의 recombination 집중 — non-uniform
- 평균 25-50 hotspot가 한 chromosome에 사용됨 per meiosis
- **Hotspot의 진화**: erosion paradox — hotspot motif 자체가 더 빠르게 mutate되어 사라짐. PRDM9가 빠르게 진화해 새 hotspot 찾아감 (Red Queen)
- *Mus musculus* — PRDM9 KO → meiotic arrest, 불임. 인간에서는 일부 oligozoospermia와 연관
- **PRDM9 종 분기 역할**: 마우스 hybrid sterility의 첫 "speciation gene" — 다른 종 PRDM9 조합이 meiotic catastrophe 유발

### 7.6 Linkage Analysis — 질환 유전자 찾기

가계도에서 질환 형질과 marker 의 co-segregation 분석.

**LOD score (Logarithm of Odds)**:
```
LOD = log10 [ L(linkage at θ) / L(no linkage, θ=0.5) ]
```
- LOD > 3 → linkage 강한 증거 (P < 0.05 정도)
- LOD < −2 → linkage 배제

전통적 positional cloning의 첫 단계 — Huntington's, CFTR, BRCA1 등 모두 linkage analysis로 시작.

**현대에서는** linkage analysis는 mendelian disease 가족 연구에 여전히 쓰이고, **연관성 (association)** 은 GWAS로.

---

## 8. 양적 형질 (Quantitative Trait)

### 8.1 정성 vs 정량

| 종류 | 예 |
|---|---|
| **Qualitative (이산)** | 혈액형, mendelian disease 유무 |
| **Quantitative (연속)** | 키, 체중, 혈압, BMI, 혈당, IQ, 발현 수준 |

연속 형질은 **여러 유전자 + 환경** 의 종합 — **polygenic inheritance**.

### 8.2 형질의 분산 분해

표현형 분산 V_P 를 구성요소로 분해:

```
V_P = V_G + V_E + V_GxE

V_G = V_A + V_D + V_I

V_A: additive genetic variance (allele 효과의 합)
V_D: dominance variance (allele 상호작용 within locus)
V_I: epistatic variance (loci 간 상호작용)
V_E: environmental variance
V_GxE: gene-environment interaction
```

### 8.3 Heritability (유전율)

**Broad-sense heritability**: H² = V_G / V_P
**Narrow-sense heritability**: h² = V_A / V_P

- 0 ~ 1 (또는 0~100%)
- "이 집단·이 환경에서 형질 분산의 몇 %가 가산적 유전 효과로 설명되는가"
- 개인의 형질에 대해 말하는 게 아님 (집단 통계)
- 환경·집단에 따라 달라짐

추정 방법:
- **Twin study**: MZ (monozygotic, 100% 유전적 동일) vs DZ (dizygotic, 50%) 상관 비교. h² ≈ 2(r_MZ − r_DZ)
- **Family study**: 부모-자식, 형제 상관
- **SNP-based heritability (h²_SNP)**: GWAS chip SNP가 설명하는 분산. GCTA, LDSC

**예시 h²** (인간):
- 키: ~0.8
- BMI: ~0.4-0.7
- 혈압: ~0.3-0.5
- 정신분열병: ~0.7-0.8 (놀랄 정도로 높음)
- 우울증: ~0.4
- 흡연·음주 행동: ~0.4-0.5
- 종교성·정치 성향: ~0.3-0.4

### 8.4 QTL (Quantitative Trait Locus)

**QTL mapping**: 양적 형질에 영향을 주는 유전자 좌 찾기.

전통적 방법 (model organism):
1. 두 strain (high vs low 형질) 교배
2. F2 또는 RIL 만들어 형질 측정 + genotyping
3. marker 별로 형질 평균 차이 통계 검증

인간에서는 GWAS가 사실상 QTL mapping.

**eQTL (expression QTL)**: SNP가 유전자 발현에 영향. 본격적 연구는 [기능유전체학](functional-genomics).

### 8.5 Polygenic Score / PRS

여러 SNP의 효과를 합산:

```
PRS_i = Σ_j (β_j × x_ij)

β_j: SNP j 의 효과 추정치 (GWAS에서)
x_ij: 개인 i 의 SNP j genotype (0, 1, 2)
```

응용:
- 심혈관 질환·당뇨·정신질환 위험 예측
- 키·BMI 예측 (이미 ~40% R²)
- 임상 도입 논쟁 중 (보험·차별 우려)

**문제점**:
- GWAS 대부분 유럽계 → 다른 인종에서 **transferability 떨어짐**
- PRS의 정확도는 유럽 < 동아시아 < 아프리카계 순으로 떨어짐 (놀랄 정도)
- 윤리적·사회적 함의

#### Cross-ancestry PRS 정확도 — 한국인 적용 현실

Martin et al. 2019 *Nat Genet*: UK Biobank 유럽계 학습 PRS의 R²를 1.0으로 했을 때,
- East Asian: ~0.5 (절반)
- South Asian: ~0.6
- African: ~0.2-0.4 (1/5 ~ 1/3)

원인:
- **Allele frequency 차이**: 유럽계에서 흔한 SNP가 동아시아에서 드물거나 반대
- **LD 패턴 차이**: tag SNP가 다른 causal variant와 연관 — recombination 역사 차이
- **Effect size 차이**: GxE 또는 GxG로 인해 같은 변이도 다른 효과
- **Untyped variants**: 인구별 특이 변이가 array에 포함 안 됨

#### 한국인 인구 유전 자원

| 자원 | 내용 | 운영 |
|---|---|---|
| **KoGES (Korean Genome and Epidemiology Study)** | ~21만 코호트, SNP array + 일부 WES | 질병관리청 KDCA |
| **KBA (Korea Biobank Array, Affymetrix Axiom)** | 833k SNP, 한국인 특이 변이 보강 | KDCA·국립보건연구원 |
| **KOREF / KPGP (Korean Personal Genome Project)** | 한국인 reference assembly (Seo et al. 2016 *Nature*), 30+ WGS | 마크로젠·UNIST·이화여대 |
| **KRGDB (Korean Reference Genome Database)** | 한국인 1,722 WGS allele frequency | KDCA |
| **KCDC genome epidemiology** | 한국인 GWAS 결과 (수십 형질) | KDCA |
| **CMC (Catholic MC) Healthcare biobank** | 임상 데이터 + 유전체 | 가톨릭의대 |
| **K-MASTER, SCAN-B** | 정밀의료·암 유전체 | 보건복지부 |

**한국인 특이 변이 / 한국 GWAS 발견**:
- *ALDH2* rs671 (Glu504Lys): 동아시아 ~30% allele frequency — 알코올 flushing, 식도암 위험. 유럽계 거의 0
- *NAT2* slow acetylator: TB 약 INH 대사
- *HLA-B*15:02*: SJS/TEN 위험 (carbamazepine) — 동아시아에서 흔함, FDA pre-test 권고
- *UGT1A1*28: irinotecan 독성
- *DPYD*: fluoropyrimidine 독성

---

## 9. 집단유전학 (Population Genetics)

### 9.1 Hardy-Weinberg Equilibrium (HWE)

집단의 allele 빈도가 세대를 거쳐 유지되는 조건.

**가정** (5가지, 모두 충족 시 HWE):
1. 무한 집단 크기 (genetic drift 없음)
2. 무작위 짝짓기 (random mating)
3. 돌연변이 없음
4. 자연선택 없음
5. 이동 없음 (gene flow 없음)

**HWE equation**:
```
allele 빈도: p (A) + q (a) = 1
genotype 빈도: p²  +  2pq  +  q² = 1
                AA    Aa    aa
```

예: q = 0.01 → q² = 0.0001 (1/10,000) — autosomal recessive disease in HWE.
Carrier frequency 2pq ≈ 2 × 0.99 × 0.01 ≈ 0.02 = 1/50.

### 9.2 HWE 위반의 원인 = 진화의 힘 5가지

#### (a) Genetic Drift (유전적 부동)

작은 집단에서 **무작위 sampling 효과** 로 allele 빈도가 무작위 변동.
- 작은 집단일수록 빠른 drift
- 결국 한 allele이 fixation 또는 소실
- **Effective population size (Nₑ)**: drift 강도를 결정. 인간 Nₑ ≈ 10,000 (놀랄 만큼 작음)
- **Founder effect**: 소수 집단이 분리·확산 → 특정 allele 빈도 급변. 예: French-Canadians의 BRCA1 founder mutation
- **Bottleneck**: 큰 집단이 갑자기 작아짐 → 유전 다양성 손실

#### (b) Natural Selection

- **Positive (directional)**: 한 allele이 유리 → 빈도 증가 → fixation
- **Negative (purifying)**: 한 allele이 해로움 → 빈도 감소 → 소실
- **Balancing**: 두 allele 모두 유지 (heterozygous advantage, frequency-dependent)
- **Disruptive**: 양 극단이 중간보다 유리

#### (c) Mutation

새 allele이 매 세대 등장. 인간 평균 ~70-100개 새 점돌연변이 per zygote.

#### (d) Gene Flow (Migration)

집단 간 이동으로 allele 흐름. 분리된 집단을 다시 섞음.

#### (e) Non-random Mating

- **Assortative mating**: 유사한 표현형끼리 짝짓기 (인간 키, 교육수준 등)
- **Inbreeding (근친혼)**: 친척 짝짓기 → 동형접합 증가 → 열성 질환 위험 증가
- **Inbreeding coefficient F**: 두 allele이 IBD일 확률

### 9.3 Effective Population Size (Nₑ)

실제 집단 크기 N과 다름. **Nₑ < N** (보통).

영향 요인:
- 성비 (unequal sex ratio)
- 세대 간 변동
- Bottleneck 역사

인간 Nₑ ≈ 10,000 (지난 ~10만 년 평균) — 인간의 낮은 유전 다양성을 설명.

### 9.4 자연선택의 유형 상세

| 유형 | 메커니즘 | 예 |
|---|---|---|
| **Directional** | 한 극단 유리 | 항생제 내성, peppered moth |
| **Stabilizing** | 평균 유리 (양 극단 불리) | 인간 출생 시 체중 |
| **Disruptive** | 양 극단 유리 (중간 불리) | finch beak size in dry years |
| **Balancing (heterozygote advantage)** | Aa > AA, aa | HbS-말라리아, HLA |
| **Frequency-dependent (negative)** | 드문 allele 유리 | MHC, RPS26 |
| **Sexual selection** | 짝짓기 우위 | peacock tail |

**Heterozygous advantage 의 고전 사례**: **Sickle cell**
- HbS/HbS = sickle cell anemia (악)
- HbA/HbS = sickle cell trait (mild, but **말라리아 저항성**)
- HbA/HbA = 정상 (말라리아 취약)
- → 말라리아 유행 지역에서 HbS allele 유지

### 9.5 F-statistics — 집단 분화

Sewall Wright (1950s).

```
F_IT = F_IS + (1 - F_IS) × F_ST
```

- **F_IS**: subpopulation 안에서 inbreeding
- **F_ST**: subpopulation 사이 분화 (= "어느 정도 인종 차이가 있는가")
- **F_IT**: 전체에서 inbreeding

**F_ST 해석**:
- 0 = 완전히 같음
- 0.05 미만 = little differentiation
- 0.05~0.15 = moderate
- 0.15~0.25 = great
- >0.25 = very great

인간:
- 인종 간 F_ST ≈ 0.10~0.15 — 즉 인간 유전 변이의 ~85-90%가 같은 인구 집단 안에 있고, 인종 간 차이는 ~10-15% (Lewontin, 1972). 이게 "race is a social construct" 논의의 통계적 근거 중 하나.

### 9.6 Heterozygosity

- 관측 H_o: 실제 heterozygote 비율
- 기대 H_e: HWE 가정 시 2pq
- 비교 → inbreeding, selection 검출

---

## 10. 인간 변이의 종류

### 10.1 카탈로그

| 종류 | 크기 | 빈도 (인간 한 명) |
|---|---|---|
| **SNV (Single Nucleotide Variant)** = SNP if common | 1 bp | ~3,500,000 vs reference |
| **Short indel** | 1-50 bp | ~500,000 |
| **CNV (Copy Number Variant)** | 50 bp - Mb | ~수천 (개인) |
| **STR (Short Tandem Repeat) / microsatellite** | 1-6 bp 반복 | ~수만 |
| **Mobile element insertion** (Alu, LINE-1) | varies | ~수천 |
| **Large SV (Structural Variant)** | >50 bp ~ Mb | ~수백 |
| **Inversion, translocation** | Mb | 드뭄 |

### 10.2 SNP

- **SNV** = single nucleotide variant (drug 모든 단일염기 변화)
- **SNP** = single nucleotide polymorphism = SNV with population frequency ≥ 1% (관례)
- dbSNP, gnomAD에 카탈로그
- 대부분 non-coding, 대부분 phenotype 영향 없음

### 10.3 Microsatellite / STR

- 짧은 반복 (CA, CAG, GATA 등)
- 매우 polymorphic — 개인 식별, 친자 확인, forensic
- Expansion disease (Huntington, fragile X, myotonic dystrophy)

### 10.4 CNV / SV

- CNV는 종양 발달·발달질환에 큰 영향
- 22q11.2 deletion = DiGeorge syndrome (심장기형, 면역결손)
- 16p11.2 deletion = 자폐 위험
- 7q11.23 deletion = Williams syndrome
- HER2 amplification → 유방암 표적

### 10.5 Common vs Rare Variants

| 빈도 | 종류 |
|---|---|
| Common (MAF > 5%) | 대부분 SNP. 양적 형질에 작은 효과 다수 → GWAS의 표적 |
| Low-frequency (1-5%) | 적당 |
| Rare (< 1%) | 멘델리안 질환 변이 다수. 효과 크지만 빈도 낮음 |
| De novo (0%) | 새로 발생, 자폐·지적장애 등에 기여 |

**Common Disease, Common Variant (CDCV) 가설** vs **Common Disease, Rare Variant (CDRV) 가설**:
- 2000년대 초 GWAS 시대의 큰 논쟁
- 현재 답: **둘 다 맞다** — 양적 형질은 수많은 common variant + 일부 rare variant 조합

---

## 11. GWAS (Genome-Wide Association Study)

이 페이지에서는 개념만. 상세는 [기능유전체학](functional-genomics).

### 11.1 원리

```
환자군 (case, N=K) vs 정상군 (control, N=K)
       │
   ~수백만 SNP genotype (chip 또는 sequencing)
       │
   각 SNP 별로: case/control 빈도 차이 통계 검정 (χ², logistic regression)
       │
   p-value × ~10⁶ test → Bonferroni: significance threshold ~5×10⁻⁸
       │
   Manhattan plot: −log10(p) vs genomic position
       │
   significant loci → fine-mapping → 추정 인과 변이/유전자
```

### 11.2 한계 — 모두가 잘 모르는

- **causal vs tag SNP**: GWAS hit는 보통 LD block 안의 marker — 실제 인과 변이가 아닐 수 있음
- **fine-mapping** 필요 (CAVIAR, SuSiE, ...)
- 대부분 **non-coding** (>90%)
- → 어느 유전자에 영향? → eQTL·ATAC-seq·chromatin loop 통합 필요 (post-GWAS)
- **Missing heritability**: 알려진 변이로 설명 안 되는 유전율 (h²)
- **Diversity**: 유럽계 dominant → transferability 문제

### 11.3 결과 활용

- **PRS**: 폴리진 위험점수
- **Drug target validation**: GWAS hit이 약물 표적인 경우 임상 성공률 ~2배 (Nelson 2015)
- **Mendelian randomization**: 변이를 "natural experiment" 로 사용해 인과 추론

#### GWAS → causal gene → 신약: 성공 사례

| GWAS hit | causal gene | 표현형 | 신약 |
|---|---|---|---|
| 1p13 | **SORT1** | LDL cholesterol | PCSK9 신약 검증의 모델 |
| 1p32 | **PCSK9** | LDL cholesterol, CVD | **Evolocumab, alirocumab** (mAb), **inclisiran** (siRNA) — GWAS + family LOF 양쪽으로 도달 |
| 9p21 | **CDKN2A/B** | CVD, T2D, glioma | CDK4/6 inhibitor (별도 경로) |
| 16q12 | **FTO** → IRX3/5 | obesity, BMI | enhancer가 IRX3/5 조절 (Smemo 2014) — 가장 잘 추적된 GWAS hit의 거리 효과 |
| 8q24 | **MYC enhancer** | colorectal, prostate, breast cancer | enhancer-target 다중 connection |
| 17q12 | **GSDMB** | asthma | gasdermin pyroptosis |
| 6p21 | **HLA** | autoimmune, infectious | 항암 면역치료 반응 예측 |
| 19q13 | **APOE** | Alzheimer's, lipid | ε4 표적 치료 시도 |
| 1q41 | **DENND1B** | asthma | airway smooth muscle |
| 3p21 | **ABO + 부근** | COVID-19 중증화 | COVID host genetics initiative |

#### Fine-mapping의 어려움 — credible set

GWAS hit 위치의 LD block 안에는 수십~수백 SNP가 거의 같은 association statistics를 보임. 어느 게 진짜 causal?

도구:
- **CAVIAR**, **SuSiE**, **FINEMAP**: Bayesian fine-mapping, "credible set" (95% posterior가 causal 포함)
- **MPRA (Massively Parallel Reporter Assay)**: 수천 변이를 reporter에 일렬 → 활성 측정
- **STARR-seq, lentiMPRA**: 더 큰 규모
- **CRISPR base editing screen**: 후보 변이 직접 도입 → 표현형 측정
- **eQTL colocalization** (coloc, eCAVIAR): GWAS hit과 eQTL이 같은 causal variant 공유?
- **PoPS, MAGMA**: gene-level prioritization

→ "PCSK9 → LDL → CVD" 같은 깔끔한 사례보다 *non-coding GWAS hit → distant target gene → cell type-specific* 같이 복잡한 경로가 다수.

---

## 12. 모델생물 유전학 — Forward vs Reverse

### 12.1 Forward Genetics

**표현형부터 → 유전자**:
1. 무작위 돌연변이 유도 (EMS 화학 mutagen, X-ray, transposon)
2. 흥미로운 표현형 (mutant) 선별 (screening)
3. positional cloning / sequencing 으로 원인 유전자 동정

고전: Drosophila eye color (Morgan), C. elegans cell death (Brenner et al.)

### 12.2 Reverse Genetics

**유전자부터 → 표현형**:
1. 특정 유전자를 KO/KD
2. 표현형 관찰

도구:
- Homologous recombination (mouse ES cell → KO mouse, Capecchi·Smithies·Evans, 2007 노벨상)
- RNAi (siRNA, shRNA)
- **CRISPR-Cas9** — 현재 표준
- Conditional KO (Cre-lox): 시간·조직 특이 KO

### 12.3 Screening 디자인

| 유형 | 방법 | 결과 |
|---|---|---|
| **Saturation mutagenesis** | EMS로 게놈 포화 돌연변이 | 모든 essential gene 발굴 |
| **Suppressor screen** | A 표현형 보이는 mutant에서, 그걸 reverse하는 추가 mutation 찾기 | A의 downstream/upstream 발견 |
| **Enhancer screen** | A 표현형을 악화시키는 추가 mutation | 같은 경로의 다른 유전자 |
| **CRISPR screen** | gRNA library × 세포군 → 표현형 selection → sequencing | high-throughput, 게놈 전체 |
| **Synthetic lethal screen** | 두 유전자 함께 KO 시에만 lethal | 합성치사 (PARP-BRCA) |

---

## 13. Mutation의 분자적 분류

### 13.1 Coding region

| 종류 | 효과 |
|---|---|
| **Silent (synonymous)** | 코돈 변화 but 같은 아미노산 | 대부분 영향 없음 (단, splicing 영향 가능) |
| **Missense (non-synonymous)** | 아미노산 변화 | 효과 다양 (benign~loss-of-function~gain-of-function) |
| **Nonsense** | premature stop codon | 보통 LOF (NMD) |
| **Frameshift** (indel non-3) | reading frame 변화 | 보통 LOF |
| **In-frame indel** (indel ×3) | 한 또는 몇 아미노산 제거/추가 | 효과 다양 |
| **Splice site** | splicing 변화 | exon skipping, intron retention |

### 13.2 Non-coding

- **Promoter mutation**: 발현 변화
- **Enhancer mutation**: 발현 변화 (먼 거리)
- **5'/3' UTR**: 안정성·번역 효율 변화
- **Intron**: splicing 변화 (cryptic splice site)
- **microRNA target**: miRNA binding 변화
- **Regulatory ncRNA**: lncRNA 등

### 13.3 Loss-of-Function (LOF) vs Gain-of-Function (GOF)

| 유형 | 메커니즘 | 예 |
|---|---|---|
| **LOF (Loss-of-Function)** | 기능 상실 | nonsense, frameshift, deletion, missense (folding 실패) |
| **GOF (Gain-of-Function)** | 새 기능 / 활성 증가 | constitutively active kinase (BRAF V600E), oncogene 활성 |
| **Dominant negative** | 기능은 잃었지만 다른 정상 단백질의 기능도 방해 | p53 some missense |
| **Haploinsufficiency** | 한 copy만 있으면 부족 | NF1, BRCA1 (heterozygous LOF가 disease) |
| **Hypomorphic** | 부분적 기능 상실 | partially active mutant |
| **Hypermorphic** | 기능 증가 | GOF |
| **Neomorphic** | 새 기능 | dominant negative, GOF 특수 |

ACMG variant classification (clinical, Richards et al. 2015):
- **Pathogenic** (P)
- **Likely Pathogenic** (LP, 90% 확률)
- **Variant of Uncertain Significance** (VUS)
- **Likely Benign** (LB)
- **Benign** (B)

#### ACMG criteria — 증거 카테고리

**Pathogenic 증거**:
- **PVS1** (very strong): null variant (nonsense, frameshift, canonical splice ±1,2, initiation codon, single exon del) in 알려진 LOF mechanism 유전자
- **PS1**: 이미 pathogenic으로 알려진 같은 amino acid change
- **PS2**: 부모 확인된 de novo
- **PS3**: 잘 확립된 functional study에서 deleterious
- **PS4**: case >> control prevalence
- **PM1**: 알려진 hotspot 또는 functional domain
- **PM2**: gnomAD 등 population DB에 부재 (rare disease)
- **PM3**: in trans with pathogenic variant (recessive)
- **PM4**: protein length 변화 (repeat 영역 아닌)
- **PM5**: 같은 위치 다른 amino acid가 pathogenic
- **PM6**: de novo (부모 미확인)
- **PP1**: 가계 내 co-segregation
- **PP2**: missense in LOF-tolerant 영역 (constraint)
- **PP3**: 다수 computational tool에서 deleterious (REVEL > 0.7, CADD > 20 등)
- **PP4**: phenotype 매우 특이

**Benign 증거**:
- **BA1** (stand-alone): MAF > 5% in population DB
- **BS1-4**, **BP1-7**: 여러 약한 benign 증거

조합 규칙:
- 1 Very Strong + ≥1 Strong/Moderate → Pathogenic
- 1 Strong + ≥3 Moderate → Pathogenic
- 1 Strong + 1 Moderate + 2 Supporting → Likely Pathogenic
- 등 (Bayesian framework로 정량화: Tavtigian 2018)

**한국인 임상해석 자료**:
- KOVA (Korean Variome): KDCA 한국인 변이 빈도
- Korean RefSeq (KOREF, ETRI)
- ClinVar에 한국 임상 검사실 (Macrogen, 3billion, SNU, Asan) submission 증가
- **3billion**: 한국 rare disease WES/WGS 진단 서비스

---

## 14. 침투도(Penetrance)와 표현도(Expressivity)

### 14.1 침투도

> "이 genotype 가진 사람 중 phenotype 나타내는 비율"

- **Complete penetrance** (100%): Huntington's (HD allele 가지면 거의 100% 발병)
- **Incomplete penetrance**: BRCA1 carrier의 유방암 위험 ~60-80% (즉 ~20-40%는 발병 안 함)
- 침투도는 나이·성별·환경 따라 달라짐
- **Age-dependent penetrance**: 나이 들수록 누적 위험

### 14.2 표현도

> "표현형의 강도/severity"

- 같은 변이라도 사람마다 가벼움/심함 다름
- 원인: modifier gene, environment, stochastic, age

### 14.3 변이성의 원인

1. **Modifier gene**: 다른 유전자의 변이가 영향
2. **Environment**: 식이, 운동, 노출
3. **Epigenetic**
4. **Stochastic**: 발생 중 무작위 noise
5. **Allelic heterogeneity**: 같은 유전자라도 변이 종류 다름

---

## 15. 주요 연구 방법

### 15.1 가족 연구

- **Pedigree analysis**: 유전 양식 추론
- **Linkage analysis**: marker와 질환 co-segregation (LOD score)
- **Twin study**: heritability 추정
- **Adoption study**: nature vs nurture 분리

### 15.2 분자 진단

- **PCR + Sanger**: 단일 유전자 표적 검사
- **NGS panel**: 수십~수백 유전자 (BRCA panel, hereditary cancer panel, ...)
- **WES (Whole Exome Sequencing)**: 단일 질환·rare disease 진단
- **WGS (Whole Genome Sequencing)**: 가장 포괄적
- **MLPA**: 큰 deletion/duplication 검출
- **Karyotyping**: 큰 chromosomal aberration
- **Chromosomal microarray (CMA)**: CNV 검출 (저해상도 WGS 대체)
- **Long-read seq** (PacBio, ONT): repeat expansion, large SV

### 15.3 통계 유전학

- **HWE test**: chi-square
- **LD measures**: D', r²
- **Association test**: chi-square, Fisher exact, logistic regression
- **Linkage**: parametric (LOD), non-parametric (sib-pair)
- **TDT (Transmission Disequilibrium Test)**: family-based association
- **GCTA**: SNP-based heritability
- **LDSC (LD score regression)**: heritability + genetic correlation between traits
- **MR (Mendelian Randomization)**: 인과 추론

### 15.4 변이 효과 예측 (Variant Interpretation)

| 도구 | 입력 | 출력 |
|---|---|---|
| **CADD** | 변이 | combined deleteriousness score |
| **REVEL** | missense 변이 | pathogenicity score |
| **SIFT, PolyPhen-2** | missense | tolerance score |
| **AlphaMissense** (DeepMind 2023) | missense | pathogenicity probability |
| **SpliceAI** | DNA | splice 효과 |
| **gnomAD constraint metrics** (LOEUF, missense Z) | 유전자 | LoF/missense constraint |

→ 더 상세 [for-ai/data/genomics](../for-ai/data/genomics)

---

## 16. 현재 미해결 문제 (Open Questions)

### 16.1 Missing Heritability

- 키 h² ≈ 0.8 인데, GWAS hit이 설명하는 분산 ~25-50%
- 어디 갔나? → rare variant? GxE? GxG (epistasis)? structural variant?
- 부분적으로 sample size 늘리며 회복 중 (UK Biobank 등) — 그러나 완전히 메워지진 않음

### 16.2 PRS의 임상 활용성과 형평성

- 유럽계 외 인종에서 정확도 ↓
- 보험·차별 우려 (GINA 같은 법 vs 실제 사용)
- "polygenic embryo selection" 윤리 논쟁

### 16.3 De Novo Mutation의 발생률·분포

- 부계 나이 따라 증가 (대부분 정자 유래)
- 자폐·정신분열 위험 유의
- 정확한 mutation rate 추정 어려움

### 16.4 Variant of Uncertain Significance (VUS)

- 임상 NGS에서 매번 발견되는 거대한 회색지대
- 가족 segregation, functional assay, deep learning prediction 모두 부분적
- **MAVE (Multiplexed Assays of Variant Effect)** 가 한 방향

### 16.5 GxE Interaction

- 같은 유전형이 환경 따라 다른 결과
- 측정·분석 어려움 (interaction term은 power 낮음)
- 정밀의학의 핵심 과제

### 16.6 Polygenicity의 한계 — Omnigenic Model

- Boyle, Li, Pritchard (2017) "An Expanded View of Complex Traits: From Polygenic to Omnigenic"
- 거의 모든 발현 유전자가 어떤 quantitative trait에 미세 효과 — "core gene" vs "peripheral gene"
- 모델링·해석 방향 재정의

### 16.7 Non-Coding의 해석

- GWAS hit ~90%가 non-coding
- 어느 enhancer? 어느 target gene? 어느 cell type? 어느 조건?
- 통합 omics + single-cell + perturbation 필요

---

## 17. 미래 방향

### 17.1 Biobank Scale Genetics

- UK Biobank (500k), All of Us (1M+), FinnGen, Million Veteran Program
- WES → WGS 전환
- Multi-modal: genetic + EHR + imaging + lifestyle
- AI 모델의 사전학습 데이터로 활용

### 17.2 AI in Variant Interpretation

- **AlphaMissense** (2023): 단백질 LM (ESM2 기반) → missense 효과 예측, ClinVar 수준 정확도
- Splicing, regulatory effect 예측
- Foundation model 시대

### 17.3 Functional Genomics + Genetics 통합

- **MPRA (Massively Parallel Reporter Assay)**: 수천 enhancer를 동시 test
- **CRISPR screen** with single-cell readout → causal variant→target gene→pathway 연결
- Saturation mutagenesis at endogenous locus

### 17.4 Polygenic Embryo Selection

- IVF 배아를 PRS로 선별 → 윤리·과학 양쪽에서 격렬한 논쟁
- 일부 회사 (Genomic Prediction 등) 서비스 중
- 효과 미미 vs 우생학 논란

### 17.5 Gene Therapy의 본격화

- Casgevy (CRISPR), Hemgenix (hemophilia B), Luxturna (vision), Zolgensma (SMA)
- AAV·LNP·CRISPR 전달
- 비용 (수억~수십억원) 문제

#### 승인된 유전자 치료제 — 분자 수준 작동

| 약물 (연도) | 표적 | 메커니즘 | 가격 (USD) |
|---|---|---|---|
| **Glybera** (2012, 이후 철수) | LPL deficiency | AAV1-LPL S447X | $1M |
| **Strimvelis** (2016) | ADA-SCID | ex vivo retroviral ADA | $665k |
| **Luxturna** (2017) | RPE65 retinal dystrophy | AAV2-RPE65, 망막하 주입 | $850k |
| **Zolgensma** (2019) | SMA (SMN1) | AAV9-SMN1, 정맥 (혈뇌장벽 통과) — 2세 미만 영아 | $2.1M |
| **Casgevy / Lyfgenia** (2023) | sickle cell, β-thal | ex vivo CRISPR (BCL11A erythroid enhancer) — HbF 재활성 / Lyfgenia: lentivirus-βA-T87Q | $2.2M / $3.1M |
| **Hemgenix** (2022) | hemophilia B | AAV5-F9 Padua (high-activity variant) | $3.5M |
| **Roctavian** (2022) | hemophilia A | AAV5-F8 | $2.9M |
| **Elevidys** (2023) | DMD | AAV-micro-dystrophin | $3.2M |
| **Casgevy의 분자 detail**: Cas9 + gRNA → BCL11A erythroid-specific enhancer GATA1 motif 절단 → NHEJ indel → BCL11A erythroid 발현 감소 → fetal hemoglobin (HbF) 침묵 해제 → 성인 적혈구에 HbF 재활성 → HbS polymerization 차단 |

**전달 시스템**:
- **AAV (Adeno-Associated Virus)**: 4.7 kb cargo 한계. 9+ serotype, 조직 친화성 (AAV9 → CNS·근육·심장, AAV2 → eye, AAV5 → 간). 면역원성·재투여 어려움 (anti-AAV neutralizing antibody)
- **Lentivirus**: 대용량, integration 가능 (긴 효과). insertional mutagenesis 위험 (X-SCID gene therapy 1999 백혈병 사례)
- **LNP (Lipid Nanoparticle)**: mRNA·siRNA 전달. COVID 백신, patisiran, **Onpattro/inclisiran**, in vivo CRISPR (NTLA-2001 TTR amyloidosis)
- **Electroporation, hydrodynamic injection**: 실험·일부 임상

#### 한국의 유전자 치료 현황

- **올리패스, 툴젠, 진코어, 큐로셀, 강스템바이오텍** 등 국내 회사 다수
- 식약처 첨단재생의료법 (2020 시행) — 줄기세포·유전자 치료 허가 가속화
- **인보사** (코오롱티슈진, 2017 골관절염, 2019 허가 취소) — 세포 표지 misidentification 사건
- **킴리아 (CAR-T)** 2021 국내 도입, 의료보험 일부 적용

### 17.6 Pharmacogenomics

- CYP2D6, CYP2C19, HLA 등 변이 따라 약물 반응 다름
- PGx panel 임상 도입 증가
- AI 기반 약물 반응 예측

#### 한국 임상에서 자주 확인하는 PGx 변이

| 유전자 | 변이 | 약물 | 임상 의미 |
|---|---|---|---|
| **CYP2C19** | *2 (rs4244285), *3 (rs4986893) | 클로피도그렐 | poor metabolizer (~14% 한국인) → prodrug 활성화 실패 → stent thrombosis. 한국 PCI 환자 PGx 검사 권고 |
| **CYP2C19** | *17 (rs12248560) | omeprazole, escitalopram | rapid metabolizer → 효과 감소 |
| **CYP2D6** | *4, *5, *10 | tamoxifen → endoxifen | poor metabolizer → 유방암 재발 ↑. 한국인 *10 빈도 ~50% (intermediate metabolizer) |
| **CYP3A5** | *3 (rs776746) | tacrolimus (이식 면역억제) | nonexpressor (한국 60%) → 용량 낮춰야 |
| **HLA-B*15:02** | | carbamazepine | SJS/TEN 위험 1000배 ↑. 동아시아 빈도 ~5-10% — 한국 식약처 약 처방 전 검사 권고 |
| **HLA-B*58:01** | | allopurinol | SJS/TEN. 한국 빈도 ~7% |
| **HLA-B*57:01** | | abacavir (HIV) | hypersensitivity. 한국 빈도 ~0.3%, 유럽 ~6% |
| **UGT1A1*28** | | irinotecan | neutropenia·설사 위험. 한국 빈도 ~10% |
| **TPMT** *2, *3A, *3C | | thiopurine (azathioprine, mercaptopurine) | bone marrow suppression. 동아시아는 TPMT보다 NUDT15 변이가 더 중요 |
| **NUDT15** | rs116855232 | thiopurine | 동아시아 빈도 ~10% — 한국 IBD 환자 사전 검사 표준 |
| **DPYD** | *2A 등 | 5-FU, capecitabine | severe toxicity. 한국 빈도 낮음 |
| **G6PD** | A-, Med 등 | 항말라리아 (primaquine), sulfa | hemolytic anemia |
| **CYP2B6** | *6 (rs3745274) | efavirenz | 한국 빈도 ~50% — CNS 부작용 ↑

---

## 18. 참고

### 18.1 관련 페이지

**같은 트랙**:
- [분자생물학](molecular-biology) — 변이의 분자 메커니즘
- [세포생물학](cell-biology) — 변이가 세포 수준에서 표현
- [진화생물학](evolutionary-biology) — 변이의 시간축
- [유전체학](genomics) — 게놈 전체 변이
- [기능유전체학](functional-genomics) — GWAS·eQTL 깊이
- [암유전체학](cancer-genomics) — somatic mutation 응용

**다른 트랙**:
- [for-ai/data/genomics](../for-ai/data/genomics) — VCF·변이 도구
- [for-ai/tasks/clinical](../for-ai/tasks/clinical) — 임상 해석

### 18.2 권장 교과서

| 책 | 수준 | 특징 |
|---|---|---|
| **Strachan & Read, *Human Molecular Genetics* (5th ed., 2018)** | 학부~대학원 | 인간 유전학 표준. 임상·분자·집단 통합 |
| **Griffiths et al., *Introduction to Genetic Analysis* (12th ed.)** | 학부 | 일반 유전학 표준 |
| **Hartl & Clark, *Principles of Population Genetics* (4th ed., 2007)** | 학부~대학원 | 집단유전학 고전 |
| **Lynch & Walsh, *Genetics and Analysis of Quantitative Traits* (1998) + 후속 vol** | 대학원 | 계량유전학의 바이블 |
| **Speed Vogel & Motulsky, *Vogel and Motulsky's Human Genetics* (4th ed.)** | 임상·연구 | 인간유전학 reference |
| **Nussbaum, McInnes, Willard, *Thompson & Thompson Genetics in Medicine* (8th ed.)** | 의대생·임상 | 임상유전학 |

### 18.3 핵심 자원

- **OMIM** (Online Mendelian Inheritance in Man) — 멘델리안 질환·유전자 카탈로그
- **ClinVar** — 변이의 임상 해석 (NCBI)
- **gnomAD** — 인구별 변이 빈도
- **dbSNP** — SNP 카탈로그
- **GWAS Catalog** (EBI) — 모든 GWAS 결과
- **UK Biobank** — 500k 코호트
- **HGNC** — 유전자 명명 표준
- **Ensembl, UCSC Genome Browser** — 변이·유전자 시각화

### 18.4 핵심 논문

- Mendel (1866) *Versuche über Pflanzen-Hybriden* — 원전
- Morgan (1910) *Science* — Drosophila eye color, sex-linkage
- Hardy (1908) *Science*, Weinberg (1908) — HWE
- Lewontin (1972) "The apportionment of human diversity" — F_ST와 인종
- Kimura (1968) "Evolutionary rate at the molecular level" — neutral theory
- IHGSC (2001) human genome
- Manolio et al. (2009) "Finding the missing heritability of complex diseases"
- Boyle, Li, Pritchard (2017) "An Expanded View of Complex Traits: From Polygenic to Omnigenic"
- Jumper et al. (2021) — AlphaFold
- Cheng et al. (2023) "Accurate proteome-wide missense variant effect prediction with AlphaMissense"

---

*최종 갱신일: 2026-06-01*
