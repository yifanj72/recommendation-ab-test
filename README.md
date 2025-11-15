# 🧠 Recommendation Ranking A/B Experiment

### *Evaluating a Personalized Recommendation Algorithm Using Public User--Item Interaction Data*

**Python • Experimentation • Causal Inference • Recommender Systems •
A/B Testing • Product Data Science**

------------------------------------------------------------------------

# 📌 Overview

This project simulates a **real product A/B experiment** that evaluates
a new **personalized recommendation ranking algorithm** using the public
**MovieLens 100k** dataset.

The experiment measures whether introducing a personalized ranking model
leads to improvements in:

-   **CTR (Click-Through Rate)**
-   **Conversion Rate**
-   **User Engagement Score**
-   **Novelty & diversity of recommendations**
-   **Segment-level heterogeneous treatment effects**

The full pipeline mirrors real experimentation workflows used at
companies like **DoorDash, Notion, Amazon, Airbnb, and Meta**.

------------------------------------------------------------------------

# 🎯 Project Goals

### ✔ Build two ranking strategies:

1.  **Baseline (Control)** --- Popularity-based ranking
2.  **Personalized (Treatment)** --- Collaborative-filtering ranking
    using user--item interactions

### ✔ Simulate an A/B test:

-   Random 50/50 traffic bucketing
-   Generate top-N recommendations
-   Simulate click and conversion behavior

### ✔ Evaluate experiment outcomes:

-   CTR & conversion lift
-   Bootstrap confidence intervals
-   Heterogeneous effects
-   Guardrail metrics
-   Optional variance reduction (CUPED)

### ✔ Experiment design analysis:

-   Power analysis
-   MDE calculation
-   Traffic allocation

------------------------------------------------------------------------

# 📂 Repository Structure

    recommendation-ab-test/
    ├── README.md
    ├── data/
    │   └── movielens_100k.csv
    ├── notebooks/
    │   ├── 01_data_cleaning.ipynb
    │   ├── 02_baseline_recommender.ipynb
    │   ├── 03_personalized_recommender.ipynb
    │   ├── 04_experiment_simulation.ipynb
    │   ├── 05_ab_test_analysis.ipynb
    ├── src/
    │   ├── recommenders.py
    │   ├── ab_test.py
    │   ├── metrics.py
    │   ├── power_analysis.py
    │   └── utils.py
    └── results/
        ├── experiment_summary.csv
        └── plots/

------------------------------------------------------------------------

# 📊 Example Results (Illustrative)

  Metric             Control   Treatment   Lift
  ------------------ --------- ----------- ------------
  CTR                8.9%      10.7%       **+20.2%**
  Conversion         3.1%      3.8%        **+22.6%**
  Engagement Score   3.58      3.92        **+9.5%**

------------------------------------------------------------------------

# 🚀 How to Run

### Install dependencies

    pip install -r requirements.txt

### Run notebooks in order:

1.  01_data_cleaning\
2.  02_baseline_recommender\
3.  03_personalized_recommender\
4.  04_experiment_simulation\
5.  05_ab_test_analysis

------------------------------------------------------------------------

# 🧑‍💻 Author

**Yifan Jiang**\
Product & Experimentation Data Scientist\
New York, NY
