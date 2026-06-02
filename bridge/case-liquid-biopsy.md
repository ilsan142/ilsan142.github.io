---
title: Case E. Liquid Biopsy + Mutational Signature
parent: Bridge 케이스 스터디
nav_order: 5
---

# Case E. Liquid Biopsy + Mutational Signature
{: .no_toc }

ctDNA · cfDNA 시퀀싱과 mutational signature — 종양의 과거 (smoking · BRCA · APOBEC) 를 읽고 치료 결정에 잇기.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 0. 케이스 한눈에

| 항목 | 내용 |
|---|---|
| 대상 독자 | 암유전체학자 · 임상 종양학자 · AI 엔지니어 |
| 환자 | 40대 여성, BRCA1 family history, 진행성 유방암 (stage III, ER+/PR+/HER2−) |
| 입력 | 종양 조직 WES + buffy coat (matched normal) + cfDNA panel (혈장 ~10 mL, 3개월 간격) |
| 출력 | (1) somatic variant 표 (2) HRD score · mutational signature decomposition (3) ctDNA dynamics 곡선 (4) 임상 보고서 초안 |
| 전통 방식 소요 | 조직 변이 보고 ~3주 + 영상 추적 (3개월 간격) |
| 에이전트 방식 소요 | 변이 + signature + 보고서 초안 ~4시간 (sequencing 제외, 검증 별도) |
| 사람 검증 시간 | 종양 보드 (tumor board) 30~60분, 임상의 최종 결재 |
| 핵심 도구 체인 | `BWA-mem2` → `Mutect2`·`Strelka2`·`DeepSomatic` → `VEP`·`AlphaMissense` → `SigProfilerExtractor` → `HRDetect` → LLM RAG 보고서 |

{: .important }
> 이 케이스는 [bio-fields/cancer-genomics](../bio-fields/cancer-genomics) 의 driver gene·signature·liquid biopsy
> 섹션을 **한 환자의 시간축에 끼워 실제 임상 의사결정으로 잇는** 케이스 스터디입니다. 분자 기전·약물
> 메커니즘의 상세는 그 페이지에 있으니, 여기서는 중복을 피하고 **파이프라인 · 에이전트 · 실패** 에 집중합니다.

---

## 1. 문제 정의

### 1.1 시나리오 — 한 환자의 18개월

당신은 대학병원 종양내과 임상 fellow + 같은 병원 정밀의료 센터의 의생명정보학자입니다. 환자
A씨 (43세, 여):

- **가족력**: 어머니 (유방암, 47세 발병), 이모 (난소암, 52세) → BRCA1/2 germline panel 양성 가능성 시사
- **진단**: 우측 유방 stage IIIA invasive ductal carcinoma, ER+/PR+/HER2−, Ki-67 35%
- **Germline panel**: BRCA1 c.5266dupC (p.Q1756Pfs*74) — 한국·아슈케나지 founder mutation. **HBOC 확진.**
- **1차 치료**: neoadjuvant AC-T (anthracycline + taxane) 4 cycle → 수술 (mastectomy + SLNB) → adjuvant tamoxifen
- **추적**: 종양 조직 WES (수술 시) + cfDNA panel 분기별 채혈

당신이 풀어야 할 질문 — 시간축에 따라:

| Timepoint | 임상 질문 | 게놈 분석 역할 |
|---|---|---|
| T0 (진단) | germline BRCA1 외에 somatic driver 무엇? HRD score는? | 종양 WES · HRDetect · CHORD |
| T0 | PARPi (olaparib) maintenance 적격? | BRCA1 + HRD score ≥ 42 |
| T+3개월 (수술 후 1주) | MRD 양성? — adjuvant 강도 결정 | tumor-informed ctDNA panel |
| T+6개월 | ctDNA 추세 (감소 / 증가)? | 같은 panel 재시행 |
| T+12개월 | ctDNA 재상승 — clonal 변화? 새 driver 등장? | panel + WES 재시행 |
| T+15개월 | 영상 재발 확정. 어떤 약물? signature 변화? | signature 비교 (T0 vs T15) |

이 18개월 동안의 **모든 cfDNA timepoint를 한 dashboard로** 묶고, 변화를 **임상의가 5분 안에 이해할 보고서**
로 자동 생성하는 것이 — 이 케이스의 목표입니다.

### 1.2 조직 생검의 한계

전통적 분자진단은 **수술 시 또는 진단 시 한 번** 조직 sequencing 으로 끝납니다. 한계:

- **Sampling bias** — 종양의 한 부위 (보통 ~수 mg) 만 sequencing. Intratumor heterogeneity 가
  심한 종양에서는 driver 중 일부를 놓침. TRACERx (NSCLC, multi-region) 가 보여준 — 같은 종양
  안에 *EGFR* 은 trunk (모든 region 공통), *PIK3CA*·*NF1* 은 branch (region-specific) 인 패턴.
- **반복 sampling 어려움** — 깊은 장기 (간, 췌장, 폐 깊은 곳) 의 종양은 매번 침습. 환자 위험 + 비용.
- **치료 도중 진화 추적 불가** — 종양은 chemotherapy · targeted therapy 중에도 진화 (resistance subclone).
  조직 생검으로는 6개월에 한 번도 어려움.
- **MRD 감지 불가** — 수술 후 미세 잔존 (수술 marigin 음성이라도 microscopic disease 가능) 을
  조직으로 볼 방법 없음. 결국 영상 (CT, MRI) 으로 visible mass 가 나타날 때까지 기다림.

### 1.3 Liquid biopsy 의 출현

혈액 한 tube 가 종양의 분자 스냅샷을 줍니다.

| 분석체 | 정의 | 임상 응용 |
|---|---|---|
| **cfDNA** (cell-free DNA) | 혈장에 떠다니는 짧은 (~167 bp, nucleosome-spaced) DNA fragment. 모든 사람 ↑ | 기반 |
| **ctDNA** (circulating tumor DNA) | cfDNA 중 종양 유래 fraction. 보통 cfDNA 의 0.01~10%. apoptotic·necrotic tumor cell 에서 방출 | companion Dx · MRD · monitoring · MCED |
| **CTC** (circulating tumor cell) | 혈액에 떠다니는 전체 종양 세포 (드물 — 10 mL 당 <10개) | metastasis 연구, CellSearch |
| **Exosome / EV** | 세포 분비 vesicle. RNA·protein 함유 | 연구 단계 |
| **TCR-seq from blood** | 혈액 T cell repertoire | immunotherapy biomarker |

이 케이스는 **cfDNA → ctDNA** 축에 집중합니다.

