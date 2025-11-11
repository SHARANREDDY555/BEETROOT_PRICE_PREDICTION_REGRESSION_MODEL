Beetroot Price Prediction using Machine Learning
📖 Problem Statement
The goal of this project is to develop a robust machine learning model that accurately predicts the average price of beetroots. The model will be built using a dataset that includes various features such as sales volume, beetroot type (organic or conventional), and sales region. This predictive tool aims to provide valuable insights for producers, retailers, and consumers in the agricultural market.

📊 About the Dataset
The dataset (beetroot_Price.csv) contains 18,249 records of weekly beetroot sales data from 2015 to 2018.

Key Features include:

recorded_date: The date of the record.

avg_price: The average price of a single beetroot. (This is our target variable)

total_sales_volume: Total number of beetroots sold.

beetroot_category: Type of beetroot (conventional or organic).

sale_year: The year of the sale.

sale_region: The region where the sales were recorded.

Various columns detailing sales of different bag sizes.

⚙️ Workflow
Our project followed a structured machine learning workflow to ensure a robust and accurate final model.

!



Data Collection: The dataset was provided for the hackathon.

Data Preprocessing:

Converted the recorded_date column to a proper datetime format.

Engineered new features like month and day from the date to capture seasonality.

Checked for and handled any duplicate entries.

Transformed categorical features (beetroot_category, sale_region) into a numerical format using one-hot encoding.

Exploratory Data Analysis (EDA) is done based on analysis

Analyzed the distribution of avg_price.

Visualized price trends over time to identify seasonal patterns.

Compared the prices of organic vs. conventional beetroots, confirming organic types are consistently more expensive.

Examined price differences across various sales regions.



Developed and trained three distinct regression models:

Linear Regression (as a baseline)

Random Forest Regressor

XGBoost Regressor



Evaluated each model's performance on a held-out test set using standard regression metrics:

Mean Absolute Error (MAE)

Root Mean Squared Error (RMSE)

R-squared (R²) Score

The XGBoost model demonstrated the highest performance and was selected for further optimization.



Performed hyperparameter tuning on the XGBoost model using Grid Search with Cross-Validation (GridSearchCV).

This process systematically tested various combinations of model settings to find the optimal configuration that maximized the R² score.

✅ Conclusion
I successfully developed a highly accurate XGBoost prediction model with an R-squared score of over 98%. The model effectively captures the complex patterns within the sales data.

my key finding is that the beetroot_category (whether it is organic or conventional) is overwhelmingly the most significant factor in determining the price. Other important drivers include sales volume, month of the year, and the sales region. The final model can serve as a practical tool for price forecasting in the beetroot market.

🛠️ Technologies Used
Language: Python 3

Environment: Google Colab

Libraries:

Pandas: For data manipulation and analysis.

NumPy: For numerical operations.

Matplotlib & Seaborn: For data visualization.

Scikit-learn: For data preprocessing, model building, and evaluation.

XGBoost: For building the final high-performance gradient boosting model.

thankyou
yadla sharan deekshith reddy