# 🛒 Vrindavan Store — Annual Sales Data Analytics Project

![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)
![Year](https://img.shields.io/badge/Data%20Year-2022-blue?style=flat)

## 📌 Project Overview

An end-to-end **Excel-based Data Analytics project** for **Vrindavan Store**, an online retail business that sells across multiple channels (Amazon, Flipkart, Myntra, etc.). The goal was to analyze their 2022 sales data, build an interactive dashboard, and deliver actionable business insights to help grow sales in 2023.

---

## 🎯 Business Problem / Objective

> *"Analyze Vrindavan Store's sales data to create an Annual Sales Report for 2022, so the business can better understand its customers and plan growth strategies for 2023."*

---

## 📂 Dataset

- **Source:** Vrindavan Store internal sales data
- **Format:** Microsoft Excel (.xlsx)
- **Scope:** Full year 2022 (January – December)
- **Key Columns:**

| Column | Description |
|---|---|
| `Index` | Serial number |
| `Order ID` | Unique order identifier |
| `Customer ID` | Unique customer identifier |
| `Gender` | Customer gender |
| `Age` | Customer age |
| `Date` | Order date |
| `Status` | Order status (Delivered, Returned, Refunded, Cancelled) |
| `Channel` | Sales platform (Amazon, Flipkart, Myntra, etc.) |
| `Category` | Product category |
| `Size` | Product size |
| `Quantity` | Number of items ordered |
| `Currency` | Currency (INR) |
| `Amount` | Order value |
| `City` | Customer city |
| `State` | Customer state |

---

## 🛠️ Project Workflow

### 1. 🔍 Data Understanding
- Reviewed all columns to understand data types and structure
- Verified alignment with the business problem

### 2. 🧹 Data Cleaning
- **Gender column:** Standardized inconsistent values (`M` → `Men`, `W` → `Women`) using Find & Replace
- **Date column:** Verified date range (Jan–Dec 2022), no outliers found
- **Size column:** Standardized size entries to numeric format where applicable
- **All columns:** Checked for null values and duplicates
- **Status / Channel / Category:** Verified no missing or invalid entries

### 3. ⚙️ Data Processing
Created two new calculated columns:

| New Column | Formula Used | Description |
|---|---|---|
| `Age Group` | `IF(Age > 50, "Senior", IF(Age <= 30, "Teenager", "Adult"))` | Groups customers by age bracket |
| `Month` | `TEXT(Date, "MMM")` | Extracts month name from order date |

### 4. 📊 Data Analysis & Visualization
Built **Pivot Tables** and **Pivot Charts** to answer key business questions:

| Chart | Type | Insight |
|---|---|---|
| Sales & Orders by Month | Combo Chart (Bar + Line) | Identifies peak sales months |
| Men vs Women Sales | Pie Chart | Compares gender-wise sales share |
| Order Status Breakdown | Pie Chart | Shows delivery, return, refund, cancellation rates |
| Top 5 States by Sales | Horizontal Bar Chart | Identifies top-performing states |
| Age Group vs Gender Orders | Clustered Column Chart | Shows purchasing behavior by segment |
| Channel-wise Sales Contribution | Pie Chart | Shows platform-wise revenue share |

### 5. 📋 Interactive Dashboard
- All charts consolidated onto a single **Dashboard sheet**
- **Slicers** added for: `Month`, `Channel`, `Category`
- All slicers connected to all Pivot Tables via **Report Connections**
- Selecting any slicer value dynamically updates all charts simultaneously

---

## 💡 Key Insights

1. 📅 **March** recorded the highest sales and order volume in 2022
2. 👩 **Women** account for ~65% of total sales — significantly more than men (~35%)
3. ✅ The majority of orders were **successfully delivered**
4. 🗺️ **Top 5 states** by sales: Maharashtra, Karnataka, Uttar Pradesh, Telangana, Tamil Nadu
5. 👩‍💼 **Adult women (age 30–49)** are the most active customer segment (~35% of all orders)
6. 🛍️ **Amazon** leads with ~35% of total sales, followed by Flipkart and Myntra — together contributing ~80% of revenue

---

## ✅ Final Recommendation

> **To improve Vrindavan Store's sales in 2023:**
>
> Target **women customers aged 30–49** residing in **Maharashtra, Karnataka, and Uttar Pradesh** with targeted **ads and exclusive coupons/offers** on **Amazon and Flipkart**.

---

## 📁 Project Structure

```
vrindavan-store-analytics/
│
├── Vrindavan_Store_Data.xlsx       # Raw + cleaned dataset
│   ├── Sheet1 (Raw Data)           # Original + cleaned data with new columns
│   ├── Sales vs Orders             # Pivot Table + Combo Chart
│   ├── Men vs Women                # Pivot Table + Pie Chart
│   ├── Order Status                # Pivot Table + Pie Chart
│   ├── Top 5 States                # Pivot Table + Bar Chart
│   ├── Age vs Gender               # Pivot Table + Column Chart
│   ├── Channel Sales               # Pivot Table + Pie Chart
│   └── Dashboard                   # Final interactive dashboard with slicers
│
└── README.md                       # Project documentation
```

---

## 🧰 Tools Used

- **Microsoft Excel** — Data Cleaning, Pivot Tables, Pivot Charts, Slicers, Dashboard

---

## 📈 Skills Demonstrated

- ✅ Data Cleaning & Standardization
- ✅ Data Processing & Feature Engineering (Age Group, Month columns)
- ✅ Exploratory Data Analysis (EDA)
- ✅ Data Visualization (6 chart types)
- ✅ Dashboard Design with dynamic slicers
- ✅ Business Insight Generation & Reporting

---

<img width="1886" height="707" alt="image" src="https://github.com/user-attachments/assets/de008145-bd77-4832-b8ac-1d5fc91b9155" />

