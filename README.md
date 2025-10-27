# Heart Disease Predicition
<img width="278" height="180" alt="image" src="https://github.com/user-attachments/assets/536e09a1-1ce1-4a7a-b581-2ca0462b14b5" />

### Introduction
Cardiovascular diseases remain one of the leading causes of morbidity and mortality globally. According to the World Health Organization (WHO), heart disease accounts for approximately 17.9 million deaths each year, representing 32% of all global deaths. Early prediction and diagnosis are critical to reducing mortality rates and improving patient outcomes. Traditional diagnostic methods, while effective, are often time-consuming, costly, and subject to human error.
Machine learning (ML), a subfield of artificial intelligence (AI), offers a data-driven approach that can assist in detecting hidden patterns in large datasets. By analyzing multiple clinical and demographic variables, ML algorithms can predict the likelihood of heart disease more efficiently and accurately. This study explores the use of machine learning techniques in predicting heart disease cases, using relevant patient attributes to build predictive models that can aid clinicians in decision-making.
Statement of the Problem

Despite advances in medical science, timely detection of heart disease remains a challenge, especially in regions with limited diagnostic resources. Many patients are diagnosed only after experiencing severe symptoms or complications, reducing their chances of effective treatment. Conventional diagnostic procedures, such as angiography and stress testing, are expensive and might not be readily available in many healthcare centers.
Moreover, medical professionals often rely on experience-based judgment, which can be subjective and prone to error. Therefore, there is a pressing need for an intelligent, automated system that can analyze patient data and predict the likelihood of heart disease with high accuracy. Machine learning offers a viable solution to this problem by leveraging data analytics to assist clinicians in early detection and preventive intervention.

### Significance of the Study
The significance of this study lies in its potential to improve healthcare delivery through technology-assisted diagnosis. The use of machine learning in predicting heart disease can:
•	Enhance early detection of cardiovascular conditions, enabling timely medical intervention.
•	Reduce diagnostic costs by minimizing the reliance on expensive laboratory and imaging tests.
•	Assist healthcare professionals in decision-making through reliable, data-driven insights.
•	Provide personalized healthcare by identifying key risk factors unique to each patient.
•	Contribute to research in computational medicine and predictive analytics, fostering innovation in medical informatics.

### Aim and Objectives
- **Aim:**
To develop and evaluate machine learning models for the prediction of heart disease based on patient data.

- **Objectives:**
  - To collect and preprocess a dataset containing relevant patient attributes related to heart disease.
  - To perform exploratory data analysis (EDA) to identify patterns and correlations among variables.
  - To train and compare multiple machine learning models (such as Logistic Regression, Random Forest, Support Vector Machine, XGBoost etc) for heart disease prediction.
  - To evaluate model performance using metrics such as accuracy, precision, recall and f1-score.
  - To identify the most significant features contributing to heart disease prediction.
   
### Methodology
The methodology involves a systematic approach consisting of data collection, preprocessing, analysis, model training, and evaluation. The process is summarized as follows:

  - **Data Collection:**
The dataset used for this study was obtained from the publicly available UCI Heart Disease Repository. It contains 303 patient records with attributes such as age, gender, chest pain type (cp), resting blood pressure (trestbps), serum cholesterol (chol), fasting blood sugar (fbs), resting ECG results (restecg), maximum heart rate achieved (thalach), exercise-induced angina (exang), ST depression (oldpeak), and target (indicating the presence or absence of heart disease).

  - **Data Preprocessing:**
Data preprocessing involved the following steps:
      - **Handling Missing Values:** missing data were imputed using the median or mode depending on the variable type.
      - **Outlier Detection and Treatment:** outliers were identified using the Interquartile Range (IQR) and capped to  minimize distortion.
      - **Encoding Categorical Variables:** features such as gender and chest pain type were encoded using label encoding or one-hot encoding.
      - **Feature Scaling:** continuous variables were standardized using Standard Scaler to ensure uniformity in model training.

  - **Exploratory Data Analysis (EDA):**
EDA was conducted to understand the data distribution, detect correlations, and visualize class imbalances. Heatmaps, histograms, and boxplots were used to identify relationships between variables and the target feature. This stage provided insights into which factors most strongly influence heart disease.

  - **Model Development:**
The dataset was split into training (80%) and testing (20%) subsets. Several machine learning algorithms were implemented:

     - Stochastic Gradient Descent (SGD)
       
     - Decision Tree Classifier
       
     - Logistic Regression
       
     - Random Forest Classifier
       
     - Support Vector Machine (SVM)
       
     - K-Nearest Neighbors (KNN)
       
     - XGBoost Classifier
       
