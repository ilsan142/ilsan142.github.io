# Bioinformatics × AI Engineers

AI를 잘 쓰고 싶은 **생명정보학 전공자** 와, 생명정보학에 발을 들이려는 **AI 엔지니어**
양쪽을 위한 한국어 양방향 가이드.

## 처음이라면

분석 환경부터 → [환경 설정](https://ilsan142.github.io/setup/) (WSL2 · mamba · JupyterLab · GitHub)

## 사이트 구조

```
/
├── index.md                 # 랜딩 (두 트랙 진입점)
├── setup/                   # 환경 설정 (두 트랙 공통 출발점)
│   ├── why.md               # 왜 이렇게 구성하나 — 툴·의존성·계층별 해법
│   ├── install.md           # WSL2 · Ubuntu · Miniforge(mamba) · JupyterLab 설치
│   └── github.md            # (선택) JupyterLab 노트북 → Git → GitHub 업로드
├── for-bio/                 # Bio 전공자 → AI 트랙
│   ├── coding-agents.md     # Claude Code · Cursor · Codex 입문
│   ├── bio-ai-models.md     # AlphaFold · ESM · Boltz · Evo · scGPT ...
│   ├── agents-mcp.md        # Agent · MCP · Harness 아키텍처
│   └── workflows.md         # 실전 사용 패턴
├── for-ai/                  # AI 엔지니어 → Bio 트랙
│   ├── mental-model.md      # 생물학의 사고 구조 (DNA → RNA → 단백질 → 표현형)
│   ├── data/                # 데이터 종류별 (omics 트리)
│   │   ├── genomics.md
│   │   ├── transcriptomics.md
│   │   ├── proteomics.md
│   │   ├── single-cell.md
│   │   ├── structural.md
│   │   └── others.md
│   └── tasks/               # 분석 작업별
│       ├── sequence-analysis.md
│       ├── variant-calling.md
│       ├── expression-analysis.md
│       ├── structure-prediction.md
│       └── clinical.md
├── bio-fields/              # 생물학 분야별 심층 레퍼런스 (16개 분야)
│   ├── molecular-biology.md · cell-biology.md · genetics.md
│   ├── genomics.md · transcriptomics.md · proteomics.md · metabolomics.md
│   ├── epigenomics.md · functional-genomics.md · single-cell-omics.md
│   ├── structural-biology.md · systems-biology.md · evolutionary-biology.md
│   └── cancer-genomics.md · immunogenomics.md · microbiomics.md
├── bridge/                  # 두 분야 통합 케이스 스터디
│   ├── case-rnaseq.md                # Claude Code로 RNA-seq 파이프라인
│   ├── case-protein-design.md        # 단백질 설계
│   ├── case-variant-clinical.md      # 변이 → 임상 해석
│   ├── case-singlecell-annotation.md # scRNA-seq 세포 주석
│   └── case-liquid-biopsy.md         # 액체생검
├── misc/                    # 잡다한 지식
│   └── ai-engineering-evolution.md   # 프롬프트 → 컨텍스트 → 하네스 → 루프 → 그래프
└── omc-guide/               # 별도 가이드 (oh-my-claudecode)
    └── index.html
```

## 로컬 미리보기

```bash
# Ruby + bundler 필요
bundle install
bundle exec jekyll serve
# → http://localhost:4000
```

## 배포

GitHub User Page (`ilsan142.github.io`) 로 배포 — push 하면 자동 빌드.

- URL: <https://ilsan142.github.io>
- Source: **Settings → Pages → Source: Deploy from a branch (main / root)**
  또는 Actions 빌드 — `remote_theme` 사용 중이므로 둘 다 가능.

## 기여

콘텐츠 제안이나 오류 제보는 Issues/PR 환영.
콘텐츠 라이선스는 CC BY-SA 4.0, 사이트 빌드 설정은 MIT.
