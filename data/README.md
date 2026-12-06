# Data

The raw data is not included in this repository. Download it from Kaggle:

**[Stress Detection from Social Media Articles](https://www.kaggle.com/datasets/mexwell/stress-detection-from-social-media-articles)** (Rastogi, Liu & Cambria, 2022)

Place these two files in this folder:

```
data/
├── Reddit_Combi.xlsx        # Reddit posts (title + body), column Body_Title
└── Twitter_Non-Advert.xlsx  # tweets with advertising content filtered out, column text
```

Both files have a `label` column: 1 = stress, 0 = non-stress. Labels describe dataset-defined content, not clinical diagnoses.
