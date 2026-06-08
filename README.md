💧 Water Quality Prediction & Classification
A machine learning project that predicts water pollutant levels and classifies water quality as safe or unsafe using real-world environmental and socioeconomic data.

📌 Project Overview
This project performs two tasks:

Regression — Predict the mean pollutant concentration (resultMeanValue) in water bodies
Classification — Label water quality as Safe (1) or Unsafe (0) using a median threshold

Five classifiers are trained and compared, with an interactive geographic map built to visualize results.

📂 Dataset

File: waterPollution.csv
Features include: Population density, GDP, literacy rate, waste composition, tourism metrics, marine protected areas, and more
Target (Regression): resultMeanValue — mean concentration of a water pollutant
Target (Classification): Binary label derived from median threshold of resultMeanValue


🛠️ Tech Stack
Category                 Tools
Language                 Python
Data Processing          Pandas, NumPy
Visualization            Matplotlib, Seaborn, Folium
Machine Learning         Scikit-learn
Class Balancing          Imbalanced-learn (SMOTE)

⚙️ Methodology
Part 1 — Regression

Dropped irrelevant identifier columns
Filled missing values with column means
Trained LinearRegression to predict pollutant levels
Evaluated with MAE, MSE, RMSE, and R² Score

Part 2 — Classification

Created binary Water_Quality label using median split
Applied StandardScaler for feature normalization
Used SMOTE to handle class imbalance
Trained 5 classifiers and evaluated each with Accuracy, Precision, Recall, F1-Score, and Confusion Matrix

Exploratory Data Analysis

Distribution histograms for all features
Correlation heatmap (Seaborn)
Boxplots and pairplots
Class distribution bar chart
Interactive geographic map (Folium)


📊 Model Results
Model                     Accuracy            Precision            Recall                F1-Score
Logistic Regression       55.2%               0.543                0.627                 0.582
SVM                       55.5%               0.545                0.632                 0.585
Decision Tree             56.2%               0.554                0.611                 0.581
Random Forest             56.8%               0.548                0.749                 0.633
Naive Bayes               54.6%               0.540                0.590                 0.563

🏆 Random Forest achieved the best overall F1-Score of 0.633

Regression Results (Linear Regression):

MAE: 49.14
RMSE: 106.51
R² Score: 0.004 (low due to high feature noise — a known limitation)


🗺️ Geographic Visualization
An interactive HTML map (water_quality_map.html) is generated using Folium, marking water quality (🟢 Safe / 🔴 Unsafe) at sample locations.

📁 Project Structure
water-quality-prediction/
│
├── waterPollution.csv          # Dataset
├── water_quality_analysis.ipynb  # Main notebook
├── water_quality_map.html      # Interactive Folium map
└── README.md

🚀 How to Run
bash# Clone the repo
git clone https://github.com/chhavi-saini/water-quality-prediction.git
cd water-quality-prediction

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn imbalanced-learn folium

# Run the notebook
jupyter notebook water_quality_analysis.ipynb

🔍 Key Learnings

Handling class imbalance using SMOTE significantly improves model fairness
Tree-based models like Random Forest tend to perform better on noisy, multi-feature datasets
Geographic visualization adds real-world interpretability to ML outputs
Low R² in regression signals that raw pollutant levels are hard to predict from indirect socioeconomic proxies — a valuable insight for feature engineering

