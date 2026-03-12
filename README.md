## MBTA Real-Time Data Pipeline & Delay Prediction System

This project builds an end-to-end cloud data pipeline for MBTA transit data, integrating real-time APIs, automated orchestration, data warehousing, machine learning, and interactive dashboards to analyze and predict service delays.

The system automates data ingestion from MBTA APIs, transforms nested JSON data into structured datasets, and uses machine learning models to predict transit delays and identify high-risk routes.

## Project Overview

Public transit delays impact thousands of riders daily. However, analyzing transit reliability is challenging because:

MBTA API data is nested and fragmented

Data sources are spread across multiple endpoints

Real-time monitoring and predictive insights are limited

Manual ETL processes are inefficient and not scalable

This project builds an automated cloud pipeline that ingests, processes, and analyzes MBTA transit data in real time to support predictive insights and operational decision-making. 

## Key Objectives

The primary goals of this project were to:

Automate ingestion of MBTA API data

Build a unified data warehouse

Create a machine learning-ready dataset

Predict transit delays using ML models

Develop an interactive dashboard for delay insights

## System Architecture

The pipeline follows a modern cloud data engineering architecture.

## Data Flow
MBTA API
   ↓
Airflow DAG 1 (Extract → GCS)
   ↓
Airflow DAG 2 (Trigger Cloud Function)
   ↓
Cloud Function (JSON Flattening)
   ↓
BigQuery External Tables
   ↓
BigQuery Native Tables
   ↓
Machine Learning Models
   ↓
Streamlit Dashboard

The goal of this architecture is to automate ingestion, transformation, and analytics workflows for MBTA transit data. 

## Pipeline Development Phases

The project evolved across three development stages.

Phase 1 – Manual ETL

Local Python scripts

Manual data uploads

Limited API feeds

Phase 2 – Automated Airflow Pipeline

DAG-based scheduling

Automated data ingestion

Error logging

Final Phase – Fully Orchestrated Cloud Pipeline

Continuous ingestion

Unified real-time data warehouse

ML-ready datasets

Dashboard analytics

This final pipeline integrates 13+ MBTA datasets into a unified analytical model. 

## Data Model

The final dataset contains:

150,000+ rows

80+ columns

Data merged from 13 different MBTA APIs

The unified model integrates multiple sources including:

routes

stops

trips

schedules

alerts

predictions

route patterns

vehicle positions

This structure creates a machine-learning-ready fact table for transit delay modeling. 

## Machine Learning Model

The machine learning component predicts service alerts based on delay duration and weather conditions.

Target Variable

Multi-class delay classification:

Delay Category	Definition
On Time	< 5 minutes
Minor Delay	5–15 minutes
Major Delay	> 15 minutes
Models Tested
Model	Accuracy	F1 Score
Linear Regression	0.8167	0.5175
Random Forest	0.8166	0.4838
XGBoost	0.7625	0.5446

After hyperparameter tuning:

Accuracy: 0.784

F1 Score: 0.598

Recall: 0.69 

BA882 PPT

Key Model Insights

The model identifies structural patterns in transit delays.

Top predictive features include:

Route ID

Time of day

Average delay

Event frequency

Weather conditions

For example, Route 1 had the highest predicted risk score (96%), driven by its high average delay. 

## Interactive Dashboard

A Streamlit dashboard was built to visualize transit performance.

Features

Historical Trend Analysis

Identifies delay patterns across 99+ MBTA routes.

Multi-Factor Filtering

Route ID

Time of day

Weather conditions

Service Reliability Metrics

Average delay times

Alert frequencies

Delay hotspots

The dashboard allows operators to identify chronic service issues and explore root causes interactively. 

## Challenges

Several challenges were encountered during development:

Infrastructure Constraints -

Google Cloud Shell disk limits (5GB) caused pipeline crashes due to accumulated logs.

Data Availability -

Some MBTA API fields provide live data only, limiting historical model training.

Data Quality Issues -

Extreme outliers such as negative delays required statistical filtering.

These challenges required additional engineering for data cleaning and system stability. 

## Project Impact

The final system:

Automates ingestion from 13+ MBTA APIs

Processes 150K+ records continuously

Provides a clean ML-ready warehouse

Enables delay prediction and risk scoring

Supports data-driven transit operations

This solution transforms MBTA operations from reactive delay management to proactive delay prediction. 

## Technologies Used

Python
Apache Airflow
Google Cloud Platform (GCP)
Google Cloud Storage (GCS)
BigQuery
Cloud Functions
Streamlit
XGBoost
Scikit-learn
Pandas

## BA882 Team 10

Aparna Kalla

Jaynender Singh

Jeonghee (Christina) Son

Sai Nruthya Vaka 

## Future Improvements

Potential future enhancements include:

Real-time delay prediction APIs

Streaming pipelines with Kafka or Pub/Sub

Deep learning models for delay prediction

Deployment of the dashboard for public rider access
