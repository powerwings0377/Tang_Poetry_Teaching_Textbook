# Tang poetry teaching and textbook selection: Data and code repository

This repository accompanies the paper **Generating and validating corpus-derived evidence for Tang poetry teaching and textbook selection**.

It contains the analysis pipeline, input data, intermediate data products, validation records, and paper figures. The reported analyses and figures can be reproduced, inspected, and extended.

**Data availability statement:** All study data, analytic outputs, and analysis code are publicly available at <https://github.com/powerwings0377/Tang_Poetry_Teaching_Textbook>.

The repository documentation is in English. The corpus texts and dictionary keys remain in Chinese because they are the data objects under study.

---

## 1. Repository structure

```text
Tang_poetry_teaching/
├── README.md
├── code/
│   ├── config.py
│   ├── utils.py
│   ├── task01_data_preparation_period_assignment.py
│   ├── task02_poet_style_analysis.py
│   ├── task03_period_trends_trajectories.py
│   ├── task04_shared_matrix_ego_networks.py
│   ├── task05_textbook_canon.py
│   ├── task06_char_cooccurrence.py
│   ├── task07_poet_networks.py
│   ├── task08_period_networks.py
│   ├── task09_robustness_checks.py
│   ├── task10_figure_utilities.py
│   └── README.md
├── input/
│   ├── tang_poems_cleaned.txt
│   ├── char_values_extended.txt
│   ├── imagery_values_extended.txt
│   ├── poet_years_detailed.xlsx
│   └── textbook_items_110.csv
├── data/
│   ├── networks/
│   ├── validation_records/
│   ├── robustness_checks/
│   ├── textbook_canon_108_scoring.csv
│   └── results_summary.json
└── figures/
```

- `code/`: analysis scripts and global configuration.
- `input/`: cleaned corpus, emotional-value dictionaries, poet-year records, and textbook list.
- `data/`: intermediate results, network files, robustness checks, validation records, and results summary.
- `figures/`: the nine paper figures, with Chinese terms accompanied by English translations.

Tasks 7 and 8 provide supplementary network exploration and are not used in the paper. Task 10 is used only for figure generation.

---

## 2. Requirements

- Python 3.8 or later.
- Required packages: `pandas`, `numpy`, `matplotlib`, `openpyxl`, `scipy`, and `networkx`.
- Optional: `adjustText` for non-overlapping labels in exploratory plots.
- Optional: Gephi for inspecting the `.gexf` network files.

Install the Python dependencies with:

```bash
pip install pandas numpy matplotlib openpyxl scipy networkx adjustText
```

---

## 3. Reproduce the analysis

Run the following foreground command from the repository root. It executes the paper-related tasks in order and writes a log file.

```bash
cd code && python task01_data_preparation_period_assignment.py && python task02_poet_style_analysis.py && python task03_period_trends_trajectories.py && python task04_shared_matrix_ego_networks.py && python task05_textbook_canon.py && python task06_char_cooccurrence.py && python task09_robustness_checks.py && python task10_figure_utilities.py 2>&1 | tee run_all.log
```

Each task writes its outputs to `code/output/<task>/`. Use `Ctrl+C` to stop a run and retain the outputs already produced.

---

## 4. Input data

| File | Description |
|---|---|
| `input/tang_poems_cleaned.txt` | Cleaned Complete Tang Poetry corpus with 41,821 poems. One poem per line in `author#title#text` format. The source is gushiwen.cn. Volume markers, titles, annotations, and non-poetic material were removed, and traditional characters were converted to simplified Chinese. |
| `input/char_values_extended.txt` | Emotional-value dictionary for 7,050 characters. Columns: character, extended value, raw value, and window frequency. |
| `input/imagery_values_extended.txt` | Emotional-value dictionary for 756 core poetic imageries. Values include constituent-character contributions and may exceed the interval from −1 to 1. |
| `input/poet_years_detailed.xlsx` | Birth and death years and period assignments for 338 poets. The hierarchical assignment rules are described in the manuscript’s Methods section. |
| `input/textbook_items_110.csv` | The 110 Tang-poem items reviewed from centrally compiled textbooks. After matching, 108 items form the textbook-canon corpus. |

The positive and negative seed sets are stored in `code/config.py` as `POS_SEEDS` and `NEG_SEEDS`. Each set contains 50 characters and matches Appendix A of the Supplementary Information.

---

## 5. Paper-to-artifact map

