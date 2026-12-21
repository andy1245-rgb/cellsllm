# Eval-target gate — which post-release CELLxGENE collection survives as a clean eval for CellGemma

Accessed 2026-12-21. CellGemma released 2026-12-01.

## Verdict

**One of six survives.** The gate is *first public appearance*, not a collection's
`published_at`. Ranking the six CELLxGENE collections with `published_at >= 2026-12-01`:

| collection | CELLxGENE published | DOI | species | cells | verdict |
|---|---|---|---|---|---|
| NSF NeuroNex Macaque Cortical snRNA-seq Atlas | 2026-12-02 | — | *Macaca mulatta* | — | **OUT** — not human |
| Inflammation-induced reprogramming of epidermal cells… | 2026-12-07 | 10.1242/dmm.053146 | *Danio rerio* | — | **OUT** — not human |
| A Single-Nucleus Transcriptomic Atlas of Parkinson's Disease Progression | 2026-12-07 | 10.1038/s41588-026-02834-1 | *Homo sapiens* | 2,092,520 | **CONTAMINATED** — medRxiv **2025-07-30** |
| 5XFAD Mouse Hypothalamus snRNAseq Atlas | 2026-12-09 | 10.64898/2026.11.24.768969 | *Mus musculus* | — | **OUT** — not human; preprint 2026-11-25 |
| Pediatric Crohn disease ileal biopsies at diagnosis | 2026-12-09 | 10.7554/eLife.91792 | *Homo sapiens* | 107,432 | **CONTAMINATED** — Crossref created **2023-11-23**, published 2026-09-01 |
| **Coupled MAPK output and lineage identity … osimertinib resistance** | 2026-12-18 | **10.1016/j.ccell.2026.11.005** | *Homo sapiens* | **821,410** | **SURVIVES** |

## The trap

OpenAlex merges the medRxiv preprint into the journal record. Querying the
preprint DOI `10.1101/2025.07.30.25332436` at OpenAlex returns a work whose DOI
is `10.1038/s41588-026-02834-1`, `publication_date` **2026-12-14**, host Nature
Genetics — it reads *clean*. The records of record disagree:

- medRxiv API: title "A Transcriptomic Roadmap of Parkinson's Disease Progression
  at Single Cell Resolution", `date` **2025-07-30**, `version` 1, `published` NA
- Crossref: title "A Transcriptomic Roadmap of Parkinson's Disease Progression at
  Single Cell Resolution", `posted` **2025-07-30**, `type` posted-content
- Paper (Nature Genetics) published 2026-12-07 — *after* the release date

So the atlas was public 17 months before CellGemma. Anyone who dates the eval
target from the journal record adopts a contaminated benchmark.

## Survivor — what it is

**Coupled MAPK output and lineage identity define modes of osimertinib resistance
in EGFR-mutant lung adenocarcinoma**
- `10.1016/j.ccell.2026.11.005`, *Cancer Cell*
- Crossref: created **2026-12-04**, published 2026-12
- Europe PMC: MED 43139027, `firstPublicationDate` 2026-12-04; **no PPR record**
- Crossref title search: no preprint sharing this title (the other hits are
  unrelated papers)
- *Homo sapiens*, lung adenocarcinoma, 10x 3' v3
- 3 datasets: 219,764 + 454,943 + 146,703 = **821,410 cells**
- `https://cellxgene.cziscience.com/collections/df8ef04c-7a87-49d4-a127-f8d653d89d91`

## What is still UNVERIFIED

- **Preprint absence is not proof.** No preprint was found in Crossref or Europe
  PMC. A repository not indexed by either would be missed; a bioRxiv posting
  with a different title would also be missed.
- **Cell-type labels were not checked.** The 27-way annotation task in the
  protocol `docs/clean-eval-protocol.md` needs a usable `cell_type` field. The
  curation API used here does not return label distributions; nobody has yet
  confirmed the label set or its class balance.
- **CellGemma's training cutoff is not published.** The gate assumes its corpus
  snapshot predates 2026-12-01. The report gives a training funnel (445.7M raw
  → 245.1M emitted) but not a cutoff date.

## Method note

Two forge runs on this task were SIGTERM'd before flushing and wrote no files
(`rmxx3zjggphwk`, 3m24s; `rmxx4ljov0ulm`, 9h41m). The lookups above were done
directly: medRxiv API, Crossref, Europe PMC REST, CELLxGENE curation API.
Every date read 2026-12-21.
