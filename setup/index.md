---
title: 환경 설정
layout: default
nav_order: 1.5
has_children: true
permalink: /setup/
description: "두 트랙 공통 출발점 — 생명정보학 + AI 분석 환경을 왜, 어떻게 구성하는가."
---

# 환경 설정
{: .no_toc }

두 트랙 공통 출발점. 분석 한 줄을 돌리기 전에 **어떤 도구가 무엇에 의존하는지** 이해하고,
그에 맞춰 환경을 구축합니다.
{: .fs-6 .fw-300 }

| 순서 | 페이지 | 내용 |
|---|---|---|
| 1 | [왜 이렇게 구성하나](why/) | 분석에 필요한 툴, 그 툴들의 디펜던시, 그래서 생기는 문제와 계층별 해법 |
| 2 | [분석 환경 세팅하기](install/) | Windows → WSL2 → Ubuntu → Miniforge(mamba) → JupyterLab 실제 설치 |
| 3 | [(선택) GitHub 사용해보기](github/) | JupyterLab에서 노트북을 만들고 Git으로 커밋해 GitHub에 업로드 |

```mermaid
flowchart LR
  A[Windows] --> B[WSL2 + Ubuntu<br/>Linux 실행 환경]
  B --> C[Miniforge / mamba<br/>패키지·환경 관리]
  C --> D1[env: bio<br/>CLI 툴 + Python]
  C --> D2[env: rbio<br/>R / Bioconductor]
  C --> D3[env: ai<br/>PyTorch + CUDA]
  C --> J[env: jupyter<br/>JupyterLab]
  J -. 커널 .-> D1
  J -. 커널 .-> D2
  J -. 커널 .-> D3
```

{: .tip }
> 설치만 빨리 끝내고 싶다면 [2. 분석 환경 세팅하기](install/)로 바로 가도 됩니다.
> 하지만 설치 중 에러가 나면 대부분 [1. 왜 이렇게 구성하나](why/)에 설명된 의존성 문제입니다.
