# NBA Injury Risk Analysis

**How well can historical player data distinguish recorded injury outcomes?** Our UC Davis team compared logistic regression, random forest and XGBoost in R.

[Results](#key-findings) · [Analysis files](#repository-contents) · [Team](#team) · [Limitations](#limitations)

Random forest performed best in our evaluation: **88.3% accuracy and 0.9559 ROC-AUC**. We did not establish how well this would predict injuries in a future season.

## Project overview

NBA injuries affect player availability, team performance, and long-term roster planning. This project combined historical injury reports, player characteristics, and movement data to investigate:

* How NBA injury patterns have changed over time
* Which body regions experience the most reported injuries
* Which player and workload characteristics are associated with injury risk
* How effectively statistical and machine-learning models can classify injury risk

## Data

The analysis combined three primary datasets:

* NBA injury reports from 1951 to 2023
* NBA player biographical information from 2013 to 2023
* Player movement and running-distance data

After cleaning and integration, the modelling dataset contained more than 11,000 player-season observations and 26 features.

### Data sources

* [NBA Player Bios](https://www.nba.com/stats/players/bio) from NBA Stats
* [Downloadable NBA Injury Datasets](https://statsurge.substack.com/p/downloadable-nba-injury-datasets) from Statsurge
* [NBA Injury Stats, 1951–2023](https://www.kaggle.com/datasets/loganlauton/nba-injury-stats-1951-2023) from Kaggle

## Methodology

The project workflow included:

1. Cleaning and standardising player, injury, and movement records
2. Merging datasets across player names and seasons
3. Conducting exploratory analysis of injury frequency, timing, and location
4. Engineering player and workload-related features
5. Addressing class imbalance during model development
6. Comparing Logistic Regression, Random Forest, and XGBoost
7. Evaluating performance using accuracy, sensitivity, specificity, and ROC-AUC

## Key findings

* Approximately 78% of specifically identified injuries affected the lower body.
* Injury reporting increased considerably across the historical period, although changes in league practices and data availability must be considered.
* Random Forest produced the strongest classification performance among the evaluated models.

| Metric      | Random Forest result |
| ----------- | -------------------: |
| Accuracy    |                88.3% |
| ROC-AUC     |               0.9559 |
| Sensitivity |                93.1% |
| Specificity |                79.4% |

## Technology

* R
* tidyverse
* ggplot2
* caret
* randomForest
* XGBoost
* pROC
* R Markdown

## Repository contents

| File                                       | Description                                                                       |
| ------------------------------------------ | --------------------------------------------------------------------------------- |
| `NBA injury analysis r.Rmd`                | Exploratory analysis of historical injury frequency, location, players, and teams |
| `predictionoriginal.Rmd`                   | Data preparation, feature engineering, modelling, and evaluation                  |
| `merged.csv`                               | Integrated modelling dataset                                                      |
| `NBA Player Injury Stats(1951 - 2023).csv` | Historical injury records                                                         |
| `nba_bios_2013-2023.csv`                   | Player biographical data                                                          |

## Team

This project was completed for STA 141A at the University of California, Davis by:

* Yuvraj Riyar
* Sadia Fathima
* Ben Faigon
* Robert Zhu
* Yongxin Du

This repository is a fork of the original collaborative repository and preserves its project history. Findings and model results are presented as team outcomes.

## Limitations

* Historical injury reporting is not equally complete across every NBA season.
* Injured-list placement does not always represent a newly sustained injury.
* Player-name matching can introduce errors when integrating independent datasets.
* The analysis identifies statistical associations and does not establish causality.
* Some R Markdown files currently contain local file paths that must be converted to project-relative paths for complete reproducibility.

## Future improvements

* Replace local file paths with a reproducible project structure
* Create a consolidated data-cleaning pipeline
* Add time-aware model validation
* Investigate calibration and threshold selection
* Evaluate injury severity and expected time missed
* Create an interactive injury-trends dashboard

## Original repository

[View the original team repository](https://github.com/sluggysadi/STA-141A-NBA-INJURIES)