### 1.4 Mutational signature — 종양의 분자 지문

같은 SNV 라도 — **어떤 mechanism 이 그 변이를 만들었는지** 는 변이의 **3-nucleotide context** (앞·뒤
1염기 + 변이) 분포로 추정 가능합니다. 6 substitution × 16 context = **96 context bin** 의
SBS (Single Base Substitution) profile.

**COSMIC v3.4** 가 현재 표준 (80+ SBS signature). 임상적으로 의미 있는 핵심:

| Signature | 메커니즘 | 임상 함의 |
|---|---|---|
| **SBS1** | 5mC spontaneous deamination → C>T at NCG | age-clock. 의미 적음 |
| **SBS2 + SBS13** | APOBEC3A/3B cytidine deaminase. TCW context | 면역치료 (anti-PD-1) 반응 잠재 |
| **SBS3** | HRD (BRCA1/2 LOF). 분산된 C>G/T transversion + indel ID6/ID8 | **PARPi sensitivity marker** |
| **SBS4** | Tobacco smoking (BaP → BPDE). C>A at GpG | 흡연력 / 폐 전이 의심 |
| **SBS6, 15, 21, 26** | MMR deficiency (Lynch) | **anti-PD-1 (pembrolizumab) 적응** |
| **SBS7a/b/c/d** | UV (CPD) | melanoma |
| **SBS22** | Aristolochic acid (Asian herbal) | urothelial, HCC — 한국 환자에서 occasional |
| **SBS35** | Platinum chemo | post-cisplatin 종양 — 치료 흔적 |

이 환자 (BRCA1 germline) 의 종양은 **SBS3 이 우세** 일 것으로 예상. 만약 추적 중 **APOBEC (SBS2/13)** 이
새로 나타나면 — 면역치료 후보로 고려. **SBS4 (smoking)** 가 나타나면 — 폐 metastasis 의심
(폐 조직의 분자 흔적).

### 1.5 임상 의사결정에 어떻게 연결되는가

```
종양 게놈
  ├─ Driver gene → targeted therapy 후보 (OncoKB · CIViC)
  ├─ Germline pathogenic → cascade screening (가족), PARPi 적격
  ├─ HRD score / SBS3 → PARPi maintenance
  ├─ TMB · MSI · APOBEC sig → anti-PD-1 후보
  ├─ Fusion → tumor-agnostic 약물 (NTRK·RET·ALK)
  └─ ctDNA dynamics → 치료 효능 monitoring + early relapse detection
```

목표는 **이 흐름의 자동화** — 환자별로 매 timepoint 마다 위 박스가 자동으로 채워지고,
임상의는 마지막 한 페이지 보고서만 검토.

---

## 2. 데이터 · 도구

### 2.1 입력

| 자료 | 양 | 비고 |
|---|---|---|
| **종양 조직 WES** (FFPE block) | tumor 30 ng + matched normal 30 ng | 1회 (진단 시 또는 수술 시) |
| **Buffy coat WGS/WES** (matched normal) | 1 µg | germline reference + CHIP 평가용 |
| **cfDNA panel** (혈장 ~10 mL) | cfDNA ~10~30 ng | 분기별. UMI molecular barcoding. ~500~10,000x depth |
| **cfDNA low-pass WGS** (선택) | ~5~10x | fragmentomics (DELFI) 가능 |
| **samples.tsv** (메타데이터) | — | timepoint · sample type · 임상 정보 |

`samples.tsv` 예시 — **사람이 작성**:

```tsv
sample_id   patient_id  timepoint  sample_type    tumor_fraction_estimate  plasma_volume_mL  date
A001_T0_T   A001        T0         tumor_FFPE     ~0.6 (pathology est)     -                 2025-01-15
A001_N      A001        T0         buffy_coat     0                        -                 2025-01-15
A001_P_T0   A001        T0         plasma_cfDNA   unknown                  10                2025-01-20
A001_P_T3   A001        T+3mo      plasma_cfDNA   unknown                  10                2025-04-22
A001_P_T6   A001        T+6mo      plasma_cfDNA   unknown                  10                2025-07-25
A001_P_T12  A001        T+12mo     plasma_cfDNA   unknown                  10                2026-01-30
A001_P_T15  A001        T+15mo     plasma_cfDNA   unknown                  10                2026-04-28
```

### 2.2 도구 체인

| 단계 | 도구 | 비고 |
|---|---|---|
| Alignment | **BWA-mem2** or **minimap2** | bam to GRCh38 (no-alt) |
| Duplicate · UMI | **fgbio**, **picard MarkDuplicates** | UMI consensus reads |
| Somatic call (tumor-normal) | **Mutect2** (GATK), **Strelka2**, **VarScan2**, **DeepSomatic** | 합의 (consensus) |
| Tumor-only / cfDNA low-VAF | **Mutect2 tumor-only**, **SiNVICT**, **smCounter2** | UMI-aware |
| Filter | **FilterMutectCalls**, **PoN (panel of normals)** | germline + artifact 제거 |
| Annotation | **VEP**, **ANNOVAR**, **snpEff** | functional |
| Variant effect AI | **AlphaMissense**, **EVE**, **SpliceAI** | missense + splice |
| Clinical knowledge | **OncoKB**, **CIViC**, **ClinVar**, **COSMIC CGC** | actionability |
| Mutational signature | **SigProfilerExtractor**, **MutationalPatterns** (R), **deconstructSigs** | COSMIC v3.4 |
| HRD | **HRDetect** (Davies 2017), **CHORD**, **scarHRD** | PARPi 예측 |
| Copy number | **PURPLE** (Hartwig), **FACETS**, **CNVkit**, **Sequenza** | tumor purity + ploidy 통합 |
| MRD (personalized) | **Signatera** (commercial), **RaDaR**, **MAESTRO** (open) | tumor-informed |
| MRD (tumor-naive) | **CAPP-Seq**, **DELFI** (fragmentomics) | panel + ML |
| LLM RAG | local LLM (Claude · GPT-4o · Llama-3-70B) + OncoKB API | 보고서 초안 |

### 2.3 출력 구조

