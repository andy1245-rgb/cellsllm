# CellGemma — candidate design fixes, ranked

**Scope.** Nine candidate design changes, each with: what CellGemma does today, the proposed change,
the evidence it would help, the cheapest test that would falsify it, the cost, and what "better" would
have to mean. No code, no implementation, no architecture.

**Compiled** 2026-12-21 (America/Toronto). Every number below traces to a source fetched in this
session; rows in `PROVENANCE-fix-candidates.md`. Nothing is asserted from memory.

**Method.** Direct tools only (no subagents — tier nesting disabled for this profile). Report-side
quotes are from the cached text of the technical report
(`storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf`, 2026-12-01), cited by section
number (§M.1.1 etc.). External claims were re-checked live this session: arXiv abs/html pages,
Hugging Face API + `config.json` + `tokenizer.json`, the bioRxiv API, a bioRxiv PDF, Research Square,
nature.com, Crossref, and the raw README of the one third-party evaluation named most often.

**Evidence labels used throughout:**
- **INDEPENDENT** — not the CellGemma authors, not their harness.
- **AUTHOR** — Google DeepMind's own report / model card / ablation.
- **UNVERIFIED** — named, not checked this session; what would verify it is stated.

## 0. Verdict, and why the ranking is this order

**The short answer to the question behind this list:** the four choices the prior work identifies as
weakest — value encoding, tokenizer alignment, objective, ordering — are **exactly the four the report
never ablates**. §A.3.2 contains three ablations only: residual-formulation conditioning, STRING
knowledge-graph conditioning, and the asymmetric loss of the expression-reconstruction decoder. There
is no ablation of the base checkpoint, the value encoding, the tokenizer, the ordering, or the
objective. So every item below is a **missing ablation**, not a contradiction of a measured result —
and that is what makes them cheap to test rather than what makes them likely to win.

**What the ranking is keyed on** (two keys, in order): (1) cost of the cheapest test that could
falsify the item; (2) strength of the evidence already in hand. Rank positions 1–3 are free or
CPU-only; 4–6 need inference on the released weights but no training; 7–9 need a training run.
Tie-break notes are one line each.

| Rank | Item | Cheapest falsifier | Evidence strength | Why this rank |
|---|---|---|---|---|
| 1 | **#4** vocab arithmetic | one read of `tokenizer.json`, 0 GPU | resolved here | Costs nothing, is already resolved, and fixes a sentence in the report rather than the model |
| 2 | **#6** ordering control | inference-only permutation probe on released weights | INDEPENDENT, cross-domain | You cannot attribute *any* sequence claim without it, and the repo's own PREREG already makes it arm 5 |
| 3 | **#7** corpus deduplication | fingerprint audit, CPU-only | AUTHOR funnel numbers + INDEPENDENT leakage audits | Cheapest test of a headline number (564M / 500B) that no released artefact supports |
| 4 | **#2** value encoding | the source paper's own thinning probe, CPU-only | the only quantitative controlled result, but one dataset, linear probes, preprint | Best-evidenced *fix* in the list; penalised to 4 only because the fix itself needs retraining |
| 5 | **#8** batch | encode cells across two batches, measure separability | INDEPENDENT, one preprint | Directly testable on the released weights, but it tests whether batch survives rather than proposing a change |
| 6 | **#3** tokenizer alignment | fragmentation count on held-out symbols, minutes | INDEPENDENT, but a time-series paper | Measurement is free; the fix is expensive because the vocabulary is baked into the checkpoint |
| 7 | **#5** objective | needs a training arm | INDEPENDENT evidence is *against* the main alternative | Costs a training run to test something the evidence already leans negative on |
| 8 | **#9** scale | already measured by the authors | AUTHOR ablation + INDEPENDENT 400-model study agree | Not a fix: the evidence says the spend is not the lever, and CellGemma's own ablation says so first |
| 9 | **#1** base checkpoint | a new CPT from base — the most expensive test here | contested, three-way | Highest cost, contested evidence, and the named mechanism (forgetting instruction-following) does not apply to a non-conversational model |

**If you do exactly one thing:** run rank 2 (the permutation probe). It is inference on a released
checkpoint, it is hours, and it decides whether the *sequencing* half of the design is doing anything.
**If you ignore cost and ask which fix has the best evidence:** rank 4 (value encoding).

**The honest ceiling on all of this** (see §9 and the landscape review): independent evaluations of this
model family find zero-shot embeddings match or lose to simple baselines within a species, that
benchmarks are 80.4% / 77.0% contaminated, and that there is no data scaling law. Before any "fix" can
be credited with beating CellGemma, the comparison has to be against a baseline that is not the
population-mean shift. If the honest answer turns out to be that the baseline is the bottleneck and
not the model, that is the result — it is stated here rather than buried.

---

# Ranked candidates

## 1. Vocabulary-arithmetic errata — brief item 4 (rank 1)

**What CellGemma does today.** Report §M.1.1: *"CellGemma extends the foundational tokenizer
vocabulary of 262,144 tokens with 19,881 dedicated gene tokens corresponding to canonical
protein-coding genes"*, and *"While standard tokenizers encode a gene using 3 − 4 tokens, the
dedicated gene vocabulary maps each gene to a single learnable token (e.g., CD274 is a single
token)"*. The arithmetic as printed does not close: `262,144 + 19,881 = 282,025` against
`config.json` `vocab_size = 282,240` — a 215-token gap.

**The gap is resolved, from the shipped tokenizer.** I read `tokenizer.json` (40,629,537 bytes,
revision on `main`) directly and counted:

| component | count | ids |
|---|---|---|
| base Gemma 4 vocabulary | 262,144 | 0–262,143 |
| gene symbols that were **already single tokens** in the base BPE | 160 | <262,144 |
| new dedicated gene rows | 19,721 | 262,144–281,864 (contiguous) |
| `<unused_extra_N>` placeholder rows | 375 | 281,865–282,239 (contiguous) |
| **total `len(model.vocab)`** | **282,240** | 0–282,239 |

`262,144 + 19,721 + 375 = 282,240` exactly. The 215 is `375 placeholders − 160 pre-existing
single-token symbols`. `vocab_size_per_layer_input` is also 282,240, and `tie_word_embeddings` is
true, so the 375 unused rows are dead rows in both the embedding and the LM head.

