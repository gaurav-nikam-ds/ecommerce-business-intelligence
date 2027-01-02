# Daily Project Development Journal

## Day 01 — Project Foundation

### Objective
Establish the business scenario, project scope, dataset selection and development environment.

### Work Completed
- Created the complete project folder structure.
- Downloaded and organised the Brazilian E-Commerce Public Dataset by Olist.
- Created the GitHub repository.
- Added the project README.md.
- Created the Excel project planning workbook with four sheets:
  - Business_Questions
  - KPI_Register
  - Dataset_Inventory
  - Project_Timeline
- Documented nine dataset files and their business purposes.
- Established the 12-day project development roadmap.
- Defined initial business questions and KPI framework.
- Established the fictional NexaCart business scenario.
- Finalised the project technology stack.
- Uploaded the initial project documentation and planning workbook to GitHub.

### Business Understanding
- Defined the management objective of investigating overall e-commerce business performance.
- Identified key business analysis areas:
  - Sales and revenue performance.
  - Product and category performance.
  - Customer purchasing behaviour.
  - Geographical sales distribution.
  - Payment behaviour.
  - Order fulfilment and delivery performance.
  - Customer satisfaction and reviews.
  - Repeat purchases and customer retention.
- Established the importance of evidence-based business recommendations.

### Dataset
Brazilian E-Commerce Public Dataset by Olist.

Source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Contains nine related CSV files covering orders, products, customers, sellers, payments, reviews, geographical information and product categories.

### Challenges
- Brazilian and Portuguese terminology in dataset and column names.
- Need to understand unfamiliar business terms before analysis.
- Actual product costs and verified discount information are unavailable.

### Decisions
- Selected Olist as the final dataset after evaluating alternative Indian and synthetic datasets.
- Decided to use an English business-friendly data dictionary.
- Actual profitability will not be claimed without verified product cost information.
- Follow a structured 12-day project development roadmap.
- Maintain daily progress through GitHub, project documentation and LinkedIn.

### Evidence
- Project folder structure.
- Downloaded dataset files.
- GitHub repository.
- Business questions and KPI register.
- Dataset inventory and project timeline.

### Day 01 Status
Completed — project foundation and planning established.

---

## Day 02 — Dataset Exploration & Data Quality Assessment

### Objective
Understand the structure, contents, relationships and quality of all nine datasets before performing data cleaning or transformation.

### Work Completed
- Loaded all nine CSV datasets into Google Colab using Python and Pandas.
- Checked dataset dimensions (rows and columns).
- Inspected column names and data types.
- Viewed sample records from all datasets.
- Identified important relationships between datasets using common identifiers.
- Checked missing values across all nine datasets.
- Investigated missing delivery timestamps in the Orders dataset.
- Checked exact duplicate records across all datasets.
- Explored categorical distributions:
  - Order status.
  - Payment methods.
  - Customer review scores.
  - Product categories.
- Performed numerical summary analysis using descriptive statistics.
- Examined product prices and freight values.
- Examined payment values.
- Examined product weight and dimensions.
- Documented initial data-quality observations in the Colab notebook.

### Dataset Overview

| Dataset | Rows | Columns |
|---|---:|---:|
| Orders | 99,441 | 8 |
| Order Items | 112,650 | 7 |
| Products | 32,951 | 9 |
| Customers | 99,441 | 5 |
| Sellers | 3,095 | 4 |
| Payments | 103,886 | 5 |
| Reviews | 99,224 | 7 |
| Geolocation | 1,000,163 | 5 |
| Category Translation | 71 | 2 |

### Data Quality Findings

- Orders dataset contains missing approval and delivery timestamps.
- 2,965 orders have missing customer delivery timestamps.
- Among these, eight records are marked as delivered despite having no customer delivery timestamp.
- Products dataset contains 610 missing product category records and two missing product measurement records.
- Review comments are frequently missing, although review scores are available.
- Geolocation dataset contains 261,836 exact duplicate rows.
- Payment dataset contains three records with an undefined payment type.
- Product categories are stored in Portuguese, with a separate English translation dataset available.
- Date columns are currently stored as object/string data types and will require conversion for date-based analysis.
- Some numerical fields contain zero or unusually high values that require further investigation.

### Initial Business Observations

**Payment Methods**
- Credit card: 76,795 records.
- Boleto: 19,784 records.
- Voucher: 5,775 records.
- Debit card: 1,529 records.
- Undefined: 3 records.

Credit card is the most frequently recorded payment method.

**Customer Reviews**
- 5-star reviews: 57,328.
- 4-star reviews: 19,142.
- 3-star reviews: 8,179.
- 2-star reviews: 3,151.
- 1-star reviews: 11,424.

Five-star reviews represent the largest group, but low-rated reviews require further investigation.

**Product Categories**
- Bed, Bath & Table: 3,029 products.
- Sports & Leisure: 2,867 products.
- Furniture & Decoration: 2,657 products.
- Health & Beauty: 2,444 products.

These counts represent catalogue size, not sales or revenue performance.

**Price and Freight**
- Average item price: R$120.65.
- Median item price: R$74.99.
- Average freight value: R$19.99.
- Median freight value: R$16.26.

**Payment Values**
- Average payment value: R$154.10.
- Median payment value: R$100.00.
- Maximum payment value: R$13,664.08.

**Product Measurements**
- Average product weight: approximately 2.28 kg.
- Median product weight: 700 g.
- Maximum product weight: 40.43 kg.
- Zero product weights were identified and require investigation.

### Challenges
- Understanding the meaning of missing timestamps in different order statuses.
- Distinguishing exact duplicate records from records sharing the same ZIP prefix but having different geographical coordinates.
- Understanding Portuguese product category names.
- Identifying unusual numerical values without prematurely treating them as errors.
- Avoiding incorrect conclusions from averages when the median differs considerably.

### Decisions
- Preserve the original datasets without deleting or modifying records during exploration.
- Investigate missing values before deciding how to handle them.
- Do not automatically remove geolocation records based only on ZIP prefix.
- Investigate unusual numerical values before treating them as errors.
- Use the category translation dataset to make product analysis easier to understand.
- Perform cleaning and transformation in the next project stage.

### Evidence
- Google Colab notebook: Day_02_Dataset_Exploration.ipynb.
- Dataset dimensions and sample records.
- Missing-value analysis.
- Duplicate-record analysis.
- Categorical distribution outputs.
- Numerical descriptive statistics.
- Data-quality observations documented in the notebook.

### Day 02 Status
Completed — all nine datasets explored and initial data-quality findings documented.

---

## Next Day

**Day 03 — Data Cleaning & Transformation**

Tools: Python, Pandas and NumPy.

Planned activities:
- Handle missing values based on business context.
- Convert date columns into appropriate datetime types.
- Investigate duplicate records and unusual numerical values.
- Correct data types where necessary.
- Standardise product category names using the translation dataset.
- Create clean, analysis-ready datasets while preserving the original raw data.
