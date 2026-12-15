# Maven Pizza Place Sales Analysis

An end-to-end data analysis project using **PostgreSQL** and **Power BI** to evaluate annual sales performance, peak customer hours, and menu optimization opportunities for Maven Pizza Place.

---

## Business Questions
* **Traffic:** How many customers order each day, and what are the peak hours?
* **Menu:** Which pizzas are bestsellers, and which should be removed?
* **Revenue:** How much revenue was generated this year, and are there seasonal trends?
* **Promotions:** What pizza sizes drive the most revenue, and where can we run promotions?

---

## 🛠️ Tools Used
* **PostgreSQL:** Data cleaning, relational schema setup, and analytical SQL views.
* **Power BI:** Data modeling and interactive dashboard visualization.

---

## Key Insights
* **Annual Performance:** Generated **$817,860.05** across **21,350 orders** and **49,574 pizzas sold** (avg. **2.32 pizzas/order**).
* **Peak Traffic:** **Friday** is the busiest day (`71` avg. orders), while daily orders spike during **Lunch (12:00–13:00)** and **Dinner (17:00–18:00)**.
* **Top & Bottom Menu Items:** *The Thai Chicken Pizza* (`$43K`) leads in revenue, whereas *The Brie Carre Pizza* is the lowest-selling item.
* **Size Breakdown:** **Large (`L`)** pizzas account for **45.89%** of total revenue; **XL** and **XXL** combined make up less than **2%**.
* **Seasonality:** Monthly revenue stays steady (`$64K–$73K`), with a slight dip in **September–October** due to maintenance closures.

---

## Recommendations
1. **Adjust Staffing:** Schedule extra staff on **Fridays** and during peak lunch/dinner rushes.
2. **Update the Menu:** Remove or replace **The Brie Carre Pizza** to reduce ingredient waste.
3. **Run Targeted Promotions:** Offer **Sunday family meal deals** (slowest day at `50` avg. orders) and promote **Large** pizza bundles.
4. **Simplify Sizes:** Phasing out **XL/XXL** sizes can reduce packaging costs with minimal revenue impact.

---

## Project Files
* `pizza_sales_analysis.sql` – Database table creation and CSV data import scripts.
* `Maven_Pizza_Analysis.pbix` – Power BI dashboard file.
* `dashboard.png` – Preview of the final dashboard.
