# CellGemma tokenizer audit — vocab arithmetic: 262,144 + 19,881 = 282,025 vs config.json 282,240

Repo under audit: `google/cellgemma-e4b`
Revision: `6212145e0131d3744171739ea5232afc6aaa7c76`
(field `sha` of `https://huggingface.co/api/models/google/cellgemma-e4b`, accessed 2026-12-21)

Claim under test: base vocab 262,144 + 19,881 gene-symbol tokens = 282,025,
against `config.json` `vocab_size` = 282,240 — a 215-token gap.

---

## Verdict

The arithmetic does not close because two different counts are being conflated. The tokenizer is a
plain extension of the Gemma 4 text tokenizer with **three** blocks, not two:

```
262,144   base Gemma 4 text vocab            (ids 0 .. 262,143)
 19,721   NEW gene-symbol tokens              (ids 262,144 .. 281,864)
    375   placeholder tokens <unused_extra_0..374>  (ids 281,865 .. 282,239)
-------
282,240   = len(tokenizer.json model.vocab) = config.json vocab_size   (exact)
```

- **"19,881 gene-symbol tokens" is a real, reproducible count** — but it is the count of
  `added_tokens` entries that are neither special nor `<unused_extra_*>` (19,881 = 20,279 added −
  23 special − 375 placeholders). Of those 19,881, **160 were already single tokens in the base
  vocabulary** at ids below 262,144 (`AR` id 1425, `TH` id 4989, `INS` id 27412, …). They are gene
  symbols, and they are listed as "added" so they tokenize as one atom, but they occupy no new ids.
- **The number of gene tokens genuinely added above the base vocab is 19,721**, not 19,881.
- **The 215-token gap is fully accounted for**: `215 = 375 (placeholders) − 160 (gene symbols
  already in base vocab)`. No unexplained tokens remain.
- `config.json vocab_size` == tokenizer length, exactly: 282,240 both. There is no separate padding
  block outside the vocab — the padding is the 375 `<unused_extra_*>` ids inside it, and 282,240 is
  divisible by 128 (`282,240 = 128 × 2205`). Whether 375 was chosen to hit a specific alignment
  target is **UNVERIFIED** — no file in the repo states it; only the divisibility is observed.

---

## 1. What was fetched (all small; no weights)

Sibling list from `https://huggingface.co/api/models/google/cellgemma-e4b?blobs=true` (51 siblings).
The repo contains **no** `added_tokens.json` and **no** `special_tokens_map.json` — only
`tokenizer.json` and `tokenizer_config.json`.

| file | source URL | bytes | sha256 (as downloaded) |
|---|---|---|---|
| `config.json` | `…/google/cellgemma-e4b/resolve/main/config.json` | 2,754 | — |
| `tokenizer_config.json` | `…/resolve/main/tokenizer_config.json` | 822 | — |
| `generation_config.json` | `…/resolve/main/generation_config.json` | 182 | — |
| `README.md` (model card) | `…/resolve/main/README.md` | 28,148 | — |
| `tokenizer.json` | `…/resolve/main/tokenizer.json` | 40,629,537 | `5a30584f1062c75d8817ebf2abc46f94293ecd38d0ad2de2b6a8fc9df8879bfe` |
| `base config.json` (`google/gemma-4-E4B`) | `…/google/gemma-4-E4B/resolve/main/config.json` | 5,105 | — |
| `base tokenizer_config.json` | `…/resolve/main/tokenizer_config.json` | 881 | — |
| `base tokenizer.json` | `…/resolve/main/tokenizer.json` | 32,156,872 | `7b512484de7440c449024ae8686cb8dbab12f2cf59bb53aaa89760cd6d86320a` |
| `hgnc_complete_set.txt` | `https://storage.googleapis.com/public-download-files/hgnc/tsv/tsv/hgnc_complete_set.txt` | 17,077,322 | `fc4222387a3a348f28f535ceb61155ac4924812ce980af51b7a36c9db09a2165` |
| `withdrawn.txt` (HGNC withdrawn) | `https://storage.googleapis.com/public-download-files/hgnc/tsv/tsv/withdrawn.txt` | 259,064 | — |

Base model revision for the comparison: `google/gemma-4-E4B` @ `11b8250ef59eb3ebc5dae7b21144d7b84f2c06dd` (`gated: False`).

Nothing was installed; `tokenizers 0.23.3` and `transformers 5.20.2` were already present.
No `.safetensors` / weight file was downloaded. The only large fetches were the two `tokenizer.json`
files (40.6 MB and 32.2 MB) and the HGNC TSV (17.1 MB) — all permitted artefacts.

