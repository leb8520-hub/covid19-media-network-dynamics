## Environment & Setup

All analyses were conducted using the `base` environment of **Anaconda3-2024.10-1** on Windows 11.

* **Installer:** `Anaconda3-2024.10-1-Windows-x86_64.exe`
* **Conda Environment:** `base` (Conda `24.9.2`)
* **Python Version:** `3.12.7`
* **OS:** Windows 11 (win-64)

### Note on Language
Due to the nature of the source dataset (Korean social media and news texts), comments within the scripts and labels in the derived aggregate files are written in Korean.


## Environment & Setup

All analyses were conducted using the `base` environment of **Anaconda3-2024.10-1** on Windows 11.

* **Installer:** `Anaconda3-2024.10-1-Windows-x86_64.exe`
* **Conda Environment:** `base` (Conda `24.9.2`)
* **Python Version:** `3.12.7`
* **OS:** Windows 11 (win-64)

### Note on Language
Due to the nature of the source dataset (Korean social media and news texts), comments within the scripts, filenames, and labels in the derived aggregate files are written in Korean.

---

## Reproducibility & File Mapping

### 1. Tables

| Item | Source Script / File | Output / Data File Path | Description |
| :--- | :--- | :--- | :--- |
| **Table 1** | Literature Review | - | Overview of early warning studies by media type |
| **Table 2** | `Table 2.xlsx` | - | Semantic-based categorization framework calculated from period-specific keywords and frequencies |
| **Table 3** | `sometrend_add3.ipynb` | `./분석결과_add3/썸트렌드_코로나_연관어_기간별_네트워크지표_*.xlsx` (5 files: `20191221_20191230` to `20200129_20200207`) | Overall SNA metrics (density, modularity, word count) for Periods A–E |
| **Table 4** | Summary of Table 3 & Table 7 | - | Consolidated summary of network analysis metrics |
| **Table 5** | `eventcategory_v1.ipynb` | - | Extraction of "Others" category counts and proportions by period |
| **Table 6** | `eventcategory_v1.ipynb` | `./데이터/논문용_정제/카테고리_최종분류_구간기반_비율표.xlsx` | Categorical proportions for Periods A–E |
| **Table 7** | `eventcategory_v1.ipynb` | `./데이터/논문용_정제/카테고리_최종분류_{1~5}구간_SNA.xlsx` | Category-level SNA centrality results for Periods A–E |
| **Table 8** | `eventcategory_v1.ipynb` | `./데이터/논문용_정제/{1~5}구간_매체별_카테고리_건수_비율표.xlsx` | Category proportions by period and media platform (Periods A–E) |
| **Table 9** | `Heinrich_media.ipynb` | - | Heinrich Fit Summary (`Observed_Total`, `Term_Count`, `Ideal_1:29:300`, `Rel_Diff_%`) |
| **Table 10** | `Heinrich_media.ipynb` | - | Category × Frequency Bin Summary |
| **Table 11** | `additional.ipynb` | `./데이터/논문용_정제/카테고리_최종분류_추가기간기반_비율표.xlsx` | Network analysis results for the Additional Period (Sep 25–30, 2020) |
| **Table 12** | `additional.ipynb` | `./데이터/논문용_정제/추가구간_매체별_카테고리_건수_비율표.xlsx` | Categorical proportions by media platform for the Additional Period |

### 2. Figures

| Item | Source Script / File | Description / Generation Method |
| :--- | :--- | :--- |
| **Figure 1** | `events_20251110.pptx` | Research procedure diagram |
| **Figure 2** | `keywords.xlsx`, `events_20251110.pptx` | Visualized summary of Appendix S3 (Related word network by category and period) |
| **Figure 3** | `keywords.xlsx`, `events_20251110.pptx` | Visualized summary of Table 8 and Table 12 (Categorical proportion by media) |
| **Figure 4** | `Heinrich_media.ipynb` | Observed Heinrich-style Pyramid vs. Ideal 1:29:300 Pyramid |
| **Figure 5** | `Heinrich_media.ipynb` | Category Share Over Time (Symptoms vs. Risk/Spread) |
| **Figure 6** | `Heinrich_media.ipynb` | Frequency Distribution by Category (Risk/Spread vs. Symptoms) |

### 3. Appendices & Section 4.4

| Item | Source Script / File | Output / Data File Path | Description |
| :--- | :--- | :--- | :--- |
| **Appendix S1** | `Appendix S1_v1.ipynb` | - | PELT change-point detection plots across media platforms |
| **Appendix S2** | `Appendix S2_v1.ipynb`, `additional.ipynb` | - | Visualization of PageRank Centrality (PC)-based SNA by period and media |
| **Appendix S3** | `eventcategory_v1.ipynb` | `./데이터/논문용_정제/카테고리_최종분류_{1~5}구간_SNA.xlsx` | `additional.ipynb` | `./데이터/논문용_정제/카테고리_최종분류_추가구간_SNA.xlsx` | Full table of related keywords and SNA metrics by period and category |
| **Section 4.4** | `Heinrich_media.ipynb` | - | RQ4: Validation of Heinrich’s Law |