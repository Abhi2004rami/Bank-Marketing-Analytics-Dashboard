# 📊 Bank Marketing Analytics Dashboard

An interactive **Power BI Dashboard** built using the **Bank Marketing Dataset** to analyze customer demographics, marketing campaign performance, and deposit subscription trends. This dashboard provides actionable insights that help evaluate campaign effectiveness and customer behavior.

---

## 📌 Project Overview

The goal of this project is to transform raw banking marketing data into meaningful business insights through interactive visualizations. The dashboard helps stakeholders understand customer characteristics, campaign outcomes, and deposit conversion rates.

---

## 📷 Dashboard Preview

> Add a screenshot of your dashboard inside the `Images` folder and update the image path below.

```markdown
![Dashboard Preview](Images/Dashboard.png)
```

---

## 📈 Key Performance Indicators (KPIs)

- 👥 Total Customers
- 💰 Average Account Balance
- ✅ Deposits Accepted
- 📊 Conversion Rate

---

## 📊 Dashboard Visualizations

### 1. KPI Cards
- Total Customers
- Average Balance
- Deposits Accepted
- Conversion Rate

### 2. Donut Chart
**Total Customers by Job**

Displays the distribution of customers across different job categories.

### 3. Funnel Chart
**Marketing Campaign Effectiveness**

Shows the outcomes of previous marketing campaigns:
- Unknown
- Success
- Failure
- Other

### 4. Column Chart
**Total Customers by Education**

Analyzes customer distribution based on education level:
- Primary
- Secondary
- Tertiary
- Unknown

---

## 📂 Dataset Information

The dataset includes customer demographic details, banking information, and marketing campaign outcomes.

### Important Columns

| Column | Description |
|---------|-------------|
| age | Customer age |
| job | Occupation |
| marital | Marital status |
| education | Education level |
| balance | Average yearly account balance |
| housing | Housing loan status |
| loan | Personal loan status |
| contact | Contact communication type |
| day | Last contact day |
| month | Last contact month |
| duration | Last contact duration |
| campaign | Number of contacts during campaign |
| pdays | Days since previous contact |
| previous | Number of previous contacts |
| poutcome | Previous campaign outcome |
| deposit | Whether the customer subscribed to a term deposit |

---

## 🛠 Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset

---

## 📊 DAX Measures Used

```DAX
Total Customers = COUNTROWS(bank)

Average Balance = AVERAGE(bank[balance])

Deposits Accepted =
CALCULATE(
    COUNTROWS(bank),
    bank[deposit] = "yes"
)

Conversion Rate =
DIVIDE([Deposits Accepted],[Total Customers]) * 100
```

---

## 💡 Business Insights

- Management professionals represent one of the largest customer groups.
- Customers with secondary education form the largest segment.
- Most previous campaign outcomes are classified as **Unknown**.
- Nearly half of the contacted customers accepted the term deposit offer.
- Average account balance provides an overview of customer financial status.

---

## 📁 Repository Structure

```
Bank-Marketing-Analytics-Dashboard
│
├── Dashboard
│   └── Bank_Marketing_Report.pbix
│
├── Dataset
│   └── bank.csv
│
├── Images
│   └── Dashboard.png
│
├── README.md
└── LICENSE
```

---

## 🚀 How to Use

1. Clone this repository.

```
git clone https://github.com/yourusername/Bank-Marketing-Analytics-Dashboard.git
```

2. Open **Bank_Marketing_Report.pbix** using Microsoft Power BI Desktop.

3. Explore the dashboard by interacting with the visuals.

---

## 🎯 Skills Demonstrated

- Data Cleaning
- Data Modeling
- DAX Calculations
- Power Query
- Interactive Dashboard Design
- Business Intelligence
- Data Visualization
- Marketing Analytics

---

## 📌 Future Improvements

- Add interactive slicers for Job, Education, and Marital Status.
- Include customer age group analysis.
- Add monthly campaign performance trends.
- Incorporate loan and housing analysis.
- Create a detailed customer segmentation page.

---

## 👩‍💻 Author

**Abhirami**

Aspiring Data Analyst | Power BI | SQL | Python | Excel | Machine Learning

---

## ⭐ If you found this project helpful, consider giving it a star!