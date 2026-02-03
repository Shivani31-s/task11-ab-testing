# Task 11 – A/B Testing (Hypothesis Testing in Python)

## 📌 Project Overview
This project demonstrates how to perform A/B Testing on an e-commerce/marketing dataset to evaluate whether a new version (treatment group) performs better than the existing version (control group). The analysis is done using Python in Google Colab.

The goal is to make a data-driven business decision using statistical hypothesis testing.

---

## 🛠 Tools & Libraries Used
- Google Colab  
- Python  
- pandas  
- numpy  
- scipy  
- matplotlib / seaborn (for visualization)

---

## 📂 Dataset
A/B Testing (E-commerce Conversion) dataset with the following key columns:
- `user_id`  
- `group` (control / treatment)  
- `converted` (0 = not converted, 1 = converted)

---

## 🔍 Steps Performed
1. Loaded the dataset into Google Colab  
2. Split users into control and treatment groups  
3. Defined hypotheses:  
   - **H0:** No difference in conversion rate between control and treatment  
   - **H1:** Treatment group has a different (higher) conversion rate  
4. Calculated conversion rates for both groups  
5. Performed independent t-test to check statistical significance  
6. Calculated p-value and interpreted results  
7. Generated summary CSV file  
8. Wrote final business recommendation  

---

## 📈 Key Results
- Conversion rate comparison between control and test groups  
- P-value used to determine statistical significance  
- Final business recommendation based on hypothesis test  

---

## 📁 Repository Structure
