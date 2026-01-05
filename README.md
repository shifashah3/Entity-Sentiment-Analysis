# Entity-Sentiment-Analysis

## Project Overview

This project focuses on **entity-level sentiment analysis** of Twitter data, identifying sentiments associated with specific entities mentioned in tweets. Unlike traditional sentiment analysis, which predicts the overall tone of a tweet, entity-level analysis captures **positive, negative, neutral, or irrelevant opinions about individual entities**, enabling more granular insights for brand monitoring, public opinion tracking, and social media analytics.

We implemented and compared three models for this task:

### Models and Performance

1. **Logistic Regression (Baseline)**

   * Uses TF-IDF vectorization for feature extraction.
   * **Accuracy:** 0.673
   * **Per-class performance:**

     * Irrelevant: F1 = 0.62
     * Negative: F1 = 0.72
     * Neutral: F1 = 0.64
     * Positive: F1 = 0.69

2. **BiLSTM (Deep Learning)**

   * Captures sequential and contextual dependencies in tweets using pre-trained embeddings.
   * **Accuracy:** 0.84
   * **Per-class F1-scores:**

     * Irrelevant: 0.81
     * Negative: 0.86
     * Neutral: 0.83
     * Positive: 0.83

3. **BERTweet (Transformer-Based)**

   * Fine-tuned transformer model optimized for Twitter text.
   * **Accuracy:** 0.904
   * **Weighted Precision / Recall / F1-score:** 0.904

**Summary:** Transformer-based models like BERTweet significantly outperform traditional and LSTM-based approaches in understanding nuanced, context-dependent language in tweets, making them highly effective for entity-level sentiment classification.

#### Datasets used:
**[Twitter Sentiment Analysis](https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis)**