### Commands run

```bash
curl -sSL -o config.json            "https://huggingface.co/google/cellgemma-e4b/resolve/main/config.json"
# → config.json: HTTP 200 bytes=2754
curl -sSL -o tokenizer_config.json  "https://huggingface.co/google/cellgemma-e4b/resolve/main/tokenizer_config.json"
# → tokenizer_config.json: HTTP 200 bytes=822
curl -sSL -o tokenizer.json         "https://huggingface.co/google/cellgemma-e4b/resolve/main/tokenizer.json"
# → tokenizer.json: HTTP 200 bytes=40629537
curl -sSL -o base_tokenizer.json    "https://huggingface.co/google/gemma-4-E4B/resolve/main/tokenizer.json"
# → base tokenizer.json: HTTP 200 bytes=32156872
curl -sSL -o hgnc_complete_set.txt  "https://storage.googleapis.com/public-download-files/hgnc/tsv/tsv/hgnc_complete_set.txt"
# → hgnc_complete_set.txt: HTTP 200 bytes=17077322
```

(The first attempt without `-L` returned three HTTP 307 redirects at 244/264/266 bytes; re-run with
`-L` returned HTTP 200 with the real payloads.)

---

## 2. Tokenizer structure (`tokenizer.json`, from `json.load`)

| field | value |
|---|---|
| `version` | `1.0` |
| `model.type` | `BPE` |
| `model.vocab` | **282,240** entries |
| `model.merges` | 514,906 |
| `model.byte_fallback` | present |
| `added_tokens` | **20,279** entries |
| `normalizer` | `Replace` `" "` → `"▁"` (U+2581) |
| `pre_tokenizer` | `Split` on `" "`, `behavior: MergedWithPrevious` |
| `post_processor` | `TemplateProcessing`, no special-token wrapper |
| `decoder` | `Replace ▁→" "` → `ByteFallback` → `Fuse` |

`added_tokens` id range 0 … 282,239; every added token's `content` maps to the same id in
`model.vocab` (0 mismatches). Ids in `model.vocab` are bijective on 0 … 282,239.

### `added_tokens` breakdown

```
added_tokens total 20279 = special 23 + gene 19881 + unused_extra 375 -> True
```

- **23 special** (`special: true`): `<pad> <eos> <bos> <unk> <mask>`, and the Gemma 4
  control/format tokens `<|tool> <tool|> <|tool_call> <tool_call|> <|tool_response> <tool_response|>`
  `<|"|> <|think|> <|channel> <channel|> <|turn> <turn|> <|image> <|audio> <|image|> <|audio|>`
  `<image|> <audio|>`.
- **375 placeholders**: `content` matches `^<unused_extra_\d+>$`, names contiguous `0…374`,
  ids contiguous `281,865…282,239`.
- **19,881 gene-symbol entries**: everything else in `added_tokens`.

### Gene-token shape

- All 19,881 are uppercase: `s == s.upper()` for every one; **zero lowercase** characters anywhere.
- 19,332 match `^[A-Z0-9]+$`; 547 contain `-` (immunoglobulin/TCR segments, readthroughs,
  `KRTAP*`, `MT-*`); 2 contain `_` (`GTF2H2C_2`, `C4B_2`).
- No duplicates (19,881 distinct contents).
- Added-token flags are uniform across all 19,881:
  `lstrip=false, rstrip=false, single_word=false, normalized=true, special=false`.
- **No leading or trailing marker.** The added token for a gene is the bare symbol: `TP53`, `GAPDH`,
  `INS`. There is no `+GENE` / `-GENE` / `▁GENE` token in the vocabulary.
  Probe against the real tokenizer (`tokenizers.Tokenizer.from_file('tokenizer.json')`,
  `tokenizers 0.23.3`):

```
'TP53'    -> ids [278352]           tokens ['TP53']
'+TP53'   -> ids [236862, 278352]   tokens ['+', 'TP53']
'-TP53'   -> ids [236772, 278352]   tokens ['-', 'TP53']
'+IL2'    -> ids [236862, 281193]   tokens ['+', 'IL2']
'+GAPDH'  -> ids [236862, 267394]   tokens ['+', 'GAPDH']
'CD4'     -> ids [263061]           tokens ['CD4']
'+CD4'    -> ids [236862, 263061]   tokens ['+', 'CD4']
'C10orf105' (lowercase) -> ids [236780, 236770, 236771, 24318, 236770, 236771, 236810] tokens ['C','1','0','orf','1','0','5']
'C10ORF105' (uppercase) -> [278869] single token
```

