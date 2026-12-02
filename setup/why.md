---
title: 1. 왜 이렇게 구성하나
parent: 환경 설정
layout: default
nav_order: 1
permalink: /setup/why/
description: "생명정보학·AI 분석 툴과 그 의존성, 그리고 WSL·conda·환경 분리·Jupyter 구조가 필요한 이유."
---

# 왜 이렇게 구성하나
{: .no_toc }

"pip install 하면 되는 거 아냐?"에 대한 답. 분석 툴이 **무엇으로 만들어졌고 무엇에 의존하는지**를 보면 환경을 왜 이렇게 구성해야 하는지 자연스럽게 이해됩니다.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 1. 분석에 실제로 쓰는 툴

생명정보학 분석 하나(예: RNA-seq)는 **여러 언어로 만든 툴을 줄줄이 이어 붙인 것**입니다.

```mermaid
flowchart LR
  F[FASTQ] -->|FastQC · fastp<br/>Java · C| Q[QC/트리밍]
  Q -->|STAR · HISAT2<br/>C++| B[BAM 정렬]
  B -->|samtools<br/>C + htslib| S[정렬/인덱싱]
  S -->|featureCounts · salmon<br/>C · C++| C[count matrix]
  C -->|DESeq2<br/>R/Bioconductor| D[DEG]
  C -->|pandas · scanpy<br/>Python| P[시각화·ML]
  P -->|PyTorch<br/>Python + CUDA| M[AI 모델]
```

이걸 종류별로 나누면:

| 분류 | 대표 툴 | 개발 언어 | 주요 용도 |
|---|---|---|---|
| **CLI 바이너리** | samtools, bcftools, bedtools, bwa, bowtie2, STAR, minimap2, salmon | C / C++ | 정렬, 변이, 파일 조작 |
| **JVM 툴** | GATK, Picard, FastQC, Nextflow | Java | 변이 콜링, QC, 파이프라인 |
| **Python 라이브러리** | pysam, Biopython, pandas, scanpy, anndata | Python (+ C 확장) | 후처리, 단일세포, 스크립트 |
| **R / Bioconductor** | DESeq2, edgeR, Seurat, limma, clusterProfiler | R (+ C++/Fortran) | 통계, 발현 분석 |
| **AI / 딥러닝** | PyTorch, JAX, transformers, ESM, scGPT | Python + CUDA | 단백질·서열·세포 모델 |
| **워크플로우** | Snakemake, Nextflow | Python / Java | 위 툴들을 묶어 자동 실행 |
| **인터랙티브** | JupyterLab, RStudio | — | 탐색·시각화·보고 |

{: .important }
> 핵심은 **한 분석 안에 C, Java, Python, R, CUDA가 동시에 등장한다**는 것.
> 그래서 Python 전용 도구(pip, venv)만으로는 환경을 완성할 수 없습니다.

---

## 2. 그 툴들이 기대는 디펜던시

툴은 단독으로 실행되지 않습니다. 겉으로 보이지 않는 **시스템 라이브러리·런타임**이 밑에 깔려 있습니다.

| 툴 | 필요한 것 (디펜던시) | 없거나 버전이 맞지 않으면 |
|---|---|---|
| samtools / bcftools | **htslib**, zlib, bzip2, xz(lzma), libcurl, openssl | `error while loading shared libraries: libhts.so` |
| pysam | Python + **htslib**를 C로 컴파일한 바인딩 | pip 설치 시 컴파일 실패 (`gcc`, 헤더 없음) |
| STAR, bwa, minimap2 | C/C++ 컴파일러, libstdc++, zlib | `GLIBCXX_3.4.xx not found` |
| GATK 4 | **Java 17** (정확한 메이저 버전) | `UnsupportedClassVersionError` |
| Nextflow | Java 11–21 | 실행 자체 불가 |
| scanpy | numpy, scipy, anndata, **igraph · leidenalg (C 라이브러리)** | 클러스터링 단계에서 import 에러 |
| DESeq2 / Seurat | 특정 R 버전 + Bioconductor 릴리스 + C++/Fortran 컴파일러 | `package ‘X’ is not available for this version of R` |
| PyTorch (GPU) | **CUDA runtime, cuDNN**, GPU 드라이버 | `torch.cuda.is_available() == False` |
| AlphaFold·ESM 계열 | PyTorch 또는 JAX 특정 버전, 대용량 가중치 | 버전 불일치로 모델 로드 실패 |

