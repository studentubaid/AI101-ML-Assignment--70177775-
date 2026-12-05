# AI-101 Machine Learning Assignment — Training ML Models on Three Data Modalities

**Course:** Introduction to Artificial Intelligence (AI-101) | Fall 2026  
**Department:** Department of Intelligent Systems, The University of Lahore  
**Instructor:** Dr. Muhammad Awais  

## Student Information
| Field | Details |
| :--- | :--- |
| **Student Name** | `Ubaid ur rehman` |
| **Roll Number** | `70177775` |
| **Section** | `A` |
| **GitHub Repository** | `https://github.com/studentubaid/AI101-ML-Assignment--70177775-` |
| **Graded Tasks (1 per Pool)** | `A1`, `B1`, `C2` *(update if choosing another per pool)* |
| **Bonus Attempted (All 9 Tasks)** | Yes (`A1, A2, A3, B1, B2, B3, C1, C2, C3`) |

---

## Tasks Overview

### Pool A — Numerical Data
| Task ID | Task Name | Notebook | Report (Source) | Status |
| :--- | :--- | :--- | :--- | :--- |
| **A1** *(Graded)* | Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [A1 Report TeX](A1_Breast_Cancer/report/source/70177775_A1_Report.tex) | Executed locally |
| **A2** *(Bonus)* | Concrete Compressive Strength | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [A2 Report TeX](A2_Concrete_Strength/report/source/70177775_A2_Report.tex) | Executed locally |
| **A3** *(Bonus)* | Dry Bean Variety Recognition | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [A3 Report TeX](A3_Dry_Bean/report/source/70177775_A3_Report.tex) | Executed locally |

### Pool B — Mixed (Numerical + Text) Data
| Task ID | Task Name | Notebook | Report (Source) | Compute Note |
| :--- | :--- | :--- | :--- | :--- |
| **B1** *(Graded)* | Fraudulent Job Postings (EMSCAD) | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [B1 Report TeX](B1_Fake_Job_Postings/report/source/70177775_B1_Report.tex) | Requires Kaggle dataset download / Kaggle Notebook |
| **B2** *(Bonus)* | Wine Critic-Score Prediction | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [B2 Report TeX](B2_Wine_Reviews/report/source/70177775_B2_Report.tex) | Requires Kaggle dataset download / Kaggle Notebook |
| **B3** *(Bonus)* | Clothing Review Star Ratings | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [B3 Report TeX](B3_Clothing_Reviews/report/source/70177775_B3_Report.tex) | Requires Kaggle dataset download / Kaggle Notebook |

### Pool C — Unstructured Sequence-to-Sequence
| Task ID | Task Name | Notebook | Report (Source) | Compute Note |
| :--- | :--- | :--- | :--- | :--- |
| **C1** *(Bonus)* | English → Urdu Neural Machine Translation | [C1_notebook.ipynb](C1_English_Urdu_NMT/C1_notebook.ipynb) | [C1 Report TeX](C1_English_Urdu_NMT/report/source/70177775_C1_Report.tex) | Run on Google Colab / Kaggle T4 GPU |
| **C2** *(Graded)* | Abstractive News Summarisation (XSum) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [C2 Report TeX](C2_News_Summarisation/report/source/70177775_C2_Report.tex) | Run on Google Colab / Kaggle T4 GPU |
| **C3** *(Bonus)* | Image Captioning (Flickr8k) | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [C3 Report TeX](C3_Image_Captioning/report/source/70177775_C3_Report.tex) | Run on Google Colab / Kaggle T4 GPU |

---

## How to Run the Code

1. **Create & activate Python 3.11 environment (`ai-lab`):**
   ```bash
   conda create -n ai-lab python=3.11 -y
   conda activate ai-lab
   pip install -r requirements.txt
   ```
2. **Download datasets:** Follow the `data/README.md` inside each task folder (datasets are excluded from Git via `.gitignore`).
3. **Run notebooks:** Open any `<TaskID>_notebook.ipynb` in Jupyter / VS Code / Google Colab / Kaggle and run all cells top-to-bottom. Pool C tasks are designed for free T4 GPUs on Google Colab or Kaggle Notebooks.
4. **Compile reports:** Upload each `report/source/*.tex` along with its task `figures/` folder to [Overleaf](https://www.overleaf.com/) (use **XeLaTeX** for `C1` so Urdu script renders with `Noto Nastaliq Urdu`, and `pdfLaTeX` for all other tasks), then export `<RollNo>_<TaskID>_Report.pdf`.