So the `+`/`-` in the model card is a **prompt-level sign prefix**, encoded as a separate 1-token
`+` (id 236,862) or `-` (id 236,772) in front of the single gene token. It is not part of the
gene token. Case matters: only the uppercase spelling is a single token (`C10ORF105` → 1 id,
`C10orf105` → 7 ids).

---

## 3. The id layout, and where the 160 goes

```
ids 262144..282239 exist: 20,096   (= 282,240 − 262,144)
  of which gene tokens:           19,721   (ids 262,144 … 281,864, contiguous)
  of which <unused_extra_*>:         375   (ids 281,865 … 282,239, contiguous)
```

```
262144 + 19881 = 282025   gap = 215
262144 + 19721 = 281865   +375 = 282240
19881 - 19721 = 160 ;  375 - 160 = 215
```

The 160 are `added_tokens` entries with `id < 262,144`. All 160 exist **verbatim, at the same id**
in the base `google/gemma-4-E4B` tokenizer's `model.vocab`:

```
160 low-id added tokens that exist in BASE vocab at the same id: 160 / 160
high-id gene tokens already in BASE vocab by content: 0
```

They are gene symbols that the base Gemma vocabulary already carried as single tokens. Two
examples verified in the probe above: `AR` (id 1425) — the added entry and the base entry are the
same token — and `INS` (id 27412).

### Full list of the 160 (id, token)

```
1425 AR        4989 TH       5430 SON      5491 SI       6786 CS       7618 CP
7828 PC       10108 SET     10563 FER     11792 MB      11925 GC      12445 ACE
13090 ANG     13740 MAX     13823 UST     17372 HR      18835 HP      19476 ENG
19499 APP     19994 IK      21073 IDE     21825 DES     23509 REL     24964 COMP
25323 PDF     26538 IDS     26539 POR     27412 INS     28110 ADA     28676 CRIPT
28696 INA     29761 UNG     30061 RET     34334 REN     36196 CAT     36870 ADO
37130 KL      38354 KY      38360 HAL     42349 GAN     44961 DAO     45340 ELL
47879 MAG     48928 STAR    51360 CAD     51989 ECD     53330 IPP     54762 ITCH
54849 MET     57899 GAL     58602 ARC     58708 TF      59059 NES     59973 CIT
62548 SRC     65669 TG      67185 BAD     67478 GPT     67834 PROC    68795 ATIC
69063 REST    69827 CBS     70894 TES     72079 CTRL    75181 EDA     75536 FH
75732 AGA     76660 CEL     78795 CAST    80669 PGC     81818 CCS     84088 CLC
84632 KIN     85950 MGMT    86147 MPI     86592 VIP     86822 ERG     86957 UNK
88171 LAT     88622 SMS     91700 MAL     95520 SHE     96003 TANK    96585 AFP
98783 ATM     99352 TEC     99614 AIRE    99808 OTOS   100725 BTC    105445 DCT
105774 GK    107577 APC    109713 AGER  111918 SYNC  113512 SPR    115367 MOS
122921 SKI   123414 CLOCK  125745 SELL  127509 AMT   133230 ADM    134492 KIT
134770 JUN   135929 PSD    139314 GEM   142206 PLAT  142799 PTS    143063 STS
147055 RAN   150184 TNF    150778 WAS   153574 VIT   156701 CCNC   161595 CHAT
161648 GPI   162407 MVP    162408 OMG   162791 DUT   162867 SDS    168123 BID
170687 AGT   174099 SAG    175227 MSC   176157 NHS   177756 TRO    178159 KEL
178536 ESPN  179298 EPO    182565 MCC   188744 OGA   190894 CRP    195189 BLK
196475 TAT   197534 DSP    198560 COCH  203355 TPR   204866 ALK    205051 TTL
205452 GCG   205466 ATR    210786 DST   211501 OTP   212375 PAM    213231 PTH
213457 MAF   214385 UMPS   214639 CAMP  217497 ICOS  219516 PIP    219532 GRP
221883 OTC   224353 HTT    225571 ESD   227493 TUB   228503 TST    229877 CPM
230041 XK    231834 MAK    232857 CIC   233479 MCU
```

---

## 4. HGNC cross-check for the 19,881

Reference: `hgnc_complete_set.txt` (45,633 data rows; 45,633 unique `symbol`; of those,
`locus_group == "protein-coding gene"` → **19,302**). Accessed 2026-12-21.