The 160 are 160 `added_tokens` entries with `id < 262,144` whose id already holds the identical
string in the base vocab — e.g. `AR`, `TH`, `SON`, `SET`, `ACE`, `APP`, `MAX`, `HR`, `GC`. They need
no new embedding row, which is why the count of *symbols* (19,881) exceeds the count of *new rows*
(19,721) by exactly 160. **UNVERIFIED:** whether all 160 are canonical HGNC symbols — my filter was
a regex on uppercase strings. What would verify it: diff the report's 19,881 list against the 19,721
shipped strings.

Also inconsistent inside the report: §M.4.1 says *"single-gene knockdowns of all 19,880
protein-coding genes"*, one below the 19,881 vocabulary number.

**Proposed change.** Not a model change — a claim change. Two sentences:
(1) "extends the 262,144-token vocabulary with 19,881 canonical gene symbols, 19,721 of which
require new embedding rows (160 are already single tokens in the base tokenizer); the vocabulary
closes at 282,240 with 375 reserved `<unused_extra>` slots";
(2) name or allocate the 375 slot reserve.

**What it would mean for the tokenization claim if the arithmetic were wrong.** State the
direction of the error carefully, because the two directions say different things:
- If the shipped gene-token count were **lower** than reported (it is: 19,721 rows vs 19,881
  symbols), then the "one token per canonical protein-coding gene" claim is true of *symbols* but
  the 160 are carried by base-vocab embeddings that were **not** re-initialised for the gene role —
  they were pretrained on natural-language text. So 160 of 19,881 genes (0.8%) enter CellGemma with
  a language-pretrained embedding rather than a randomly-initialised one. That is a *difference in
  kind* at the embedding level for those genes, and it is the only place in the vocabulary where the
  "randomly initialized" statement (§M.1.1) is not literally true.
