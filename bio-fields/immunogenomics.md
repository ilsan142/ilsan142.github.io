---
title: 면역유전체학 (Immunogenomics)
parent: 생물학 분야별 (Bio Fields)
nav_order: 14
---

# 면역유전체학 (Immunogenomics)
{: .no_toc }

다양성(diversity)이라는 생물학적 문제를 — 유전자 재조합(somatic recombination)으로 풀어낸 — 면역계의 분자 설계를 게놈 관점에서 읽는 분과.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. 분야 개요

**면역유전체학(Immunogenomics)** 은 면역계(immune system)의 유전적 기반·다양성·기능을 게놈·전사체·repertoire 데이터로 연구하는 분과. 특히 — **항원수용체 다양성(antigen receptor diversity)** 과 **HLA/MHC**, 그리고 면역세포의 발달·분화·상호작용을 정량적으로 다룬다.

### 1.1 왜 면역이 특별한가 — 유전체학의 "예외"

면역계는 다른 분자생물학 시스템과 본질적으로 다른 한 가지 특징이 있다. 다른 모든 세포는 — 모든 분화 단계에서 — **같은 게놈** 을 공유한다. T cell, B cell만이 그 규칙을 깬다.

> **체세포 재조합(somatic recombination)**: T cell·B cell이 성숙하는 과정에서 자기 게놈의 V(D)J 유전자 segment를 무작위로 잘라 붙여 — 한 세포가 하나의 고유한 항원수용체 유전자를 만들어낸다. 그 결과 한 개인의 몸 안에 ~10¹⁰개 서로 다른 T/B cell이 존재한다.

#### 면역계의 정량적 규모

| 항목 | 수치 |
|---|---|
| 성인 면역세포 총수 | ~10¹² cells (전체 세포의 ~1-2%) |
| Naive T cell pool (혈액 + 림프조직) | ~10¹¹ |
| Memory T cell pool | ~10¹¹ |
| Unique TCR clones / 사람 | 10⁷-10⁸ (peripheral blood + spleen) |
| 이론적 TCR diversity | ~10¹⁵ (V·D·J 조합 + N region + α·β pairing) |
| Naive B cell | ~10¹⁰ |
| Memory B + plasma cell | ~10¹⁰ |
| BCR diversity (SHM 포함) | ~10¹¹ |
| Long-lived plasma cell (bone marrow) | ~10⁹, 수십 년 생존 |
| 흉선 daily T cell output (성인) | ~10⁸/day (출생 시) → ~10⁶/day (60세) |
| Antibody 분비량 (memory recall) | plasma cell당 ~2000 분자/초, IgG 혈중 ~10 mg/mL |
| 일일 NK cell turnover | ~10⁹ |

면역계는 — 동적 평형 + 거대한 다양성 + 빠른 expansion (CD8+ T cell이 antigen 노출 후 1주에 ~10,000배 증식)이 공존하는 유일한 시스템.

이 사실 때문에 면역유전체학은:
- **Single-cell이 본질적이다** — 모든 면역세포가 게놈 수준에서 다른 세포.
- **Repertoire라는 개념** — 한 개인 안의 receptor 분포 자체가 측정 대상.
- **다양성이 측정의 가장 큰 문제** — 한 sample에 unique sequence가 10⁵-10⁸개.
- **임상 응용이 빠르다** — 백신, 면역치료, 이식 모두 직접 연결.

### 1.2 분야의 두 축

| 축 | 주제 | 대표 기술 |
|---|---|---|
| **Adaptive immunity 다양성** | TCR/BCR repertoire | TCR-seq, BCR-seq, single-cell V(D)J |
| **HLA/MHC** | 항원 제시 | HLA typing, neoantigen prediction |

여기에 **innate immunity**, **immune cell phenotype**, **autoimmunity GWAS**, **infection response**, **immunotherapy genomics** 가 응용으로 따라온다.

### 1.3 임상 직접 응용

- 장기 이식 — HLA matching
- 면역치료(immunotherapy) — checkpoint inhibitor, CAR-T, TIL therapy
- 백신 — mRNA, neoantigen
- 자가면역 진단·예측
- 감염병 — 항체 발견, T cell response

---

## 2. 역사와 이정표

### 2.1 면역계의 발견 (고전기)

| 연도 | 사건 |
|---|---|
| 1796 | Edward Jenner — vaccination (cowpox → smallpox protection). 면역이라는 개념의 시작. |
| 1890 | Behring & Kitasato — antitoxin (이후 antibody) 발견 |
| 1900s | Karl Landsteiner — 혈액형(ABO), 면역 specificity |
| 1948 | Astrid Fagraeus — 항체 생산은 plasma cell이 한다는 증명 |
| 1957 | Burnet — **Clonal Selection Theory** — 한 세포 하나의 receptor 가설 |
| 1960s | Edelman & Porter — 항체 구조 (H chain, L chain) — 1972 노벨상 |
| 1974 | Zinkernagel & Doherty — **MHC restriction** — 1996 노벨상 |
| 1975 | Köhler & Milstein — **monoclonal antibody** — 1984 노벨상 |
| **1976** | **Tonegawa — V(D)J recombination** 증명 — 1987 노벨상 |
| 1986 | Mosmann & Coffman — Th1/Th2 paradigm |
| 1995 | Jeffrey Bluestone, James Allison — **CTLA-4** as inhibitor (later target) |

### 2.2 분자·게놈 시대 (1990-2010)

| 연도 | 사건 |
|---|---|
| 1991 | Bjorkman et al. — HLA class I 구조 (X-ray) |
| 1993 | RAG1/RAG2 발견 — V(D)J recombinase |
| 1999 | AID(Activation-Induced cytidine Deaminase) 발견 — SHM/CSR의 효소 |
| 2003 | 첫 BCR repertoire 분석 (Sanger seq, 작은 규모) |
| 2009 | **High-throughput TCR-seq** (Robins, Carlson — Adaptive Biotechnologies 창업) |
| 2010 | IgBLAST(NCBI) — Ig sequence annotation 표준화 |

### 2.3 면역체학(immune-omics) 시대 (2010-현재)

| 연도 | 사건 |
|---|---|
| **2011** | **이piliMumab (anti-CTLA-4)** — 첫 면역치료 FDA 승인 — Allison |
| 2014 | **Pembrolizumab (anti-PD-1)** 승인 — Honjo |
| **2018** | **Allison & Honjo 노벨 생리의학상** — 면역치료 |
| 2017 | **CAR-T (tisagenlecleucel, Kymriah)** 첫 FDA 승인 |
| 2017 | 10x Chromium 5' + V(D)J — single-cell TCR/BCR + transcriptome |
| 2019 | TRUST4, MiXCR 표준화 — RNA-seq에서 V(D)J 추출 |
| 2020 | COVID-19 — 면역체학의 massive deployment, 수개월 만에 백 편 |
| **2020** | **mRNA 백신 (BNT162b2, mRNA-1273)** — 사상 최고속 |
| 2021 | OAS (Observed Antibody Space) — 항체 sequence 통합 |
| 2022 | RFdiffusion, ABlooper — AI 항체 디자인 |
| 2023 | Neoantigen mRNA 백신 임상 결과 발표 (melanoma) |
| 2024 | TCR-pMHC binding prediction AI 모델 발전 (ESM-IF, TCRdock, PanPep) |

### 2.4 면역치료 노벨상 — 분야의 자기인식

2018년 노벨 생리의학상이 **James Allison** (anti-CTLA-4) 과 **Tasuku Honjo** (anti-PD-1) 에게 수여된 것은 면역유전체학·면역치료가 "예측·기초 학문"에서 "주요 암 치료의 한 축"으로 인정받은 결정적 순간이었다. 이후 면역체학 분야 연구비는 폭증.

---

## 3. 핵심 개념

### 3.1 면역계의 두 층 — Innate vs Adaptive

