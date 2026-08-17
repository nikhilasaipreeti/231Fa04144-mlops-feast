# 231Fa04144-mlops-feast
# dataset Feature Store Using Feast
## Student Details

**Name:** D.Nikhila sai pretti
**Register Number:**231Fa04144
**Section:** 15

---

# 1. Problem Statement

The objective of this project is to build a simple feature store using Feast for a Curriculum-Industry Skill Alignment Decision Framework.

The project uses a CSE student skill-gap dataset containing academic subjects, technical skills, soft skills, internship experience, certifications, projects and placement training information.

The purpose is to organize and serve student skill features consistently for machine learning based employability prediction.

The target variable is:

**Employability = Low / Medium / High**

---

# 2. Dataset

The dataset was created using Python and contains student-level CSE skill information.

The dataset contains 100 student records.

## Number of Skills

The dataset contains 15 major skill-related attributes:

1. Programming
2. DSA
3. DBMS
4. OS
5. CN
6. Python
7. Java
8. Web Development
9. AI/ML
10. Cloud
11. DevOps
12. Cyber Security
13. Communication
14. Aptitude
15. Teamwork

## Dataset Columns

- StudentID
- Name
- Age
- Gender
- CGPA
- Programming
- DSA
- DBMS
- OS
- CN
- Python
- Java
- WebDevelopment
- AI_ML
- Cloud
- DevOps
- CyberSecurity
- Communication
- Aptitude
- Teamwork
- Internship
- Certifications
- Projects
- PlacementTraining
- Employability

## Target

The target variable is:

**Employability**

Possible values:

- Low
- Medium
- High

## Dataset Creation

The dataset was generated using Python with randomly generated student characteristics and skill scores.

The employability category was calculated using a weighted score based on academic performance, programming skills, DSA, communication, aptitude, teamwork, certifications, projects, cloud, AI/ML and DevOps skills.

Internship and placement training were also considered in the employability score.

---

# 3. Feature Engineering

Feature engineering was performed before creating the Feast feature store.

The following features were prepared:

| Feature | Meaning |
|---|---|
| student_id | Unique identifier for each student |
| age | Student age |
| cgpa | Student CGPA |
| Programming | Programming skill score |
| DSA | Data Structures and Algorithms skill |
| DBMS | Database Management Systems skill |
| OS | Operating Systems skill |
| CN | Computer Networks skill |
| Python | Python programming skill |
| Java | Java programming skill |
| WebDevelopment | Web development skill |
| AI_ML | AI and Machine Learning skill |
| Cloud | Cloud computing skill |
| DevOps | DevOps skill |
| CyberSecurity | Cyber Security skill |
| Communication | Communication skill |
| Aptitude | Aptitude skill |
| Teamwork | Teamwork skill |
| Internship | Internship experience |
| Certifications | Number of certifications |
| Projects | Number of projects |
| PlacementTraining | Placement training participation |
| Employability | Employability target |

---

# 4. Feast Architecture

The overall architecture of the project is:

Original Dataset

↓

Feature Engineering

↓

Parquet Offline Data

↓

Feast FeatureView

↓

Historical Feature Retrieval

↓

Model Training

↓

Materialization

↓

Online Store

↓

Online Feature Retrieval

↓

Prediction

---

# 5. Feast Entity

The entity used in this project is:

**student_id**

Each student has a unique student identifier.

The entity allows Feast to identify and retrieve the correct feature values for an individual student.

---

# 6. Data Source

The engineered feature data was stored in Parquet format.

The Feast FileSource points to:

`data/employability_features.parquet`

The source contains student features along with event timestamps.

---

# 7. FeatureView

A Feast FeatureView was created to define the features used by the machine learning system.

The FeatureView connects the engineered feature dataset to Feast.

The FeatureView contains student skill and employability-related features such as:

- age
- cgpa
- Programming
- DSA
- DBMS
- OS
- CN
- Python
- Java
- WebDevelopment
- AI_ML
- Cloud
- DevOps
- CyberSecurity
- Communication
- Aptitude
- Teamwork
- Internship
- Certifications
- Projects
- PlacementTraining
- Employability

---

# 8. Historical Feature Retrieval

Historical feature retrieval was performed using Feast's historical feature retrieval mechanism.

Historical features are used for machine learning model training because they allow features corresponding to particular timestamps to be retrieved from the offline data.

The retrieved historical feature data was used as input for model training and evaluation.

---

# 9. Model Training

The processed Feast features were used to train a machine learning classification model.

The model predicts the employability category of a CSE student.

The target classes are:

- Low
- Medium
- High

The dataset was divided into training and testing data.

The model was trained using the training dataset and evaluated using unseen test data.

---

# 10. Model Evaluation

The model was evaluated using accuracy and a confusion matrix.

The confusion matrix obtained from the test data was:

