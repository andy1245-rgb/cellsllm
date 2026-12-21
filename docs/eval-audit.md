# CellGemma — audit of the headline evaluation claim

**Claim under audit.** 48.9% Pearson-Δ Normalized Recovery for CellGemma, against 32.7% for a
mean-shift baseline and 30.8% for TxPert, over 32 held-out settings, with all 8 competitors
retrained by the authors in the authors' own harness.

**Everything below accessed 2026-12-21** (UTC). Sources and per-number rows in
[../PROVENANCE-eval.md](../PROVENANCE-eval.md).

**Primary source.** Technical report PDF,
<https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf> — downloaded this
session, HTTP 200, 18,031,525 bytes; text extracted to 7,795 lines. Page references below are the
report's own page numbers. Preprint: bioRxiv `10.64898/2026.12.02.770332`, v1, dated 2026-12-07.

**Method — what I did rather than read.**
1. Extracted the report text and located Eq. M.13, §M.3.2, §M.2.3, Table A.9, and the code/data
   availability statements.
2. **Recomputed** the headline aggregate from the per-setting values printed in Table A.9, and
   compared it to an alternative normalisation to establish which one produced the number.
3. Read the `pearson_delta` implementation in the public `ArcInstitute/cell-eval` package.
4. Enumerated all 41 discussion threads on the Hugging Face model card and read the
   metric-clarification, split-manifest and leakage threads.

**Verdict, up front.** The arithmetic is real and reproduces exactly. The metric is
per-setting-normalised, and the comparison against the mean shift is a comparison of two
Normalized-Recovery values computed by the same formula. What cannot be verified from the released
artefacts is the thing the comparison rests on: the 32 setting definitions and the evaluator are
not published, no author has answered any of the 41 public clarification threads, and the
reference baseline that CellGemma is scored against is also supplied *to* CellGemma inside its
prompt. I found no independent re-run that reproduces 48.9%.

---

## 1. What "Pearson-Δ Normalized Recovery" computes

### 1a. The metric, verbatim

> "1. Normalized Recovery (per-task fidelity over applicable splits): For each evaluation setting
> 𝑠 ∈ 𝑆ₘ where method 𝑚 is applicable, raw performance 𝑣ₘ,ₛ is linearly rescaled between the
> unperturbed control baseline 𝑣_ctrl,ₛ (predicting zero perturbation shift, mapped to 0) and the
> empirical split-half replicate upper bound 𝑣_upper,ₛ (mapped to 1):
> NormalizedRecovery(𝑚) = (1/|𝑆ₘ|) Σ_{s∈Sₘ} (𝑣ₘ,ₛ − 𝑣_ctrl,ₛ)/(𝑣_upper,ₛ − 𝑣_ctrl,ₛ)   (M.13)"
> — report §M.3.3, p. 38

> "Averaging strictly over 𝑆ₘ evaluates modeling quality on a method's supported domain without
> penalizing unsupported modalities or holdout regimes."
> — same section

### 1b. Per-setting, not global — and I checked it arithmetically

The formulation is a **per-setting** rescale: numerator and denominator are both indexed by `s`,
inside the sum. That is not just the reading of the printed formula — the number reproduces only
under it.

From the 32 rows of Table A.9 (p. 66), applying Eq. M.13 row by row with the printed `CC`, `UB` and
`MS` columns:

| aggregation applied to Table A.9 | CellGemma | Mean shift |
|---|---:|---:|
| **per-setting, Eq. M.13 as printed** | **0.4892** | **0.3271** |
| global constant: `(mean CG − mean CC)/(mean UB − mean CC)` | 0.4977 | 0.3351 |
| `mean CG / mean UB` | 0.4946 | 0.3310 |

The first row is the published pair (48.9%, 32.7%). A **global** normalisation constant produces
0.498 / 0.335 and is therefore *not* what was done. An independent party reached the same result by
the same route:

> "I did the following arithmetic on the public reported values only. Applying Equation M.13 row by
> row with the printed CC values and averaging reproduces 48.92% for CellGemma and 32.71% for mean
> shift. Setting the CC score to a numeric 0 in every row instead gives 48.59% and 32.35%."
> — Hugging Face discussion #15, rpinho1, 2026-12-03,
> <https://huggingface.co/google/cellgemma-e4b/discussions/15>

**So the ranking is not an artefact of a global constant.** Two consequences of the per-setting
form worth stating, both measured from Table A.9:

- **The denominators are positive in all 32 settings**, so the rescale is strictly monotone and
  cannot change the ordering of methods *within* a setting. It changes only the weight each setting
  carries in the average.
- **That weight is uneven but not dominated by one setting.** `v_upper − v_ctrl` runs 0.605
  (L1000, unseen cell line) to 1.024, a 1.69× range. Each setting contributes 2.6%–4.4% of the
  sum. No single setting carries the aggregate.

