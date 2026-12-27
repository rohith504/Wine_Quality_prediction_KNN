#### 🍷 Wine Quality Prediction Using Machine Learning

## 📌 Project Overview

This project predicts wine quality using Machine Learning techniques. It analyzes the physicochemical properties of wine, such as acidity, alcohol content, pH, density, sulphates, and other chemical characteristics to predict wine quality.

The project uses the K-Nearest Neighbors (KNN) algorithm to classify wine quality based on the given input features.

A Flask web application is developed to allow users to enter wine characteristics and get predicted quality results.

## 🎯 Objectives

- Predict wine quality using Machine Learning.
- Analyze the chemical properties of wine.
- Perform data preprocessing and feature selection.
- Implement the KNN classification algorithm.
- Develop a user-friendly web application using Flask.
- Deploy the trained model through a web interface.

## 📂 Dataset Information

The dataset contains **1,143 records and 13 columns**.

### Features:

1. Fixed Acidity
2. Volatile Acidity
3. Citric Acid
4. Residual Sugar
5. Chlorides
6. Free Sulfur Dioxide
7. Total Sulfur Dioxide
8. Density
9. pH
10. Sulphates
11. Alcohol
12. Quality
13. Id

### Target Variable

**Quality** – Represents the quality score of wine.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- K-Nearest Neighbors (KNN)
- Flask
- HTML
- CSS
- Pickle
- PyCharm

## 🤖 Machine Learning Workflow

1. Data Collection
2. Data Cleaning
3. Data Preprocessing
4. Exploratory Data Analysis (EDA)
5. Feature Selection
6. Feature Scaling
7. Model Training using KNN
8. Model Evaluation
9. Model Saving using Pickle
10. Model Deployment using Flask

## 📁 Project Structure

```text
Wine-Quality-Prediction/
│
├── app.py
├── mini_project_2.pkl
├── WineQT.csv
├── README.md
│
└── templates/
    └── index.html
```

*Note: Update the model filename according to your actual project.*

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/Wine-Quality-Prediction.git
```

### Step 2: Navigate to Project Folder

```bash
cd Wine-Quality-Prediction
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy scikit-learn flask
```

### Step 4: Run the Application

```bash
python app.py
```

### Step 5: Open in Browser

```text
http://127.0.0.1:5000/
```

## 💡 Project Features

- Wine quality prediction using KNN.
- User-friendly web interface.
- Multiple chemical parameter inputs.
- Instant prediction results.
- Flask-based web application.
- Machine Learning model integration.

## 📊 Expected Output

The application accepts wine chemical properties as input and predicts the corresponding wine quality using the trained KNN classification model.

## 🚀 Future Enhancements

- Improve model accuracy.
- Compare KNN with other classification algorithms.
- Add data visualization dashboards.
- Optimize model performance.
- Deploy the application online.
- Improve the web application interface.

## ⚠️ Disclaimer

This project is developed for educational purposes only. Predictions are based on the dataset and trained Machine Learning model.

## 👨‍💻 Author

**Rohith Adhe**

GitHub: https://github.com/rohith504

## 📜 License

This project is created for educational and learning purposes.
