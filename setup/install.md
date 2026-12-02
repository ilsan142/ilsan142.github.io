---
title: 2. 분석 환경 세팅하기
parent: 환경 설정
layout: default
nav_order: 2
permalink: /setup/install/
description: "Windows에서 WSL2 + Ubuntu + Miniforge(mamba) + JupyterLab 분석 환경을 처음부터 구축하는 가이드."
---

# 분석 환경 세팅하기: WSL2 → Ubuntu → mamba → JupyterLab
{: .no_toc }

Windows PC 한 대로 생명정보학 + AI 분석 환경을 만듭니다. 각 계층이 왜 필요한지는 [1. 왜 이렇게 구성하나](../why/)를 먼저 보세요.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>이 페이지의 목차</summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## 구성 한눈에

| 구성 요소 | 역할 | 이유 |
|---|---|---|
| **WSL2** | Windows 안에서 실행되는 실제 Linux 커널 | 생명정보학 도구(samtools, bwa, STAR, GATK …)는 대부분 Linux 전용 |
| **Ubuntu (LTS)** | Linux 배포판 | 튜토리얼·에러 검색 결과가 가장 많음 |
| **Miniforge (mamba)** | 패키지·환경 관리자 | conda-forge + bioconda 채널 기본, 빠른 의존성 해결, Anaconda 상용 라이선스 문제 없음 |
| **JupyterLab** | 대화형 분석 | Python/R 노트북, Windows 브라우저에서 그대로 접속 |

{: .note }
> 이미 macOS나 Linux를 쓰고 있다면 아래 **3. Miniforge (mamba) 설치**부터 시작하면 됩니다.

---

## 1. WSL2 + Ubuntu 설치

### 1-1. 설치 명령

**PowerShell을 관리자 권한으로** 열고:

```powershell
wsl --install -d Ubuntu-24.04
```

- WSL 기능 활성화 + 가상 머신 플랫폼 + Ubuntu 설치가 한 번에 됩니다.
- 끝나면 **재부팅**.
- 재부팅 후 Ubuntu 창이 뜨면 **Linux 사용자 이름 / 비밀번호**를 정합니다 (Windows 계정과 별개, `sudo` 때 사용).

설치 가능한 배포판 목록은 `wsl --list --online`으로 확인할 수 있습니다.

### 1-2. 확인

```powershell
wsl --list --verbose
```

```
  NAME            STATE           VERSION
* Ubuntu-24.04    Running         2
```

`VERSION`이 **2**여야 합니다. 1이라면:

```powershell
wsl --set-version Ubuntu-24.04 2
wsl --set-default-version 2
```

{: .warning }
> `가상 머신 플랫폼을 사용할 수 없습니다` 류의 에러가 나면 BIOS/UEFI에서
> **Intel VT-x / AMD-V (SVM)** 가상화가 켜져 있는지 확인하세요.

### 1-3. 메모리·CPU 할당 (선택이지만 권장)

WSL2는 기본적으로 호스트 메모리의 50%까지 씁니다. 대용량 BAM/scRNA 데이터를 다루면 조정하세요.
Windows의 `%UserProfile%\.wslconfig` 파일(없으면 생성):

```ini
[wsl2]
memory=24GB        # 예: 32GB PC → 24GB
processors=8
swap=16GB
```

적용은 PowerShell에서:

```powershell
wsl --shutdown
```

### 1-4. Ubuntu 기본 패키지

