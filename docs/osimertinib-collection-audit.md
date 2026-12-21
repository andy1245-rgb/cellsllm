# CELLxGENE collection audit — osimertinib resistance (doi 10.1016/j.ccell.2026.11.005)

Collection id: `df8ef04c-7a87-49d4-a127-f8d653d89d91`
Collection name: "Coupled MAPK output and lineage identity define modes of osimertinib resistance in EGFR-mutant lung adenocarcinoma"
Audit date: 2026-12-21 (America/Toronto)

## Verdict (lead with it)

**Usable as an eval target, but NOT as the 27-way protocol is written.**

| Question | Answer | Basis |
|---|---|---|
| 1. `cell_type` labels | **9 classes**, 0 missing, clean. **Not 27.** | MEASURED from H5AD `obs/cell_type` |
| 2. donor/individual field | **Yes — obs column `donor_id`**, 73 categories, 0 missing. donor-disjoint 5-fold **constructible** (simulated: every class >0 in every fold) | MEASURED from H5AD `obs/donor_id` |
| 3. genes / raw counts | **32,358 genes**, feature axis = `var` (biotype `gene`). **raw counts present at `raw/X`**, integer-valued float32; `X` is log-normalised (non-integer) | MEASURED |
| 4. cheapest obs read | h5py over **HTTP range requests** via fsspec: **201 KB / 121 requests / 0.83 s** for the All-cells obs metadata | MEASURED |

**The 27-class label space does not exist in this collection.** The protocol's 27-way task was
written for a *different* dataset — the PARKINSON'S collection (dataset "Parkinson's disease v2",
2,092,520 cells × 17,266 features, 30.6 GB H5AD, `cell_type` **27 values**) at
`docs/clean-eval-protocol.md:143-169`. That target is gone; this osimertinib collection has 9.
Consequence: **the annotation task must be redefined 27-way → 9-way**, macro-F1 over 9 classes with
the same donor-disjoint split. That is a deliverable-changing decision, flagged, not made.

Two further caveats a protocol author needs:

- **The 821,410 cells are not 821,410 unique cells.** `is_primary_data` is `[False]` with
  `primary_cell_count: 0` for the "Epithelial cells" and "Histotime" datasets; only the "All cells"
  dataset is primary. Any pool drawn from all three double-counts. **Unique primary pool = 454,943 cells.**
- **The collection is not purely EGFR-mutant LUAD.** `disease` contains squamous cell lung carcinoma
  (24,109), small cell lung carcinoma (9,159) and NSCLC (8,025) beside lung adenocarcinoma (413,650).
- **KNOWN FACTS said assay was 10x 3' v3 only.** The curation API and the obs column both report
  **v3 AND v4** (All cells: v3 382,989 / v4 71,954). Correcting the figure I was given.

## Method summary

- **No H5AD body was downloaded.** `/home` has 9.3 GB free (98% used); the three files total 9.78 GB.
- Installed `h5py 3.16.0` — **16 MB** (`h5py` 9.9 MB + `h5py.libs` 6.2 MB). One-time cost.
- `fsspec.implementations.http` opens the URL as a seekable file object; h5py reads HDF5
  superblock/B-tree/object headers through it. Every metadata read is an HTTP range request,
  served **HTTP 206** by the CZI dataset host. This is the crux of the task and it works.
- The CELLxGENE **Curation API** was hit first because it is free: **21,686 bytes, 0.42 s**, and it
  already answers questions 1 (label *set*), 2 (donor *names*) and 3 (gene count) — but **not**
  per-class counts, which are in the H5AD only.
- **Total transferred for the whole audit: ~1.08 MB across all three files — 0.011% of the 9.78 GB corpus.**
  The minimal single command is 201 KB.

Nothing in this audit was blocked. No 403, no Cloudflare, no 429, no rate-limit header was seen.

## Evidence log

