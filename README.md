# **Sales Prediction using Python**





### Project Overview



Sales prediction plays a crucial role in helping businesses make informed marketing and budgeting decisions. This project uses Machine Learning techniques to predict product sales based on advertising investments in TV, Radio, and Newspaper.



The project covers the complete Data Science workflow, including data preprocessing, exploratory data analysis (EDA), visualization, model building, model evaluation, and performance comparison.







### Objectives



* Analyze the relationship between advertising expenditure and product sales.
* Perform data cleaning and exploratory data analysis (EDA).
* Visualize patterns and correlations in the dataset.
* Build and compare multiple Machine Learning regression models.
* Evaluate model performance using standard evaluation metrics.
* Predict future sales based on advertising budgets.







### Dataset Information



The dataset consists of advertising expenditures on three different marketing platforms along with the corresponding sales generated.



#### Features

|**Feature**|**Description**|
|-|-|
|TV|Advertising budget spent on TV|
|Radio| Advertising budget spent on Radio|
|Newspaper|Advertising budget spent on Newspaper|



#### Target Variable

|**Target**|**Description**|
|-|-|
|Sales|Product sales generated from advertising|



#### Dataset Size



* Total Records: 200
* Features: 3
* Target Variable: Sales







### Technologies Used



* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn







### Python Libraries



* python
* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn







### Exploratory Data Analysis (EDA)



The following analysis was performed:



* Dataset Overview
* Data Types Inspection
* Missing Value Analysis
* Statistical Summary
* Correlation Analysis
* Distribution Plot
* Scatter Plots
* Correlation Heatmap







### Data Visualizations



The project includes the following visualizations:



* Distribution of Sales
* TV Advertising vs Sales
* Radio Advertising vs Sales
* Newspaper Advertising vs Sales
* Correlation Heatmap
* Actual vs Predicted Sales
* Feature Importance







### Machine Learning Models



Two regression models were implemented and compared.



1. #### Linear Regression
* R² Score: 0.8994
* Mean Absolute Error (MAE): 1.4608







#### 2\. Random Forest Regressor

* R² Score: 0.9813
* Mean Absolute Error (MAE): 0.6201



**Random Forest Regressor achieved the highest prediction accuracy and lowest prediction error.**







### Model Evaluation



The models were evaluated using:



* R² Score
* Mean Absolute Error (MAE)



#### Model Comparison

|**Model**|**R² Score**| **MAE**|
|-|-|-|
|Linear Regression|0.8994|1.4608|
|Random Forest Regressor|0.9813|0.6201|









### Key Insights



* TV advertising has the strongest positive impact on product sales.
* Radio advertising also contributes significantly to sales.
* Newspaper advertising has the least influence on sales.
* Random Forest captured complex relationships better than Linear Regression.
* Machine Learning can effectively estimate future sales based on advertising expenditure.









### Project Output



The project generates:



* Sales prediction model
* Correlation heatmap
* Feature importance chart
* Actual vs Predicted Sales graph
* Performance comparison of regression models







### Conclusion



This project successfully demonstrates the application of Machine Learning in predicting product sales based on advertising expenditure.



After comparing multiple regression models, the "Random Forest Regressor" achieved the best performance with:



* R² Score: 0.9813
* Mean Absolute Error (MAE): 0.6201



**The results indicate that Random Forest provides highly accurate predictions and is well-suited for sales forecasting tasks. Such predictive models can help businesses optimize advertising budgets, improve marketing strategies, and make data-driven decisions.**





