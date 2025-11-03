# Heart Disease Predicition
<img width="278" height="180" alt="image" src="https://github.com/user-attachments/assets/536e09a1-1ce1-4a7a-b581-2ca0462b14b5" />

### Introduction
High morbidity and mortality rates are associated with cardiovascular diseases. Up to 19.8 million deaths were reported in 2022 by the World Health Organization (WHO) which accounts for 32% of deaths globally. A large number of cardiovascular diseases can be prevented by detecting them early enough.  The use of traditional diagnostic methods for the diagnosis of cardiovascular disease is faced with setbacks such as high cost, time-consuming and being easily prone to human error. 

However, machine learning, which is a subset of artificial intelligence (AI), provides a data-driven approach by detecting patterns and trends in datasets via analysis of multiple clinical and demographic variables that can be used to predict the possibility of heart diseases. This study aims to employ machine learning techniques in predicting heart disease cases from relevant datasets that can assist in decision-making.

### Statement of the Problem

Early detection of heart disease has been one of the major challenges faced in detecting the disease, particularly in areas without adequate diagnostic resources. In most cases, diagnosis is done after complications or severe symptoms set in, which reduces of a patient receiving effective treatment. Medical professionals who don’t have access to standard diagnostic equipment might have to make medical decisions based on the outcomes of past heart disease cases. This approach is prone to errors and has created the need to explore innovative ways of analyzing data and predicting the occurrence of health diseases on time with a high degree of accuracy. Machine learning provides a platform in which insights derived from appropriate datasets can assist in predicting the probability of patients developing heart disease as early as possible. 

### Significance of the Study

Healthcare delivery with the aid of AI-assisted diagnosis can be enhanced in the following ways;
•	Utilizing machine learning for the early prediction of heart disease cases 
•	Minimized costs in diagnosis especially on imaging and laboratory tests.
•	Providing healthcare professions in making data-driven decisions form insights provided by AI-assisted diagnosis 
•	Enabling personalized healthcare based on specific risk factors that are exclusive to each patient 

### Aim and Objectives
- **Aim:** To develop and evaluate machine learning models for the prediction of heart disease cases based on patient data.
  
- **Objectives:**
  -  To acquire and preprocess a dataset having relevant patient attributes related to heart disease.
  
  -  To identify patterns and trends in the dataset via exploratory data analysis (EDA).
    
  -  To train, optimize and evaluate various machine learning models (such as Logistic Regression, Random Forest, Support Vector Machine, XGBoost etc) for heart disease prediction.
  -  To evaluate and compare the performance of the models using metrics such as accuracy, precision, recall and f1-score.
  -  To identify the features contributing to heart disease prediction via feature importance analysis and SHAP.
 
### Methodology

The methodology used involved a step-by-step process from data collection to model evaluation. The processes are summarized as follows:

  - **Data Collection:**
The dataset used was obtained from UCI Heart Disease Repository and it has 303 patient records with variables such as age, gender, chest pain type (cp), resting blood pressure (trestbps) etc).

  - **Data Preprocessing:**
Data preprocessing involved the following steps:
      - **Handling Missing Values:** Depending on the variable type, median and mode were used to replace missing data.
      - **Encoding Categorical Variables:** label encoding was used to encode categorical features such as chest pain type and gender.
      - **Feature Scaling:** To ensure uniformity, Standard Scaler was used for standardizing continuous variables to ensure uniformity while training the models.

  - **Exploratory Data Analysis (EDA):**
The dataset was analyzed using EDA which encompasses the use of visualization plots such as boxplots, barplots, heatmaps etc to detect the relationships between the variables and the target feature. Also, to visualize class imbalances, identify correlations and how data is distributed.


  - **Model Development:**
The dataset was split into two sets: training (80%) and testing (20%) subsets. The following machine learning models were employed:

     - Stochastic Gradient Descent (SGD)
       
     - Decision Tree Classifier
       
     - Logistic Regression
       
     - Random Forest Classifier
       
     - Support Vector Machine (SVM)
       
     - K-Nearest Neighbors (KNN)
       
     - XGBoost Classifier
       
The models were trained and validated using cross-validation techniques to prevent overfitting.

  - **Model Evaluation:**
    
Model performance was evaluated using standard evaluation metrics. Also, confusion matrices were plotted to visualize all the models performance and they were optimized using GridSearchCV to discover optimal hyperparameters that can maximize their predictive performance. Feature importance analysis was done to identify the key contributors to heart disease cases and evaluate how they contribute to the model’s prediction.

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

Abdulrahman, S., & colleagues (2024). Machine-learning based prediction models for cardiovascular events using lifestyle and clinical data. European Heart Journal – Digital Health, 6(1), 7. 
OUP Academic

Budihal, P. (2025). A systematic review of machine-learning models for cardiac disease prediction. International Journal of Computer Applications, 186(63). 
IJCA

Paharia, P. T. (2024). New machine-learning model achieves breakthrough in heart disease prediction with over 95% accuracy. Scientific Reports.

Ranan, P., Kumar, A., & Sharma, S. (2025). Machine learning algorithms for heart disease diagnosis: A systematic review. Elsevier Digital Health & Diagnostics, 2(1). https://doi.org/10.1016/j.dig.2025.00004

World Health Organization. (2021, June). Cardiovascular diseases (CVDs) fact sheet. https://www.who.int/news-room/fact-sheets/detail/cardiovascular-diseases-(cvds)
