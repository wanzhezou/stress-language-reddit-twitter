# Stress Language on Reddit vs. Twitter

**How do people talk about stress on different social media platforms, and what does that mean for NLP stress detection?**

On Reddit, stress sounds personal: *I, feel, want, can't*. On Twitter, it sounds public: *people, pandemic, mental health*. A few emotional and health-related cues show up on both platforms, but most of the word-level stress signal does not carry over (r = 0.37). This matters for anyone building a stress detector: a model trained on one platform learns how *that* platform talks about stress.

> Group project for **Columbia University GR5067: Natural Language Processing for the Social Sciences** (Fall 2026).
> Team: Xiang Lei, Jianan Zhang, Wanzhe Zou, Evelyn Huang.
> **This repository contains my part: the project pipeline design and the RQ1 linguistic pattern analysis.** Teammates built the stress detection models and the cross-platform transfer tests.

---

## Research question

> How do linguistic patterns associated with stress differ between Reddit and Twitter, and what do these differences mean for NLP-based stress detection?

## Data

[Stress Detection from Social Media Articles](https://www.kaggle.com/datasets/mexwell/stress-detection-from-social-media-articles) (Rastogi, Liu & Cambria, 2022)

| Platform | File | Stress | Non-stress | Median length |
|---|---|---:|---:|---:|
| Reddit | `Reddit_Combi.xlsx` (title + body) | 2,745 | 378 | ~120 words |
| Twitter | `Twitter_Non-Advert.xlsx` | 1,207 | 760 | ~25 words |

Counts are after removing empty and duplicate posts. Labels describe dataset-defined content (1 = stress, 0 = non-stress), **not clinical diagnoses**. The data is not included in this repo; see [`data/README.md`](data/README.md).

## Methods

**1. Measure.** For every post, I computed the rate per 1,000 words of 16 word categories:
- 5 hand-built function-word categories: first-person singular (*I, me, my*), first-person plural, second person, negation, and absolutist words (*always, totally*; Al-Mosaiwi & Johnstone, 2018)
- 11 psychological and topical categories from [Empath](https://github.com/Ejhfast/empath-client) (Fast et al., 2016), a free alternative to LIWC: negative emotion, nervousness, sadness, anger, positive emotion, work, school, money, family, health, sleep

**2. Compare within each platform.** Reddit posts are about 5× longer than tweets, so raw rates can't be compared across platforms. Instead, I compared stress vs. non-stress posts *within* each platform using **Cohen's d** with **1,000-sample bootstrap 95% confidence intervals**.

**3. Find distinctive words.** I used **Fightin' Words** (Monroe, Colaresi & Quinn, 2008): a log-odds ratio with an informative Dirichlet prior, which down-weights very rare and very common words. Words with |z| > 1.96 count as significant. Correlating each word's z-score across the two platforms shows how much of the stress vocabulary is shared.

## Key findings

### 1. Emotion and health cues are shared; self-focus is Reddit-only

![Stress markers by platform](figures/fig1_stress_markers.png)

- **Both platforms:** health words (d ≈ 0.5 on each), nervousness, sadness and negative emotion rise in stress posts, and positive emotion falls.
- **Reddit only:** stress posts use more *I / me / my* (d = 0.34), more negation (d = 0.59) and more absolutist words (d = 0.19).
- **Twitter:** no self-focus signal at all (*I / me / my* d ≈ 0, CI includes 0).

### 2. Reddit stress is personal; Twitter stress is public

![Distinctive words](figures/fig2_distinctive_words.png)

| | Top stress words |
|---|---|
| **Reddit** | don't, I, stress, I'm, want, depression, feel, can't, stressed, anymore, help |
| **Twitter** | mentalhealth, stress, depression, covid, mental, tired, anxiety, people, pandemic |

### 3. Only part of the stress vocabulary travels across platforms

![Shared vs platform-specific words](figures/fig3_shared_vs_specific.png)

Across 565 words common to both platforms, the word-level stress signal correlates at only **r = 0.37**.
- **Shared core:** stress, depression, anxiety, tired, mental, pain
- **Reddit-only:** I, feel, want, stressed, cope
- **Twitter-only:** people, children, young, pandemic, research, impact

A simple check shows why: **98% of Reddit stress posts use I/me/my, but only 6% of Twitter stress posts do.** Reddit stress posts are mostly personal disclosures; Twitter "stress" tweets are mostly posts *about* stress (news, awareness campaigns, research).

### What this means for stress detection

If the cues a model relies on differ by platform, a detector trained on one platform should lose accuracy on the other. My teammates' transfer experiments found exactly that. The broader lesson is to always ask *what* a model learned, not just how well it scores.

## Limitations

- Platform and dataset effects are mixed together (subreddits vs. hashtags were collected differently).
- Labels are machine-generated, not clinical, and some seed words used for labeling remain in the text.
- English only, pandemic-era data.
- Reddit is heavily imbalanced (88% stress), so non-stress estimates on Reddit are less precise.

## Repository structure

```
stress-language-reddit-twitter/
├── rq1_linguistic_analysis.ipynb   # full analysis, with outputs
├── figures/                        # the three figures above
├── data/README.md                  # how to download the data
├── results/                        # CSV tables, created when the notebook runs
└── requirements.txt
```

## How to run

```bash
pip install -r requirements.txt
# download the two .xlsx files into data/ (see data/README.md)
jupyter notebook rq1_linguistic_analysis.ipynb
```

Then *Run all*. On Google Colab, run `!pip install empath adjustText` first and upload the data files into a `data/` folder.

## Tools

Python · pandas · NumPy · scikit-learn · Empath · matplotlib · adjustText

## References

- Al-Mosaiwi, M., & Johnstone, T. (2018). In an absolute state: Elevated use of absolutist words is a marker specific to anxiety, depression, and suicidal ideation. *Clinical Psychological Science*, 6(4), 529–542.
- Fast, E., Chen, B., & Bernstein, M. S. (2016). Empath: Understanding topic signals in large-scale text. *Proceedings of CHI 2016*.
- Monroe, B. L., Colaresi, M. P., & Quinn, K. M. (2008). Fightin' words: Lexical feature selection and evaluation for identifying the content of political conflict. *Political Analysis*, 16(4), 372–403.
- Rastogi, A., Liu, Q., & Cambria, E. (2022). Stress detection from social media articles: New dataset benchmark and analytical study. https://sentic.net/stress-detection-from-social-media.pdf
- Turcan, E., & McKeown, K. (2019). Dreaddit: A Reddit dataset for stress analysis in social media. *Proceedings of LOUHI 2019*.