### 1c. The zero point is not exactly zero, and the report's own two descriptions of "Pearson Δ" disagree

Eq. M.13 maps "predicting zero perturbation shift" to 0. Under Pearson Δ that prediction is a
constant vector, so the correlation is undefined — the report does not say what value it used, and
the arithmetic above shows the printed `CC` column (nonzero in **31 of 32** settings, spanning
−0.109 to 0.048) is the value that reproduces the headline. Substituting a literal 0 moves 48.92 →
48.59 (thread #15 above). The question was put and has no answer:

> "Equation M.13 (p. 38) rescales between the control baseline (0) and the split-half upper bound
> (1). For Pearson Δ the control baseline predicts a zero shift, so the correlation is undefined
> (constant vector). What value of v_ctrl,s did you use for Pearson Δ, and how are settings handled
> where v_upper,s = v_ctrl,s?"
> — HF discussion #29, rciccone, 2026-12-07,
> <https://huggingface.co/google/cellgemma-e4b/discussions/29>

**More seriously, the report defines the underlying metric in two incompatible ways:**

> "Magnitude and direction metrics, comprising Pearson correlation **on differentially expressed
> genes** (DEGs; Pearson Δ) …" — report §2.2, p. 6

> "…cell-eval computes the Pearson correlation coefficient 𝑟𝛿 between predicted and ground-truth
> perturbation effect vectors 𝛿̂ = ȳpred − x̄ctrl and 𝛿 = ȳreal − x̄ctrl **across all 𝐺 measured
> genes**. We refer to this metric as Pearson Δ throughout the paper." — report §M.3.3.2, p. 37

The public `cell-eval` source implements the second reading, not the first:

```python
def pearson_delta(data, embed_key=None):
    """Compute Pearson correlation between mean differences from control."""
    return _generic_evaluation(data, pearsonr, use_delta=True, embed_key=embed_key)
# _generic_evaluation: x = perturbation_effect("pred"), y = perturbation_effect("real")
# perturbation_effect: effect = pert_pred - ctrl_pred  (abs=False)
```
— `src/cell_eval/metrics/_anndata.py`, `_types/_anndata.py`, on `main` at access date,
<https://github.com/ArcInstitute/cell-eval>

No DEG subsetting appears in that path. Which reading was actually used for Table A.9 is
**UNVERIFIED**; it would be settled by the evaluation script or by a cell-eval version number, and
the report cites neither. It is not a cosmetic ambiguity — a third party measured the same
predictions both ways on the 50 public Arc VCC validation targets:

| genes scored per target | CellGemma Pearson Δ | mean shift | paired difference (95% CI) |
|---|---:|---:|---:|
| all 18,080 measured genes | 0.16371 | 0.16279 | +0.00092 (−0.00064 to +0.00258) |
| 100 largest observed absolute shifts | 0.26765 | 0.25187 | +0.01577 (+0.00817 to +0.02444) |
— HF discussion #13, rpinho1, 2026-12-03,
<https://huggingface.co/google/cellgemma-e4b/discussions/13>

Under the all-genes reading the CellGemma–mean-shift difference on that setting is not
distinguishable from zero; under the DEG reading it is. Both readings are in the report.

---

## 2. The 8 competitors: how they were retrained, and where the asymmetry is

### 2a. What the report states, verbatim

> "To ensure fair comparison, all models were retrained within a standardized framework on the
> shared 19,881 gene vocabulary without HVG filtering, evaluated on identical splits. For models
> with pretrained upstream encoders (Tx1-3B, STATE-SE 600M, scGPT), we freeze published encoder
> weights and retrain downstream prediction heads. For end-to-end models (TxPert, GEARS,
> C2S-Scale 27B, Rhaister, MLP), we retrain fully on our training partitions."
> — report §1, p. 6

> "All models are trained and evaluated over the identical 𝐺 = 19,881 canonical protein-coding gene
> vocabulary used by CellGemma without subsetting to HVGs, ensuring direct comparability across all
> benchmark regimes. Trainable models are optimized using Adam or AdamW, **with hyperparameters
> tuned per model and dataset**. All prediction architectures, graph networks, and downstream
> state-transition heads are retrained on our standardized benchmark training splits, with frozen
> pre-trained weights retained strictly for upstream embedding backbones (e.g., Tx1-3B, STATE-SE
> 600M, ESM-2)."
> — report §M.3.2, p. 34

The eight: C2S-Scale 27B, TxPert, GEARS, scGPT, Tx1-3B (+ retrained STATE-ST head), STATE-SE 600M
(+ STATE-ST head), Rhaister, and a full-transcriptome MLP conditioned on Morgan fingerprints /
ESM-2 embeddings — plus the mean-shift baseline as a ninth reference. Per-model architecture
descriptions run pp. 34–36.

### 2b. Same data? No — and this is disclosed, not hidden

- **Baselines:** trained on "our standardized benchmark training splits" (§M.3.2) — the benchmark's
  own training partitions, at the shared 19,881-gene vocabulary.
- **CellGemma:** a continued-pretrained foundation model — "more than 564 million single-cell
  profiles … 500 billion tokens and … fine-tuned on 10 datasets spanning 15,905 perturbations"
  (bioRxiv abstract) — whose *fine-tuning* stage uses the same 10 datasets, but whose pretraining
  stage uses two atlases the baselines never see: "CZ CELLxGENE & HCA … 717 curated public scRNA-seq
  datasets" and "scBaseCount. A multi-species single-cell gene expression corpus" (§M.2.1, p. 29).

So the comparison is a 4.5B-effective-parameter LM with 500B tokens of transcriptomic pretraining
against models trained on the benchmark's training partitions. That is the *point* of a foundation
model comparison, but it is not a same-data comparison, and the report does not claim otherwise.

### 2c. Same compute? Same search budget? Same epochs?

- **No compute matching is reported.** CellGemma's fine-tuning is specified to the step: "We
  fine-tuned for 13,000 steps … a global batch size of 256 sequences (~4.19 × 10⁶ tokens per step)"
  on "TPU v5p accelerator pods configured in an 8x8x8 3D torus topology (512 chips)" (§M.1.2,
  pp. 25–26).
- **For the eight baselines there are no epochs, no step counts, no batch sizes, no learning
  rates and no search budgets anywhere in §M.3.2.** The only statement is "hyperparameters tuned
  per model and dataset".
- **No seeds and no repeated runs anywhere.** I grepped the full extracted text for seed / repeat
  language: zero hits. Every number is from a single split and (as far as the report states) a
  single training run. A third party asked this directly on 2026-12-08 —

> "3. Whether the reported results use a single data split or multiple splits, and whether model
> training was repeated with different random seeds."
> — HF discussion #1, ShaWonandYan, 2026-12-08,
> <https://huggingface.co/google/cellgemma-e4b/discussions/1>

— and it is unanswered. **UNVERIFIED** by the report: the training-epoch count and tuning budget
for each of the eight. That would be settled by the harness config or per-baseline appendices.

### 2d. Asymmetries that favour CellGemma

**(i) CellGemma is handed the competitor's prediction inside its prompt.** Each split regime
supplies CellGemma a different population shift as an input field, and CellGemma predicts the
*residual* against it. Verbatim, from Table M.2 (pp. 26–27) and §M.1.1:

> "In-prompt prior field (Mean Global prediction:): MT-ND4 MT-ND5 MYO1E PABPC1 MT-ATP6 MT-CO1 …"
> "You are given the dataset-wide average prediction in 'Mean Global prediction:' and you need to
> predict the residual from that mean to the true final expression."

The four prior fields are the perturbation-specific shift, cell-line-specific shift, dataset-wide
global shift, and the additive combination for combinatorial screens — i.e. the same objects §M.3.1
defines as the **Mean-Shift Baseline** (§M.3.1, p. 33). None of the eight competitors receives
that field. The report's own ablation quantifies what the prior buys: "Providing empirical residual
priors more than doubles the feedforward baseline's Pearson Δ (0.164 → 0.352)" (§A.3.2). So the
32.7% mean-shift figure is simultaneously the comparator and a supplied input feature.

**(ii) TxPert is run without the knowledge graphs its original paper used.**

> "While the original study evaluated configurations augmented with proprietary phenomic and
> transcriptomic knowledge graphs (such as Recursion's PxMap and TxMap) [64], our benchmark
> evaluates the open-source implementation over public GO and STRING PPI networks, **which may
> influence predictive performance**." — report §M.3.2, p. 35

**UNVERIFIED** whether that accounts for any of the 30.8% vs 48.9% gap; it would be settled by
running TxPert' with the original prior graphs.

**(iii) The one asymmetry that runs the other way:** CellGemma is evaluated with stochastic
sampling — "For evaluation, we run inference with CellGemma using stochastic temperature sampling
(𝑇 = 0.7)" (§M.1.2, p. 26). The report states nothing about competitor decoding, so I cannot
compare it. Sampling noise can only hurt CellGemma.

### 2e. The coverage asymmetry the report itself flags

Applicability differs across methods. What I verified from Table A.9: CellGemma, MLP and C2S-Scale
27B have a value in all 32 settings; TxPert has one in 30 (absent only for the two TISCH2 rows,
recomputed below); Rhaister in 13 (the report states 13 applicable settings, p. 7; my count of its
column agrees). The report otherwise gives only the overall range "|𝑆ₘ| ∈ [11, 32]" (p. 38) without
per-method counts for the remaining five. The report states the consequence plainly:

> "Because the eight baselines overlap simultaneously on only six cytokine settings, benchmark
> claims rest on paired comparisons on shared splits. Averaging across differing subsets compares
> non-equivalent tasks." — report §2.1, p. 6

On the two headline numbers the subset choice turns out not to matter: TxPert's 0.3082 is averaged
over its 30 applicable settings, and CellGemma restricted to **the same 30** gives 0.4909 — within
0.002 of its 32-setting 0.4892, and above TxPert in 30 of 30 settings (recomputed from Table A.9).
But the comparison against the other seven competitors is not on a common setting set, and the
report's own statement above says what that means.

### 2f. Published ranking (Pearson Δ, Figure 1b, p. 4)

Normalized Recovery: CellGemma 0.489 · Rhaister 0.429 · **mean shift 0.327** · TxPert 0.308 ·
STATE-SE 600M 0.269 · Tx1-3B 0.267 · GEARS 0.259 · MLP 0.205 · C2S-Scale 27B 0.162 · scGPT 0.128.

**Seven of the eight retrained competitors land below the mean-shift baseline on this metric.**
Rhaister, the only one above it (0.429), covers 13 of 32 settings. So the headline 30.8% vs 48.9% is
one row of a larger pattern: the authors' re-implementation of the published methods did not beat
a population-shift baseline on Pearson Δ, and their own model did. That is either a strong result
about CellGemma or a statement about the harness; the released artefacts do not let a third party
separate the two.

---

## 3. The 32 settings, and whether the number is reproducible

### 3a. The settings are named but not defined

Table A.9 (p. 66) names all 32 settings exhaustively — I counted them, and my count matches the
report's `N_settings = 32`:

| dataset | settings |
|---|---|
| Tahoe-100M | 4 (unseen pert./cell, unseen pert., unseen mechanism, unseen cell line) |
| EmeraldBay | 4 (same four) |
| SciPlex 3 | 3 (unseen pert./cell, unseen pert., unseen mechanism) |
| LINCS L1000 | 3 (unseen pert./cell, unseen pert., unseen cell line) |
| Nadig/Replogle | 4 (HepG2, Jurkat, K562, RPE1) |
| Virtual Cell Challenge | 1 (unseen gene KD) |
| Norman CRISPRa | 3 (both genes seen, one gene seen, both genes unseen) |
| Parse 10M PBMC | 4 (unseen pert./cell, unseen pert., unseen donor, unseen cell type) |
| Dong PBMC | 4 (same four) |
| TISCH2 Cohorts | 2 (within study, cross study) |

§M.2.3 (pp. 32–33) describes the seven generalisation regimes and the cross-dataset holdout
synchronisation. **What is not published is the set of entity IDs** — which cell lines, compounds,
MoAs, gene targets, donors, cytokines and cohort accessions are in each split.

### 3b. The harness is withheld

The Code availability statement (p. 17) names exactly four released objects:

> "The inference code, trained CellGemma model weights, extended gene-native tokenizer (comprising
> the 262,144 base Gemma 4 vocabulary tokens and 19,881 canonical HGNC human protein-coding gene
> tokens), and pretrained expression reconstruction decoders (expression decoder weights and
> configuration files) will be publicly released … at https://huggingface.co/google/cellgemma-e4b."

I listed the repository at access date. Top level: `config.json`, `tokenizer.json`,
`tokenizer_config.json`, `generation_config.json`, three `model-*.safetensors` shards,
`model.safetensors.index.json`, `README.md`, `controls_sample.json`, `kg_sentences.json`, and a
`decoders/` directory. **No split manifests, no evaluation script, no baseline implementations, no
Normalized-Recovery code.** The metric's `cell-eval` implementation is public (Arc Institute, MIT,
<https://github.com/ArcInstitute/cell-eval>) but the report **cites no cell-eval version**, and a
third party found the report's printed Overlap@N definition differs from the cell-eval code in three
ways (denominator `min(N, |S_real|)` not the union; predicted genes pre-filtered to FDR < 0.05; both
lists ranked by absolute LFC) — HF discussion #29, above.

**Finding, stated plainly: the harness is withheld, and the setting definitions with it.** A third
party can recompute 48.9% from *the published table* (as I did, §1b), but cannot recompute it from
*the released weights* — which is the stronger claim.

### 3c. What a third party got when it tried

On 2026-12-09/10 an independent group published a 32-setting reconstruction,
<https://huggingface.co/ingenix/cellgemma-reproduction> (Apache-2.0; frozen manifest
`splits/cellgemma_splits.json`, no weights or expression data redistributed), built after an
explicit statement that the official one was unavailable:

> "Because `google/cellgemma-e4b` does not publish an official split JSON, we evaluate Google's
> released checkpoint directly on our frozen 32-setting splits … and report **all 32 settings**
> grouped strictly by modality and by split-recovery provenance"
> — the repository README, §2, accessed 2026-12-21

Their provenance tiers: **7 `exact`** (holdout entities named verbatim in the report), **18**
recovered by NNLS linear inversion against the shipped `decoders/<name>/mean_delta_global.json`
(`eqm6_locked` 9 + `eqm6_partial` 9), **7 `proxy`** (deterministic local holdouts where the report's
partitions are under-determined). Their all-32 macro result, against the report's own Table A.9
references:

| | CellGemma, all-32 macro Pearson Δ | CellGemma's prompt prior | Paper Table A.9 CellGemma | Paper Table A.9 mean shift |
|---|---:|---:|---:|---:|
| ingenix reproduction | **0.285** | 0.254 | *0.426* | *0.285* |

Their CellGemma score on the reconstructed splits lands on the **mean-shift** column (0.285), not
the published CellGemma column (0.426); their own prompt-prior baseline trails it only by 0.03.
Restricted to the 7 `exact` settings: CellGemma 0.235 against the paper's mean shift 0.268 on those
rows.

**How to read this: confounded, not a refutation.** 25 of their 32 splits are recovered or proxy, and
they note public upstream snapshots of EmeraldBay, TISCH2 and LINCS differ from the paper's internal
builds. The discrepancy could be split reconstruction or it could be the number; the withheld
manifest is exactly what would separate them. It is also not a re-run of the authors' harness — it
is a different harness the authors never released. **No independent re-run of 48.9% in the authors'
own setting definitions exists, because those definitions are not published.**