- If the reported 19,881 were **unverifiable** (no released list), the sentence "dedicated gene
  tokens corresponding to canonical protein-coding genes" would be unfalsifiable, and the
  "up to fivefold sequence compression" figure (§M.1.1 / Figure M.1, *"19,881 dedicated single-gene
  tokens for up to fivefold sequence compression"*) would have no denominator.
- What is **not** affected: nothing in the encoding, the objective, or the benchmark. Report and
  tune the claim; do not touch weights.

**Evidence.** AUTHOR (report §M.1.1, Figure M.1, §M.4.1) against a direct read of the released
artefact (INDEPENDENT observation of an AUTHOR artefact).

**Cheapest falsifying test.** Already run here: `json.load(tokenizer.json)` → `len(model.vocab) ==
282,240`, and the id layout above. Ten lines, seconds, no GPU. A claim that survives is one whose
arithmetic closes against that file.

**Cost.** Zero. One read of a 40.6 MB file.

**What "better" would have to mean.** Not a metric on model outputs: an exact count that closes.
Win = the sentence about 19,881 gene tokens is consistent with `len(model.vocab)`, a >= 1-file
artefact, and the 375 placeholder rows are accounted for. No benchmark moves.

---

## 2. Ordering — brief item 6 (rank 2)

**What CellGemma does today.** Rank order *is* the encoding. §M.1.1: expressed genes *"are sorted in
descending order of expression magnitude. The top-K_source expressed genes (K_source = 1,000) are
concatenated into a space-separated sequence of dedicated gene tokens"*, and *"This rank-based
formulation captures the cell's baseline transcriptional identity while remaining invariant to
absolute sequencing depth."* The output side is ordered too: expressed genes are ranked by absolute
residual magnitude and interleaved up/down (`+CD274 -MYC …`). Nowhere in §A.3.2 is there an arm with
the order permuted, and nowhere a comparison against an order-free pooling of the same tokens.

**Proposed change.** Three options, in increasing cost — the first is mandatory and costs nothing:
(a) **the shuffled-order control**: identical token multiset, order permuted, same CPT budget
(GPUs) — this is already arm 5 of this repo's `PREREG.md`;
(b) a learned order (DynaTab's design: dynamic feature ordering, gains concentrated in high
dimension) — but note the transfer analysis says a learned order is a hyperparameter, not a
semantic given;
(c) a non-order alternative: **genomic coordinate order** (canonical, arbitrary with respect to
expression — so it is an *order-free-in-spirit* control rather than an order that carries
magnitude), or **pathway membership** (a set, so the backbone's attention sees a bag).
Note that (c) is also what a value-encoding change (rank 4) implies: if magnitude becomes an
explicit token, the order stops carrying information and the shuffled arm becomes the honest null.

**Evidence it would help.**
- INDEPENDENT, cross-domain: order is a hyperparameter that needs a control arm. TabPFN v3 is not
  permutation-invariant over its columns but its default ensemble removes the measurable effect (and
  hand-ordering "only pays off for product interactions with the shuffle switched off"); TabXLLM has
  to *impose* column-permutation invariance by RL post-training; adversarial table permutations flip
  LLM answers; DynaTab learns an ordering and reports significant gains concentrated in
  high-dimensional data. Transfer analysis §2.1 conclusion: *"any experiment claiming a sequence
  model wins must include a shuffled-order (or order-free pooling) control arm."*
- INDEPENDENT, in-model: the third-party evaluation `alex00010/cellgemma-measured` reports the
  emitted list is **not** the prompt reordered (ρ = +0.30), and that coverage of prompt genes falls
  with depth (73% in the first 25 → 14% past rank 400). Read directly from that repo's README this
  session.
- AUTHOR: the report's own claim that rank order carries the cell's identity is exactly the claim
  the shuffled arm tests. The report does not run it.

**Cheapest falsifying test (inference-only, no training).** Take ~100 of the released control
prompts in `controls_sample.json`. Build the same prompt twice: `Source:` in expression order, and
`Source:` with the 1,000 gene tokens permuted. Generate at fixed temperature 0, and measure how far
the emitted residual sequence moves (Jaccard on the top-20 emitted genes, and the sign-flip rate per
gene). **If the emitted list barely moves under permutation, the model is not reading order at all
and the sequenced-sentence claim is void** — that is the falsifier. If it moves a lot, order is
load-bearing and the *learned-order* variant has a case. Cost: one 8B model, hundreds of short
generations, no GPU cluster.

**Cost.** Falsifier: hours, inference only, on the released weights (note: 7.73B BF16 params ≈ 15.4
GB of weights — an Intel Arc 140V 16 GB box is at the edge — UNVERIFIED that the Gemma-4
`Gemma4ForCausalLM` path runs on XPU). The real arm: one CPT budget share.

**What "better" would have to mean.** Metric: Normalized Recovery on the same 32 held-out settings,
same harness, same prompts. Win = ordered arm > shuffled arm by more than seed std across 5 seeds
(PREREG P3). A *failure* of that comparison is also a result: order contributes nothing beyond the
token multiset, and the design simplifies.

---

## 3. Deduplication of the 564M-cell corpus — brief item 7 (rank 3)

**What CellGemma does today.** The headline: *"more than 564 million single-cell profiles …
500 billion tokens"*. The report never says cells were deduplicated. The token *"deduplicated"*
appears **once** in the whole report — *"the deduplicated census of 15,905 unique perturbations"*
(Figure A.2), i.e. perturbations, not cells. The corpus is described as two public atlases: *"CZ
CELLxGENE & HCA": 717 curated public scRNA-seq datasets*, and *"scBaseCount": 24 species, 10
task distributions* (§M.2.2), mixed 45% / 45% / 10% WikiCrow (§M.4.3 dataset weights).

**The number that makes this urgent is the authors' own funnel** (Figure A.1 caption):
*"Stage 1 continued pre-training (CPT … 445.7 M raw cells yielding 245.1 M emitted examples) and
Stage 2 perturbation SFT (… 119.4 M raw cells yielding 10.7 M emitted examples)"*. So:
- `445.7M + 119.4M = 565.1M ≈ "more than 564 million"` — the headline counts **raw cells**;
- the number of emitted CPT training sequences is **245.1M**, and SFT sequences **10.7M**;
- the ratio (245.1 / 445.7 = 0.55) is not described as deduplication, and no duplicate-rate
  measurement appears anywhere in the report.

**Proposed change.** A deduplication measurement *before* any claim about depth: per-assay,
near-duplicate detection over the CPT and SFT corpora (cell-level and donor-level), reporting
(a) exact duplicates, (b) near-duplicates by UMI/count fingerprint, (c) cross-dataset overlap
between CELLxGENE/HCA and scBaseCount (they are both public atlases; overlap between a "717-dataset
aggregation" and a "24-species corpus" is the expected case, not an exotic one).

**Evidence it would help.**
- INDEPENDENT: pretraining overlap between scFM corpora and public data is measured to be **large
  and not hypothetical** — scContam found 80.4% of PBMC-3k cells and 77.0% of the CELLxGENE
  pancreatic-islet cells carrying pretraining-overlap evidence against Genecorpus-30M, vs 0% for
  post-cutoff AIDA v2 and Tahoe-100M; and contaminated cells embed measurably more tightly than
donor-matched clean cells (permutation p = 0.030 / 0.014 / <0.002 across three architectures).
  That is duplicate-driven correlation of the exact kind this audit tests for.
- AUTHOR: the depth-scaling ablation (Figure 4) is interpreted as *"depth saturates early"*: 5% of
  the data reaches NR **0.453**, 100% reaches **0.489** (+0.036 for 20× data) at matched FLOPs
  (6.9×10^19 → 1.3×10^21). **If a large share of that corpus is duplicated cells, the "20× depth"
  axis is partly a 20× redundancy axis, and the saturation curve has a much more boring explanation
  than "representation learning saturates E"**. This connects item 7 to item 9 — see rank 8.
- INDEPENDENT: a 400-model / 6,400-experiment study on 22.2M cells finds the same plateau and *"no
  clear data scaling laws"* (see rank 8).

**Cheapest falsifying test.** CPU-only, no GPU, no model: sample k = 50,000 cells from the CPT
corpus, compute a count-vector fingerprint (or MinHash over the top-500 gene multiset), and report
the duplicate-rate per dataset and the cross-corpus overlap. **Falsifier: duplicate rate < 1%**, in
which case the concern is closed and the depth curve stands as reported. Report the empty as a
measured rate, not as "nothing found".
Note the access caveat: the corpus is CELLxGENE/HCA and scBaseCount, not released by the authors; the
audit runs on the upstream public deposits that the report names, so the result is an audit of the
*stated* corpus rather than of a shard index. If the per-dataset cell counts were released per
Figure A.1's radial bars, a first pass over the *counts* (not the cells) would already flag double
counting across the two atlases.

**Cost.** 0 GPU. CPU-only; a Python pass over metadata or a subset of fingerprints is hours to a
day, dependent on how the upstream atlases are staged.

**What "better" would have to mean.** Two metrics. (i) Duplicate rate: the measurement result is
itself the deliverable. (ii) Downstream: a dedupe pass at the *same* token budget reaching the same
or higher NR on the same 32 settings — i.e. **tokens-per-NR improves** — is the win. Falsified if
deduped corpus at matched FLOPs loses NR (which would mean duplicates were useful sampling data, a
real and reportable outcome).

---

## 4. Value encoding — brief item 2 (rank 4)

**What CellGemma does today.** Magnitude is carried by **rank position only**, and the token carries
**sign only**. §M.1.1: input = top-1,000 genes sorted descending by expression, one token each, no
value token; output = *"expressed genes are ranked by absolute residual magnitude |δ_res,g|. Genes
with positive residual shifts (δ_res,g > 0) receive a + prefix (e.g., +CD274), while downregulated
residuals (δ_res,g < 0) receive a − prefix (e.g., -MYC)."* Continuous magnitude is recovered
**downstream** by a per-dataset MLP decoder (`decoders/<dataset>/`) under an **asymmetric MSE** loss
with an overprediction penalty `α = 50` (§M.1.2, eq. M.10), trained *"independently for each dataset
(and for each cell line within the genome-scale Nadig & Replogle Perturb-seq CRISPRi screens)"*.

**The value was computed and then thrown away.** §M.2.2 preprocessing is *"Pseudobulk the raw
counts, subset to protein-coding genes, library-size normalize, and apply log1p"*. The normalized
numeric value therefore exists at exactly the moment the token sequence is built — and is not
serialized, on the stated ground that *"This rank-based formulation … remain[s] invariant to
absolute sequencing depth."*

**The three cited comparisons, verified live this session:**

| Model | Encoding | Verified quote | Read |
|---|---|---|---|
| Chronos (arXiv 2403.07815v3) | **4096** tokens incl. PAD+EOS; **uniform** bins over `[c_1 = −15, c_B = +15]` | *"We set the vocabulary size, V_ts, to 4096, including the special tokens (PAD and EOS)"*; *"scaling and quantizing them into equal-sized bins within the interval [c_1 = −15, c_B = +15]"* | abs + html v3 |
| TEMPO (arXiv 2611.04482) | **625**-code FSQ vocabulary from a frozen tokenizer, 4-step patches; Qwen3-4B backbone; macro-F1 89.0 / 85.0 / 86.0 | *"A frozen tokenizer maps four-step patches to a 625-code vocabulary"* | abs |
| "Rank or Value?" (Research Square rs-10461235 v1) | value bins **0.857** vs corpus-median rank **0.776** macro-F1 at 25% UMI retention | *"At 25% retention, value-bin macro-F1 was 0.857 while corpus-median rank macro-F1 was 0.776"*, *"value bins retained 5.9 macro-F1 points more (95% bootstrap interval, 5.6–6.3; Holm-adjusted p < 10−8)"*, unscaled rank control 0.799; 2,638 PBMCs, 18,974 genes, 5 folds, 30 paired realizations/depth | abstract |

**Read the third one carefully — it is contested, and it is not about transformers.** The same
abstract says in its own words: *"These results do not compare pretrained transformers."* It is
linear probes on **one** dataset (2,638 PBMCs), a preprint. 

**Proposed change.** Replace rank-as-magnitude with an **explicit, normalized value token after each
gene token**: take the already-computed `log1p(library-size-normalized)` value, scale per gene (or
per cell) to a fixed range, and quantize to a **small** vocabulary. What I would use and why:
- **Not 4096.** Chronos's 4096 is a *whole-series* vocabulary where the token *is* the value; in
  CellGemma's sequence the gene token already carries the identity, so value tokens are a second
  axis of the vocabulary and 4096 of them would be 4096 × the value axis on top of 19,881 genes.
  arXiv 2511.11622 (rank 6) explicitly argues small vocabularies with pretrained weights are an
  advantage, and that *"pretrained models consistently leverage well-designed tokenizers more
  effectively, particularly at smaller vocabulary sizes"*.
- **A signed uniform bin resolver in the tens to low hundreds (e.g. 2 × 64 = 128), one per gene slot** —
  i.e. a bounded codebook, TEMPO-like in spirit (625 codes) rather than Chronos-like in size, and
  *uniform in a bounded range* rather than quantile, because the grid must be stable across datasets
  and assay depths. Plus a continuous/no-quantization control (the rank encoding is that control).
- **Keep the sign as the sign** — the `+/−` prefix is already free and is the one part of the output
  A head can regress directly on. Note the decoder's stage 2 already does exactly this (asymmetric
  MSE, α = 50), so a magnitude-regression head is *not* a new idea, it exists — the change is only
  to feed the decoder a magnitude it did not have to reconstruct from a *position*.

**Evidence it would help.**
- INDEPENDENT: the controlled thinning comparison above (0.857 vs 0.776), plus its mechanism —
  *"half of [corpus-median scaling's] top 128 tokens were supported by a single UMI, compared with
  less than 1% under plain count ranks"*. That mechanism is a *tokenizer promoting noise* story, and
  it is a direct warning about corpus-median normalization in a sparse count matrix.
- INDEPENDENT, and it cuts against relying on rank: the third-party evaluation reports *"On a
  counterfactual rank × baseline grid, rank takes 85–91% of the variance and the cell 1%"*, and
  *"Moving a gene from the top of the emitted list to the bottom changes the delta 17–23× more than
  moving its baseline from the 10th to the 90th percentile."* Read from that repo's README today.
- AUTHOR (must be stated): the rank-design rationale is the report's own invariances claim (quoted
  above); no value-encoding ablation exists in §A.3.2.
- INDEPENDENT, cross-domain and against *removing* quantization: Sundial pretrains on 1T time points
  with a flow-matching loss *"without discrete tokenization"*, and Moirai 2.0 replaced
  mixture-distribution outputs with quantile loss. So the control arm (continuous patch/embedding
  head) is a live competitor, not a strawman.

**Cheapest falsifying test (no training, CPU-only).** Replicate the source paper's protocol on
CellGemma's own prompt shape rather than Geneformer's: take 2,638 public PBMCs (or the released
100-K562/Tahoe control set), restrict to the 19,881-symbol vocabulary, thin to 75/50/25/10/5% of
UMIs, and fit matched linear probes on (a) corpus-median rank and (b) per-cell-normalized value
bins. **Falsifier: value bins do not beat rank, or the gap closes to noise, under CellGemma's own
preprocessing.** The protocol is public, cheap, and pre-registerable (30 paired realizations, 5
folds, bootstrap CI, Holm).
Second, a *stronger* falsifier needs a training arm: the same CPT/SFT path with the value token
added, one dataset, matched FLOPs.

**Cost.** Probe: CPU-only, minutes to hours, no GPU. Real test: a retraining arm (the added
vocabulary rows are new embeddings, so this is a vocabulary-extension job of the size TEMPO ran —
train only new embeddings + adapters, per 2511.11622's transfer finding).

**What "better" would have to mean.** Metric: **Normalized Recovery (and Benchmark Score) on the
same 32 held-out settings, same harness** — not a linear-probe macro-F1. Win = bin arm > rank arm
by more than seed std across 5 seeds *and* > the current 100% model's NR 0.489 at matched FLOPs.
Falsified = rank ≥ bins. Also: a "win" here is **not** a win over the mean-shift baseline; it is a
win over CellGemma. If the binned arm only matches the rank arm, the honest report is that the
encoding was not the weakness.

---

## 5. Batch effect — brief item 8 (rank 5)

**What CellGemma does today.** It does **not address batch as a model-level quantity**. The word
*"batch"* appears 10 times in the whole report text; none of them is batch correction as a training
or evaluation axis. The two that come closest are both about **pairing**, not modelling:
- *"Tahoe-100M … Profiles are paired with plate-matched vehicle controls to account for technical
  batch effects and carrier solvent variation."* (§M.2.2, dataset description)
- *"profiles are paired with batch-matched non-targeting sgRNA controls"* (genetic screens, §M.2.2)
What it *does* have, and it is worth naming honestly as the closest device: a **per-dataset (and
per-cell-line, inside Nadig/Replogle) Stage-2 decoder** — 13 decoder directories shipped in the
repo (`dong, emeraldbay, hepg2, jurkat, k562, l1000, norman, parse, rpe1, sciplex, tahoe, tisch,
vcc`) — and an in-prompt **empirical mean-shift baseline** (`Mean Perturbation prediction:` = Δ̄).
Both are *dataset-conditioned* remedies: a shared batch shift inside one dataset gets absorbed by
that dataset's own decoder and that dataset's own Δ̄. A batch shift **across** datasets is not
modelled at all.

**Proposed change.** (a) Measure it first: are batch signals present in CellGemma's own released
representation (hidden state, or the reconstructed delta)? (b) If yes, an explicit batch block in
the prompt (assay / dataset / donor / plate) and a batch-invariance objective (or post-hoc
centering), evaluated as a *cost* in accuracy as well as a gain in alignment.

**Evidence it would help.** INDEPENDENT: *"Batch Effects Remain a Fundamental Barrier to Universal
Embeddings in Single-Cell Foundation Models"* (Wang, Zhang & Zhang; bioRxiv, posted 2025-12-22, DOI
`10.64898/2025.12.19.695371`) — abstract, fetched this session: *"Our systematic evaluation across
diverse batch scenarios reveals that current scFMs fail to effectively remove batch effects, with
batch signals persisting in pretrained embeddings. Post-hoc batch-centering partially improves
alignment, highlighting the need for future scFMs to integrate explicit batch-effect correction
mechanisms."* And SCMBench (Nat Comms 2026) reports FMs *fall short of domain-specific methods* on
multi-omics integration.
Also INDEPENDENT and directly on this model: the third-party evaluation reports the 13 decoders do
not resemble each other (median ρ = +0.013 over 91 pairs; the brain one correlates with none,
max +0.032) and that two halves of the *same* perturbation reproduce ρ = +0.949 — i.e. the
dataset-specific decoder is real and dataset-specific, which is the batch-conditioning baked in as a
architecture-side fact rather than a measured one.

**Cheapest falsifying test.** Inference-only on the released weights: pick two datasets with a
shared cell line (K562 and Tahoe-100M both have K562 cells), encode 1,000 control cells of each
with the Stage-1 backbone, and measure batch separability (kBET / silhouette by dataset / a
nearest-neighbour batch-mixing score) on the hidden state at the same layer. **Falsifier: batch
separability is at the label-permutation null** — if it is, there is nothing to correct and this
rank drops out of the list. Repeat over hidden layers: the honest report is *which layer* the batch
signal sits in.

**Cost.** Inference only, no training. Requires the 8B checkpoint (15.4 GB BF16, 7,730,531,370
params); expect an Intel Arc 140V 16 GB box to be at or over the memory limit — the baseline is
CPU; a rented single GPU is the practical path if the box fails. **UNVERIFIED:** whether the
Gemma-4 XPU path runs at all on this box. (The precedent from this project is that the settling
check is one forward pass before any budget is committed.)

**What "better" would have to mean.** Two numbers, and the second is what counts: (i) batch
separability falls below the permutation null, **and** (ii) Normalized Recovery on the same 32
settings does not fall. A fix that improves alignment and loses accuracy is a reportable trade-off,
not a win.

---

## 6. Tokenizer alignment — brief item 3 (rank 6)

**What CellGemma does today.** One dedicated token per gene symbol for **19,881 canonical
protein-coding genes**, extended from a 262,144 base vocabulary (§M.1.1). Explicitly: *"Standard
language model tokenizers rely on Byte-Pair Encoding or SentencePiece … that fragment canonical gene
symbols into arbitrary sub-words (e.g., the standard Gemma 4 tokenizer decomposes CD274 into tokens
CD, 2, 7, 4), disrupting whole gene identities and inflating sequence length"*, and *"New learnable
gene tokens are initialized randomly following the same normalization strategy as original Gemma 4
tokens."* Model card preprocessing: *"Use uppercase HGNC gene symbols. Genes outside the extended
vocabulary are tokenized using the base Gemma 4 tokenizer."* (§M.2.2: Ensembl identifiers and alias
symbols are mapped to uppercase HGNC symbols.)

