# Vehicle Dataset Analysis and Regression Modeling

## Overview

This project focuses on exploratory data analysis and predictive modeling using a vehicle dataset.

The objective was to investigate relationships between vehicle attributes, fuel consumption, emissions,
and technical specifications while applying statistical analysis and regression techniques.

## Dataset

The dataset used in this project is included in this repository as `vehicles.csv`.

It contains detailed information about vehicle fuel economy, emissions, engine specifications, fuel types, 
vehicle classes, and other technical characteristics.

Some of the key attributes analyzed in this project include:

* `comb08` – combined fuel economy (MPG)
* `city08` – city fuel economy (MPG)
* `highway08` – highway fuel economy (MPG)
* `co2TailpipeGpm` – tailpipe CO₂ emissions (grams per mile)
* `cylinders` – number of engine cylinders
* `displ` – engine displacement
* `fuelType1` – primary fuel type
* `year` – vehicle model year

The dataset is stored in the project root directory and is loaded directly by the analysis script.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## Project Goals

* Data cleaning
* Data preprocessing
* Exploratory Data Analysis (EDA)
* Correlation analysis
* Statistical analysis
* Data visualization
* Regression modeling

## Data Preparation

Several preprocessing steps were performed:

* Missing value handling
* Feature selection
* Outlier inspection
* Data transformation
* Correlation analysis
* Removal of irrelevant attributes

## Statistical Methods Applied

The project includes the application of several statistical techniques:

* Descriptive statistics (mean, median, variance, standard deviation)
* Correlation analysis
* Probability estimation
* Confidence interval estimation
* Hypothesis testing
* Linear regression
* Multiple linear regression
* Nonlinear regression

## Visualizations

The project includes visual representations of:

* Feature distributions
* Correlation matrices
* Relationships between variables
* Scatter plots
* Histograms
* Regression trend visualizations

## Models Implemented

### Linear Regression

Used as a baseline model to understand linear relationships between variables.

### Multiple Linear Regression

Used to improve predictive performance by incorporating multiple predictors simultaneously.

### Nonlinear Regression

Implemented to capture more complex relationships within the dataset and improve model fitting.


## Future Improvements

* Hyperparameter tuning
* Additional feature engineering
* Cross-validation


## Running the Project

1. Clone or download the repository.
2. Ensure that `vehicles.csv` is located in the project root directory.
3. Run the Python script or open the Jupyter Notebook.
4. Execute the cells to reproduce the analysis, visualizations, and regression models.
