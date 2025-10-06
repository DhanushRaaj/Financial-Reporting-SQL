# 💼 SQL-Driven Financial Reporting & Analysis System

![Financial Reporting Illustration](https://media.istockphoto.com/id/1288685052/photo/consulting-auditor-analyzing-financial-report-with-balance-sheet-income-statement-and-cash.jpg?s=612x612&w=0&k=20&c=J3VjBS1W42JXCtx8E9EMXP_3n_LSsFBOwDig5ltQDtU=)

---

## 📘 Overview

This project builds a **Financial Reporting and Analysis System** using **SQL**, integrating five key datasets:

- **General Ledger**  
- **Chart of Accounts**  
- **Territory**  
- **Calendar**  
- **Cash Flow**

These datasets are used to generate core financial reports:

- **Profit & Loss (P&L) Statement**  
- **Balance Sheet**  
- **Cash Flow Statement**

The system produces accurate, automated, and comparable reports directly from SQL queries.

---

## 🎯 Project Goal

Design and execute **SQL-based financial reports** that deliver precise and timely insights into business performance, including:

- Profit & Loss Statements  
- Balance Sheets  
- Cash Flow Statements  

---

## 🧰 Tools Used

**Microsoft Azure Data Studio** – used for SQL querying, visualization, and report validation.

---

## 📂 Full Code

👉 [View Source Code](./SQLQuery_finance.sql)

---

## 📊 A. Profit & Loss Statement

### 1. Pivot Table: Profit & Loss (2018–2020)
![Profit & Loss Pivot](./image/pl2.png)

**Comparison: SQL Query vs Excel Result**  
![Excel P&L Comparison](./image/excel_pl1.png)

### 2. P&L by Country (France, 2018–2020)
![P&L France](./image/pl3.png)

**Comparison: SQL Query vs Excel (France)**  
![Excel France Comparison](./image/excel_pl2.png)

### 3. Calculating P&L Related Values
![P&L Calculations](./image/excel_pl_all.png)

**Validation: SQL vs Excel**  
![P&L Validation](./image/excel_pl_all.png)

---

## 📈 B. Balance Sheet

### 1. Pivot Table: Balance Sheet (2018–2020)
![Balance Sheet Pivot](./image/bs1.png)

**Comparison: SQL Query vs Excel Result**  
![Excel Balance Sheet Comparison](./image/excel_bs1.png)

### 2. Calculating Balance Sheet Related Values
![Balance Sheet Calculations](./image/bs_all.png)

**Validation: SQL vs Excel**  
![Balance Sheet Validation](./image/excel_bs_all.png)

---

## 📉 C. Financial Ratios

**Key Financial Ratio Calculations:**  
![Ratios 1](./image/ratio1.png)  
![Ratios 2](./image/ratio2.png)  
![Ratios 3](./image/ratio3.png)

---

## 💰 D. Cash Flow Statement

### 1. Calculating Cash Flow Related Values
![Cash Flow Calculations](./image/CF.png)

### 2. Comparison: SQL Query vs Excel Result
![Excel Cash Flow Comparison](./image/excel_CF.png)

---

## ✅ Summary

This project demonstrates how **SQL** can be used for **financial data analysis**, automating report generation that aligns with **Excel-based validations** — ensuring transparency, accuracy, and scalability.