**Proposed change — what "better alignment" looks like for gene tokens specifically.** Four
concrete axes, each independent of the others:
1. **Alias and isoform alignment as an explicit tokenizer decision, not a preprocessing decision.**
   Today an alias is mapped to one canonical symbol *before* tokenization, so two studies talking
   about the same gene can produce different sequences if the alias resolution differs. The
   alignment fix is a **shared symbol-evidence key** (Ensembl stable ID) with a deterministic
   precedence table, plus an unknown-symbol token instead of a BPE fall-back. The current fall-back
   is the exact failure the report itself describes as bad.
2. **An explicit OOV probe.** Report what share of *held-out* gene symbols fragment into ≥ 2
   tokens. The claim "one token per canonical gene" is a claim about 19,881 symbols; the empirical
   size of the gap is unknown from the report.
3. **The 160 pre-existing single-token symbols (rank 1)** are the alignment hazard inside the
   vocabulary: they were trained on English text, not on genes; the fix is to re-initialise or
   fine-tune except a defined list.
4. **Do not grow the vocabulary with a fixed-tokenizer, frozen codebook** (TEMPO's recipe, 625 FSQ
   codes over 4-step patches; *"A frozen tokenizer maps four-step patches to a 625-code
   vocabulary"*, adapters only). 2511.11622's finding is the argument for *this* direction and
   against a bigger vocabulary: *"pretrained models consistently leverage well-designed tokenizers
   more effectively, particularly at smaller vocabulary sizes"*.

**Evidence it would help.** INDEPENDENT (from the CellGemma authors' standpoint): arXiv 2511.11622,
*Small Vocabularies, Big Gains: Pretraining and Tokenization in Time Series Models* (abs fetched
this session). The two quotes: *"tokenizer configuration primarily governs the representational
capacity and stability of the model, while transfer learning influences optimization efficiency and
alignment"*, and *"Conversely, misaligned tokenization can diminish or even invert the benefits of
pretraining."* **Caveat that must be stated**: that is a **time-series** paper, not single-cell, and
its "tokenization" axis is scaling + quantization of a continuous signal, which is the *rank 4*
question, not the gene-symbol-vs-subword question. The direct gene-token evidence is the report's
own CD274 example, which is an existence proof rather than a measurement.

**Cheapest falsifying test.** Tokenize the held-out perturbation targets (the 32 settings' actual
+gene / -gene strings, all 19,881 symbol vocabulary) and count tokens per symbol; then tokenize
HGNC symbols **outside** the vocabulary that appear in any of the 32 held-out settings. Report the
fragmentation rate. **Falsifier: fragmentation rate ≈ 0%** — which would mean alignment is already
complete and this item drops out. Cost: minutes, CPU, one `tokenizer.json` (already in hand).

**Cost.** Measurement: minutes. Fix (realignment of the 160, OOV token, precedence table): one
vocabulary re-extension and a light adaptation run — the same shape as TEMPO's adapter-only
adaptation, not a "win the whole tokenizer" project.

**What "better" would have to mean.** Not a benchmark score alone: (i) tokenizer-level — the share
of held-out gene symbols that encode as exactly one token goes to 100% for the defined symbol set;
(ii) downstream — NR on the 32 held-out settings improves at matched FLOPs, and the *tokens-per-gene*
figure improves. Quantified as sequence length: the report claims *"up to fivefold sequence
compression"*; the win is a measured, reproducible compression ratio.

---

## 7. Objective — brief item 5 (rank 7)

**What CellGemma does today.** Autoregressive next-token cross-entropy: *"auto-regressive next-token
prediction over conversational sequences (x_prompt, y_target), minimizing the negative
log-likelihood loss over target tokens while masking input tokens"* (§M.1.2, stage 2). All backbone
parameters and the expanded vocabulary receive full gradient updates jointly, *"without any parameter
freezing"*. A separate **Stochastic Metadata Dropout** protocol masks prompt metadata fields at p = 0.5
(§M.1.1). The continuous magnitude target is **already** handled by a separate MLP under an
**asymmetric MSE** with α = 50 (§M.1.2 eq. M.10) — so *"a magnitude-regression head"* is not an
alternative to the objective, it is part of the current pipeline.

**Proposed change.** Three alternatives, and it matters that only two of them are actually new:
1. **Masked-gene prediction** — the Geneformer / scGPT / UCE family's objective (masked-value
   prediction; UCE: *"trained using masked binary prediction, where the model distinguishes between
   genes that were truly expressed in the cell versus those that had expression equal to 0"*).
   The change: train on masked-gene reconstruction instead of next-token NLL.
2. **Contrastive** — CellLM (arXiv 2306.04371) uses a divide-and-conquer contrastive objective
   instead of masked LM, motivated by anisotropic embedding spaces.
3. **An explicit magnitude-regression head / continuous objective** — already present (stage 2,
   asymmetric MSE). A *changed* version would be to move magnitude prediction into the LM directly
   (a Σ logit head or value tokens), which is the same work as rank 4.

**Evidence, for and against.**
- **Against (1) masked-gene.** INDEPENDENT: within a species, masked-pretrained scFM embeddings
  annotate cells **as accurately as principal components** (fmaudit, bioRxiv
  10.64898/2026.11.03.763968); simple, interpretable linear pipelines match or beat the same family,
  *"including outperforming foundation models on out-of-distribution tasks"* (Souza & Mehta, arXiv
  2602.16696); the 2026-08 zero-shot benchmark of four FMs found baselines strongest on cell-type
  annotation and scVI strongest on integration. And cross-domain: Moirai 2.0 *replaced* masked-encoder
  training with decoder-only + quantile loss and was 2× faster / 30× smaller while performing better
  — the ablation attributes most of the gain to the decoder-only backbone.
- **Against (2) contrastive.** No independent evaluation of a contrastive cell-LM objective was found
  this session. **UNVERIFIED** — what would verify it: a benchmark that compares a contrastive
  objective against a next-token objective on the same corpus, or the original paper's own eval
  re-run by another group.
- **Against the status quo too (the independent one):** the third-party evaluation reports that the
  emitted **sign** is right 86.4% of the time against real K562, while the decoder's own
  `mean_delta_global` file *"with nothing switched on, is right 88.0%"*, and where the two differ
  it is 31 against 22 (p = 0.27). Read from that repo's README today. Read plainly: **the objective's
  output does not beat a per-gene average file on direction**.
- **No positive evidence found.** Nothing in this session's sources shows a different *training
  objective* buying accuracy on the perturbation-response task.

**Cheapest falsifying test.** This one cannot be answered by inference or a probe: it needs a
**training arm**. Cheapest version is a within-LM swap on one dataset: mask a fraction of gene tokens
and predict them (the masked-gene alternative) at matched FLOPs against the same data under
next-token NLL. **Falsifier: masked-gene arm ≥ next-token arm on NR on the same 32 held-out
settings, same data, matched compute.** Cheaper precursor, with zero training: state the comparison
against the `mean_delta_global` prior *before* running it (rank 4's `prior_vs_real` comparison
exists in the alex00010 repo), because if the prior wins there is no objective to fix.

**Cost.** A training run over the 118M-profile SFT stage (or a single-dataset arm). Not the 500B CPT
budget. One alternative (masked-gene) has evidence against it and the other (contrastive) has no
independent evidence at all, hence rank 7.

**What "better" would have to mean.** Metric: Normalized Recovery on the same 32 held-out settings,
same splits, matched FLOPs, 5 seeds. Win = the new objective beats next-token by more than seed std,
**and** beats the `mean_delta_global` prior. Falsified = within noise of the prior. If the prior
wins, the honest finding is that the objective is not the bottleneck.

---

## 8. Scale — brief item 9 (rank 8)

**What CellGemma does today.** *"more than 564 million single-cell profiles represented as 500
billion tokens"* (bioRxiv abstract); the report gives 445.7M raw cells → 245.1M emitted CPT
examples and 119.4M raw cells → 10.7M emitted SFT examples (Figure A.1).

**What the evidence says about that spend — both sources agree.**
- **AUTHOR: CellGemma's own depth-scaling ablation (Figure 4, §2.3) already answers this.** At
  matched hyperparameters and matched compute (6.9×10^19 FLOPs at 5% → 1.3×10^21 at 100%, 700 /
  1,300 / 3,300 / 13,000 steps), **5% of the training mixture reached NR 0.453 (Benchmark Score
  0.395)** and **100% reached NR 0.489 (Benchmark Score 0.426)** — *"A 20-fold increase in data then
  raised Normalized Recovery by only 0.036"*, and *"In the chemical modality the curve was flat:
  0.477 at 5% against 0.474 at 100%."* The authors label it *"Depth saturates early."*
- **AUTHOR: breadth does not saturate.** Removing whole perturbations was *worse than removing the
  same amount of data at random* (perturbation subsample 0.416 at 5% vs random 0.453; it *"fell
  below Rhaister (Normalized Recovery 0.429)"*; at 5% the genetic perturbation subsample, 0.441,
  *"fell below even the mean-shift reference (0.457)"*). Cell-line subsample 0.448 at 5% vs random
  0.453; clinical TISCH gap *"even widened with data, from 0.027 at 5% to 0.045 at 25%"*.
- **INDEPENDENT: Nature Methods 2026-05-06 (s41592-026-03120-y), abstract fetched this session.**
  Title: *Evaluating the role of pretraining dataset size and diversity on single-cell foundation
  model performance*. *"Using a large corpus of 22.2 million cells, we pretrain a total of 400
  models, which we evaluate by conducting 6,400 experiments. … current methods tend to plateau in
  performance with pretraining datasets that are only a fraction of the size of current training
  corpora. Unlike large language models, single-cell foundation models show no clear data scaling
  laws."* (Body paywalled; abstract + figure captions read.)

**What this implies for the 500B-token spend.** Four things, and the last is the one that should
change how every other item here is judged:
1. **More tokens is not the lever** — the authors' own 20× axis buys +0.036 NR, and an independent
   400-model study reports no scaling law. Spending 20× again should not be expected to buy 20×.
2. **Breadth, i.e. perturbation and context diversity, is the lever** — removing 5% of perturbations
   cost more than removing 95% of the data at random.
3. **The 5% arm is the correct comparator for any "fix" here** — any candidate that cannot beat a
   model trained on 5% of the data at 1/20 the FLOPs is not a fix. Every bisection (ranks 2, 4, 7)
   should include this arm.
4. **There is no "scale fix" to propose.** This is a *finding*, not a candidate change: the only
   defensible change is to report the FLOPs-to-NR curve instead of the token count. A paper that
   leads with 500B tokens is describing the thing its own ablation says is saturated.

**Cheapest falsifying test.** Already run — the authors' own Figure 4 is the test, and it says yes.
The falsifier for the *conclusion* would be: a 100% model whose NR exceeds the 5% arm by ≥ 2× the
observed 0.036 (i.e. ≥ 0.072 NR) on the same 32 settings. What would make scale a lever again: a
new modality or a new task with no shared substrates — the ablation here is within-corpus, so it
does not say a *new* corpus wouldn't help.

**Cost.** The cost *is* the item: 500B tokens. It is ranked 8 because there is nothing cheap to test
that hasn't been tested, and its evidence says the answer is already framed in CellGemma's own
report. Everything else in this list is cheaper than the next scaling run.

**What "better" would have to mean.** Not a higher NR from more tokens. A defensible win is **NR at
matched FLOPs** — i.e. a cheaper path to the 100% model's 0.489. Spent-tokens per NR point is the
metric; the 500B headline becomes a liability with no measurement behind it.

---

## 9. Base checkpoint — brief item 1 (rank 9)

**What CellGemma does today.** §M.1.2, Training Setup: *"CellGemma is fine-tuned from a Gemma 4
instruction-tuned checkpoint."* HF metadata confirms the specific object: `base_model:
finetune:google/gemma-4-E4B-it`. The report body is ambiguous elsewhere — §M.1.2 architecture says
*"built on Gemma 4 E4B"*, Figure M.1 says *"Gemma 4 E4B Backbone"*, and the ablation cost table
says *"Gemma 4, 4B"* — the `-it` suffix appears only in the training-setup sentence and the HF card.

**The alternative exists and is live** (HF API, fetched this session):

| repo | `createdAt` | downloads | likes | base_model |
|---|---|---|---|---|
| `google/gemma-4-E4B` | 2026-03-02 | **367,201** | 570 | — (generic) |
| `google/gemma-4-E4B-it` | 2026-03-02 | 3,247,217 | 2,139 | `google/gemma-4-E4B` |
| `google/cellgemma-e4b` | 2026-09-27 | 32,612 | 975 | `google/gemma-4-E4B-it` |

The `-it` checkpoint is itself a finetune of the base — so the two are one lineage, not two lineages.

**Proposed change.** Swap the CPT starting point to `google/gemma-4-E4B` (non-IT) at matched budget
and hyperparameters, keeping the vocabulary extension and everything else identical.

**Evidence — this is a three-way, not a settled fact.**
- **FOR: CPT from an IT checkpoint costs instruction-following.** arXiv 2410.10739 (Jindal, Vinay,
  Sharma, Badrinath, Bharti — Samsung Research; submitted 14 Oct 2024; CC BY 4.0), abs + html fetched
  this session: *"The question arises as to which model should undergo continuous pre-training …"*
  (base vs instruction-tuned, LLaMA 3/3.1 and Qwen 2/2.5 families), conclusion: *"while continuous
  pre-training of instruction models may lead to catastrophic forgetting of instruction
  capabilities, a more efficient approach is to continuously pre-train the base model with new
  data, followed by instruction tuning."* **Read the mechanism carefully:** the failure it names is
  *instruction capability*, and CellGemma's README states it is *"strictly non-conversational"* —
  so this mechanism does not apply to a model that does not need to follow instructions. What
  remains of the claim is a prior-mismatch argument nobody has measured.
- **FOR, a different axis:** arXiv 2601.13244 (Munjal, Christophe, Rajan, Kanithi; submitted 19 Jan
  2026): on the domain-shifted MedCalc benchmark *"base models surpass instruction-tuned variants"*,
  and on zero-shot CoT GSM8K the IT model drops *"as high as 32.67% (Llama3-70B)"*. That is
  *evaluation-side* brittleness of IT models, not a CPT comparison — evidence for the same direction,
  not the same claim.
- **AGAINST: the directly-relevant result is in the Gemma-4 family and says the opposite.** bioRxiv
  10.64898/2026.07.06.736700 (posted 2026-07-16; API abstract read this session): a 26B Gemma-4 MoE
  lineage, CPT **from the instruction-tuned checkpoint** on 8.7B tokens of biological sequence. *"We
  find that biological CPT does not degrade the model; it lifts it: MMLU +13 points, MBPP pass@1
  nearly doubles (0.33 → 0.63), and BixBench discrimination rises sharply (MCC 0.23 → 0.92)"*; the one
  regression is TruthfulQA (−8.8); *"A clean vocabulary-expansion ablation ( < 0.4 pt on every
  general metric) confirms the gains are attributable to CPT, not tokenizer changes."* Caveats: one
  model, one corpus, capability benchmarks not a domain task, preprint on bioRxiv, authors not the
  CellGemma team.

**Cheapest falsifying test.** Not cheap, but not the full CPT either: the cheap shape is an
**SFT-only** comparison from the two checkpoints on one dataset at matched compute (the report's SFT
stage is 13,000 steps); the full test is a re-run of CPT from base. **Falsifier: base-started ≥
IT-started on NR, same 32 settings, matched budget** (which would justify the swap). Falsified in the
other direction if IT-started wins — and note the report already ran IT-started.

**Cost.** The most expensive item in this list: one CPT budget (the 500B-token scale, or a scaled-down
proxy). Nothing here is inference-only.

**What "better" would have to mean.** NR on the same 32 settings, same splits, matched FLOPs and
matched seeds — and it must beat both the current IT-started model and the 5% arm. A win that is
within the observed +0.036 NR band (rank 8) is not a win, it is noise. Falsified if base-started is
within noise, which would also say the *pedigree of the base checkpoint* was never one of the
design's weaknesses.

---

## 10. What would falsify this list as a whole

- A matched-FLOPs benchmark in which the fixed model beats **a tuned gradient-boosted or linear
  baseline on the raw sparse vector** on held-out **groups** — that is the baseline this list's
  own PREREG names as arm 2 and 3, and no item here can be credited until that comparison exists.
- A clean, contamination-audited re-run on post-cutoff data (AIDA v2 / Tahoe-100M, the scContam
  template) in which the 48.9% → 32.7% gap survives. The independent third-party evaluation disputes
  the framing of that gap (it reports the 20-pair gold standard cannot separate the model from
  always-up: 13/20 vs 11/20, McNemar bound p = 0.50).
- A scaling curve with 100% NR ≥ 5% NR + 0.072 on the same 32 settings (which would make rank 8
  wrong and return scale to the list).
- A shuffled-order arm that matches the ordered arm (which would void every sequencing claim,
  including ranks 4 and 6).

## 11. UNVERIFIED, and what would verify it

| Item | Why it is unverified | What would verify it |
|---|---|---|
| The 160 pre-existing single-token symbols are all canonical HGNC symbols | my filter was a regex on uppercase strings, not a diff against the HGNC list | diff the report's 19,881 list against the 19,721 shipped strings + the 160 ids below 262,144 |
| Whether the 564M-cell corpus is deduplicated | no count or method in the report or model card; only "deduplicated" once, about perturbations | run the fingerprint audit in rank 3 |
| Whether Gemma-4 `Gemma4ForCausalLM` runs on an Intel Arc 140V (16 GB, no CUDA) | not tested this session; 15.4 GB weights is at the memory limit | one forward pass on `torch.device("xpu")` before any budget |
| Whether contrastive (CellLM-style) or masked-gene objectives have any independent support in this family | no independent evaluation found; searches were title/abstract-level | a benchmark comparing objectives on the same corpus, run by a non-author |
| The alex00010 claims in rank 4/5/7 (85–91% rank variance, 86.4% vs 88.0% sign, 13/20) | read from that repo's README directly this session, but its own artefacts/scripts were not re-run; the repo itself records 17 "retractions" of its own earlier claims | re-run its `scripts/` on the stored runs |
| The AuditCell (ChemRxiv) "Stage 2 Sign Inversion" finding | **existence only** — search hit on chemrxiv.org; Crossref returned 404 for the DOI; body not read | the ChemRxiv page or the preprint PDF |
| Time-series-to-cell transfer of 2511.11622 and 10.64898/2026.07.06.736700 | both are different domains/species of artefact from a held-out perturbation NR | neither paper tests a gene-symbol vocabulary; a single-cell ablation would |

## 12. Walls encountered this session (reported as walls, not as absence)

| Route | What happened | What I used instead |
|---|---|---|
| HF `/raw/main/tokenizer.json` | returned a **133-byte git-LFS pointer**, not the file | `https://huggingface.co/…/resolve/main/tokenizer.json` (40,629,537 bytes, HTTP 200) |
| `api.biorxiv.org/details/biorxiv/10.1101/2025.12.19.695371` | `{"messages":[{"status":"no posts found"}],"collection":[]}` — DOI is a **prefix artifact**, not absence of the paper | the real DOI is `10.64898/2025.12.19.695371`; fetched `.full.pdf`, 1,849,060 bytes, 20 pages, extracted on host |
| `api.crossref.org/works/10.26434/chemrxiv.15013466` | **HTTP 404** → not on ChemRxiv's Crossref route | existence confirmed only via search hits on chemrxiv.org / oadoi.org |
| Nature Methods `s41592-026-03120-y` body | paywalled; abstract + figure captions only | abstract was sufficient for the claim used |
| Research Square `rs-10461235/v1` | abstract page only; full text behind the link | abstract contains the numbers used |
| Chronos 4096 bins | **not in the abstract** (abstract says only "scaling and quantization into a fixed vocabulary") | `arxiv.org/html/2403.07815v3`, 952,782 bytes, read: *"We set the vocabulary size, V_ts, to 4096, including the special tokens (PAD and EOS)"* |
| The CellGemma report PDF | not re-downloaded this session | the cached extracted text at `/tmp/cellgemma-report.txt` (717,155 bytes); all §-level quotes verified against it |

All web-search runs returned `VERDICT: ok`; none was reported as "no data found". The only queries that
returned material the claim could not use were the two generic CPT-from-instruct searches, whose top
hits were vendor blog posts — reported as such, not as absence.

