# Overview

This project develops an end-to-end Big Data analytics pipeline to analyze hotel booking behavior and predict booking cancellations using **Apache Hadoop**, **Apache Spark**, and **Spark MLlib**.

The project goes beyond building a machine learning model by integrating distributed data storage, large-scale data processing, SQL analytics, predictive modeling, and real-time streaming. The objective is to help hotels understand customer booking behavior, reduce cancellation-related revenue loss, and support data-driven operational decisions.

---

# Business Questions

This project aims to answer the following business questions:

### Customer Behavior

- Which customer characteristics are associated with higher cancellation rates?
- How does lead time affect booking cancellations?
- Which market segments contribute the most bookings?
- Which countries generate the highest number of reservations?

### Hotel Operations

- Which room types are booked most frequently?
- Which months have the highest booking demand?
- How does Average Daily Rate (ADR) vary across hotels and customer segments?
- Which booking channels generate the most reservations?

### Revenue & Cancellation

- What is the overall booking cancellation rate?
- Which customer groups are more likely to cancel?
- Which factors should hotels monitor to reduce revenue loss?
- Can booking cancellations be accurately predicted before customer arrival?

---

# Dataset

The project uses the **Hotel Booking Demand** dataset published by Nuno Antonio, Ana Almeida, and Luis Nunes (2019).

### Dataset Summary

- **119,390 booking records**
- **32 features**
- Data collected from:
  - Resort Hotel
  - City Hotel
- Booking period:
  - July 2015 – August 2017

The dataset includes customer demographics, reservation information, room details, booking channels, pricing, and cancellation status.

Dataset can be found in this link: https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand/data

---

# Data Preprocessing

The preprocessing pipeline includes:

- Missing value handling
- Categorical feature encoding
- Feature vectorization
- Data validation
- Class imbalance analysis
- Preparing data for Spark MLlib

All preprocessing steps were performed within the Apache Spark ecosystem to support distributed machine learning.

---

# Exploratory Data Analysis (EDA)

Exploratory analysis was conducted using Spark SQL to better understand booking behavior before building predictive models.

The analysis covers:

- Booking distribution by hotel type
- Monthly booking trends
- Customer country distribution
- Market segment analysis
- Booking channel performance
- Room type popularity
- Average Daily Rate (ADR) analysis
- Booking cancellation distribution
- Revenue estimation
- Lead time analysis

These analyses provide business context and identify patterns that contribute to hotel booking cancellations.

---

# Machine Learning

The project formulates booking cancellation prediction as a **binary classification problem**.

### Models Evaluated

- Logistic Regression
- Random Forest Classifier
- Gradient Boosted Trees (GBTClassifier)

Hyperparameter tuning was performed to improve model performance before selecting the final model.

---

# Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

The best-performing model was selected based on overall predictive performance and its ability to identify bookings with high cancellation risk.

---

# Real-Time Analytics

To extend the analytical pipeline beyond batch processing, the project incorporates real-time streaming technologies.

Components include:

- Apache Kafka Producer
- Apache Kafka Consumer
- Spark Structured Streaming

Streaming analytics enable continuous monitoring of hotel booking events and operational metrics as new data arrives.

---

# Key Insights

### Customer Insights

- Long lead times are associated with higher booking cancellation risk.
- Customer booking behavior varies significantly across market segments and booking channels.
- Certain customer groups consistently exhibit higher cancellation rates.

### Operational Insights

- Booking demand changes considerably across different months.
- Room preferences differ between hotel types.
- Customer acquisition channels have different cancellation behaviors.

### Predictive Insights

- Machine learning models can effectively identify bookings likely to be canceled before customer arrival.
- Predictive analytics enables hotels to implement proactive strategies such as targeted confirmations, dynamic pricing, and overbooking management.

---

# Project Outcomes

This project demonstrates how modern Big Data technologies can be integrated with machine learning to solve real-world business problems in the hospitality industry.

By combining distributed storage, large-scale data processing, SQL analytics, predictive modeling, and streaming analytics, the project provides a complete end-to-end solution for understanding hotel booking behavior and reducing cancellation-related revenue loss.
