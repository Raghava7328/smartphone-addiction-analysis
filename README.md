# smartphone-addiction-analysis
# 📱 Smartphone Usage and Addiction Analysis

## 📌 Project Overview
This project explores patterns in smartphone usage and their relationship with addiction levels using data analysis, statistical testing, and machine learning techniques. The goal is to understand behavioral trends and build predictive models that can identify smartphone addiction based on user activity.

The project combines **Exploratory Data Analysis (EDA)**, **inferential statistics**, and **machine learning models** to provide both descriptive and predictive insights.

---

## 📊 Dataset Information
- **Source:** Kaggle – Smartphone Usage and Addiction Analysis Dataset  
- **Size:** 7,500 rows × 16 features  
- **Type:** Mixed (numerical + categorical)  
- **Target Variable:** `addicted_label` (Binary classification: Addicted / Not Addicted)

### Key Features:
- Daily screen time (hours)
- Social media usage
- Gaming hours
- Sleep duration
- Stress level
- Notifications per day
- App opens per day
- Weekend screen time
- Addiction level (categorical)

---

## ⚙️ Tools & Technologies
- Python 🐍
- Pandas & NumPy (Data Processing)
- Matplotlib & Seaborn (Visualization)
- Plotly (Interactive Visuals)
- SciPy (Statistical Testing)
- Scikit-learn (Machine Learning)

---

## 🧹 Data Preprocessing
- Checked and handled missing values
- Verified data types
- Removed irrelevant columns (`user_id`, `transaction_id`)
- Created new engineered features:
  - Screen time categories
  - Sleep categories
  - Weekend screen time increase
- One-hot encoding for categorical variables
- Train-test split (80:20)

---

## 📊 Exploratory Data Analysis (EDA)

### Key Analyses:
- Distribution of addiction levels
- Daily screen time patterns
- Screen time vs addiction level
- Social media, gaming, and work/study usage comparison
- Sleep patterns across addiction groups
- Stress level distribution
- Notifications vs app usage behavior
- Correlation heatmap

### Key Insights:
- Most users fall under **moderate to severe addiction**
- Higher screen time strongly correlates with addiction level
- Social media usage is a stronger predictor than gaming or work/study activity
- Sleep duration is slightly lower among addicted users
- Stress level shows weak/no direct relationship with addiction

---

## 📈 Statistical Analysis

### 1. ANOVA Test
- **Purpose:** Compare screen time across addiction levels  
- **Result:** Significant difference found (p < 0.001)  
- **Conclusion:** Screen time varies significantly with addiction severity

### 2. Chi-Square Test
- **Purpose:** Stress level vs addiction level  
- **Result:** No significant association (p > 0.05)  
- **Conclusion:** Stress is not strongly linked in this dataset

### 3. T-Test
- **Purpose:** Sleep duration (addicted vs non-addicted users)  
- **Result:** Significant difference (p < 0.05)  
- **Conclusion:** Addicted users sleep slightly less

---

## 🤖 Machine Learning Models

### Models Used:
- Logistic Regression (Baseline Model)
- Random Forest Classifier (Advanced Model)

### Model Performance:

| Model               | Accuracy | ROC-AUC |
|--------------------|----------|---------|
| Logistic Regression | 89.40%   | 95.37%  |
| Random Forest       | 94.07%   | 98.91%  |

### Key Results:
- Random Forest performed best
- Strong predictive power from behavioral features
- Minimal importance from demographic variables

---

## 🔑 Feature Importance (Random Forest)
Top predictors of smartphone addiction:
1. Daily screen time (~36%)
2. Social media usage (~34%)
3. Weekend screen time (~25%)
4. Sleep hours (low impact)
5. Notifications (moderate impact)

---

## 📌 Key Findings
- Screen time is the strongest predictor of smartphone addiction
- Social media usage significantly drives addictive behavior
- Sleep is slightly affected by addiction levels
- Stress does not show strong statistical correlation
- Behavioral features outperform demographic features in prediction

---

## ⚖️ Ethical Considerations
- Dataset is anonymized and publicly available
- No personal identifiers were used in analysis
- Model predictions should NOT be used for diagnosis
- Bias and fairness must be considered in real-world applications

---

## 🚀 Future Improvements
- Use deep learning models (Neural Networks, XGBoost)
- Use real-world longitudinal datasets
- Build a dashboard (Streamlit / Power BI)
- Add real-time prediction system
- Improve fairness and bias analysis

---

## 📁 Project Structure
Smartphone_Addiction_Project/
│
├── data/
├── notebooks/
├── code/
├── images/
├── README.md
└── requirements.txt

## 👨‍💻 Author
**Raghava Krishna**  
MSc Data Science Student – UK  
Passionate about Data Science, Machine Learning, and Behavioral Analytics

---

## ⭐ If you like this project
Feel free to star ⭐ the repository and connect on LinkedIn!