| 항목 | Innate immunity | Adaptive immunity |
|---|---|---|
| 반응 속도 | 분-시간 | 수일-주 |
| Specificity | Pattern-based (PAMP, DAMP) | Antigen-specific |
| Memory | 거의 없음 (논쟁 — "trained immunity") | 있음 |
| Receptor | germline-encoded (TLR, NLR, RLR, CLR) | somatically generated (TCR, BCR) |
| 세포 | macrophage, neutrophil, NK, DC, mast | T cell, B cell |
| 다양성 | 제한적, hard-coded | 거의 무한, somatic |

면역유전체학의 주 무대는 **adaptive immunity** — 그 다양성이 게놈 수준의 사건이기 때문.

### 3.2 Adaptive immunity의 두 arm

| 항목 | Cellular (T cell) | Humoral (B cell) |
|---|---|---|
| Receptor | TCR (T cell receptor) | BCR/Ig (immunoglobulin) |
| Recognition | peptide + MHC | native antigen (3D shape) |
| Effector | killing (CD8), help (CD4) | antibody secretion |
| Affinity maturation | 없음 (germline) | SHM → 친화도 ↑ |
| Class switching | 없음 | IgM → IgG/IgA/IgE |

### 3.3 V(D)J recombination — 다양성의 기원

면역수용체 유전자는 **분리된 segment의 무작위 결합** 으로 만들어진다.

#### 3.3.1 Locus 구조

**TCR β / Ig heavy chain**: V (variable), D (diversity), J (joining), C (constant)
**TCR α / Ig light chain**: V, J, C (D 없음)

> Human IGH locus (chr14)
> - V_H: ~40 functional segment
> - D_H: ~25
> - J_H: ~6
> - C: IgM, IgD, IgG1-4, IgA1-2, IgE

#### 3.3.2 재조합 메커니즘 — 분자 단계별

**Step 1. RSS 인식·절단**:
- **RAG1·RAG2 heterodimer** (RAG1: catalytic, ~1,040 aa; RAG2: regulatory, cell cycle 제한)가 **RSS (recombination signal sequence)** 인식.
- RSS 구조: `heptamer (7 bp, CACAGTG) - spacer (12 or 23 bp) - nonamer (9 bp, ACAAAAACC)`.
- **12/23 rule**: 12-RSS와 23-RSS 사이에서만 재조합 일어남 → 무작위 V-V, J-J 결합 방지.
- RAG1/2가 두 RSS 사이를 절단 → blunt signal end + **hairpin coding end** 생성.

**Step 2. Hairpin opening + processing**:
- **Ku70/Ku80 heterodimer** — DNA double-strand break 끝 인식·보호.
- **DNA-PKcs** (catalytic subunit) → autophosphorylation → recruitment.
- **Artemis** (encoded by *DCLR1C*) — DNA-PKcs에 의해 인산화되어 endonuclease 활성 획득 → hairpin opening (asymmetric → **P nucleotide** 생성).

**Step 3. Junctional diversification**:
- Exonuclease (TREX1, others)가 끝 일부 제거 → **deletional diversity**.
- **TdT (Terminal deoxynucleotidyl Transferase)** — template-free polymerase, 무작위 5-20 nt 추가 → **N region** (B cell의 IgH·T cell TCRβ에 풍부, TCRα·IgL에는 적음).
- TdT는 fetal 시기에는 발현 안 됨 → 신생아의 TCR/BCR이 덜 다양 → N-less repertoire.

**Step 4. NHEJ ligation**:
- **DNA-PKcs / XRCC4 / DNA Ligase IV / XLF (Cernunnos)** complex가 end joining.
- **ATM** kinase가 DNA damage response signaling.

> **결손 → 면역결핍**: 효소 한 단계라도 결손되면 **SCID (Severe Combined Immunodeficiency)** — "bubble boy" 표현형. *RAG1/RAG2* null → T-B-NK+ SCID 또는 Omenn syndrome (oligoclonal autoreactive T cell). *DCLR1C* (Artemis) → radiosensitive SCID. *DCLRE1C*, *LIG4*, *XLF* 결손은 microcephaly + 면역결핍. *PRKDC* (DNA-PKcs) → 매우 드문 SCID.

#### 3.3.3 다양성의 source

| Source | 기여도 |
|---|---|
| **Combinatorial diversity** (V × D × J 조합) | ~10⁶ |
| **Junctional diversity** (N/P region, exonuclease) | × 10⁵ |
| **Chain pairing** (TCRα + TCRβ, IgH + IgL) | × 10² |
| **Somatic hypermutation** (B cell only, 분화 후) | 추가 곱셈 |

이론적 TCR diversity: **~10¹⁵** ; BCR (after SHM): **~10¹¹**.
실제 한 사람의 spleen/blood: ~10⁷-10⁸ unique TCR clones.

### 3.4 CDR (Complementarity-Determining Region)

항원 결합 부위. 항원수용체의 3개 CDR loop (CDR1, CDR2, CDR3) 중:
- **CDR1, CDR2** — V segment에 encode (덜 가변)
- **CDR3** — V-D-J junction에서 형성 (가장 가변)

CDR3 sequence가 **antigen specificity의 가장 정보적인 부위**. Repertoire 분석은 사실상 CDR3 분석.

### 3.5 Somatic Hypermutation (SHM) — B cell only

B cell이 활성화되어 림프절·spleen의 germinal center(GC)에 들어가면, **AID (Activation-Induced cytidine Deaminase, *AICDA*)** 가 IGH/IGL의 V region에 무작위 점돌연변이 도입(~10⁻³/bp/division — 게놈 평균의 10⁶배).

**GC 구조**:
- **Dark zone (DZ)**: centroblast 빠른 증식 + AID-매개 SHM. Marker: *CXCR4*+ *CXCR5*low *CD83*low.
- **Light zone (LZ)**: centrocyte가 FDC (follicular dendritic cell)의 antigen에 binding 경쟁 → Tfh cell의 help (CD40L + IL-21) 받으면 살아남음. 못 받으면 apoptosis. Marker: *CXCR4*low *CD83*high.
- DZ ↔ LZ 반복 cycling (1-2주, 수회) → 점점 친화도 높은 BCR clone selection — **affinity maturation**.

**AID 분자 작용**:
1. AID가 ssDNA (transcription bubble)에 접근 → cytosine → uracil deamination.
2. **U-G mismatch 처리** 3가지 경로:
   - **DNA replication**: U → T가 새 가닥에 → C → T transition.
   - **UNG (Uracil DNA Glycosylase)** → abasic site → APE1 → DNA repair 시 error-prone TLS polymerase (POL η, REV1) → 다양한 mutation.
   - **MMR (MSH2/MSH6)** → 짧은 patch repair 시 POL η → A:T mutation도 도입.
- 결과적으로 **모든 4종 변이 모두** (C/G transitions/transversions + A/T mutations) — WRC motif에서 hotspot (W=A/T, R=A/G).

**HIV broadly neutralizing antibody (bnAb) 사례**: VRC01, 3BNC117, 10-1074 — 모두 SHM이 30-40% (vs 일반 antibody 5-15%)에 달하는 극단적 maturation. HIV env protein이 끊임없이 escape mutation → 그에 대응해 BCR이 long-term 진화. **bnAb lineage tracing**으로 SHM 궤적을 직접 추적 가능.

> Class Switch Recombination (CSR) — IgM/IgD → IgG/IgA/IgE도 같은 AID 활성으로. **Switch region (Sμ, Sγ, Sα, Sε)** = G-rich repetitive sequence. AID → R-loop 노출 → UNG·APE1로 DSB → NHEJ → 두 switch region 사이 intervening DNA 환형 deletion → 새 isotype의 constant region 사용. CSR 결정 cytokine: **IFN-γ → IgG2a** (Th1, intracellular pathogen), **IL-4 → IgG1/IgE** (Th2, parasite/allergy), **TGF-β + APRIL/BAFF → IgA** (mucosal).