| Date | Endpoint / probe | HTTP | Bytes | Wall | Result |
|---|---|---|---|---|---|
| 2026-12-21 | `GET https://api.cellxgene.cziscience.com/curation/v1/collections/df8ef04c-...` | 200 | 21,686 | 0.42 s | collection JSON, 3 datasets |
| 2026-12-21 | `GET .../e5182b2b-...h5ad` range bytes 0-1023 | **206** | 1,024 | 0.44 s | HDF5 superblock `\x89HDF\r\n\x1a\n`, version 0, sizes 8 |
| 2026-12-21 | h5py over fsspec HTTP, All-cells `obs/cell_type` + `obs/donor_id` + `var` | 206 ×121 | 201,316 | 0.83 s | 9 classes, 73 donors, 32,358 genes |
| 2026-12-21 | same, + `X`/`raw` attrs + 5000-value data samples + 8 more obs columns + `uns` | 206 ×377 | 447,100 | ~4 s | dtypes, raw-count proof, `uns` keys |
| 2026-12-21 | crosstab `cell_type`×`donor_id` + 2 simulated donor-disjoint 5-fold assignments | (reuses cached arrays) | 197,836 | ~3 s | every class >0 in every fold |
| 2026-12-21 | h5py HTTP probe, Epithelial dataset (`e5182b2b`) | 206 ×231 | 151,020 | 9.08 s | 2 classes, 73 donors, 32,358 genes |
| 2026-12-21 | h5py HTTP probe, Histotime dataset (`2c30a443`) | 206 ×232 | 215,848 | 15.94 s | 1 class, 64 donors, 32,358 genes |

---

## 1. `cell_type` — label set, class count, per-class counts

### What the Curation API says (MEASURED, one 21.7 KB call)

Per-dataset label sets, `datasets[].cell_type[]`:

| Dataset | `cell_count` | labels | gene count |
|---|---|---|---|
| "Epithelial cells" `b88fb062-22b7-4a43-9ba8-193ed6fd80cf` | 219,764 | 2 | 32,358 |
| "All cells" `5a275cdb-b930-479a-b898-fe878cd1674e` | 454,943 | **9** | 32,358 |
| "Histotime" `169fd200-5a06-44ca-b22f-995692203a8a` | 146,703 | 1 | 32,358 |

Union across the collection = **9** labels. Every label is a CL ontology term:

```
B cell            CL:0000236      myeloid cell    CL:0000763
T cell            CL:0000084      neoplastic cell CL:0001063
endothelial cell  CL:0000115      plasma cell     CL:0000786
epithelial cell   CL:0000066      mast cell       CL:0000097
fibroblast        CL:0000057
```

### What the H5AD actually contains (MEASURED from `obs/cell_type`, All-cells dataset)

```
== cell_type: 9 categories, 454943 cells, missing 0
   neoplastic cell         163651   35.97%
   T cell                   72009   15.83%
   myeloid cell             64504   14.18%
   epithelial cell          56113   12.33%
   fibroblast               50516   11.10%
   endothelial cell         19285    4.24%
   B cell                   17208    3.78%
   plasma cell               6883    1.51%
   mast cell                 4774    1.05%
```

**9 classes, 0 missing codes, majority class 35.97%.** Label set from the API and from the file agree
exactly. Per-class counts exist **only** in the H5AD — the API carries the label *set*, not counts.

Subsets are perfectly nested (MEASURED):

- "Epithelial cells" = neoplastic 163,651 + epithelial 56,113 = 219,764. The 163,651 matches the
  All-cells neoplastic count exactly → it is a strict subset, not a re-annotation.
- "Histotime" = neoplastic 146,703 only, i.e. a further subset of the 163,651.
- "All cells" 454,943 = the only primary dataset.

### The 27-way question — answered plainly

**This collection does not support 27-way annotation. It supports 9-way.** No obs column in the
All-cells file has 27 categories. The nearest finer label sets, both author-derived, are:

| obs column | categories | note |
|---|---|---|
| `author_cell_type` | **9** | exact relabel of `cell_type` (Tumor Cell 163,651 / T-Cell 72,009 / Myeloid 64,504 / Epithelial 56,113 / Fibroblast 50,516 / Endothelial 19,285 / B-Cell 17,208 / Plasma cell 6,883 / Mast Cell 4,774) |
| `cell_type_epi` | **14** (13 labels + `NA`) | what the paper's own analysis uses: `PDTC^AT2` 81,082, `AT2-like` 30,339, `PDTC^INT` 21,935, `PDTC^EMT` 21,668, `PDTC^AT1` 17,342, `AT1-like` 15,902, `Secretory` 8,487, `Cycling` 8,327, `Multiciliated` 5,037, `Basal-like` 4,116, `Hepatocyte-like` 3,987, `NE-like` 1,439, `Mesothelial` 103, `NA` 235,179 |

