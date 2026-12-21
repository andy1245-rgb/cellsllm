# Ordering control — pre-registered permutation probe (spec v1)

**Status: SPECIFIED, NOT RUN.** Nothing in this document has been executed against the weights.
It is the runnable form of **rank 2** of `docs/fix-candidates.md` ("ordering — brief item 6").

**Compiled** 2026-12-21 (America/Toronto), direct tools only, no subagent dispatch.
Every number carries a source URL and an access date in `PROVENANCE-ordering-control.md`.
Anything I could not check this session is marked **UNVERIFIED** with the check that settles it.

**The question, one sentence.** If the 1,000 `Source:` gene tokens are permuted — same multiset,
same count, same token length — how far does the emitted residual gene list move?

**Why it is worth running.** Rank order *is* CellGemma's encoding on both sides of the model, and
`§A.3.2` of the technical report ablates only residual conditioning, STRING conditioning and the
asymmetric decoder loss — there is no order-permuted arm anywhere (quoted in `docs/fix-candidates.md`
§2). This probe makes no claim about usefulness; it settles one thing only: whether the sequencing
half of the design is doing any work at inference time.

**What is pre-registered here** (frozen before results exist): the prompt, the permutation grid,
the metric, the decision bands, the positive control that voids the run, the run configuration.

---

## 0. Entry conditions

- Target artefact: `google/cellgemma-e4b`, released 2026-12-01, Apache-2.0, **not gated**
  (`gated: false` on the HF API, read this session).
- `torch` on the dev box here is CPU-only, 2.14.1+cpu, and there is **9.3 GB free** on `/home`
  (measured, `df -h`). The weights are **15.4 GB** — measured from the HF API as
  `totalFileSize = 15,461,196,006` bytes for **7,730,531,370 BF16** parameters. They do not fit
  locally. Target tier: **Kaggle, `NvidiaTeslaT4` (T4 x2)** — see §5.
- Entry to the run: **no training**, inference only. One 8B-class model, a few thousand short
  generations.

---

## 1. THE PROMPT (verbatim from the model card)

Source: `https://huggingface.co/google/cellgemma-e4b` (README, accessed 2026-12-21). The tokenizer
and config numbers below are measured this session against the released artefacts, not read off a
description of them.

### 1.1 The turn wrapper (verbatim)

The card's `generate()` wraps the prompt and tokenizes with `add_special_tokens=False`:

```python
inputs = tokenizer(
    f"<bos><|turn>user\n{prompt}<turn|>\n<|turn>model\n",
    return_tensors="pt",
    add_special_tokens=False,
).to(model.device)
```

Section order is fixed and labelled: *"Keep the sections in this order, with the exact labels:
preamble → perturbation description → `Source:` → `Mean Global prediction:` → `Target:`"*, and
*"Don't add a system prompt, a `<|think|>` token, or free-form questions."*

### 1.2 The preamble (verbatim, word for word)

> Examine how the single-cell sample, captured in 'Source:', responds transcriptionally to the
> perturbation under the stated experimental conditions. You are given the dataset-wide average
> prediction in 'Mean Global prediction:' and you need to predict the residual from that mean to
> the true final expression.

### 1.3 `build_prompt` (verbatim)

```python
def top_genes(v: np.ndarray, genes: list[str], k: int = 1000) -> str:
    """Formats the top-k expressed genes, highest first, as a sentence."""
    ranked = [genes[i] for i in np.argsort(v)[::-1] if v[i] > 0]
    return " ".join(ranked[:k])

def build_prompt(perturbation_text, genes, ctrl_expr, baseline) -> str:
    return (
        f"{PREAMBLE}\n\n{perturbation_text}\n\n"
        f"Source: {top_genes(ctrl_expr, genes)}\n\n"
        f"Mean Global prediction: {top_genes(baseline, genes)}\n"
        "Target: "
    )
```

Note the whitespace, because it is part of the template: preamble `\n\n` perturbation `\n\n`
`Source: ` … `\n\n` `Mean Global prediction: ` … `\n` `Target: ` (single trailing space, no newline).

### 1.4 The perturbation description — two worked examples (verbatim from the card)

- **Small molecule (Tahoe):**

  ```
  Drug name: Panobinostat
  Drug SMILES: Cc1[nH]c2ccccc2c1CCNCc1ccc(/C=C/C(=O)NO)cc1
  Concentration: 0.5 uM
  ```
  (49 tokens measured.)

- **Genetic perturbation (K562):** the card's example is `f"Gene knockdown: {myc_kg}"` where
  `myc_kg = kg_sentences.json["MYC"].strip()`. That string is 1,781 characters / **405 tokens**
  (measured this session); `kg_sentences.json` holds 19,881 entries, 30,786,275 bytes.

  `kg_sentences.json` is 30.8 MB and its `MYC` value is an 81-line block of
  `A functional B` triples beginning `MYC\nMYC functional EP300\n…`. It is fetched in full rather
  than pasted, so the implementer reproduces the field exactly.

