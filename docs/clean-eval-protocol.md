# Clean-eval protocol — measuring CellGemma (and any fix) on data with no pretraining overlap

Started 2026-12-21. Access date for every live check in this document: **2026-12-21** (UTC).
Row-level provenance is in `PROVENANCE-clean-eval.md`.

## Premise

scContam (arXiv 2607.20572) reports pretraining-overlap evidence between standard single-cell
benchmarks and Genecorpus-30M: 80.4% of PBMC-3k cells and 77.0% of the CELLxGENE pancreatic-islet
atlas, versus 0% for AIDA v2 and Tahoe-100M.

**The premise survives, but it does not transfer to CellGemma as-is.** Two findings from the live
checks, both of which shape the whole protocol:

1. **scContam's reference corpus is Genecorpus-30M** — Geneformer's ~30M-cell corpus. Its "0%" is a
   statement about overlap with *that* corpus. CellGemma was pretrained on a different and larger
   body: scBaseCount, HCA and CELLxGENE, plus WikiCrow text, then fine-tuned on 10 named perturbation
   datasets (VERIFIED-BY-DOCUMENT, `google/cellgemma-e4b` model card, 2026-12-21). A 0% against
   Genecorpus-30M says nothing about overlap with *CellGemma's* corpus.
2. **The two "clean" datasets are not clean for CellGemma.** Tahoe-100M is named as one of
   CellGemma's fine-tuning datasets in its own model card. AIDA v2 is distributed on CELLxGENE and
   HCA — two of the three named pretraining sources. So *both* of scContam's negative controls are
   contaminated-by-construction or contaminated-by-provenance for the model we care about.

Consequence: cleanliness has to be established **for CellGemma**, from scratch, and the audit is
one-sided (a positive flag is decisive; a negative is only "no evidence found"). Section 4 builds the
protocol around that. Section 5 sizes it against the free Kaggle quota. Section 6 names the harness.

Evidence labels, per the run order:

- **MEASURED** — fetched in this session, read the bytes (HTTP status / JSON / HEAD).
- **VERIFIED-BY-DOCUMENT** — the publisher's own page or card states it; I read that page.
- **UNVERIFIED** — not confirmed live. States what would confirm it.

---

## 1. AIDA v2

