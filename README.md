# Sentiment toward Generative AI Videos on Indonesian Social Media (IndoBERT-CNN)

Code, labels and results for the paper *"Public Sentiment toward Generative AI Videos on Indonesian Social Media:
Evaluating a Hybrid IndoBERT-CNN Classifier"* (MLKD 2027, submitted).

## Contents
| Path | Description |
|---|---|
| `notebook/` | Google Colab notebook: data collection, filtering, lexicon labelling, training, evaluation, analysis |
| `data/labels.csv` | 9,877 comments: platform, comment ID, video ID, date, split, lexicon label, P/N scores |
| `data/videos.csv` | Source videos with tutorial / non-tutorial type |
| `lexicon/` | Lexicon sources and the five neutralised entries |
| `results/` | Tables, per-seed metrics, McNemar tests, error categories (IDs only), figures |

Label distribution: positive 3,123, neutral 5,625, negative 1,129.
Labels were produced automatically with SentiStrength_ID and were **not** manually validated.

## Comment text is not included
To respect the YouTube API Services Terms and TikTok's terms, and the privacy of commenters, only identifiers and
labels are released. Comment text can be re-collected from the IDs (YouTube Data API v3 `comments.list`; TikTok
via the video URL). Comments that have since been deleted cannot be recovered.

## Reproducing
1. Open the notebook in Google Colab (T4 GPU).
2. Add `YOUTUBE_API_KEY` (and optionally `APIFY_TOKEN`) to Colab Secrets.
3. Run the steps in order; every step skips work whose output already exists.

## Citation
Ansor, B.: Public Sentiment toward Generative AI Videos on Indonesian Social Media: Evaluating a Hybrid
IndoBERT-CNN Classifier. MLKD 2027 (under review).

## License
Code: MIT. Labels and results: CC BY 4.0.