Ubuntu 터미널에서:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential git curl wget unzip htop
```

### 1-5. 파일 위치 — 가장 흔한 실수

| 경로 | 속도 | 용도 |
|---|---|---|
| `~/` (`/home/<user>/`) | **빠름** | 코드, 환경, 분석 작업 디렉토리 |
| `/mnt/c/`, `/mnt/d/` | **매우 느림** (수~수십 배) | Windows 파일 잠깐 읽기/복사 |

{: .important }
> FASTQ 정렬, `mamba install`, `git` 같이 I/O가 많은 작업은 반드시 **Linux 홈(`~`) 안**에서 하세요.
> Windows 탐색기에서 Linux 파일은 주소창에 `\\wsl$\Ubuntu-24.04\home\<user>` 로 열 수 있습니다.

---

## 2. (선택) 편의 설정

- **Windows Terminal**: Microsoft Store에서 설치 → Ubuntu 프로필이 자동 추가됩니다.
- **VS Code**: Windows에 설치 후 확장 **WSL**을 설치. Ubuntu에서 `code .` 입력하면 WSL에 연결된 창이 열립니다.
- **Git 줄바꿈**: Windows/Linux 혼용 시 CRLF 문제 방지

  ```bash
  git config --global core.autocrlf input
  git config --global user.name  "이름"
  git config --global user.email "you@example.com"
  ```

---

## 3. Miniforge (mamba) 설치

[Miniforge](https://github.com/conda-forge/miniforge)는 conda-forge가 배포하는 최소 설치판으로 **`conda` + `mamba`가 함께 들어 있습니다**.
(예전 Mambaforge는 Miniforge로 통합되어 더 이상 쓰지 않습니다.)

### 3-1. 설치

```bash
cd ~
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh
```

- 라이선스 동의 → 설치 위치 기본값(`~/miniforge3`) → **`conda init` 질문에 `yes`**.
- 터미널을 닫았다 다시 열면 프롬프트 앞에 `(base)`가 붙습니다.

```bash
conda --version
mamba --version
```

### 3-2. 채널 설정 (bioconda 사용 시 필수)

```bash
conda config --add channels bioconda
conda config --add channels conda-forge     # conda-forge가 최우선
conda config --set channel_priority strict
conda config --set auto_activate_base false # (선택) base 자동 활성화 끄기
```

`~/.condarc` 결과:

```yaml
channels:
  - conda-forge
  - bioconda
channel_priority: strict
```

{: .warning }
> `defaults`(Anaconda) 채널을 섞지 마세요. 의존성 충돌의 주원인이고,
> 일정 규모 이상의 기관은 Anaconda 상용 약관 적용 대상일 수 있습니다.

### 3-3. 원칙: base는 비워두고 프로젝트마다 환경

```bash
# 환경 생성 + 설치는 mamba, 활성화는 conda
mamba create -n bio python=3.11 -y
conda activate bio

# 예: 기본 생명정보학 도구
mamba install -y samtools bcftools bedtools fastqc multiqc
# 예: Python 분석 스택
mamba install -y numpy pandas scipy matplotlib seaborn scikit-learn biopython pysam
```

{: .note }
> mamba 2.x에서 `mamba activate`를 쓰려면 별도로 `mamba shell init`이 필요합니다.
> 헷갈리지 않게 **활성화는 `conda activate`, 설치는 `mamba install`** 로 통일하는 걸 권장합니다.

### 3-4. 환경 재현 (공유·논문용)

```bash
# 직접 설치한 패키지만 기록 (플랫폼 간 이식성 좋음)
conda env export --from-history > environment.yml

# 다른 PC에서 그대로 재현
mamba env create -f environment.yml
```

`environment.yml` 예시:

```yaml
name: bio
channels:
  - conda-forge
  - bioconda
dependencies:
  - python=3.11
  - samtools
  - pysam
  - pandas
  - jupyterlab
  - ipykernel
```

### 3-5. 자주 쓰는 명령

| 하려는 것 | 명령 |
|---|---|
| 환경 목록 | `conda env list` |
| 패키지 검색 | `mamba search -c bioconda star` |
| 환경 삭제 | `conda env remove -n bio` |
| 캐시 정리 | `mamba clean --all -y` |

---

## 4. JupyterLab 환경

### 4-1. 구조: Jupyter는 하나, 커널은 환경마다

JupyterLab을 모든 환경에 깔지 말고, **전용 환경 하나**에 설치한 뒤 각 분석 환경을 **커널로 등록**하는 방식이 깔끔합니다.

```
jupyter 환경 ── JupyterLab 실행
   ├─ 커널: bio      (Python 3.11 + pysam …)
   ├─ 커널: scrna    (scanpy …)
   └─ 커널: R        (Seurat / DESeq2 …)
```

```bash
# 1) JupyterLab 전용 환경
mamba create -n jupyter jupyterlab nb_conda_kernels -y

