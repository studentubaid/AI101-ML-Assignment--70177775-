# Dataset — Task C1: OPUS-100 (English–Urdu)

- **Source:** Hugging Face (`Helsinki-NLP/opus-100`, config `en-ur`)
- **URL:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Comparison Model:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Citation:** B. Zhang, P. Williams, I. Titov, and R. Sennrich, "Improving Massively Multilingual Neural Machine Translation and Zero-Shot Translation," *ACL*, 2020.

## How to Download
Loaded automatically inside `C1_notebook.ipynb` using Hugging Face `datasets`:
```python
from datasets import load_dataset
en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
Recommended runtime: **Google Colab (T4 GPU)** or **Kaggle Notebook (GPU)**.
