# Sentiment Analysis of Social Media Content

Exploratory data analysis, hypothesis testing, and predictive modeling of user-generated content across social media platforms to uncover sentiment trends, engagement patterns, and user behavior.

## Dataset

[Social Media Sentiments Analysis Dataset](https://www.kaggle.com/datasets/kashishparmar02/social-media-sentiments-analysis-dataset) by Kashish Parmar (Kaggle).

- **732 posts** across Twitter, Instagram, and Facebook
- Features: text content, sentiment labels (279 granular categories), timestamps, hashtags, likes, retweets, country, and platform

## Project Structure

```
Sentiment-Analysis-of-Social-Media/
├── data/
│   ├── sentimentdataset.csv              # Raw dataset
│   └── *.png                             # Generated visualizations
├── Sentiment_Analysis_Social_Media.ipynb  # Main analysis notebook
├── requirements.txt
└── README.md
```

## Progress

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
- **Cross-feature analysis** — platform x sentiment engagement, text length vs engagement, hourly sentiment heatmap
- **Word clouds** — separate word clouds for positive, negative, and neutral posts

### Week 5 — Initial Modeling
- Feature engineering: encoded categorical features (platform, sentiment group)
- Trained and compared 5 classifiers: Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, SVM
- Evaluated with accuracy, 5-fold cross-validation, classification reports, and confusion matrices
- Analyzed feature importance from Random Forest

### Week 6–7 — Hypothesis Testing
- **H1:** Sentiment distribution differs across platforms (Chi-Square test)
- **H2:** Engagement differs by sentiment group (Kruskal-Wallis + pairwise Mann-Whitney U)
- **H3:** Positive posts receive more engagement than negative (Mann-Whitney U, one-sided)
- **H4:** Engagement differs across platforms (Kruskal-Wallis)
- **H5:** Sentiment varies by geography (Chi-Square on top 10 countries)
- **H6:** Text length correlates with engagement (Spearman rank correlation)
- **H7:** Engagement normality check (Shapiro-Wilk — justifies non-parametric test choices)

### Week 8 — Final Model Training & Interpretation
- Tuned Random Forest classifier with GridSearchCV
- Built engagement prediction models (Linear Regression, Ridge, Random Forest, Gradient Boosting)
- Actual vs Predicted and Residual plots for best regression model
- Feature importance analysis for engagement prediction
- Documented model limitations and future improvement opportunities

### Week 9 — Final Presentation
- Methodology summary table
- Key results and insights across all analysis phases
- Conclusions and actionable recommendations

## Setup

```bash
pip install -r requirements.txt
jupyter notebook Sentiment_Analysis_Social_Media.ipynb
```

## Key Findings

- Positive sentiments dominate the dataset across all platforms and time periods
- Likes and Retweets are nearly perfectly correlated (ρ ≈ 0.999)
- Platform-specific behavior exists in sentiment composition and engagement levels
- Certain hashtags consistently drive higher engagement
- Regional differences in sentiment and platform preference are statistically significant
- Tree-based models (Random Forest, Gradient Boosting) outperform linear models for both classification and regression
- Text length and hashtag count have varying effects on engagement depending on sentiment
