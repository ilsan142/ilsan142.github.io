---
title: Bridge 케이스 스터디
layout: default
nav_order: 5
has_children: true
permalink: /bridge/
---

# Bridge — 통합 케이스 스터디
{: .no_toc }

"AI도 알고 Bio도 안다" 의 진짜 의미는 두 분야가 한 워크플로우 안에서
**서로의 약점을 메워줄 때** 드러납니다. 이 섹션은 그 실제 모습.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 왜 케이스 스터디인가

앞의 두 트랙은 **카탈로그** 입니다. 어떤 도구가 있고, 어떤 데이터가 있는지.
하지만 실제 연구는 카탈로그를 외운다고 굴러가지 않습니다.

이 섹션은 다음 형식으로 구성됩니다:

1. **문제 정의** — 실제 연구실에서 생기는 시나리오
2. **데이터/도구** — 무엇을 받고 무엇으로 푸는지
3. **AI 없이** — 전통적으로 어떻게 했는지
4. **AI와 함께** — Claude Code · agent · bio foundation model 을 어떻게 끼우는지
5. **실패 모드** — 어떤 식으로 깨지고, 어떻게 회복하는지

---

## 케이스 목록

### [Case A. RNA-seq 파이프라인을 Claude Code로](case-rnaseq)
**대상**: 생물학 전공자, 셸 능숙도 중하 <br>
**주제**: GEO에서 데이터 받아 STAR → featureCounts → DESeq2 → enrichment 까지,
손으로 명령 외우지 않고 에이전트에 위임하는 법. 어디까지 위임 가능하고 어디서
사람이 검증해야 하는지.

### [Case B. Inverse Folding 설계 루프](case-protein-design)
**대상**: AI 엔지니어, ML 능숙 / Bio 입문 <br>
**주제**: ProteinMPNN · ESM-IF · AlphaFold 3 를 묶어 "원하는 구조 → 시퀀스"
역설계 루프 만들기. wet-lab 피드백을 코드 루프에 어떻게 끼우는지.

### [Case C. Variant → 임상 해석](case-variant-clinical)
**대상**: 임상 유전상담사 · 의생명정보학자 · AI 엔지니어 <br>
**주제**: Trio WES 받아 GATK/DeepVariant 호출 → VEP·AlphaMissense annotation →
ClinVar·HPO 표현형 매칭 → LLM RAG로 임상 보고서 초안까지. ACMG/AMP 분류와
사람의 마지막 판단이 어디 들어가는지.

### [Case D. Single-cell Cell Type Annotation](case-singlecell-annotation)
**대상**: AI 엔지니어 · 면역학자 · 종양 single-cell 연구자 <br>
**주제**: PBMC 또는 tumor scRNA-seq → scanpy QC·클러스터링 → marker gene +
scGPT·Geneformer zero-shot annotation → manual 교차 검증. Foundation model이
"맞다"고 말해도 의심해야 하는 지점.

### [Case E. Liquid Biopsy + Mutational Signature](case-liquid-biopsy)
**대상**: 암유전체학자 · 임상 종양학자 · AI 엔지니어 <br>
**주제**: cfDNA/ctDNA 시퀀싱 → 변이 호출 (low VAF) → SBS 시그니처 추출 (SigProfiler) →
BRCA HRD · APOBEC · smoking 해석 → 치료 결정 연결. Liquid biopsy의 detection
한계와 false negative.

---

## 앞으로 추가할 케이스 (계획)

- **Case F. CRISPR guide design** : DNABERT-2 임베딩으로 off-target 예측
- **Case G. Cryo-EM density → atomic model** : ModelAngelo + AlphaFold 3 cross-check
- **Case H. Microbiome 16S → function** : QIIME2 + PICRUSt2 + 임상 metabolite

기여 환영 — Issues / PR 로.