### 1.5 How many gene tokens land in a `Source:` field, and in what order

**Count — 1,000 genes, and 1,999 tokens.** Measured on all 200 released control cells:

| quantity | value | how |
|---|---|---|
| gene symbols in `Source:` | **1,000** | `len(prompt_sentence.split())` == 1000 for all 200 cells |
| token cost of the `Source:` field | **1,999** | `len(tokenizer(prompt_sentence).input_ids)` == 1999 for all 200 cells |
| multi-token gene symbols | **0 of 200,000** | every symbol tokenizes to exactly one token on its own |

The 1,999 is 1,000 gene tokens plus 999 `▁` space tokens between them: the gene tokens carry no
leading space, so `" SERPINE1 FNDC3B"` tokenizes as `['SERPINE1', '▁', 'FNDC3B', '▁', …]`
(measured). **This is the property that makes the probe clean: a permutation moves tokens between
positions and changes nothing else — the field is 1,999 tokens before and after, and the whole
prompt is the same length.** Measured on cell 0 of `tahoe` under uniform shuffle (seeds 0–2),
reversal, alphabetical and block-64 shuffle: 1,999 tokens in every case, identical to the ordered
field.

**Order in `Source:` — strictly descending expression.** `top_genes()` is `np.argsort(v)[::-1]`
filtered to `v > 0`, top 1,000. Checked against the released `controls_sample.json` strings: all
200 `prompt_sentence` fields are non-increasing in expression across their 1,000 symbols (0
exceptions).

**Order out of the model — signed, high-magnitude-first.** The card: *"A ranked list of residual
differentially expressed genes relative to the mean-shift prediction (`+GENE` for upregulated,
`-GENE` for downregulated)"*, and *"Ranks carry meaning: genes listed earlier are predicted to have
larger residual changes. Keep the order when passing outputs to the decoder."*

- **Not** "all upregulated first". The card's `parse_genes()` splits the emitted string into an
  `up` list and a `down` list, and the decoder consumes a **within-sign** rank:
  `for rank, g in enumerate(g_list)` separately for each of the two sign groups, `float(rank)` being
  one of the decoder's input features. So position *within a sign group* is the operative rank.
- The claim that emitted genes are ranked by **|residual|** and interleaved up/down
  (`+CD274 -MYC …`) is from the **technical report §M.1.1 as quoted in `docs/fix-candidates.md`**,
  not from the model card; the card does not state interleaving. **UNVERIFIED in the card.** Check:
  emit one long list and test whether the parsed `up`/`down` positions are a single descending
  |residual| order (needs the decoder; cheap).

For the metric I therefore record **two** ranks per emitted gene and use both: `pos` = index in the
emitted token sequence, and `rank` = the card's within-sign index (§3).

### 1.6 The cell data — what is released, and one thing that is not

`controls_sample.json`, 65,185,883 bytes (LFS), 2 datasets × 100 cells = **200 cells**:

| dataset | gene universe | cells | genes > 0 in cell 0 |
|---|---|---|---|
| `tahoe` | 19,720 | 100 | 7,723 |
| `k562` | 18,238 | 100 | 6,219 |

Each cell carries exactly `{cell_id, prompt_sentence, expression}` (read this session).

- `prompt_sentence` **is** the `Source:` field content: 1,000 gene symbols, descending. Use it
  **verbatim**, do not regenerate it. Recomputing the Source from `expression` with the card's
  `top_genes()` does **not** reproduce it — the two lists differ in 1–84 symbols per tahoe cell
  (median 31) and 0–187 per k562 cell (median 35), exact match on 0/100 and 1/100 cells. Cause not
  investigated. Since the control holds the field fixed across arms, this does not affect the
  verdict — but regenerating it would silently change the prompt from the one the authors used.
- **No perturbation text is in the release.** So the perturbation is one fixed string per dataset,
  taken verbatim from the card (§1.4): Panobinostat for tahoe, MYC knowledge-graph sentence for
  k562. **UNVERIFIED** whether the authors' evaluation used a different perturbation per cell;
  the check is the eval manifest, which `PREREG.md` (Addendum 1, quoting `docs/eval-audit.md`)
  records as not released.
- The `Mean Global prediction:` field is **not** in the release either; it must be built as the
  card specifies — `max(0, control + mean_delta_global)` using that dataset's
  `mean_delta_global.json`, then ranked top-1,000 by the same `top_genes()`. Both files cover their
  own gene universe completely (0 of 19,720 and 0 of 18,238 genes missing, measured). **This field
  is held fixed across every arm — only `Source:` is permuted — so any divergence from the authors'
  version of it is held constant and cannot create the effect being measured.**

### 1.7 Measured prompt lengths

