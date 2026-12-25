# 🚕 Jaipur Fair Fare Predictor

A Machine Learning-based web application that estimates the fair fare for auto-rickshaws, e-rickshaws, and cycle rickshaws in Varanasi.

The application helps tourists and local residents understand the estimated ride fare based on different ride conditions.

## 📌 Project Overview

The Jaipur Fair Fare Predictor uses a trained Machine Learning model to predict an estimated fare based on user inputs such as distance, vehicle type, travel mode, time of day, number of passengers, luggage, and tourist status.

The project combines Machine Learning with Flask to provide a simple and interactive web interface.

## ✨ Features

- Predicts estimated fair ride fares.
- Supports Auto, E-rickshaw, and Cycle Rickshaw.
- Considers ride distance in metres.
- Supports Shared and Reserved ride modes.
- Considers different times of the day.
- Takes passenger and luggage details.
- Considers whether the passenger is a tourist or local.
- Simple and user-friendly web interface.

## 🛠️ Technologies Used

- **Python** – Main programming language.
- **Flask** – Web application framework.
- **Pandas** – Data manipulation.
- **NumPy** – Numerical operations.
- **Scikit-learn** – Machine Learning.
- **Joblib** – Model serialization and loading.
- **HTML** – Webpage structure.
- **CSS** – Frontend styling.

## 🤖 Machine Learning Workflow

1. Data preprocessing.
2. Feature scaling using StandardScaler.
3. Categorical feature encoding using OneHotEncoder.
4. Model training using Linear Regression.
5. Saving the trained model using Joblib.
6. Loading the trained model into Flask.
7. Predicting fare based on user inputs.

## 📂 Project Structure

```text
fare_predictor/
│
├── static/
│   └── style.css
│
├── templates/
│   └── index.html
│
├── app.py
├── export_model.py
├── fare_model.joblib
├── rides.csv
└── requirements.txt
```

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/GouttamKasera/fare_predictor.git
```

**2. Navigate to the project directory**

```bash
cd fare_predictor
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run the Flask application**

```bash
python app.py
```

**5. Open in your browser**

```text
http://127.0.0.1:5000/
```

## 🎯 Project Objective

The main objective of this project is to use Machine Learning to provide estimated and transparent transportation fares in Varanasi, helping passengers make more informed travel decisions.

## 👨‍💻 Author

**Gouttam Kasera**

B.Tech – Data Science

Interested in Machine Learning, Data Science, and Data Engineering.

---

⭐ If you find this project interesting, feel free to explore the repository!