```text
                 Predicted
                 Low  Medium  High

Actual Low       18     0      0
Actual Medium     1     0      0
Actual High       1     0      0

Total test samples = 20

Correct predictions = 18

Incorrect predictions = 2

Therefore:

Accuracy = 90%


---

11. Materialization

Materialization transfers feature values from the offline store into the online store for a specified time range.

This allows the latest feature values to be available for low-latency online retrieval.

The project uses SQLite as the local online store.


---

12. Online Feature Retrieval

After materialization, Feast was used to retrieve features from the online store.

Online retrieval allows the application to obtain the features required for prediction using the student entity.

Example:

student_id
    ↓
Feast Online Store
    ↓
Student Features
    ↓
Machine Learning Model
    ↓
Employability Prediction


---

13. Final Prediction

One student record was passed through the feature retrieval and prediction process.

The model produced an employability prediction of:

[INSERT YOUR ACTUAL FINAL PREDICTION HERE]

For example:

Predicted Employability: Low

The exact final prediction should be taken from the output of the executed notebook.


---

14. Required Analysis Questions

1. What is the entity in your Feast implementation?

The entity is student_id.

It uniquely identifies each CSE student and is used by Feast to retrieve the corresponding feature values.


---

2. List the features stored in your FeatureView.

The FeatureView contains:

Age

CGPA

Programming

DSA

DBMS

OS

CN

Python

Java

WebDevelopment

AI_ML

Cloud

DevOps

CyberSecurity

Communication

Aptitude

Teamwork

Internship

Certifications

Projects

PlacementTraining

Employability



---

3. Explain how one feature was calculated.

The certifications feature represents the number of certifications completed by a student.

It was obtained from the original dataset and converted into an integer feature during feature engineering.

Similarly, skill features such as Programming, DSA and Python represent the corresponding student skill scores.


---

4. What is the difference between your original dataset and the feature dataset?

The original dataset contains the complete student information, including fields such as StudentID and Name.

The feature dataset is a processed version prepared specifically for machine learning and Feast.

It contains:

a unique student entity

engineered numerical features

an event timestamp

the target variable


Non-predictive identification information such as the student's name is not required as a machine learning feature.


---

5. What is the purpose of the offline store?

The offline store is used to store historical feature data.

It is mainly used for:

Training machine learning models

Historical feature retrieval

Creating training datasets

Working with large historical datasets


In this project, the engineered feature data is stored in Parquet format.


---

6. What is the purpose of the online store?

The online store contains feature values that can be retrieved quickly for prediction.

It is used during inference when a model needs the latest features for a particular student.

In this project, SQLite is used as the local online store.


---

7. What is the purpose of feast apply?

feast apply registers the Feast entities, data sources and FeatureViews defined in the Feast configuration files.

It applies the feature store definitions to the Feast registry.


---

8. What does materialization do?

Materialization loads feature values from the offline data source into the online store.

After materialization, the features can be retrieved quickly using Feast's online feature retrieval mechanism.


---

9. What is the advantage of retrieving features through Feast instead of manually calculating them separately during training and prediction?

Feast provides a centralized feature definition and feature retrieval mechanism.

The same feature definitions can be used during both training and prediction.

This reduces the possibility of training-serving inconsistencies and avoids repeatedly implementing feature calculations separately.


---

10. State two limitations of your current dataset.

Limitation 1

The dataset is relatively small and contains only 100 student records. Therefore, it may not represent the complete CSE student population.

Limitation 2

The dataset was generated using synthetic/randomized values rather than being collected from real students and real industry hiring data.


---

11. State two ways your feature store could be improved when more curriculum and industry evidence becomes available.

Improvement 1

Real curriculum data can be added, including course outcomes, subject credits, laboratory performance and curriculum skill requirements.

Improvement 2

Real industry evidence can be added, including job descriptions, required technical skills, internship requirements, certification requirements and employer hiring trends.

This would allow the feature store to provide more realistic curriculum-industry skill-gap analysis.


---

15. Results

Historical Feature Output

Historical features were successfully retrieved from the offline feature data.

The historical feature dataset was used for model training.


---

Model Accuracy

The model achieved:

90% accuracy

on the displayed test set of 20 records.


---

Confusion Matrix

Predicted
                 Low  Medium  High

Actual Low       18     0      0
Actual Medium     1     0      0
Actual High       1     0      0


---

Online Feature Output

After materialization, features were retrieved from the Feast online store using the student entity.

student_id
     ↓
Online Store
     ↓
Student Features


---

Final Prediction

The final prediction obtained from the trained model was:

[INSERT ACTUAL OUTPUT FROM YOUR NOTEBOOK]


---

16. Technologies Used

Python

Pandas

Scikit-learn

Feast

Parquet

SQLite

Google Colab

Jupyter Notebook

Git

GitHub



---

17. Conclusion

This project demonstrates the use of Feast as a simple feature store for a CSE curriculum-industry skill-gap problem.

The project converts the original student dataset into engineered features, registers them using Feast, retrieves historical features for machine learning, materializes features into an online store and retrieves them for prediction.

The implementation demonstrates how a feature store can provide a consistent feature management layer between data preparation, model training and prediction.

---

# PART 11 — CREATE README DIRECTLY IN COLAB

You can also create the README from Colab.

The easiest method is:

### First create a text file

```python
%%writefile README.md

Then paste the README content after it.

However, because the README is long, I recommend creating it on your laptop/VS Code or GitHub directly rather than putting a huge %%writefile cell into Colab.


---

PART 12 — IMPORTANT: YOUR CURRENT PROJECT STATUS

Based on everything you have shown me, your workflow is approximately:

ORIGINAL DATASET
                        │
                        ▼
              DATA PREPROCESSING
                        │
                        ▼
              FEATURE ENGINEERING
                        │
                        ▼
             FEATURE IMPORTANCE
                        │
                        ▼
              FEATURE DATASET
                        │
                        ▼
             PARQUET OFFLINE DATA
                        │
                        ▼
                 FEAST ENTITY
                  student_id
                        │
                        ▼
                FEAST DATASOURCE
                        │
                        ▼
                 FEATUREVIEW
                        │
                        ▼
               feast apply
                        │
             ┌──────────┴──────────┐
             ▼                     ▼
   HISTORICAL RETRIEVAL      MATERIALIZATION
             │                     │
             ▼                     ▼
       MODEL TRAINING         ONLINE STORE
             │                     │
             ▼                     ▼
        MODEL TESTING       ONLINE RETRIEVAL
             │                     │
             ▼                     ▼
      CONFUSION MATRIX        PREDICTION
             │
             ▼
       90% ACCURACY

So you are very close to completing the assignment.


---