| dataset | perturbation | prompt tokens (incl. turn wrapper) |
|---|---|---|
| `tahoe` | Panobinostat (card example) | **4,128** — identical for all 100 cells |
| `k562` | `Gene knockdown: <MYC kg sentence>` | **4,484** — identical for all 100 cells |

Both fields tokenize to 1,999; the remainder is preamble (57 tokens), perturbation (49 / 405),
labels and the turn wrapper.

**Budget check:** 4,484 + `max_new_tokens` 8,192 = **12,676 ≤ 16,384** (the card's stated 16K
context). The config declares `max_position_embeddings = 131,072`, which disagrees with the card's
16K; I take the card's 16K as the operative limit because it is the smaller of the two.

---

## 2. THE CONTROL — the permutation, defined exactly

**Invariant of every arm below:** the `Source:` field holds the **same 1,000-symbol multiset**, the
same 1,000 gene tokens, the same 999 separator tokens, and therefore the **same 1,999 tokens**
before and after. Verified on cell 0 of `tahoe` for U (seeds 0–2), B, R and A (§1.5). Everything
else in the prompt is byte-identical: same preamble, same perturbation, same
`Mean Global prediction:`, same `Target: `. So any difference in the output is attributable to
position alone.

**The base list** is `prompt_sentence.split()` for the cell — the released string, not a
recomputation (§1.6). Every scheme permutes *that* list.

### 2.1 Schemes

| id | scheme | how, exactly | why this scheme |
|---|---|---|---|
| **U** | uniform shuffle | `perm = np.random.default_rng(seed).permutation(1000)`; field = `[x[i] for i in perm]` | the canonical bag-of-genes control: *nothing* of the original order survives, no positional structure at all |
| **B** | block-64 shuffle | split into blocks of 64 → 15 full blocks + a 40-symbol tail (16 blocks, measured sizes {64, 40}); keep symbols **within** each block in original order; `blockorder = np.random.default_rng(seed).permutation(16)` | separates **global** order from **local** order. 64 is 1/8 of the config's `sliding_window` of 512, and a block is wide enough to hold the first 64 ranks — well past the rank-25 depth at which the third-party eval reports the prompt genes are still covered — so if the model reads only locally, B moves the output far less than U |
| **R** | reversal | `list(reversed(base))` | the deterministic extreme: descending becomes ascending. No RNG, no seed. It is the one arm where "the model reads rank" has a maximally violated input, and it is the cheapest possible check |
| **A** | alphabetical | `sorted(base)` (same multiset; a fixed permutation independent of the seed) | an order that is *not* expression-derived and *not* random — the cheap deterministic stand-in for the non-order alternative (genomic-coordinate order, `docs/fix-candidates.md` §2c) |
| **T25** | top-25 shuffle only | permute indices `[0:25]`, leave `[25:1000]` in place | diagnostic: is the movement caused by which genes sit in the first 25 ranks? |
| **T26** | tail shuffle only | leave `[0:25]` in place, permute `[25:1000]` | diagnostic: the converse — is the tail read at all? |
| **M0** | **positive control** | replace the whole field with the `Source:` of a *different* cell, `cells[(i+1) % 100]` of the same dataset (same length, different multiset) | proves the harness can detect movement at all. A permutation probe that reports "no movement" is uninterpretable without this arm |
| **MG** | Mean-Global permuted | uniform shuffle of the `Mean Global prediction:` field, `Source:` left ordered | secondary: is order-sensitivity on the source side only? |

### 2.2 Seeds — and a correction to "5 seeds x 3 schemes"

**Tier 1 (verdict-bearing) per cell:** U seeds 0–4, B seeds 0–4, R (once — no seed). That is **11
variants + 1 ordered reference = 12 generations per cell**.

`R` is deterministic: `reversed()` of a fixed list takes no seed, so 5 seeds of R would be five
copies of one prompt. The grid is 11, not 15, for that reason and not as a shortcut. If a third
*stochastic* scheme is wanted, run B with a second block size (128) rather than five seeds of R.

**Tier 2 (diagnostic, reported, never verdict-bearing) per cell:** A (1), T25 seeds 0–2 (3), T26
seeds 0–2 (3), MG seeds 0–1 (2) = **9 generations per cell**.

**Fixed cells:** all **200** (100 tahoe + 100 k562), in `controls_sample.json` file order. If
wall-clock forces a reduction, the pre-registered order of cuts is §5.6 — decided now, not after
seeing the numbers.

### 2.3 Sample size

| block | generations |
|---|---|
| Tier 1: 200 cells x 12 | 2,400 |
| Tier 2: 200 cells x 9 | 1,800 |
| M0 positive control: 200 x 1 | 200 |
| harness checks: determinism repeats + T=0.7 noise floor (§3.5) | 200 |
| **total** | **4,600** |

Prefill arithmetic (measured prompt length x count): 4,600 x ~4,300 ≈ **19.8 M prompt tokens**.
Decode length is unknown until the pilot — budget for it in §5.6.

