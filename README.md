# 📊 Power BI Data Modeling

> End-to-End Power BI Data Modeling project demonstrating Star Schema design, dimensional modeling, surrogate key implementation, dynamic Row-Level Security (RLS), Date dimension creation, and DAX for scalable business reporting.

---

## 📖 Project Overview

This project focuses on designing a professional Power BI semantic model by transforming a complex, unstructured dataset into a clean, scalable Star Schema.

The project follows industry-standard data modeling practices commonly used in Business Intelligence and Data Analytics, including dimension modeling, relationship optimization, surrogate key implementation, dynamic Row-Level Security (RLS), and Date dimension creation.

Rather than focusing solely on dashboard design, this project emphasizes building a strong semantic foundation that enables accurate, secure, and high-performance reporting.

---

# 🎯 Objectives

- Transform a complex dataset into a clean Star Schema
- Apply dimensional modeling best practices
- Build Fact and Dimension tables
- Create surrogate keys
- Configure optimized relationships
- Implement a reusable Date dimension
- Develop dynamic Row-Level Security (RLS)
- Create reusable DAX measures
- Improve model scalability and performance

---

# 🛠 Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX
- Microsoft Excel

---

# 📂 Dataset

The project uses a retail business dataset containing multiple related entities.

### Tables Included

### Dimension Tables

- Customer
- Product
- Date
- Campaign
- Geography
- Order Flag

### Fact Tables

- Orders
- Inventory
- Promotions
- Campaign Performance

---

# ❌ Before Data Modeling

Initially, the dataset contained multiple disconnected tables without an optimized model structure.

### Challenges

- Difficult navigation
- Unorganized relationships
- Poor scalability
- Limited reusability
- Inefficient reporting

### Screenshot

> 📷 **Before Data Model**

<img src="https://github.com/Chanchadiyakaushal201/powerbi-data-modeling/blob/59e9e518667fd1edd65478406a094203eba960ed/Images/01-before-data-model.png" alt="Image Description" width="900">

---

# ⭐ After Data Modeling

The dataset was transformed into a clean Star Schema following Microsoft Power BI modeling best practices.

### Improvements

- Clean Star Schema
- Organized Fact & Dimension tables
- Optimized relationship layout
- One-to-Many relationships
- Single-direction filtering
- Reusable Date Dimension
- Improved model readability
- Enterprise-style semantic model

### Screenshot

> 📷 **Final Star Schema**

<img src="https://github.com/Chanchadiyakaushal201/powerbi-data-modeling/blob/59e9e518667fd1edd65478406a094203eba960ed/Images/02-star-schema-model.png" alt="Image Description" width="900">

---

# 🗂 Data Modeling Architecture

### Implemented

✔ Star Schema

✔ Fact & Dimension Modeling

✔ Surrogate Keys

✔ One-to-Many Relationships

✔ Active Relationships

✔ Single Filter Direction

✔ Date Dimension

✔ Dynamic Row-Level Security (RLS)

✔ Reusable DAX Measures

---

# 🔑 Surrogate Key Implementation

To simplify relationship management and support dimensional modeling, surrogate keys were implemented across the model.

### Benefits

- Cleaner relationships
- Better model organization
- Supports enterprise dimensional modeling
- Reduces dependency on source system identifiers

---

# 📅 Date Dimension

A reusable **Dim_Date** table was created to support consistent time-based analysis.

### Included Columns

- Date
- Year
- Quarter
- Month Number
- Month Name
- Week Number
- Day
- Day Name

The Date dimension is connected to the relevant Fact tables, enabling accurate date-based filtering and reporting.

> 📷 **Date Dimension**

<img src="https://github.com/Chanchadiyakaushal201/powerbi-data-modeling/blob/59e9e518667fd1edd65478406a094203eba960ed/Images/03-date-dimension-creation.png" width="900">

---

# 🔐 Dynamic Row-Level Security (RLS)

Dynamic Row-Level Security (RLS) was implemented to restrict data visibility based on the logged-in user's email.

### Features

- USERPRINCIPALNAME()
- LOOKUPVALUE()
- Security Mapping Table
- Region-Based Access Control

> 📷 **Dynamic RLS**

<img src="https://github.com/Chanchadiyakaushal201/powerbi-data-modeling/blob/59e9e518667fd1edd65478406a094203eba960ed/Images/04-dynamic-row-level-security.png" alt="Image Description" width="900">

---

# 📊 DAX Measures

Examples include:

- Total Sales
- Total Profit
- Total Quantity
- Average Sales
- Running Total
- Date-Based Aggregations

---

# 📈 Reporting Example

The completed semantic model supports accurate business reporting.

Example visual:

- Date-wise Line Total
- Monthly Analysis
- Time-based Reporting

### Screenshot

> 📷 **Sample Report**

<img src="https://github.com/Chanchadiyakaushal201/powerbi-data-modeling/blob/59e9e518667fd1edd65478406a094203eba960ed/Images/05-report-validation.png" alt="Image Description" width="900">

---

# 🚀 Key Learnings

This project strengthened my understanding of:

- Power BI Data Modeling
- Star Schema Design
- Fact & Dimension Modeling
- Surrogate Keys
- Relationship Management
- Cardinality
- Filter Propagation
- Date Dimension Design
- Dynamic RLS
- DAX
- Semantic Model Optimization

---

# 📷 Project Gallery

| Screenshot | Description |
|------------|-------------|
| Before Model | Raw disconnected model |
| Star Schema | Final semantic model |
| Relationship View | Optimized relationships |
| Date Dimension | Dim_Date implementation |
| RLS | Dynamic Row-Level Security |
| Report | Date-wise reporting example |

---

# 📁 Repository Structure

```
powerbi-data-modeling
│
├── DataModel.pbix
├── dataset.xlsx
├── README.md
│
├── images
│   ├── before-model.png
│   ├── star-schema.png
│   ├── relationship-view.png
│   ├── dim-date.png
│   ├── rls.png
│   └── report.png
│
└── LICENSE
```

---

# 💼 Skills Demonstrated

- Power BI
- Data Modeling
- Star Schema
- Dimensional Modeling
- Power Query
- DAX
- Data Transformation
- Relationship Design
- Surrogate Keys
- Row-Level Security (RLS)
- Business Intelligence
- Semantic Modeling

---

# 👨‍💻 Author

## Kaushal Chanchadiya

Aspiring Data Analyst passionate about transforming raw data into meaningful business insights using Excel, SQL, Python, and Power BI.

### Connect With Me

- 💼 LinkedIn: https://www.linkedin.com/in/kaushalchanchadiya162
- 💻 GitHub: https://github.com/Kaushalchanchadiya