# 2) 각 분석 환경에 커널 패키지만 설치
mamba install -n bio ipykernel -y
```

`nb_conda_kernels`가 `ipykernel`이 들어 있는 conda 환경을 **자동으로 커널 목록에 표시**합니다.
(수동 등록을 원하면: `conda activate bio && python -m ipykernel install --user --name bio --display-name "Python (bio)"`)

### 4-2. R 커널 (선택)

```bash
mamba create -n rbio r-base r-irkernel bioconductor-deseq2 r-tidyverse -y
```

`r-irkernel`이 있으면 `nb_conda_kernels`가 R 커널도 자동으로 인식합니다.

### 4-3. 실행 — Windows 브라우저로 접속

```bash
conda activate jupyter
cd ~/projects          # Linux 홈 안의 작업 폴더
jupyter lab --no-browser
```

출력된 주소를 Windows 브라우저(Chrome/Edge)에 붙여넣습니다:

```
http://localhost:8888/lab?token=abc123...
```

WSL2는 `localhost`를 Windows로 자동 포워딩하므로 별도 설정이 필요 없습니다.

{: .tip }
> VS Code + WSL 확장을 쓰면 `.ipynb`를 VS Code 안에서 바로 열고 커널로 `bio` 환경을 선택할 수도 있습니다.

### 4-4. 끄기

터미널에서 `Ctrl + C` 두 번, 또는 JupyterLab 메뉴 **File → Shut Down**.

---

## 5. (선택) GPU 사용 — AI 모델 돌릴 때

NVIDIA GPU가 있으면 WSL2에서 CUDA를 그대로 씁니다.

1. **Windows**에 최신 NVIDIA 드라이버만 설치합니다.
2. Ubuntu에서 확인:

   ```bash
   nvidia-smi
   ```

3. PyTorch는 conda 환경 안에서 pip로 설치 (CUDA 런타임 포함):

   ```bash
   conda activate bio
   pip install torch   # 설치 명령은 pytorch.org 'Get Started'에서 CUDA 버전에 맞게 확인
   python -c "import torch; print(torch.cuda.is_available())"   # True
   ```

{: .warning }
> **WSL 안에 Linux용 NVIDIA 드라이버를 설치하지 마세요.** WSL은 Windows 드라이버를 그대로 공유해서 쓰는 구조라
> 리눅스 드라이버를 설치하면 오히려 충돌이 납니다.

---

## 6. 문제 해결

| 증상 | 원인 / 해결 |
|---|---|
| `conda: command not found` | `conda init` 안 함 → `~/miniforge3/bin/conda init bash` 후 터미널 재시작 |
| `mamba install`이 너무 느림 / 충돌 | `defaults` 채널 섞임 → `conda config --show channels` 확인, `channel_priority strict` |
| 분석이 유독 느림 | 작업 디렉토리가 `/mnt/c/...` → `~/` 아래로 이동 |
| WSL 메모리 부족으로 프로세스 종료 | `.wslconfig`의 `memory`, `swap` 증가 후 `wsl --shutdown` |
| JupyterLab에 환경이 안 보임 | 해당 환경에 `ipykernel` 설치 여부, `nb_conda_kernels`가 jupyter 환경에 있는지 확인 |
| 브라우저에서 `localhost:8888` 접속 불가 | `jupyter lab --no-browser --ip=0.0.0.0` 로 실행 후 `wsl hostname -I`로 나온 IP로 접속 |
| 시계가 틀어져 `apt`/SSL 에러 | 절전 복귀 후 흔함 → `sudo hwclock -s` 또는 `wsl --shutdown` |

---

## 체크리스트

- [ ] `wsl --list --verbose`에서 VERSION 2
- [ ] 작업 폴더가 `~/` 아래에 있음
- [ ] `mamba --version` 동작, `~/.condarc`에 conda-forge → bioconda, strict
- [ ] 분석 환경(`bio`)과 `jupyter` 환경 분리
- [ ] Windows 브라우저에서 JupyterLab 접속, `bio` 커널 선택 가능
- [ ] (GPU) `torch.cuda.is_available()` → `True`

환경이 준비됐으면 → [3. (선택) GitHub 사용해보기](../github/)로 첫 노트북을 만들어 올려 보거나,
[Bio → AI 트랙](../../for-bio/) 또는 [AI → Bio 트랙](../../for-ai/)으로.
