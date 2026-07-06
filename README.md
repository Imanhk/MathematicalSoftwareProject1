# Linear Regression Analysis: A Comprehensive Guide

## Overview

This document provides a comprehensive overview of regression analysis, with a particular focus on linear regression, its various types, and the underlying mathematical concepts. The content is designed to explain the relationship between dependent and independent variables, demonstrate how to build and interpret regression models, and highlight the importance of the correlation coefficient in assessing model fit.

This project was created as a Mathematical Software project at Amirkabir University of Technology (Tehran Polytechnic).

## Table of Contents

- [Introduction to Regression](#introduction-to-regression)
- [Dependent vs. Independent Variables](#dependent-vs-independent-variables)
- [What is Linear Regression?](#what-is-linear-regression)
- [Types of Linear Regression](#types-of-linear-regression)
  - [Simple Linear Regression](#simple-linear-regression)
  - [Multiple Linear Regression](#multiple-linear-regression)
  - [Logistic Regression](#logistic-regression)
  - [Ordinal Regression](#ordinal-regression)
  - [Multinomial Regression](#multinomial-regression)
- [Ordinary Least Squares (OLS)](#ordinary-least-squares-ols)
- [The Correlation Coefficient](#the-correlation-coefficient)
- [Example: Calculating the Correlation Coefficient](#example-calculating-the-correlation-coefficient)
- [References](#references)

## Introduction to Regression

Regression is a statistical analysis method used to **identify the relationship between a dependent (target) variable and one or more independent (predictor) variables**. It is widely used in economics, finance, and business to analyze the strength of relationships and to make predictions.

The core idea is to understand and quantify how changes in the independent variables affect the dependent variable.

**Key Concepts:**
- **Dependent Variable (Y):** The primary variable we want to understand or predict.
- **Independent Variable (X):** The factor(s) that are believed to cause or influence changes in the dependent variable.

![Simple Linear Regression Example](green-data-points.png.webp)

## Dependent vs. Independent Variables

A clear distinction between these variables is fundamental to regression analysis.

- **Dependent Variable (Response/Output):** This is the outcome we are trying to explain or forecast. It is considered the "effect."
- **Independent Variable (Predictor/Feature):** This is the "cause." It is the variable that drives changes in the dependent variable. There can be one or multiple independent variables.

## What is Linear Regression?

**Linear regression** is a statistical method used to model the relationship between a dependent variable and one or more independent variables by fitting a linear equation to the observed data. The process involves finding the "best-fitting" straight line, also known as the **regression line**.

![Scatter Plot and Regression Line](data-points-and-line.png.webp)

### Example: Mobile Phone Usage

Consider a study to see if there is a relationship between age and the number of text messages sent during a class. This is a classic example of simple linear regression.

**Sample Data:**

| Age (x) | Messages Sent (y) |
|---------|-------------------|
| 17      | 35                |
| 18      | 27                |
| 20      | 29                |
| 22      | 23                |
| 27      | 18                |

![Scatter Plot for the Example](scatter-plot-sample.png.webp)

## Types of Linear Regression

The type of regression used depends on the nature of the problem, particularly the number of independent variables and the type of dependent variable.

### Simple Linear Regression

This is the simplest form, with exactly **one independent variable (X)** and one dependent variable (Y). The relationship is modeled by a straight line.

**Formula:**
$$Y = a + bX + u$$

- `Y` = Dependent Variable
- `X` = Independent Variable
- `a` = y-intercept
- `b` = Slope
- `u` = Error term (residual)

### Multiple Linear Regression

This involves **two or more independent variables (X)** to explain a single dependent variable (Y). This is more realistic as most real-world outcomes are influenced by multiple factors.

**Formula:**
$$Y = a + b_{1} X_{1} + b_{2} X_{2} + b_{3} X_{3} + \ldots + b_{t} X_{t} + u$$



### Logistic Regression

Used when the dependent variable is **binary** (e.g., yes/no, true/false, click/no-click).

### Ordinal Regression

Used when the dependent variable is **ordinal** (e.g., a rating from 1 to 5). The categories have a natural order but are not continuous.

### Multinomial Regression

Used when the dependent variable is **categorical** and has more than two categories with no inherent order (e.g., predicting a person's favorite color among several options).

![Simple vs. Multiple Regression](diagrams-in-yellow-background.png.webp)

## Ordinary Least Squares (OLS)

**Ordinary Least Squares (OLS)** is the standard method for estimating the unknown parameters in a linear regression model. It works by minimizing the sum of the squared differences (errors) between the observed values and the predicted values. OLS is the foundation for solving both simple and multiple linear regression models.

## The Correlation Coefficient

The **Pearson Correlation Coefficient (r)** is a measure of the strength and direction of the linear relationship between two variables. It ranges from -1 to 1.

**Formula:**
$$r = \frac{\sum z_{x} z_{y}}{n - 1}$$


Where:
- `zₓ` = Standardized value of x
- `zᵧ` = Standardized value of y
- `n` = Sample size

**Interpretation:**
- `r = 1`: Perfect positive linear relationship.
- `r = -1`: Perfect negative linear relationship.
- `r = 0`: No linear relationship.
- `r > 0`: Positive relationship (as x increases, y tends to increase).
- `r < 0`: Negative relationship (as x increases, y tends to decrease).

## Example: Calculating the Correlation Coefficient

Using the data from the mobile phone usage example, we can calculate the correlation coefficient to see if age and messages sent have a linear relationship.

**Step-by-step Summary:**

1.  **Calculate the means:**
    - `μₓ` (mean age) = 20.8
    - `μᵧ` (mean messages) = 26.4

2.  **Calculate the standard deviations:**
    - `sₓ` (std dev of age) = 3.96
    - `sᵧ` (std dev of messages) = 6.39

3.  **Calculate `zₓ` and `zᵧ` scores** for each data point.

4.  **Apply the formula for `r`**:
$$r = \frac{(-0.96)(1.35) + (-0.7)(0.09) + (-0.2)(0.41) + (0.3)(-0.53) + (1.56)(-1.31)}{4}$$
$$r = -0.91$$


**Conclusion:** The correlation coefficient `r = -0.91` indicates a **strong, negative linear relationship**. This means that as age increases, the number of text messages sent tends to decrease.

## References

1.  A. R. Bad, "Types of Regression Methods," *Faradars Blog*, 2025. [Online].
2.  A. R. Bad, "Correlation Coefficient," *Faradars Blog*, 2025. [Online].
3.  A. R. Bad, "Covariance and its Calculation," *Faradars Blog*, 2025. [Online].
4.  M. Yousefi, "What is Standard Deviation?," *Faradars Blog*, 2025. [Online].
5.  F. Sakaki, "What is Regression?," *Faradars Blog*, 2025. [Online].

---
*This project was completed for the Mathematical Software course at Amirkabir University of Technology, under the supervision of Dr. Amin Hosseingholizadeh.*
