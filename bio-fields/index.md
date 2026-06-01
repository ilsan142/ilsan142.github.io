---
title: 생물학 분야별 (Bio Fields)
layout: default
nav_order: 4
has_children: true
permalink: /bio-fields/
---

# 생물학 분야별 심층 가이드
{: .no_toc }

생물학(Biology)과 생명정보학(Bioinformatics)의 주요 학문 분과(disciplines)를 **분야 자체**의 관점에서 자세히 정리한 reference.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 이 트랙이 무엇인가

다른 트랙과 보완 관계입니다.

| 트랙 | 관점 | 예시 |
|---|---|---|
| [for-ai/data/](../for-ai/data/) | **데이터·도구·AI 모델** | "VCF는 어떻게 다루고, DeepVariant 어떻게 쓰나" |
| [for-ai/tasks/](../for-ai/tasks/) | **분석 작업의 흐름** | "Variant calling 파이프라인" |
| **bio-fields/ (현재)** | **학문 자체** | "유전체학(Genomics)이라는 분야 — 역사·핵심 개념·세부 영역·논쟁" |

같은 단어(genomics)가 양쪽에 나오지만, 여기서는 **학문 분과로서 무엇을 다루고 어떻게 발전했는지** 를 본다. 도구 세부는 [for-ai/data/genomics](../for-ai/data/genomics) 같은 페이지로 연결.

---

## 분야 지도 (16개)

### A. 기초 생물학 (Foundations)

모든 omics와 응용 분야의 기반. 여기를 모르고 위 트랙들을 읽으면 단어가 떠다닌다.

- **[분자생물학 (Molecular Biology)](molecular-biology)** — 중심원리(Central Dogma), DNA 복제·전사·번역, 분자 수준의 정보 흐름
- **[세포생물학 (Cell Biology)](cell-biology)** — 세포 구조와 소기관, 신호전달(Signaling), 세포주기, 죽음·자가포식
- **[유전학 (Genetics)](genetics)** — 멘델 유전학, 연관 분석, 집단유전학, 양적형질(QTL)
- **[진화생물학 (Evolutionary Biology)](evolutionary-biology)** — 분자진화, 계통발생(Phylogenetics), 자연선택과 중립진화

### B. 핵심 Omics 분과

"-omics" 접미사를 가진 종합 학문들. 시퀀싱·질량분석 등 high-throughput 기술의 진화와 함께 부상.

- **[유전체학 (Genomics)](genomics)** — 게놈 전체 구조와 변이, 인간 게놈 프로젝트, 비교유전체학(Comparative Genomics)
- **[기능유전체학 (Functional Genomics)](functional-genomics)** — 유전자 기능 매핑, ENCODE, GWAS, eQTL, 조절 네트워크
- **[전사체학 (Transcriptomics)](transcriptomics)** — RNA 종류와 발현 조절, alternative splicing, non-coding RNA
- **[단백질체학 (Proteomics)](proteomics)** — 단백질 정량, PTM, 상호작용 네트워크(PPI), structural proteomics
- **[대사체학 (Metabolomics)](metabolomics)** — 대사물질 프로파일링, 대사경로(Metabolic Pathway), fluxomics
- **[후성유전체학 (Epigenomics)](epigenomics)** — DNA 메틸화, 히스톤 변형, 3D 게놈, 후성유전 유전(transgenerational)
- **[단일세포체학 (Single-cell Omics)](single-cell-omics)** — scRNA-seq · scATAC-seq · multi-modal, cell atlas

### C. 통합 / 응용 분과

기초와 omics의 종합 + 특정 시스템·질환·임상 응용.

- **[시스템생물학 (Systems Biology)](systems-biology)** — 네트워크 모델링, ODE, Flux Balance Analysis(FBA), 합성생물학(Synthetic Biology) 접점
- **[구조생물학 (Structural Biology)](structural-biology)** — X-ray crystallography, NMR, cryo-EM, AlphaFold 혁명, dynamics
- **[면역유전체학 (Immunogenomics)](immunogenomics)** — TCR/BCR repertoire, HLA/MHC, 면역치료 반응 예측
- **[미생물체학 (Microbiomics)](microbiomics)** — 장내·구강·피부·환경 microbiome, 16S vs shotgun, host-microbe 상호작용
- **[암유전체학 (Cancer Genomics)](cancer-genomics)** — Driver vs passenger, mutational signatures, clonality, TCGA·ICGC

---

## 어떻게 읽을 것인가

학문은 외워서가 아니라 **개념의 연결망**으로 익혀야 합니다.

### 처음이라면

**A. 기초 4개를 순서대로** 읽으세요.

```
분자생물학 → 세포생물학 → 유전학 → 진화생물학
```

위 4개를 끝내면 모든 omics 페이지의 첫 100줄은 익숙해집니다.

### Omics 깊이 들어가려면

기초 후, **관심 omics 1-2개를 정독**.

자주 추천하는 묶음:

- **유전 정보 흐름 따라가기**: 유전체학 → 전사체학 → 단백질체학
- **조절 메커니즘 이해**: 기능유전체학 → 후성유전체학 → 단일세포체학
- **시스템 관점**: 대사체학 → 시스템생물학

### 응용 분야 관심사

특정 시스템·질환 관심이면 응용 분야부터 들어가도 됩니다. 단 각 응용 페이지 도입부에서 "필수 선행지식" 을 명시해 두었으니, 막히면 그쪽 먼저.

---

## 페이지 공통 형식

이 트랙의 모든 자식 페이지는 다음 구조를 따릅니다:

1. **분야 개요** — 한 줄로 정의 + 왜 중요한가
2. **역사와 이정표(Milestones)** — 주요 발견·기술 변곡점
3. **핵심 개념** — 단단한 기초 (모든 후속 챕터의 어휘)
4. **세부 영역** — 분과 내 sub-fields
5. **주요 연구 방법** — 실험·계산·통계
6. **현재 미해결 문제** — open questions, 논쟁점
7. **미래 방향** — AI / single-cell / multi-omics 통합 등
8. **참고**: 관련 트랙·교과서·논문

---

## 다른 트랙으로

- [for-bio/](../for-bio/) — Bio 전공자가 AI 도구를 익히기
- [for-ai/](../for-ai/) — AI 엔지니어가 Bio 데이터·작업을 익히기
- [bridge/](../bridge/) — 실제 통합 사례

---

## 갱신 정책

생물학은 사람보다 빠르게 변하지 않지만 omics·AI 결합 분야는 빠릅니다. 각 페이지 하단의 **최종 갱신일** 을 확인하세요. 6개월 이상 갱신 없으면 비판적으로 받아들이세요.