Each model was trained using the training set and validated using cross-validation techniques to avoid overfitting.

  - **Model Evaluation:**
Model performance was assessed using standard evaluation metrics:

  - Accuracy: Proportion of correctly classified instances.
  - Precision: Measure of positive predictive power.
  - Recall (Sensitivity): Ability of the model to identify true positive cases.
  - F1-Score: Harmonic mean of precision and recall.
  
Confusion matrices were plotted to visualize performance across models. Feature importance analysis was conducted using SHAP (SHapley Additive exPlanations) to interpret model predictions and identify key contributors to heart disease risk.

  - **Model Optimization:**
The best-performing model was fine-tuned using GridSearchCV to identify optimal hyperparameters that maximize predictive performance. Parameters such as tree depth, number of estimators, and learning rate were adjusted.

### Project Visualization
####  i. Feature Correlation Matrix

<img width="592" height="410" alt="Screenshot 2025-10-27 052833" src="https://github.com/user-attachments/assets/6f676657-71b0-4fa0-a27b-514ace34cd9e" />

Correlation matrix showing how different variables were related

####  ii.  Model Performance Metrics

<img width="560" height="274" alt="Screenshot 2025-10-27 054408" src="https://github.com/user-attachments/assets/ee0c3d95-64cb-4495-93c6-a20953eaf7fd" />

Plots revealing the performance metrics of various models trained

####  iii.  Feature Importance

<img width="512" height="269" alt="Screenshot 2025-10-27 053705" src="https://github.com/user-attachments/assets/015e125a-12b6-40a2-888c-cac764213810" />

Bar plot showing the impact of features on the model's performance by ranking their influence on the model's output

<img width="393" height="198" alt="Screenshot 2025-10-27 053644" src="https://github.com/user-attachments/assets/76fa7a76-e40e-4e7e-abaf-c80dc81a5a16" />

Bar plot revealing SHAP values of each feature

<img width="435" height="168" alt="Screenshot 2025-10-27 053626" src="https://github.com/user-attachments/assets/080a6209-7411-455f-8e8c-192fab181125" />

SHAP Summary Plot providing an overview of feature importance and the impact of the features on the model's output

### Results

Key findings include:

  - **Correlation matrix:** the correlation analysis reveals that the dataset contains several strong linear associations relevant to heart disease prediction. The most influential variables include st_slope, chest_pain_type, st_depression, exercise_induced_angina, and max_heart_rate providing critical diagnostic and predictive insights.
    
  - **Model Evaluation:** the best performing model after hyper parameter tuning using GridSearchCV was Logistic Regression
    
  - **Feature Importance:** The SHAP summary plot illustrated the relative importance and directional impact of key predictors on the model’s output for heart disease classification. The most influential indicators included the number of major vessels, chest pain type, ST depression, thalassemia, and exercise-induced angina
    
### Conclusion

This study demonstrates the potential of machine learning in enhancing the prediction of heart disease. By leveraging algorithms capable of learning complex patterns from clinical data, it is possible to achieve reliable diagnostic support that complements traditional medical assessments. Among the models tested, Logistic Regression generally outperformed others in terms of accuracy and recall, indicating its suitability for clinical applications where sensitivity to positive cases is crucial.

In conclusion, integrating machine learning models into healthcare systems can greatly improve early diagnosis, optimize treatment plans, and ultimately reduce mortality associated with cardiovascular diseases. Future work may include expanding the dataset with more diverse samples, incorporating deep learning techniques, and developing user-friendly tools for deployment in clinical settings.

### References

Ranan, P., Kumar, A., & Sharma, S. (2025). Machine learning algorithms for heart disease diagnosis: A systematic review. Elsevier Digital Health & Diagnostics, 2(1). https://doi.org/10.1016/j.dig.2025.00004
 
Budihal, P. (2025). A systematic review of machine-learning models for cardiac disease prediction. International Journal of Computer Applications, 186(63). 
IJCA

Abdulrahman, S., & colleagues (2024). Machine-learning based prediction models for cardiovascular events using lifestyle and clinical data. European Heart Journal – Digital Health, 6(1), 7. 
OUP Academic

Paharia, P. T. (2024). New machine-learning model achieves breakthrough in heart disease prediction with over 95% accuracy. Scientific Reports.

World Health Organization. (2021, June). Cardiovascular diseases (CVDs) fact sheet. https://www.who.int/news-room/fact-sheets/detail/cardiovascular-diseases-(cvds)
