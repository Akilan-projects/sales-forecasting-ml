# 📈 Sales Data Analysis and Future Forecasting using Machine Learning (Python)

This project focuses on end-to-end sales data analysis and machine learning-based forecasting using Python. The dataset includes transactional sales data along with product, store, and customer information. The goal of the project is to analyze historical sales patterns, extract business insights, and build a predictive model to forecast future sales trends.

The first step of the project involves data loading and integration. Multiple datasets such as sales, products, stores, and customers are loaded using Pandas and merged into a single comprehensive dataset. This merged dataset provides a complete view of each transaction, including product details, store location, and customer attributes, which helps in performing deeper analysis.

After merging, Exploratory Data Analysis (EDA) is performed to understand business performance. Key insights such as revenue by country, best-performing store types, and top-selling product categories are calculated using groupby operations. Additionally, daily revenue trends are visualized using Matplotlib to identify patterns and fluctuations in sales over time.

Next, feature engineering is performed to prepare the dataset for machine learning. Time-based features such as year, month, weekday, and weekend indicators are extracted from the order date. These features help the model understand seasonal patterns and behavioral trends in sales data. A simplified monthly dataset is then created by aggregating total revenue and other key variables.

A Random Forest Regressor model is trained using month and year as input features to predict monthly revenue. The dataset is split into training and testing sets, and the model learns historical sales patterns to make predictions. Although the initial model is simple, it successfully captures basic seasonal trends in revenue data.

To evaluate model performance, metrics such as R² Score and Mean Absolute Error (MAE) are used. R² Score measures how well the model explains variation in sales data, while MAE calculates the average prediction error. Additionally, feature importance analysis is performed to understand which variables influence the model most during prediction.

Finally, the model is used to perform future sales forecasting for upcoming months (e.g., 2026). The predicted values are visualized against actual historical trends, allowing for comparison of model accuracy. This project demonstrates the application of data analysis, feature engineering, and machine learning for real-world sales forecasting problems.

**📊Business Insights from Exploratory Data Analysis**

In addition to predictive modeling, several key business insights were extracted from the dataset to understand overall performance. Revenue by country analysis was performed to identify which regions contribute the most to total sales. This helps in understanding geographic demand patterns and focusing business strategies on high-performing markets.

Further analysis was conducted on store performance, where total profit was calculated for each store type. This helped identify the best-performing store categories, showing which retail formats generate the highest revenue and profitability. Such insights are valuable for optimizing store operations and expansion planning.

Another important insight was identifying the best-selling products based on total quantity sold. By grouping sales data by product category, it was possible to determine which products are most popular among customers. This helps in inventory planning, marketing strategies, and product development decisions.

These business insights, combined with machine learning-based forecasting, provide a complete end-to-end analytical solution. The combination of descriptive analytics and predictive modeling makes this project useful for real-world retail decision-making and strategic planning.
