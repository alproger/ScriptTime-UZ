# ScriptTime-UZ

**Cross-script and time-aware retrieval of Uzbek regulatory evidence**

[![Python tests](https://github.com/alproger/ScriptTime-UZ/actions/workflows/tests.yml/badge.svg)](https://github.com/alproger/ScriptTime-UZ/actions/workflows/tests.yml)  
[O‘zbekcha](README_UZ.md) · [Experiment design](docs/EXPERIMENT_DESIGN_FACTORS.md) · [Data card](docs/CHALLENGE_SUITE_DATA_CARD.md) · [Development report](results/ADVERSARIAL_DEVELOPMENT_REPORT_2026-10-29.md)
**Research report (24 December 2026):** [English](docs/research/ARTICLE_EN.md) · [O‘zbekcha](docs/research/ARTICLE_UZ.md) · [Русский](docs/research/ARTICLE_RU.md)

**Download PDF:** [English](docs/research/ARTICLE_EN.pdf) · [O‘zbekcha](docs/research/ARTICLE_UZ.pdf) · [Русский](docs/research/ARTICLE_RU.pdf)

**Supplementary evidence:** [Download the source audit, revised question set, and reproducibility scripts/results (ZIP)](docs/research/ScriptTime-UZ_Preprint_Supplement.zip).

Can a search system retrieve the version of a document that applied on a given date when an Uzbek query and its evidence use different scripts? This Python prototype separates **when a document was available** from **when a rule applied**.

> Independent, early-stage research. The experiments use author-prepared development data and await independent review. This repository contains lexical retrieval baselines and no trained model. It provides no legal advice.

## Quick start

Use Python 3.10 or later. Run the commands from the repository root so the evaluation can locate its data files. An editable install keeps the package linked to this checkout.

```bash
git clone https://github.com/alproger/ScriptTime-UZ.git
cd ScriptTime-UZ
python -m pip install -e .
python -m unittest discover -s tests -v
python -m scripttime evaluate --case challenge
python -m scripttime.audit
```

For a standard-library-only run without installing the package, set `PYTHONPATH=src` in your shell before running the last three commands. In PowerShell use `$env:PYTHONPATH = "src"`.

## A worked example

[CH01](data/experiments/challenge_queries.csv) asks which edition of the Labour Code applied on a specific day. Run the same question with and without the validity filter.

```bash
python -m scripttime query "2023-yil 29-aprel kuni Mehnat kodeksining qaysi tahriri amal qilgan?" --case challenge --method bm25_norm --as-of 2023-04-29 --known-at 2026-10-27
python -m scripttime query "2023-yil 29-aprel kuni Mehnat kodeksining qaysi tahriri amal qilgan?" --case challenge --method bm25_norm_time --as-of 2023-04-29 --known-at 2026-10-27
```

The first command ranks `labor_new` first. The second ranks `labor_old` first, matching the development label. Both commands use the same publication cutoff. The second also checks the validity interval in the [study records](data/experiments/challenge_records.jsonl).

## What the diagnostics show

The challenge corpus contains **13 source-linked paraphrases**. Its **24 question templates** each have three related variants (Latin, revised Latin and Cyrillic). Seven templates require abstention because the supplied corpus lacks eligible evidence.

| Retrieval method | Correct top result or abstention ↑ | Date-ineligible top result ↓ | Returned a result when abstention was expected ↓ |
| --- | ---: | ---: | ---: |
| BM25 | 38/72 | 20/72 | 20/21 |
| Normalized BM25 | 42/72 | 18/72 | 21/21 |
| Normalized character trigrams | 42/72 | 18/72 | 21/21 |
| BM25 with date filtering | 46/72 | 0/72 | 18/21 |
| Normalized BM25 with date filtering | 48/72 | 0/72 | 21/21 |

**Main limitation.** The normalized, time-filtered method avoided date-ineligible top results here, yet returned a passage in every case that called for abstention. CH03 illustrates the problem. A document can pass the date filter while failing to support the specific request. The current system abstains only when no candidate has a positive lexical match.

These are software diagnostics on correlated variants, not estimates of generalization. The [development report](results/ADVERSARIAL_DEVELOPMENT_REPORT_2026-10-29.md) includes ranking metrics and failure cases. The [data card](docs/CHALLENGE_SUITE_DATA_CARD.md) explains source and annotation limitations.

## How the dates work

| Intent | Eligibility check |
| --- | --- |
| `published_document` | The document was available by `known_at`. |
| `operative_rule` | It was available by `known_at` and its study interval contains `as_of` for time-filtered methods. The end date is exclusive. |

All methods respect the availability cutoff when supplied. The caller selects the intent. See the [temporal design](docs/TEMPORAL_INTENT_DESIGN.md) and [ranking implementation](src/scripttime/retrieval.py).

```bash
python -m scripttime query "O'RQ-1184 28 harf" --method bm25_norm_time --case seed --as-of 2026-10-27 --known-at 2026-10-27 --evidence-mode published_document
python -m scripttime query "amaldagi o'zbek alifbosi" --method bm25_norm_time --case seed --as-of 2026-10-27 --known-at 2026-10-27 --evidence-mode operative_rule
python -m scripttime evaluate --case intent_boundary
```

Other cases include `seed` (three records, three questions, nine variants), `annex3a` and `mixed_temporal`. The [analysis module](src/scripttime/analysis.py) groups spelling variants of each question together for paired bootstrap diagnostics.

## Review and next steps

- Independently review clause-level sources and question labels using the [review guide](docs/REVIEW_GUIDE_UZ.md) and [source audit](docs/RESEARCH_AUDIT_2026-10-27.md).
- Evaluate abstention and citation support separately from temporal eligibility.
- Separate question groups and document families before any held-out evaluation. Report failures, uncertainty and coverage.
- Use public, rights-checked material. Exclude customer uploads and private data. Defer encoder training until sufficient independently reviewed evidence is available.

## Papers informing the protocol

- Nam et al. (2026), [TimelyRAG](https://aclanthology.org/2026.findings-emnlp.398/), including Hwanjun Song (KAIST). Temporal relevance in overlapping evolving documents.
- Kang et al. (2026), [R-GDA](https://aclanthology.org/2026.findings-eacl.259/), including Sangkeun Jung (CNU). Human/structured validation of synthetic augmentation. **Its main task is NER, not retrieval.**
- Adxamov (2026), [Hybrid Uzbek regulatory RAG](https://innovativepublication.uz/index.php/jelsi/article/view/6287). Existing overlapping work; Uzbek RAG or Latin–Cyrillic normalization alone is **not** claimed as new.

## Author and independence

Research prototype by **Yakhyokhon Kodirov**, [ORCID 0009-0003-5930-8827](https://orcid.org/0009-0003-5930-8827). Independent research; not affiliated with LexUZ and not an official government information service.

**Caution:** GitHub publication is not conference acceptance. The paper under `paper/` is a draft that must not be submitted until independently verified evidence and results exist.
