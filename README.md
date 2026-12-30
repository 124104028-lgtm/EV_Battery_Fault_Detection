# EV Battery Fault Detection Using Machine Learning

## Project Overview

This project uses a Random Forest machine learning model to identify
abnormal EV battery conditions from voltage, current, and temperature
readings.

## Conditions Detected

-   Normal
-   Overcharging
-   Overheating
-   Overdischarging

## Tools and Libraries

-   Python
-   NumPy and Pandas
-   Matplotlib and Seaborn
-   Scikit-learn
-   Joblib

## How It Works

1.  A sample dataset is generated for the four battery conditions.
2.  Voltage, current, and temperature are used as input features.
3.  The dataset is split into training and testing sets.
4.  A Random Forest classifier is trained and evaluated.
5.  New readings can be entered to predict the battery condition.

## Run the Project

Open `EV_Battery_Fault_Detection.ipynb` in Google Colab or Jupyter
Notebook and run the cells in order.

## Important Note

The dataset used in this project is synthetically generated for learning
and demonstration. The model has not been validated with real EV battery
data and should not be used for actual battery safety monitoring.