```
results/A001/
├── T0/
│   ├── tumor_WES/
│   │   ├── somatic_variants.vcf.gz
│   │   ├── somatic_variants_annotated.maf
│   │   ├── purity_ploidy.tsv         # PURPLE 결과
│   │   ├── signatures_sbs.tsv        # SigProfiler 96-context decomposition
│   │   ├── hrd_score.tsv             # HRDetect + LOH/TAI/LST + scarHRD
│   │   └── driver_report.tsv         # OncoKB/CIViC annotation
│   └── plasma_T0/
│       ├── cfdna_variants.vcf.gz
│       ├── cfdna_vaf_summary.tsv
│       └── chip_filtered.vcf.gz      # CHIP 변이 제거 후
├── T3/  T6/  T12/  T15/   (각 plasma timepoint, 같은 구조)
├── longitudinal/
│   ├── ctdna_dynamics.tsv            # 시간 × variant × VAF matrix
│   ├── ctdna_dynamics.pdf            # 시각화
│   ├── signature_change.tsv          # signature contribution over time
│   └── new_drivers_emerged.tsv       # T0 에 없던 변이가 T12+ 에 등장
├── REPORT_T0.md
├── REPORT_T6.md
├── REPORT_T15.md
└── tumor_board_slides/
    └── A001_T15_relapse.pdf
```

---

## 3. AI 없이 — 전통 방식

### 3.1 진단 시 (T0)

1. 수술 종양 FFPE → 병리 → 분자병리 → tumor panel sequencing (FoundationOne CDx 또는 자체 panel).
2. 결과 ~2~3주 후 PDF 보고서. 임상의가 받음.
3. 보고서에 단순 변이 표 (gene, mutation, VAF, tier I/II/III) + tier I 약물 권고.
4. Mutational signature 분석은 — **연구 (R&D) 영역**, 임상 보고서에 들어가지 않음.
5. HRD score 는 별도 검사 (Myriad myChoice CDx) 필요. 1~2주 추가.

### 3.2 추적 (T+3mo ~)

- **영상검사 (CT, MRI) 3개월 간격** 이 표준. 종양 마커 (CA15-3, CEA) 보조.
- 영상에서 **visible mass (~수 mm~수 cm)** 가 나타나야 "재발" 확정 → 그 사이 종양은
  micro-metastasis · MRD 상태로 진행 중.
- 평균적으로 영상이 잡는 재발은 **분자 재발 (ctDNA 양성) 보다 3~6개월 늦음** (TRACERx, BESPOKE,
  GALAXY 등 코호트 연구).

### 3.3 재발 시 (T+15mo)

- 영상으로 재발 확인 → 재생검 (가능하면) → tumor panel 재시행 → 새 약물 결정.
- 재생검 어려운 부위 (뼈, 폐 깊은 곳) — 첫 진단 시 변이를 그대로 사용 → 진화 무시.
- Mutational signature 변화 (resistance 약물에 의한 SBS35 platinum, APOBEC 부상) 는 거의 분석 안 됨.

### 3.4 한계 요약

- **정보가 띄엄띄엄** — 진단 시 한 점, 재발 시 한 점. 사이 12~18개월은 영상만.
- **분자 진화 가시화 못 함** — clonal sweep, resistance subclone 의 부상 시점을 놓침.
- **Signature 정보 미활용** — APOBEC 등장, smoking signature 갑작스러운 증가 같은 임상적 신호 무시.
- **MRD 감지 못 함** — 수술 후 잔존 종양 유무를 6개월~1년 뒤 영상으로 알아냄.

---

## 4. AI와 함께

### 4.1 새 패러다임 — 시간축 자동화

```
T0:  tumor WES + plasma cfDNA → 1차 baseline (driver + sig + HRD)
       ↓ (3개월마다 plasma 채혈)
T3, T6, T12, T15:  cfDNA panel → variant + VAF + sig
       ↓ (변화 자동 감지)
임상의 dashboard:
   - ctDNA VAF 추세 (mean variant VAF over time)
   - 새 driver 등장 (T0 에 없던 actionable mutation)
   - signature 변화 (APOBEC 부상, platinum SBS35)
   - 권고: 약물 후보 + clinical trial matching + 종양 보드 의제
```

### 4.2 풀 파이프라인 — mermaid

```mermaid
flowchart TD
    A[혈장 채혈 ~10 mL] --> B[cfDNA 추출 ~10 ng]
    B --> C[Library prep<br/>UMI molecular barcoding]
    C --> D[WGS ~30x 또는<br/>targeted panel ~5000x]
    D --> E[BWA-mem2 alignment]
    E --> F[Mutect2 / DeepSomatic<br/>low-VAF variant calling]
    F --> G[Annotation<br/>VEP + AlphaMissense + COSMIC]
    G --> H1[Mutational signature<br/>SigProfilerExtractor]
    G --> H2[HRD score<br/>HRDetect + CHORD]
    G --> H3[Driver gene<br/>OncoKB + CIViC]
    H1 --> I[Signature 해석<br/>SBS1 · 3 · 4 · 6 · 13]
    H2 --> J[PARPi 후보?]
    H3 --> K[표적약 후보?]
    I --> L[LLM RAG<br/>임상 보고서 초안]
    J --> L
    K --> L
    L --> M([종양 보드 · 임상의 결정])

    classDef start fill:#e3f2fd,stroke:#0d47a1,stroke-width:2px
    classDef ai fill:#fff8e1,stroke:#f57f17,stroke-width:2px
    classDef endn fill:#c8e6c9,stroke:#1b5e20,stroke-width:2px
    class A start
    class F,H1,H2,L ai
    class M endn
```

### 4.3 시간 추적 — ctDNA dynamics

이 환자 (A001) 의 실제 (가상) ctDNA tracking:

```mermaid
graph LR
    T0[T0 진단<br/>VAF 3.2%<br/>TP53 R175H + BRCA1 fs] --> T1[T+3mo 항암 후<br/>VAF 0.4%<br/>partial response]
    T1 --> T2[T+6mo<br/>VAF 0.05%<br/>MRD undetectable]
    T2 --> T3[T+12mo<br/>VAF 0.18%<br/>re-emergence — 분자 재발]
    T3 --> T4[T+15mo<br/>VAF 1.8%<br/>clinical 재발 — 영상 확정]

    style T2 fill:#c8e6c9
    style T3 fill:#fff59d
    style T4 fill:#ffcdd2
```

해석:
- T+6mo 에서 ctDNA 가 검출 한계 이하 (MRD undetectable) — **adjuvant tamoxifen 만으로 충분** 한 신호.
- T+12mo 에서 VAF 가 0.05 → 0.18% 로 상승 (3배 이상 증가) — **lead-time ~3개월** 의 분자 재발 신호.
- 같은 timepoint 에 영상 (CT) 은 정상. ctDNA 가 먼저 잡음.
- T+15mo 에 영상 확정 + ctDNA 1.8% — 임상 재발 진단. **이 시점에 약물 결정은 이미 T+12mo
  부터 종양 보드 의제로 올려두었어야 효율적.**

