# IPL Score Prediction 🏏

Predict the final score of an IPL match in real-time using historical match data and machine learning.

---

## 🔹 Project Overview

The IPL Score Predictor estimates the total runs a team will score in a T20 match based on real-time match data and historical IPL data.  
It helps cricket fans, analysts, and fantasy league players make data-driven predictions during live matches.

The model considers factors such as:

- Current score and overs
- Wickets fallen
- Batting and bowling teams
- Venue and pitch conditions

---

## 🔹 Features

- Predict final score dynamically during a live match  
- User-friendly notebook interface for inputting match data  
- Visualize predicted vs actual scores (optional)  
- Works with different IPL seasons and venues  

---

## 🔹 Technology Stack

- **Python** – core programming language  
- **Scikit-learn / XGBoost / LightGBM** – machine learning models  
- **Pandas & NumPy** – data processing  
- **Matplotlib / Seaborn** – visualization  
- **Jupyter Notebook** – interactive interface  

---

**Dataset file:** `ipl_data.csv`  

---

## 🔹 How It Works

1. Input current match details (overs, runs, wickets, batting team, bowling team)  
2. The ML model predicts the final score using historical patterns  
3. Output shows the estimated total score for the batting team  


---

## 🔹 How to Run

1. Clone the repository:

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open Jupyter Notebook and run:

```bash
jupyter notebook
```

Open `IPL_Score_Prediction.ipynb` and run the cells.

---

## 🔹 Future Enhancements

- Include player form and strike rates  
- Add support for real-time IPL API data for live predictions  
- Deploy as a web application for global access  

---

## 🔹 Author

- Your Name – [GitHub Profile](https://github.com/Shubham-css)