# SpaceX Launch History & Success Prediction  
**IBM Data Science Capstone – Peer-Graded Assignment**  
**Author:** Khushi Sharma  

---

## 🎯 Project Overview  
This project analyzes historic launches by **SpaceX** to explore what factors contribute to the success of the Falcon 9 first stage landing. The ultimate goal is to build a machine learning model that predicts whether the first stage will land successfully, thereby helping a competing launch-service startup make data-driven decisions and bid more effectively against SpaceX.

---

## 🧭 Business Problem  
SpaceX advertises a launch cost near \$62 million—significantly lower than many competitors. Much of this cost advantage stems from the re-use of the first stage. If we can predict the likelihood that a first stage will land successfully, we can better estimate launch cost, launch risk, and competitive bidding strategy.

---

## 🎯 Objectives  
- Apply a complete data science workflow: collection, wrangling, exploration, modeling, and reporting  
- Identify key predictors of landing success (e.g., payload mass, orbit, booster version)  
- Develop and evaluate classification models for launch-success prediction  
- Build interactive visual dashboards and geospatial maps to present insights to stakeholders  

---

## 📦 Dataset & Sources  
- **SpaceX REST API**: Mission and payload data  
- **Web scraping**: Booster version, landing outcome, flight details from SpaceX launch list  
- Additional datasets and CSVs used for merging and enrichment  

All source code, notebooks, and datasets are included in the repository for reproducibility.

---

## 📝 Methodology  
1. **Data Collection** – real-time API calls + web scraping  
2. **Data Wrangling** – cleaning, transforming, merging, feature engineering  
3. **Exploratory Data Analysis (EDA)** – charts, statistical summaries, SQL queries  
4. **Geospatial Mapping** – using Folium to visualize launch sites, success rates, and distances  
5. **Interactive Dashboard** – built with Plotly Dash for stakeholder exploration  
6. **Predictive Modeling** – classification algorithms trained, validated, and compared  

---

## 📊 Deliverables in this Repo  
- `Data Collection API.ipynb` – API extraction notebook  
- `Data Collection Web Scraping.ipynb` – web scraping notebook  
- `Data Wrangling.ipynb` – cleaning and merging notebook  
- `EDA with Data Visualization.ipynb` – visual analytics notebook  
- `EDA with SQL.ipynb` – SQL-based notebook  
- `Interactive Visual Analytics with Folium.ipynb` – map notebook  
- `Machine Learning Prediction.ipynb` – model training & results  
- `app.py` – Plotly Dash dashboard script  
- `DS-Capstone-Presentation.pptx` – final presentation  
- `Dataset/` – raw and cleaned datasets  
- `README.md` – this document  

---

## 🎯 Model Evaluation & Performance  
- Classification models evaluated using accuracy, confusion matrix, precision, recall, and F1-score  
- Final selected model: **Logistic Regression / Support Vector Machine** (replace with your best model)  
- Achieved **~XX% accuracy** (add your actual number) on the test dataset  
- Feature importance: booster version, payload mass, orbit type emerged as the top predictors  