### 4.4 Signature deconvolution — 추가 mermaid

같은 환자에서 **timepoint 별 signature contribution 변화**:

```mermaid
flowchart LR
    subgraph T0_sig["T0 종양 WES"]
        S1a[SBS1<br/>10%]
        S3a[SBS3 HRD<br/>62%]
        S5a[SBS5 clock<br/>22%]
        SOa[기타<br/>6%]
    end
    subgraph T15_sig["T+15mo cfDNA"]
        S1b[SBS1<br/>8%]
        S3b[SBS3 HRD<br/>41%]
        S5b[SBS5 clock<br/>19%]
        S35b[SBS35 platinum<br/>14%]
        S2b[SBS2+13 APOBEC<br/>15%]
        SOb[기타<br/>3%]
    end
    T0_sig -.시간경과+치료.-> T15_sig

    style S35b fill:#ffe0b2
    style S2b fill:#fff59d
```

해석:
- T0 의 SBS3 (HRD, BRCA1-driven) 우세 → PARPi 후보 명확.
- T+15mo 에 **SBS35 (platinum chemo)** 새로 등장 (~14%) — 사용한 AC-T 의 흔적.
- **SBS2+13 (APOBEC)** ~15% — 새로운 immune-evasion 압력 + replication stress 시사. **anti-PD-1
  (pembrolizumab) 후보** 로 고려할 수 있는 신호 (TMB 와 함께 평가).
- SBS3 contribution 은 여전히 dominant — PARPi (olaparib) 적격성 유지.

### 4.5 환경 — Claude Code 한 프롬프트

```text
워크스테이션에 cfDNA / mutational signature 분석 환경 구성해 줘.

[필수]
- conda env `cfdna`: bwa-mem2, samtools, picard, fgbio (UMI), gatk4 (Mutect2),
  strelka2, vep, ensembl-vep cache (GRCh38, release 111), bcftools
- conda env `sigs`: python 3.11, sigprofilerextractor, sigprofilermatrixgenerator,
  matplotlib, pandas
- conda env `r-sigs`: R 4.4, MutationalPatterns, BSgenome.Hsapiens.UCSC.hg38, deconstructSigs
- conda env `hrd`: HRDetect (CHORDtools 또는 signature.tools.lib), scarHRD
- conda env `purple`: hmftools (PURPLE + AMBER + COBALT)
- conda env `llm`: openai-python, anthropic, langchain, chromadb (RAG용)

각 env 의 sanity check (작은 VCF 1개로 sigprofiler 1 run 등) 마지막에 보고.
```

### 4.6 풀 파이프라인 — 한 줄 위임

```text
환자 A001 의 모든 timepoint (T0 tumor WES + buffy coat + T0/T3/T6/T12/T15 plasma cfDNA)
를 받아 longitudinal 분석 + REPORT 자동 생성.

[입력]
- data/A001/raw/A001_*_R{1,2}.fastq.gz  (T0 tumor, normal, plasma × 5)
- samples.tsv  (위 형식)
- ref/GRCh38_noalt.fa  (이미 indexed)
- ref/panel_of_normals.vcf.gz  (자체 PoN, 50명 buffy coat)
- ref/cosmic_v3.4_signatures.tsv  (COSMIC)
- ref/oncokb_genes.tsv  (다운로드: OncoKB API)

[단계]
1. UMI consensus reads (fgbio CallMolecularConsensusReads → FilterConsensusReads)
   - plasma 만 적용 (UMI 있음), tumor·normal 은 standard MarkDuplicates
2. BWA-mem2 align → samtools sort → BQSR (GATK)
3. Tumor-normal somatic calling (T0):
   - Mutect2 + Strelka2 + DeepSomatic (3 caller)
   - 2/3 합의만 유지 → high-confidence somatic set
4. cfDNA tumor-only calling (T3, T6, T12, T15):
   - Mutect2 tumor-only + smCounter2 (UMI-aware)
   - panel_of_normals + gnomAD AF > 0.0001 제거
   - **T0 tumor 의 변이 set 을 prior 로 사용** — 그 변이는 lower threshold 로 호출 (VAF 0.01% 까지)
     → tumor-informed personalized panel 의 효과
5. CHIP 필터:
   - DNMT3A, TET2, ASXL1, JAK2, TP53(특정 hotspot), PPM1D, SF3B1 hotspot 의
     변이는 buffy coat 에서도 호출되면 CHIP 으로 분류 → ctDNA 표에서 제외
   - 결과를 별도 chip_filtered.vcf 로 저장 (감추지 말고 보고서에 명시)
6. VEP annotation + AlphaMissense score 합치기 (TSV merge)
7. PURPLE (tumor purity + ploidy + CN) — T0 tumor WES
8. SigProfilerExtractor:
   - T0 tumor → 96-context SBS profile → COSMIC v3.4 reference 에 deconstruct
   - 각 plasma timepoint 도 같은 방식 (단, 변이 수 < 20 이면 NA 처리)
9. HRDetect (또는 CHORD) → HRD score + classification
10. OncoKB + CIViC annotation (tier I/II/III + 약물 후보)
11. Longitudinal aggregation:
    - results/A001/longitudinal/ctdna_dynamics.tsv 작성
    - 각 timepoint × variant × VAF matrix
    - mean variant allele frequency (MVAF) per timepoint 계산
    - signature contribution over time matrix
12. LLM RAG 으로 REPORT_{timepoint}.md 작성:
    - 각 timepoint 별 1페이지 보고서
    - 변경점 (T0 대비) hyperlink 강조
    - 약물 후보 (OncoKB level 1/2/3) + 한국 보험 적용 여부
    - 임상 trial matching (clinicaltrials.gov API)
    - **모든 변이는 반드시 VCF coordinate + dbSNP ID 인용**.
      LLM hallucination 방지: 모델에게 gene symbol 만 두지 말고 "TP53 c.524G>A (p.R175H) at chr17:7675088"
      full form 만 허용.
13. T15 보고서는 종양 보드 슬라이드 (4 slide PDF) 도 함께 생성 — 변이 표 + signature 변화 + ctDNA 곡선 + 권고

[규칙]
- 단계 실패 시 멈추고 보고
- 모든 caller 의 raw VCF 는 results/A001/<timepoint>/raw/ 에 보존 (재현성)
- CHIP 으로 분류된 변이는 절대 자동으로 버리지 말 것 — chip_filtered.vcf 로 분리 + 보고서 footnote
- LLM 보고서의 모든 약물 권고에 OncoKB tier + level 명시. tier 없는 권고는 금지.
```

