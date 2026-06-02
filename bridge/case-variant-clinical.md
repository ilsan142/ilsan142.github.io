---
title: Case C. Variant → 임상 해석
parent: Bridge 케이스 스터디
nav_order: 3
---

# Case C. Variant → 임상 해석 (Trio WES)
{: .no_toc }

Trio WES 시퀀싱부터 ACMG/AMP 분류·임상 보고서 초안까지 — AI 도구가 어디까지
자동화하고, 사람 임상의가 어디서 결정 책임을 지는지.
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
| 대상 독자 | 임상 유전상담사 · 의생명정보학자 · AI 엔지니어 |
| 입력 | Trio WES FASTQ (proband + 부 + 모, ~30x, paired-end) + HPO 표현형 |
| 출력 | ACMG/AMP 5-tier 분류된 후보 변이 목록 + 임상 보고서 초안 (PDF) |
| 전통 방식 소요 | 2~3주 (도구 트러블 + curation + 보고서 포함) |
| 에이전트 방식 소요 | 1~2일 (GPU/CPU 대기 시간 포함) |
| 사람 검증 시간 | 4~8시간 (변이 큐레이션 · 표현형 매칭 검증 · 보고서 임상의 검수) |
| 핵심 도구 체인 | `bwa-mem2` → `GATK4` / `DeepVariant` → `VEP` + `AlphaMissense` + `SpliceAI` → `Exomiser` → LLM RAG |

{: .important }
> 이 케이스의 본질은 **자동화가 아니라 책임 분리** 입니다. 변이 호출·annotation·표현형
> 매칭까지는 자동화 비중을 90% 까지 올릴 수 있으나, **ACMG/AMP 최종 분류와 임상
> 보고서의 진단적 결론** 은 면허를 가진 임상의·임상유전 전문가의 서명 책임입니다.

---

## 1. 문제 정의

### 시나리오

당신은 3차 의료기관 의학유전학 클리닉의 임상유전상담사 + 의생명정보학자입니다.
지난주 외래에서 다음 환아가 의뢰되었습니다.

> **환자**: 3세 남아, 발달지연 + 경련 + 안면 dysmorphism <br>
> **가족력**: 부모 정상, 형제 없음 <br>
> **현재 검사**: 발달평가 정상 이하, EEG 비정상, MRI 미세이상,
> Fragile-X / chromosomal microarray 정상 <br>
> **임상의 결정**: Trio WES (Whole Exome Sequencing) → 4주 내 보고

표현형은 HPO (Human Phenotype Ontology) 로 다음과 같이 코드화 되어 있습니다.

| HPO ID | 표현형 | 한국어 |
|---|---|---|
| HP:0001263 | Global developmental delay | 전반적 발달지연 |
| HP:0001250 | Seizure | 경련 |
| HP:0000316 | Hypertelorism | 양안 격리증 |
| HP:0002808 | Kyphosis | 척추후만증 |

### 의학적 의미

발달지연 + 경련 + 다중 dysmorphic feature 의 조합은 단일 유전자 증후군 (monogenic
syndrome) 의 전형 — Coffin-Siris, Kabuki, Cornelia de Lange, Pitt-Hopkins,
ARID1B/A 관련 등이 감별진단에 들어갑니다.

핵심 질문 3가지:

1. **De novo 단일 변이** 가 있는가? (부모 정상이므로 가장 흔한 패턴)
2. **Compound heterozygous** 가 있는가? (각 부모로부터 한 alleles, 자녀에서 둘 다)
3. **Homozygous recessive** 가 있는가? (consanguinity 가능성 — 가족력 재확인)

