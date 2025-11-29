# Time series–based ranking of stocks using survival models and learning-to-rank

This project builds a modular framework for forecasting and ranking short-term stock returns using time series features, survival analysis, and learning-to-rank techniques.

---

## Objectives

- Explore short-term and long-term stock behavior using existing and created features.
- Run basic EDA to understand patterns in returns and event timing across tickers.
- Try different survival models to predict when significant return events might happen.
- Use metrics like Concordance Index and Brier Score to evaluate model performance.
- Build a ranking model to sort stocks by expected daily gain.

---

## Modeling Approach

- Time series features: volatility, lagged returns, and event timing
- Time-series prediction model: SARIMA
- Survival models: CoxPH, Random Survival Forest (RSF), Gradient Boosting Survival Analysis (GBSA)
- Ranking model: LightGBM with relevance labels
- Evaluation metrics: Concordance Index, Brier Score, NDCG@3/5, Precision@3

---

## Key Results

### Survival Model Performance (at 30-day horizon)
| Model | Concordance | Brier Score |
|-------|-------------|-------------|
| CoxPH | 0.85+       | Low         |
| RSF   | Strong fit  | Low         |
| GBSA  | Competitive | Moderate    |

### Ranking Evaluation
- **NDCG@3**: 0.6299  
- **NDCG@5**: 0.8057  
- **Precision@3**: 0.6688

---

## Final Ranking Snapshot

Based on predicted relevance scores from the LightGBM model:
AAPL: -1.6520 
GOOGL: -5.2989 
META: -5.8209 
MSFT: -6.8312 
AMZN: -6.8386

---

## Future Improvements

- Expanding Feature Set
- Model Ensembling
- Explainability Tools: Adding SHAP or permutation importance
- Ticker-Specific Tuning

---

## Contact

zmetsulevich@gmail.com