# Student Academic Performance Prediction Using Machine Learning
A data science and machine learning project focused on analysing student academic data and predicting academic performance outcomes through data cleaning, exploratory data analysis, feature engineering, and predictive modelling using Python.

# 1. Project Overview

This project focuses on analysing student academic data and developing machine learning models to predict academic performance outcomes (Pass or Fail).

The project uses Python and various data science techniques to explore student-related factors, identify patterns in academic performance, and build predictive models.

The main aim is to understand how different student characteristics and learning-related factors relate to academic outcomes and evaluate how effectively machine learning algorithms can predict student performance.

# 2. Project Objectives

The main objectives of this project are to:

- Analyse student academic performance using data science techniques.

- Identify patterns and relationships associated with student academic outcomes.

- Develop machine learning models to predict student performance (Pass/Fail).

- Compare the performance of different classification algorithms.

- Evaluate and improve model performance using appropriate evaluation metrics.

- Identify important features that contribute to student performance predictions.

# 3. Dataset Description

The dataset used in this project contains student academic records used to analyse and predict academic performance outcomes.

#### Dataset Overview

- **Number of records:** 3,000 students.

- **Original number of columns:** 26.

- **Target variable:** pass_status.

- **Prediction type:** Binary Classification.

- **Target categories:** Pass and Fail.

#### **Important Features**

The dataset contains different categories of student-related information:

#### **1. Demographic Features**

- Age

- Gender

- County

#### **2. Academic Features**

- Grade level

- Subject

- Previous year score

- Continuous assessment score

- Attendance percentage

- Assignment completion percentage

#### **3. Learning-Related Features**

- Study hours per week

- Class participation score

- Learning support

- Internet access

- Learning device

- Library access

#### **4. School-Related Features**

- School type

- Class size

- Teacher experience

#### **5. Home Environment Features**

- Parent education level

- Home study environment

- Extracurricular hours per week

#### **Target Variable**

The target variable, pass_status, represents the student's academic performance outcome:

**Pass:** Student achieved the required passing mark.

**Fail:** Student did not achieve the required passing mark.

The project uses these two categories to develop a binary classification model.

# 4. Technologies and Libraries Used

The following tools and Python libraries are used in this project:

- **Python:** Main programming language.

- **Pandas:** Data manipulation and analysis.

- **NumPy:** Numerical computations.

- **Matplotlib:** Data visualisation.

- **Seaborn:** Statistical data visualisation.

- **Scikit-learn:** Data preprocessing, model training and evaluation.


- **Jupyter Notebook:** Interactive development and documentation.

# 5. Project Methodology

The project follows four main stages:

#### **5.1 Data Loading and Cleaning**

- Loading and examining the student performance dataset.

- Identifying and handling missing values.

- Checking and removing duplicate records.

- Identifying and correcting data inconsistencies.

- Detecting and handling outliers.

- Separating numerical and categorical variables.

- Validating the quality of the cleaned dataset.

#### **5.2 Exploratory Data Analysis (EDA)**

- Conducting univariate, bivariate and multivariate analysis.

- Examining student performance across different counties, school types, grades, genders and subjects.

- Investigating relationships between academic and learning-related variables.

- Using statistical summaries and visualisations to identify patterns and trends.

- Summarising key findings from the exploratory analysis.

#### **5.3 Student Performance Prediction – Model Development**

- Defining the independent variables (features) and dependent variable (target).

- Performing feature selection and preprocessing.

- Encoding categorical variables and scaling numerical variables where appropriate.

- Splitting the dataset into training and testing sets.

- Developing two classification models:

  - Logistic Regression

  - Decision Tree

- Evaluating model performance using appropriate classification metrics.

- Comparing the performance of the baseline models.

#### **5.4 Student Performance Model Improvement**

- Applying hyperparameter tuning to optimise Logistic Regression and Decision Tree models.

- Using cross-validation to assess model performance during tuning.

- Comparing baseline models with their tuned versions.

- Evaluating improvements using accuracy, precision, recall and F1-score.

- Identifying the most suitable model based on its overall performance.

# 6. Model Results

The performance of the Logistic Regression and Decision Tree models was evaluated using key classification metrics, including accuracy, precision, recall and F1-score.

The results obtained from the experiments are presented below:

#### **Logistic Regression Model**
- **Accuracy:** 81.0%

- **Precision:** 77.64% 

- **Recall:** 81.0%

- **F1-score:** 76.98%

#### **Decision Tree**

- **Accuracy:** 80.5%

- **Precision:** 76.00% 

- **Recall:** 76.0%

- **F1-score:** 73.00%

The evaluation results provide a basis for comparing the two classification algorithms and identifying the model with better predictive performance.

# 7. Installation Instructions

Follow the steps below to set up and run this project on your local machine.

#### **Step 1: Clone the Repository**

Open your terminal or command prompt and run:

 git clone git clone https://github.com/billy-wamalwa/SWYNEX-Student-Academic-Performance-Prediction.git

#### Step 2: Navigate to the Project Directory

 cd SWYNEX-Student-Academic-Performance-Prediction

#### **Step 3: Install the Required Libraries**

Install the project dependencies using:

 pip install -r requirements.txt

#### **Step 4: Launch Jupyter Notebook**

jupyter notebook

#### **Step 5: Open the Project Notebook**

Open the Jupyter Notebook containing the project analysis and machine learning implementation.

Note: Ensure that Python and Git are installed on your computer before starting the installation process.

# 8. How to Make Predictions

The trained machine learning model can be used to predict the academic performance of new students based on their academic, demographic and learning-related information.

#### **Step 1: Import the Required Libraries**

import pandas as pd
import joblib

#### **Step 2: Load the Trained Model**

model = joblib.load("student_performance_model.pkl")

#### **Step 3: Provide New Student Information**

Create a DataFrame containing the required features for the new student.

new_student = pd.DataFrame({
    # Provide the same predictor features used during model training
})

#### **Step 4: Generate a Prediction**

Use the trained model to predict the student's academic performance.

prediction = model.predict(new_student)

print("Predicted Academic Performance:", prediction[0])

- The model returns one of the following outcomes:

  - **Pass**

  - **Fail**
 
  # 9. Conclusion

This project explored student academic performance using data science and machine learning techniques. It involved data loading, cleaning, exploratory data analysis, feature engineering and predictive modelling to understand patterns associated with students' academic outcomes.

Two classification algorithms, Logistic Regression and Decision Tree, were developed and evaluated to predict student performance (Pass or Fail). Hyperparameter tuning was subsequently applied to investigate opportunities for improving model performance.

The project demonstrates how machine learning can support the analysis of educational data and provide insights that may help educators and other education stakeholders better understand factors associated with academic performance.

#### **Project Limitations**

The analysis was conducted using a dataset containing 3,000 student records, which may not fully represent the wider student population.

The dataset contained an imbalance between the Pass and Fail categories, which could influence model performance.

The predictive performance of the models depends on the quality, completeness and representativeness of the available data.

The findings identify patterns and associations but do not establish causal relationships between student characteristics and academic outcomes.

#### **Future Improvements**

Future development of this project could focus on:

- Collecting larger and more diverse student datasets.

- Exploring additional machine learning algorithms for performance comparison.

- Improving model performance through advanced feature selection and optimisation techniques.

- Investigating additional factors that may be associated with student academic performance.

- Developing an interactive application to allow users to enter student information and obtain academic performance predictions.

- Deploying the best-performing model to make it accessible to educators and other relevant stakeholders.