답을 4주 안에 내고, **ACMG/AMP 가이드라인** ([Richards et al. 2015](https://www.nature.com/articles/gim201530))
에 따라 **Pathogenic / Likely Pathogenic / VUS / Likely Benign / Benign** 5-tier 로
분류한 보고서를 임상의에게 넘겨야 합니다.

당신의 진짜 고민:
- GATK4 best practice 가 매년 바뀜 — 어느 버전을 따라야 하나
- VEP cache 가 12 GB — 다운로드 자주 끊김
- ClinVar/gnomAD 매번 직접 join 하느라 한나절
- HPO 표현형으로 유전자 우선순위 매기는 도구가 여럿 (Phen2Gene, Exomiser, AMELIE)
- 보고서 양식이 기관마다 다름 — 매번 워드 템플릿 손으로 수정

---

## 2. 데이터 · 도구

### 입력

| 파일 | 출처 | 크기 |
|---|---|---|
| `proband_R1/R2.fastq.gz` | 시퀀싱 센터 (Illumina NovaSeq, 150 bp PE) | ~100 GB |
| `father_R1/R2.fastq.gz` | 시퀀싱 센터 | ~80 GB |
| `mother_R1/R2.fastq.gz` | 시퀀싱 센터 | ~80 GB |
| `GRCh38.p14.fa` + index | NCBI / GENCODE | 3 GB |
| `Twist_Exome_2.0_targets.bed` | 캡쳐 키트 vendor | 2 MB |
| `gnomAD v4 (exome)` VCF | gnomad.broadinstitute.org | 60 GB |
| `ClinVar 2025-XX` VCF | NCBI | 200 MB |
| `OMIM gene-phenotype map` | omim.org (라이선스 필요) | 5 MB |
| `HPO obo + annotations` | human-phenotype-ontology.org | 50 MB |
| `phenotypes.hpo` (사람 작성) | 본인 + 임상의 | 1 KB |

`phenotypes.hpo` — 임상의 또는 유전상담사가 직접 작성:

```
# proband HPO terms (확정된 것만)
HP:0001263  # Global developmental delay
HP:0001250  # Seizure
HP:0000316  # Hypertelorism
HP:0002808  # Kyphosis
```

`pedigree.ped` — 가족 관계 (반드시 사람이 검증):

```
# Family_ID  Sample_ID  Father_ID  Mother_ID  Sex  Affected
FAM001       proband    father     mother     1    2
FAM001       father     0          0          1    1
FAM001       mother     0          0          2    1
```

(Sex: 1=남, 2=여 / Affected: 1=정상, 2=발현)

### 도구 체인

```
FASTQ (Trio)
    ↓
bwa-mem2 / GATK4 BQSR        (정렬 + 품질 보정)
    ↓
GATK4 HaplotypeCaller (GVCF) ─┐
또는 DeepVariant              ├── Joint genotyping (GLnexus / GATK GenomicsDBImport)
                              ┘
    ↓
Trio VCF
    ↓
VEP (Ensembl)                (transcript consequence)
    ↓
AlphaMissense + SpliceAI      (missense / splicing pathogenicity)
    ↓
bcftools / vcfanno            (gnomAD AF, ClinVar)
    ↓
Filter: AF<0.001 + 단백질 변경 + (de novo | comp het | hom)
    ↓
Exomiser (HPO + PHIVE + Phen2Gene)   (표현형 기반 유전자 우선순위)
    ↓
ACMG/AMP 자동 분류 (InterVar / Franklin / Varsome API)
    ↓
LLM RAG → 임상 보고서 초안
    ↓
임상의 검증 + 서명
```

### 출력 구조 (목표)

```
results/FAM001/
├── alignment/
│   ├── proband.cram + .crai
│   ├── father.cram + .crai
│   └── mother.cram + .crai
├── vcf/
│   ├── trio.joint.vcf.gz
│   ├── trio.joint.filtered.vcf.gz       # PASS only
│   └── trio.annotated.vcf.gz            # VEP + AlphaMissense + SpliceAI
├── candidates/
│   ├── denovo.tsv                       # 부모에 없는 새 변이
│   ├── comphet.tsv                      # compound heterozygous 후보
│   ├── homozygous.tsv
│   └── ranked.tsv                       # Exomiser 종합 순위
├── qc/
│   ├── multiqc_report.html
│   ├── mendelian_violation_rate.txt
│   ├── coverage_per_sample.pdf
│   └── inbreeding_F.txt
├── acmg/
│   ├── classification.tsv               # 각 후보 변이의 PVS1, PS1, PM2, ... evidence
│   └── tier_summary.txt
├── report/
│   ├── REPORT.md                        # 초안
│   ├── REPORT.pdf
│   └── REPORT_for_clinician_review.docx
└── audit/
    ├── tool_versions.txt
    ├── reference_md5.txt
    └── pipeline_log.txt
```

---

## 3. AI 없이 — 전통적 방식 (2~3주 로그)

### Day 1 — 환경 구성 트러블

```bash
conda create -n trio_wes python=3.11 -y
conda activate trio_wes
conda install -c bioconda bwa-mem2 samtools bcftools gatk4 vep -y
# → libcrypt 충돌. mamba 로 재시도.
mamba install -c bioconda gatk4=4.5.0.0 -y
# GATK 가 OpenJDK 17 필요. java -version 확인 → 11. 컨테이너 모드로 전환.

# DeepVariant 는 docker only
docker pull google/deepvariant:1.6.1

# VEP cache 다운로드 (12 GB) — 다음 날 아침까지 wget
mkdir -p ~/vep_cache
cd ~/vep_cache
wget https://ftp.ensembl.org/pub/release-110/variation/indexed_vep_cache/homo_sapiens_vep_110_GRCh38.tar.gz
tar xzf homo_sapiens_vep_110_GRCh38.tar.gz
# 다운로드 도중 두 번 끊김. resume 옵션 다시.
```

### Day 2~3 — Alignment + BQSR

```bash
# 정렬 (proband 만 보여줌, 부모 동일)
bwa-mem2 mem -t 32 -R "@RG\tID:proband\tSM:proband\tPL:ILLUMINA\tLB:lib1" \
  GRCh38.p14.fa proband_R1.fastq.gz proband_R2.fastq.gz \
  | samtools sort -@ 8 -o proband.sorted.bam -
samtools index proband.sorted.bam
# 4시간 / 샘플 × 3 = 12시간 (CPU 32코어)

# Duplicate marking
gatk MarkDuplicates -I proband.sorted.bam -O proband.dedup.bam \
  -M proband.metrics.txt
# 1시간

# BQSR — known sites VCF 필요 (dbSNP, Mills, 1000G indels)
# 이 파일들 다 다운로드 + tabix index — 또 반나절
gatk BaseRecalibrator -I proband.dedup.bam -R GRCh38.p14.fa \
  --known-sites dbsnp_146.hg38.vcf.gz \
  --known-sites Mills_and_1000G_gold_standard.indels.hg38.vcf.gz \
  -O proband.recal.table
gatk ApplyBQSR -I proband.dedup.bam -R GRCh38.p14.fa \
  --bqsr-recal-file proband.recal.table \
  -O proband.bqsr.bam
# 추가 3시간 × 3 = 9시간
```

### Day 4 — Variant calling

```bash
# HaplotypeCaller in GVCF mode (각 샘플)
for s in proband father mother; do
  gatk HaplotypeCaller -R GRCh38.p14.fa -I ${s}.bqsr.bam \
    -O ${s}.g.vcf.gz --emit-ref-confidence GVCF \
    -L Twist_Exome_2.0_targets.bed
done
# 6시간 × 3

# Joint genotyping
gatk GenomicsDBImport \
  -V proband.g.vcf.gz -V father.g.vcf.gz -V mother.g.vcf.gz \
  --genomicsdb-workspace-path trio_db \
  -L Twist_Exome_2.0_targets.bed
gatk GenotypeGVCFs -R GRCh38.p14.fa -V gendb://trio_db -O trio.joint.vcf.gz
# 2시간
```

### Day 5 — VQSR (또는 hard filter)

```bash
# VQSR — exome 은 SNP 만 가능 (indel 학습 데이터 부족)
gatk VariantRecalibrator -V trio.joint.vcf.gz \
  --resource:hapmap,known=false,training=true,truth=true,prior=15.0 hapmap_3.3.hg38.vcf.gz \
  --resource:omni,known=false,training=true,truth=false,prior=12.0 1000G_omni2.5.hg38.vcf.gz \
  --resource:1000G,known=false,training=true,truth=false,prior=10.0 1000G_phase1.snps.high_confidence.hg38.vcf.gz \
  --resource:dbsnp,known=true,training=false,truth=false,prior=7.0 dbsnp_146.hg38.vcf.gz \
  -an QD -an MQ -an MQRankSum -an ReadPosRankSum -an FS -an SOR \
  -mode SNP -O recal.SNP.recal --tranches-file recal.SNP.tranches
# 또 한나절. exome 의 경우 학습 변이 수 부족으로 실패 가능 — hard filter 로 우회.

gatk ApplyVQSR -V trio.joint.vcf.gz --recal-file recal.SNP.recal \
  --tranches-file recal.SNP.tranches -mode SNP \
  --truth-sensitivity-filter-level 99.7 -O trio.joint.filtered.vcf.gz
```

### Day 6 — VEP annotation

```bash
vep --offline --cache --dir_cache ~/vep_cache \
    --assembly GRCh38 --everything --vcf \
    --plugin AlphaMissense,file=AlphaMissense_hg38.tsv.gz \
    --plugin SpliceAI,snv=spliceai_scores.raw.snv.hg38.vcf.gz,indel=spliceai_scores.raw.indel.hg38.vcf.gz \
    -i trio.joint.filtered.vcf.gz \
    -o trio.annotated.vcf.gz --compress_output bgzip
# plugin 다 깔려 있어야 함. SpliceAI 다운로드 또 30 GB. 다운로드 끊김 두 번 더.
# annotation 자체는 3~4시간.
```

### Day 7 — ClinVar / gnomAD 필터

```bash
# vcfanno 로 ClinVar, gnomAD 붙이기
vcfanno conf.toml trio.annotated.vcf.gz > trio.annotated.full.vcf

# AF<0.001 + 단백질 변경 변이만
bcftools view -i 'INFO/gnomAD_AF<0.001 && (INFO/IMPACT="HIGH" || INFO/IMPACT="MODERATE")' \
  trio.annotated.full.vcf > trio.rare_coding.vcf

# De novo 추출 — proband 에는 있는데 부모 둘 다 없는
bcftools view -s proband,father,mother trio.rare_coding.vcf \
  | awk '...'   # bcftools +trio-dnm 또는 직접 awk
# 매번 헷갈리는 SQL/awk 한 시간
```

### Day 8~9 — HPO 매핑

```bash
# Phen2Gene — HPO 만 입력으로 유전자 순위
python phen2gene.py -f phenotypes.hpo -out phen2gene_out/

# 또는 Exomiser — VCF + HPO + PED 통합
java -jar exomiser-cli-13.3.0.jar --analysis exomiser_analysis.yml
# YAML 만들고 inheritance mode 잘못 적으면 또 재실행
```

### Day 10 — 보고서 작성

수십 개 변이 후보 중 임상적으로 의미 있는 1~3개를 골라 ACMG/AMP 분류를 손으로
매김. PVS1, PS1, PM1~PM6, PP1~PP5 evidence code 를 변이마다 표로 정리.
워드 템플릿에 환자 정보 + 분류 + 권고사항 작성. 임상의 검수 후 서명.

**총 14일 정도. 이 중 70% 가 도구 트러블슈팅과 보일러플레이트.**

---

## 4. AI와 함께 — Claude Code 위임

### 4.1. 환경 + 데이터 — 한 번에

```bash
mkdir -p ~/projects/trio_FAM001 && cd ~/projects/trio_FAM001
mkdir -p data/fastq data/ref results
# pedigree.ped 와 phenotypes.hpo 는 사람이 작성해서 data/ 에 둠
claude
```

Claude Code 첫 프롬프트:

> 이 폴더에서 Trio WES (proband + father + mother) 분석을 할 거야. 우선:
>
> 1. data/fastq/ 의 paired-end FASTQ 12 개 (3 sample × 2 read × 1 lane) 확인
> 2. pedigree.ped 와 phenotypes.hpo 검증 (포맷 + sample ID 매칭)
> 3. 필요한 도구가 깔려 있는지 점검: bwa-mem2 2.2.1+, samtools 1.19+,
>    GATK 4.5.0+, DeepVariant 1.6.1 (docker), VEP 110+, vcfanno, Exomiser 13.3+,
>    bcftools 1.19+. 없는 건 conda 환경 `trio_wes` 에 깔고, docker 가 필요한 건
>    pull. VEP cache 와 SpliceAI / AlphaMissense plugin 데이터도 점검 (없으면 ~/refs/ 로 다운로드).
> 4. 끝나면 각 도구 버전 표 + 누락된 자원 목록 + 총 디스크 사용량 보여줘.

{: .tip }
> 환경 구성은 **`omc autopilot`** 으로 통째 위임해도 안전. 망가지면 conda env
> 만 다시 만들면 됨. VEP cache 다운로드처럼 자주 끊기는 단계는 **`omc ralph`**
> (retry until success) 가 적합.

### 4.2. 풀 파이프라인 — 한 프롬프트

```text
Trio WES 파이프라인 작성하고 실행해 줘.

[입력]
- FASTQ: data/fastq/{proband,father,mother}_R{1,2}.fastq.gz
- pedigree: data/pedigree.ped
- HPO: data/phenotypes.hpo
- reference: ~/refs/GRCh38.p14.fa (있으면 재사용, 없으면 다운로드)
- target BED: data/Twist_Exome_2.0_targets.bed
- gnomAD v4 exome, ClinVar latest, dbSNP 155, HPO obo : ~/refs/

[단계]
1. FastQC + MultiQC → results/qc/
2. bwa-mem2 mem (read group 정확하게, sample 별 SM tag),
   samtools sort | MarkDuplicates | BQSR (known sites 자동 선택)
   결과는 CRAM (BAM 아님 — 디스크 절약, --reference 명시)
3. Variant calling — DeepVariant 우선 (model_type=WES), 백업으로 GATK HaplotypeCaller GVCF
4. Joint genotyping — GLnexus (DeepVariant 호환) 또는 GenotypeGVCFs
5. QC: bcftools stats, mendelian violation rate (peddy), inbreeding F coefficient
   - mendelian violation > 5% 면 멈추고 사람에게 보고 (sample swap 의심)
6. VEP annotation + AlphaMissense + SpliceAI plugin
7. vcfanno: gnomAD AF, ClinVar CLNSIG, OMIM phenotype
8. 필터 + 후보 추출 (각각 별도 TSV):
   - de novo: proband 0/1, parents 0/0, GQ>=20, DP>=10, AF<0.0001
   - compound het: proband 두 변이가 같은 유전자, 각각 다른 부모로부터
   - homozygous recessive: proband 1/1, parents 0/1, AF<0.001
   - X-linked: chrX 처리 (proband 남아 → hemizygous 인식)
9. Exomiser 실행 (HPO + PED + VCF, inheritance: AD,AR,XR,XD,MT)
   - exomiser_priority 점수 + ACMG suggested classification 받기
10. ACMG/AMP 자동 1차 분류 (InterVar 또는 Franklin/Varsome API):
    - 각 후보 변이마다 PVS1, PS1~4, PM1~6, PP1~5, BA1, BS1~4, BP1~7 evidence code
    - 최종 tier: P / LP / VUS / LB / B
    - LLM 이 분류한 게 아니라 **rule-based 도구** 가 1차 분류 — LLM 은 evidence
      해석 텍스트만 보조
11. results/report/REPORT.md 초안 작성:
    - 환자 ID는 익명화 (실제 ID 대신 FAM001-P)
    - 표지 / 검사 정보 / 환자 임상 정보 / 검사 방법 / 결과 / ACMG 분류 + evidence
      / 권고사항 / 한계 / 참고문헌
    - 변이마다 **두 줄의 boilerplate "이 변이의 임상적 의미는 X 입니다"
      문장은 LLM 이 작성, 그러나 **단정형 진단문은 작성하지 말 것**
    - 모든 evidence code 의 출처 (rsID, ClinVar VCV ID, PMID, gnomAD URL) 자동 링크

[규칙]
- 모든 중간 산출물 results/FAM001/ 아래에 정리 (위 트리 구조)
- 단계 실패 시 멈추고 사람에게 보고 (set -euo pipefail)
- 32 threads, 128 GB RAM, NVMe 가정
- 보고서는 임상의 검수 전까지 PDF 변환하지 말 것 (.md + .docx 만)
- audit/tool_versions.txt 에 모든 도구 + DB 버전 + reference MD5 기록
```

### 4.3. 파이프라인 다이어그램

```mermaid
flowchart TD
    A[Trio FASTQ<br/>proband+부+모] --> B[bwa-mem2 정렬]
    B --> C[GATK BQSR<br/>+ MarkDuplicates]
    C --> D{Variant<br/>Caller}
    D -->|GATK4| E[HaplotypeCaller<br/>GVCF mode]
    D -->|Deep Learning| F[DeepVariant<br/>WES model]
    E --> G[Joint genotyping<br/>GenomicsDBImport]
    F --> G2[GLnexus<br/>joint calling]
    G --> H[Trio VCF]
    G2 --> H
    H --> QC{QC gate<br/>Mendelian<br/>violation 5%}
    QC -->|fail| STOP[멈춤<br/>sample swap 의심]
    QC -->|pass| I[VEP annotation<br/>transcript consequence]
    I --> J[AlphaMissense<br/>SpliceAI plugin]
    J --> K[gnomAD AF 0.001<br/>+ ClinVar match]
    K --> L{유전 양식<br/>Inheritance}
    L -->|De novo| N[proband only<br/>부모 0/0]
    L -->|Compound het| O[같은 유전자<br/>각 부모 한 alleles]
    L -->|Homozygous| P[proband 1/1<br/>부모 carrier]
    L -->|X-linked| XL[chrX hemizygous<br/>모 carrier]
    N --> Q[Exomiser<br/>HPO + PHIVE 우선순위]
    O --> Q
    P --> Q
    XL --> Q
    Q --> R[ACMG/AMP 자동 분류<br/>InterVar / Varsome API]
    R --> S[LLM RAG<br/>임상 보고서 초안]
    S --> T([사람 임상유전전문의<br/>검증·서명])

    classDef start fill:#e3f2fd,stroke:#0d47a1,stroke-width:2px
    classDef ai fill:#fff8e1,stroke:#f57f17,stroke-width:2px
    classDef stop fill:#ffcdd2,stroke:#b71c1c,stroke-width:2px
    classDef final fill:#c8e6c9,stroke:#1b5e20,stroke-width:2px
    class A start
    class F,J,Q,R,S ai
    class STOP stop
    class T final
```

### 4.4. ACMG/AMP 5-tier 분류와 evidence code

ACMG/AMP 2015 가이드라인 ([Richards et al.](https://www.nature.com/articles/gim201530))
이 임상 표준. 자동 도구도 이 룰을 따릅니다.

| Tier | 약자 | 한국어 | 결정 룰 (요약) |
|---|---|---|---|
| Pathogenic | P | 병원성 | PVS1 + (>=1 strong OR >=2 moderate OR ...) |
| Likely Pathogenic | LP | 병원성 추정 | strong + moderate 등 조합 |
| Variant of Unknown Significance | VUS | 의미 불명 | evidence 부족 또는 충돌 |
| Likely Benign | LB | 양성 추정 | benign 방향 evidence |
| Benign | B | 양성 | BA1 단독 또는 strong benign 다수 |

주요 evidence code (총 28 개):

| Code | Weight | 의미 (요약) |
|---|---|---|
| PVS1 | Very Strong | null variant (frameshift, stop-gain, splice ±1/2) in LOF mechanism gene |
| PS1 | Strong | 동일 amino acid change 가 ClinVar P |
| PS2 | Strong | de novo 확인 (부모 친자 확인됨) |
| PS3 | Strong | functional study (기능 손상 보임) |
| PS4 | Strong | 환자에서의 발현률이 대조군보다 유의하게 높음 |
| PM1 | Moderate | mutational hot spot |
| PM2 | Moderate (Supporting) | gnomAD 부재/극히 드묾 |
| PM3 | Moderate | recessive 에서 trans confirmed pathogenic |
| PM5 | Moderate | 같은 잔기에 다른 pathogenic variant |
| PM6 | Moderate | de novo (부모 친자 미확인) |
| PP3 | Supporting | in silico (AlphaMissense, REVEL, SpliceAI) pathogenic 예측 |
| PP5 | Supporting | (deprecated by 2018 update) reputable source |
| BA1 | Stand-alone | gnomAD AF > 0.05 in any population |
| BS1 | Strong | AF > disease prevalence |
| BP4 | Supporting | in silico benign |

```mermaid
flowchart TD
    V[Variant 후보] --> E1{PVS1?<br/>LOF in LOF-mech gene}
    E1 -->|Yes| E2{PS2+/PM6<br/>de novo?}
    E2 -->|Yes| P[Pathogenic]
    E2 -->|No| E3{PM2 + PP3?}
    E3 -->|Yes| LP[Likely Pathogenic]
    E3 -->|No| VUS1[VUS]
    E1 -->|No| E4{PS1/PS2/PS3<br/>strong evidence?}
    E4 -->|2+| P
    E4 -->|1 + PM/PP| LP
    E4 -->|No| E5{BA1 or BS1?<br/>gnomAD AF high}
    E5 -->|Yes| B[Benign / LB]
    E5 -->|No| VUS2[VUS]

    classDef pclass fill:#ffcdd2,stroke:#b71c1c,stroke-width:2px
    classDef lpclass fill:#ffe0b2,stroke:#e65100,stroke-width:2px
    classDef vusclass fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    classDef bclass fill:#c8e6c9,stroke:#1b5e20,stroke-width:2px
    class P pclass
    class LP lpclass
    class VUS1,VUS2 vusclass
    class B bclass
```

{: .warning }
> **PVS1 의 함정**: LOF 변이라고 모두 pathogenic 이 아닙니다. 유전자의 LOF
> mechanism (haploinsufficiency) 이 질병 기전으로 알려져 있어야 PVS1 적용.
> 예: `TP53` haploinsufficiency 는 잘 알려져 있으나, `CHEK2` 는 논쟁 중. 자동
> 도구가 PVS1 을 무조건 적용하는 경우 사람 검토 필수.

### 4.5. omc 모드 매핑

| omc 모드 | 어디서 | 이유 |
|---|---|---|
| `omc autopilot` | 4.1 (환경 + reference 다운로드) | 망가져도 안전, 시간 오래 걸리는 단계 |
| `omc team` (planner/executor/verifier) | 4.2 풀 파이프라인 | 큰 작업의 단계별 plan + verify 자동화 |
| `omc ralph` | VQSR 또는 보고서 초안 retry | 결과가 기준 미달이면 재시도 |
| `omc ultrawork` | 가설 병렬 검증 (de novo vs comp het vs hom 트랙) | 세 inheritance 모드를 각각 다른 워크트리에서 |
| 단일 Claude Code | ACMG 분류 검토 · 보고서 임상의 검수 단계 | 사람 판단이 큰 단계는 단일 에이전트가 깔끔 |

병렬 실행 예 — inheritance 가설 4 가지 동시 검증:

```bash
omc ulw \
  "de novo 트랙: proband 0/1, 부모 둘 다 0/0, AF<1e-5" \
  "compound het 트랙: 같은 유전자에서 trans 두 변이" \
  "homozygous recessive 트랙: proband 1/1, 부모 0/1" \
  "X-linked recessive 트랙: chrX hemizygous, 모 carrier"
# 각 트랙이 후보 표를 만들고, 마지막에 합집합으로 ranked.tsv 생성
```

### 4.6. 사람의 검증 — 4~8시간

에이전트가 "끝났습니다" 후 사람이 봐야 할 것:

| 파일 / 항목 | 확인 사항 |
|---|---|
| `qc/mendelian_violation_rate.txt` | <1% 정상, 5%↑ 면 sample swap 의심 |
| `qc/inbreeding_F.txt` | proband 의 F > 0.05 면 consanguinity 가능성 (homozygous 의심 가중) |
| `qc/coverage_per_sample.pdf` | 평균 deep 30x 이상, target 의 95%+ ≥10x |
| `pedigree.ped` ↔ `peddy` 추정 | sex, parent-child 관계가 genotype 과 일치하는가 |
| `candidates/denovo.tsv` | de novo 후보가 보통 0~5개. 50개면 부모 시퀀싱 quality 의심 |
| `candidates/ranked.tsv` | top 5 의 OMIM phenotype 이 환자 HPO 와 맞는가 |
| `acmg/classification.tsv` | PVS1 자동 적용된 변이의 유전자 LOF mechanism 검증 |
| `report/REPORT.md` | 변이별 단정문이 없는가, evidence 가 모두 출처 링크 있는가 |

**가장 중요한 한 줄**: top-ranked 변이의 유전자 OMIM phenotype 페이지를 사람이
직접 읽고, 환자 HPO 와 맞는지 한 줄 한 줄 확인. AI 가 "맞다" 고 해도 안 됨.

---

## 5. 실패 모드와 회복 패턴

### 5.1. 잘못된 reference build (hg19 vs hg38)

**증상**: VCF 좌표가 ClinVar / gnomAD 와 매치 안 됨. annotation 결과의 변이
ID 가 거의 다 빠져 있음.

**원인**: gnomAD 는 v4 부터 GRCh38 default, ClinVar 은 둘 다 있지만 매번 명시
필요. reference 와 annotation DB 가 같은 build 가 아님.

**회복**:
```text
> reference 가 GRCh38 인지 hg19 인지 BAM @SQ 헤더 (samtools view -H)와 VEP cache
> 버전 확인해 줘. 불일치면 reference 통일하고 alignment 단계부터 재실행.
```

**방지**: `audit/reference_md5.txt` 에 모든 DB 의 build + version 기록.

### 5.2. Family relationship 잘못 알려줌

**증상**: de novo 호출이 200 개 (정상은 보통 50~80 새 단일 변이, exonic 은 0~3).

**원인 후보**:
- pedigree.ped 의 sample ID 와 VCF column ID 불일치
- 친자 관계 잘못 (실제로는 비친자, 사람 입력 오류 또는 임상적 의외 발견)

**회복**:
```text
> peddy 로 trio 의 실제 관계 추정해 줘. mendelian inheritance error rate, 친자성
> (parent-child relatedness) 계수 보여줘. 관계 불일치면 멈추고 사람에게 보고.
```

{: .important }
> **임상적 의외 발견** (non-paternity, misattributed parentage) 의 가능성이 있을
> 경우 한국 생명윤리법 + 사전 동의서 조항을 따라 통보 여부 결정. 자동 보고서에
> 절대 자동으로 노출하지 말 것.

### 5.3. ACMG criteria 잘못 적용 — PVS1 남용

**증상**: LOF 변이를 모두 P / LP 로 분류. VUS 가 너무 적고 P 가 너무 많음 (전형
trio WES 에서 P 진단율 25~40% 정상).

**원인**: 자동 도구가 PVS1 을 LOF mechanism 검증 없이 적용. NMD escape 안 되는
last exon 의 stop-gain 도 PVS1 적용.

**회복**:
```text
> PVS1 적용된 변이의 유전자 LOF mechanism 을 ClinGen Dosage Sensitivity Map
> (https://search.clinicalgenome.org/kb/gene-dosage) 로 검증해 줘. haploinsufficiency
> score 가 3 (sufficient evidence) 이 아닌 유전자는 PVS1 → PVS1_Moderate 또는 제외.
> NMD escape 변이 (last exon, penultimate exon last 50bp) 는 PVS1 → PVS1_Strong 강등.
```

### 5.4. VUS 폭증 — 결론 불가

**증상**: 50개 후보 중 30개가 VUS. 임상의가 보고서 받고도 결정 못 함.

**원인**: rare disease 의 본질적 한계. 새 유전자 / 새 변이는 ClinVar 에 없음.

**회복 전략**:
- 가족 segregation 분석 추가 (다른 가족 구성원 시퀀싱)
- functional study 제안 (변이 일부에 대해 RT-PCR, minigene assay)
- 표현형 재평가 — HPO term 추가/제거 → Exomiser 재실행
- GeneMatcher (matchmaker exchange) 에 변이 등록 — 다른 기관에서 같은 변이 보고 있는지

```text
> VUS 30 개 중 Exomiser 우선순위 top 10 만 보고서에 포함하고, 나머지는
> appendix 로 분리. top 10 각각에 대해 추가 검증 권고 (가족 segregation,
> functional study, GeneMatcher 등록) 자동 생성.
```

### 5.5. Mosaic / mitochondrial 변이 놓침

**증상**: 환자가 명백히 신경학적 증상 + 가족력 있는데, standard 파이프라인에서
후보 변이 0 개.

**원인 후보**:
- **Mosaic 변이** — VAF 5~30% 인 somatic / germline mosaic. HaplotypeCaller 기본
  설정은 30% 미만 reject (heterozygous expected ~50%)
- **Mitochondrial 변이** — chrM 은 separate calling 필요 (heteroplasmy)
- **Structural variant** — WES 는 CNV/SV 에 약함

**회복**:
```text
> 다음 추가 분석 돌려 줘:
> 1. Mosaic — MuTect2 tumor-only 모드 또는 DeepVariant low-VAF (--min-fraction 0.05)
> 2. Mitochondrial — chrM 만 따로 mitoCaller / mtDNA-server. heteroplasmy 비율 보고
> 3. SV — CNVkit (exome CNV) + Manta (split-read)
> 결과를 standard pipeline 결과와 별도 트랙으로 정리.
```

{: .warning }
> WES 단독으로는 SV/CNV 검출 한계 큽니다. 음성 결과 후 다음 단계로 WGS 또는
> chromosomal microarray 추가 권고를 보고서 권고사항에 명시.

### 5.6. Population stratification

**증상**: 한국인 환자에서 gnomAD AF<0.001 필터로도 100 개 이상 변이 남음.
실제로는 한국인 집단 common variant.

**원인**: gnomAD 의 East Asian 서브세트 (~10,000 명) 가 한국인을 충분히 대표 안 함.
한국인 특이 polymorphism 이 gnomAD 에서는 rare 로 보임.

**회복**:
```text
> 후보 변이를 KRGDB (한국인 reference DB), KOVA, KoreanGenome 와도 cross-reference
> 해 줘. 한국인 AF > 0.01 이면 BS1 / BA1 evidence 추가하고 LB / B 로 재분류.
```

한국 자원:

| DB | 출처 | 규모 |
|---|---|---|
| KRGDB | 한국유전체연구사업단 | ~1,700 명 WGS |
| KOVA | 서울대 의대 | ~5,300 명 exome aggregation |
| KoreanGenome | KISTI | ~1,000 명 WGS |
| NBK (National Bio Korea) | 국립보건연구원 | ~10,000+ 명 (성장 중) |

### 5.7. HPO term 부정확

**증상**: Exomiser top 10 의 유전자가 환자 표현형과 전혀 안 맞음.

**원인**: HPO term 이 너무 broad (예: HP:0001263 "Global developmental delay" 만
입력) 또는 핵심 features 누락 (예: 환자의 dysmorphism 을 코드화 안 함).

**회복**:
```text
> 환자 chart 를 다시 보고, 다음 표현형이 있는지 임상의에게 확인 요청 (HPO 추가 후보):
> - HP:0001249 (intellectual disability) — DD 와 구별
> - HP:0011968 (feeding difficulties)
> - HP:0000252 (microcephaly) / HP:0000256 (macrocephaly)
> - HP:0000750 (delayed speech)
> - HP:0001371 (flexion contracture)
> - 안면 dysmorphism 의 세부 (broad nasal tip, low-set ears 등 각각 HPO ID)
> 추가된 HPO 로 Exomiser 재실행.
```

방지: 첫 HPO 입력은 최소 6~10개 권장. 도메인 임상의가 직접 입력.

### 5.8. Secondary findings (ACMG SF v3.2)

**증상**: 보고서에 환자 표현형과 무관한 BRCA1 pathogenic 변이가 들어감.

**원인**: ACMG Secondary Findings list (현재 SF v3.2, 81 유전자) 의 변이는
검사 목적이 아니어도 발견되면 환자/가족에게 통보 의무. 그러나 한국에서는
**환자 사전 동의** 가 필수.

**회복 전략**:
- 파이프라인 옵션으로 SF 검출 별도 트랙 (`secondary_findings.tsv`)
- 환자가 secondary findings 통보를 거부했으면 (사전 동의서 확인) 보고서에서 제외
- 통보 거부에도 검사자 (실험실) 는 결과를 일정 기간 (한국 생명윤리법 기준)
  보관해야 함

```text
> ACMG SF v3.2 list (81 유전자) 의 P / LP 변이를 별도 secondary_findings.tsv 로
> 분리해 줘. 환자의 사전 동의서 (data/consent.json 의 secondary_finding_opt_in) 가
> true 면 main report 의 별도 섹션, false 면 보고서에서 완전 제외하되 audit log 에는 기록.
```

### 5.9. LLM 임상 보고서 hallucination

**증상**: 보고서에 "변이 c.1234A>G 가 NM_000000.5 transcript 에서 확인되었습니다"
라고 적혀 있는데, 실제 VCF 에는 그 변이가 없음. 또는 변이의 임상 효과를 단정형으로
잘못 기술.

**원인**:
- LLM 이 학습 데이터에 있는 비슷한 보고서를 패턴으로 생성하면서 변이 ID 를 fabrication
- ACMG VUS 변이를 "병을 유발할 가능성이 높음" 으로 강하게 표현

{: .warning }
> 이게 이 케이스 전체에서 **가장 위험한 실패 모드** 입니다. 임상 보고서의 잘못된
> 진단은 환자에게 직접 해를 끼칠 수 있습니다.

**회복 + 방지**:
```text
> 보고서 작성 규칙:
> 1. 모든 변이 표기는 candidates/ranked.tsv 에 있는 행만 사용. 그 외 변이 절대 언급 금지.
> 2. 변이 표기는 HGVS nomenclature 정확히 (transcript ID + 변이 좌표 + alt). 한 글자도 paraphrase 금지.
> 3. ACMG 분류는 acmg/classification.tsv 의 값 그대로. LLM 이 재분류 금지.
> 4. 단정형 진단문 금지: "X 환자는 Y 증후군이다" → "X 변이는 Y 증후군과 연관된
>    것으로 보고된 바 있다 (ClinVar VCV000ZZZ)" 형태.
> 5. 모든 evidence 에 출처 (ClinVar VCV ID, PMID, gnomAD URL) 자동 링크.
> 6. 보고서 작성 후 self-check: 모든 변이 표기를 ranked.tsv 와 grep 으로 매치 검증.
>    매치 안 되면 즉시 멈추고 사람에게 보고.
```

추가 안전장치:
- 보고서 출력에 **워터마크**: "AI 보조 초안 — 임상유전 전문의 서명 필요"
- PDF 변환 단계는 임상의 서명 후만 — 마크다운 + docx 만 자동 생성

### 5.10. 회복 패턴 일반 원칙

| 원칙 | 적용 |
|---|---|
| **자동 분류는 1차일 뿐** | ACMG 최종 분류는 사람 |
| **모든 변이 표기는 원본 VCF 와 grep 검증** | LLM hallucination 방지 |
| **인종 / 집단 특이 DB 추가** | 한국 자원 (KRGDB 등) 필수 |
| **mendelian violation rate 게이트** | 5% 초과면 무조건 멈춤 (sample swap) |
| **Secondary findings 옵션 분리** | 사전 동의서 기반 자동 처리 |
| **보고서 단정문 금지** | "보고된 바 있다" / "가능성이 있다" 형태로 |

---

## 한국 임상 자원 / 법규

### 진단 가능 의료기관 (Trio WES / WGS)

| 기관 | 검사명 | 비고 |
|---|---|---|
| 서울대학교병원 의학유전체연구소 | Trio WES, WGS | 자체 파이프라인 + 임상유전 전문의 |
| 삼성서울병원 진단검사의학과 | Clinical exome | TruSight One / Twist + 자체 분석 |
| 서울아산병원 의학유전학과 | WES, panel | 희귀질환 등록 사업 연계 |
| 세브란스병원 의학유전학과 | WES, WGS | 신생아 selective screening |
| 분당서울대병원 어린이병원 | Pediatric WES | 발달지연 특화 |
| 마크로젠 진단실 (수탁) | Clinical exome | CAP / CLIA 인증 |
| 디엔에이링크 | Clinical WES | 연구 + 진단 |

### 한국인 reference DB

(위 5.6 참고)

### 법규 / 윤리

| 항목 | 한국 |
|---|---|
| 유전자검사 사전 동의 | 생명윤리법 제46조 — 서면 동의 필수 |
| Secondary findings 통보 | 환자 명시적 동의 (opt-in) 필수, 통보 거부권 보장 |
| 데이터 보관 | 검사 시행기관 10년 (검사실 자체 기록) |
| 자료 활용 | 익명화 후 연구 활용 시 IRB 승인 + 별도 동의 |
| 미성년자 | 친권자 동의 + (가능하면) 본인 의견 (assent) |
| 보험 차별 금지 | 한국 보험업법 — 유전정보로 보험가입 거부 금지 (그러나 실효성 한계) |

비교 — 해외:

| 항목 | 미국 (HIPAA + GINA) | EU (GDPR) |
|---|---|---|
| 환자 정보 보호 | HIPAA — Protected Health Info | GDPR Article 9 — special category |
| 보험 차별 | GINA — 건강보험·고용 차별 금지 (생명·장기보험은 보호 안 됨) | EU charter |
| Secondary findings | ACMG SF v3.2 권고 — 임상의 재량 | EU 가이드 — opt-in / opt-out 모델 다양 |

---

## 마치며 — 이 케이스의 본질

**위임 가능한 것** (보일러플레이트 + 1차 자동 분류):
- 도구 설치 · alignment · variant calling · annotation · 필터링
- HPO 매핑 + Exomiser 우선순위 · ACMG evidence code 1차 자동 적용
- 보고서 마크다운 초안 · 출처 링크 자동 생성

**위임 못 하는 것** (임상 판단):
- "이 변이가 환자의 표현형을 진짜로 설명하는가" — 도메인 + 환자 진찰
- "PVS1 을 적용해도 되는 LOF mechanism 유전자인가" — 문헌 + ClinGen
- "Secondary finding 을 환자에게 통보할 것인가" — 동의서 + 임상윤리
- **보고서 최종 결론과 서명 — 법적 책임** (한국 의료법 + 생명윤리법)

전통 방식은 2~3주가 걸렸고, 그 중 70% 가 도구 트러블과 보일러플레이트였습니다.
AI 도구는 그 70% 를 하루로 줄여, 임상의가 **나머지 30% (변이 큐레이션, 임상
판단, 환자 상담)** 에 더 많은 시간을 쓸 수 있게 합니다.

**진단 책임은 여전히 사람이 집니다. AI 는 초안을 빠르게 제공할 뿐입니다.**

---

## 다음 케이스

→ [Case D. Single-cell Cell Type Annotation](case-singlecell-annotation) —
foundation model 의 zero-shot annotation 을 어디까지 믿을 수 있는가.

## 참고

### 가이드라인 / 표준
- **ACMG/AMP 2015** — [Richards et al., Genet Med](https://www.nature.com/articles/gim201530)
- **ACMG SF v3.2** — [Miller et al. 2023](https://www.nature.com/articles/s41436-023-01793-5)
- **PVS1 refinement** — [Abou Tayoun et al. 2018](https://onlinelibrary.wiley.com/doi/10.1002/humu.23626)
- **ClinGen Variant Curation Expert Panel guidelines** — [clinicalgenome.org](https://clinicalgenome.org/)

### 도구
- **bwa-mem2** — [GitHub](https://github.com/bwa-mem2/bwa-mem2)
- **GATK4 Best Practices** — [gatk.broadinstitute.org](https://gatk.broadinstitute.org/hc/en-us/sections/360007226651)
- **DeepVariant** — [Poplin et al. 2018](https://www.nature.com/articles/nbt.4235) · [GitHub](https://github.com/google/deepvariant)
- **GLnexus** — [Yun et al. 2021](https://academic.oup.com/bioinformatics/article/36/24/5582/6064144)
- **VEP** — [McLaren et al. 2016, Genome Biol](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0974-4)
- **AlphaMissense** — [Cheng et al. 2023, Science](https://www.science.org/doi/10.1126/science.adg7492)
- **SpliceAI** — [Jaganathan et al. 2019, Cell](https://www.cell.com/cell/fulltext/S0092-8674(18)31629-5)
- **Exomiser** — [Smedley et al. 2015, Nat Protoc](https://www.nature.com/articles/nprot.2015.124)
- **Phen2Gene** — [Zhao et al. 2020, NAR Genomics](https://academic.oup.com/nargab/article/2/2/lqaa032/5843800)
- **InterVar** — [Li & Wang 2017, AJHG](https://www.cell.com/ajhg/fulltext/S0002-9297(17)30060-5)
- **Franklin** (Genoox) — [franklin.genoox.com](https://franklin.genoox.com/)
- **Varsome** — [varsome.com](https://varsome.com/) (API 제공)

### 데이터베이스
- **ClinVar** — [ncbi.nlm.nih.gov/clinvar](https://www.ncbi.nlm.nih.gov/clinvar/)
- **gnomAD v4** — [gnomad.broadinstitute.org](https://gnomad.broadinstitute.org/)
- **OMIM** — [omim.org](https://omim.org/) (학술 라이선스)
- **HPO** — [human-phenotype-ontology.org](https://hpo.jax.org/)
- **DECIPHER** — [decipher.sanger.ac.uk](https://www.deciphergenomics.org/)
- **MatchMaker Exchange** — [matchmakerexchange.org](https://www.matchmakerexchange.org/)

### 한국 자원
- **KRGDB** — [coda.nih.go.kr](https://coda.nih.go.kr/) (한국유전체연구사업단)
- **KOVA** — [kova.snubh.org](https://www.kobic.re.kr/kova/)
- **국가 바이오 빅데이터 (National Bio Big Data)** — [k-genome.kr](https://k-genome.kr/)
- **국립보건연구원 희귀질환 등록 사업** — [rare.nih.go.kr](https://helpline.kdca.go.kr/)

### 법규
- 생명윤리법 제46조 (유전자검사) — [law.go.kr](https://www.law.go.kr/법령/생명윤리및안전에관한법률)
- 한국유전학회 임상유전 진단 가이드 (KSMG)
- HIPAA / GINA (US) · GDPR Article 9 (EU)
