HOUSEHOLD ENERGY CONSUMPTION ANALYSIS
This project uses machine learning to analyze energy usage data and provide insights into billing and consumption patterns.

1. Project Findings
Linear Regression (Bill Prediction)
Goal: Predict the next month's bill based on energy consumed (kWh).

Result: The model successfully identified a linear trend. By calculating the Mean Squared Error (MSE), we confirmed that energy usage is a highly reliable predictor for the final bill amount.

Insight: This allows users to estimate their utility costs before the bill arrives.

Logistic Regression (Usage Classification)
Goal: Classify days as either "High Usage" or "Low Usage."

Result: Using features like the number of appliances and peak hour usage, the model achieved an accuracy of [Insert your Accuracy % here].

Evaluation: The Confusion Matrix shows that the model is effective at identifying high-demand days, which can help in planning energy-saving measures.

2. How to Run
Open the mlbillpredict0.ipynb file in Google Colab.

Upload household_dataset.csv to the session storage.

Run all cells to generate the predictions and the confusion matrix.
