---
title: 3. (선택) GitHub 사용해보기
parent: 환경 설정
layout: default
nav_order: 3
permalink: /setup/github/
description: "JupyterLab에서 분석 노트북을 만들고 Git으로 기록한 뒤 GitHub에 업로드하는 첫 실습."
---

# (선택) GitHub 사용해보기
{: .no_toc }

JupyterLab에서 노트북을 하나 만들고, Git으로 기록해서 GitHub에 올려 봅니다. 처음부터 끝까지 따라 하면 20분 정도 걸립니다.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 왜 분석에 Git/GitHub을 쓰나

| 문제 | Git/GitHub으로 해결 |
|---|---|
| `analysis_final_v2_진짜최종.ipynb` | 파일은 하나, 변경 이력은 Git이 관리 |
| "지난주엔 결과가 달랐는데 뭘 바꿨지?" | `git diff`, `git log`로 바뀐 부분 확인 |
| 노트북이 망가졌다 | 이전 커밋으로 되돌리기 |
| 동료·지도교수와 코드 공유 | 저장소 링크 하나로 공유, GitHub에서 노트북이 바로 보임 |
| 논문 재현성 (Code availability) | 공개 저장소 + `environment.yml` |
| AI 코딩 에이전트 사용 | Claude Code·Codex가 바꾼 내용을 커밋 단위로 검토하고 되돌릴 수 있음 |

### 꼭 알아야 할 용어

| 용어 | 의미 |
|---|---|
| **Git** | 내 PC에서 파일 변경 이력을 기록하는 프로그램 |
| **GitHub** | Git 저장소를 인터넷에 올려 두고 공유하는 서비스 |
| **커밋 (commit)** | "이 시점의 상태를 저장" 하는 스냅샷 하나. 메시지를 붙여서 남김 |
| **푸시 (push)** | 내 PC의 커밋을 GitHub로 올리기 |

```mermaid
flowchart LR
  A[JupyterLab에서<br/>파일 작성·저장] -->|git add| B[스테이징<br/>올릴 파일 선택]
  B -->|git commit| C[로컬 저장소<br/>내 PC 이력]
  C -->|git push| D[GitHub<br/>원격 저장소]
```

{: .note }
> 이 페이지는 [2. 분석 환경 세팅하기](../install/)를 마쳐서 WSL2 + `jupyter` 환경 + `bio` 환경이 준비된 상태를 가정합니다.

---

## 1. 준비

### 1-1. GitHub 계정

