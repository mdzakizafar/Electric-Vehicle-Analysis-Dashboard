<div align="center">

# ⚡ Electric Vehicle Analysis Dashboard

### Interactive Electric Vehicle Data Analysis Using Microsoft Power BI

<img src="images/ev-dashboard-banner.png" alt="Electric Vehicle Analysis Dashboard Banner" width="100%">

<br><br>

![Power BI](https://img.shields.io/badge/Power%20BI-Interactive%20Dashboard-F2C811?style=for-the-badge\&logo=powerbi\&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Transformation-217346?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-Data%20Analysis-0078D4?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data-Analytics-6A5ACD?style=for-the-badge)
![Dashboard](https://img.shields.io/badge/Interactive-Dashboard-FF6F00?style=for-the-badge)

<br>

**An interactive Power BI dashboard developed to analyze electric vehicle adoption, manufacturers, vehicle types, model-year trends, electric range, and geographical distribution.**

</div>

---

## 📌 Project Overview

The **Electric Vehicle Analysis Dashboard** is an interactive Business Intelligence project developed using **Microsoft Power BI**.

The project transforms raw electric vehicle data into meaningful insights through data cleaning, transformation, analysis, and interactive visualization.

The dashboard helps users understand:

* ⚡ Overall electric vehicle adoption
* 🔋 Distribution of Battery Electric Vehicles
* 🔌 Distribution of Plug-in Hybrid Electric Vehicles
* 🏭 Leading electric vehicle manufacturers
* 🚘 Popular electric vehicle models
* 📅 Growth of electric vehicles by model year
* 🗺️ Geographical distribution of electric vehicles
* 📏 Average electric driving range

---

## 🖥️ Dashboard Preview

<div align="center">

<img src="images/ev-dashboard.png" alt="Electric Vehicle Analysis Power BI Dashboard" width="100%">

<br>

### 📊 Interactive Electric Vehicle Analytics Dashboard

</div>

> The dashboard provides an interactive overview of electric vehicle trends using KPI cards, charts, maps, filters, and slicers.

---

## 📊 Key Performance Indicators

<div align="center">

|         🚘 Total Vehicles         |    📏 Average Electric Range   |          🔋 Total BEVs          |             🔌 Total PHEVs             |
| :-------------------------------: | :----------------------------: | :-----------------------------: | :------------------------------------: |
| Total number of electric vehicles | Average electric driving range | Total Battery Electric Vehicles | Total Plug-in Hybrid Electric Vehicles |

</div>

The dashboard also analyzes:

* 🔋 BEV percentage
* 🔌 PHEV percentage
* 🏭 Top vehicle manufacturers
* 🚘 Most popular EV models
* 📅 Electric vehicle growth over time
* 🗺️ Vehicle distribution by location

---

## 🎯 Project Objectives

✔ Analyze the overall growth and adoption of electric vehicles

✔ Calculate the total number of electric vehicles

✔ Determine the average electric range

✔ Compare Battery Electric Vehicles and Plug-in Hybrid Electric Vehicles

✔ Identify leading electric vehicle manufacturers

✔ Analyze the most popular electric vehicle models

✔ Examine vehicle growth according to model year

✔ Visualize geographical electric vehicle distribution

✔ Build an interactive and user-friendly Power BI dashboard

---

## 🔍 Dashboard Analysis

<table>
<tr>
<td width="50%">

### 📅 Vehicles by Model Year

Analyzes changes in electric vehicle adoption according to model year.

**Helps identify:**

* EV growth over time
* Years with high EV adoption
* Recent market trends

</td>

<td width="50%">

### 🏭 Vehicles by Manufacturer

Compares manufacturers according to the total number of registered electric vehicles.

**Helps identify:**

* Leading EV manufacturers
* Popular automotive brands
* Manufacturer market distribution

</td>
</tr>

<tr>
<td width="50%">

### 🗺️ Vehicles by Location

Displays the geographical distribution of electric vehicles.

**Helps identify:**

* Areas with high EV adoption
* Regional EV trends
* Differences among locations

</td>

<td width="50%">

### 🚘 Vehicles by Model

Analyzes the most commonly registered electric vehicle models.

**Helps identify:**

* Popular EV models
* Customer preferences
* Leading vehicle models

</td>
</tr>
</table>

---

## 🔋 Electric Vehicle Categories

<table>
<tr>
<td width="50%" align="center">

### 🔋 Battery Electric Vehicle

**BEV**

Battery Electric Vehicles operate entirely using electricity stored in rechargeable batteries.

</td>

<td width="50%" align="center">

### 🔌 Plug-in Hybrid Electric Vehicle

**PHEV**

Plug-in Hybrid Electric Vehicles use both an electric motor and a conventional fuel-powered engine.

</td>
</tr>
</table>

---

## 🛠️ Technology Stack

| Technology            | Purpose                                     |
| --------------------- | ------------------------------------------- |
| 📊 Microsoft Power BI | Interactive dashboard development           |
| 🔄 Power Query        | Data cleaning and transformation            |
| 🧮 DAX                | Measures, calculations, and KPI development |
| 📈 Data Visualization | Presenting trends and insights              |
| 🗂️ Data Modeling     | Structuring and organizing data             |
| 📄 CSV/Excel          | Dataset storage and management              |
| 🐙 GitHub             | Project hosting and documentation           |

---

## 🧹 Data Cleaning and Transformation

The dataset was cleaned and transformed using **Power Query** before creating the dashboard.

The data-preparation process included:

* ✔ Checking for missing values
* ✔ Handling null values
* ✔ Identifying duplicate records
* ✔ Removing unnecessary columns
* ✔ Correcting column data types
* ✔ Renaming columns for readability
* ✔ Standardizing categorical values
* ✔ Formatting numerical attributes
* ✔ Preparing data for analysis
* ✔ Creating calculated columns and measures

---

## 🧮 DAX Measures

DAX measures were created to calculate important dashboard metrics.

### 🚘 Total Vehicles

```DAX
Total Vehicles =
COUNTROWS('Electric Vehicle Data')
```

### 📏 Average Electric Range

```DAX
Average Electric Range =
AVERAGE(
    'Electric Vehicle Data'[Electric Range]
)
```

### 🔋 Total Battery Electric Vehicles

```DAX
Total BEV =
CALCULATE(
    [Total Vehicles],
    'Electric Vehicle Data'[Electric Vehicle Type]
        = "Battery Electric Vehicle (BEV)"
)
```

### 🔌 Total Plug-in Hybrid Electric Vehicles

```DAX
Total PHEV =
CALCULATE(
    [Total Vehicles],
    'Electric Vehicle Data'[Electric Vehicle Type]
        = "Plug-in Hybrid Electric Vehicle (PHEV)"
)
```

### 🔋 BEV Percentage

```DAX
BEV Percentage =
DIVIDE(
    [Total BEV],
    [Total Vehicles],
    0
) * 100
```

### 🔌 PHEV Percentage

```DAX
PHEV Percentage =
DIVIDE(
    [Total PHEV],
    [Total Vehicles],
    0
) * 100
```

> Update the table and column names if they are different in your Power BI project.

---

## 📂 Repository Structure

```text
Electric-Vehicle-Analysis-Dashboard/
│
├── 📊 Electric Vehicle Analysis Dashboard.pbix
├── 📄 Electric Vehicle Dataset.csv
│
├── 📁 images/
│   ├── ev-dashboard-banner.png
│   └── ev-dashboard.png
│
└── 📘 README.md
```

---

## 💡 Key Insights

⚡ Electric vehicle adoption has increased significantly across recent model years.

🔋 Battery Electric Vehicles represent a major category in the electric vehicle market.

🏭 A limited number of manufacturers contribute a large proportion of registered electric vehicles.

🚘 Some electric vehicle models have significantly higher adoption than others.

🗺️ Electric vehicle adoption varies across different geographical locations.

📏 Electric driving range differs among manufacturers and vehicle models.

📊 Interactive filters allow users to explore electric vehicle trends from multiple perspectives.

---

## 🎛️ Interactive Dashboard Features

The dashboard provides several interactive features:

* 📅 Model-year filters
* 🏭 Manufacturer filters
* 🚘 Vehicle-model filters
* 🔋 Electric vehicle-type filters
* 🗺️ Location-based analysis
* 📊 Interactive charts
* 🔄 Cross-filtering among visualizations
* 💡 Dynamic insights

---

## ▶️ Explore the Project

<div align="center">

### Download the Power BI file and explore the complete interactive dashboard

[![View Repository](https://img.shields.io/badge/View-GitHub%20Repository-181717?style=for-the-badge\&logo=github)](https://github.com/mdzakizafar/Electric-Vehicle-Analysis-Dashboard)

</div>

---

## 🚀 How to Use the Dashboard

### 1️⃣ Clone the repository

```bash
git clone https://github.com/mdzakizafar/Electric-Vehicle-Analysis-Dashboard.git
```

### 2️⃣ Open the project directory

```bash
cd Electric-Vehicle-Analysis-Dashboard
```

### 3️⃣ Install Microsoft Power BI Desktop

Install **Microsoft Power BI Desktop** if it is not already available on your computer.

### 4️⃣ Open the Power BI dashboard

Locate the `.pbix` file and open it using Microsoft Power BI Desktop.

### 5️⃣ Explore the dashboard

Use the available:

* Filters
* Slicers
* KPI cards
* Charts
* Maps

to interact with the dashboard and explore electric vehicle trends.

---

## 🎯 Skills Demonstrated

<div align="center">

`Power BI` • `Power Query` • `DAX` • `Data Analytics` • `Data Cleaning`

`Data Transformation` • `Data Modeling` • `Data Visualization`

`Dashboard Development` • `Business Intelligence` • `Data Storytelling`

</div>

---

## 🔮 Future Improvements

* 📈 Add year-over-year EV growth analysis
* 🔮 Include forecasting for future EV adoption
* 🏭 Add manufacturer market-share analysis
* 📏 Create detailed electric-range comparisons
* 🔍 Add drill-through analysis pages
* 💬 Add customized tooltip pages
* 🧭 Improve dashboard navigation
* ☁️ Publish the dashboard using Power BI Service
* 📊 Add more recent electric vehicle data

---

<div align="center">

## 👨‍💻 Developed By

### Md Zaki Zafar

**B.Tech – Computer Science and Engineering**
**Data Science Specialization**
**Lovely Professional University**

<br>

[![GitHub](https://img.shields.io/badge/GitHub-mdzakizafar-181717?style=for-the-badge\&logo=github)](https://github.com/mdzakizafar)

<br>

### ⭐ If you find this project useful, consider giving the repository a star!

</div>
