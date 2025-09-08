# Used Car Market Analysis – UAE

## 📌 Project Objective
The objective of this project is to analyze a dataset of **10,000 used cars in the UAE** to uncover insights about:
- Car prices  
- Mileage  
- Popular makes & models  
- Resale value factors  

This analysis helps businesses understand **price trends, buyer preferences, and inventory optimization strategies**.

---

## 📊 Dataset Description
- **Rows:** 10,000  
- **Columns:** 12  

### Features
- **Make** – Car manufacturer (Toyota, Nissan, etc.)  
- **Model** – Specific car model  
- **Year** – Manufacturing year  
- **Price** – Listed price of the car  
- **Mileage** – Total kilometers driven  
- **Body Type** – Sedan, SUV, Convertible, etc.  
- **Cylinders** – Engine cylinder count (some missing values)  
- **Transmission** – Automatic or Manual  
- **Fuel Type** – Gasoline, Diesel, Hybrid, Electric  
- **Colour** – Exterior colour  
- **Location** – City (Dubai, Abu Dhabi, etc.)  
- **Description** – Extra details about the car  

---

## 🛠 Libraries Used
- **Pandas** → Data manipulation & cleaning  
- **Matplotlib** → Visualization  
- **Seaborn** → Advanced plots  

---

## 🔍 Exploratory Data Analysis (EDA)
Key steps performed:
- Checked & filled missing values (e.g., "Not Specified")  
- Removed duplicates  
- Visualized distributions and relationships among features  

---

## 📈 Insights & Visualizations
1. **Most Common Brands**  
   - Mercedes-Benz (1,400+ listings)  
   - Nissan, Toyota, BMW, Ford also frequent  
   [Most Common Brands](image/car_brand.1.png)

2. **Average Manufacturing Year**  
   - Most brands: 2014–2016  
   - Luxury brands (Tesla, Maserati, Porsche): 2018–2022 
   [Average Year by Brand](image/avg_year.2.png) 

3. **Mileage vs Price**  
   - Negative correlation → Higher mileage → Lower price  
   - Outliers: Expensive luxury models even with high mileage  
   [Mileage vs Price](image/mil_vs_pr.3.png) 


4. **Popular Colours**  
   - White (3,400 cars)  
   - Black (2,100 cars)  
   - Grey, Silver, Red, Blue also frequent 
   [Popular Colours](image/popcolour.5.png) 
 

5. **Cylinders Distribution**  
   - 6-cylinder most common  
   - 8-cylinder & 4-cylinder also frequent  
   - Rare: 12, 5, 3, 10 cylinders  
   [Cylinders Distribution](image/cylinder.4.png) 


6. **Most Sold Models by Year**  
   - Nissan Patrol dominates consistently  
   - S-Class, Land Cruiser, E-Class notable in some years  
   [Most Sold Models by Year](image/model_by_year.6.png) 


7. **Fuel Type & Mileage**  
   - Gasoline dominates all mileage ranges  
   - Hybrids → highest average prices  
   [Fuel Type & Mileage](image/fualtyp.7.png) 


8. **Transmission vs Price**  
   - Automatics → higher resale value, wider price range  
   - Manuals → generally cheaper and consistent 
   [Transmission vs Price](image/trnsmission.8.png) 


 9. **Correlation Heatmap**
   - Shows relationships among numeric features (e.g., **Year, Price, Mileage, Cylinders**)  
   - Helps identify weak/strong correlations for model building 
   [Correlation Heatmap](image/heatmap.9.png) 
 

10. **Average Price by Fuel Type (Bar Plot)**
   - Compares **mean car price** across fuel categories  
   - Insight: **Hybrids have the highest average price** 
   [Average Price by Fuel Type (Bar Plot)](image/avgprice.10.png) 
 

 

---

## ✅ Business Recommendations
- **Inventory Optimization**: Focus on high-demand brands (Mercedes, Nissan, Toyota) & models like Patrol.  
- **Customer Strategy**: Stock more white/black cars; offer trade-in & loyalty programs.  
- **Profit Maximization**: Position hybrids as premium products with financing options.  
- **Market Differentiation**: Target luxury buyers with personalized financing & after-sales services.  

---

## 🚀 Conclusion
This project provides **actionable insights** for car dealerships in the UAE to improve **inventory, pricing, and marketing strategies**, ultimately boosting sales and customer satisfaction.  
