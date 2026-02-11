# Fuel Inventory & Investment Analysis: Optimizing Gas Station Operations

## 📖 Executive Summary

Efficient inventory management is critical for gas stations to balance the cost of holding fuel against the risk of stockouts (lost sales). This project analyzes historical transaction and inventory data to evaluate current operational efficiency. Furthermore, it builds a financial investment model to assess the economic feasibility of installing an additional underground storage tank.

**Key Result:**  
The analysis confirmed that the capital investment is financially viable, yielding a projected **Net Present Value (NPV) ROI of 30.6%** over a 5-year horizon, while significantly reducing the frequency of fuel shortages.

Replace the input CSV paths in the notebook with your own datasets.

## 🔒 Data Privacy Notice

**Note on Dataset:**  
The data used in this analysis was provided by the course instructor for academic purposes and contains proprietary operational details. Due to legal and confidentiality agreements, the raw dataset (`Inventory.csv`, `Sales.csv`, etc.) cannot be shared publicly in this repository.

The code in this repository demonstrates the analytical methodology and modeling logic used to derive insights.

## 💼 Business Problem

The gas station faces two primary challenges:

**Inventory Shortages**  
Recurring fuel stockouts during peak demand periods lead to lost revenue and diminished customer loyalty.

**Investment Decision**  
Management is considering a capital expenditure (CapEx) to install a new fuel tank. The key question is whether the reduction in lost sales (opportunity cost) justifies the upfront installation and ongoing maintenance costs.

## 🛠️ Methodology

We employed a data-driven approach using Python:

### 1. Exploratory Data Analysis (EDA) & Cleaning

- **Data Merging:** Integrated disparate datasets (Delivery, Inventory, Sales) into a unified time-series view  
- **Shortage Detection:** Developed algorithms to identify timestamps where inventory dropped below critical thresholds relative to demand

### 2. Operational Optimization

- **Safety Stock Analysis:** Calculated optimal safety stock levels based on demand volatility and lead times  
- **Reorder Point:** Established dynamic reorder points to trigger deliveries before stockouts occur

### 3. Financial Modeling (CapEx Evaluation)

We built a discounted cash flow (DCF) model to evaluate the new tank investment:

- **Cost Assumptions:** Installation cost, annual maintenance, and cost of capital (discount rate)  
- **Revenue Benefits:** Estimated the value of *Recovered Sales* (sales that would otherwise be lost)  
- **Metrics:** Computed Net Present Value (NPV) and Return on Investment (ROI) over 5 years

## 📊 Key Findings

### Financial Viability

- **NPV ROI:** 30.6% (accounting for the time value of money)  
- **Simple ROI:** 38.5%

**Conclusion:**  
The investment generates positive cash flow and is financially justified.

### Operational Improvement

- The additional capacity effectively buffers against demand spikes  
- Proposed reorder thresholds are projected to reduce stockout events by approximately **40%**

## 💻 Tech Stack

- **Language:** Python  
- **Data Manipulation:** Pandas, NumPy  
- **Visualization:** Matplotlib, Seaborn  
- **Financial Analysis:** Custom DCF (Discounted Cash Flow) algorithms

**P.S.** This project was completed as part of the **"Python for Data Analysis"** curriculum at  
**Johns Hopkins Carey Business School (Team 19)**.