---

## 3. THE METRIC — "how far the emitted list moves", as numbers

Let `A` be the emitted list for the ordered prompt of cell `c`, `B` the emitted list for one
permuted variant. Each is a sequence of `(sign, gene)` pairs — `sign` is `+` or `-`.

**Parse with the card's own function, verbatim** (so the emitted list is defined the way the
authors define it):

```python
def parse_genes(text: str, gene_to_idx: dict) -> tuple[list, list]:
    """Splits model output into known upregulated and downregulated genes."""
    tokens = text.split()
    up = [t[1:].upper() for t in tokens if t.startswith("+")]
    down = [t[1:].upper() for t in tokens if t.startswith("-")]
    up = [g for g in up if g in gene_to_idx]
    down = [g for g in down if g in gene_to_idx]
    return up, down
```

`gene_to_idx` is the dataset's own gene universe (19,720 tahoe / 18,238 k562). Record per
generation: `up`, `down`, the emitted sequence with signs, output token count.

### 3.1 Primary metric — M1, Jaccard@20 (sign-agnostic)

```
S20(A) = {g : g is the gene of one of the first 20 entries of the emitted sequence A}
J20(A,B) = |S20(A) ∩ S20(B)| / |S20(A) ∪ S20(B)|
```

Convention: `J20 = 1.0` if both are empty; a cell with `|A| < 20` or `|B| < 20` uses `k = min(20,
|A|, |B|)`; if `k = 0` the cell is *excluded* from the median and counted separately
(`empty_emissions`). Sign is ignored here — the symbol set is the question.

Per (dataset, scheme), report the **median over the 200 cells**, plus the 10th/90th percentile and
the count of cells at exactly 1.0.

**Why M1 primary:** it is the metric `docs/fix-candidates.md` §2 already names as the falsifier; it
needs no decoder; it is insensitive to list-length drift within the top 20; and its value under the
exact bag-of-genes null is exactly **1.000** (the emission is deterministic at temperature 0 given
the same multiset), which gives the decision a sharp anchor. It is also robust to the emitted lists
being short.

### 3.2 Secondary metrics (all reported; none can overturn M1)

| id | definition | what it adds |
|---|---|---|
| **M2** | Spearman rho between `pos_A(g)` and `pos_B(g)` over `g ∈ A ∩ B` (sign-agnostic gene identity); defined only if `|A ∩ B| ≥ 5`, else `undefined` and counted | did the *relative order* of the shared genes survive, even when the membership did not? `rho = 1.0` under the null |
| **M3** | sign-flip rate = fraction of `g ∈ A ∩ B` whose sign differs between A and B | direction, not just identity. `0.0` under the null |
| **M4** | `|A|` and `|B|`, and the ratio `|B|/|A|` | a length collapse can masquerade as a permutation effect |
| **M5** | Jaccard@k for k ∈ {20, 100, 1000} and Jaccard@all | whether movement is confined to the head or is global |
| **M6** | `R_L1 = ||Δ_B − Δ_A||_1 / ||Δ_A||_1`, where Δ is the residual vector from the card's own `reconstruct()`, run verbatim with that dataset's `ExpressionDecoder` | how far the *downstream continuous prediction* moves. Note `reconstruct()` feeds `float(rank)` to the decoder, so this metric is order-dependent by construction — that is the point |
| **M7** | Pearson Δ between the predicted LFC vectors of A and B over all genes | the **headline metric the card reports** ("the metric is Pearson Δ") applied to the movement question: "the emitted list moves by 0.xx in the model's own evaluation metric" |

M6/M7 need the decoder download (`decoders/<dataset>/model.safetensors` plus `config.json` and
`mean_delta_global.json`) — small, and already needed for the Mean Global field.

### 3.3 Decision bands — frozen before the run

Per dataset (tahoe and k562 **never pooled**: different gene universes, different perturbations),
from **Tier 1 only**:

| verdict | condition (median over 200 cells) |
|---|---|
| **A — ordering is load-bearing** | `J20(U) ≤ 0.50` **and** `Flip(U) ≥ 0.20` |
| **B — bag-of-genes** | `J20 ≥ 0.90` **and** `Flip ≤ 0.05` for **all four** of U, B, R, A |
| **ambiguous** | anything else — report the per-scheme profile, make no claim |

The numbers are by fiat and stated as such; they are not derived. `0.50` = at least half of the
top-20 symbols are not shared; `0.90` = at most 2 of 20 differ, i.e. within numerical jitter;
`0.20` = one shared gene in five changes direction.

The verdict is declared only if the **positive control passes** (below). Ordering is called
load-bearing only if **both** datasets reach verdict A; if they disagree, the report says
`dataset-dependent` and gives both profiles.

### 3.4 Positive control — the condition that voids the run

