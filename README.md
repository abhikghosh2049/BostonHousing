# BostonHousing

A Machine Learning and Web App project for predicting house prices using the **Boston Housing dataset** — a classic regression dataset used to benchmark predictive models.

## 🧠 Project Overview

This repository contains a complete pipeline for training a regression model on the Boston Housing dataset and serving it as a web application.

### Key Features

- 📊 Exploratory data analysis (EDA) and model training (Jupyter Notebook)
- 🤖 Regression model for predicting housing prices
- 🐍 Flask web app to interact with the trained model
- 🐳 Docker support for easy deployment

---

## 📁 Repository Structure

```
├── .github/
├── BostonHousePricing.ipynb
├── BostonHousing.csv
├── app.py
├── regmodel.pkl
├── scaling.pkl
├── Dockerfile
├── requirements.txt
├── README.md
└── LICENSE
```

---

## 📦 Installation

### Clone the repository

```bash
git clone https://github.com/abhikghosh2049/BostonHousing.git
cd BostonHousing
```

### Create and activate a virtual environment (optional)

```bash
python -m venv venv
source venv/bin/activate      # Linux/Mac
venv\Scripts\activate       # Windows
```

### Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🚀 Running the Web App

```bash
python app.py
```

The app runs at:

```
http://127.0.0.1:5000/
```

---

## 🐳 Docker Deployment

```bash
docker build -t boston-housing .
docker run -p 5000:5000 boston-housing
```

---

## 📊 Model Training

The `BostonHousePricing.ipynb` notebook includes:

- Data preprocessing
- Exploratory Data Analysis
- Model training and evaluation
- Model serialization using pickle

---

## 🛠 Tech Stack

- Python
- Pandas, NumPy
- Scikit-learn
- Flask
- Docker

---

## 📜 License

This project is licensed under the **BSD-3-Clause License**.

---

## 📞 Contact

Created by **Abhik Ghosh**  
GitHub: https://github.com/abhikghosh2049
Email: abhik2018ghosh@gmail.com
