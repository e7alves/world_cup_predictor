![Python](https://img.shields.io/badge/Python-3.10-blue) ![License](https://img.shields.io/badge/License-MIT-green)

<img src="./img/fifa_wc.png" width="400" alt="Dashboard">

# FIFA World Cup Predictor

A Machine Learning project for predicting and simulating FIFA World Cups using supervised learning models and Monte Carlo simulation.

The goal is to estimate match outcome probabilities between national teams and use these probabilities to simulate complete tournaments, enabling both retrospective evaluation of past FIFA World Cup editions and forecasting of future tournaments.

The following were used as main features: EA Sports FIFA game ratings, ELO ratings, and the FIFA ranking.

# Historical Performance

The final model was selected through a two-stage evaluation process:

1. **Leave-One-World-Cup-Out Cross Validation**
2. **Tournament-Level Monte Carlo Evaluation**

The objective is not only to predict individual matches accurately, but also to generate realistic tournament outcomes.

## Historical Results

Historic results produced by the selected model XGBoost:

| World Cup | Actual Champion | Predicted Champion | Champion Probability |
| --------- | --------------- |--------------------|----------------------|
| 2006      | Italy           | 🥈 France           | 4.94%                |
| 2010      | Spain           | ✅ Spain            | 33.71%               |
| 2014      | Germany         | ✅ Germany          | 19.84%               |
| 2018      | France          | Brazil             | 24.38%               |
| 2022      | Argentina       | ✅ Argentina        | 20.17%               |

Metrics:

| Metric                               | Value |
|--------------------------------------|-------|
| Average Log Loss                     | 1.961 |
| Tournament Loss                      | 1.938 |
| 🏆 Champions Correctly Predicted     | 3 / 5 |
|4️⃣  Real Champion in Top 4 Favorites | 4 / 5 |


---

# FIFA World Cup 2026 Forecast

## Main Forecast

After training on all completed World Cups and running Monte Carlo simulations, the project generates estimated probabilities for every team participating in the 2026 FIFA World Cup.

Forecast:

|                                                         | Team      | Title Probability  |
|---------------------------------------------------------|-----------| -------------------|
|<img src="./img/spain.png" width="40" alt="Dashboard">   | Spain     | 24.82%             |
|<img src="./img/france.png" width="40" alt="Dashboard">  | France    | 19.67%             |
|<img src="./img/england.png" width="40" alt="Dashboard"> | England   | 14.13%             |
|<img src="./img/portugal.png" width="40" alt="Dashboard">| Portugal  | 12.07%             |


The probabilities are obtained by running one million tournament simulations using FIFA's new 48-team format, including group-stage qualification of the best third-placed teams and the Round of 32.

---

## Simulation Methodology

For each tournament simulation:

1. Group-stage matches are simulated from model-predicted probabilities.
2. Group standings are calculated.
3. Knockout brackets are generated according to FIFA rules.
4. Every knockout match is simulated.
5. The champion is recorded.

This process is repeated thousands or millions of times.

```text
Train Model
      ↓
Predict Match Probabilities
      ↓
Simulate World Cup
      ↓
Record Champion
      ↓
Repeat N Times
      ↓
Estimate Probabilities
```

---


## Supported Models

The following models are evaluated:

- **Logistic Regression**
- **Random Forest**
- **XGBoost**
- **LightGBM**
- **CatBoost**

The **XGBoost** model presented the best results after the evaluation process and was selected to predict the outcomes of the 2026 World Cup.

---


## Reproducing the 2026 Forecast

Example:

```bash
python -m scripts.run_wc_2026 1000000 42
```

Where:

* `1000000` = Monte Carlo iterations
* `42` = random seed

Results are exported as CSV files containing probabilities for:

* Champion
* Finalist
* Semifinalist
* Quarterfinalist
* Round of 16
* Round of 32

Allowing further analysis and visualization.

---

## Disclaimer

This project is intended for research and educational purposes.