{: .note }
> 같은 htslib를 samtools, bcftools, pysam이 **공유**합니다. 한쪽이 htslib 1.17을, 다른 쪽이 1.21을 요구하면
> 한 환경에 둘 다 깔 수 없습니다. 이것이 흔히 말하는 **dependency hell**입니다.

### 흔히 부딪히는 충돌 사례

| 상황 | 충돌 |
|---|---|
| 오래된 논문 재현용 툴 + 최신 scanpy | numpy 1.x vs 2.x |
| GATK(Java 17) + 구버전 Picard(Java 8) | Java 메이저 버전 |
| Seurat v5 + 다른 프로젝트의 Seurat v4 코드 | R 패키지 API |
| PyTorch 2.x(CUDA 12) + 구버전 TensorFlow(CUDA 11) | CUDA 런타임 |
| 시스템 Python(apt) 위에 `sudo pip install` | OS 도구가 깨짐 |

---

## 3. 그래서 계층을 나눈다

각 문제를 한 계층씩 맡아서 해결합니다.

| 계층 | 해결하는 문제 | 우리가 쓰는 것 |
|---|---|---|
| **① OS** | 툴 대부분이 Linux 전용 / Linux에서만 테스트됨 | **WSL2 + Ubuntu** |
| **② 패키지 관리자** | Python 밖의 디펜던시(C 라이브러리, Java, R, CUDA)까지 설치 | **conda (mamba)** |
| **③ 채널** | 생명정보학 툴을 미리 컴파일된 형태로 받기 | **conda-forge + bioconda** |
| **④ 환경 분리** | 프로젝트마다 다른 버전 요구 | **프로젝트별 conda env** |
| **⑤ 인터페이스** | 여러 환경을 한 곳에서 대화형으로 사용 | **JupyterLab + 커널** |

### ① 왜 Linux (WSL2)인가

- bioconda 패키지는 **linux-64**가 1순위 지원 대상이고, Windows 네이티브 빌드는 대부분 없습니다.
- HPC 클러스터, 클라우드, Docker 모두 Linux → 로컬에서 짠 스크립트가 **서버에서 그대로** 실행됩니다.
- WSL2는 가상화된 **실제 Linux 커널**이라 Cygwin/Git Bash와 달리 바이너리가 그대로 실행됩니다.
- Windows 파일, 브라우저, VS Code와는 그대로 연결됩니다 → 듀얼부팅 불필요.

### ② 왜 pip가 아니라 conda (mamba)인가

| | pip + venv | conda / mamba | Docker |
|---|---|---|---|
| Python 패키지 | ✅ | ✅ | ✅ |
| C 라이브러리 (htslib, zlib) | ❌ 시스템에 의존 | ✅ 환경 안에 설치 | ✅ |
| Java / R / CUDA runtime | ❌ | ✅ | ✅ |
| CLI 툴 (samtools, STAR) | ❌ | ✅ bioconda | ✅ |
| sudo 필요 | 없음 | **없음** | 보통 필요 |
| 대화형 분석 편의 | 좋음 | 좋음 | 번거로움 |
| 재현성 | 중 | 상 | 최상 |

