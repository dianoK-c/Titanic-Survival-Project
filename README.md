Titanic Survival Prediction

Project Overview

This project predicts whether a passenger survived the Titanic disaster using Machine Learning techniques. The model is trained on the famous Titanic dataset and analyzes factors such as age, gender, passenger class, fare, and family size to make predictions.

Dataset

The dataset used in this project is the Titanic dataset, which contains information about passengers aboard the RMS Titanic.

Features include:

- Passenger Class (Pclass)
- Sex
- Age
- SibSp (Number of siblings/spouses aboard)
- Parch (Number of parents/children aboard)
- Fare
- Embarked

Target Variable:

- Survived (0 = No, 1 = Yes)

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Data Preprocessing
6. Model Training
7. Model Evaluation
8. Prediction

Machine Learning Models

The following algorithms were explored:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

Results

The model achieved competitive accuracy on the test dataset and demonstrated the importance of passenger class, gender, and age in predicting survival.

Project Structure

├── Titanic_Survival_Prediction.ipynb
├── train.csv
├── test.csv
├── README.md
└── requirements.txt

Installation

git clone <repository-url>
cd Titanic-Survival-Prediction
pip install -r requirements.txt

Future Improvements

- Hyperparameter tuning
- Feature selection optimization
- Model deployment using Flask/Streamlit
- Advanced ensemble techniques

Author

Anushka Dino
Aspiring AI/ML Engineer