| Manuscript content | Producing task | Data or figure |
|---|---|---|
| Corpus cleaning and period assignment | Task 1 | `input/tang_poems_cleaned.txt`, `input/poet_years_detailed.xlsx` |
| Figure 2: poem-level emotional values of four poets | Task 2 | `figures/Figure2_boxplots_four_poets/` |
| Figure 3: signature imageries | Task 2 | `figures/Figure3_signature_imageries/` |
| Figure 4: shared-imagery matrix | Task 4 | `figures/Figure4_shared_imagery_matrix/` |
| Figure 5: companions of 酒 (wine) | Task 6 | `figures/Figure5_wine_cooccurrence/` |
| Figure 6: companions of 故人 (old friend) | Task 4 | `figures/Figure6_oldfriend_cooccurrence/` |
| Figure 7: period-level emotional curve | Task 3 | `figures/Figure7_dynasty_curve/` |
| Figure 8: imagery trajectories | Tasks 3 and 10 | `figures/Figure8_trajectories_ab/` |
| Figure 9: textbook canon and complete works | Task 5 | `figures/Figure9_canon_vs_corpus/` |
| Table A: poet-level statistics and tests | Task 2 | `code/output/task02*/` |
| Table B: seed-sensitivity configurations | Task 9 | `data/robustness_checks/seed_sensitivity.txt` |
| Threshold sensitivity | Task 9, part A | `data/robustness_checks/threshold_sensitivity.txt` |
| Per-poem textbook-canon scores | Task 5 | `data/textbook_canon_108_scoring.csv` |
| Validation records | Original annotation and validation files | `data/validation_records/` |
| Table C: item-level blind ratings | Original rating records | Supplementary Information, Table C |
| Poet and period networks | Tasks 7 and 8 | `data/networks/` |

---

## 6. Key values for verification

- Cleaned corpus: **41,821 poems** and **110,110 couplet windows**.
- BPE candidates: **1,021** two-character candidates with at least 100 occurrences.
- Core imagery inventory: **756 imageries** at the default PCI threshold.
- Double-evidence filter: **336 imageries** pass sign agreement, absolute constituent sum ≥ 0.2, and absolute imagery value ≥ 0.3.
- Threshold sensitivity: **234–463 passing imageries**, with Jaccard overlap of **0.70–0.87** against the default set.
- Literature-based agreement: **Cohen’s κ = 0.97** with a 95% CI of **0.93–1.00**.
- Poet-level means: Li Bai **+0.96**, Wang Wei **+0.79**, Du Fu **+0.68**, and Bai Juyi **+0.67**.
- Period means: Early Tang **+1.77**, High Tang **+0.82**, Mid Tang **+0.58**, and Late Tang **+0.53**.
- Textbook canon: mean **−0.03** and positive-poem share **47.2%**, compared with **+0.75** and **68.5%** in the full corpus.
- Seed sensitivity over 12 resampled configurations: canon < corpus **12/12**; Li Bai ranked first **12/12**; Early > High > Mid **12/12**; Mid > Late **10/12**.
- Blind ratings: **84 imageries**, three raters, Fleiss’ κ = **0.68**, and Spearman ρ = **0.815** (p < .001).

These values are provided for verification. They should be interpreted through the formulas, code, and validation records in this repository.

---

## 7. Annotation and validation evidence

The repository and Supplementary Information include several kinds of evidence:

- Candidate-level TAG annotations for 1,021 imageries.
- Literature-based validation records and the stratified sample of 200 candidates.
- Positive and negative seed sets and their construction protocol.
- Item-level blind ratings for 84 imageries, including three raters’ scores and means.

These files are intended to make the analysis auditable. They do not imply that the annotators or raters were independent of the authors, and they do not provide identifying information about those contributors.

---

## 8. License and citation

- Code: **MIT License**.
- Data and figures: **CC BY 4.0**. Please cite the repository and the accompanying paper when reusing them.

Repository: <https://github.com/powerwings0377/Tang_Poetry_Teaching_Textbook>

Citation details should be updated when the final paper is published.

---

## 9. Scope and limitations

The repository supports the generation and validation of corpus-derived evidence for Tang poetry teaching and textbook analysis. It does not provide evidence of improved classroom learning outcomes. The teaching activities demonstrate applications of the generated evidence; they do not evaluate teaching effectiveness.

---

## 10. FAQ

**Why do Chinese characters appear as boxes in figures?**  
Install a common Chinese font, such as Microsoft YaHei, SimHei, or PingFang, and rerun the affected task.

**Do I need to rerun every task to change a poet, period, or imagery?**  
No. Edit only the relevant word lists and parameters in `code/config.py`, then rerun the corresponding task. See `code/README.md` for task-specific instructions.

**Are Tasks 7 and 8 required for the paper’s main results?**  
No. They provide supplementary network exploration and are not required for the main analysis.

**Can the repository be used with other poets, periods, or corpora?**  
Yes. Replace the input files with appropriately formatted data and update the relevant configuration values in `code/config.py`.