- conda는 **언어와 무관하게** 바이너리 패키지를 관리합니다. samtools와 그 htslib, Java 17, R 4.4가 모두 "그냥 패키지"입니다.
- **mamba**는 conda와 같은 패키지를 쓰되 의존성 계산(solver)이 훨씬 빠른 구현체입니다. 수십 개 bio 툴을 한꺼번에 깔 때 체감 차이가 큽니다.
- 홈 디렉토리에 설치되므로 **서버에서 root 권한 없이도** 같은 방식으로 씁니다.
- Docker/Singularity는 파이프라인 배포·HPC 실행 단계에서 함께 쓰는 보완재입니다 (conda를 대체하지 않음).

{: .tip }
> conda 환경 안에서 pip를 써도 됩니다. 단, **conda로 먼저 최대한 깔고, 없는 것만 pip**으로.
> 순서를 반대로 하면 conda가 pip가 깐 패키지를 모르고 덮어씁니다.

### ③ 왜 Miniforge + conda-forge + bioconda인가

- **bioconda**: 1만 개가 넘는 생명정보학 툴을 미리 빌드해 둔 채널. 대신 **conda-forge를 기반 라이브러리로 쓰도록** 만들어져 있습니다.
- 그래서 채널 순서는 반드시 `conda-forge` → `bioconda`, 우선순위는 `strict`. 순서가 잘못되면 htslib 같은 공용 라이브러리 버전이 섞여 깨집니다.
- **Miniforge**는 처음부터 conda-forge만 쓰도록 설정된 최소 설치판이라 이 조건을 기본으로 만족하고, mamba가 함께 들어 있습니다.
- Anaconda `defaults` 채널은 conda-forge와 빌드 방식이 달라 섞으면 충돌하고, 일정 규모 이상 기관은 상용 약관 적용 대상일 수 있습니다.

### ④ 왜 환경을 쪼개는가

```
base        ← 아무것도 안 깔기 (conda/mamba 자체만)
jupyter     ← JupyterLab만
bio         ← samtools, pysam, pandas …        (Python 3.11)
rbio        ← R 4.4 + DESeq2, Seurat …
ai          ← PyTorch + CUDA 12, transformers …
paper2023   ← 특정 논문 재현용 고정 버전
```

- **충돌 격리**: numpy 1.x가 필요한 툴과 2.x가 필요한 툴이 서로를 망가뜨리지 않습니다.
- **복구가 쉬움**: 망가지면 `conda env remove` 후 다시 만들면 끝. base를 망가뜨리면 conda 전체를 재설치해야 합니다.
- **재현성**: 환경 하나 = `environment.yml` 하나 → 논문·동료·서버에 그대로 전달.
- **의존성 계산 속도**: 환경이 작을수록 mamba가 버전 조합을 빨리 찾습니다.

### ⑤ 왜 JupyterLab을 따로 두는가

- JupyterLab 자체도 수십 개의 패키지(tornado, nodejs 확장 등)에 의존합니다. 분석 환경마다 깔면 **분석 패키지와 충돌**할 수 있습니다.
- **Jupyter는 하나, 커널은 여러 개** 구조면 한 브라우저 탭에서 Python(bio), R(rbio), GPU(ai) 노트북을 번갈아 열 수 있습니다.
- JupyterLab을 업데이트해도 분석 환경은 그대로 → 결과가 바뀌지 않습니다.

---

## 4. 정리: 문제 → 해법 대응표

| 이런 문제가 생기면 | 이 계층이 막아줌 |
|---|---|
| "Windows용 samtools가 없어요" | ① WSL2 |
| "`libhts.so`를 못 찾아요", "gcc가 없어서 pysam 설치 실패" | ② conda |
| "bioconda에서 설치했는데 import가 깨져요" | ③ 채널 순서 / strict |
| "새 툴 깔았더니 기존 분석이 안 돌아요" | ④ 환경 분리 |
| "노트북마다 다른 환경을 쓰고 싶어요" | ⑤ Jupyter 커널 |
| "서버/동료 PC에서 결과가 달라요" | ④ `environment.yml` (+ 필요시 컨테이너) |

이제 실제로 구축해 봅니다 → [2. 분석 환경 세팅하기](../install/)