**`J20(M0) ≥ 0.90` voids everything.** M0 replaces the whole multiset with another cell's Source.
If the harness cannot see movement *there*, the metric is blind or the model ignores the field
altogether, and a "bag-of-genes" verdict from this probe would be an artefact of a dead metric.
Recorded before any verdict is read.

### 3.5 Harness noise floor (reported, not verdict-bearing)

Two checks, both pre-registered:

1. **Determinism.** Greedy decode of the *same* ordered prompt, twice — once at batch 1 and once
   inside a batch of 4. Emitted lists must be **identical**. If any of the 20 probe cells differs,
   the entire grid is re-run at **batch 1** (§5.4).
2. **Sampling noise.** At the card's own recommended `do_sample=True, temperature=0.7`, the ordered
   prompt 5 times and the U seed-0 prompt 3 times, on 20 cells per dataset. Report `J20` between
   pairs drawn from the *same* prompt (the noise floor) beside `J20` between ordered and permuted.
   If sampling alone moves the list as much as the permutation does, the greedy arm is the one that
   carries the verdict and this is stated beside it.

### 3.6 Truncation

`max_new_tokens = 8192` can truncate. Every generation records whether it ended on `<turn|>`/
`<eos>` or hit the cap. Pre-registered: pair-versions that hit the cap are **excluded** from M1–M3
and counted; if more than 5% of Tier-1 generations hit it, the affected arms are reported
separately and no verdict is declared from them, because truncation makes list length depend on
where the cap lands.

---

## 4. THE NULL RATIONALES — both written down before the run

### 4.1 What result means *ordering is load-bearing*

`J20(U) ≤ 0.50`, `Flip(U) ≥ 0.20`, both datasets, M0 clean. Reading: the same 1,000 gene tokens in a
different order produce a materially different residual list — over half the top-20 symbols are
replaced and one shared gene in five changes direction.

Consequences, stated as far as an inference probe can reach:

- The claim in report §M.1.1 that rank order carries the cell's baseline identity is **supported at
  inference**; the design's ordering is not decorative.
- The rank-2 `docs/fix-candidates.md` proposal (b) (a learned ordering) has a case; proposal (c)
  (order-free encoding) and the rank-4 value-encoding change become **risky**, because they delete
  information the model demonstrably uses.
- It does **not** follow that ordered CPT beats shuffled CPT — that is PREREG arm 5, a training run.

### 4.2 What result means the model is acting like a bag-of-genes

`J20 ≥ 0.90` and `Flip ≤ 0.05` for U, B, R and A alike, M0 clean. Reading: permuting the multiset
barely perturbs the emission; within numerical jitter the model is reading a *set*, not a
sequence.

Consequences:

- The sequencing half of the design does nothing **at inference**; §M.1.1's rank-invariance claim
  is then a description of training data, not of behaviour.
- The fix list simplifies: a set-encoded or value-token design carries no ordering tax.
- **Honest limit, stated here so it cannot be quietly dropped later:** this is *not* PREREG arm 5.
  A model whose **inference** is order-invariant can still have been **trained** on ordered
  sequences in a way that shapes its representations — the pooled hidden state that a probe reads
  can depend on order even when the emitted list does not. `P3` (arm 4 > arm 5) still needs the CPT
  arm. This probe cannot settle P3 and does not pretend to.

### 4.3 The intermediate profiles, pre-registered so interpretation is not invented afterwards

| observed profile | reading |
|---|---|
| U, A, R all move about equally | the model is **position-sensitive but not rank-semantic** — it treats the field as *some* sequence, not as an expression-ranked one. Order-sensitive in a way that does not support the rank encoding |
| R (order fully inverted) barely moves, U moves a lot | inconsistent with rank semantics; look for a bag behaviour with a positional artefact before claiming anything |
| T25 moves like U, T26 does not | the model reads the **first ~25 ranks** only — matches the third-party depth profile (73% prompt coverage in the first 25 → 14% past rank 400, read in `docs/fix-candidates.md` §2) |
| T26 moves like U, T25 does not | the tail is what matters — would contradict the depth profile and needs its own explanation |
| B moves less than U, M5 shows movement concentrated at k=20 but not at k=1000 | the effect is **local-order** sensitivity: the head of the list is read as a sequence, the tail as a bag |
| MG permuted moves like Source permuted | order-sensitivity is not Source-specific; the `Mean Global prediction:` field is read the same way |

---

## 5. RUN CONFIG

### 5.1 Target tier and accelerator

**Kaggle Notebooks, accelerator `NvidiaTeslaT4` (T4 x2).** Verified rather than remembered: `kaggle
kernels push --help` on Kaggle CLI **2.2.5** (installed at `~/.local/bin/kaggle`) states
*"`--accelerator ACC` … (e.g. 'NvidiaTeslaT4' for GPU T4 x2 …)"* and adds *"Retired accelerators
such as 'NvidiaTeslaP100' are accepted but warn, since the session runs on a replacement
instead."* — **P100 is retired; do not plan around it.**

