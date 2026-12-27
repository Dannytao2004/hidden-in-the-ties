# Hidden in the Ties: Separating Order Effects and Completion Gains in Budgeted Citation Evaluation for Generative Search

**Haojie Tao (陶浩杰)** · Preprint · 27 December 2026 (UTC) · Version 1.0.1 · Not peer reviewed

[Read the paper](paper.pdf) · [Version 1.0.1](https://github.com/Dannytao2004/hidden-in-the-ties/releases/tag/v1.0.1) · [Citation](CITATION.cff)

When an evaluator can open only two cited sources, does a change in the selected sources mean that two selection rules disagree about what matters?

On 2,205 eligible web answers, the two rules chose different sets 773 times. Only 150 answers had no set that was optimal for both objectives. In the remaining 623 disagreements, the rules could have agreed by breaking ties differently.

| Collection | Eligible answers | Different selections | No common optimum | Disagreements with a common optimum |
| --- | ---: | ---: | ---: | ---: |
| Web | 2,205 | 35.1% | 6.8% | 80.6% |
| ALCE | 361 | 29.6% | 7.8% | 73.8% |
| Entries | 447 | 26.4% | 11.0% | 58.5% |
| HAGRID | 279 | 16.1% | 2.5% | 84.4% |
| RAGTIME | 6,283 | 11.1% | 5.1% | 54.4% |

The table uses a two-source budget and first-appearance tie-breaking. The last column is conditional on disagreement. The study measures exposure to evidence. It does not measure the accuracy of a checker's judgment.

## Supporting results

[Budget curves](budget-curves.csv) reports results for each collection at fixed budgets from 1 to 10 and at 25%, 50%, and 75% of distinct targets per answer (p25, p50, p75, rounded up). An answer is eligible when its target count exceeds its budget. The share columns are percentages. The lo and hi columns give 95% bootstrap interval endpoints. Empty cells indicate unavailable estimates, such as a conditional share when there are no disagreements.

## Citation

Tao, Haojie (2026). *Hidden in the Ties: Separating Order Effects and Completion Gains in Budgeted Citation Evaluation for Generative Search* Preprint, version 1.0.1. https://github.com/Dannytao2004/hidden-in-the-ties/releases/tag/v1.0.1

[SHA-256 checksums](SHA256SUMS) cover the files in this release.