| field | value | label |
|---|---|---|
| What it is | Asian Immune Diversity Atlas (AIDA), Phase 1 — multi-national scRNA-seq healthy reference atlas of human circulating immune cells (PBMC); 7 population groups across 5 Asian countries | VERIFIED-BY-DOCUMENT |
| Who publishes | AIDA consortium — Shyam Prabhakar's lab (GIS, A*STAR); contact `prabhakars@gis.a-star.edu.sg`. Curated/distributed by CZ CELLxGENE Discover (consortium: CZI Cell Science). Paper: *Cell*, DOI `10.1016/j.cell.2025.02.017`, PMID 40112801 | MEASURED (CELLxGENE API) / VERIFIED-BY-DOCUMENT (PubMed) |
| Size | dataset "AIDA Phase 1 Data Freeze v2": **1,265,624 cells**, **35,477 features**, mean 2,011.13 genes/cell, CXR schema 7.1.0; **619 donors + 6 controls**; H5AD asset **14,244,656,399 bytes** (13.27 GiB / 14.24 GB) | MEASURED |
| Columns | CXR-standard obs: `donor_id`, `assay` (10x 5' v2), `cell_type` (CL), `author_cell_type` (35 labels), `self_reported_ethnicity` (7), `sex`, `development_stage`, `disease` (normal), `tissue` (blood), `organism`, `suspension_type`, `is_primary_data`, `feature_count`, `mean_genes_per_cell`; plus `X` (35,477 genes) and `obsm` embeddings | MEASURED (keys + counts) / VERIFIED-BY-DOCUMENT (meaning) |
| Licence | HCA Data Portal record for the AIDA project: "governed by the HCA Data Release Policy and licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0)" | VERIFIED-BY-DOCUMENT (HCA project page) |
| Licence on the CELLxGENE asset itself | the CELLxGENE curation API exposes **no** `license` field for this collection — UNVERIFIED for the h5ad; would be confirmed by the rendered collection page or the h5ad's embedded metadata | UNVERIFIED |
| Access gate | **none on the CELLxGENE asset.** `HEAD https://datasets.cellxgene.cziscience.com/f89a12c2-…h5ad` → HTTP 200, `content-length: 14244656399`, no auth header, served from S3/CloudFront | MEASURED |
| Second v1 freeze | "AIDA Phase 1 Data Freeze v1": 1,058,909 cells, 35,240 features, H5AD 10,547,314,784 bytes | MEASURED |
| CAP portal (celltype.info/project/336) | page renders the 35 `author_cell_type` counts and a "Download Data" button; the site chrome shows "Sign In / Join". Whether that button requires an account is **UNVERIFIED** — I did not create one and would not; would be confirmed by an unauthenticated request to the button's target | UNVERIFIED |
| Also mirrored | HCA Data Portal project `35d5b057-3daf-4ccd-8112-196194598893`; code `github.com/prabhakarlab/AIDA_Phase1` (11 stars, no licence declared) | MEASURED |

Convincing link for the name: CELLxGENE's collection description uses exactly the phrase scContam
uses, and the freeze-2 title carries "v2". **AIDA v2 = AIDA Phase 1 Data Freeze v2.**

Two things matter for the protocol. The h5ad is a single 14.2 GB file, which fits a Kaggle dataset
but not a 30 GB RAM session at full width without care (1.26M cells × 35,477 genes, ~2,011
non-zeros/cell → CSR at ~4 bytes/nnz ≈ 10 GB just for `X`). And its `author_cell_type` gives a
35-class label with a 202,124-cell majority class (16.0%) — a real baseline bar, not a trivial one.

## 2. Tahoe-100M

| field | value | label |
|---|---|---|
| What it is | Giga-scale single-cell perturbation atlas: **>100M** transcriptomic profiles, **50 cancer cell lines**, **~1,100 small-molecule perturbations**, generated on Vevo/Tahoe's Mosaic platform; also distributed as part of Arc Institute's Virtual Cell Atlas | VERIFIED-BY-DOCUMENT (HF dataset card) |
| Who publishes | Tahoe Bio / Tahoe Therapeutics — HF org `tahoebio`; preprint bioRxiv `10.1101/2025.02.20.639398` | MEASURED (HF API org) / VERIFIED-BY-DOCUMENT (preprint listing) |
| Size | HF repo `usedStorage` = **467,479,071,084 bytes** (~467 GB); card `size_categories: ["100M<n<1B"]`; dataset-viewer row counts: `expression_data` **95.6M** rows, `obs_metadata` **101M**, `pseudobulk_differential_expression` **4.09B**, `gene_metadata` 62.7k, `sample_metadata` 1.34k, `drug_metadata` 379, `cell_line_metadata` 1k | MEASURED |
| Columns | main table: `genes` (list<int64> token ids — **first entry is a marker/CLS token to ignore**), `expressions` (list<float32>, first entry `-2` CLS marker to ignore), `drug`, `sample`, `BARCODE_SUB_LIB_ID`, `cell_line_id` (Cellosaurus), `moa-fine`, `canonical_smiles`, `pubchem_cid`, `plate`. Metadata configs: `gene_metadata` (gene_symbol, ensembl_id — Ensembl 109/GRCh38, token_id), `sample_metadata`, `drug_metadata`, `cell_line_metadata`, `obs_metadata` | MEASURED (viewer schema) / VERIFIED-BY-DOCUMENT (field docs) |
| Licence | `cc0-1.0` | MEASURED (HF API `license:cc0-1.0` tag + cardData) |
| Access gate | **none** — `gated: false`, `private: false`, dataset viewer renders rows publicly; `lastModified 2026-10-14` | MEASURED |
| Stream vs download | loads with `load_dataset("tahoebio/Tahoe-100M", streaming=True)`, so a slice is reachable without 467 GB of disk | VERIFIED-BY-DOCUMENT (card quickstart) |

467 GB and 4.09B pseudobulk rows mean this dataset is **stream-or-nothing** on a 30 GB / 20 GB-output
Kaggle session. And per §4 it is disqualified as an eval set for CellGemma anyway.

## 3. What scContam actually measured

arXiv **2607.20572**, "Auditing pretraining contamination in single-cell foundation model benchmarks"
(Sarwan Ali; submitted 2026-07-21; q-bio.GN; preprint, not peer-reviewed as of 2026-12-21). Code is
real and public: **`github.com/sarwanpasha/scContam`**, MIT, created 2026-07-08 — `signal_a.py`,
`audit_signal_a.py`, `mia.py`, `donor_matched.py`, `reproduce_all.sh`, `requirements.txt`
(`datasketch` MinHash/LSH). MEASURED (GitHub API + raw `constants.py`).

Two independent signals. They answer different questions, and the paper is explicit that one of them
is insensitive.

### Signal A — MinHash gene-set fingerprint (distributional contamination)

Re-runnable, with the shipped defaults read out of `constants.py` (MEASURED):

1. **Fingerprint** `S(c)` of a cell = the top **K = 2048** most-expressed genes (`DEFAULT_FINGERPRINT_TOP_K`;
   chosen to match Geneformer's pretraining context length). For value-encoded models the fingerprint is
   *all* expressed genes (`expression > 0`) instead. Gene indices in the fixed vocabulary `V`.
2. **MinHash sketch** per fingerprint with **m = 128** permutations (`DEFAULT_MINHASH_NUM_PERM`), via
   `datasketch`.
3. **Reference set**: a subsample of the pretraining corpus (Genecorpus-30M, cell count `N` — the
   paper's number was mangled into a placeholder in the HTML I read).
4. **Per-cell statistic** = **maximum Jaccard** between the cell's sketch and any reference sketch,
   found by banded LSH with **b = 16 bands × r = 8 rows** (b·r = m = 128), then re-ranked exactly.
5. **Permutation null**: **B = 1000** null draws per cell. Each null resamples genes uniformly from `V`
   preserving the cell's own sparsity (`|S(c)|`), breaking biological structure.
6. **p-value** = fraction of null statistics ≥ observed. **Flag at p < 0.05.** Report % flagged.
7. In the donor-matched analysis there are two more thresholds: `DEFAULT_CLEAN_THRESHOLD = 1.0`
   (`-log10(p) < 1.0` = clean), `DEFAULT_CONTAM_THRESHOLD = 2.0` (`-log10(p) >= 2.0` = contaminated),
   `n_min = 5` cells per stratum, `B = 500` permutation trials. `DEFAULT_GLOBAL_SEED = 42`.

Result: 80.4% of PBMC-3k cells and 77.0% of the pancreatic-islet atlas flagged at p<0.05 against
Genecorpus-30M; AIDA v2 and Tahoe-100M 0%.

### MIA-scFM — loss-based membership inference (instance memorization)

Per-cell loss (cross-entropy for rank-encoded, squared error on binned values for value-encoded),
averaged over **K = 8 mask realizations** at a **0.15 mask ratio**; AUROC computed against
ground-truth membership, members expected to have lower loss. Controlled three-regime re-pretraining
gives **AUROC 0.494 → 0.690 → 0.881** as capacity/data rises from properly regularized to mildly to
aggressively overfit.

**The paper's own conclusion, which is the load-bearing caveat for us:** on a production scFM
trained with standard regularization on tens of millions of cells, loss-based MIA is *expected* to
return chance-level AUROC **even when the model has seen the test cells**. So a null MIA result is
not evidence of cleanliness. Distributional contamination has to be caught by Signal A against the
model's *own* corpus.

### Why this does not settle our question

The Signal-A reference in the paper is Genecorpus-30M — obtainable (`ctheodoris/Genecorpus-30M` on
HF, apache-2.0, ungated, `usedStorage` 130,154,073,101 bytes ≈ 130 GB, MEASURED) — but that is
Geneformer's corpus, not CellGemma's. CellGemma's corpus per its model card is CELLxGENE + HCA +
scBaseCount + WikiCrow, then 10 fine-tuning datasets. **CellGemma's training data is not released**,
so Signal A cannot be pointed at the true corpus. The audit in §4 is written for exactly this: a
reference that is a *lower bound* on the corpus, plus a structural argument that does not need the
corpus at all.

---

## 4. The protocol

### 4.1 Dataset, task, label

**Primary eval set** — CELLxGENE collection *A Single-Nucleus Transcriptomic Atlas of Parkinson's
Disease* (collection id from the curation API, created **2026-12-15**; paper: *Nature Genetics*,
DOI `10.1038/s41588-026-02834-1`, published **2026-12-07**; 97 donors, 5 brain regions, >2M nuclei).
Dataset **"Parkinson's disease v2"**: **2,092,520 cells × 17,266 features**, CXR schema 7.1.0, H5AD
**30,649,220,806 bytes** (30.6 GB). obs carries `cell_type` (**27 values**), `donor_id`, `disease`,
`sex`, `development_stage`, `batch_condition`, `tissue`, `is_primary_data`. MEASURED (CELLxGENE
curation API); publication date VERIFIED-BY-DOCUMENT via the search listing of the Nature Genetics
article.

Why this one: it is the only dataset on CELLxGENE whose *paper* post-dates CellGemma's HF release
(2026-12-01) — i.e. the only one that clears gate A2 below without an argument. The API exposes
**415 collections; 13 were created on/after 2026-12-02**, and of those 13 the rest re-deposit studies
whose papers date 2021–2024 (e.g. *Spatiotemporal immune zonation of the human kidney* 2022-06-14;
*Human developing neocortex by area* 2021-12-01; *Human and mouse dermal fibroblast atlas* 2024) or
pre-date the model by weeks (*HCA kidney* 2026-11-30; *A Genetically Driven Immunologic Mechanism*
2026-10-16). MEASURED (same API call, `published_at` per collection).

**Task** — cell-type annotation: assign one of the 27 `cell_type` labels to a cell from **its top
1,000 expressed genes in rank order** — exactly the input shape an E4B-class rank encoder consumes,
and the task CellGemma's card names as a pretraining objective. **Label = `cell_type` (27 classes).**
Reported secondarily, never as the bar: `disease` (PD vs control) with the same donor-disjoint split.

**Sample** — a single frozen subsample of **30,000 cells**, class-stratified (≥50 cells per class
where available), drawn with `numpy.random.default_rng(0)` from the post-audit pool and hashed into a
manifest. Everything after that is measured on the same 30,000 rows.

### 4.2 Metric

**Macro-F1 on the held-out donor fold.** Headline number. Report accuracy and per-class F1 beside
it; report the 5-seed std and a donor-bootstrap 95% CI (resample donors, not cells). Macro-F1 is
named because the 27 classes are unbalanced and accuracy would let the probe hide behind the big
glial/neuronal classes.

### 4.3 Baselines a fix must beat (all arms, one split)

| # | arm | detail |
|---|---|---|
| 1 | majority class | predict the train-fold modal class; macro-F1 floor |
| 2 | gradient boosting on the raw vector | same top-1000 features, as a sparse matrix |
| 3 | **ridge / multinomial logistic on the raw vector** | the linear baseline; identical inputs to arm 4, tuned only inside the train fold |
| 4 | **CellGemma (or candidate fix)** | hidden state pooled over the 1,000 gene tokens → same linear probe as arm 3 |
| 5 | **shuffled-order arm** | identical tokens, order permuted, identical CPT budget — mandatory |

Arm 5 is the attribution control: without it a win by arm 4 is unattributable (the win could come
from touching the data at all).

### 4.4 Split and seeds

**Donor-disjoint** — group k-fold (k=5) over `donor_id`, stratified on the dominant `cell_type` of the
donor. No donor appears on both sides. Every fold split is computed only from train-fold statistics
(scaling, selected features, class weights).

**Seeds** — the fixed five `{0,1,2,3,4}` from `numpy.random.default_rng`. Each seed redraws: (a) the
30,000-cell class-stratified subsample, (b) the donor→fold assignment, (c) the probe initialisation
and its inner train/val split. Seed list and the split algorithm are written into a dated PREREG
addendum before any number exists; a seed is never swapped after seeing a result.

### 4.5 Leakage audit — must pass before any number is reported

Five gates, run in order. Any failure = the number is **void, not weak**.

- **A0 — document exclusion.** Any dataset named on the model card's training list is out. That kills
  Tahoe-100M, VCC, Norman CRISPRa, Nadig & Replogle Perturb-seq, Parse-10M-PBMC, Dong-PBMC, TISCH2,
  SciPlex 3, EmeraldBay, LINCS L1000, and (per the card) anything drawn from CELLxGENE / HCA /
  scBaseCount without further clearance. VERIFIED-BY-DOCUMENT.
- **A1 — source presumption.** Data distributed via CELLxGENE, HCA or scBaseCount is *presumed
  contaminated* and must clear A2 **and** A3. (AIDA v2 fails here: it is a CELLxGENE + HCA deposit
  and both are named pretraining sources. Tahoe fails already at A0.)
- **A2 — temporal gate.** The eval set's first public availability must post-date CellGemma's release
  (HF `lastModified 2026-12-01`). Document the paper date and search for an earlier preprint. The
  Parkinson's atlas paper is 2026-12-07 → passes on the paper date; **whether a bioRxiv version
  appeared before 2026-12-01 is UNVERIFIED** (one search surfaced none; a bioRxiv/GEO check settles
  it). This is a presumption, not a proof — a submitter can deposit raw reads in GEO months before
  the paper.
- **A3 — Signal A against a lower-bound reference.** Run `scContam/signal_a.py` with the shipped
  defaults: **K=2048** top genes, **m=128** MinHash permutations, **b=16 bands × r=8 rows**, **B=1000**
  sparsity-preserving null draws per cell, `seed=42`, flag at **p<0.05** (also report the
  `-log10(p) ≥ 2.0` contaminated threshold). CellGemma's corpus is **not released**, so the reference
  is whatever public subset of its declared sources we can reach — a `ctheodoris/Genecorpus-30M`
  subsample (ungated, apache-2.0, 130,154,073,101 bytes) plus a CELLxGENE-Census slice plus a
  scBaseCount slice. Report the reference's provenance and size with the % flagged. **A positive flag
  is decisive; a negative means only "no evidence against an under-approximated corpus".**
- **A4 — overlap checks.** sha256 of each cell's rank-sorted top-1000 gene list: assert zero exact
  duplicates across the donor split and report the count; assert `set(train.donor_id) ∩
  set(test.donor_id) = ∅`; assert no probe feature is derived from obs metadata (only the model's
  hidden state and the raw vector).
- **A5 — MIA-scFM, reported but not trusted.** Per-cell loss, mask ratio 0.15, K=8 realisations,
  AUROC against membership — run it, and state alongside it the paper's own finding that a production
  scFM returns chance AUROC **even when contaminated**. A null MIA proves nothing.

Report every gate's result *even when clean*, with the reference corpus named and its size.

### 4.6 Null versus positive

**Positive (the fix works)** — all three on macro-F1, held-out donors, 5 seeds:
`arm4 > arm3` by more than one seed std, `arm4 > arm1`, **and** `arm4 > arm5`; audit clean (A0–A4).
Report the delta with the bootstrap CI, e.g. "+0.041 macro-F1 (95% CI 0.012–0.070)".

**Null (report it as the result)** — any one of:
- **N1** arm 2 or arm 3 wins → the supervised baseline was the answer; report the gap, e.g.
  "macro-F1 0.61 (CellGemma) vs 0.84 (ridge on the same 1,000 genes)".
- **N2** arm 4 ≈ arm 5 (difference within seed std) → the win, if any, is from touching the data,
  not from sequencing.
- **N3** arm 1 within the CI of every arm → the task has no usable signal at this sample size.
- **N4** audit fails → the number is void, not merely weak; report the audit failure and the % flagged.

A null is a finding. No threshold is retuned to manufacture a positive (PREREG §2).

## 5. Cost, sized against a free Kaggle quota

### Assumed constraints and where each came from

| constraint | value | source |
|---|---|---|
| GPU quota | **30 h/week**, resets weekly | VERIFIED-BY-DOCUMENT — `kaggle.com/docs/efficient-gpu-usage` (2026-12-21): "free access to NVIDIA TESLA P100 GPUs … quota limit per week of GPU. The quota resets weekly and is 30 hours or sometimes higher" |
| GPU class | P100 named by Kaggle; T4×2 per operator | P100 VERIFIED-BY-DOCUMENT (same page). A third-party blog (fastero.com, 2026-11-20) claims Kaggle *retired* the P100 on 2026-09-15 — **UNVERIFIED and in conflict with Kaggle's own docs**; verified by opening a session and reading the accelerator list |
| 12 h/session, 30 GB RAM, ~20 GB saved output | operator-stated | **UNVERIFIED** — Kaggle's docs page I read did not state these; one secondary source said 9 h. Verify on the Notebook docs page |
| model size | **8B total with embeddings, 4.5B effective**, context 16K, sliding window 512 | VERIFIED-BY-DOCUMENT (`google/cellgemma-e4b` card, Info table) |
| dataset | 2,092,520 cells, 17,266 features, 27 labels, 30.6 GB H5AD | MEASURED (CELLxGENE API) |

### Sizing arithmetic (assumptions stated, not measured)

A forward pass over one cell = 1,000 gene tokens ≈ `2 × 4.5e9 × 1000 ≈ 9 TFLOP` (assumes 4.5B effective
params, bf16/fp16, batched). Assume ~25% of peak achieved on a small-batch encoder:

| | P100 (~19 TFLOP/s fp16 peak → ~4.8 TFLOP/s) | 2×T4 (~130 TFLOP/s fp16 tensor peak → ~32 TFLOP/s) |
|---|---|---|
| per cell | ~0.53 cells/s | ~3.5 cells/s |
| **30,000 cells** | **~16 h** | **~2.4 h** |
| +20% tokenising/batching | ~19 h | ~3 h |

That is the row-count budget: **one embedding pass over 30,000 cells = ~3 GPU-h on 2×T4, ~19 GPU-h on
a P100** — so the run fits one weekly quota on T4×2 and consumes about half a week on a P100. (Both
are estimates, not measurements; they are what the arithmetic from a documented 4.5B effective size
gives, and the honest answer is that the first pass must be timed on 1,000 cells before committing.)

**Not counted against GPU quota** — probe training, baselines, and the audit are CPU work:
logistic/ridge on 30k × sparse 1,000 features and GBM are minutes; Signal A is MinHash + banded LSH
(30k cell sketches vs ~200k–1M reference sketches, `datasketch`, 128 perms) — roughly 1 GB RAM and a
few CPU-hours. Kaggle's P100 note says scikit-learn gets no GPU benefit, which is fine.

**Data volume** — the 30.6 GB H5AD **exceeds the ~20 GB saved-output cap and cannot be a Kaggle
output**; it must be fetched at runtime (ungated — the AIDA asset HEAD-checked HTTP 200 straight off
a CDN; the Parkinson's asset is the same `datasets.cellxgene.cziscience.com` host) and sliced to the
30,000 cells via the CELLxGENE Census query or `anndata.read_h5ad(backed=True)`. What is written:
embeddings at 30,000 × d (fp16) ≈ **250 MB** for d≈4096, plus the manifest, audit table and probe
results — **under 1 GB**, comfortably inside 20 GB.

**Tahoe-100M arm, if attempted** — 467 GB repo, stream-only (`load_dataset(..., streaming=True)`), and
its pseudobulk table is 4.09B rows: infeasible as a 20 GB output. Any Tahoe arm must be a single
small-molecule × single-cell-line slice. And it is disqualified as an eval set by A0 regardless —
Tahoe-100M is in CellGemma's fine-tuning list.

## 6. Existing public harness

Checked live, GitHub repo API + search (2026-12-21):

| harness | exists? | what it is | usable for our task? |
|---|---|---|---|
| **`ShellyCoder/scFMBench`** (MIT, created 2026-03-03, 2 stars, last push 2026-03-12) | **yes** — MEASURED | "Benchmarking single-cell foundation models under zero-shot": per-task evaluator classes for cell clustering, **cell annotation**, drug response, batch integration, gene function, gene regulation | closest match; reuse `CellClusteringEvaluator`-style task interfaces + its annotation module. Tiny repo (2 stars) — read it, don't depend on it |
| `ArcInstitute/cell-eval` (MIT, 173 stars) | yes — MEASURED | "Comprehensive suite for evaluating **perturbation prediction** models" | no — perturbation prediction, not embedding probes |
| `aaronwtr/PertEval` (42 stars) | yes — MEASURED | evaluation suite for transcriptomic **perturbation effect** prediction | no |
| `sarwanpasha/scContam` (MIT, 1 star, created 2026-07-08) | yes — MEASURED | Signal A (`signal_a.py`, `audit_signal_a.py`), `mia.py`, `donor_matched.py`, `reproduce_all.sh` | **yes — this is the leakage audit, reuse it verbatim** (defaults in `constants.py`) |
| `CellSimBench` | **not found** — 0 repos on GitHub search | — | UNVERIFIED; would be confirmed by a repo URL or paper DOI |
| scBench (arXiv 2602.09063) | yes | evaluates **AI agents** on scRNA-seq analysis | not this |
| PerturbArena / PerturBench (arXiv 2408.10609) | yes | perturbation benchmarks | no |
| scIB | yes | integration benchmark (embeddings sanity) | partially — as a secondary diagnostic only |

**Answer: no public harness does the whole job** — zero-shot scFM embedding → linear probe against
weak baselines, under a leakage audit. The closest is `scFMBench` (annotation evaluator interfaces);
the audit half exists and is reusable as `scContam`. What has to be written is the arm runner: ~200
lines that materialise the 30,000-cell manifest, build the 5 arms, run the 5-seed × donor-fold loop,
and emit the audit table. That is less code than adapting two foreign repos, but `scFMBench`'s
annotation module is worth reading first for its metric conventions.

