# Sentiment Analysis of Social Media Content

Exploratory data analysis of user-generated content across social media platforms to uncover sentiment trends, engagement patterns, and user behavior.

## Dataset

[Social Media Sentiments Analysis Dataset](https://www.kaggle.com/datasets/kashishparmar02/social-media-sentiments-analysis-dataset) by Kashish Parmar (Kaggle).

- **732 posts** across Twitter, Instagram, and Facebook
- Features: text content, sentiment labels (279 granular categories), timestamps, hashtags, likes, retweets, country, and platform

## Project Structure

```
Sentiment-Analysis-of-Social-Media/
├── data/
│   └── sentimentdataset.csv          # Raw dataset
├── Sentiment_Analysis_Social_Media.ipynb  # Main analysis notebook
├── requirements.txt
└── README.md
```

## Progress (Weeks 1–3)

### Week 1 — Dataset Exploration
- Loaded and inspected the dataset (shape, dtypes, missing values, duplicates)
- Cleaned redundant index columns, stripped whitespace, parsed timestamps
- Mapped 279 granular sentiment labels into three broad groups: Positive, Negative, Neutral

### Week 2 — Feature Exploration (NumPy & Pandas)
- Computed descriptive statistics for numerical features
- Created derived features: total engagement, text length, word count, hashtag count
- Built per-platform, per-country, and per-sentiment aggregation tables
- Calculated correlation matrix for all numerical features

### Week 3 — EDA & Visualization
- **Sentiment distribution** — bar charts, pie charts, and top-20 granular labels
- **Temporal analysis** — yearly trends, monthly patterns, hourly posting, and sentiment over time
- **Engagement insights** — histograms, scatter plots, and box plots by sentiment
- **Platform-specific analysis** — post counts, sentiment proportions, engagement violin plots
- **Hashtag trends** — top hashtags, word cloud, and engagement by hashtag
- **Geographical trends** — country post counts, engagement, sentiment and platform breakdowns
- **Correlation heatmap** — relationships between all numerical features
- **Cross-feature analysis** — platform × sentiment engagement, text length vs engagement, hourly sentiment heatmap
- **Word clouds** — separate word clouds for positive, negative, and neutral posts
- Formulated a refined problem statement for subsequent modeling phases

## Setup

```bash
pip install -r requirements.txt
jupyter notebook Sentiment_Analysis_Social_Media.ipynb
```

Or download the dataset directly:

```python
import kagglehub
path = kagglehub.dataset_download("kashishparmar02/social-media-sentiments-analysis-dataset")
```

## Key Findings

- Positive sentiments dominate the dataset across all platforms and time periods
- Likes and Retweets are strongly correlated — high-engagement posts attract both
- Platform-specific behavior exists in sentiment composition and engagement levels
- Certain hashtags consistently drive higher engagement
- Regional differences in sentiment and platform preference are observable
- Text length and hashtag count have varying effects on engagement depending on sentiment
