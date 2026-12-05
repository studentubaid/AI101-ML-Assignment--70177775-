# Dataset — Task C2: XSum (Extreme Summarisation)

- **Source:** Hugging Face (`EdinburghNLP/xsum`)
- **URL:** https://huggingface.co/datasets/EdinburghNLP/xsum
- **Citation:** S. Narayan, S. B. Cohen, and M. Lapata, "Don't Give Me the Details, Just the Summary! Topic-Aware Convolutional Neural Networks for Extreme Summarization," *EMNLP*, 2018.
- **Licence:** MIT / BBC research usage

## How to Download
Loaded automatically inside `C2_notebook.ipynb` using Hugging Face `datasets`:
```python
from datasets import load_dataset
xsum = load_dataset("EdinburghNLP/xsum")
```
Recommended runtime: **Google Colab (T4 GPU)** or **Kaggle Notebook (GPU)**.