---

## 4. Train/test split, and the leakage check

**Published:** the split *regimes* and the synchronisation policy (§M.2.3, pp. 32–33), the TISCH2
cohort partition (Table A.1), the VCC 2025 and Norman anchor points, the Parse/Dong shared
CD4⁺-compartment holdout and the `IL6` anchor. **Not published:** the identifier lists.

The request was made twice, in public, and is unanswered:

> "To reproduce the 32 benchmark settings (Table A.9) and run fair, leakage-free evaluations, could
> you share the exact train/test split definitions (e.g., a small JSON/CSV of held-out IDs per
> dataset and setting)?" — HF discussion #1, rpowalski, 2026-12-01, asked again by ShaWonandYan
> 2026-12-08, <https://huggingface.co/google/cellgemma-e4b/discussions/1>

A third party also showed one tier cannot even be reconstructed approximately — the Norman
one-gene-seen tier is stated as 89 conditions, which a random split of the 73 pair-forming genes
reaches about once in 100,000 draws, while the public GEARS default split gives 43 (HF discussion
#1, rciccone, 2026-12-09). That is consistent with the report's "master evaluation pool" (§M.2.3)
and means "anchored on fixed public benchmark splits" does not make it rebuildable.

**A leakage check does exist in the report — and it answers a different question.**

> "**Pretraining Cutoff and Overlap Verification.** To verify that model performance does not
> reflect memorization from base language model pretraining, we evaluated potential overlap between
> CellGemma and Gemma 4 pretraining data. The Gemma 4 backbone was pretrained on data with a cutoff
> of January 2025 [59]; the Tahoe-100M [68], Virtual Cell Challenge [44], and EmeraldBay [57]
> datasets were released after this date, and the prospective experimental validation (Section 3)
> was conducted after it. The 19,881 gene tokens are randomly initialized at the start of CellGemma
> training, so their representations are learned from our single-cell and perturbation corpora.
> Finally, a word-level 𝑛-gram overlap analysis (13-grams, or 11-grams for shorter examples,
> combining 𝑛-gram containment and subword edit similarity checks) comparing our training data
> against the Gemma 4 pretraining corpus observed zero overlap."
> — report §M.2.3, p. 33

Read that carefully. It tests **CellGemma's training data against Gemma 4's pretraining corpus**.
It does **not** test **CellGemma's continued-pretraining corpora against the 32 evaluation
settings**. That second check is the one that matters here, because the CPT stage trains on
"CZ CELLxGENE & HCA … 717 curated public scRNA-seq datasets" and "scBaseCount, a multi-species
single-cell gene expression corpus spanning 24 species" (§M.2.1, p. 29) — aggregated public
repositories, on which the benchmark screens themselves are public. Nothing in the report states
whether treated-cell profiles from those screens were excluded from the CPT corpora, labelled or
unlabelled, and there is no train/test-overlap check in the report comparable to the ones the
broader literature now requires.

That is exactly what was asked, and it is unanswered:

> "Hi CellGemma team, could CellGemma have seen a held-out drug–cell-line response during biological
> continued pretraining, before perturbation fine-tuning began? For example, could the corpus have
> included treated-cell expression profiles from that experiment, with or without treatment labels,
> or a text summary of the measured response? Was this overlap checked across all 32 evaluation
> settings? If you ran a check, what did you find?"
> — HF discussion #17, Crollo00, 2026-12-03,
> <https://huggingface.co/google/cellgemma-e4b/discussions/17>

**UNVERIFIED.** What would settle it: a per-setting pretraining-overlap report (the CPT corpora
intersected against the 32 held-out sets), or the CPT corpus file list.

---

## 5. The baseline inside the metric, and whether mean shift is a strong bar here

Two different baselines are being conflated in the headline framing, and the report keeps them
separate.

**The metric's zero point — the unperturbed control predictor:**

> "**Unperturbed Control Baseline.** As a non-responsive baseline, the unperturbed control predictor
> assumes zero perturbation effect (Δ̄ = 0), outputting the paired control cell's unperturbed
> expression ŷ = x_ctrl. This establishes the lower performance bound corresponding to predicting no
> biological change." — report §M.3.1, p. 33

**The competitor — the mean-shift predictor:**

> "**Mean-Shift Baseline.** Rather than predicting a static mean vector that collapses cellular
> heterogeneity, a mean-shift predictor applies a pre-computed population-level shift vector Δ̄
> directly to the individual test control cell x_ctrl:  ŷ = x_ctrl + Δ̄   (M.12)"
> — report §M.3.1, p. 34

> "Crucially, this evaluates the split-dependent empirical shift formulations …: the
> perturbation-specific shift, the cell-line-specific shift, the global shift, and, for
> combinatorial perturbations where both constituent targets are observed during training … the
> linear additive combination shift …" — same section

> "We also benchmark against the mean-shift baseline, defined as the population-average expression
> shift from control." — report §2.2, p. 6

So 32.7% is not zero on the Normalized Recovery scale. The metric's zero is the control predictor;
the mean shift recovers about a third of the achievable signal. The headline "48.9% vs 32.7%" is a
comparison of two methods on a scale whose zero is a third object.

**Is it a strong or a weak baseline for this task?** The evidence says *strong*, in the specific
sense that it is the strongest of the retrained predictors on this benchmark:

- **It beats seven of the eight retrained published methods on Pearson Δ.** Every component value
  except Rhaister's sits below 0.327 (§2f). Three of them — scGPT 0.128, C2S-Scale 27B 0.162, MLP
  0.205 — are far below.
- **It is split-conditioned, not a single global vector.** For a seen perturbation it uses that
  perturbation's own training mean shift; for a seen cell line, that cell line's shift; for
  combinatorial screens, the sum of both singles' shifts. On Tahoe-100M unseen cell line the mean
  shift reaches raw Pearson Δ 0.594 (Table A.9), close to CellGemma's 0.734.
- **It is also the input to the model.** CellGemma is prompted with this prior (§2d). The comparison
  is therefore not "model vs baseline" so much as "model-plus-baseline vs baseline".

**Where its strength is contested, with measurements.** An independent reconstruction of the Norman
combinatorial rows could not reproduce the published mean-shift value from the additive prior the
report says was supplied:

> "**2. What is the MS baseline for Norman, both genes seen (0.529)?** Reconstructing the additive
> prior of Eq. M.7 over the 131 pairs for which both singles are measured, we get 0.927 on DEGs and
> 0.827 on all genes, against a split-half ceiling of 0.934 and 0.745. The published 0.529 is closer
> to what we get for a global shift (0.664 and 0.557). Is that row the additive prior, or a global
> or cell-line shift? This is not a detail for us: handed the additive prior, the model scores
> 0.884 on DEGs, below the prior it was given."
> — HF discussion #26, rciccone, 2026-12-06,
> <https://huggingface.co/google/cellgemma-e4b/discussions/26>

If that reading is right, then on that setting the "mean shift" CellGemma is scored against is a
weaker predictor than the prior CellGemma was handed. That thread's author later corrected the
comparison (the reconstruction step itself accounts for the shortfall; an oracle gene list only ties
the additive prior at 100 genes, 0.931 vs 0.927) but **the question of which shift formulation
produced the 0.529 row stands unanswered**.

Also on record: the model card's mean-shift column does not match Table A.9 on this metric —

> "I compared the 32 Pearson Δ settings in the model card with the matching rows in the technical
> report, Table A.9. The Mean Shift Baseline column differs beyond rounding in 19 rows. … All 32
> CellGemma means and standard errors agree within the displayed precision."
> — HF discussion #10, rpinho1, 2026-12-03,
> <https://huggingface.co/google/cellgemma-e4b/discussions/10>

So there are **two different published mean-shift columns** for the same 32 settings. Table A.9 is
the one that reproduces the 0.327 figure. Which internal build produced the model-card column is
**UNVERIFIED**.

---

## 6. Independent evaluation

**Yes, several; none peer-reviewed; none reproduces the 32-setting number.**

Status of the primary claim: bioRxiv `10.64898/2026.12.02.770332`, `"published": "NA"` — no journal
version recorded; Sciety shows no evaluations. (Recorded in the earlier identity note; the bioRxiv
API field was re-checked this session for the two audit preprints below.)

**Preprints auditing CellGemma specifically** (bioRxiv API, verified this session):

| preprint | DOI | date | note |
|---|---|---|---|
| "Out-of-distribution audit and post-hoc calibration of the CellGemma single-cell foundation model" | `10.64898/2026.12.06.771668` | 2026-12-08 | Pham, Nguyen, Dang Dinh (v1) |
| "Asking the Cell-Response Language Model CellGemma: Prompt Coverage, Specificity and Inference Cost" | `10.64898/2026.12.11.773294` | 2026-12-14 | Chai & Karniadakis, Brown University |

**Direct third-party measurements on the released weights**, quoted from the threads and repos
themselves, not from a summary:

- HF discussion #13 — the all-gene vs DEG reading of Pearson Δ changes whether CellGemma beats the
  mean shift on VCC (§1c).
- HF discussion #30, alex000100, 2026-12-07 (preprint `10.5281/zenodo.24943842`): "the emitted sign
  is right 86.4% of the time against real K562; the decoder's own `mean_delta_global`, with nothing
  switched on, is right 88.0%"; and on a 20-pair gold standard, "answering always 'up' scores 13/20
  and CellGemma 11/20".
- <https://huggingface.co/ingenix/cellgemma-reproduction> — 32-setting reconstruction; CellGemma
  0.285 macro Pearson Δ vs its prompt prior 0.254, against the paper's 0.426 (§3c); flagged 35.2%
  wrong-sign decoder outputs, 42–45% on Norman/Parse/EmeraldBay.
- HF discussion #33, tnnandi, 2026-12-10: on DEG-restricted metrics the gene set is selected from the
  ground truth, so the score measures fit on genes already known to change, not gene discovery for
  an unseen compound. Corroborated in-thread by a split-half ceiling that moves from 0.745 (all
  genes) to 0.934 (DEGs only) on the Norman K562 pairs.

**The prior-evaluation family finding the task asks about.** The broader single-cell foundation
model literature does report zero-shot embeddings matching simple baselines — fmaudit (bioRxiv
`10.64898/2026.11.03.763968`, 2026-11-04) reports "within a species, FM embeddings annotated cells as
accurately as principal components", and Kedzierska et al. (Genome Biology 2025) report simple
baselines winning in some cases. I want to be precise about why this is **not a direct
contradiction** of 48.9%: those are zero-shot *embedding* evaluations on annotation and integration
tasks, whereas 48.9% is a supervised, fine-tuned perturbation-response score on a benchmark whose
ceiling is a split-half replicate correlation. Different constructs; the two numbers cannot be set
against each other directly. The genuine tension is narrower and does show up in the evidence above:
on the one setting where someone measured both, the shipped no-model baseline file and the model
were statistically indistinguishable on direction (#13); the prompt prior closes to within 0.03 of
the model on the reconstructed 32 splits; and the reported gain is relative to a bar the model was
also given as an input (§2d).

**No independent re-run of 48.9% exists.** The 32 setting definitions and the harness are not public
(§3b), so no third party can re-run the authors' evaluation; the closest attempts reconstruct the
splits and get a different number.

---

## 7. What is proven, disproven, and untested

**Proven (verified here, with the artefact named).**
- Normalized Recovery is a **per-setting** rescale (Eq. M.13, p. 38), and the headline 48.9% /
  32.7% pair reproduces exactly from Table A.9 under it — not under a global constant (§1b).
- The metric's zero point is the unperturbed control predictor, a separate object from the
  mean-shift competitor, and the printed `CC` column is the value that reproduces the number (§1c).
- The eight competitors were retrained on the benchmark's training partitions at the shared
  19,881-gene vocabulary, with frozen upstream encoders where the encoder was pretrained (§2a).
- The 32 settings are enumerated by dataset and split as tabulated in §3a.
- The metric's public implementation (`cell-eval`, `pearson_delta`) matches the §M.3.3.2 wording and
  not the §2.2 wording (§1c).
- **Seven of the eight retrained competitors score below the mean-shift baseline on Pearson Δ**
  (§2f); the eighth (Rhaister, 0.429) covers 13 of 32 settings.
- The model card's mean-shift column and Table A.9's mean-shift column differ in 19 of 32 rows
  (§5 / HF #10).
- Zero of 41 Hugging Face discussion threads have a response from the model owner
  (`repoOwner.isParticipating` is `False` on all 41; 132 comments, all from community accounts) —
  counted by fetching all 41 threads this session.

**Disproven / not supported.**
- "The normalisation constant is global across the 32 settings" — a global constant gives 0.4977 ≠
  0.489. Not what was done.
- "The comparison is CellGemma against its own input" would be an overstatement: the mean shift is a
  scored competitor in its own column, not merely an input. The accurate statement is that the same
  object appears in both roles (§2d, §5).
- The mean shift is **not** a weak or trivially-beaten baseline here — it beats seven of the eight
  retrained competitors on this metric, and the one it loses to (Rhaister, 13 settings) covers less
  than half the benchmark.

**Untested / UNVERIFIED, and what would settle each.**

| item | what would settle it |
|---|---|
| Which genes Pearson Δ is computed over for Table A.9 (DEGs or all G) | the evaluation script, or a cited cell-eval version |
| What `v_ctrl,s` was used for Pearson Δ, and handling of `v_upper = v_ctrl` | author answer to HF #29 |
| The exact held-out entity IDs of all 32 settings | the split manifest — requested in HF #1, unanswered |
| Whether the CPT corpora (CELLxGENE, HCA, scBaseCount) contain held-out perturbation screens | a per-setting CPT-overlap report; asked in HF #17, unanswered |
| Epochs, search budget, compute and seeds for each of the eight baselines | a harness config or per-baseline appendix |
| Whether the 0.529 Norman mean-shift row is the additive prior | author answer to HF #26 |
| Why the model card and Table A.9 mean-shift columns differ in 19 rows | the build/commit that produced each |
| Whether 48.9% reproduces from the released weights in the authors' own splits | the harness — withheld (§3b) |

---

## Search audit — where I looked, and what kind of empty I got

**Direct fetches (all HTTP 200 unless stated):**
- report PDF `storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf` (18,031,525 bytes)
- HF model tree API `huggingface.co/api/models/google/cellgemma-e4b/tree/main`; discussion list and
  all 41 threads `…/discussions/{1..41}`
- HF user API for `emailfrom` (community user, `isPro: false`, not the org)
- `raw.githubusercontent.com/alex00010/cellgemma-measured/main/README.md`
- `huggingface.co/ingenix/cellgemma-reproduction` README + model API
- `api.github.com/repos/ArcInstitute/cell-eval` (MIT, created 2025-05-04), PyPI `cell-eval` JSON, and
  the repo sources (read `metrics/_anndata.py`, `metrics/_impl.py`, `_types/_anndata.py`)
- bioRxiv API for `10.64898/2026.12.06.771668` and `10.64898/2026.12.11.773294`
- `api.github.com/repos/y12uc231/cellgemma-analysis` — created 2026-12-02, self-declared as a
  Claude-Code-generated synthesis, not an evaluation; noted and set aside

**Searches run** (local `web-search` free-search; three queries: "CellGemma independent evaluation
Pearson Delta normalized recovery benchmark", "CellGemma evaluation reproduces 32 settings benchmark
audit", "Measuring the setup not the score CellGemma"): `VERDICT: ok` on all three, ~20 results
each, but **the topic was under-represented in the index** — the useful hits were the report PDF,
the model card and DeepMind pages returning again, plus two commentary pages
(`agentspulse.github.io/tutorials/cellgemma-model`, `neoteo.com`). Those two were **not opened**;
they are tutorial/expert-commentary, not evaluations. **The search was not how I found the
substantive material** — the HF discussion tab on the model repo was.

**Negatives and their kind:**
- *No independent re-run of the 48.9% claim* — a genuine negative about the authors' harness, not a
  failed search: the harness and split IDs are not published (§3b), so this is structurally
  impossible for a third party rather than merely unfound. What would settle it: a split manifest
  plus evaluation script from the authors, or a third party obtaining them privately.
- *No author response on the model repo* — a counted fact (0 of 41 threads), not a search that came
  up short.
- *No leakage check of the CPT corpora against the 32 evaluation settings* — a genuine absence from
  the report text; the report contains one overlap analysis, of a different pair of corpora (§4).
- *No candidate returned for an independent 32-setting replication in web search* — reported as a
  weak negative: one free-search index, three queries, and the index re-surfaced the official
  sources. Would be settled by a citation-graph search on the Zenodo/bioRxiv audits, or by reading
  each audit preprint, which I did not do.

**Walls hit: none.** Every primary URL returned 200. No rate limit, no Cloudflare challenge, no login
wall, no JS shell. The one limitation was free-search index coverage, which is a relevance-quality
limit and is recorded here rather than presented as an absence.