### 3.6 T cell·B cell의 발달 — Thymic·Bone marrow education

**T cell development (Thymus)**:
```
Bone marrow HSC → blood → thymic cortex DN (Double Negative, CD4−CD8−)
    DN1 (CD25−CD44+)  → DN2 (CD25+CD44+)  → DN3 (CD25+CD44−) ← β-selection (TCRβ rearrangement 성공 + pre-TCR signal)
    ↓
    DN4 (CD25−CD44−) → proliferation
    ↓ TCRα rearrangement
    DP (Double Positive, CD4+CD8+) — cortical thymic epithelial cell (cTEC)와 상호작용
    ↓
    [ Positive selection — self-MHC에 적절히 결합 → 생존 (90-95% 사망) ]
    ↓
    [ Negative selection (medulla, mTEC + AIRE) — self-peptide에 너무 강하게 결합 → apoptosis ]
       *AIRE* (Autoimmune Regulator) — mTEC에서 거의 모든 self protein의 ectopic 발현 → self tolerance.
       *AIRE* mutation → APS-1 (Autoimmune Polyendocrinopathy Syndrome type 1).
    ↓
    SP (Single Positive) — CD4+ (Class II 결합) 또는 CD8+ (Class I 결합)
    ↓
    Naive T cell → blood, lymph node, spleen circulation
```

**B cell development (Bone marrow → Spleen)**:
```
HSC → CLP (Common Lymphoid Progenitor)
    ↓
    Pro-B (IGH rearrangement, DJ then VDJ) — Stage에서 IL-7, SCF, CXCL12 의존
    ↓ pre-BCR (μ heavy chain + surrogate light chain VpreB+λ5) 발현
    Pre-B (IGL rearrangement)
    ↓
    Immature B (membrane IgM)
    ↓
    [ Central tolerance — autoreactive 시 receptor editing 또는 deletion ]
    ↓ blood → spleen
    Transitional B (T1, T2)
    ↓
    Mature naive B (IgM+ IgD+) → marginal zone B 또는 follicular B
```

**X-linked agammaglobulinemia (XLA, Bruton's disease)**: *BTK* (Bruton's Tyrosine Kinase) mutation → pre-BCR signaling 결손 → pre-B에서 발달 멈춤 → B cell 없음 → antibody 없음. 남아에서 반복 세균감염. 치료: IVIG (Intravenous Immunoglobulin) 평생.

### 3.7 HLA / MHC system

**MHC (Major Histocompatibility Complex)** = 항원 제시 단백질의 유전자 영역. Human에서는 **HLA (Human Leukocyte Antigen)** 라 부름. 6p21 chromosome.

| Class | 유전자 | 발현 | 항원 source | T cell |
|---|---|---|---|---|
| **Class I** | HLA-A, HLA-B, HLA-C | 거의 모든 세포 | endogenous (cytosol, virus) | CD8+ |
| **Class II** | HLA-DR, HLA-DP, HLA-DQ | APC (DC, B, mac) | exogenous (endocytic) | CD4+ |
| Class III | C2, C4, TNF, HSP | — | — | — |

**HLA는 인간 게놈에서 가장 polymorphic한 region** — 한 locus에 수천 개 allele.

| Locus | 알려진 allele 수 (IPD-IMGT/HLA 2024) | 단백질 variant |
|---|---|---|
| HLA-A | ~7,400+ | ~4,500 |
| HLA-B | ~9,000+ | ~5,500 |
| HLA-C | ~7,500+ | ~4,000 |
| HLA-DRB1 | ~3,500+ | ~2,200 |
| HLA-DQB1 | ~2,400+ | ~1,500 |
| HLA-DPB1 | ~2,300+ | ~1,400 |

**Peptide binding cleft의 구조적 정밀성**:
- Class I groove는 양 끝이 닫힘 → peptide 8-11 aa만 binding.
- **Anchor residue**: P1, P2, P9 (또는 PΩ, C-term)이 binding pocket의 hydrophobic side chain과 결합. 예: HLA-A*02:01의 P2는 Leu/Met 선호, P9는 Val/Leu.
- Class II groove는 양 끝 open → peptide 12-25 aa, 가운데 9 aa "binding core"가 핵심. 안정성 결정은 P1·P4·P6·P9 anchor.
- **β2-microglobulin** (*B2M*) — Class I의 invariant 경쇄. *B2M* mutation은 종양의 면역 escape 주요 메커니즘 중 하나.

### 3.8 항원 제시(Antigen Presentation)

##### 3.8.1 Class I pathway (endogenous) — 분자 단계별

```
Cytosolic protein (misfolded, viral, neoantigen)
  ↓ (Ub-ligase E3 → polyUb)
  ↓ (26S Proteasome 또는 Immunoproteasome)
Peptide (8-11 aa)
  ↓ (cytosolic peptidases trim N-term)
  ↓ (TAP1/TAP2 ATP-dependent transporter)
ER lumen
  ↓ (ERAP1 N-term trimming)
  ↓ (Peptide Loading Complex: tapasin, ERp57, calreticulin)
  ↓ (binding to MHC-I + β2m, conformational stabilization)
MHC-I + peptide → Golgi → cell surface
  ↓
CD8+ T cell의 TCR + CD8 co-receptor 인식
```

**Immunoproteasome 전환**: IFN-γ 자극(viral infection, tumor microenvironment) → 표준 catalytic subunit β1/β2/β5가 *PSMB9 (β1i/LMP2)*, *PSMB10 (β2i/MECL-1)*, *PSMB8 (β5i/LMP7)* 로 교체 → cleavage 특이성 변화(hydrophobic C-term 선호) → MHC-I 친화도 ↑ peptide 생성. PA28 (REG complex)도 함께 induction.

**TCR-pMHC 친화도 — 낮은 affinity의 logic**:
- TCR-pMHC KD ≈ **1-100 μM** (보통 antibody-antigen KD는 nM 단위).
- T cell의 sensitivity는 affinity 자체보다 — **CD8/CD4 co-receptor + TCR cluster + kinetic proofreading** (Lck dwell time)이 결정.
- 한 pMHC가 다음 TCR로 빠르게 옮겨가는 "serial triggering" — 한 APC가 ~100개 T cell을 sequentially activate 가능.
- **TCR cluster (microcluster)**: CD3 complex(γε, δε, ζζ subunit, 총 10개 ITAM) 가 phosphorylation을 amplification.

#### 3.8.2 Class II pathway (exogenous)

```
Extracellular antigen
  ↓ (Endocytosis → endosome/lysosome)
Peptide (12-25 aa, longer)
  ↓ (CLIP exchange in MIIC, HLA-DM)
MHC-II + peptide → cell surface → CD4+ T cell
```

**Cross-presentation**: DC가 endocytic antigen을 MHC-I로 제시 — CD8+ T cell priming의 핵심.

### 3.9 인종·집단별 HLA 분포

| Allele | 동아시아 빈도 | 유럽인 빈도 | 임상 의미 |
|---|---|---|---|
| HLA-A*02:01 | ~20% | ~25% | melanoma neoantigen common reference |
| HLA-B*46:01 | ~10% (동아시아 고유) | <1% | SARS 중증 연관성 보고 |
| HLA-B*51:01 | 낮음 | 8-15% | Behçet 강력 연관 |
| HLA-B*27 | 동아시아 ~5%, 유럽 ~8% | — | Ankylosing spondylitis |
| HLA-DRB1*15:01 | — | — | MS 강력 |
| HLA-DRB1*04:01 | 낮음 | — | Rheumatoid arthritis |

> 한국인 HLA 분포는 일본·중국과 유사하지만 — 일부 allele(HLA-B*54)이 상대적으로 흔하다. 대규모 한국인 cohort 연구가 한국인유전체사업(KOGES)에서 진행 중.

