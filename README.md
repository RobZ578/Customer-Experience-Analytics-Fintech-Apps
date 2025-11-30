# Customer-Experience-Analytics-Fintech-Apps

A multi-stage analytics project focused on understanding customer experience, sentiment, and feature-related pain points for three major Ethiopian fintech/banking apps: **CBE**, **BOA**, and **Dashen Bank**.

The project includes data collection, preprocessing, exploratory analysis, sentiment modeling, topic extraction, and dashboard/report development.

---

# 📌 Task 1 – Data Collection & Preprocessing

## **Objective**
Collect customer reviews from Google Play and preprocess them into a clean, analysis-ready dataset.

## **Steps**

### **1. Web Scraping**
- Used **google-play-scraper** Python library.
- Collected **400+ reviews per bank**, totaling **~1,800 reviews**.
- Extracted fields:
  - review text
  - rating
  - date
  - reviewer name
  - thumbs up
  - app version
  - bank name
  - source
- Saved raw data to:  
  **`data/raw/`**

### **2. Preprocessing**
Performed via `src/preprocessing.py`:

- Removed duplicates (based on `review_id` + text).
- Cleaned missing `rating`, `review_text`, `bank_name`.
- Normalized all dates to **YYYY-MM-DD**.
- Saved cleaned data to:  
  **`data/cleaned/`**

## **Deliverables**
- Raw: `cbe_raw.csv`, `boa_raw.csv`, `dashen_raw.csv`, `all_reviews.csv`
- Cleaned: `cbe_cleaned.csv`, `boa_cleaned.csv`, `dashen_cleaned.csv`, `all_reviews.csv`
- Script: `src/preprocessing.py`

## **KPIs**
- **1,800+ reviews**, **<5% missing data**, fully cleaned dataset.

---

# 📌 Task 2 – Exploratory Data Analysis (EDA)

## **Objective**
Understand review distribution, rating trends, common keywords, and basic user sentiment.

## **Steps**
- Conducted univariate and bivariate EDA in `notebooks/Task2_EDA.ipynb`:
  - Rating distribution per bank
  - Review volume over time
  - Word frequency analysis (unigrams/bigrams)
  - Correlation between rating and review length

## **Deliverables**
- Visualizations: saved to `outputs/eda/`
- Notebook: `notebooks/Task2_EDA.ipynb`

## **Key Insights**
- CBE received the highest negative review volume.
- BOA reviews showed more balance and fewer extreme sentiment spikes.
- Most common negative keywords: *"slow"*, *"crash"*, *"not working"*, *"update issue"*.

---

# 📌 Task 3 – Sentiment Analysis

## **Objective**
Classify customer sentiment (positive/neutral/negative) and compare across banks.

## **Methodology**
- Used **VADER** for rule-based sentiment scoring.
- Thresholding:
  - compound > 0.05 → **Positive**
  - –0.05 ≤ compound ≤ 0.05 → **Neutral**
  - compound < –0.05 → **Negative**

## **Deliverables**
- Sentiment-labeled CSV: `data/sentiment/sentiment_reviews.csv`
- Sentiment plots in `outputs/sentiment/`
- Script: `src/sentiment_analysis.py`

## **KPIs**
- 100% of reviews assigned sentiment labels.
- Clear comparative sentiment chart across banks.

---

# 📌 Task 4 – Topic Modeling (LDA or BERTopic)

## **Objective**
Extract major themes and customer pain points from negative reviews.

## **Steps**
- Cleaned text (lemmatization, stopword removal).
- Built topic model using:
  - **LDA** (baseline)  
  - **BERTopic** (optional advanced model)
- Identified themes such as:
  - Login issues  
  - App crashes  
  - Slow performance  
  - Transaction failures  
  - Poor customer support  

## **Deliverables**
- Topic model visualization (`topics.html`)
- Topic summary CSV (`topics_summary.csv`)
- Script: `src/topic_modeling.py`

---

# 📌 Task 5 – Dashboard / Report

## **Objective**
Create a clear, interactive summary of user sentiment and app issues.

## **Dashboard options**
- **Power BI Dashboard** *(recommended)*
- **Streamlit Dashboard** using Python

## **Features included**
- Sentiment comparison by bank  
- Review trends  
- Word clouds  
- Topic frequency charts  
- Drill-down views for negative reviews  

## **Deliverables**
- `dashboard.pbix` OR `app.py` (Streamlit)
- Exported visuals in `outputs/dashboard/`

---

# 📌 Task 6 – Final Report / Presentation

## **Objective**
Deliver an executive-level summary of insights and recommendations for each bank.

## **Includes**
- Key findings from all tasks
- Major customer pain points
- Sentiment comparison
- Top actionable recommendations
- Predictive insights (if any)

## **Deliverables**
- `Final_Report.pdf`
- `Presentation.pptx`

---

# 📁 Repository Structure

Customer-Experience-Analytics-Fintech-Apps/
│
├── data/
│ ├── raw/
│ ├── cleaned/
│ └── sentiment/
│
├── notebooks/
│ ├── Task1_Scraping.ipynb
│ ├── Task2_EDA.ipynb
│ └── Task3_Sentiment.ipynb
│
├── src/
│ ├── preprocessing.py
│ ├── sentiment_analysis.py
│ └── topic_modeling.py
│
├── outputs/
│ ├── eda/
│ ├── sentiment/
│ ├── topics/
│ └── dashboard/
│
├── dashboard.pbix OR app.py
├── Final_Report.pdf
└── README.md