### 4.7 omc 모드 매핑

| omc 모드 | 어디서 | 이유 |
|---|---|---|
| `omc autopilot` | 4.5 (환경 구성) | env 망가져도 재구성만 |
| `omc team 4:executor` (variant · signature · HRD · driver) | 4.6 단계 7~10 | 각 분석이 독립, 병렬 가능 |
| `omc ralph` | 4.6 단계 12 (LLM 보고서) | hallucination 시 verify → retry. "모든 변이가 VCF 인용 있음" reviewer 명시 |
| `omc ultrawork` (병렬) | 4.6 단계 3 (3 caller 합의) | Mutect2 · Strelka2 · DeepSomatic 동시 실행 |
| 단일 Claude Code | 4.8 (사람과의 종양 보드 준비) | 임상의가 슬라이드를 보면서 대화 |

병렬 caller 합의의 예:

```bash
omc ulw \
  "Mutect2 tumor-normal pipeline for A001_T0" \
  "Strelka2 tumor-normal pipeline for A001_T0" \
  "DeepSomatic tumor-normal pipeline for A001_T0"
# 끝나면 bcftools isec 으로 2/3 합의 추출
```

### 4.8 사람의 검증 — 종양 보드 30분

에이전트가 보고서 초안을 만든 뒤, **사람이 반드시 봐야 하는 것**:

| 확인 항목 | 도구·파일 | 임상의 / bioinformatician |
|---|---|---|
| Tumor purity 가 신뢰 범위 (0.2~0.9) 인가 | PURPLE | bioinformatician |
| CHIP 변이가 올바르게 분리되었나 (DNMT3A, TET2 등) | chip_filtered.vcf | bioinformatician |
| PARPi 권고가 HRD score + BRCA1 게놈에 일치하나 | HRDetect 표 + germline 표 | 임상의 + 분자병리 |
| ctDNA VAF 곡선의 "감소" 가 진짜인가 (plasma DNA yield 변동 보정 ?) | longitudinal TSV | bioinformatician |
| 새 driver 라고 보고된 변이가 진짜 새것인가 (T0 에 미검출 = 진짜 없음 vs 검출한계 이하?) | T0 raw VCF + power calc | bioinformatician |
| 약물 권고의 OncoKB level 이 보고서와 일치하나 | OncoKB API 직접 조회 | 임상의 |
| 임상 trial 권고가 한국 (KOREA NCT) site 가 포함되나 | trial matching | 임상의 + coordinator |

가장 중요한 줄: **"새로 등장한 driver" 가 진짜 새것인지 vs 검출 한계 (LoD) 이하였는지** 의 구분.
T0 plasma 에서 depth 가 부족해서 못 봤을 수 있음 → LoD 계산 (Poisson) 필요.

### 4.9 후속 — 같은 데이터로 다른 질문

ctDNA dynamics 가 나오면 추가 요청들:

> 이 환자의 T0 tumor 변이 중 어떤 것이 T15 plasma 에서 사라지고 어떤 것이 유지되는지
> sankey diagram 으로 보여 줘. clonal sweep 패턴 있는지.

> T15 에 등장한 새 driver 중 actionable 인 것 (OncoKB level 1/2) 만 골라서 한국 임상시험
> (KOREA NCT) 검색 결과 표로.

> 같은 병원 다른 BRCA1 carrier 환자 50명의 ctDNA dynamics 와 비교해서 이 환자가 outlier 인가?
> (cohort percentile)

> 이 보고서를 환자 본인 (의학 비전공) 이 이해할 수준의 한국어 letter 로 다시 작성. 약물명은
> 한글로, 통계 수치는 비유 (예: 0.18% 는 "10000명 중 18명") 로.

---

## 5. 실패 모드

### 5.1 Low VAF false positive — 잡음 vs 진짜

**증상**: cfDNA panel 에서 VAF 0.1% 변이를 보고했는데, 같은 plasma 다시 sequencing 하면
재현 안 됨.

**원인**:
- Sequencing error rate (Illumina ~0.1% per base) 와 보고된 VAF 가 같은 수준 → 구분 불가.
- PCR + library prep 에서 error 추가.
- Bait capture 에서 strand bias.

**회복**:
```text
> 해당 변이의 raw read level 확인:
> 1) forward / reverse strand 양쪽에서 모두 호출되는가 (strand bias)
> 2) read position 분포가 read end 쪽으로 쏠려있는가 (sequencing error)
> 3) UMI consensus family size 가 ≥ 2 인가 (single-molecule artifact 제외)
> 4) 같은 plasma 의 technical replicate 가 있다면 재현되는가
> 4개 조건 모두 통과한 변이만 보고서에 유지.
```

**방지**: UMI duplex sequencing + smCounter2 / VARDICT-UMI 같은 UMI-aware caller 필수. Single-strand
support (only forward 또는 only reverse) 인 변이 자동 제외.

{: .warning }
> **VAF 0.1% 이하 변이를 single caller 로 보고하면 위양성 비율 50% 이상**. 임상 결정에 쓰지 말 것.
> personalized panel (tumor-informed) 이거나 UMI duplex 가 아니라면 LoD = 0.5% 정도로 보수적 cutoff.

### 5.2 Clonal Hematopoiesis (CHIP) — 혈액 세포 변이가 종양처럼 보임

**증상**: plasma cfDNA 에서 *TP53* R175H 호출 → 종양 재발인 줄 알았는데, 같은 환자 buffy coat
에도 같은 변이 존재.

**원인**: 나이가 많은 환자 (60대+) 의 ~10~20% 가 CHIP 보유. 가장 흔한 CHIP gene:
- **DNMT3A** (45%) — R882H/C hotspot
- **TET2** (20%) — truncating 다수
- **ASXL1** (10%) — truncating
- **JAK2** V617F
- **TP53** (소수, 특히 항암 치료 후 — therapy-related CHIP)
- **PPM1D, SF3B1, SRSF2**

이 변이들은 myeloid lineage HSC 에서 발생, cfDNA 의 일부로 혈장에 등장. 종양 변이로 오해.

**회복**:
```text
> 모든 plasma 변이를 같은 환자 buffy coat 의 변이 list 와 cross-match. buffy coat 에서 VAF ≥ 1%
> 로 검출되면 CHIP 후보 → chip_filtered.vcf 로 분리. tumor 조직의 같은 변이 존재 여부도 함께
> 표시 (tumor + buffy 양쪽 → 진성 germline / tumor + plasma only → somatic / buffy + plasma only → CHIP).
```