[github.com](https://github.com)에서 가입합니다. 학교·기관 이메일로 가입하면 [GitHub Education](https://education.github.com) 혜택을 신청할 수 있습니다.

### 1-2. Git 기본 설정 (처음 한 번)

Ubuntu 터미널에서:

```bash
git config --global user.name  "Hong Gildong"
git config --global user.email "you@example.com"   # GitHub 가입 이메일
git config --global init.defaultBranch main
git config --global core.autocrlf input
```

{: .tip }
> 이메일을 공개하고 싶지 않다면 GitHub **Settings → Emails**에 있는
> `숫자+아이디@users.noreply.github.com` 주소를 대신 써도 됩니다.

### 1-3. GitHub CLI(`gh`) 설치와 로그인

GitHub 인증을 가장 쉽게 처리하는 방법은 공식 CLI `gh`를 쓰는 것입니다.

```bash
sudo apt install -y gh
gh auth login
```

질문에는 다음과 같이 답합니다:

```
? Where do you use GitHub?                    GitHub.com
? What is your preferred protocol for Git?    HTTPS
? Authenticate Git with your GitHub credentials? Yes
? How would you like to authenticate?         Login with a web browser
```

화면에 나온 8자리 코드를 복사 → Windows 브라우저에서 `https://github.com/login/device`를 열고 코드 입력 → 승인.

```bash
gh auth status     # ✓ Logged in to github.com 이 보이면 성공
```

{: .note }
> GitHub은 2021년부터 `git push` 때 **계정 비밀번호를 받지 않습니다**.
> `gh auth login`이 토큰을 대신 관리해 주므로 따로 토큰을 만들 필요가 없습니다.
> (SSH 키 방식을 선호하면 `gh auth login`에서 프로토콜을 SSH로 고르면 키 생성·등록까지 함께 처리됩니다.)

---

## 2. 프로젝트 폴더 만들기

```bash
mkdir -p ~/projects/deg-demo
cd ~/projects/deg-demo
git init
```

`git init`은 이 폴더를 Git 저장소로 만듭니다 (숨김 폴더 `.git/`이 생김).

추천 폴더 구조:

```
deg-demo/
├── README.md          ← 프로젝트 설명
├── environment.yml    ← 재현용 환경
├── .gitignore         ← Git이 무시할 파일 목록
├── notebooks/         ← 분석 노트북
├── data/              ← 원본 데이터 (Git에 올리지 않음)
└── results/           ← 그림·표 결과
```

```bash
mkdir -p notebooks data results
```

---

## 3. JupyterLab에서 파일 만들기

### 3-1. JupyterLab 실행

```bash
conda activate jupyter
cd ~/projects/deg-demo
jupyter lab --no-browser
```

출력된 `http://localhost:8888/lab?token=...` 주소를 Windows 브라우저로 엽니다.
왼쪽 파일 브라우저에 `notebooks/`, `data/`, `results/` 폴더가 보입니다.

{: .tip }
> 아래 git 명령은 JupyterLab 안에서도 실행할 수 있습니다. **File → New → Terminal**을 열면 같은 폴더의 터미널이 뜹니다.

### 3-2. 노트북 만들기

1. 왼쪽에서 `notebooks/` 폴더를 더블클릭해 들어갑니다.
2. **Launcher**에서 `bio` 환경 커널(예: *Python [conda env:bio]*)을 클릭합니다.
3. 새로 생긴 `Untitled.ipynb`를 우클릭 → **Rename** → `01_volcano_plot.ipynb`.

`bio` 환경에 pandas, matplotlib이 없다면 먼저 설치합니다:

```bash
mamba install -n bio -y pandas numpy matplotlib
```

### 3-3. 예시 분석 — 가상의 DEG 결과로 volcano plot 그리기

셀 4개를 차례로 입력하고 각각 `Shift + Enter`로 실행합니다.

**셀 1 — Markdown 셀** (셀 종류를 *Code*에서 *Markdown*으로 바꿈)

```markdown
# Volcano plot 실습
가상의 차등 발현(DEG) 결과를 만들고 volcano plot을 그린다.
기준: padj < 0.05, |log2FC| > 1
```

**셀 2 — 가상 데이터 생성**

```python
import numpy as np
import pandas as pd

rng = np.random.default_rng(42)          # 시드 고정 → 누가 돌려도 같은 결과
n = 2000
df = pd.DataFrame({
    "gene": [f"GENE{i:04d}" for i in range(n)],
    "log2FC": rng.normal(0, 1.2, n),
})
# |log2FC|가 클수록 p-value가 작아지도록 가상으로 생성
df["padj"] = np.clip(rng.uniform(0, 1, n) ** (1 + 4 * df["log2FC"].abs()), 1e-300, 1)
df.head()
```

**셀 3 — 유의한 유전자 분류**

```python
up   = (df["padj"] < 0.05) & (df["log2FC"] >  1)
down = (df["padj"] < 0.05) & (df["log2FC"] < -1)
df["status"] = np.select([up, down], ["up", "down"], default="ns")
df["status"].value_counts()
```

**셀 4 — Volcano plot 저장**

```python
import matplotlib.pyplot as plt

colors = {"up": "tab:red", "down": "tab:blue", "ns": "lightgrey"}
fig, ax = plt.subplots(figsize=(6, 5))
for s, sub in df.groupby("status"):
    ax.scatter(sub["log2FC"], -np.log10(sub["padj"]), s=6, c=colors[s], label=f"{s} ({len(sub)})")
ax.axhline(-np.log10(0.05), ls="--", c="k", lw=0.8)
ax.axvline(-1, ls="--", c="k", lw=0.8)
ax.axvline( 1, ls="--", c="k", lw=0.8)
ax.set_xlabel("log2 fold change")
ax.set_ylabel("-log10 adjusted p-value")
ax.legend()
fig.savefig("../results/volcano.png", dpi=150, bbox_inches="tight")
plt.show()
```

`Ctrl + S`로 저장합니다. `results/volcano.png`가 생긴 것을 왼쪽 파일 브라우저에서 확인합니다.

### 3-4. README.md 만들기

프로젝트 루트(`deg-demo/`)로 돌아가서 **File → New → Markdown File** → 이름을 `README.md`로 바꾸고:

```markdown
# DEG demo

가상의 차등 발현 결과로 volcano plot을 그리는 실습 프로젝트.

## 실행 방법
mamba env create -f environment.yml
conda activate bio
jupyter lab  # notebooks/01_volcano_plot.ipynb 실행

## 결과
![volcano](results/volcano.png)
```

### 3-5. 환경 파일 저장

터미널에서:

```bash
conda env export -n bio --from-history > environment.yml
```

---

## 4. `.gitignore` — 올리면 안 되는 것 먼저 정하기

**커밋하기 전에** 만드는 것이 중요합니다. 한번 커밋한 파일은 지워도 이력에 남습니다.

JupyterLab에서 **File → New → Text File** → 이름 `.gitignore`
(점으로 시작하는 파일은 숨김 파일이라, 왼쪽 파일 브라우저에 안 보이면 터미널에서 `nano .gitignore`로 만들어도 됩니다):

```gitignore
# Jupyter 자동 저장본
.ipynb_checkpoints/

# 원본·대용량 데이터
data/
*.fastq.gz
*.fq.gz
*.bam
*.bai
*.cram
*.vcf.gz
*.h5ad
*.rds

# 비밀 정보
.env
*.key

# OS
.DS_Store
Thumbs.db
```

{: .warning }
> **GitHub에 절대 올리면 안 되는 것**
> - **환자·피험자 데이터, 개인정보**가 들어간 파일 (비공개 저장소라도 안 됨, 기관 IRB·보안 규정 확인)
> - **API 키, 토큰, 비밀번호** (`.env` 등)
> - **대용량 파일**: GitHub은 100MB가 넘는 파일을 거부합니다. FASTQ/BAM은 Git 대상이 아닙니다.
>   데이터는 GEO·SRA·Zenodo·기관 스토리지에 두고, 저장소에는 **받는 방법(스크립트·링크)**만 남기세요.

---

## 5. 커밋하기

JupyterLab 터미널(또는 Ubuntu 터미널)에서 `~/projects/deg-demo`로 이동한 상태로:

```bash
git status
```

```
Untracked files:
        .gitignore
        README.md
        environment.yml
        notebooks/
        results/
```

`data/`와 `.ipynb_checkpoints/`가 목록에 **없으면** `.gitignore`가 제대로 동작하는 것입니다.

```bash
git add .                                  # 변경된 파일 전부 스테이징
git commit -m "Add volcano plot demo notebook"
git log --oneline                          # 커밋 확인
```

{: .tip }
> 커밋 메시지는 **"무엇을 했는지"** 를 짧게. `수정`, `asdf` 대신
> `Add QC notebook`, `Fix padj threshold to 0.05` 처럼 나중에 `git log`만 봐도 알 수 있게 씁니다.

---

## 6. GitHub에 업로드하기

### 방법 A — `gh`로 한 줄 (추천)

```bash
gh repo create deg-demo --private --source=. --push
```

- `--private`: 비공개 저장소 (공개하려면 `--public`)
- `--source=.`: 현재 폴더를 저장소로 사용
- `--push`: 만들자마자 커밋을 업로드

끝나면 출력된 주소(`https://github.com/<아이디>/deg-demo`)를 브라우저에서 열어 봅니다.

### 방법 B — 웹에서 저장소를 만들고 연결

1. GitHub 오른쪽 위 **+ → New repository** → 이름 `deg-demo` → **README 추가 체크는 해제** → Create.
2. 안내 화면의 명령을 터미널에서 실행:

```bash
git remote add origin https://github.com/<아이디>/deg-demo.git
git push -u origin main
```

### 확인

GitHub 저장소 페이지에서:

- `README.md`가 첫 화면에 렌더링되고 volcano plot 이미지가 보입니다.
- `notebooks/01_volcano_plot.ipynb`를 클릭하면 **코드와 실행 결과 그림이 그대로** 보입니다.
- `data/` 폴더는 올라가지 않았습니다.

---

## 7. 수정하고 다시 올리기 — 매일 쓰는 흐름

노트북에서 기준을 `|log2FC| > 1.5`로 바꾸고 다시 실행·저장했다고 합시다.

```bash
git status                 # 바뀐 파일 확인
git diff --stat            # 얼마나 바뀌었는지
git add notebooks/01_volcano_plot.ipynb results/volcano.png
git commit -m "Raise log2FC threshold to 1.5"
git push
```

처음 한 번 `gh repo create … --push` 또는 `git push -u origin main`을 했다면, 그다음부터는 **`git push`만** 치면 됩니다.

다른 PC나 서버에서 이어서 작업할 때:

```bash
gh repo clone deg-demo     # 처음 한 번 (또는 git clone <주소>)
git pull                   # 이후 작업 시작 전마다 최신 상태 받기
```

| 하고 싶은 것 | 명령 |
|---|---|
| 상태 확인 | `git status` |
| 이력 보기 | `git log --oneline` |
| 마지막 커밋 이후 변경 내용 | `git diff` |
| 저장 안 한 변경 버리기 (파일 하나) | `git restore <파일>` |
| 특정 시점 파일 꺼내 보기 | `git show <커밋ID>:<파일>` |

---

## 8. (선택) JupyterLab에서 클릭으로 Git 쓰기

명령어가 부담스럽다면 `jupyterlab-git` 확장을 설치합니다:

```bash
mamba install -n jupyter -y jupyterlab-git
```

JupyterLab을 다시 시작하면 왼쪽 사이드바에 **Git 아이콘**이 생기고, 변경 파일 확인 → 스테이징 → 커밋 메시지 입력 → 푸시를 클릭으로 할 수 있습니다.

{: .note }
> `.ipynb`는 내부적으로 JSON이라 실행 결과(그림, 출력)까지 파일에 들어갑니다.
> 그래서 `git diff`가 길고 읽기 어렵습니다. 익숙해지면 노트북 diff를 보기 좋게 보여 주는 `nbdime`
> (`mamba install -n jupyter nbdime`)이나 커밋 전에 출력을 지워 주는 `nbstripout`을 고려해 보세요.

---

## 9. 문제 해결

| 증상 | 원인 / 해결 |
|---|---|
| `Author identity unknown` | 1-2의 `git config --global user.name / user.email` 미설정 |
| `push` 때 사용자명·비밀번호를 물어보고 실패 | 비밀번호 인증은 막혀 있음 → `gh auth login` 후 다시 시도 |
| `remote origin already exists` | 이미 연결됨 → `git remote -v`로 확인, 주소가 틀리면 `git remote set-url origin <주소>` |
| `rejected … (fetch first)` | GitHub 쪽에 내 PC에 없는 커밋이 있음 (웹에서 README 생성 등) → `git pull --rebase` 후 `git push` |
| `File … exceeds GitHub's file size limit of 100 MB` | 대용량 파일 커밋됨 → `.gitignore`에 추가, `git rm --cached <파일>` 후 커밋 수정. 이미 여러 커밋에 퍼졌으면 이력 정리 필요 |
| 데이터 파일이 `git status`에 계속 보임 | `.gitignore`를 나중에 만든 경우 → `git rm -r --cached data/` 후 커밋 |
| `.gitignore`가 JupyterLab에 안 보임 | 숨김 파일 → 터미널에서 `ls -a`로 확인, 편집은 `nano .gitignore` |

---

## 체크리스트

- [ ] `gh auth status`에서 로그인 확인
- [ ] `.gitignore`를 첫 커밋 **전에** 만들었고 `data/`가 제외됨
- [ ] JupyterLab에서 만든 노트북과 결과 그림이 커밋됨
- [ ] GitHub 저장소 페이지에서 README와 노트북이 보임
- [ ] 수정 → `add` → `commit` → `push` 흐름을 한 번 더 해 봄

다음 단계 → [Bio → AI 트랙: Coding Agents 입문](../../for-bio/coding-agents) — 이제 이 저장소에서 Claude Code·Codex에게 분석을 맡겨 볼 수 있습니다.