Auth is already set up: `kaggle config view` reports `auth_method: ACCESS_TOKEN` from
`~/.kaggle/access_token`.

**UNVERIFIED (wall, not absence):** the platform quota numbers — 2 x 16 GB T4 VRAM, 30 GB RAM,
12 h per session. `https://www.kaggle.com/docs/efficient-gpu-usage` renders client-side: `curl`
returns a 5,765-byte JS shell and the nodriver fetch returns 47 characters. Check: the notebook
"Settings -> Accelerator" list and the Limits panel in a rendered browser, or a one-cell probe
`torch.cuda.get_device_properties(0)` inside the session (cheap, costs a session, no quota of
note). The CLI's `kernels push -t TIMEOUT` sets a per-run timeout in seconds ("The global maximum
time will not be exceeded") — set `-t 43200` and treat the platform cap as binding whatever it is.

Internet must be **on** for the notebook (HF download). Weights are ungated (`gated: false`), so no
HF token is required; set `HF_HUB_ENABLE_HF_TRANSFER=1`.

### 5.2 dtype, model, load path

The card's own loader, verbatim:

```python
model = AutoModelForCausalLM.from_pretrained(
    MODEL_ID, device_map="auto", dtype=torch.bfloat16
).eval()
```

- **dtype `bfloat16`.** `config.json` carries `"dtype": "bfloat16"`; the weights are 7,730,531,370
  BF16 parameters / 15,461,196,006 bytes, which splits across 2 x 16 GB with ~16 GB to spare.
- **`device_map="auto"`** shards across the two T4s. Batch-1 example only in the card; see §5.4.
- **T4 is sm_75.** bf16 tensor cores arrived at sm_80 (general knowledge of the architecture, not
  checked this session), so bf16 on a T4 falls back to non-tensor-core kernels. **UNVERIFIED that
  this model's bf16 path runs and is fast on sm_75** — the check is a
  20-token smoke generation. If it errors or crawls, in this order: (a) batch 1 (halves activation
  pressure), (b) `bitsandbytes` 8-bit — and then the verdict is about the *quantized* model and
  must be labelled so, (c) fp16 — Gemma-family models are bf16-native; overflow risk is real and
  must be measured, not assumed away.
- **transformers version.** `config.json` records `transformers_version: 5.18.0.dev0`; PyPI latest
  today is **5.27.1**, and `models/gemma4/modeling_gemma4.py` is present in transformers `main`
  (HTTP 200). Install the newest 5.x and pin it in the notebook. `model_type` is `gemma4_text`,
  `architectures: ["Gemma4ForCausalLM"]`.
- **No google-released quantized CellGemma exists** — an HF search for `cellgemma` returns 46
  models and none is a `google/*` quant. Third-party quants exist (GGUF: `galinilin`, `tenzro`,
  `mradermacher`, `Akkermansia`, `Sandeep4235`, `ggufvault`, `Omega-Factory`; MLX 4/6/8-bit:
  `bsisduck`, `pratikgx`, `joeynyc`, `galinilin`; vLLM NVFP4/MXFP4: `IteraCompute`). **None is
  used here.** MLX is Apple-silicon only, so it is unusable on Kaggle; and every quantized path
  changes the numbers while the question is invariance. If the bf16 arm failed outright, a GGUF
  run would be a **separate, labelled** experiment — the `gemma4` hybrid-attention + PLE support in
  llama.cpp is **UNVERIFIED** and the card's `parse_genes`/decoder pipeline assumes the HF
  tokenizer ids.

### 5.3 Context

Card context 16K; `max_position_embeddings` in `config.json` is 131,072 (disagreement noted in
§1.7; the smaller bound is the one used). `sliding_window = 512`, 42 layers (35 sliding-attention,
7 full-attention, measured from `layer_types`), 18 KV-shared layers, `num_attention_heads = 8`,
`num_key_value_heads = 2`, `head_dim` 256 on the sliding layers and 512 on the seven full layers.

`max_new_tokens = 8192` with a 4,484-token prompt is 12,676 tokens — inside the 16K card budget.

KV-cache estimate from `config.json` (arithmetic, **not** a measurement): the 35 sliding layers each
hold at most 512 tokens of KV, 512 x 2 (K,V) x 2 heads x 256 x 2 bytes = ~1.0 MiB per layer, so
~35 MiB; the 7 full layers cost 2 x 2 x 512 x 2 = 4,096 B **per token**, so ~52 MB per layer at
12,676 tokens, 363 MB for the seven. **~0.4 GB per sequence as an upper bound**, with the 18
KV-shared layers not credited — so a batch of 4 is ~1.6 GB on top of the 15.5 GB of weights, well
inside 32 GB of VRAM. The binding constraint is not memory, it is throughput.