**방지**: **모든 cfDNA 검사는 matched buffy coat (또는 white blood cell) 와 함께** sequencing.
이것 없으면 CHIP 구분 불가능 — false positive 종양 보고.

{: .warning }
> CHIP 변이를 종양 재발로 오해 → 불필요한 chemotherapy / biopsy. 또는 CHIP 자체가 hematologic
> malignancy 위험 (~1%/year, AML/MDS 진행) → 별도 hematology 의뢰 필요.

### 5.3 Sequencing depth 부족 — 통계 한계

**증상**: WGS 30x cfDNA 에서 VAF 0.1% 변이를 거의 못 잡음.

**원인 — 단순한 Poisson**:
- VAF 0.1% × depth 30x = 평균 0.03 reads 가 변이 보유 → 대부분 0 reads.
- LoD 95% confidence 잡으려면 variant 지원 reads ≥ 3 필요 → depth ≥ 3000x 필요 (그 자리 mutant fraction 의 ~100배).

**권장 depth (target VAF 별)**:

| Target LoD (VAF) | 필요 depth | 비용·기술 |
|---|---|---|
| 1% | ~300x | WGS 30x 로는 부족, panel 권장 |
| 0.5% | ~600x | 표준 cfDNA panel |
| 0.1% | ~3,000x | UMI consensus + panel |
| 0.01% | ~30,000~100,000x | personalized panel (Signatera, RaDaR, MAESTRO) |

**회복**:
```text
> 각 변이의 LoD 를 그 자리 depth 로 계산 (Poisson, 95% CI) 해서 보고서 표에 추가.
> LoD 보다 낮은 VAF 의 변이는 "marginal — 재시행 권고" 로 표시.
> "T0 에 없던 새 driver" 라고 분류하기 전에 — T0 plasma 의 그 자리 depth 가 충분했는지 확인.
> 깊이 부족이면 "변경 미확정 (T0 검출 한계 이하)" 으로.
```

### 5.4 Bait bias / Panel design 한계

**증상**: 종양 조직 WES 에서 호출된 *BRCA1* exon 11 변이가 plasma panel 에서 안 잡힘.

**원인**: cfDNA panel 의 bait 가 *BRCA1* exon 11 (가장 큰 exon, ~3.4 kb) 의 일부만 cover. 또는
GC-rich 영역에서 capture 효율 저하.

**회복**:
```text
> 각 panel 의 bait BED 파일과 T0 tumor 변이 list 를 intersection 해서 "panel 에서 추적 불가능"
> 변이를 명시. tumor-informed panel 을 별도 design 할 가치 있는 변이 (driver/HRD) 인 경우 표시.
```

**방지**: tumor-informed personalized panel (Signatera 등) 은 T0 tumor 변이를 직접 bait 로 합성 →
이 문제 자동 해결. 일반 panel 은 한계 인정.

### 5.5 Mutational signature 의 cosine similarity 함정

**증상**: SigProfiler 가 SBS3 (HRD) 와 SBS8 (origin unknown, BRCA-like) 둘 다 contribute 한다고
보고. 어떤 게 진짜?

**원인**: COSMIC SBS3 와 SBS8 의 cosine similarity 가 ~0.85. 변이 수가 적으면 두 signature 의
구분이 통계적으로 어려움.

**회복**:
```text
> 변이 수 < 100 인 sample 의 signature decomposition 은 bootstrap (n=1000) 으로 confidence
> interval 계산. CI 가 (0, 60%) 처럼 넓으면 "signature 부재 확정 불가" 로 표시.
> SBS3 contribution 의 lower CI 가 0 이면 HRD 확진 marker 로 쓰지 말고 — HRDetect (genome-wide
> proxy) 결과를 우선.
```

**방지**: Signature decomposition 만으로 HRD 판정하지 말고 — HRDetect/CHORD (LOH + TAI + LST + indel
ID6/8 + SV) 같은 multi-feature classifier 와 합의해서 판정.

### 5.6 Signature extraction 의 N choice — over/under-fitting

**증상**: SigProfilerExtractor 가 "이 cohort 에 6 signature 가 있다" 라고 보고했지만, 다른 N
(예: N=4, 8) 로 다시 돌리면 매우 다른 결과.

**원인**: NMF (non-negative matrix factorization) 는 rank N 을 사람이 정함. 잘못 정하면 — signal 놓침
(N 너무 작음) 또는 noise 를 signature 로 등록 (N 너무 큼).

**회복**:
- SigProfiler 의 기본 stability + reconstruction error 두 metric 모두 사용 → optimal N 선택.
- 추가로 cosine similarity 가 COSMIC reference 와 ≥ 0.9 인 signature 만 신뢰.
- 임상 보고서는 **de novo signature 가 아니라 COSMIC 에 매칭된 known signature** 로만 보고.

### 5.7 HRD score threshold 의 임의성

**증상**: 환자의 HRD score = 38 (Myriad cutoff 42 미만) — PARPi 적격이 아니라고 분류. 그런데
같은 환자가 BRCA1 germline pathogenic LOF + SBS3 high — 실제로는 PARPi 반응 가능성 높음.

**원인**: HRD score cutoff 42 는 Myriad 의 myChoice trial 에서 정한 ROC-optimal 값. 다른 cohort
에서는 다른 cutoff 가 더 적절. BRCA1/2 LOF 자체가 강력한 HRD 신호 — 점수 무관 PARPi 적격.

**회복**:
```text
> HRD 분류는 단일 score 가 아니라 다음 5개 신호의 합으로:
>   1) BRCA1/2 germline pathogenic LOF
>   2) BRCA1/2 somatic biallelic LOF (mutation + LOH)
>   3) Other HR gene (PALB2, RAD51C/D, BARD1) biallelic LOF
>   4) HRD score (Myriad myChoice 또는 scarHRD ≥ 42)
>   5) SBS3 contribution (HRDetect ≥ 0.7)
> 1, 2, 3 중 하나라도 만족하면 PARPi 적격으로 분류. 4, 5 는 mutation-negative 환자에서만 결정적.
```

### 5.8 Tumor fraction 이 너무 낮으면 signature 추출 불가

**증상**: T+3mo plasma 에서 변이 12개만 호출 → signature decomposition 결과가 noise.

**원인**: 변이 수 < 50 (혹은 < 20) 에서는 96-context profile 이 매우 sparse → NMF 가 의미 있는
signature 분리 못 함.

**회복**:
```text
> 변이 수 < 50 인 timepoint 의 signature 분석은 SKIP. "signature 변화 추적" 표에서 NA 로 표시.
> 대신 tumor-informed panel (T0 tumor 변이 set 의 VAF 합) 으로 tumor fraction 만 추정.
```

