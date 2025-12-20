## introduction ##

 As a stakeholder 
Consumers often struggle to identify cars that offer the best balance between price, performance, fuel type, and seating capacity. Differences in engine or battery capacity, horsepower, acceleration, top speed, and fuel type make comparisons across manufacturers challenging. This project aims to build a predictive classification model that can categorize cars into value-for-money classes (e.g., low, medium, high) based on their technical specifications and price. By leveraging this model, buyers can make data-driven predictions about a vehicle’s value before purchase, supporting more informed decision-making.

## Data PREPARTION ##

Data source : Car dataset (2025) from Kaggle.

The goal : Build  a predictive classification model to categorize vehicles into value for money classes  which are Low, Medium and High.

## Steps users need to take to use the model ##
1. Collect or Prepare Input Data
As a user, you need to provide the model with a car’s features.

2. Preprocessing Steps (Handled by Model)
The model expects inputs in a consistent format. Preprocessing might include:
Encode categorical variables
Fuel Type → One-hot encoding or label encoding
Scale numeric features (if required by the algorithm)
Engine capacity, horsepower, speed, acceleration
Check for missing values
Fill or prompt the user to enter them

3. Predict the Class.Once the input is ready, the user runs the prediction:The model takes the preprocessed features as input.It outputs a class label:
Low Value → Price is high relative to performance/features
Medium Value → Balanced performance and price
High Value → Excellent performance relative to price
4. Interpretation / Next Steps for the User
The user can then:
Compare multiple cars and see which class each falls into.
Focus on High Value cars to get the best performance for the price.
Use it as a decision-support tool before buying or recommending vehicles.

## Insights ##
- Random forest
Accuracy: 0.80
Macro F1: 0.80
CV Mean F1: 0.675

- Decision Tree
Accuracy: 0.66
Macro F1: 0.67
CV Mean F1: 0.52

- Decision Tree
Accuracy - 0.76
Macro F1 - 0.76

- The Random Forest is the best model.

![alt text](image.png)

## What the Confusion Matrix Is Saying ##

Actual Low Value cars

60 correctly predicted as Low 

4 mislabeled as Medium

14 mislabeled as High (this is the main risk here)

Insight:
The model is good at identifying Low-value cars, but some Low-value cars look “High” on specs, so the model occasionally overestimates value.

Actual Medium Value cars

51 correctly predicted as Medium 

10 pushed down to Low

17 pushed up to High

 Insight:
Medium is the hardest class — expected.
Medium sits between two extremes, so overlap is natural.
This is not a failure; it’s a data reality.

Actual High Value cars (MOST IMPORTANT)

68 correctly predicted as High 

Only 6 misclassified as Low

6 misclassified as Medium

This is excellent.

Why this matters:
From a buyer’s perspective, missing a High-value car is worse than slightly mislabeling Medium.
Your model rarely misses true High-value cars.

This aligns with your recall ≈ 0.79 for High.

 Business-Level Interpretation (Use This)

The Random Forest model is particularly effective at identifying high value-for-money vehicles, correctly classifying the majority of high-value cars with minimal risk of underestimation. Most classification errors occur between adjacent categories (Low ↔ Medium or Medium ↔ High), which is acceptable given the overlapping nature of vehicle specifications.