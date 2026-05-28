# amazon-discount-optimization
# Amazon Pricing Strategy Case Study: Discount Optimization

![Amazon Analytics](https://img.shields.io/badge/Data_Analysis-Amazon_Sales-orange?style=for-the-badge&logo=amazon)
![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Framework](https://img.shields.io/badge/Data_Science-Pandas%20%7C%20Seaborn%20%7C%20Matplotlib-green?style=for-the-badge)

## 📌 Project Overview
A conventional pricing assumption is that steeper discounts inevitably drive stronger buyer interest and higher market demand. This project challenges that notion through a data-driven investigation of **1,462 Amazon products**. 

By evaluating how pricing, discount brackets, and star ratings impact product engagement (measured by the total volume of customer reviews), this analysis uncovers counterintuitive findings regarding customer trust and perceived quality.

### 🛑 The Problem Statement
Many e-commerce merchants and pricing strategies operate on the assumptions that:
1. Larger discounts directly yield greater engagement.
2. Extreme discount percentages are critical to driving volume and demand.

---

## 💡 Key Observations & Insights
The analysis revealed a non-linear relationship between discounts and customer engagement. Specifically, products were classified into **Low (<10%)**, **Medium (10–30%)**, and **High (>30%)** discount groups.

* **The Sweet Spot:** Products with **Medium discounts (10-30%)** generate significantly higher engagement than those with high discounts.
* **Medium vs. High:** Engagement is **+114% higher** at moderate (Medium) discounts compared to high discounts.
* **Medium vs. Low:** Engagement is **+41% higher** at medium discounts compared to low discounts.

### 🔍 Why This Happens
* **The Trust Barrier:** Moderate discounts feel authentic and realistic to buyers.
* **Perceived Quality Degradation:** Drastic, extreme discounts (>30%) can serve as a negative signal, lowering the perceived quality or value of the product.
* **The True Driver:** Product ratings and historical customer trust drive conversion and engagement much more heavily than discount metrics alone.

---

## 📊 Data Breakdown & Metrics
The following table highlights the average log rating count (our core engagement metric) across the designated discount groups:

| Discount Group | Average Log Rating Count |
| :--- | :--- |
| **Medium (10% - 30%)** | 8.9046 |
| **Low (<10%)** | 8.5598 |
| **High (>30%)** | 8.1424 |


---

## 🛠️ Tech Stack & Dependencies
* **Language:** Python 3.x
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`

To set up the environment and interact with the notebook locally, install the required dependencies:
```bash
pip install -r requirements.txt