Classification of the 19,881 added gene tokens against the HGNC complete set (upper-cased match on
`symbol`, then `prev_symbol`):

| count | class | examples |
|---:|---|---|
| 18,891 | HGNC approved symbol, **protein-coding gene**, exact case | `AR`, `TH`, `TP53` |
| 197 | HGNC approved symbol, **protein-coding gene**, case differs (token is upper-cased) | `C22ORF15`, `C19ORF44`, `C3ORF52` |
| 604 | HGNC approved symbol, other locus group (immunoglobulin / TCR gene segments), exact case | `IGHV1-24`, `TRAJ31`, `IGHD5-5` |
| 5 | HGNC approved symbol, other locus group, case differs | `RPL17-C18ORF32`, `ZHX1-C8ORF76` |
| 18 | HGNC approved symbol, **pseudogene** | `WASH6P`, `DUX4L8`, `RHOXF1P3` |
| 10 | HGNC approved symbol, **non-coding RNA** | `LINC03040`, `OR4M2-OT1`, `SNHG32` |
| 149 | HGNC **`prev_symbol`** only (renamed symbol, token keeps the old name) | `IPP`, `AATK`, `FAM98C`, `FAM83A` |
| 7 | not in HGNC complete set, not in `withdrawn.txt` | see below |
| **19,881** | **total** | |

Headline numbers:

- **19,088** of the 19,881 match an HGNC **protein-coding** symbol (case-insensitive) — 18,891 exact
  + 197 upper-cased. That is **98.9% of HGNC's 19,302 protein-coding symbols**.
