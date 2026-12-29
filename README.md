# Decision tree from scratch

**Question:** how can a bank's customer data be classified with a tree built without a ready-made library?

**Method:** bucketing of the features, entropy-based splits, a chi-square test and cross-validation. `EX3_tamirleventer.pdf` discusses (in Hebrew) how boosting can combine trees and neural networks.

**To run:** `python EX3_tamirleventer.py`, with a `bank.csv` file beside it (not included here).

---

## Original notes

# 🌳 Decision Tree & Boosting Implementation

This project implements **decision tree models**, **entropy calculations**, and **boosting techniques** for improved classification.

## 📂 Project Structure
- 📝 **EX3_tamirleventer.py**: 
  - **Preprocessing data from bank.csv**
  - **Bucketing categorical and numerical variables**
  - **Entropy & χ² calculations**
  - **Decision tree implementation**
  - **Boosting integration**
- 📄 **EX3_tamirleventer.pdf**: Explanation of boosting algorithms and decision tree enhancements.

## 🔧 Technologies Used
- **Python (pandas, numpy, scipy, matplotlib)**
- **Decision Trees with Entropy & Information Gain**
- **Boosting Techniques for Hybrid Learning**

## 🚀 How to Run
To execute the program:
```sh
python EX3_tamirleventer.py
