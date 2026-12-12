# MicroAssess research archive

Elahe Ghorbanchian · University of Calgary  
IELTS Academic Writing Task 2 · April 2026 assessment records

Open **index.html** in a browser or follow the GitHub Pages link in the repository’s About section. Use the group filters to compare performance, select an essay to examine the feedback and item judgments, and open the comparison records to inspect the three available sets of copies.

## Coverage

| Download | Contents |
| --- | --- |
| [Scores](data/evaluation/scores.csv) | Examiner, saved Step 4, criterion and Appendix F scores for 48 essays |
| [Evaluation](data/evaluation/sessions.json) | One selected session per essay, including feedback and 127 aggregated judgments |
| [Development subset](data/development/subset.json) | The same evaluation sessions for E01–E16, which were used during development |
| [Item instances](data/evaluation/item-instances.json) | Recorded essay and paragraph judgments before aggregation |
| [Comparison records](data/repeated-runs/copies.json) | Ten synthetic-copy records each for E07, E15 and E32 |
| [Question bank](micro-assessments/items.json) | 127 items from the June 25 export |
| [Scoring traces](scoring-rules/criterion-traces.json) | Band decisions, evaluated weights and resulting criterion scores |
| [Extraction](prompts/step3-example.txt) and [scoring](prompts/step4-example.txt) | Redacted prompt excerpts from E04 |
| [Methods and data dictionary](documentation/methods.txt) | Record selection, interpretation and limitations |

## Reading the results

The 16 development essays are included in the 48. Separate original development-stage logs were unavailable for verification. The public files are selected fields from the scoring-history exports. Full Cambridge essays, task prompts, examiner commentary, account details and provider configuration are omitted. Generated feedback may quote short passages from the essays.

The saved Step 4 bands agree exactly with the examiner on 9 of 48 essays, including 6 of 16 development essays and 3 of 32 held-out essays. Appendix F gives 8 of 48. The following differences require reconciliation before treating either series as the final study result.

| Essay | Saved Step 4 | Appendix F |
| --- | ---: | ---: |
| E01 | 6.0 | 6.5 |
| E04 | 7.0 | 6.5 |
| E15 | 6.5 | 7.0 |
| E37 | 4.0 | 5.0 |

Each comparison set identifies one source session. The copies cannot establish independent full executions. Simulated appendix examples are excluded from the archive. The viewer embeds a snapshot of the downloadable data. Changes to the data files require a corresponding update to index.html.
