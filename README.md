# bank-marketing-ml
Coursework for CMP6202 by Tuhin Miah 24142323

## Project
This project looks at whether machine learning can predict if a bank customer will subscribe to a term deposit after receiving a marketing phone call.

I used Logistic Regression and Random Forest to compare how well two different models perform. I also tested Logistic Regression with and without call duration. Duration was removed from the final models because of the length of a call is only known after the call has finished.

## Dataset
The dataset used is the Bank Marketing dataset from the UCI Machine Learning Repository (ID:222).

Moro, S., Rita, P. and Cortez, P. (2014). https://archive.ics.uci.edu/dataset/222/bank+marketing

License: CC by 4.0

The dataset is included in this repository as bank_marketing.csv

## How to run the notebook
1. Open bank_marketing_analysis.ipynb in Google Colab using the Open in Colab badge.
2. Go to runtime and select Run all.
3. The notebook will download the dataset and run through the analysis. The model tuning section may take a little longer.

The CSV-saving cell uses google.colab, so this part only works when running the notebook in Google Colab.

## Files
- bank_marketing_analysis.ipynb : contains the code and analysis
- bank_marketing.csv : the dataset used for the project
- requirements.txt : lists the python libraries needed to run the notebook
