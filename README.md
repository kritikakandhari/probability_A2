# Assignment-1  
Learning Probability Density Function using Roll-Number-Parameterized Non-Linear Model

---

## Introduction
In this assignment, we study how a probability density function can be learned from real air quality data.  
The NO₂ (Nitrogen Dioxide) concentration values are taken from an air quality dataset and transformed using a roll-number-based non-linear function. After transformation, a Gaussian-type probability density function is fitted to the data.

---

## Dataset
- Dataset: India Air Quality Data  
- Source: Kaggle  
- Link: https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data  
- Feature used: NO2  

---

## Objective
The main objectives of this assignment are:
1. To apply a non-linear transformation to NO₂ values based on the university roll number  
2. To learn the parameters of a probability density function from the transformed data  
3. To estimate and report the parameters μ, λ, and c  

---

## Roll Number Details
- University Roll Number: **102316122**

The parameters used in the transformation are calculated as:
- \( a_r = 0.05 \times (r \bmod 7) = 0.20 \)
- \( b_r = 0.3 \times (r \bmod 5 + 1) = 0.9 \)

---

## Step 1: Non-Linear Transformation
Each NO₂ value \( x \) is transformed into \( z \) using the formula:
\[
z = x + a_r \sin(b_r x)
\]

This step introduces non-linearity into the data, which helps in modeling real-world pollution data more realistically.

---

## Step 2: Probability Density Function
The transformed variable \( z \) is modeled using the following probability density function:
\[
\hat{p}(z) = c \cdot e^{-\lambda (z-\mu)^2}
\]

The parameters are estimated as follows:
- Mean (μ): calculated as the average of transformed values  
- Variance (σ²): calculated from transformed values  
- Lambda (λ): \( \lambda = \frac{1}{2\sigma^2} \)  
- Normalization constant (c): \( c = \sqrt{\frac{\lambda}{\pi}} \)  

This ensures that the total probability integrates to 1.

---

## Implementation
- Platform used: Google Colab  
- Programming language: Python  
- Libraries used:
  - numpy  
  - pandas  
  - matplotlib  
  - zipfile  

The dataset is first extracted from a zip file, cleaned, transformed, and then used to estimate the PDF parameters.

---

## Results
The final output of the program includes:
- Estimated values of μ, λ, and c  
- A plot of the learned probability density function  

These parameter values are submitted as part of the assignment.

---

## Conclusion
Through this assignment, we learned how non-linear transformations and basic statistical estimation techniques can be used to model real-world air quality data using probability density functions.

---