- 19,725 match an HGNC approved symbol of any locus group (case-insensitive).
- 149 match only a `prev_symbol`; 7 match nothing in HGNC.
- **The model card's claim "human protein-coding gene symbols" is only approximately right**: the
  vocabulary also carries 18 pseudogenes, 10 non-coding RNAs, 609 immunoglobulin/TCR locus genes,
  and 149 superseded symbols. (`README.md` line 35: "extends the base tokenizer vocabulary with
  human protein-coding gene symbols"; line 54: "extends the base tokenizer with 20K human
  protein-coding gene symbols" — note the card says **20K**, not 19,881.)

### HGNC protein-coding symbols missing from the tokenizer

**214** HGNC `protein-coding gene` symbols have no matching token (19,302 − 19,088). First 15:

```
ACKR5, AKAP19, APOBEC3A_B, APOLTP, ARLN, ASPNAT, ATXN8, BACC1, BAGE, BAGE3,
BAGE4, BAGE5, BIRC8, BKGD, C10ORF126
```

### The 7 tokens that match no HGNC record

All 7 are real NCBI Gene symbols (checked via `esutils` against `db=gene`, `"<SYM>"[sym] AND
human[orgn]`, one hit each; control `TP53[sym]` → count 1). None appears in the HGNC complete set
(symbol / alias_symbol / prev_symbol / name / alias_name / prev_name) or in HGNC's `withdrawn.txt`.

| token | NCBI GeneID | NCBI name | NCBI description |
|---|---|---|---|
| `IFNAR2-IL10RB` | 127882475 | IFNAR2-IL10RB | readthrough |
| `POLR2J2-UPK3BL1` | 123258400 | POLR2J2-UPK3BL1 | readthrough |
| `EFNA4-EFNA3` | 125467750 | EFNA4-EFNA3 | readthrough |
| `TARP` | 445347 | TARP | TCR gamma alternate reading frame protein |
| `IQCD` | 115811 | **DRC10** | dynein regulatory complex subunit 10 |
| `MIURF` | 127898561 | **LYRM11** | LYR motif containing 11 |
| `IQCA1` | 79781 | **DRC11** | dynein regulatory complex subunit 11 |

The last three are **stale symbols**: the tokenizer carries the old name while HGNC's current
symbol is `DRC10` / `LYRM11` / `DRC11` — verified those three current symbols are in HGNC's complete
set and are **not** in the added vocab (`in added: False | in HGNC: True`). A prompt written with
the current symbol therefore misses the single-token path.

---

## 5. `config.json vocab_size` vs tokenizer length

```
config.json  vocab_size                     = 282240
config.json  vocab_size_per_layer_input     = 282240
json.load(tokenizer.json) model.vocab       = 282240 entries, ids 0..282239 bijective
Tokenizer('tokenizer.json').get_vocab_size()  = 282240
Tokenizer('tokenizer.json').get_vocab_size(with_added_tokens=True) = 282240
Tokenizer('tokenizer.json') added tokens decoded  = 20279
```

**`vocab_size` == tokenizer length exactly.** There is no mismatch and no padding block outside the
vocab. The padding lives *inside* the vocab as the 375 `<unused_extra_0..374>` ids. So the true
"meaningful" id count is 282,240 − 375 = 281,865 = 262,144 + 19,721.

`282,240 = 128 × 2205` (divisible by 128, 64, 32 …), `262,144 = 2^18`. Whether the padding target
is a specific kernel alignment is **UNVERIFIED** — no repo file states a target; only the
divisibility is measured.

---

## 6. Direct answers

1. **Is "19,881 gene tokens" correct?** It is a correct count of one thing and a wrong count of
   another. `added_tokens` contains exactly **19,881** non-special, non-`<unused_extra_*>` entries,
   and all 19,881 are gene-symbol strings, so "19,881 gene tokens" is true as a count of gene-token
   *entries*. It is **not** the number of tokens added above the base vocabulary — that is
   **19,721**; the remaining 160 were already single tokens in base Gemma 4 at ids < 262,144.
2. **What is the real number?** 19,721 new gene-token ids (19,881 distinct gene strings present as
   atomic tokens, 160 of which were pre-existing).
3. **What are the other tokens in the gap?** 375 `<unused_extra_0..374>` placeholders (ids
   281,865–282,239). Gap = 375 − 160 = 215.
4. **Does `config.json vocab_size` == tokenizer length?** Yes, 282,240 == 282,240, with the padding
   being the 375 placeholder ids inside the vocabulary.
5. **Are they gene symbols / what shape?** Yes, 19,881 gene symbols: 19,088 HGNC protein-coding,
   609 immunoglobulin/TCR locus genes, 18 pseudogenes, 10 ncRNAs, 149 `prev_symbol`-only, 7
   NCBI-only. All uppercase, no marker, no lowercase, no duplicates. 214 HGNC protein-coding
   symbols are missing.

---

## 7. Caveats and open items

- **Base-vocab revision difference below id 262,144.** `google/gemma-4-E4B` (transformers
  `5.5.0.dev0`) and `google/cellgemma-e4b` (transformers `5.18.0.dev0`) are different tokenizer
  builds. `model.vocab` sizes are 262,144 and 282,240 respectively, but at 6,228 of the 262,144
  positions the *string* differs: the base repo has `<unused0>`… while CellGemma names the same ids
  as real feature tokens — `<ctrlN>` 3,343, `<y_bin_N>` 1,001, `<x_bin_N>` 1,001, `<seg_N>` 512,
  `<rotation_N>` 360, plus `[toxicity=0]`, `<start_of_box>`, `<start_of_mask>`,
  `<start_of_video>`/`<end_of_video>`, `<start_of_visual_reasoning>`/`<end_of_visual_reasoning>`.
  This is **not** gene-related, and it does not change the arithmetic, but it means "base vocab
  262,144" should be read as "the same 262,144-slot base id block", not "a byte-identical base
  vocabulary".
- **Definition of "base vocab 262,144" confirmed** only via the base repo's
  `config.json → text_config.vocab_size = 262144` (and `len(base_tokenizer.json model.vocab) =
  262,144`). The base repo is `Gemma4ForConditionalGeneration` with no top-level `vocab_size`;
  the number lives under `text_config`.
- **The origin of the 19,881 / 262,144 claim text** is not in the HF model card (which says "20K").
  It is an internal number; this audit reproduces it as the `added_tokens` count rather than
  citing a source.
- **UNVERIFIED:** whether the 375 `<unused_extra_*>` rows actually receive embeddings that are
  trained/used, and what alignment target (if any) chose 375. Settling that needs the embedding
  matrix in `model-00001-of-00003.safetensors` (`vocab_size_per_layer_input` rows) or the training
  config — both out of scope here (weights are forbidden by the brief).
- **UNVERIFIED:** whether the 214 missing HGNC symbols were excluded deliberately (e.g. no
  scRNA-seq expression) — the repo states no criterion. Settling it needs the vocabulary construction
  script, which is not published in the HF repo.

## 8. Reproduction

```bash
cd /tmp/cg
python3 - <<'PY'
import json, re
d = json.load(open('tokenizer.json'))
non = [t for t in d['added_tokens'] if not t['special']]
un  = [t for t in non if re.fullmatch(r'<unused_extra_\d+>', t['content'])]
g   = [t for t in non if not re.fullmatch(r'<unused_extra_\d+>', t['content'])]
print(len(d['model']['vocab']), len(d['added_tokens']), len(g), len(un))
PY
# 282240 20279 19881 375
```
