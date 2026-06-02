---
title: Case D. Single-cell Cell Type Annotation
parent: Bridge 케이스 스터디
nav_order: 4
---

# Case D. Single-cell Cell Type Annotation
{: .no_toc }

scRNA-seq의 cell type 매기기 — foundation model이 "맞다"고 자신만만해도 의심해야 하는 지점.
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
| 대상 독자 | AI/ML 엔지니어 · 면역학자 · 종양 single-cell 연구자 |
| 입력 | 10x Chromium 3' v3 `filtered_feature_bc_matrix.h5` (PBMC ~15K cell) 또는 종양 TIL `.h5ad` |
| 참고 reference | GSE164378 (Hao 2021, 161K PBMC, CITE-seq 8 donor) 또는 GSE176078 (BRCA, Wu 2021) |
| 출력 | `annotated.h5ad` + `annotation_table.csv` + UMAP/dot-plot PDF |
| 전통 방식 소요 | 1~4주 (PhD 학생이 marker 만지작거리기) |
| 에이전트 방식 소요 | 반나절 ~ 1일 (foundation model inference + 검증 사이클) |
| 사람 검증 시간 | 2~4시간 (rare subset, T cell subset, batch artifact 점검) |
| 핵심 도구 체인 | `cellranger` → `scanpy` → `scrublet` → `harmony`/`scVI` → `leiden` → `CellTypist` + `scGPT` + `Azimuth` → 사람 검증 |

{: .important }
> 이 케이스는 [bio-fields/single-cell-omics](../bio-fields/single-cell-omics) 의 카탈로그를
> **annotation 한 단계에 초점을 맞춰 풀 케이스 스터디로 확장** 한 것입니다.
> single-cell 측정 원리·trajectory·perturbation 등은 그 페이지 참조.

---

## 1. 문제 정의

### 시나리오

당신은 종양 면역학 박사후 연구원입니다. 임상팀이 melanoma 환자 12명의 절제 종양
조직을 dissociate해서 10x Chromium 3' v3 (16 sample, 한 sample당 ~10K cell, 총 ~150K cell)
시퀀싱을 끝냈고, 어제 cellranger output 폴더 (`filtered_feature_bc_matrix.h5`)를
공유 스토리지에 올렸습니다. 지도교수가 말합니다.

> "anti-PD-1 responder vs non-responder의 TIL composition을 비교하고 싶어요. 우선
> cell type annotation 부터 깨끗하게 매겨 줘요. T cell subset (CD8 effector / exhausted / Treg)
> 까지. 다음 주 lab meeting에 결과 보고 싶어요."

### 왜 어려운가

**Bulk RNA-seq의 한계** (이전 케이스 A에서 본 것):
- 종양 조직 30% 면역세포 + 60% tumor + 10% stroma의 평균
- "TNF가 높다" → 어느 세포가? T cell? macrophage? 알 수 없음
- responder vs non-responder 차이가 **cell composition** 인지 **cell state** 인지 분리 불가

**Single-cell이 해결하는 것**:
- 세포 하나하나의 transcriptome → cell type별로 분리
- 희귀 subset (CD8 stem-like TCF7+ ~ 종양 1%, anti-PD-1 반응 핵심) 검출 가능

**그러나 annotation 자체가 어렵다**:

1. **세포 분류학(taxonomy) 폭증** — T cell 하나만 25+ subset
   - CD4: Naive · Memory (TCM/TEM/TEMRA) · Th1 · Th2 · Th17 · Tfh · Treg (naive Treg / activated Treg / tissue Treg)
   - CD8: Naive · Memory · Effector · Effector memory · Tissue-resident memory (Trm) · Exhausted (Tex progenitor / Tex terminal) · MAIT · γδ
   - 그 외: NKT, ILC1/2/3, dnT (double-negative)

2. **Rare cell의 함정** — 1% 미만 세포는 cluster로 분리 안 될 수 있음

3. **종양 미세환경의 "intermediate state"** — naive도 exhausted도 아닌 중간; 어느 카탈로그에도 정확히 안 맞음

4. **Cell state vs cell type 혼동** — IFN-stimulated CD8 T cell이 "ISG cluster"로 분리되면 — 새 cell type인가 아니면 state인가?

### Foundation model은 도움 될까