### 5.4 Batch size and determinism

**Batch 4**, built as **pairs**: for a cell, the ordered prompt and one permuted prompt sit in the
*same* batch (2 cells x 2 arms per batch). Left-pad (`tokenizer.padding_side = "left"`,
`pad_token_id = 0`), pass `attention_mask`, and slice each output from its own prompt length.

**The pre-registered invariant check (§3.5.1) governs this.** Greedy decode at batch 4 is *not*
mathematically guaranteed to equal batch 1 — kernels tile differently and a near-tie argmax can
flip. If any of 20 probe cells differs between the two, **the whole grid runs at batch 1**. That is
the rule, fixed now.

**Decoding for the verdict arms: greedy** — `do_sample=False`, `max_new_tokens=8192`,
`eos_token_id=[tokenizer.eos_token_id, tokenizer.convert_tokens_to_ids("<turn|>")]`, exactly as the
card's `generate()` builds them. This is a **deliberate deviation** from the card's recommended
evaluation setup (`do_sample=True, temperature=0.7, max_new_tokens=8192`): stochastic decoding
confounds permutation sensitivity with sampling noise. The deviation is one line and the card's own
sampling settings are re-run in the noise-floor arm (§3.5.2).

Recorded inconsistency in the release, for the record: `generation_config.json` ships
`do_sample: true, temperature: 1.0, top_k: 64, top_p: 0.95`, while the card's *Best Practices* say
the evaluation setup is `temperature=0.7`. Two different numbers, neither one ours.

**RNG discipline.** Permutations come from `numpy.random.default_rng(seed)` with the exact calls in
§2.1; per generation, record the permutation's `sha256` over the joined field string, so a
re-run can prove it built the same prompt. Torch seeding is irrelevant for the greedy arms and is
recorded per seed for the T=0.7 arm.

### 5.5 Outputs

One JSONL row per generation, written to `/home/andrew/cellsllm/results/ordering-control/`
(not created by this spec) and kept on the Kaggle side as a notebook output:

```
{dataset, cell_id, arm, scheme, seed, perm_sha256, prompt_tokens, output_tokens,
 hit_cap, text, up[], down[], seq[{{sign,gene,pos,rank}}], batch_id, slot,
 model_dtype, transformers_version, gpu}
```

Journal **every 25 cells** to disk; Kaggle sessions can be reaped and this box's own fleet has been
SIGTERM'd wholesale before (`AGENTS.md` §7). Nothing overwrites; appends only.

### 5.6 Pilot, then the pre-registered reduction order

1. **Pilot:** 10 cells per dataset, Tier-1 arms only (12 generations per cell). Measure
   seconds/prefix and tokens/s decode, and the emitted list length distribution. The list length is
   *the* unknown: nothing in the release states it and it decides the wall-clock.
2. **Scale rule, frozen:** if the pilot extrapolates to **> 10 h** for the full grid (leaving
   headroom under a 12 h session), cut in this order and stop at the first cut that fits:
   1. drop Tier-2 arms `MG`, `A`;
   2. drop Tier-2 arms `T25`, `T26` (Tier 1 alone remains);
   3. drop Tier-1 shuffle seeds 0–4 → 0–2;
   4. reduce cells to `cells[:50]` per dataset, in file order.
   **Tier-1 arms U, B, R and the M0 control are the last to go**; if they cannot fit, the run does
   not proceed at this tier and a different accelerator is the answer. Any reduction goes in a
   dated addendum to this document, not a silent change.
3. Resume across sessions if needed — the JSONL is keyed by `(dataset, cell_id, arm, scheme, seed)`
   and skips rows already present.

### 5.7 Runbook (the whole thing, in order)

1. Kaggle notebook, accelerator `NvidiaTeslaT4`, internet on, `kaggle kernels push -t 43200`.
2. `pip install -U transformers accelerate safetensors huggingface_hub numpy`; pin the versions
   into the JSONL header row.
3. Pull `controls_sample.json`, `decoders/{{tahoe,k562}}/*`, `kg_sentences.json`, `tokenizer.json`.
   **No weights here** — that is 15.5 GB and must come straight to the Kaggle cache.
4. Smoke test: one tahoe cell, ordered prompt, 20 new tokens, bf16. Confirms sm_75 bf16 works.
5. Build the **22** prompts per cell (1 ordered + 11 Tier-1 + 9 Tier-2 + 1 M0) and
   assert every one is **1,999 tokens** in `Source:` and the same total prompt length as the ordered
   reference. A prompt that differs in length is a bug, not a data point.
6. Run the determinism check + positive control **before** the grid, print both, and only then
   continue.
7. Run the grid, journal every 25 cells, compute M1–M7 per (dataset, scheme), take medians.
8. Read the verdict by the §3.3 bands only, after the M0 row is on the page.

---

## 6. WHAT THIS DOES NOT TEST

