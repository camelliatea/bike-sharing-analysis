# Blue Bike Sharing Data Analysis
This project is part of the final submission for the "Belajar Data Analysis dengan Python" course and focuses on analyzing a bike sharing dataset obtained from Kaggle.

Throughout the project, I applied key data analysis concepts, including data analysis fundamentals, descriptive statistics, data preprocessing, data wrangling, exploratory data analysis (EDA), data visualization, and dashboard development.

The primary goal of this project was to uncover meaningful insights from the dataset and effectively communicate those findings in a clear and informative manner.

Visit the Dashboard:
https://bluebikedashboard.streamlit.app/


## Languages and Libraries
- Python Notebook
- Python
- Streamlit
- Pandas
- Matplotlib
- Seaborn


## Dataset
This project uses the [Bike Sharing Dataset](https://www.kaggle.com/datasets/lakshmi25npathi/bike-sharing-dataset) from Kaggle. The dataset contains hourly and daily counts of rental bikes from 2011 to 2012, collected from the Capital Bikeshare system, along with corresponding weather and seasonal information. For this project, only the **daily** data is used.


## Business Statements and Key Insights
### 1. How are bike rentals distributed between casual and registered users?
> ![Rental Proportion](/1/image_2.png)
> 
> Registered users account for the majority of bike rentals, contributing 2,672,662 rentals (81.2%) out of the total 3,292,679 rentals. Meanwhile, casual users account for 620,017 rentals (18.8%). This indicates that registered users are the primary contributors to overall rental activity.

### 2. How do rental patterns of casual and registered users differ between working days and non-working days?
> ![Total Rental by Day](/1/image_3.png) ![Rental Volume by Day](/1/image_4.png)
> 
> Registered users demonstrate higher rental activity on working days compared to non-working days. In contrast, casual users show relatively higher rental activity on non-working days. This suggests differences in usage patterns between the two user segments. Registered users may be more likely to use the service as part of their weekday routines, while casual users may use it more frequently during weekends or holidays.

### 3. How does the number of bike rentals vary across different weather conditions?
> ![Average Daily Rental by Weather](/1/image_5.png)
> 
> The average number of daily rentals is highest during Clear weather, at approximately 2,438 rentals per day, followed by Misty conditions at 2,018 rentals per day. Meanwhile, Light Rain/Snow records the lowest average, with approximately 902 rentals per day. This indicates that rental activity tends to be higher under favorable weather conditions and lower during less favorable weather.

### 4. What is the relationship between temperature, humidity, wind speed, and the number of bike rentals?
> ![Scatter Plot Temperature](/1/image_6.png) ![Scatter Plot Humidity](/1/image_7.png)
> ![Scatter Plot Windspeed](/1/image_8.png) ![Correlation between Weathers](/1/image_9.png)
> 
> Temperature shows a moderately strong positive correlation with daily bike rentals (r = 0.63), indicating that rental activity tends to increase as temperature rises. In contrast, wind speed (r = -0.23) and humidity (r = -0.10) show weak to very weak negative correlations with daily rentals. These findings suggest that temperature has the strongest linear relationship with rental activity among the three environmental variables examined. However, correlation does not imply causation, and these relationships do not account for other factors that may influence rental activity.

## Conclusion
Based on the analysis of daily bike sharing data from 2011 to 2012, several key findings can be summarized:
1. **User Distribution**: Bike rentals are predominantly contributed by registered users, accounting for 81.2% of total rentals, while casual users contribute the remaining 18.8%.
2. **Rental Patterns**: Casual and registered users exhibit different rental patterns across working and non-working days. Registered users show higher rental activity on working days, whereas casual users are relatively more active on non-working days.
3. **Weather Conditions**: Daily rental activity varies across weather conditions. Clear weather records the highest average number of rentals (2,438 per day), while Light Rain/Snow records the lowest (902 per day).
4. **Environmental Factors**: Temperature has the strongest positive linear relationship with daily rentals (r = 0.63). Meanwhile, wind speed (r = -0.23) and humidity (r = -0.10) show weak to very weak negative relationships.

## Dashboard Previews
![Preview Dashboard](/1/Dashboard.gif)
![preview 1](previews/image.png)
![preview 2](previews/image-2.png)
![preview 3](previews/image-1.png)