`cell_type_epi` covers only the **275,764** non-NA cells (the epithelial compartment); `NA` is
235,179 cells. So it is a **resistance-state** label within epithelium, not a whole-atlas annotation.
Options for the protocol: (a) **9-way** `cell_type` on all 454,943 cells (the direct analogue of the
27-way task, simplest); (b) **13-way** `cell_type_epi` restricted to the 275,764 labelled epithelial
cells (biologically the paper's point — coupled MAPK output × lineage identity — but a different,
smaller task). Neither is 27.

Also present and relevant to a resistance protocol (MEASURED, all All-cells obs columns are listed
in the appendix): `time_point` (**TN** 266,448 / **PD** 128,482 / **MRD** 60,013),
`is_tumor_cell` (bool), `histology`, `egfr_primary`, `egfr_secondary`, `on_osi_at_collection`,
`days_from_first_osi`, `nCount_RNA`, `nFeature_RNA`, `percent_mito`, `Phase` + `S.Score`/`G2M.Score`.

**Caveat on the disease scope (MEASURED):** `disease` has 4 categories — lung adenocarcinoma
413,650, squamous cell lung carcinoma 24,109, small cell lung carcinoma 9,159,
non-small cell lung carcinoma 8,025. A "pure LUAD" restriction is available; a "pure EGFR-mutant"
one is not directly, though `egfr_primary` / `egfr_secondary` are per-cell columns that carry
mutation strings (e.g. `L858R, T790M`, `E746_A750del`, `L747_E749del`).

---

## 2. donor field and donor-disjoint 5-fold splits

**The obs column is `donor_id`.** (Not `individual`, not `donor`.) It is a **string/object** category
column — plain donor names, not an ontology term id — `EGFR_PD1`…`EGFR_PD30`, `EGFR_TN1`…`EGFR_TN26`,
`EGFR_MRD1`…`EGFR_MRD6`, `EGFR_LX1512`…`EGFR_LX2023`.

MEASURED from the file (`obs/donor_id`, All-cells dataset):

```
== donor_id: 73 categories, 454943 cells, missing 0
   min donor 288, max donor 24113, donors>0 = 73
```

All 73 donor categories carry at least 1 cell; the smallest is `EGFR_PD5` at 288 cells, the largest
24,113. **Zero missing.** Per dataset: All cells 73 donors, Epithelial 73, Histotime 64 — so the
Histotime subsets of the same donors, no donor is unique to Histotime.

The Curation API's `donor_id` field is the same 73 names (it is a list of donor names, not a count) —
MEASURED, matches the file exactly. **`sample_id` also has 73 categories** — one sample per donor at
this collection's granularity; a `sample_id` split would be equivalent here but `donor_id` is the
correct axis and is named by the protocol.

### Is a donor-disjoint 5-fold split constructible? Yes — simulated.

Two assignments were tried, crosstab `cell_type` × `donor_id` (9×73, 454,943 cells):

**Assignment A — donors sorted by size, split into 5 contiguous blocks.** Donor-disjoint, but the
fold sizes are wildly imbalanced (206,607 / 109,504 / 78,288 / 42,451 / 18,093) and the smallest fold
still has ≥1 cell of every class (mast cell 62, plasma cell 119). Disjoint works; balance does not.

**Assignment B — greedy: donors sorted descending by size, each to the currently-smallest fold.**
This is the one to use:

```
greedy balanced fold cell counts: [91136, 90919, 91106, 90665, 91117] total 454943
fold donor counts: [14, 15, 15, 14, 15]

class                 fold0    fold1    fold2    fold3    fold4     min
fibroblast            12759     9770    12572     7900     7515    7515
epithelial cell        9764    13736     6378    17102     9133    6378
T cell                15084    13660    10696    14182    18387   10696
mast cell              2244      668      531      570      761     531
endothelial cell       3739     3909     4865     4498     2274    2274
B cell                 1643     1533     5943     4289     3800    1533
myeloid cell          17747    13166    10783     9392    13416    9392
plasma cell            2289      755     1530     1279     1030     755
neoplastic cell       25867    33722    37808    31453    34801   25867

min per-class per-fold >0: True
```

**Every class has ≥531 cells in every fold** (mast cell, fold2 — the binding constraint; plasma cell
755 next). Folds are 14–15 donors and 90,665–91,136 cells each, a 0.5% spread. So:

