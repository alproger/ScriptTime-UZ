# ScriptTime-UZ: Temporal Eligibility Is Not Answerability in Uzbek Cross-Script Retrieval

**Yakhyokhon Kodirov**  
Independent research; Software Engineer, Presidential School in Fergana, Uzbekistan  
[ORCID 0009-0003-5930-8827](https://orcid.org/0009-0003-5930-8827) · December 24, 2026

[English](ARTICLE_EN.md) · [O‘zbekcha](ARTICLE_UZ.md) · [Русский](ARTICLE_RU.md)

*Research portfolio technical report; not peer-reviewed.*

## Abstract

For Uzbek regulatory retrieval, matching words is insufficient when the query and source use different scripts or a rule has changed over time. ScriptTime-UZ investigates how script normalization and explicit temporal eligibility interact with evidence sufficiency. In 72 related variants of 24 researcher-prepared question templates, normalized BM25 returned a date-ineligible passage first in 18 cases. Adding a temporal filter reduced that count to zero under the supplied metadata, but returned unsupported passages in all 21 variants requiring abstention. A retrospective six-fold query-family evaluation of a lexical gate reduced unsupported returns to 5/21, while correct top-ranked passages on answerable cases declined from 48/51 to 42/51. Separately, 282 implementation-boundary scenarios passed twice. A documentary audit of 100 candidate question–answer pairs against LexUZ classified 94 as matching and six as requiring revision; all six proposed revisions were applied to the separate candidate set. These measurements describe a reproducible development experiment, not an independently validated estimate of legal accuracy.

**Keywords:** Uzbek NLP, information retrieval, temporal validity, cross-script normalization, evidence sufficiency, selective retrieval.

## 1. Research problem and related work

Uzbek texts appear in Latin and Cyrillic scripts, with spelling and apostrophe variants. Regulatory texts can be published before they enter into force. O‘RQ-1184, for instance, was dated and published on 21 October 2026 and specifies commencement on 22 April 2027 [1]; a publication query and a query about the operative rule refer to different facts.

BM25 is an established lexical retrieval baseline [2]. TimelyRAG tackles temporal retrieval across evolving documents [3]; previous work already addresses hybrid Uzbek regulatory retrieval and abstention [4]. Danielyan et al. evaluate Uzbek legal RAG with expert-annotated retrieval questions and end-to-end question–answer pairs [5]. Yao et al. distinguish valid authority, operative date and rule support in versioned legal retrieval [6]. Accordingly, we do not claim a first Uzbek RAG system or novel ranking architecture. Our narrower contribution is a reproducible, cross-script diagnostic of the difference between temporal eligibility and evidence sufficiency.

## 2. Materials and methods

The experiment is fixed to repository revision [7]. Its small challenge corpus contains 13 source-linked researcher paraphrases, 24 base question templates, and three correlated orthographic variants per template (Latin, revised Latin, Cyrillic). Of the 72 variants, 51 are answerable within the corpus and 21 require abstention because eligible evidence is absent. This does not imply that no legal answer exists in the real world.

Eligibility uses caller-supplied knowledge cutoff `k` and requested date `t`. A published-document query requires availability by `k`. An operative-rule query additionally requires `valid_from ≤ t < valid_to` (an unspecified end is open only under the fixture contract). Query intent is supplied, not inferred. Five baselines compare raw and normalized lexical methods, with and without time filtering. Normalization is a heuristic, not an official transliteration standard.

An optional gate evaluates the normalized-time top result using the BM25 score, relative top-two score gap and proportion of unique normalized query tokens found in the candidate. A fixed grid of 180 threshold combinations was evaluated in six retrospective query-family folds. Thresholds were selected on the other folds to maximize correct evidence plus correct abstention; ties favor fewer unsupported returns and unnecessary abstentions. The corpus is shared across folds.

For implementation verification, 282 scenarios vary the dates around record validity and availability boundaries, evaluating inclusion under supplied metadata rather than ranking or legal truth. Runs used `PYTHONHASHSEED=0` and `17`.

The separate 100-pair source audit compares question wording, reference answer, cited source and edition/cutoff. The candidates are not part of the scored 72-variant challenge.

## 3. Results

101 automated tests passed at revision [7]. The five baselines reproduced the challenge results below. Hit@1, Recall@3 and MRR@3 count correct empty retrieval as success for a no-evidence row; these are abstention-aware diagnostics.

| Method | Hit@1 | Recall@3 | MRR@3 | Unsupported returns | Date-ineligible top result |
|---|---:|---:|---:|---:|---:|
| BM25 | 38/72 | 48/72 | 0.5903 | 20/21 | 20/72 |
| Normalized BM25 | 42/72 | 51/72 | 0.6435 | 21/21 | 18/72 |
| Normalized character trigrams | 42/72 | 51/72 | 0.6458 | 21/21 | 18/72 |
| BM25 + time filter | 46/72 | 51/72 | 0.6690 | 18/21 | 0/72 |
| Normalized BM25 + time filter | 48/72 | 51/72 | 0.6852 | 21/21 | 0/72 |

| Outcome | No gate | Selective gate |
|---|---:|---:|
| Correct top evidence, answerable (n=51) | 48 | 42 |
| Wrong top evidence, answerable (n=51) | 3 | 3 |
| Abstained, answerable (n=51) | 0 | 6 |
| Unsupported return, no evidence (n=21) | 21 | 5 |
| Correct abstention, no evidence (n=21) | 0 | 16 |
| Correct decisions (n=72) | 48 | 58 |

The gate avoided 16/21 unsupported returns (76.2%) at the cost of six previously correct results. Three wrong answerable results and five unsupported returns persisted. Both boundary-audit runs passed 282/282 (141 per intent; 146 expected inclusions and 136 exclusions) and produced byte-identical outputs. These validate behavior conditional on the supplied metadata.

## 4. Documentary audit of 100 candidates

The 24 December 2026 audit recorded **94 source matches and six revision requests**. This is a source-comparison outcome, not a model accuracy score. Six corrections were applied to the revised candidate set. Its original audit classifications are preserved; the revised pairs have not been independently re-audited.

| ID | Issue | Applied revision |
|---|---|---|
| AL06 | Knowledge cutoff | Use the 21 October publication only for post-cutoff auditing, not in the 20 October retrieval corpus. |
| LAB06 | Legal date | Distinguish the law dated 28 October 2022 from parliamentary adoption; the code entered into force 30 April 2023. |
| WAT06 | Publication date | Publication was 30 July 2025; 15 September is the historical query date. |
| CO05 | Legal condition | Include the price-increase or consumer-rights harm consequence in the Article 18 question. |
| EC01 | Effective date | Distinguish effective date 31 December 2022 from law date 29 September 2022. |
| AP03 | Question scope | The restriction concerns information unrelated to the appeal, not an unrelated person. |

CH03 offers a concrete failure: the query asks for the new Labour Code as an operative rule on 29 April 2023, one day before commencement [8]. The time filter excludes the new version but ranks the older version instead of abstaining. The correct date constraint alone cannot guarantee the requested edition.

The challenge corpus includes governance and alphabet paraphrases whose contents may postdate original metadata. Moving the governance excerpt's availability and validity start to 1 March 2025 left five baseline summaries and top-1 predictions unchanged but reduced minimum candidate count from 2 to 1 in nine variants and mean from 6.583 to 6.417. The original revision remains fixed to preserve reproduction. Historical source reconstruction and source scope remain material, including Resolution 214 [9] and the governance regulation [10].

## 5. Discussion and conclusion

An ineligible date, wrong eligible edition or topic, and insufficient evidence are distinct failure modes. Filtering prevents the first conditional on correct metadata; the gate illustrates a measurable trade-off between evidence coverage and unsupported returns. Correlated variants, small researcher-prepared corpus, shared document families and retrospective thresholds limit generalization. The 100-pair source audit is a distinct preparation stage, not an expanded model benchmark. No dense retriever, trained language model or ChatGPT/Gemini/Google Search answer-quality evaluation is reported.

The next experimental step is to separate threshold development from unseen document families and evaluate direct answer correctness, cited-source support, historical version correctness and justified abstention. The present study provides a reproducible foundation, not legal advice or a claim of population-level accuracy.

## Reproducibility and research disclosure

Use pinned revision [7], then run:

```bash
python -m pip install -e .
python -m unittest discover -s tests -v
python -m scripttime evaluate --case challenge
python -m scripttime.audit
```

The additional gate and boundary experiments are recorded in the technical report's supplementary scripts, not part of the pinned repository. The LexUZ audit and revised question set are separate records. AI assistance supported source review, diagnostic scripting and writing; the author reports personally reviewing the source audit. The supplied audit does not record individual author sign-offs or independent external annotation. No human-participant study or external funding is claimed. The author is responsible for the research and its claims.

## References
1. Republic of Uzbekistan. O‘RQ-1184 (21 October 2026), Articles 1 and 4. https://lex.uz/docs/8548754
2. Robertson, S., & Zaragoza, H. (2009). The Probabilistic Relevance Framework: BM25 and Beyond. https://doi.org/10.1561/1500000019
3. Nam, Y. et al. (2026). TimelyRAG: Semantic-Temporal Hybrid Retrieval for Time-Critical Question Answering in Overlapping-Evolving Documents. https://aclanthology.org/2026.findings-emnlp.398/
4. Adxamov, D. (2026). A Hybrid Search-Based RAG Approach for a Question-Answering System on Regulatory Documents in Uzbek. https://innovativepublication.uz/index.php/jelsi/article/view/6287
5. Danielyan, T., Avetisyan, M., & Davtyan, H. (2026). Cloud and On-Premises Deployment of Uzbek Legal RAG via Targeted Retriever Fine-Tuning. https://aclanthology.org/2026.emnlp-industry.266/
6. Yao, Y. et al. (2026). When the Correct Law Still Fails: A Diagnostic Benchmark for Law-in-Force Retrieval in Versioned Legal RAG. https://aclanthology.org/2026.aacl-long.42/
7. Kodirov, Y. ScriptTime-UZ, fixed experiment revision `18475de53716b5d41afe23cea228eabf3206dc1d`. https://github.com/alproger/ScriptTime-UZ/tree/18475de53716b5d41afe23cea228eabf3206dc1d
8. Republic of Uzbekistan. O‘RQ-798 (28 October 2022), Article 5. https://lex.uz/docs/-6257345 ; new Labour Code: https://lex.uz/uz/docs/-6257288
9. Cabinet of Ministers of Uzbekistan. Resolution 214, Annex 3a, clause 3, historical versions: https://lex.uz/uz/docs/-6479366?ONDATE=26.11.2025 and https://lex.uz/uz/docs/-6479366?ONDATE=03.07.2026
10. Cabinet of Ministers of Uzbekistan. Presidential school governance regulation, clause-level amendment notes. https://lex.uz/docs/-4387224