[scGPT](https://www.nature.com/articles/s41592-024-02201-0) (Cui 2023), [Geneformer](https://www.nature.com/articles/s41586-023-06139-9) (Theodoris 2023), [UCE](https://www.biorxiv.org/content/10.1101/2023.11.28.568918) (Rosen 2023) 등은 30M+ 세포로 학습된 transformer입니다. zero-shot으로 embedding 뽑아서 reference에 매핑할 수 있다고 광고합니다.

**도움 되는 경우**:
- 흔한 cell type (PBMC의 T/B/NK/Myeloid) — 거의 즉시
- 새 dataset의 sanity check — "내가 annotation한 거랑 모델이 맞춰주는 거랑 일치하나?"

**도움 안 되는 경우** (혹은 더 위험한 경우):
- Rare subset, novel state, disease-specific (종양 exhausted T cell의 세부)
- 한국인 / 비서구 코호트 — training data 편향
- 종양 세포의 malignant state — 모델이 normal로 잘못 부름

{: .important }
> 2023년 말 Kedzierska et al. ([bioRxiv](https://www.biorxiv.org/content/10.1101/2023.10.16.561085)) — "zero-shot scGPT/Geneformer는 단순 PCA + Harmony보다 일관되게 나은 게 아니다." 이 논쟁은 아직 진행 중. **현재 안전한 입장: foundation model은 보조, 검증은 사람.**

---

## 2. 데이터 · 도구

### 입력

| 자료 | 출처 | 크기 |
|---|---|---|
| `filtered_feature_bc_matrix.h5` × 16 sample | cellranger v8 output | ~2 GB total |
| `samples.csv` (메타: donor, condition, batch, run_date) | 사람 작성 | 1 KB |
| Reference: `pbmc_multimodal.h5seurat` (Hao 2021 CITE-seq, 161K cell) | [Azimuth](https://azimuth.hubmapconsortium.org) | 4 GB |
| (선택) `tabula_sapiens_immune.h5ad` | [CZI CELLxGENE](https://cellxgene.cziscience.com) | 6 GB |

`samples.csv` 예시:

```csv
sample_id,donor,condition,response,batch,run_date
S01,P01,pre_treatment,responder,B1,2025-09-12
S02,P01,post_treatment,responder,B1,2025-10-03
S03,P02,pre_treatment,non_responder,B1,2025-09-12
...
S16,P12,post_treatment,non_responder,B3,2025-11-08
```

### 도구 체인

| 도구 | 역할 | 인터페이스 |
|---|---|---|
| **cellranger** v8 | raw FASTQ → count matrix | CLI |
| **scanpy** (Wolf 2018) | QC, normalize, cluster, plot | Python |
| **Seurat** v5 | R 진영 대안, Azimuth와 결합 | R |
| **scrublet** (Wolock 2019) | doublet detection | Python |
| **CellBender** | ambient RNA 제거 | Python (GPU 권장) |
| **Harmony** (Korsunsky 2019) | linear batch correction | Python/R |
| **scVI** (Lopez 2018) | VAE batch correction + denoising | Python (GPU) |
| **CellTypist** (Domínguez Conde 2022) | logistic regression on Tabula Sapiens | Python |
| **Azimuth** (Hao 2021) | Seurat reference-based mapping | R / web |
| **Symphony** (Kang 2021) | fast reference projection | R |
| **scGPT** (Cui 2023) | transformer, zero-shot embedding | Python (GPU) |
| **Geneformer** (Theodoris 2023) | rank-value transformer, fine-tunable | Python (GPU) |
| **UCE** (Rosen 2023) | cross-species universal embedding | Python (GPU) |
| **scIB** (Luecken 2022) | integration benchmark metrics | Python |

### 출력 구조

```
runs/melanoma_til/
├── qc/
│   ├── multisample_qc.html
│   ├── n_genes_violin.pdf
│   ├── percent_mt_violin.pdf
│   └── scrublet_score.pdf
├── integration/
│   ├── adata_harmony.h5ad
│   ├── adata_scvi.h5ad
│   └── scib_metrics.csv
├── annotation/
│   ├── celltypist_pred.csv          # logistic regression
│   ├── scgpt_pred.csv               # foundation model
│   ├── azimuth_pred.csv             # Seurat reference
│   ├── manual_pred.csv              # 사람이 marker 보고 매김
│   ├── consensus_table.csv          # 4 방법 비교 + 채택 결정
│   └── disagreement_clusters.csv    # 검토 필요 cluster 목록
├── figures/
│   ├── umap_by_method.pdf
│   ├── dotplot_canonical_markers.pdf
│   ├── tcell_subcluster_umap.pdf
│   └── composition_by_condition.pdf
├── annotated.h5ad                    # 최종
└── REPORT.md
```

---

## 3. AI 없이 — Manual marker-based annotation

PhD 학생이 1주~1달 걸리는 전통 흐름. 다음은 박사 2년차 학생의 실제 노트를 정돈한 것.

### Day 1 — 환경과 첫 plot

```python
import scanpy as sc
import scrublet as scr

adata = sc.read_10x_h5("S01/filtered_feature_bc_matrix.h5")
adata.var["mt"] = adata.var_names.str.startswith("MT-")
sc.pp.calculate_qc_metrics(adata, qc_vars=["mt"], inplace=True)

sc.pl.violin(adata, ["n_genes_by_counts", "total_counts", "pct_counts_mt"],
             jitter=0.4, multi_panel=True)
```

여기서 첫 고민: **cutoff 정하기**.

- `n_genes_by_counts > 200` — empty droplet 제거 (default)
- `n_genes_by_counts < 5000` — doublet 의심 (그러나 활성 T cell은 정상 5K 이상)
- `pct_counts_mt < 15` — dying cell 제거 (그러나 cardiomyocyte는 정상 30%, 종양 세포도 가변)

**모든 cutoff에 "그러나"가 붙는다.** 종양 데이터는 dying cell이 정상보다 많을 수 있어서 mt% cutoff를 10? 15? 20? 결정 못 함.

### Day 2-3 — 16 sample 합치기, batch effect와의 싸움

```python
# 16 sample 합치고 batch 컬럼 부여
adatas = {s: sc.read_10x_h5(f"{s}/filtered_feature_bc_matrix.h5") for s in samples}
for s, a in adatas.items():
    a.obs["sample_id"] = s
    a.obs["batch"] = meta.loc[s, "batch"]
adata = sc.concat(adatas.values(), label="sample_id", keys=adatas.keys())

# 표준 흐름
sc.pp.filter_cells(adata, min_genes=200)
sc.pp.normalize_total(adata, target_sum=1e4)
sc.pp.log1p(adata)
sc.pp.highly_variable_genes(adata, n_top_genes=3000, batch_key="batch")
sc.pp.scale(adata, max_value=10)
sc.tl.pca(adata, n_comps=50)
sc.pp.neighbors(adata, n_pcs=30)
sc.tl.umap(adata)
sc.tl.leiden(adata, resolution=0.8)
sc.pl.umap(adata, color=["leiden", "batch", "sample_id"])
```

UMAP을 열어 보니 — **PC1이 condition이 아니라 batch B1/B2/B3로 갈라짐.** 한 cluster가 거의 한 batch로만 차 있음.

→ Harmony 또는 scVI로 batch correction. 둘 다 돌려 보고 어느 게 나은지 결정:

```python
import scanpy.external as sce
sce.pp.harmony_integrate(adata, key="batch")
sc.pp.neighbors(adata, use_rep="X_pca_harmony")
sc.tl.umap(adata)
```

scVI는 더 무겁지만 cell type 보존이 종종 더 좋음 — 학생이 GPU 잡으려고 슬랙에 질문, 답 기다리는 데 반나절.

### Day 4-5 — Cluster마다 marker 보기

```python
sc.tl.rank_genes_groups(adata, "leiden", method="wilcoxon")
sc.pl.rank_genes_groups_dotplot(adata, n_genes=10)
```

이제 cluster마다 top marker 보고 cell type 매김:

| Cluster | Top markers | 학생의 추론 |
|---|---|---|
| 0 | *CD3D*, *CD3E*, *CD4*, *IL7R*, *TCF7* | Naive CD4 T |
| 1 | *CD3D*, *CD8A*, *CD8B*, *GZMK*, *EOMES* | CD8 effector memory |
| 2 | *MS4A1*, *CD79A*, *CD19*, *IGHM* | B cell |
| 3 | *CD14*, *LYZ*, *FCN1*, *S100A8* | CD14+ monocyte |
| 4 | *FCGR3A*, *MS4A7*, *CDKN1C* | CD16+ monocyte |
| 5 | *NKG7*, *GNLY*, *NCAM1*, *KLRD1* | NK |
| 6 | *FCER1A*, *CST3*, *CLEC10A* | cDC2 |
| 7 | *CD3D*, *FOXP3*, *IL2RA*, *CTLA4* | Treg |
| 8 | *CD3D*, *CD8A*, *PDCD1*, *HAVCR2*, *LAG3* | CD8 exhausted |
| 9 | *MKI67*, *TOP2A*, *CD3D* | Proliferating T cell |
| 10 | ??? *MZB1*, *XBP1*, *JCHAIN* | Plasma cell? |
| 11 | *COL1A1*, *DCN*, *LUM* | Fibroblast (종양 stroma) |
| 12 | *PECAM1*, *VWF*, *CDH5* | Endothelial |
| 13 | *MLANA*, *PMEL*, *TYR* | Melanoma cell (malignant) |
| 14 | ??? mixed *CD3D* + *CD14* | **Doublet 의심** |
| 15 | low expression everywhere | **Low quality? Ambient?** |

15, 14는 학생이 "잘 모르겠다" 표시. 지도교수에게 물어보러 감.

### Day 6-10 — T cell subclustering

CD8 T cell 만 따로 빼서 다시 cluster:

```python
tcell = adata[adata.obs["cell_type"].isin(["CD8 T", "CD4 T", "Treg"])].copy()
sc.pp.highly_variable_genes(tcell, n_top_genes=2000)
sc.tl.pca(tcell)
sce.pp.harmony_integrate(tcell, key="batch")
sc.pp.neighbors(tcell, use_rep="X_pca_harmony")
sc.tl.leiden(tcell, resolution=1.2)
sc.tl.umap(tcell)
```

resolution을 0.5 → 0.8 → 1.0 → 1.5 로 바꿔 가며 — 어느 게 "맞나"?

- 0.5: CD8 effector + exhausted가 한 cluster (해상도 부족)
- 0.8: 분리되지만 stem-like (TCF7+)가 안 보임
- 1.2: stem-like 분리되지만 작은 cluster가 너무 많음 (over-clustering 의심)
- 1.5: 한 cluster가 단 하나의 환자 세포로만 차서 batch artifact 같음

**정답이 없다.** 학생은 "1.0이 합리적" 이라고 정하고 진행.

T cell subset annotation:

| Subcluster | TCF7 | LEF1 | GZMB | GZMK | PRF1 | PDCD1 | HAVCR2 | TOX | FOXP3 | 학생 결론 |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | +++ | +++ | - | - | - | - | - | - | - | Naive |
| 1 | ++ | + | - | + | - | - | - | - | - | Central memory |
| 2 | - | - | + | +++ | + | - | - | - | - | Effector memory |
| 3 | - | - | +++ | + | +++ | + | + | + | - | Effector (early exhaustion) |
| 4 | - | - | + | - | + | +++ | +++ | +++ | - | Terminal exhausted |
| 5 | ++ | + | - | - | - | + | + | + | - | **Stem-like exhausted** (drug target!) |
| 6 | + | - | - | + | - | - | - | - | +++ | Treg |
| 7 | mixed | mixed | mixed | mixed | mixed | mixed | mixed | mixed | mixed | **모르겠음** |

Cluster 7이 골치 — 모든 marker가 약하게 섞여 있음. Cycling cell? Doublet? Intermediate state? — 학생이 더 작은 resolution으로 다시 돌리고 다시 본다.

### Day 11-21 — Composition 분석, 그림 다듬기, 보고서

이쯤 되면 한 달이 갑니다. 지도교수는 "왜 이렇게 오래 걸려요?" 묻지만, 학생의 진짜 답은 — **annotation 단계 자체가 PhD의 핵심 학습이고 빠르게 할 수 없다** 입니다.

### 전통 방식의 정직한 문제

1. **Resolution dependency** — leiden 0.8 vs 1.0 결과 다름. 어느 게 진실?
2. **마커 모호함** — 진짜 stem-like exhausted는 TCF7+ PDCD1+ 인데, 학생마다 cutoff가 다름
3. **Rare subset 놓침** — γδ T (TRDC+), MAIT (KLRB1+TRAV1-2+) 같은 1% 세포는 cluster로 안 잡힘
4. **재현성** — 같은 데이터를 다른 학생에게 주면 cell type 명명이 30% 달라짐 ([Clarke et al. 2021](https://www.nature.com/articles/s41596-021-00534-0))

---

## 4. AI와 함께 — Layered annotation

핵심 철학: **scanpy 표준 흐름은 그대로** (QC/cluster는 잘 작동). **annotation 단계에 여러 layer 추가** 해서 cross-check.

### 4.1 환경 — Claude Code에게 한 번

```text
GPU 1장 (RTX 4090 24GB) 워크스테이션에 single-cell annotation 환경 만들어 줘.

- conda env `sc`: scanpy, anndata, scrublet, scvi-tools, harmonypy, celltypist
  - Python 3.11, scanpy >= 1.10
- conda env `scgpt`: scgpt (PyPI), torch + cuda 12.4
  - https://github.com/bowang-lab/scGPT 의 pre-trained whole-human checkpoint 다운로드
- conda env `geneformer`: geneformer (huggingface from ctheodoris/Geneformer)
- R env: Seurat v5, Azimuth, SeuratData 의 pbmcref

sanity check:
- scanpy: pbmc3k tutorial 첫 plot
- scgpt: 100 cell embedding 추출 후 shape 출력
- geneformer: tokenize 100 cell 후 embed shape 출력
- Azimuth: pbmc3k 매핑 결과 cell count 출력

각 단계 명령 echo. 실패하면 멈춤.
```

{: .tip }
> 이 단계는 **omc autopilot** 적합. foundation model 환경은 의존성 충돌이 잦은 단계.
> CUDA mismatch가 가장 흔한 실패 — 각 env가 자기 cuda toolkit을 가져가도록 분리.

### 4.2 표준 scanpy 흐름 — 그대로

QC, doublet, ambient, integration까지는 **AI 없이도 표준화되어 있는 작업**. 그대로 위임:

```text
runs/melanoma_til/raw/ 의 16개 sample_id별 폴더에 cellranger output 있어.
samples.csv 메타데이터 사용해서 다음 흐름:

1. 16 sample 각각 로드 → AnnData concat
2. QC: n_genes_by_counts > 200, < 6000, pct_counts_mt < 20 (종양 데이터라 약간 관대)
3. Scrublet per-sample (doublet score) → score > 0.25 cell 제거
4. CellBender ambient RNA 제거 (sample별 GPU 5분)
5. Normalize total 1e4 → log1p
6. HVG 3000 (batch_key=batch)
7. PCA 50 → Harmony (batch) → neighbors → UMAP → Leiden 0.5/0.8/1.0 세 가지 저장
8. integration/adata_harmony.h5ad 저장
9. scVI도 병렬로 돌려서 integration/adata_scvi.h5ad 저장 (max_epochs=200)
10. scIB metrics (silhouette, NMI, ARI per batch) 계산 → integration/scib_metrics.csv

각 단계 cell count 출력. QC plot은 figures/qc/ 에.
```

여기까지가 30분~1시간 (CellBender가 가장 오래). 사람은 다른 일.

### 4.3 4-way annotation — 핵심 단계

이제 annotation을 **4가지 방법으로 동시에** 매기고 일치 여부를 본다.

```text
integration/adata_harmony.h5ad 와 adata_scvi.h5ad 두 가지로 다음을 다 돌려 줘:

(a) Manual marker-based: 
    아래 canonical marker dict 로 sc.tl.score_genes 점수 매기고, leiden cluster별 평균 점수
    최댓값으로 1차 annotation. results/annotation/manual_pred.csv

(b) CellTypist:
    Immune_All_Low.pkl (low resolution) + Immune_All_High.pkl (high resolution) 두 모델
    majority_voting=True, over_clustering=leiden_0.8
    결과 → results/annotation/celltypist_pred.csv

(c) scGPT zero-shot:
    scGPT whole-human checkpoint 로드, get_batch_cell_embeddings 로 cell 임베딩
    Tabula Sapiens immune reference의 cell 임베딩과 cosine similarity → top-1 label
    결과 → results/annotation/scgpt_pred.csv

(d) Azimuth:
    R 스크립트로 Seurat conversion 후 pbmcref (Hao 2021 multimodal reference) 매핑
    predicted.celltype.l1, l2, l3 모두 저장
    결과 → results/annotation/azimuth_pred.csv

canonical marker dict (Python):
canonical = {
    "CD4 T": ["CD3D","CD3E","CD4","IL7R"],
    "CD8 T": ["CD3D","CD8A","CD8B"],
    "Treg": ["CD3D","FOXP3","IL2RA","CTLA4"],
    "NK": ["NCAM1","NKG7","GNLY","KLRD1"],
    "B cell": ["MS4A1","CD79A","CD19","IGHM"],
    "Plasma": ["MZB1","XBP1","JCHAIN","SDC1"],
    "CD14 mono": ["CD14","LYZ","FCN1","S100A8"],
    "CD16 mono": ["FCGR3A","MS4A7","CDKN1C"],
    "cDC1": ["CLEC9A","XCR1","BATF3"],
    "cDC2": ["FCER1A","CST3","CLEC10A"],
    "pDC": ["IL3RA","LILRA4","IRF8"],
    "MAIT": ["KLRB1","SLC4A10","TRAV1-2"],
    "gdT": ["TRDC","TRGC1","TRGC2"],
    "Melanoma": ["MLANA","PMEL","TYR","S100B"],
    "Fibroblast": ["COL1A1","DCN","LUM","PDGFRA"],
    "Endothelial": ["PECAM1","VWF","CDH5","CLDN5"],
}
```

**핵심 다이어그램** — annotation 흐름 전체:

```mermaid
flowchart TD
    A[16 sample × cellranger output<br/>filtered_feature_bc_matrix.h5] --> B[scanpy concat]
    B --> C[QC<br/>n_genes · mt% · scrublet]
    C --> D[CellBender<br/>ambient RNA 제거]
    D --> E[Normalize · log1p · HVG]
    E --> F[PCA → Harmony / scVI<br/>batch correction]
    F --> G[k-NN graph · UMAP<br/>Leiden 0.5/0.8/1.0]
    G --> H[rank_genes_groups<br/>cluster marker]
    H --> M1[Manual<br/>canonical marker score]
    G --> M2[CellTypist<br/>logistic regression]
    G --> M3[scGPT zero-shot<br/>embedding → ref cosine]
    G --> M4[Azimuth<br/>Seurat anchor mapping]
    M1 --> I{4 방법<br/>일치?}
    M2 --> I
    M3 --> I
    M4 --> I
    I -->|>=3 일치| J([채택<br/>annotated.h5ad])
    I -->|불일치 cluster| K[사람 검토<br/>dot-plot · subcluster · 문헌]
    K --> J
    J --> L[T cell subclustering<br/>같은 4-way 재실행]
    L --> N([최종 annotated.h5ad<br/>+ REPORT.md])

    classDef start fill:#e3f2fd,stroke:#0d47a1,stroke-width:2px,color:#000
    classDef ai fill:#fff8e1,stroke:#f57f17,stroke-width:2px,color:#000
    classDef human fill:#fce4ec,stroke:#880e4f,stroke-width:2px,color:#000
    classDef finish fill:#c8e6c9,stroke:#1b5e20,stroke-width:2px,color:#000
    classDef decision fill:#f3e5f5,stroke:#4a148c,stroke-width:2px,color:#000
    class A start
    class M2,M3,M4 ai
    class K human
    class J,N finish
    class I decision
```

### 4.4 Consensus + 사람 검증

```text
4가지 결과 (manual, celltypist, scgpt, azimuth) 를 cluster마다 비교하는 
consensus_table.csv 만들어 줘:

컬럼: leiden_id, n_cells, manual_top, celltypist_top, scgpt_top, azimuth_top,
       agreement (4중 일치 개수), final (3개 이상 일치하면 채택, 아니면 "REVIEW")

추가로 disagreement_clusters.csv:
  agreement < 3 인 cluster들의 top 30 marker gene + 4가지 prediction 다 적기

마지막으로 figures/umap_by_method.pdf:
  같은 UMAP 좌표 4벌, 각각 4 방법으로 색칠. 한 PDF에 2×2.
```

**사람의 검증 1시간**:

| 보는 것 | 어떻게 |
|---|---|
| `consensus_table.csv` | agreement >= 3 인 cluster 비율 — 80% 이상이면 데이터 깨끗 |
| `disagreement_clusters.csv` | top marker 직접 보고 4 방법 중 어느 게 맞는지 결정 |
| `figures/umap_by_method.pdf` | 4 그림이 거의 같으면 OK. 한 방법만 튀면 그 방법 의심 |
| `figures/dotplot_canonical_markers.pdf` | 각 final cluster의 canonical marker 발현 — 매겨진 type과 일치하는지 |
| Stem-like exhausted (TCF7+ PDCD1+) cluster | 따로 보고 존재 확인 — anti-PD-1 반응 핵심 |

{: .warning }
> 4 방법 다 일치한다고 무조건 맞는 건 아닙니다. **모두 비슷한 reference (PBMC)로 학습** 되어 있어서, 종양에서만 보이는 state는 다 같이 틀릴 수 있음. → 종양 특이 검증은 사람이 marker로 직접.

### 4.5 T cell subcluster — 같은 방법 재적용

T/NK lineage cell만 추출 → 재처리 → 같은 4-way annotation:

```text
adata 에서 final ∈ {CD4 T, CD8 T, Treg, NK, MAIT, gdT} 추출해서 새 anndata.
HVG 다시, PCA 다시, Harmony 다시, neighbors 다시, Leiden resolution 1.2.

이번엔 reference도 T cell 전문:
- CellTypist Immune_All_High.pkl (이미 T subset 포함)
- Azimuth pbmc reference의 predicted.celltype.l3 (CD8 TEM_1, CD8 TEM_2, CD8 TCM, ...)
- scGPT — Tabula Sapiens T cell subset embedding

T cell subset hierarchy (mermaid 한 장):
```

T cell subset hierarchy 다이어그램:

```mermaid
flowchart TD
    Tcell[T cell<br/>CD3D+ CD3E+] --> CD4[CD4+ T<br/>CD4+]
    Tcell --> CD8[CD8+ T<br/>CD8A+ CD8B+]
    Tcell --> Unconv[Unconventional]

    CD4 --> Naive4[Naive CD4<br/>CCR7+ SELL+ TCF7+]
    CD4 --> Mem4[Memory CD4<br/>IL7R+]
    CD4 --> Treg[Treg<br/>FOXP3+ IL2RA+ CTLA4+]
    CD4 --> Tfh[Tfh<br/>CXCR5+ ICOS+ PDCD1+]

    Mem4 --> Th1[Th1<br/>TBX21+ IFNG+]
    Mem4 --> Th2[Th2<br/>GATA3+ IL4+]
    Mem4 --> Th17[Th17<br/>RORC+ IL17A+ IL23R+]

    Treg --> nTreg[Naive Treg<br/>CCR7+]
    Treg --> aTreg[Activated Treg<br/>TIGIT+ TNFRSF18+]

    CD8 --> Naive8[Naive CD8<br/>CCR7+ TCF7+ LEF1+]
    CD8 --> CM8[Central Memory<br/>CCR7+ IL7R+ GZMK-]
    CD8 --> EM8[Effector Memory<br/>GZMK+ EOMES+]
    CD8 --> Eff[Effector<br/>GZMB+ PRF1+ GNLY+]
    CD8 --> Tex[Exhausted Lineage]
    CD8 --> Trm[Trm<br/>ITGAE+ ITGA1+ ZNF683+]

    Tex --> StemTex[Stem-like Tex<br/>TCF7+ PDCD1+ TOX+]
    Tex --> TermTex[Terminal Tex<br/>HAVCR2+ LAG3+ TIGIT+ TOX++]

    Unconv --> MAIT[MAIT<br/>KLRB1+ SLC4A10+ TRAV1-2+]
    Unconv --> gdT[gd T<br/>TRDC+ TRGC1/2+]
    Unconv --> NKT[NKT<br/>CD3D+ NCAM1+]

    classDef stem fill:#fff3e0,stroke:#e65100,color:#000
    classDef important fill:#ffebee,stroke:#b71c1c,color:#000
    class StemTex,Tfh important
    class Naive4,Naive8 stem
```

{: .important }
> **Stem-like exhausted (TCF7+ PDCD1+ TOX+)** 가 anti-PD-1 반응의 핵심 predictor ([Sade-Feldman 2018 *Cell*](https://www.cell.com/cell/fulltext/S0092-8674(18)31394-5), [Miller 2019 *Nat Immunol*](https://www.nature.com/articles/s41590-019-0312-6)). 이 subset이 cluster로 분리되지 않으면 — resolution을 올리거나, TCF7+PDCD1+ co-expression cell을 따로 표시.

### 4.6 omc 모드 매핑

| omc 모드 | 이 케이스에서 |
|---|---|
| `omc autopilot` | 4.1 환경 구성 — 망가져도 안전 |
| `omc team 3:executor` | 4.3 annotation — manual / CellTypist / scGPT / Azimuth 4 트랙 병렬 |
| `omc ulw` (ultrawork) | scGPT + Geneformer + UCE 3 foundation model 동시 inference 비교 |
| `/ccg` (Claude+Codex+Gemini) | scGPT 결과의 의심 cluster 를 다른 모델로 cross-check; 세 모델이 같은 답 → 신뢰 |
| `omc ralph` | resolution 1.0 결과가 마음에 안 들면 0.5/0.8/1.0/1.2/1.5 반복 — leiden ARI 안정점 자동 탐색 |
| 단일 Claude Code | 4.4 사람 검증 단계 (대화형이 적합) |

병렬 예 — 3 foundation model 동시:

```bash
omc ulw \
  "scGPT zero-shot annotation on adata_harmony.h5ad" \
  "Geneformer tokenize + classify on adata_harmony.h5ad" \
  "UCE embedding + 1-NN to Tabula Sapiens immune"
# 끝나면 3 결과를 4.4 consensus_table 에 추가 → 7-way agreement
```

### 4.7 후속 — composition + 다음 질문

annotation이 끝나면 보통 후속 요청이 잇따릅니다:

> responder vs non-responder의 CD8 stem-like Tex 비율을 sample 단위 box plot 으로.
> compositional test는 sccomp 또는 scCODA 사용 — single-cell n이 아니라 sample n.

> 종양 cell (MLANA+) 만 따로 빼서 inferCNV 로 subclone 잡아 줘. CNV 패턴 다른 cluster
> 가 responder/non에 unevenly 분포하는지.

> stem-like Tex cluster의 marker gene list 로 GSEA — TCF7/MYB/IKZF2 pathway가 enriched 인지.

이런 후속은 annotation이 신뢰 가능할 때만 의미가 있습니다. 그래서 4.3-4.4가 핵심.

---

## 5. 실패 모드와 회복 패턴

### 5.1 Doublet 미제거 → 가짜 "hybrid" cell type

**증상**: `CD3D + CD14` 동시 발현 cluster 하나가 나옴. 학생이 "double positive activated cell?" 이라고 잘못 매김.

**원인**: T cell + monocyte가 한 droplet에 들어간 doublet. 10x v3 16K loading이면 doublet rate ~1.6%.

**회복**:
```text
> scrublet per-sample 재실행, threshold 자동 (Otsu) 대신 0.25 고정.
> CD3D + CD14 동시 발현 cluster (cluster 14) 의 cell들의 doublet score 분포 보여 줘.
> score > 0.5 인 cell 모두 제거 후 다시 cluster.
```

방지: **QC 단계에 scrublet 필수**. CITE-seq라면 cell hashing으로 직접 detect.

### 5.2 Ambient RNA contamination

**증상**: T cell cluster에서도 *MS4A1* (B cell marker) 가 약하게 보임. Monocyte에서 *CD3D* 약하게.

**원인**: dying cell에서 흘러나온 mRNA가 다른 droplet 오염. 종양 데이터에서 특히 심함 (necrotic core).

**회복**:
```text
> CellBender remove-background 를 모든 sample에 재실행. expected-cells = cellranger의
> Estimated Number of Cells, total-droplets-included = 25000. 결과 anndata로 비교:
> 보정 전후 T cell cluster의 MS4A1 발현 분포.
```

방지: **첫 분석부터 CellBender 또는 SoupX** 적용. 비용은 GPU 5분/sample.

### 5.3 Batch effect → batch가 cell type처럼

**증상**: UMAP의 한 cluster가 단 하나의 batch (또는 한 sample) 로만 차 있음.

**원인**: 
- Harmony가 충분히 강하지 않음 (batch가 너무 큼)
- 또는 batch와 condition이 confounded (B1 sample 다 responder, B3 다 non-responder)

**회복**:
```text
> samples.csv 의 batch ↔ condition 분포 표 출력. 만약 둘이 완전 confounded 면 멈추고 
> 사람한테 보고. 부분 confounded 면 scVI 로 max_epochs 400 으로 다시 통합 후
> scIB ASW (batch silhouette) 다시 측정.
```

{: .warning }
> **Batch와 condition이 완전 confounded** 되어 있으면 — annotation 차이가 batch artifact인지 진짜 condition 효과인지 통계적으로 분리 불가. 실험 설계로 돌아가야 함.

### 5.4 Foundation model의 training data 편향

**증상**: scGPT가 종양 stroma cluster를 "fibroblast" 라고 99% confidence로 부르는데, 사실 *cancer-associated fibroblast (CAF)* 의 myofibroblastic subtype (*ACTA2+ FAP+*). 또는 한국인 PBMC의 한 cluster를 매우 자신만만하게 잘못 매김.

**원인**: scGPT/Geneformer는 CELLxGENE (서구 cohort 우세) 학습. 종양 특이 state나 비서구 cohort는 OOD.

**회복**:
```text
> scGPT prediction의 entropy (top-1 prob - top-2 prob) 가 낮은 cell들을 "low confidence"
> 로 표시. 그 cluster들은 manual + CellTypist만 신뢰. 또는 CAF subtype은 reference에
> 명시적으로 있는 dataset (예: Wu 2021 BRCA scRNA) 으로 재매핑.
```

방지: **confidence score 항상 같이 출력**. zero-shot 결과를 단독 신뢰 금지.

### 5.5 Subclustering resolution dependency

**증상**: leiden resolution 0.8 → 12 cluster, 1.0 → 18, 1.2 → 25. 어느 게 진실?

**회복 (안정점 탐색)**:
```text
> resolution 0.3/0.5/0.7/0.9/1.1/1.3/1.5 7가지로 leiden 돌리고, 인접 resolution 간 ARI
> 계산. ARI 변화가 가장 적은 plateau region 의 resolution 채택.
> 또는 clustree (R) 로 cluster transition 시각화.
```

**대안 — cluster-free**: Milo (neighborhood-level), DA-seq.

방지: 한 resolution에 commit하지 말고 **여러 resolution을 column으로 저장** (`adata.obs["leiden_0.5"]`, `["leiden_0.8"]`, ...). 후속 분석에서 비교.

### 5.6 종 차이 — 마우스 vs 인간 marker

**증상**: 마우스 데이터인데 인간 marker dict (CD3D 대문자) 로 score_genes 돌려서 "T cell이 없음" 으로 잘못 결론.

**원인**: 마우스 유전자명은 lowercase + camelCase (`Cd3d`, `Ms4a1`). 종간 ortholog 매핑 안 됨.

**회복**:
```text
> adata.var_names 의 첫 100개 유전자 출력해서 종 확인. 마우스면 marker dict 를
> {"CD3D"→"Cd3d", ...} 로 변환. 또는 mygene/biomart 로 ortholog 자동 매핑.
```

방지: **종을 spec에 명시** (`species: human`). 에이전트가 추정 못 함.

### 5.7 종양 미세환경의 intermediate state

**증상**: 한 cluster가 CD4도 CD8도 아니고 *CD3D*+ 인데 *CD4* 와 *CD8A* 가 둘 다 약함. exhausted도 effector도 아닌 중간.

**원인**: 실제로 존재하는 transitional state (예: pre-exhausted, double-negative T). 어느 reference에도 정확히 안 맞음.

**회복**:
- subclustering을 한 단계 더 해서 분리되는지 확인
- 분리 안 되면 그대로 "T cell - intermediate" 라고 표시하고 **DE + GSEA로 functional state 분석**
- 강제로 카테고리에 욱여넣지 말 것

```text
> cluster 7 (CD3D+ but CD4/CD8 약함) 의 cells 만 추출. resolution 2.0 으로 subcluster.
> 그래도 안 갈리면 cluster 7 전체에 대해 GSEA (Hallmark + ImmuneSigDB).
> 결과 pathway가 "TGFB_SIGNALING" 또는 "EMT" 면 transitional state로 표시.
```

### 5.8 Annotation hallucination

**증상**: LLM에 "이 marker gene 보고 cell type 알려 줘: TBX21, IFNG, GZMB, MKI67" 했더니 자신만만하게 "Th17 입니다" 답. 실제로는 Th1 (TBX21+IFNG+) effector + cycling.

**원인**: LLM이 marker 카탈로그를 외운 듯 답하지만 — *IL17A*, *RORC* 같은 Th17 정의 marker가 없는데 무시.

**회복**:
- LLM의 marker 해석은 **참고만**, 최종은 코드로 검증 (`sc.tl.score_genes(adata, gene_list=["IL17A","IL17F","RORC","IL23R"], score_name="Th17_score")`)
- LLM에 "marker list만 보고 가능한 cell type 후보 3개 + 그 후보를 확정하기 위해 추가로 봐야 할 marker" 식으로 묻기

방지: LLM 답을 그대로 annotation 컬럼에 박지 말 것. **score_genes 같은 정량 검증** 한 단계 끼우기.

### 5.9 한국인 / 동아시아 코호트 reference 부족

**증상**: UCE/scGPT가 한국인 PBMC의 cluster 하나를 "unknown" 또는 매우 낮은 confidence로 부름.

**원인**: foundation model 학습 데이터에 동아시아 cohort 비율이 낮음. HLA-A 발현 패턴, 일부 ISG, KIR 발현이 인종별로 다름.

**회복**:
- 한국인 PBMC reference (e.g. KBDS — Korea Biobank Data Sharing) 가 있으면 그걸로 mapping
- 없으면 manual + CellTypist (Tabula Sapiens 기반) 신뢰 우선
- foundation model 결과는 보조 신호로만

방지: cohort spec에 인종 명시. 가능하면 **동족 cohort reference** 우선.

### 5.10 회복 원칙

| 원칙 | 적용 |
|---|---|
| **여러 방법의 합의** | 단일 모델 신뢰 금지, 4-way 이상 합의 |
| **confidence score를 항상 같이** | scGPT/CellTypist 모두 probability 출력 — 낮은 건 사람이 |
| **subclustering은 단계적으로** | 메이저 cell type → minor subset 순서 |
| **resolution은 plateau 찾기** | 한 값에 commit 금지 |
| **종양 / 비서구 cohort는 reference 추가 검증** | 일반 PBMC reference만으로 부족 |
| **사람 게이트는 disagreement cluster** | 일치하는 건 자동 채택, 불일치만 사람 |

---

## 한국 single-cell 자원

| 기관 / 자원 | 내용 |
|---|---|
| **KBDS (Korea Biobank Data Sharing)** | 한국인 cohort omics 데이터 (bulk + 일부 sc) |
| **서울대 Single-Cell Genomics Core** | 10x Chromium · spatial · CITE-seq |
| **KAIST Single Cell Genomics Center** | scRNA-seq · 종양 단일세포 |
| **삼성서울병원 면역 single-cell cluster** | TIL · CITE-seq + clinical outcome |
| **KOGO (Korean Genome Organization)** | scRNA-seq workshop · 표준화 가이드 |
| **K-CURE / 국가암데이터센터** | 한국인 종양 multi-omic (일부 sc) |

활용 예: 한국인 PBMC reference 가 필요하면 KBDS / 서울대 core 에 데이터 요청. 종양 TIL 비교 cohort는 삼성서울 cluster.

---

## 마치며 — 이 케이스의 본질

**위임 가능한 것** (보일러플레이트):
- QC, doublet, ambient, integration, clustering, marker dot-plot — 표준화된 단계
- CellTypist / Azimuth / scGPT inference 코드
- consensus_table 생성 + UMAP 4분할 그림

**위임 못 하는 것** (생물학):
- "이 stem-like exhausted cluster가 진짜인가, batch artifact인가" — 도메인
- "이 transitional state를 어느 카테고리로 부를 것인가" — 분류학적 판단
- "T cell subset 비율 차이가 임상적으로 의미 있는가" — clinical 연결
- "한국인 cohort에 scGPT 신뢰도가 얼마인가" — population-aware 판단

전통 방식의 1개월을 반나절로 줄여 줍니다. 그래서 사람은 **위 네 가지** 에 시간을 쓸 수 있게 됩니다. 그리고 그 네 가지가 — annotation의 진짜 가치.

---

## 다음 케이스

→ [Case E. Liquid Biopsy + Mutational Signature](case-liquid-biopsy) — 같은 환자 cohort를 cfDNA로 추적하는 다른 modality.

## 참고

- [Bio fields / Single-cell Omics](../bio-fields/single-cell-omics) — 본 케이스의 카탈로그 모체
- [Case A. RNA-seq을 Claude Code로](case-rnaseq) — bulk 버전 비교
- [Case B. Inverse Folding 설계 루프](case-protein-design) — AI 엔지니어 방향 케이스
- **scanpy** — [Wolf et al. 2018, *Genome Biology*](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-017-1382-0) · [scanpy.readthedocs.io](https://scanpy.readthedocs.io)
- **Seurat v5** — [Hao et al. 2024, *Nat Biotech*](https://www.nature.com/articles/s41587-023-01767-y) · [satijalab.org/seurat](https://satijalab.org/seurat/)
- **Azimuth + multimodal PBMC ref** — [Hao et al. 2021, *Cell*](https://www.cell.com/cell/fulltext/S0092-8674(21)00583-3) · [azimuth.hubmapconsortium.org](https://azimuth.hubmapconsortium.org)
- **CellTypist** — [Domínguez Conde et al. 2022, *Science*](https://www.science.org/doi/10.1126/science.abl5197) · [celltypist.org](https://www.celltypist.org)
- **Symphony** — [Kang et al. 2021, *Nat Commun*](https://www.nature.com/articles/s41467-021-25957-x)
- **scGPT** — [Cui et al. 2024, *Nat Methods*](https://www.nature.com/articles/s41592-024-02201-0) · [github.com/bowang-lab/scGPT](https://github.com/bowang-lab/scGPT)
- **Geneformer** — [Theodoris et al. 2023, *Nature*](https://www.nature.com/articles/s41586-023-06139-9) · [huggingface.co/ctheodoris/Geneformer](https://huggingface.co/ctheodoris/Geneformer)
- **UCE** — [Rosen et al. 2023, *bioRxiv*](https://www.biorxiv.org/content/10.1101/2023.11.28.568918)
- **Kedzierska 2023 (foundation model critique)** — [bioRxiv](https://www.biorxiv.org/content/10.1101/2023.10.16.561085)
- **Harmony** — [Korsunsky et al. 2019, *Nat Methods*](https://www.nature.com/articles/s41592-019-0619-0)
- **scVI / scvi-tools** — [Lopez et al. 2018, *Nat Methods*](https://www.nature.com/articles/s41592-018-0229-2) · [scvi-tools.org](https://scvi-tools.org)
- **Scrublet** — [Wolock et al. 2019, *Cell Systems*](https://www.cell.com/cell-systems/fulltext/S2405-4712(18)30474-5)
- **CellBender** — [Fleming et al. 2023, *Nat Methods*](https://www.nature.com/articles/s41592-023-01943-7)
- **scIB benchmark** — [Luecken et al. 2022, *Nat Methods*](https://www.nature.com/articles/s41592-021-01336-8)
- **Hao 2021 PBMC reference (GSE164378)** — 161K CITE-seq, 8 donor
- **Wu 2021 BRCA scRNA (GSE176078)** — tumor + immune + stroma reference
- **Sade-Feldman 2018 (TIL stem-like)** — [Cell](https://www.cell.com/cell/fulltext/S0092-8674(18)31394-5)
- **Miller 2019 (stem-like Tex)** — [Nat Immunol](https://www.nature.com/articles/s41590-019-0312-6)
- **Squair 2021 (sc DE benchmark)** — [Nat Commun](https://www.nature.com/articles/s41467-021-25960-2) — pseudobulk 권장
- **CZ CELLxGENE Discover** — [cellxgene.cziscience.com](https://cellxgene.cziscience.com) — 50M+ public cell