- **donor-disjoint 5-fold: constructible, verified by simulation.** No class vanishes.
- **A 30,000-cell class-stratified subsample (the protocol's Sample section) is drawn AFTER the
  split** and is also feasible: ≥50 cells/class per fold is satisfiable — the smallest per-fold
  per-class cell count is 531, so a 30,000-cell sample needs ~50/class × 9 = 450 cells minimum.
- **Residual risk to name:** mast cell (4,774 cells total, 65 of 73 donors) and plasma cell
  (6,883, 69 donors) are the two classes where a per-fold count of 500–750 buys a noisy per-class F1.
  Report per-class F1 with a donor-bootstrap CI as the protocol already specifies.

---

## 3. Gene count, feature axis, raw counts

MEASURED from the All-cells H5AD:

```
== genes: 32358
== X  encoding csr_matrix shape [454943, 32358] dtype float32
== raw/X encoding csr_matrix shape [454943, 32358] dtype float32
== layers: []
```

- **Feature axis = `var`.** `var/_index` has **32,358** rows; the Curation API's `feature_count`
  is 32,358 for all three datasets and `feature_biotype` is `["gene"]` — genes only, no
  protein/antibody features. All three datasets share the same 32,358-gene axis (`X` shapes are
  `[219764, 32358]`, `[454943, 32358]`, `[146703, 32358]`).
- **`X` is a CSR matrix, `float32`, log-normalised.** Sampling the first 5,000 stored values:
  **100% non-integer**, first values `2.2388, 2.2388, 2.8772, 3.2637, 4.0889, 6.6141`, max 6.6141.
- **Raw counts ARE present, in `raw/X`.** `raw/` is a group with `X`, `var`, `varm`; `raw/X` is a CSR
  `[454943, 32358]` `float32`. Sampling the same 5,000 positions: **0% non-integer** — first values
  `1, 1, 1, 1, 2, 1, 3, 1, 7, 1, 2, 1, 1, 2, 1, 2, 2, 2, 1, 1`, max 401. The Curation API's
  `raw_data_location` is `"raw.X"` for all three datasets — VERIFIED-BY-API, and it matches the file.
  **Note the dtype: raw counts are stored as float32 holding integral values.** Cast
  (`np.rint(raw).astype(np.int32)`) before any count model — do not assume integer dtype.
- **`layers` is empty** in all three datasets. There is no `log1p` slot, no `counts` layer, no
  spliced/unspliced layer. The two matrices are `X` (log-normalised) and `raw/X` (counts), nothing else.
- `X` and `raw/X` are both uncompressed CSR; `encoding-version` is `0.1.0` — the anndata/CELLxGENE
  schema-7.1.0 layout. `uns` carries `schema_version`, `schema_reference`, `citation`,
  `default_embedding`, `X_approximate_distribution`, `batch_condition` — no normalisation record, so
  the normalisation used for `X` is **not** documented inside the file (the CXR schema's convention
  is cell-normalised then `log1p`; **that specific factor is VERIFIED-BY-DOCUMENT/UNVERIFIED from the
  file** — the file does not state it. Settling check: compare `expm1(X).sum(axis=1)` per cell; if
  constant, the factor is in that number).

**For the protocol's "top 1,000 expressed genes in rank order" input:** use `raw/X` for the ranking
(counts, not log values — log breaks ordering ties differently) and apply the 32,358-gene vocab.
If the rank encoder needs a fixed vocab size, 32,358 is the axis; there are no extra feature types to
filter out.

---

## 4. Cheapest reproducible command to extract obs metadata

Per-method cost, MEASURED:

| Method | Transfers | Wall | Per-class counts? |
|---|---|---|---|
| Curation API `GET .../curation/v1/collections/<id>` | 21,686 B | 0.42 s | **NO** — label set only |
| cellxgene-census (`tiledbsoma`) | pip install is large; **not installed, not tried** | — | would work, unnecessary |
| **h5py + fsspec HTTP range** | **201,316 B / 121 requests** | **0.83 s** | **YES** |

**Used: h5py over fsspec HTTP range requests.** Cost: one 16 MB install (`pip install h5py`), then
201 KB per run. The API is cheaper per call but cannot answer question 1's per-class counts, so the
range probe is the cheapest path that actually answers the questions.

### The command

```python
import fsspec, h5py, numpy as np
URL="https://datasets.cellxgene.cziscience.com/0e9b7016-e1ee-48c6-b771-c472a6d54af9.h5ad"
f=fsspec.filesystem("http", block_size=2**18).open(URL,"rb",block_size=2**18)
h=h5py.File(f,"r")
def tbl(col):
    g=h["obs"][col]; cats=[c.decode() if isinstance(c,bytes) else str(c) for c in g["categories"][:]]
    codes=g["codes"][:]
    return cats, np.bincount(codes[codes>=0], minlength=len(cats))
for col in ("cell_type","donor_id"):
    cats,cnt=tbl(col)
    print(f"== {col}: {len(cats)} categories, {int(cnt.sum())} cells, missing {(h['obs'][col]['codes'][:]<0).sum()}")
    if col=="cell_type":
        for c,n in sorted(zip(cats,cnt), key=lambda t:-t[1]): print(f"   {c:<22}{n:>8}  {100*n/cnt.sum():6.2f}%")
    else:
        print(f"   min donor {int(cnt.min())}, max donor {int(cnt.max())}, donors>0 = {int((cnt>0).sum())}")
print("== genes:", h["var"]["_index"].shape[0])
print("== X  encoding", h["X"].attrs["encoding-type"], "shape", list(h["X"].attrs["shape"]), "dtype", h["X"]["data"].dtype)
print("== raw/X encoding", h["raw/X"].attrs["encoding-type"], "shape", list(h["raw/X"].attrs["shape"]), "dtype", h["raw/X"]["data"].dtype)
print("== layers:", sorted(h["layers"].keys()))
```

Run as `python3 <file>.py`. **Printed, verbatim, on 2026-12-21:**

```
== cell_type: 9 categories, 454943 cells, missing 0
   neoplastic cell         163651   35.97%
   T cell                   72009   15.83%
   myeloid cell             64504   14.18%
   epithelial cell          56113   12.33%
   fibroblast               50516   11.10%
   endothelial cell         19285    4.24%
   B cell                   17208    3.78%
   plasma cell               6883    1.51%
   mast cell                 4774    1.05%
== donor_id: 73 categories, 454943 cells, missing 0
   min donor 288, max donor 24113, donors>0 = 73
== genes: 32358
== X  encoding csr_matrix shape [np.int64(454943), np.int64(32358)] dtype float32
== raw/X encoding csr_matrix shape [np.int64(454943), np.int64(32358)] dtype float32
== layers: []
```

Byte-counted minimal run (`CountingFile` wrapper around the fsspec file object):

```
cells 454943 cats_ct 9
genes 32358
bytes_read = 201316  read_calls = 121  wall_s = 0.83
```

**Total for the whole audit: 1,075,490 bytes = 1.08 MB across 3 files = 0.011% of the 9.78 GB corpus.**
Reproducing every number in this document costs ~1 MB and a 16 MB one-off install.

### Why range reads work here (and the check that would break it)

`fsspec`'s `HTTPFileSystem` returns a seekable `HTTPFile`; h5py 3.x accepts a seekable file-like
object as its file argument, so HDF5 metadata (superblock, object headers, B-trees, chunk indices)
is fetched block by block. The host answers **HTTP 206 Partial Content** with no auth, no cookies,
no challenge — MEASURED, 121–377 requests per file, zero non-206 responses in this audit.
**Failure mode to watch:** if CZI ever drops range support, the host would return 200 with the full
4.94 GB body and the open would silently begin a full download. Guard with
`curl -sS -r 0-1023 -o /dev/null -w '%{http_code}'` and require **206** before running h5py.
`block_size=2**18` (256 KB) is the tuning knob: larger blocks mean fewer requests but more bytes per
metadata hop; 256 KB gave 121 requests for 201 KB read — the read amplification is ~1.6×.

---

## Appendix A — full obs column list, All-cells H5AD (71 columns)

MEASURED, `sorted(h["obs"].keys())`:

```
G2M.Score  Phase  S.Score  _index  age_at_intial_diagnosis  assay  assay_ontology_term_id
author_cell_type  cell_type  cell_type_epi  cell_type_ontology_term_id  core_id
days_from_first_osi  days_osi_at_collection  development_stage
development_stage_ontology_term_id  disease  disease_ontology_term_id  donor_id
egfr_primary  egfr_secondary  experimental_condition  experimental_condition_ontology_term_id
facets_fga  facets_frac_loh  facets_ploidy  facets_purity  facets_wgd  has_ihc  has_impact
histology  histology_predominant_short  impact_tmb  is_primary_data  is_tumor_cell  mapk_alt
nCount_RNA  nFeature_RNA  observation_joinid  on_osi_at_collection  oncogenic_mutations
percent_mito  percent_ribo  perturbation_types  prior_non_egfr_targeted  prior_therapy  prior_tki
procedure_type  rb1mut  sample_has_tumor  sample_id  scrna_histology  secondary_mapk
self_reported_ethnicity  self_reported_ethnicity_ontology_term_id  sequencing_type  sex
sex_ontology_term_id  site_of_tissue  site_of_tissue_simple  smoking_history_simple
stage_at_initial_diagnosis  stage_at_initial_diagnosis_simple  stage_of_tissue
stage_of_tissue_simple  suspension_type  time_point  tissue  tissue_ontology_term_id  tissue_type
tp53mut
```

Histotime has **147** obs columns (extra time-series/histotime fields); Epithelial has 71.

`sequencing_type` is a single category (`NucSeq`) throughout — single-nucleus, which matters if the
protocol assumes whole-cell. `assay`: 10x 3' v3 382,989 cells / 10x 3' v4 71,954 cells.
`procedure_type`: Fresh Frozen 182,247 / Resection 120,868 / Biopsy 108,668 / Lobectomy 36,257 /
Effusion Drainage 6,615 / Laminectomy 288. `tissue`: 13 categories, lung dominant (354,700).
`self_reported_ethnicity`, `sex`, `development_stage` present as both label and ontology-term-id.

## Appendix B — what is MEASURED vs VERIFIED-BY-DOCUMENT

**MEASURED (read out of an API response or the HDF5 file in this session):**
- 3 datasets, ids, cell counts 219,764 / 454,943 / 146,703, titles, schema_version 7.1.0.
- `cell_type` label set (9) and per-class counts in all three files; `author_cell_type` (9);
  `cell_type_epi` (14 incl. NA) with counts.
- `donor_id` column name, 73 categories, 0 missing, min 288 / max 24,113 cells per donor.
- donor-disjoint 5-fold feasibility, both assignments, per-fold-per-class counts.
- 32,358 genes on `var/_index`; `X` and `raw/X` shapes, `csr_matrix`, float32.
- `raw/X` values integral (0% non-integer in a 5,000-value sample, max 401); `X` values non-integer
  (100%, max 6.6141). `layers` empty. `uns` key list.
- `is_primary_data` False for Epithelial + Histotime, primary_cell_count 0.
- `assay` v3 382,989 / v4 71,954; `disease` 4 categories; `time_point` TN/PD/MRD; `sequencing_type`
  NucSeq; `procedure_type` 6 categories; `sample_id` 73 categories.
- All byte counts, request counts, and wall times in the Evidence log.
- HTTP 206 on range requests; no 403/Cloudflare/429 in any response.

**VERIFIED-BY-DOCUMENT / BY-API-CONTRACT (stated, not read from data):**
- `raw_data_location` = `"raw.X"` (API field, and the file agrees) — the API's claim is
  by-document; that `raw/X` exists in the file is by-measurement.
- `feature_biotype` = `["gene"]` (API) — consistent with the 32,358 `var` axis, but the per-feature
  biotype column itself was not read.
- CXR schema 7.1.0 conventions (which slot holds counts, that `X` is cell-normalised + log1p) —
  the file does not state the normalisation; see the settling check in §3.
- That the 27-class label set belongs to the Parkinson's "Parkinson's disease v2" dataset —
  from `docs/clean-eval-protocol.md:143-169`, itself recorded there as MEASURED via the API on an
  earlier date. Not re-verified here (that collection was not queried in this audit).

**NOT DETERMINED (would need a check):**
- The normalisation factor behind `X` (check: `expm1(X).sum(axis=1)` constancy).
- Whether every `donor_id` appears in every cell_type class in the Histotime/Epithelial subsets —
  the 5-fold simulation was run on the All-cells dataset only, which is the primary one.
- Whether `sample_id` is strictly 1:1 with `donor_id` (both have 73 categories; not crosstabbed).