**방지**: signature 분석은 T0 (tumor WES 변이 다수) 와 재발 시 (T15) 의 매우 변이 많은 timepoint
에만 의미. 중간 plasma 는 tumor fraction monitoring 에 집중.

### 5.9 LLM 의 hallucination — 보고서 변이 호명 오류

**증상**: LLM 보고서에 "환자는 *ATM* p.R3008H 보유, ATM kinase 결손 → 추가 PARPi sensitivity 가능"
라고 적힘. 그런데 실제 VCF 에는 *ATM* 변이 없음. LLM 이 *ATR* 와 *ATM* 을 헷갈리고 다른 환자
보고서를 generation 함.

**원인**: LLM context window 안의 다른 환자 정보, 또는 학습 데이터의 흔한 BRCA-pathway 변이가
hallucinate 됨.

**회복**:
```text
> LLM 보고서 generation 의 system prompt 에:
>   "모든 gene/mutation 언급은 반드시 input VCF 또는 OncoKB annotation 에 존재해야 한다.
>    없으면 보고서에서 제외. 유추하지 마라."
> 후처리: 생성된 보고서의 모든 gene symbol 을 추출 → 실제 VCF gene list 와 cross-check →
> 불일치 발견 시 재생성.
```

**방지**: LLM 출력에 모든 변이가 **VCF coordinate + dbSNP/COSMIC ID + AlphaMissense score**
full form 으로 인용되도록 강제. Gene symbol 단독 권고는 금지. Reviewer (omc ralph) 가
"모든 약물 권고에 OncoKB tier 있음" 명시.

{: .warning }
> 임상 보고서의 LLM hallucination 은 **잘못된 약물 처방 → 환자 위해**. RAG + 후처리 검증
> 양쪽 모두 필수. 단일 LLM call 의 결과를 직접 보고서로 쓰지 말 것.

### 5.10 Resistance subclone 미검출 — minor subclone

**증상**: T+15mo 영상 재발 + ctDNA panel 결과 driver 변화 없음 (T0 변이 그대로). 그러나 1차 약물
(tamoxifen + olaparib) 이 무효. 새 약물 결정 어려움.

**원인 후보**:
- *ESR1* ligand-binding domain mutation (Y537S, D538G — tamoxifen resistance) 이 minor subclone
  (VAF < 0.05%) 으로 존재. panel depth 부족으로 못 잡음.
- 비유전적 resistance (epigenetic, lineage switching, drug-tolerant persister).

**회복**:
```text
> T+15mo plasma 를 ultra-deep targeted panel (ESR1 LBD, PIK3CA, AKT1, ERBB2 등 endocrine
> resistance hotspot 만 ~30,000x) 로 재시행. ddPCR (digital PCR) 로 ESR1 hotspot 만 확인하는
> 옵션도. cfDNA RNA (ctRNA) 분석 — splicing isoform 변화 검출.
```

**방지**: resistance 의심 timepoint 에는 일반 panel 외에 **resistance-targeted ultra-deep panel**
필수. ESR1·EGFR T790M·ABL T315I 같은 well-known resistance hotspot 은 별도 ddPCR.

### 5.11 한국 환자 — 동아시아 BRCA founder mutation 특이성

**증상**: panel 에서 *BRCA1* c.5266dupC (p.Q1756Pfs*74) 가 "rare variant" 로 표시 → annotation
파이프라인이 한국·아슈케나지 founder mutation 이라는 점을 알리지 못 함.

**한국 BRCA1/2 founder mutation** (Park et al., 한국유방암학회 등록사업):
- *BRCA1* c.5266dupC (p.Q1756Pfs*74) — 한국·아슈케나지 공통, HBOC family 의 ~20%
- *BRCA1* c.390C>A (p.Y130*)
- *BRCA1* p.S1521* (한국 특이)
- *BRCA2* c.7480C>T (p.R2494*)
- *BRCA2* c.9117G>A (splice)
- *BRCA2* p.K3239fs (한국 특이)

**회복**:
```text
> Annotation 단계에 한국 founder mutation DB (KOMERI, 서울대병원 BRCA registry 등) 추가.
> 보고서에 founder mutation 일치 시 — "한국 HBOC 가족력 의심, cascade screening 권고"
> 자동 코멘트 + 가족 cascade 가이드 (어머니·자매·딸 검사).
```

**방지**: 한국 환자 처리 시 — gnomAD AF 만 보지 말고, KoVariome / KOMERI / 서울대 BRCA registry
같은 한국 ethnic-specific DB cross-reference 필수. 동아시아 EGFR exon 19 deletion frequency, *MET*
exon 14 skip, *ALK* fusion 빈도 차이도 동일하게 적용.

### 5.12 회복 패턴의 일반 원칙

| 상황 | 패턴 |
|---|---|
| Low VAF 의심 | UMI duplex + 2개 이상 caller 합의 + technical replicate |
| CHIP 의심 | matched buffy coat 필수 cross-match |
| Signature 불안정 | 변이 수 + bootstrap CI + multi-feature classifier 합의 |
| 약물 권고 | OncoKB tier 명시 + RAG 인용 + 종양 보드 검토 |
| 한국 환자 | KOMERI / 서울대 / 삼성서울 cohort DB cross-ref |
| 결과 안 맞음 | 검출 한계 (LoD) 계산 먼저 — 진짜 변경 vs 통계 한계 |

---

## 6. 약물·임상시험 — 권고 표 (이 환자 기준)

```
환자 A001 — BRCA1 c.5266dupC germline + HRD high + SBS3 dominant + T15 APOBEC 부상
```

| 약물 | 표적·메커니즘 | OncoKB tier | 한국 보험 | 적용 timepoint |
|---|---|---|---|---|
| **Olaparib** (Lynparza) | PARP1/2 inhibitor, synthetic lethal with BRCA LOF | Level 1 | 일부 적응 (난소·BRCA-mut breast) | T+3mo maintenance, T+15mo 재고려 |
| **Talazoparib** (Talzenna) | PARP1/2 (강력 DNA-trapping) | Level 1 | 일부 | T+15mo (olaparib 진행 시) |
| **Niraparib** (Zejula) | PARP1/2, BRCA-mut + HRD | Level 1 | 일부 | maintenance |
| **Pembrolizumab** | anti-PD-1 | Level 1 (TMB-high 또는 MSI-H), Level 3 (APOBEC sig) | TMB-H 일부 적응 | T+15mo — TMB 평가 후 |
| **Atezolizumab** | anti-PD-L1 | Level 1 (PD-L1+ TNBC), Level 2 (TMB) | 일부 | T+15mo 옵션 |
| **Sacituzumab govitecan** (Trodelvy) | Trop-2 ADC | Level 1 (TNBC, HR+/HER2− post-CDK4/6) | 일부 | T+15mo 후속 |
| **CDK4/6 inhibitor + tamoxifen** | palbociclib·ribociclib·abemaciclib | Level 1 (HR+/HER2−) | 모두 적응 | T+15mo HR+ 유지면 |
| **Alpelisib** | PI3Kα inhibitor (PIK3CA mut) | Level 1 (PIK3CA mut HR+) | 일부 | PIK3CA 등장 시 |

