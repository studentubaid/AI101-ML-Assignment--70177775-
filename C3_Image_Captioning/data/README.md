# Dataset — Task C3: Flickr8k

- **Source:** Kaggle (`adityajn105/flickr8k`)
- **URL:** https://www.kaggle.com/datasets/adityajn105/flickr8k
- **Citation:** M. Hodosh, P. Young, and J. Hockenmaier, "Framing Image Description as a Ranking Task: Data, Models and Evaluation Metrics," *JAIR*, vol. 47, pp. 853–899, 2013.

## How to Download
1. **Kaggle CLI** (requires `~/.kaggle/kaggle.json`):
   ```bash
   kaggle datasets download -d adityajn105/flickr8k --unzip -p C3_Image_Captioning/data/
   ```
2. **Kaggle Notebooks (Recommended):** Click **Add Input** and attach `adityajn105/flickr8k` directly, with GPU Accelerator enabled.
3. Expected contents inside `data/`: `Images/` folder (8,091 `.jpg` files) and `captions.txt`.
