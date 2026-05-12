# Position Salary Prediction: Talent Analytics & HR 📊🤝

## 📌 Project Overview
This project applies Polynomial Regression to model the non-linear relationship between organizational hierarchy levels and executive compensation. Designed from a Human Resources and Talent Analytics perspective, this model serves as a "Truth-in-Hiring" tool to mathematically validate salary expectations for prospective hires, ensuring fair market offers while protecting the company's payroll budget.

## 📊 Dataset Description
The dataset maps corporate job titles to their corresponding hierarchical levels and standard salaries.
* **Target Variable (Dependent):** `Salary` (in USD)
* **Feature (Independent):** `Level` (Organizational hierarchy rank, from 1 to 10)

## 🛠️ Tech Stack
* **Language:** Python
* **Data Manipulation:** `pandas`, `numpy`
* **Machine Learning:** `scikit-learn` (Linear Regression, Polynomial Features)
* **Data Visualization:** `matplotlib`, `seaborn`

## 🧠 Methodology & Iterative Modeling
A core component of this analysis was demonstrating why standard linear models fail when applied to complex corporate data.

1. **Exploratory Data Analysis (EDA):** Visualized the data to reveal that salaries do not scale linearly. Instead, compensation remains relatively flat through junior/mid-levels and spikes exponentially at the executive and partner levels.
2. **Model 1 (Baseline Linear Regression):** Attempted to fit a standard straight line to the data. 
   * *Equation:* `Salary = -195,333.33 + (80,878.79 × Level)`
   * *Result:* The model severely underperformed (R² = 0.67), failing to map the curve and massively overestimating mid-level salaries.
3. **Model 2 (Polynomial Regression):** Engineered polynomial features to allow the regression line to mathematically "bend" with the true data distribution, successfully capturing the exponential spikes associated with C-suite promotions.

## 📈 Key Results & The "6.5 Scenario"
To validate the model, we tested a real-world HR scenario: A candidate transitioning between Level 6 and Level 7 (a **Level 6.5**) requests a starting salary of $160,000. 

* **Linear Regression Prediction:** `$330,378.79` *(Massive Overestimation - Would cost the company an unnecessary $170k)*
* **Polynomial Regression Prediction:** `$158,862.45` *(Highly Accurate - Validates the candidate's request as honest and market-aligned)*

**Final Model Performance:**
* The Polynomial Regression model achieved a near-perfect fit with an **R-Squared (R²) of 0.9974**.

## 💼 Business Impact & HR Strategy
* **Offer Optimization:** Prevents severe over-payment for mid-level transitions while ensuring highly competitive, mathematically fair offers.
* **Claim Validation:** Allows talent acquisition teams to instantly verify if a prospective executive's previous salary claim aligns with standard industry progression.
* **Algorithmic Fairness:** Replaces guesswork and gut-feeling in negotiations with objective, data-backed compensation bands.