**임상시험 매칭** (clinicaltrials.gov / KOREA NCT 자동 조회):
- KOREA-CDK46-001 (서울대) — HR+/HER2− post-PARPi
- K-MASTER-12 (국립암센터) — APOBEC-high TNBC anti-PD-1
- BRCA-PROSPECT (삼성서울) — BRCA-mut metastatic, PARP + ATR combo

**참고 임상 연구**:
- **SOLO-1, SOLO-2, OlympiAD, POLO** — olaparib BRCA-mut 적응 expansion
- **EMBRACA** — talazoparib germline BRCA breast
- **BESPOKE, GALAXY** — colorectal MRD by Signatera, ctDNA-guided adjuvant
- **PATHFINDER** — GRAIL Galleri multi-cancer early detection (Klein 2023 *Lancet*)
- **Helleday lab** — BRCA-signature 정립 (Davies 2017 *Nat Med* HRDetect)
- **TRACERx** — Swanton lab, multi-region NSCLC + ctDNA lead-time
- **PCAWG** — Nature 2020, signature catalog 표준화

---

## 7. 한국 자원

- **국립암센터 cfDNA bank** — multi-cancer cohort, 연구자 제공
- **서울대학교병원 K-MASTER 코어** — 약 1만 환자 panel + cohort
- **삼성서울병원 cancer panel** (SMC-CGT, 종양유전체검사) — ~500 gene panel
- **세브란스 ctDNA 코호트** — 폐·유방·대장 longitudinal cfDNA
- **KOMERI** — 한국임상의학연구소, 분자진단 panel
- **KoVariome** (KBDS) — 한국인 reference variome (~3,000명 WGS) — gnomAD 보완용
- **K-MASTER** — 한국형 cancer precision medicine matching, KRAS·EGFR·BRCA 등 driver-약물 trial 연결
- **한국유방암학회 BRCA registry** — founder mutation 빈도 + 가족력 cascade
- **국립암센터 분자병리실** — companion Dx 인증 panel 운영

---

## 마치며 — 이 케이스의 본질

**위임 가능한 것** (글루 코드):
- alignment · variant calling · annotation · signature decomposition · CHIP filter · HRD score 계산 ·
  longitudinal aggregation · 보고서 초안 · 임상시험 매칭

**위임 못 하는 것** (임상 + 분자):
- 종양 보드 결정 — 약물 우선순위, 환자 의사 반영
- CHIP / germline / somatic 구분의 마지막 판단 — 가족 검사 필요성
- 영상 + 분자 + 환자 증상의 통합 판단
- 임상시험 등록 적격성 (performance status, comorbidity)
- 환자 commun­ication — 분자 결과의 의미를 환자 수준 언어로

전통 방식은 진단 시 한 점 + 영상 추적. AI 파이프라인은 — **시간축 위에 변이 · signature · ctDNA
fraction 의 dashboard** 를 유지합니다. 종양의 진화를 **3개월 단위로 추적** 하고, **분자 재발을 영상보다
3~6개월 먼저** 잡습니다. 그러나 — 마지막 결정은 여전히 사람. 종양 보드, 환자, 가족, 보험.

---

## 다음

→ [Bridge 인덱스](./) — 다른 케이스로 이동

## 참고

- [bio-fields/cancer-genomics](../bio-fields/cancer-genomics) — driver gene · signature · liquid biopsy · 치료 메커니즘 상세
- [bio-fields/genomics](../bio-fields/genomics) — variant calling 기초
- [for-bio/bio-ai-models](../for-bio/bio-ai-models) — AlphaMissense, DELFI 등 모델 카탈로그
- [for-bio/agents-mcp](../for-bio/agents-mcp) — omc 모드 정식 소개
- **HRDetect** — [Davies et al. 2017, *Nature Medicine*](https://www.nature.com/articles/nm.4292)
- **CHORD** — [Nguyen et al. 2020, *Nature Communications*](https://www.nature.com/articles/s41467-020-19406-4)
- **SigProfilerExtractor** — [Islam et al. 2022, *Cell Genomics*](https://www.cell.com/cell-genomics/fulltext/S2666-979X(22)00124-9) · [GitHub](https://github.com/AlexandrovLab/SigProfilerExtractor)
- **MutationalPatterns** (R) — [Manders et al. 2022, *BMC Genomics*](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-022-08357-3)
- **deconstructSigs** — [Rosenthal et al. 2016, *Genome Biology*](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0893-4)
- **MAESTRO** (open MRD) — [Parsons et al. 2024, *Nature Medicine*](https://www.nature.com/articles/s41591-024-02838-6)
- **DELFI (fragmentomics)** — [Cristiano et al. 2019, *Nature*](https://www.nature.com/articles/s41586-019-1272-6)
- **GRAIL Galleri / PATHFINDER** — [Klein et al. 2023, *Lancet*](https://www.thelancet.com/journals/lancet/article/PIIS0140-6736(23)01700-2)
- **AlphaMissense** — [Cheng et al. 2023, *Science*](https://www.science.org/doi/10.1126/science.adg7492)
- **COSMIC Mutational Signatures v3.4** — [cancer.sanger.ac.uk/signatures](https://cancer.sanger.ac.uk/signatures/)
- **OncoKB** — [oncokb.org](https://www.oncokb.org/)
- **CIViC** — [civicdb.org](https://civicdb.org/)
- **PURPLE / HMF tools** — [github.com/hartwigmedical/hmftools](https://github.com/hartwigmedical/hmftools)
- **DeepSomatic** — [Google Health Genomics](https://github.com/google/deepvariant) (DeepVariant family)
- **TRACERx** — [Jamal-Hanjani et al. 2017, *NEJM*](https://www.nejm.org/doi/full/10.1056/NEJMoa1616288)
- **BESPOKE / GALAXY** — Natera Signatera colorectal MRD trials
- **PCAWG** — [Nature 2020 collection](https://www.nature.com/collections/pcawg)
