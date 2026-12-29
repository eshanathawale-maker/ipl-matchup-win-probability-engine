# ipl-matchup-win-probability-engine
An end-to-end cricket analytics project using ball-by-ball IPL data to analyse batter-bowler matchups, compare performance across match phases, and estimate the probability of a chasing team winning from historical match situations.
# IPL Matchup & Win Probability Engine

An end-to-end cricket analytics project using ball-by-ball IPL data to analyse batter-bowler matchups, compare performance across match phases, and estimate the probability of a chasing team winning from historical match situations.

## Project Overview

Cricket matches are shaped by individual matchups and changing match situations. A batter's performance against a particular bowler can vary across the Powerplay, Middle Overs, and Death Overs. Similarly, a team's chances of winning during a chase depend on factors such as runs required, wickets remaining, and balls left.

This project uses historical IPL ball-by-ball data to explore these patterns and build a machine learning-based win probability model.

## Objectives

- Analyse batter vs bowler matchups across IPL matches.
- Compare matchup performance across different innings phases.
- Calculate strike rate and runs per delivery.
- Compare matchup scoring rates against phase-level baselines.
- Build a model to estimate the chasing team's win probability using historical match states.
- Evaluate the model using appropriate classification metrics.

## Tools & Technologies

- **Python** – Core programming and analysis
- **Pandas & NumPy** – Data cleaning and manipulation
- **Matplotlib / Seaborn** – Data visualisation
- **Scikit-learn** – Machine learning and model evaluation
- **DuckDB / SQL concepts** – Structured analytical workflows
- **Cricsheet** – Historical ball-by-ball IPL data
- **Google Colab** – Development environment

## Dataset

The project uses historical IPL ball-by-ball data sourced from [Cricsheet](https://cricsheet.org/downloads/).

The data is processed to extract information such as:

- Match and innings details
- Batter and bowler names
- Runs scored and extras
- Legal deliveries
- Wickets
- Match outcomes and chase situations

**Note:** The analysis is based on the available historical dataset. It does not include comprehensive pitch conditions, weather, player availability, or real-time match information.

## Project Workflow

### 1. Data Collection & Processing
- Load historical IPL JSON match files.
- Parse ball-by-ball information.
- Structure deliveries into an analytical dataset.
- Extract relevant match, player, innings, and scoring information.

### 2. Batter-Bowler Matchup Analysis
- Aggregate batter performance against individual bowlers.
- Calculate runs, deliveries, and strike rates.
- Identify matchups with sufficient delivery counts.
- Compare performances across different match phases.

### 3. Match Phase Analysis

Deliveries are grouped into three phases:

| Phase | Overs |
|---|---|
| Powerplay | 1–6 |
| Middle Overs | 7–15 |
| Death Overs | 16–20 |

Matchup scoring rates are compared with the corresponding phase-level baseline to understand relative performance.

### 4. Win Probability Modelling

A Logistic Regression model is trained using historical second-innings chase situations.

Features include:
- Runs required
- Wickets lost
- Balls remaining
- Target score
- Runs already scored
- Current run rate
- Required run rate

The model estimates the probability that the chasing team wins from a given match state.

### 5. Model Evaluation

The model is evaluated using:
- Accuracy
- ROC-AUC
- Log Loss
- Brier Score
- Classification Report

Match-level grouping is used when splitting the data to reduce the risk of deliveries from the same match appearing in both training and testing sets.

## Repository Structure

```text
ipl-matchup-win-probability-engine/
│
├── IPL_Matchup_and_Win_Probability_Engine.ipynb
│
├── outputs/
│   ├── batter_bowler_phase_matchups.csv
│   ├── qualified_matchups_20plus_deliveries.csv
│   ├── chase_states.csv
│   └── ball_by_ball.csv
│
├── README.md
└── .gitignore
```

*The output filenames above reflect the expected notebook exports. Keep only files that are actually present in your downloaded output ZIP.*

## Key Deliverables

- Processed IPL ball-by-ball dataset
- Batter-bowler matchup analysis
- Phase-wise performance comparisons
- Qualified matchup dataset
- Historical chase-state dataset
- Trained win probability model
- Model evaluation metrics

## Limitations & Future Improvements

This project is an analytical and predictive exploration, not a broadcast-grade live prediction system.

Potential improvements include:

- Incorporating venue and pitch-related information.
- Adding team strength and player-specific features.
- Testing advanced models such as Random Forest and Gradient Boosting.
- Performing chronological validation on later IPL seasons.
- Improving probability calibration.
- Building an interactive dashboard for exploring matchups and win probabilities.

## How to Run

1. Open the notebook in Google Colab.
2. Download the IPL JSON dataset from [Cricsheet](https://cricsheet.org/downloads/).
3. Run the notebook cells in sequence.
4. Explore the generated matchup tables and model evaluation results.
5. Download the exported CSV files for further analysis.

## Project Takeaway

This project combines descriptive cricket analytics with machine learning to investigate two important questions:

1. How do individual batter-bowler matchups change across different phases of a T20 innings?
2. How can historical match situations help estimate a chasing team's chances of winning?

The goal is to demonstrate how ball-by-ball cricket data can be transformed into meaningful analytical insights and predictive features.

---

**Author:** Eshan Athawale  
**Domain:** Cricket Analytics | Sports Analytics | Machine Learning
