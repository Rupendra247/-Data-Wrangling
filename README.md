Data Wrangling — Cleaning Messy Data
Real-world data is almost never clean. Before we can perform any meaningful analysis, extract metrics, or train machine learning models, we have to audit, transform, and structure it. This essential lifecycle is known as data wrangling.

This project provides a practical, step-by-step implementation of standard data wrangling methods applied to a messy patient survey dataset. It acts as an operational guide for detecting categorization errors, evaluating mathematical skewness, and strategically handling missing records using Python.

Project Overview
While predictive modeling receives a lot of attention, up to 85% of a data professional's lifecycle is consumed by data cleaning and feature preparation. Skipping or rushing this phase results in the foundational programming law: Garbage In, Garbage Out.

This repository features a localized Jupyter Notebook (data-wrangling-basics.ipynb) designed to highlight and patch standard data anomalies using Python's leading data science frameworks (pandas, numpy, and matplotlib).

Data Vulnerabilities Addressed
The notebook explicitly breaks down how to systematically identify and correct four critical real-world data structural flaws:

Categorical Case Inconsistencies: Handling text responses written in varied casing models (e.g., "Male", "male", "MALE"), which programming compilers register as completely independent data profiles.

Data Distribution Skewness: Identifying highly asymmetrical value frequencies (such as individual financial income data) where outlier entries inflate the mathematical mean, proving that the median serves as a better baseline metric for skewed profiles.

Missing Value Architecture (NaNs): Navigating unrecorded survey fields across numerical metrics, multi-class flags, and chronological data points.

Environment & System Requirements
To step through this project environment, you require Python 3 (version 3.12+ recommended) paired with the following installed dependencies:

Pandas: Handles data matrix ingestion, cleaning maps, and structural manipulation.

NumPy: Processes raw mathematical values, array calculations, and NaN logical indicators.

Matplotlib: Generates distribution plots, histograms, and data visual benchmarks.

you can installed the given dependencies directly through 
pip install pandas numpy matplotlib notebook

getting started 
1.clone the repo locally 
2.initialized your local jupyter interface 
  jupyter notebook
3.Open data-wrangling-basics.ipynb and step through each code cell to review data auditing processes, skew charts, and real-time data cleansing logic.