### 3.10 Epitope — antigen의 작은 조각

- **T cell epitope** — MHC-bound peptide. linear (sequential).
- **B cell epitope** — 항체 binding site. conformational (3D)이 보통.

T cell epitope 예측은 알고리즘적으로 잘 풀려 있다(MHC binding prediction). B cell epitope 예측은 3D 정보 필요로 훨씬 어렵다.

---

## 4. 세부 영역

### 4.1 TCR repertoire — αβ T cell의 다양성

#### 4.1.1 측정 방법

| 방법 | 입력 | 장단점 |
|---|---|---|
| **immunoSEQ** (Adaptive) | gDNA, multiplex PCR | TCRβ만, 정확, 표준 |
| **5' RACE / RT-PCR** | RNA | full V-J recovery |
| **MiXCR, TRUST4** | bulk RNA-seq | 추가 cost 없음, 민감도 ↓ |
| **10x V(D)J (5' chemistry)** | single-cell | TCR α+β pair, transcriptome 동시 |

#### 4.1.2 분석 metric

- **Clonality** (1 - normalized Shannon entropy) — 얼마나 한 clone이 dominant인가
- **Diversity** (Shannon, Simpson, Hill numbers)
- **Public vs private TCR** — 여러 사람에서 발견되는 sequence vs 한 명만의 sequence
- **V/J gene usage** — segment 사용 빈도 (HLA, age, disease 영향)
- **Clonal sharing** — sample 간 sharing
- **Convergent recombination** — 다른 V(D)J segment 조합이 같은 amino acid CDR3로 수렴

#### 4.1.3 TCR specificity prediction — 미해결의 큰 문제

"이 CDR3가 어떤 epitope에 binding하나?"는 단순 sequence로 풀기 어렵다. 데이터베이스:
- **VDJdb** (Shugay 2018) — curated TCR-pMHC pairs
- **McPAS-TCR** — disease, pathology focus
- **IEDB** — 종합 immune epitope db
- **TCRdb** — large-scale repertoire

예측 모델:
- TCRdist (Dash 2017) — biophysical distance
- NetTCR (Montemurro 2021)
- TCRBert, TCR-BERT
- **PanPep** (Gao 2023), **TCRdock** (Bradley 2023), **ESM-IF** — 2023년 이후 deep learning 폭증
- 한계: known epitope subset 외에서는 성능 ↓

### 4.2 BCR / Antibody repertoire

#### 4.2.1 측정·분석

- 5' RACE → MiXCR, IgBLAST
- 10x V(D)J — BCR α+β pair (실제는 IgH + IgL chain)
- **AIRR-seq** (Adaptive Immune Receptor Repertoire) — 표준 format

#### 4.2.2 분석 특이성

- **SHM 정량** — V region의 germline 대비 mutation count
- **Clonal lineage 재구성** — 같은 ancestor에서 유래한 clone들의 phylogeny
- **Class (isotype) switching** — IgM → IgG/IgA — antigen exposure 표지
- **Heavy/light chain pairing** — single-cell이 필수

#### 4.2.3 Antibody discovery

- **Phage display** (Sir Greg Winter, 2018 노벨화학상) — M13 phage 표면 단백질 pIII에 antibody scFv·Fab fusion display → 10⁹-10¹⁰ library × biotinylated antigen panning → enrichment → 4-5 round → unique binder. Humira(adalimumab)의 발견 paradigm.
- **B cell sorting** — antigen-specific B cell을 fluorescent antigen tetramer + FACS로 단리 후 **single-cell BCR sequencing** → IgH + IgL pair 동시 회수 → mAb expression → 친화도 측정.
- **HIV broadly neutralizing antibody (bnAb) discovery** — VRC01 (anti-CD4bs), 3BNC117 (anti-CD4bs), 10-1074 (anti-V3 glycan), PG9·PG16 (anti-V1V2). 모두 30-40% SHM의 극단 진화. Long CDRH3 (24-35 aa, 정상 12-15 aa). Vaccine "germline targeting" 전략 — 일반 naive germline BCR을 bnAb precursor lineage로 유도하는 immunogen 디자인.
- **SARS-CoV-2** — 수개월 만에 수천 개 후보 항체 — sotrovimab (anti-RBD, S309 lineage), casirivimab/imdevimab (REGEN-COV cocktail), bamlanivimab/etesevimab. Spike RBD epitope 4 class 분류 (Barnes 2020 *Nature*). Omicron BA.4/5 → 대부분 mAb escape, BQ.1.1 → 모든 임상 mAb 무력화.

#### 4.2.4 In silico antibody design

| 도구 | 기능 |
|---|---|
| **AlphaFold-Multimer** | antibody-antigen 구조 예측 |
| **IgFold** (Ruffolo 2023) | 빠른 antibody 구조 예측 |
| **ABlooper** | CDR loop modeling |
| **RFdiffusion** | de novo antibody/binder design |
| **DiffAb, dyMEAN** | antibody design generative |
| **AbLang, AntiBERTa** | antibody language model |

대규모 데이터: **OAS (Observed Antibody Space)** — ~2B antibody sequence.

### 4.3 HLA typing

| 방법 | 해상도 | 비고 |
|---|---|---|
| Serological | low (broad) | 옛 방법 |
| PCR-SSP/SSO | 2-digit | 임상 standard였음 |
| **SBT (Sequencing-Based Typing)** | 4-digit | Sanger seq |
| **NGS-based typing** | 6-8 digit | 표준화 진행 |
| WGS / WES에서 추출 | variable | tool 의존 |

도구:
- **OptiType** (Szolek 2014) — class I, RNA-seq/WES에서
- **HLA-LA** — graph-based, long read 잘 처리
- **xHLA**, **POLYSOLVER**, **arcasHLA**
- **HLA*PRG**, **HISAT-genotype**

해상도 표기:
```
HLA-A*02:01:01:01
       └─ allele family (serological → first 2 digit)
          └─ protein variant
             └─ synonymous variant
                └─ intronic / non-coding variant
```

이식에서는 high-resolution(6-8 digit) matching이 graft 생존에 중요.

### 4.4 Neoantigen 예측

종양 mutation으로 생긴 neoepitope을 환자 HLA에 맞춰 예측. 분자 단계:

```
[ Tumor DNA: somatic missense / frameshift / fusion ]
  ↓ (transcription)
[ mRNA — RNA-seq에서 발현 확인, TPM > 1 권장 ]
  ↓ (translation)
[ Mutated polypeptide ]
  ↓ (ubiquitin → 26S proteasome 또는 IFN-γ-induced
     immunoproteasome with PSMB8 (β5i/LMP7),
     PSMB9 (β1i/LMP2), PSMB10 (β2i/MECL-1) )
[ 9-11 aa peptide ]
  ↓ (ERAP1 N-terminal trimming in cytosol/ER)
  ↓ (TAP1/TAP2 ATP-dependent transport into ER)
[ ER lumen ]
  ↓ (Peptide Loading Complex: tapasin, ERp57, calreticulin)
[ MHC-I (HLA-A/B/C) + β2m + peptide complex ]
  ↓ (Golgi → vesicle → plasma membrane)
[ Cell surface display ]
  ↓
[ TCR recognition by tumor-reactive CD8+ T cell ]
  ↓
[ Granzyme/perforin killing ]
```

**각 단계가 in silico 예측 대상**:

| 단계 | 예측 도구 |
|---|---|
| Somatic variant → peptide | pVACtools, NeoPredPipe, MuPeXI |
| Proteasome cleavage | NetChop, PCPS |
| TAP transport | TAPpred |
| MHC-I binding | NetMHCpan-4.1, MHCflurry 2.0, MHCnuggets, MARIA |
| MHC-II binding | NetMHCIIpan-4.0 (덜 정확) |
| Surface presentation | MARIA (실제 immunopeptidome 학습) |
| TCR recognition | NetTCR, TCRdock, PanPep |
| Immunogenicity | DeepImmuno, PRIME, IEDB immunogenicity tool |

도구:
- **pVACtools** (Hundal 2020) — Griffith lab, 통합
- **NeoPredPipe**, **MuPeXI**, **TIminer**
- **NetMHCpan-4.1** (Reynisson 2020) — class I, 표준
- **MHCflurry 2.0** (O'Donnell 2020)
- **MHCnuggets**, **MARIA**

도전:
- HLA-II prediction은 I보다 어려움 (peptide length 가변)
- Indel·fusion neoantigen이 SNV 보다 immunogenic할 가능성
- Anchor residue 외에 TCR contact residue도 중요
- 실제 immunogenicity는 binding보다 훨씬 복잡

### 4.5 면역세포 분류 — single-cell 시대의 marker

#### 4.5.1 T cell subsets — master TF, cytokine, 대상 병원체

| Subset | Master TF | 주요 cytokine | 표적/기능 |
|---|---|---|---|
| Naive CD8 | TCF7, LEF1 | — | 미경험 — CD45RA+ CCR7+ CD27+ |
| Effector CD8 | T-bet (*TBX21*), EOMES | IFN-γ, TNF + perforin/granzyme B | virus-infected · tumor — granule-mediated killing |
| Central memory CD8 (TCM) | TCF7, BCL6 | low | 림프절 → 재활성화 ready |
| Effector memory (TEM) | T-bet | IFN-γ | 조직 surveillance |
| Tissue-resident memory (TRM) | RUNX3, Blimp-1 (*PRDM1*) | IFN-γ | CD69+ CD103+ — barrier 조직 거주 |
| Exhausted CD8 | TOX, NR4A | low IFN-γ, low TNF | PD-1+ TIM-3+ LAG-3+ TIGIT+ — 종양·만성감염 |
| **Th1 (CD4)** | **T-bet** (*TBX21*) | **IFN-γ, TNF** | intracellular bacteria (Mycobacterium), virus — macrophage activation |
| **Th2** | **GATA3** | **IL-4, IL-5, IL-13** | parasites (helminth) · allergy · IgE class switch |
| **Th17** | **RORγt** (*RORC*) | **IL-17A/F, IL-22** | extracellular bacteria · fungi (Candida) · 점막 barrier · autoimmune (MS, psoriasis) |
| **Th9** | PU.1, IRF4 | IL-9 | parasites · allergy · 일부 anti-tumor |
| **Th22** | AhR | IL-22 | barrier integrity, 피부 |
| **Treg** | **FOXP3** | **IL-10, TGF-β** | 면역 억제 — IPEX syndrome (*FOXP3* loss → fatal autoimmunity) |
| Tfh | BCL6, c-Maf | IL-21, IL-4 | B cell help in germinal center |
| γδ T cell | various γδ TCR | IL-17 또는 IFN-γ | barrier defense, butyrophilin·phosphoantigen 인식 |
| MAIT | PLZF (*ZBTB16*) | IFN-γ, TNF, IL-17 | MR1-restricted, riboflavin metabolite (5-OP-RU) |
| iNKT | PLZF | rapid IFN-γ + IL-4 | CD1d-restricted, lipid antigen (α-GalCer) |

> **분자 사례 — CD8+ killing**: CD8+ effector T cell이 표적 세포의 MHC-I + endogenous peptide(virus, neoantigen)를 TCR로 인식 → immune synapse 형성(LFA-1 + ICAM-1) → **perforin** (porin family, Ca²⁺ 의존성) 이 표적 막에 pore → **granzyme B** (serine protease) 진입 → caspase-3·BID·ICAD 직접 cleavage → apoptosis. **FasL-Fas** pathway는 보조 — slow death receptor. 한 CD8+ T cell이 시간당 ~10개 표적을 sequential killing 가능.

#### 4.5.2 B cell stages

Naive → Activated → GC (dark zone, light zone) → Memory B / Plasmablast / Plasma cell.

Marker: CD19, CD20 (B cell 전반), CD27 (memory), CD138 (plasma), IgD (naive), IgG/A/E isotype.

#### 4.5.3 Innate

- **NK cell** (*NCAM1*/CD56, *FCGR3A*/CD16) — natural killer. **Missing-self recognition**: KIR (Killer Immunoglobulin-like Receptor)이 self HLA-I inhibitory → tumor·virus의 HLA-I loss 시 KIR signal 사라짐 → activation. NKG2D (*KLRK1*)가 stress-induced ligand (MICA/B, ULBP) 인식. Granzyme/perforin으로 killing 또는 ADCC (CD16+ antibody Fc 결합) — trastuzumab·rituximab의 효능 mechanism 중 핵심.
- **NKT cell** — semi-invariant TCR (mouse Vα14-Jα18, human Vα24-Jα18) + NK marker. **CD1d-restricted** — lipid antigen (α-galactosylceramide α-GalCer, microbial lipid) 인식. 빠른 cytokine burst (IFN-γ + IL-4).
- **MAIT (Mucosal-Associated Invariant T)** — semi-invariant TCR (Vα7.2-Jα33 in human, Vα19 in mouse), **MR1-restricted**. Microbial **riboflavin metabolite (5-OP-RU, 5-OE-RU)** 인식 — 거의 모든 박테리아·진균이 만들지만 host는 못 만듦. PLZF (*ZBTB16*) TF. 점막·간에서 풍부.
- **ILC1/2/3** — Innate Lymphoid Cell. TCR 없음, lineage-defining TF + cytokine:
  - ILC1: T-bet → IFN-γ (Th1 parallel)
  - ILC2: GATA3 → IL-5/IL-13 (Th2 parallel) — alarmin (IL-25, IL-33, TSLP) 반응
  - ILC3: RORγt → IL-17/IL-22 (Th17 parallel) — barrier, NK cell-like NKp46+ subset 포함
- **DC subset**:
  - cDC1 (*XCR1*+ *CLEC9A*+ *IRF8*+ *BATF3*+) — **cross-presentation** 전문 (exogenous → MHC-I), CD8+ T cell priming.
  - cDC2 (*SIRPA*+ *CLEC10A*+ *IRF4*+) — Th2/Th17 priming.
  - pDC (*IL3RA*/CD123+ *LILRA4*+ *IRF7*+) — viral RNA TLR7/9 인식 → **type I IFN α/β 대량 분비** (한 세포에서 다른 세포보다 1000배 많이).
  - moDC — monocyte-derived, inflammation 부위.
- **Macrophage** — M1 (LPS·IFN-γ-activated, iNOS+, TNF+, IL-1β+) vs M2 (IL-4·IL-13-activated, Arginase1+, IL-10+, CD206+) — 교과서 단순화. 실제는 spectrum + tissue-resident lineage (microglia in brain, Kupffer cell in liver, alveolar mac in lung, Langerhans in skin — embryonic yolk sac/fetal liver origin) 별도.
- **Monocyte** — classical (CD14++CD16− — 90% in blood), non-classical (CD14+CD16++ — vascular patrolling), intermediate (CD14++CD16+).
- **Neutrophil** — 가장 흔한 leukocyte (혈액 50-70%), 짧은 수명 (몇 시간-일). NETs (Neutrophil Extracellular Trap): histone + DNA web으로 박테리아 trap, NETosis 사망. ROS, MPO, elastase, defensin.
- **Mast cell, basophil, eosinophil** — granulocyte. Mast cell은 FcεRI (high affinity IgE receptor) → 알레르기·기생충. Eosinophil은 helminth defense, Th2 axis (IL-5 의존).

### 4.6 면역 노화 (Immunosenescence)

- **Thymic involution** — 흉선 위축, naive T cell 생산 감소 (어린이 → 노인 100배 차이)
- **TCR/BCR diversity 감소** — clonal expansion, oligoclonal 상태
- **Inflammaging** — chronic low-grade inflammation (IL-6, TNF)
- **Memory bias** — memory > naive 비율 역전
- **CMV의 영향** — CMV 양성자에서 거대한 CMV-specific T cell clone(전체의 10-20%)

### 4.7 자가면역(Autoimmunity)의 면역유전체학

#### 4.7.1 HLA 연관성

가장 강한 disease 연관 유전자는 거의 HLA. 표적 질환:

| 질환 | 주요 HLA |
|---|---|
| Type 1 diabetes | HLA-DR3, DR4 |
| Ankylosing spondylitis | HLA-B*27 |
| Celiac disease | HLA-DQ2, DQ8 |
| MS (multiple sclerosis) | HLA-DRB1*15:01 |
| Narcolepsy | HLA-DQB1*06:02 |
| Behçet | HLA-B*51 |
| Rheumatoid arthritis | HLA-DRB1 shared epitope |

#### 4.7.2 Non-HLA risk

GWAS로 100+ loci 발견 (PTPN22, STAT4, CTLA4, ...). HLA 외에서는 effect size 작음. 대부분 regulatory variant — non-coding region. 면역세포에서의 eQTL이 핵심.

### 4.8 면역치료 (Immunotherapy)

#### 4.8.1 Checkpoint inhibitor

| 표적 | Drug | 첫 승인 | 핵심 응용 |
|---|---|---|---|
| **CTLA-4** | ipilimumab | 2011 | melanoma → expanding |
| **PD-1** | pembrolizumab, nivolumab | 2014 | many tumors |
| **PD-L1** | atezolizumab, durvalumab, avelumab | 2016 | bladder, NSCLC |
| LAG-3 | relatlimab | 2022 (combo) | melanoma |
| TIGIT, TIM-3 | (clinical trials) | — | combination |

**분자 메커니즘 — CTLA-4 vs PD-1**:
- **CTLA-4** (*CTLA4*, CD152) — T cell 활성화 초기에 CD28과 **같은 ligand**(B7-1/CD80, B7-2/CD86) 경쟁. CD28보다 친화도 10-100배 높음 → CD28 신호 차단 → 림프절에서 priming 억제. Treg에 constitutive 발현 → 면역 억제 기능. **Ipilimumab**이 차단 → T cell priming 회복 + Treg ADCC depletion 가설.
- **PD-1** (*PDCD1*, CD279) — T cell 활성화 후 effector phase에 발현. Ligand **PD-L1** (*CD274*, B7-H1) 은 tumor·APC·일부 정상 조직(태반, eye). PD-1 cytoplasmic ITSM motif에 SHP-2 phosphatase recruitment → CD3ζ·CD28 신호 dephosphorylation → 기능 차단. **Pembrolizumab/nivolumab** 가 PD-1/PD-L1 결합 차단.

CTLA-4 차단은 priming(림프절), PD-1 차단은 effector(조직·종양) — 작용 위치가 다르므로 combo (ipi + nivo)가 시너지. 그러나 immune-related adverse event (irAE) 도 증가 (colitis, hepatitis, hypophysitis 등).

> **Allison & Honjo 2018 노벨 생리의학상** — James P. Allison (CTLA-4, MD Anderson) + Tasuku Honjo (PD-1, Kyoto Univ) 가 면역 brake 해제라는 패러다임을 임상에 가져온 공로.

#### 4.8.2 CAR-T cell therapy

**CAR 분자 구조 (N → C term)**:
```
[ scFv (VH + linker + VL of anti-target Ab) ]
       ↓
[ Hinge — CD8α 또는 IgG4 ]
       ↓
[ Transmembrane — CD8α 또는 CD28 TM ]
       ↓
[ Co-stimulatory domain — CD28 또는 4-1BB(CD137) 또는 ICOS ]
       ↓
[ CD3ζ ITAM (×3, total 3 ITAM) ]
```

| 세대 | 구성 | 의미 |
|---|---|---|
| 1st gen | scFv + CD3ζ only | 단일 활성화, persistence 약함 — 임상 효능 미흡 |
| **2nd gen** | scFv + CD28 또는 4-1BB + CD3ζ | 현재 표준. CD28 → 빠른 expansion / 짧은 persistence. 4-1BB → 천천히 expand / 길게 persistent. |
| 3rd gen | scFv + CD28 + 4-1BB + CD3ζ | 시너지 시도, 임상 결과 혼재 |
| 4th gen (TRUCK) | + cytokine payload (IL-12, IL-18) | TME 활성화 보강, 임상 진행 |

**승인된 CAR-T 제품**:

| Drug | Target | 적응증 | 회사 | Costim |
|---|---|---|---|---|
| **Kymriah** (tisagenlecleucel) | CD19 | B-ALL, DLBCL | Novartis | 4-1BB |
| **Yescarta** (axicabtagene ciloleucel) | CD19 | DLBCL, FL | Gilead/Kite | CD28 |
| **Tecartus** (brexucabtagene) | CD19 | MCL, ALL | Gilead/Kite | CD28 |
| **Breyanzi** (lisocabtagene) | CD19 | DLBCL | BMS | 4-1BB |
| **Abecma** (idecabtagene) | **BCMA** (*TNFRSF17*) | multiple myeloma | BMS/2seventy | 4-1BB |
| **Carvykti** (ciltacabtagene autoleucel) | **BCMA** (dual epitope) | multiple myeloma | J&J/Legend | 4-1BB |

**한국 임상**: 삼성서울병원, 세브란스, 서울대병원의 CD19 CAR-T 임상 (2023-) — 국내 제조 CAR-T (큐로셀, GC셀 등) 인허가 진행.

**부작용 분자기전**:
- **CRS (Cytokine Release Syndrome)** — CAR-T 활성화 → IL-6 폭증(주 원인, macrophage 기원) → 발열, 저혈압. 처치: tocilizumab (anti-IL-6R).
- **ICANS (Immune effector Cell-Associated Neurotoxicity Syndrome)** — BBB 통과, endothelial activation, IL-1 매개 추정.
- **HLH-like macrophage activation**.

**한계 — solid tumor**:
- Antigen heterogeneity (single antigen target만으로 escape).
- TME 면역억제 (Treg, MDSC, TGF-β).
- Trafficking — T cell이 종양 내부 도달 곤란.
- Exhaustion — 만성 antigen 자극 → TOX induction → 기능 손실.

#### 4.8.3 TIL therapy

Tumor에서 분리한 T cell을 ex vivo expansion 후 reinfusion. **Lifileucel (Amtagvi)** — 첫 TIL 제품 2024 승인 (melanoma).

#### 4.8.4 mRNA / Neoantigen vaccine

**mRNA 백신 분자 구조**:
```
5' cap (m7G + 2'-O-methylation, cap-1)
  ↓
5' UTR (HBA, GLB1 등 효율 좋은 UTR)
  ↓
ORF (코드 변경: pseudouridine Ψ → modRNA — Karikó & Weissman 2005)
  ↓
3' UTR (mtRNR1 등)
  ↓
poly(A) tail (~100-120 nt)
  ↓ (encapsulation)
LNP (Lipid Nanoparticle: ionizable lipid + cholesterol + phospholipid + PEG-lipid)
```

**핵심 발견 — pseudouridine modification (Karikó & Weissman 2023 노벨 생리의학상)**: in vitro transcribed mRNA에 N1-methylpseudouridine (m1Ψ) 치환 → TLR3/7/8·RIG-I 활성 회피 + 단백질 합성 효율 ↑. 이 모디피케이션 없이는 mRNA가 inflammatory cytokine을 너무 많이 유도 → 백신 불가능.

**COVID-19 mRNA 백신**:
- **BNT162b2 (Pfizer-BioNTech)** — SARS-CoV-2 spike (prefusion 2P-stabilization: K986P + V987P) → m1Ψ modRNA → LNP → 근육 주사 → 근육·림프절 DC가 internalize → endosome 탈출 → 세포질에서 ribosomal translation → spike 단백질 → MHC-I/II 둘 다 제시 → CD8+ T cell + CD4+ Th1 + B cell + neutralizing antibody.
- **mRNA-1273 (Moderna)** — 동일 spike-2P 디자인, lipid 조성 차이.

**Personalized neoantigen mRNA vaccine pipeline**:
```
환자 종양 WES + RNA-seq (정상 blood 매칭)
  ↓ (somatic mutation calling, 2-3주)
[ Neoantigen 예측 — pVACtools + NetMHCpan + 환자 HLA typing ]
  ↓ (priority 30+ candidate)
[ mRNA 합성 — 다중 epitope concatenated, linker로 연결 ]
  ↓ (제조 — GMP 6-8주)
[ LNP 캡슐화 + QC ]
  ↓ (환자에 6-9회 접종)
[ 종양 내 neoantigen-specific T cell expansion 확인 (ELISpot, TCR-seq) ]
```

**KEYNOTE-942 (Moderna + Merck, 2023)** — high-risk resected melanoma 환자 157명 randomization. mRNA-4157/V940 (~34 neoantigen encoded) + pembrolizumab vs pembrolizumab 단독. RFS hazard ratio 0.56, 18개월 시점 재발 위험 44% 감소. Phase III KEYNOTE-V940 확장 진행 중. Pancreatic (autogene cevumeran, Rojas et al. 2023 *Nature*)에서도 phase I 시그널.

#### 4.8.5 Bispecific antibody (BiTE)

T cell engager — 한 arm CD3 (T cell), 다른 arm tumor antigen. T cell을 강제 brought.
- Blinatumomab (CD19 × CD3) — B-ALL
- Tebentafusp (gp100/HLA × CD3) — uveal melanoma, **첫 TCR-mimic**

### 4.9 Tumor immunology

#### 4.9.1 TME (Tumor Microenvironment)

- **Hot vs Cold tumor**
- Hot: T cell infiltrated, IFN signature, immunotherapy 반응 ↑
- Cold: immune-excluded or desert, 반응 ↓
- **Spatial 분석**으로 직접 시각화 가능

#### 4.9.2 T cell exhaustion

만성 antigen 자극 → progressive functional loss. PD-1 → TIM-3, LAG-3, TIGIT 동시 발현. **TOX** transcription factor가 master regulator (Khan 2019, Scott 2019).

#### 4.9.3 면역치료 반응 biomarker

| Biomarker | 의미 | 한계 |
|---|---|---|
| **PD-L1 IHC** | tumor의 PD-L1 발현 | cutoff 논란, 종양마다 다름 |
| **TMB** (Tumor Mutational Burden) | 변이 수 ≈ neoantigen ↑ | 절단값 모호 |
| **MSI-H** (microsatellite instability-high) | MMR 결함, neoantigen 다량 | 강력 |
| **dMMR** (deficient mismatch repair) | MSI-H의 IHC 버전 | |
| **TIL density** | 침윤 T cell 정량 | 객관화 어려움 |
| **GEP/Immune signature** | RNA 기반 score | 다양 |
| **Neoantigen burden** | 예측된 neoantigen 수 | prediction error |
| **HLA LOH** | 종양의 HLA 결손 → escape | 자주 발생 |

### 4.10 항체 발견·디자인의 산업

- Bispecific, ADC (antibody-drug conjugate), CAR — 모두 항체 공학 기반
- **Patent landscape** — humanized antibody의 IP 게임, biosimilar
- **In silico → wet lab feedback loop** — Generate Biomedicines, Absci 같은 AI-first 회사

### 4.11 감염병의 면역체학

- **HIV** — broadly neutralizing antibody discovery, vaccine 어려움 (env protein의 다양성)
- **Influenza** — HA stem 표적 universal vaccine 시도
- **SARS-CoV-2** — repertoire의 sub-second mobilization, memory persistence
- **Hepatitis B/C** — HCV는 직접작용제로 cure, HBV는 여전히 어려움
- **Tuberculosis** — innate + T cell 복합 면역

### 4.12 데이터 자원

| 자원 | 내용 |
|---|---|
| **IMGT** | immunogenetics reference — V/D/J segment 표준 nomenclature |
| **IEDB** | epitope database |
| **VDJdb** | TCR-pMHC pairs |
| **McPAS-TCR** | disease-associated TCR |
| **OAS** | Observed Antibody Space — 2B sequences |
| **TCRdb** | repertoire summaries |
| **iReceptor** | AIRR-seq federation |
| **HLA Allele Database (IPD-IMGT/HLA)** | HLA reference |
| **Adaptive immunoSEQ public** | curated repertoires |
| **TCRdock, SAbDab** | structural databases |

---

## 5. 주요 연구 방법

### 5.1 Repertoire-seq workflow

```
Sample (PBMC, tissue)
  ↓
T or B cell isolation (선택)
  ↓
RNA 또는 gDNA 추출
  ↓
TCR/BCR-specific amplification (multiplex PCR or 5' RACE)
  ↓
Library prep + UMI
  ↓
Sequencing (Illumina paired-end 250+250 보통)
  ↓
V(D)J annotation (MiXCR, IgBLAST, TRUST4)
  ↓
Clone aggregation, error correction (UMI consensus)
  ↓
Downstream: diversity, sharing, lineage
```

### 5.2 Single-cell V(D)J + transcriptome (10x 5')

한 세포에서 동시에:
- Full TCR α+β (정확한 pair)
- Full BCR IgH + IgL
- 5' transcriptome (gene expression)
- 선택적으로 surface protein (Feature Barcoding/CITE-seq-like)

분석: scirpy (scanpy ext), Seurat + Dandelion, scRepertoire.

### 5.3 면역세포 분류의 표준 — flow cytometry, mass cytometry

- **FACS/Flow** — 5-20 fluorescent marker, ~10⁶ event/sample
- **CyTOF / Mass cytometry** — 40+ metal-tagged antibody, no spectral overlap
- **Spectral flow** — Aurora, 30+ marker
- **Single-cell omics가 점점 대체** 중이지만 — flow는 여전히 표준 (속도, 비용)

### 5.4 HLA binding 실험 측정

- **Mass spectrometry immunopeptidomics** — MHC에 실제 binding된 peptide를 IP 후 LC-MS/MS — "MHC ligandome"
- **Binding assay** — recombinant MHC + peptide → competition
- **Tetramer staining** — MHC + peptide tetramer로 antigen-specific T cell detection

### 5.5 면역세포 기능 시험

- **ELISpot** — single-cell cytokine 분비 검출
- **Intracellular cytokine staining (ICS)** — flow
- **Killing assay** — Cr-release, LDH, fluorescent
- **In vivo adoptive transfer** — mouse model

### 5.6 In silico — AI for immunology

| 영역 | 도구 |
|---|---|
| MHC binding | NetMHCpan, MHCflurry, MARIA |
| TCR-pMHC | TCRdock, PanPep, ESM-based |
| Antibody design | RFdiffusion, IgFold, ABlooper, AntiBERTa |
| Repertoire embedding | ImmunoML, DeepRC |
| Cell type | Azimuth, CellTypist (immune-tuned) |
| Disease classifier from repertoire | DeepCAT, TCR-classifier |

### 5.7 임상 측정 — 표준화의 노력

- AIRR Community minimal information standard
- HIPC (Human Immunology Project Consortium)
- ImmGen (mouse immunology)
- ImmuneSpace — 임상 immune data 공유

### 5.8 한국·아시아 자원

- **KOGES** (Korean Genome and Epidemiology Study) — ~21만명, HLA imputation reference 구축
- **K-MAP** — Korean HLA reference panel
- **KIPCB (Korean Immunoprofiling Cell Bank)** — 면역세포 cohort, KRIBB 운영
- **KCDC, KDCA** 산하 immune resource
- **K-CURE** 면역체학 — 임상 연계 cohort
- **삼성서울 면역 cohort** (SAMM) — 검진 + immune profiling
- **SK plasma** — Korean blood plasma 자원
- **Korean reference exome** (KOREF) — HLA allele frequency
- Asian cancer immunology consortium (AICA)

> **한국인 HLA의 특이성**: HLA-A*24:02 (~30%, 동아시아 공유), HLA-A*33:03 (한국 ~10%), HLA-B*54:01 (일본·한국 ~8%), HLA-B*44:03, HLA-DRB1*09:01 (~15%) — 한국인에서 상대적으로 흔하다. 면역치료·CAR-T·neoantigen vaccine 개발 시 — 서양 reference만으로는 한국인 임상 cohort cover 불완전.

---

## 6. 현재 미해결 문제

### 6.1 TCR-antigen specificity의 일반 prediction

알려진 epitope-TCR pair는 ~수만 개에 불과(VDJdb). 그 외에서 — 임의의 CDR3 + 임의의 epitope의 binding을 예측하는 일반 모델은 — 여전히 어렵다. 2024년 모델들도 in-distribution에서만 잘함.

### 6.2 Class II prediction의 어려움

MHC-II peptide는 가변 길이(12-25aa), open-ended binding cleft → binding core 모호. Prediction 성능이 Class I보다 현저히 낮다.

### 6.3 Repertoire diversity의 sampling

한 사람의 ~10⁷ unique TCR clone을 ~10⁶ read로 측정 → undersampling. 진짜 diversity 추정에 통계적 가정 필요. Chao1, iChao 추정이 사용되지만 limitation.

### 6.4 Allele 다양성과 reference

HLA의 9000+ allele — reference genome 1개로 표현 불가. Pangenome approach 필요. HLA-LA, GraphTyper 같은 시도.

### 6.5 면역치료 반응자/비반응자 구분

PD-L1, TMB, MSI 모두 imperfect predictor. 진짜 답은 multi-modal — single-cell + spatial + repertoire + germline + microbiome 통합 시그니처가 필요하다.

### 6.6 자가면역의 인과 변이

GWAS hit이 100+ 있지만 — 대부분 non-coding regulatory variant. 어느 cell type, 어느 enhancer를 통해 작용하는지 — 면역세포의 eQTL/caQTL이 풀어야 할 숙제.

### 6.7 Innate immune memory ("trained immunity")

오랜 dogma인 "innate immunity는 memory 없음"이 깨지고 있음. BCG vaccination이 비특이적으로 다른 감염 보호 → epigenetic reprogramming. 메커니즘과 게놈 흔적은 진행 중인 연구.

### 6.8 종양의 면역 evasion 메커니즘 다양성

HLA LOH, β2m mutation, antigen presentation defect, immune-excluded TME, T cell exhaustion ... 환자별로 escape route가 다른데, biomarker로 layer-by-layer 진단하는 체계가 부족.

### 6.9 CAR-T의 solid tumor 적용

Blood cancer에서는 극적 효과지만 — solid tumor에서는 fizzle. 이유: antigen heterogeneity, TME hostility, trafficking 부족. 현재 가장 큰 미해결.

### 6.10 면역 다양성과 윤리·정의(equity)

대부분 면역체학 데이터·도구가 유럽인 ancestry에 편중. 아시아·아프리카 ancestry의 HLA allele frequency·repertoire base가 reference에 부족 → underserved population에서 prediction 성능 저하.

---

## 7. 미래 방향

### 7.1 Universal vaccine

Universal flu vaccine, pan-coronavirus vaccine — broadly neutralizing antibody와 conserved epitope 활용. AI-designed antigen이 후보 platform.

### 7.2 In silico antibody/TCR design 산업화

- RFdiffusion-based de novo binder
- AI-first biotech (Generate, Absci, Recursion Therapeutics)
- Wet-lab validation의 자동화 (DNA synthesis → expression → assay automation)

### 7.3 Personalized neoantigen therapy

- Patient WES → AI neoantigen 예측 → personalized mRNA vaccine
- 비용·시간 단축이 관건 (현재 6-12주 → 1-2주 목표)

### 7.4 Single-cell + spatial + repertoire 통합

한 환자의 종양 한 단면에서 — 세포 종류, 위치, 발현, TCR 모두 동시 측정 → 진정한 immune contexture mapping. STARmap-PLUS, HD spatial + TCR.

### 7.5 Patient-specific immune digital twin

면역세포 dynamics 모델 + 환자 데이터 → 치료 반응 예측 simulation. ODE, agent-based, neural ODE — 융합 중.

### 7.6 Trained immunity의 임상 응용

BCG, β-glucan 같은 trained immunity inducer가 노화, 비특이적 보호에 임상 활용 가능성.

### 7.7 Microbiome-immunity 통합

장내 microbiome이 면역치료 반응에 영향 (Akkermansia, Faecalibacterium 등). FMT + immunotherapy 시도.

### 7.8 Pan-ancestry 면역 reference

다인종 cohort — Asian, African, Indigenous — 의 HLA·repertoire reference 구축.

---

## 8. 참고

### 8.1 교과서·리뷰

- **Murphy K & Weaver C, *Janeway's Immunobiology*** — 면역학 표준 교과서, 10판
- **Abbas, Lichtman, Pillai, *Cellular and Molecular Immunology*** — 의학 중심
- **Paul WE, *Fundamental Immunology*** — encyclopedic, 7판
- Sharpe & Pauken, "The diverse functions of the PD1 inhibitory pathway" (Nat Rev Immunol 2018)
- Mardis, "Neoantigen approaches to cancer vaccines" (Nat Rev Cancer 2019)
- Greiff et al., "Mining adaptive immune receptor repertoires" (Trends Immunol 2015)

### 8.2 핵심 논문

- Tonegawa S, *Nature* (1983) — V(D)J 정리
- Davis MM & Bjorkman PJ, *Nature* (1988) — TCR 구조
- Robins HS et al., *Blood* (2009) — first HTS TCR-seq
- Stoeckius et al., *Nat Methods* (2017) — CITE-seq
- Khan O et al., *Nature* (2019) — TOX in exhaustion
- Theodoris CV et al., *Nature* (2023) — Geneformer
- Reynisson B et al., *NAR* (2020) — NetMHCpan-4.1
- Bradley P, *eLife* (2023) — TCRdock

### 8.3 도구

- **MiXCR**, **TRUST4**, **IgBLAST** — V(D)J annotation
- **OptiType, HLA-LA** — HLA typing
- **NetMHCpan, MHCflurry** — MHC binding
- **pVACtools** — neoantigen pipeline
- **scRepertoire**, **Dandelion**, **scirpy** — single-cell repertoire
- **immunarch**, **Alakazam** (R) — repertoire analysis
- **AbLang, AntiBERTa, IgFold** — antibody AI

### 8.4 연결된 페이지

- [bio-fields/single-cell-omics](single-cell-omics) — single-cell V(D)J 기반
- [bio-fields/cancer-genomics](cancer-genomics) — neoantigen, TME
- [for-ai/data/proteomics](../for-ai/data/proteomics) — antibody가 단백질
- [for-ai/tasks/clinical](../for-ai/tasks/clinical) — 임상 적용

### 8.5 추천 학습 순서

1. **Janeway's Immunobiology** 처음 5장 (면역 개요·V(D)J·MHC)
2. 한 dataset 실습: 10x PBMC + V(D)J → scirpy/Dandelion
3. NetMHCpan + pVACtools tutorial — neoantigen pipeline 한 번
4. **AlphaFold-Multimer + IgFold** — 항체 구조 한 번
5. Checkpoint inhibitor 임상 trial 결과 paper 몇 편

---

*최종 갱신: 2026-06-01*
