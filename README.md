# Improved KNN Algorithm Based on Ensemble Methods and Correlation

## Overview

This repository contains an implementation of the improved K-Nearest Neighbors (KNN) algorithm based on ensemble methods and correlation, as described in the research paper ["An improved KNN algorithm based on ensemble methods and correlation"](An_improved_KNN_algorithm_based_on_ensemble_methods_and_correlation.pdf).

The approach enhances traditional KNN by:
- Creating multiple bootstrap samples of training data,
- Selecting positively correlated features with the target in each sample,
- Training multiple KNN classifiers on these selected feature subsets,
- Combining the predictions through majority voting to improve classification accuracy and efficiency.

## Features

- Bootstrap sampling to generate diverse training subsets
- Correlation-based feature selection per base classifier
- Ensemble voting for robust final predictions
- Clear modular Python code with explanations
- Example usage on the Iris dataset

## Installation

This project requires Python and the following packages:

- numpy
- pandas
- scikit-learn

You can install dependencies via:

