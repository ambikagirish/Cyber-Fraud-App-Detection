# Cyber Fraud App Detection

Detecting fraudulent / malicious Android apps using Machine Learning and Genetic Algorithm for feature selection.

## Problem
Fake apps steal data, show ads, and do financial fraud. This project detects whether an Android app is Fraud or Genuine based on its permissions and features.

## How it Works
1. Dataset of Android apps with permissions and labels is collected
2. Data is cleaned and preprocessed
3. Genetic Algorithm is used to select best features
4. Classifier (Machine Learning model) is trained
5. Flask web app predicts - Fraud / Genuine

## Tech Stack
- Python, Flask
- Pandas, NumPy, Scikit-learn
- HTML, CSS, JavaScript
- Genetic Algorithm for Feature Selection

## Project Structure
- app.py - Main Flask app
- classifier.py - ML Classifier
- genetic_algorithm.py - Feature selection
- templates/ - HTML pages
- static/ - CSS, JS files
- dataset/ - android_dataset-v1.csv, v2.csv
- notebooks/ - Analysis notebooks

## How to Run
pip install -r requirements.txt
python app.py

Then open http://127.0.0.1:5000 in browser

## Result
The system predicts whether an app is Fraud or Genuine with high accuracy and shows the result in web UI.
