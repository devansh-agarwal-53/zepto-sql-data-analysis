# 🛒 Zepto E-commerce SQL Data Analysis

Using SQL to explore, clean and analyse **3,732 product listings** from Zepto, a quick-commerce company, to answer questions on pricing, discounts and inventory.

**Tools:** PostgreSQL · pgAdmin 4

## 🎯 Objective
To turn raw product data into useful answers about discounts, stock availability and estimated revenue.

## 📁 Dataset
Sourced from Kaggle. Each row is one product listing (SKU).

| Column | Meaning |
|---|---|
| `category`, `name` | Product category and name |
| `mrp`, `discountedSellingPrice` | Original and final price |
| `discountPercent` | Discount on MRP |
| `availableQuantity`, `outOfStock` | Stock information |
| `weightInGms` | Product weight in grams |

## ⚙️ Workflow
1. **Setup:** created the table and imported the CSV
2. **Exploration:** checked row counts, stock status and repeated product names
3. **Cleaning:** removed zero-MRP rows and converted paise to rupees
4. **Analysis:** answered business questions using SQL

## 📊 Business Questions
1. Which products offer the highest discounts?
2. Which high-priced products are out of stock?
3. What is the estimated revenue from available stock in each category?
4. Which expensive products have low discounts?
5. Which categories have the highest average discount?
6. Which products give the best price per gram?
7. How are products spread across Low, Medium and Bulk weights?
8. What is the total inventory weight per category?

## 💡 Sample Query
Top 5 categories by average discount:

```sql
SELECT category, ROUND(AVG(discountPercent), 2) AS avg_discount
FROM zepto
GROUP BY category
ORDER BY avg_discount DESC
LIMIT 5;
```

## 🧠 Skills Demonstrated
Data cleaning · Aggregations · `GROUP BY` · `HAVING` · `CASE` · Filtering and sorting

## 📂 Files
- `zepto.sql`: table creation, cleaning and analysis queries

## 🙏 Credits
Project idea and walkthrough from Amlan Mohanty's YouTube tutorial. I built and ran it myself in PostgreSQL.
