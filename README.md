# 🔍 World Layoffs — Exploratory Data Analysis (EDA)

An exploratory data analysis project using SQL to uncover trends and patterns in global tech layoffs data.

---

## 📁 Project Files

| File - Description 

 `layoffs_staging2.csv` - The cleaned dataset used as the starting point for analysis 
 `Exploratory analysis.sql` - SQL script containing all exploratory queries and analysis 

> 💡 This project builds on the [https://github.com/Habibayv28/Data_cleaning.](#) project

---

## 📌 Project Overview

This project explores a dataset of global company layoffs to answer key questions such as:

- Which companies laid off the most employees?
- Which industries and countries were hit hardest?
- How did layoffs trend over time?
- Is there a relationship between company funding and the scale of layoffs?
- Which companies had the highest layoffs each year?

The entire analysis was performed using **SQL in MySQL Workbench**.

---

## 📊 Areas Explored

### 1. 🏢 Layoffs by Company
- Identified companies with the highest total layoffs
- Ranked companies by layoff volume using `ORDER BY` and `LIMIT`
- Highlighted companies that laid off 100% of their workforce

### 2. 🏭 Layoffs by Industry
- Aggregated total layoffs across different industries
- Identified the most and least affected sectors

### 3. 🌍 Layoffs by Country
- Compared total layoffs across countries
- Identified which regions experienced the most significant impact

### 4. 📅 Layoffs Over Time (by Year)
- Tracked how layoffs evolved from year to year
- Identified peak periods of mass layoffs

### 5. 💰 Company Funding vs. Layoffs
- Explored whether highly funded companies laid off more employees
- Compared funding raised against total employees let go

### 6. 📉 Highest Single-Day Layoffs
- Surfaced the largest one-time layoff events
- Ranked companies by single-day layoff impact

### 7. 🏆 Top Companies by Layoffs Per Year
- Ranked the top companies with the most layoffs for each year
- Used window functions to create year-by-year rankings

---

## 🛠️ SQL Techniques Used

 Technique - Purpose 

 `GROUP BY` + Aggregations (`SUM`, `MAX`, `COUNT`) - Summarising layoffs across categories 
 `ORDER BY` + `LIMIT`  -Ranking top companies, countries, and industries 
 CTEs (`WITH` statements) - Breaking complex queries into readable steps 
 Window Functions (`SUM() OVER`, `DENSE_RANK() OVER`)  -Rolling totals and year-by-year rankings 

---

## 💾 Tools Used

- **MySQL Workbench** — SQL querying and analysis
- **Dataset Source** — [https://github.com/Habibayv28/Data_cleaning. / Alex the Analyst]

---

## 💡 Key Finding
-The consumer industry accounted for the highest number of layoffs overall.
-Layoffs peaked significantly in 2023
-The United States had the most layoffs by country.


---

## 👤 Author

**Habiba Yvonne**
https://www.linkedin.com/in/habiba-yvonne-7a58ab1b8/| https://github.com/Habibayv28

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).
