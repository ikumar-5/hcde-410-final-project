# Digital Wallet Complaints Across Provider Types

**HCDE 410 Final Project**

## 1. Summary
Do consumer complaints about digital wallets look different, and get handled differently, depending on who operates the wallet? This project uses the CFPB Consumer Complaint Database to compare complaints about **ecosystem (big-tech) wallets, wallet-first fintech apps, and bank-affiliated services** from January to June 2026, in what the complaints are about and how companies respond. It matters because digital wallets are a market where platform control is the subject of antitrust debate, and complaints are one of the few public records of what goes wrong for consumers.

The main findings: the *issue mix* differs sharply by provider type (about 61% of complaints against bank-affiliated companies concern fraud or scams, vs. about 23% for fintech companies), but *outcomes* vary far more between individual companies than between groups (for example, PayPal closed about 40% of complaints with relief and Block none). Results are descriptive: complaints are self-reported and unverified, so they do not show harm or company wrongdoing.

## 2. How to run it
**Notebooks, in the order to run them:**
1. `Data_Processing.ipynb`: reads the five raw CFPB files from `Datasets/` and writes `processed_data/wallet_jan_jun_2026.csv`.
2. `Analysis.ipynb`: loads the processed file, assigns provider groups (`processed_data/company_groups.csv`), runs the statistical tests and robustness checks, and saves figures (`*.png`) and tables (`results/`).
3. `Findings.ipynb`: presents and interprets the results, with the discussion and conclusion.

`Project_Plan.ipynb` contains the introduction, background and related work, research questions and hypotheses, methodology, and references. Start there to understand the study.

**Packages:** Python 3 (developed on 3.13) with these packages: `pandas`, `numpy`, `scipy`, `statsmodels`, and `matplotlib` (plus `jupyter` to open the notebooks). To install them:

```
pip install pandas numpy scipy statsmodels matplotlib jupyter
```

**Shortcut:** the processed data is included in this repository, so you can run `Analysis.ipynb` and `Findings.ipynb` without downloading the raw files. To reproduce everything from the raw data, follow the steps in Section 4.

## 3. Data source
**CFPB Consumer Complaint Database Narratives Archive**, published by the Consumer Financial Protection Bureau in its FOIA electronic reading room:
https://www.consumerfinance.gov/foia-requests/foia-electronic-reading-room/cfpb-consumer-complaint-database-narratives-archive/

- **Files used:** the January-February (combined), March, April, May, and June 2026 exports (about 1.2 GB in total).
- **Downloaded:** [December X, 2026, fill in the exact date].
- **License / terms:** the archive page does not state a specific license. The data is published by a U.S. federal agency through its public reading room. I cite the CFPB as the source and link to the archive page.
- **Privacy:** complaint narratives are published with consumer consent and scrubbed by the CFPB. The processed data in this repository leaves out narratives, state, and ZIP code.

## 4. Raw data is not included
The five raw files total about 1.2 GB, and one exceeds GitHub's 100 MB file limit, so they are not in this repository. The `Datasets/` folder is excluded with `.gitignore`. To reproduce the full pipeline:
1. Download the five files from the archive page above.
2. Save them in a folder named `Datasets/` in the repository root as `Jan_Feb.csv`, `Mar.csv`, `Apr.csv`, `May.csv`, and `Jun.csv`.
3. Run `Data_Processing.ipynb`, then `Analysis.ipynb`, then `Findings.ipynb`.

## 5. Repository contents
| Path | Description |
|---|---|
| `Project_Plan.ipynb` | Introduction, background, research questions, methodology, references |
| `Data_Processing.ipynb` | Raw files to processed wallet-complaint dataset |
| `Analysis.ipynb` | Statistical analysis, robustness checks, figures |
| `Findings.ipynb` | Findings, discussion, conclusion |
| `processed_data/` | Processed complaints (`wallet_jan_jun_2026.csv`) and the company-to-group table (`company_groups.csv`) |
| `results/` | Summary tables used in the findings |
| `*.png` | Figures used in the findings |
| `requirements.txt` | Python packages |
| `LICENSE` | MIT License |

## 6. License
The code and text in this repository are released under the MIT License; see the [LICENSE](LICENSE) file. The CFPB data is a separate source and is subject to the CFPB's terms (see Section 3).

## 7. AI use
Claude, an AI assistant made by Anthropic, was used in this project in three ways.

1. **Understanding the scope of the data and what it shows.** Understanding the full extent of the CFPB Consumer Complaint Database and its monthly archive files are organized, what a complaint record contains (product and sub-product, issue, company, response, timeliness), and how complaints are reported by parent company.

2. **Writing and debugging Python code, with heavy help on syntax.** Claude assisted with writing the code and also debugged the pandas code used to read the large CSV files in chunks, filter to the digital wallet sub-product, parse dates, remove duplicates, and build cross-tabulations. It also assisted in writing the code for the chi-square tests and Cramér's V (SciPy), the confidence intervals (statsmodels), and the matplotlib figures, and it explained and fixed error messages (for example, an index-alignment error when combining grouped counts and a variable that was undefined after restarting the notebook kernel).

3. **Drafting markdown content, specifically syntax.** Claude helped with the markdown syntax used in the notebook cells, including headings, bulleted and nested lists, tables, bold and italic text, links, embedded images, and code formatting, and with how to separate markdown and code cells so each block displays correctly.

4. **Research design support and drafting.** Claude also suggested options for robustness checks, helped summarize background sources, and produced draft wording for parts of the report, which was then reviewed and edited.