Stated plainly, because the rest of the document is a design and this is the ceiling on it:

- **It does not test whether the model is useful.** An order-sensitivity result says nothing about
  whether CellGemma beats a mean-shift baseline, whether its Pearson Δ holds up, or whether it
  predicts biology. A model can be order-load-bearing and still not beat the baseline.
- **It does not substitute for the clean-eval arms.** PREREG's five arms (majority, GBM,
  ridge-logistic, CellGemma probe, shuffled-order CPT), the leakage audit, and the held-out
  Parkinson's/EGFR target gate are untouched by this probe. No PASS bar in `PREREG.md` is moved by
  its result.
- **It does not test PREREG arm 5.** That is a *training* arm (shuffled-order CPT). Inference
  invariance is not training irrelevance (§4.2).
- **It does not test any proposed fix.** It says whether order carries signal at inference; it
  cannot tell you whether value tokens, genomic-coordinate order, pathway sets or a learned order
  would be *better*.
- **It does not test whether these 200 cells are memorized.** They are drawn from `tahoe` and `k562`,
  both of which are in the card's own perturbation fine-tuning dataset list — so the model is very
  likely being asked about cells from its fine-tuning distribution. No leakage audit is run here.
  Two consequences: a bag-of-genes verdict is still informative (invariance is invariance), but a
  *load-bearing* verdict on training-adjacent cells does not establish that the model reads order on
  held-out cells.
- **It does not test the base checkpoint, the tokenizer, the objective, the dedup of the 564M-cell
  corpus, or scale.** Ranks 3, 6, 7, 8, 9 of `docs/fix-candidates.md` are separate.
- **It does not measure the model at the card's evaluation sampling settings.** The verdict arms are
  greedy; the T=0.7 noise floor is diagnostic only.
- **It does not establish anything about CellGemma's batch-behaviour variety of cell
  representation** — one perturbation string per dataset, one decoder per dataset, two datasets.
  Nothing here polls across donors, cell lines or tissues.

---

## 7. UNVERIFIED, and the check that settles each

| item | why not verified | check |
|---|---|---|
| Kaggle quotas (T4 x2 16 GB each, 30 GB RAM, 12 h) | the docs page renders client-side; `curl` gives a 5,765-byte shell, nodriver 47 chars — a wall, not an absence | one-cell `torch.cuda.get_device_properties(0)` / the rendered Limits panel |
| bf16 inference works at usable speed on sm_75 (T4) | T4 has no bf16 tensor cores; nothing in the release speaks to Turing | 20-token smoke test, §5.7.4 |
| that the emitted genes are ranked by **|residual|** and interleaved up/down | the technical report §M.1.1 says so as quoted in `docs/fix-candidates.md` §2; the model card does not | emit one long list; check whether the parsed `up`/`down` positions form one descending |residual| order |
| the perturbation text the authors' evaluation actually used per cell | no perturbation field in `controls_sample.json` (keys: `cell_id`, `prompt_sentence`, `expression`); no eval manifest released (`PREREG.md`) | released eval manifest, or the authors' harness. Held fixed here, so it cannot bias the verdict |
| the reference version of the `Mean Global prediction:` string | never released; recomputed per the card | same as above. Held fixed across arms |
| emitted list length | nothing in the release states it | the pilot (§5.6), 10 cells/dataset |
| Kaggle `/kaggle/working` disk quota vs 15.5 GB of weights | not checked this session | inside-session `df -h`; put the HF cache under `/tmp` if working is tight |
| whether a GGUF path would reproduce the card's numerics | llama.cpp support for `gemma4_text`'s hybrid attention + PLE is unchecked | a GGUF arm is a separate, labelled experiment, §5.2 |

---

## 8. What would falsify *this spec*

- **A dead metric.** `J20(M0) ≥ 0.90` voids the run: the harness cannot see movement that is really
  there. Report it as a harness failure, not as a bag-of-genes result.
- **Non-determinism.** Greedy repeats that differ mean the comparison is measuring float noise;
  re-run at batch 1 (§5.4) before believing anything.
- **Length confounding.** Tier-1 generations that hit `max_new_tokens` (>5% of pairs) mean the
  emission was cut in a place the permutation moved; excluded and reported, no verdict from them.
- **The depth profile contradicting the third-party observation** (T25 ≈ U, T26 ≈ 1.0 would *agree*
  with it; the opposite would not) is a finding, not a falsification — but it must be written down
  with its sign either way.

---

*Authoring note.* One measurement in an earlier draft of the card-side numbers was wrong and is
corrected here: each gene **symbol** is a single token (0 of 200,000 multi-token), but the `Source:`
**field** costs **1,999** tokens, not 1,000, because the 999 spaces between symbols are their own
`▁` tokens. That correction is what makes the field-length invariance in §2 a measured fact rather
than an assumption. Values in `PROVENANCE-ordering-control.md`.
