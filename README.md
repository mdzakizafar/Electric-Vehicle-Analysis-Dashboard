# ⚡ Electric Vehicle Analysis Dashboard

## 📌 Project Overview

The **Electric Vehicle Analysis Dashboard** is an interactive data visualization project developed using **Microsoft Power BI**.

The project analyzes electric vehicle data to identify important trends, patterns, and insights related to electric vehicle adoption. The dashboard transforms raw EV data into meaningful and interactive visualizations, making it easier to understand vehicle distribution, manufacturers, models, electric ranges, vehicle types, and regional adoption.

This project demonstrates skills in **data cleaning, data transformation, data modeling, DAX, data analysis, and dashboard development**.

---

## 🎯 Project Objectives

The main objectives of this project are:

* Analyze the growth and adoption of electric vehicles.
* Determine the total number of electric vehicles in the dataset.
* Compare Battery Electric Vehicles and Plug-in Hybrid Electric Vehicles.
* Identify the most popular electric vehicle manufacturers.
* Analyze the most commonly used electric vehicle models.
* Examine electric vehicle distribution by location.
* Analyze vehicle trends based on model year.
* Evaluate the average electric range of vehicles.
* Identify important patterns using interactive visualizations.

---

## 📊 Dashboard Preview

The dashboard provides an interactive overview of electric vehicle data using:

* KPI cards
* Bar charts
* Line charts
* Donut charts
* Map visualizations
* Tables
* Filters and slicers

> Add a screenshot of the Power BI dashboard to the repository and display it in this section.

Example:

```markdown
![Electric Vehicle Analysis Dashboard](dashboard.png)
```

---

## 📈 Key Performance Indicators

The dashboard includes important KPIs such as:

| KPI                    | Description                                      |
| ---------------------- | ------------------------------------------------ |
| Total Vehicles         | Total number of electric vehicles in the dataset |
| Average Electric Range | Average distance electric vehicles can travel    |
| Total BEVs             | Total number of Battery Electric Vehicles        |
| BEV Percentage         | Percentage of Battery Electric Vehicles          |
| Total PHEVs            | Total number of Plug-in Hybrid Electric Vehicles |
| PHEV Percentage        | Percentage of Plug-in Hybrid Electric Vehicles   |

---

## 🚗 Electric Vehicle Types

The analysis mainly includes two types of electric vehicles:

### 🔋 Battery Electric Vehicle — BEV

Battery Electric Vehicles operate entirely using electric power stored in rechargeable batteries.

### 🔌 Plug-in Hybrid Electric Vehicle — PHEV

Plug-in Hybrid Electric Vehicles use both an electric motor and a conventional fuel-powered engine.

---

## 📊 Dashboard Visualizations

### 📅 Total Vehicles by Model Year

Analyzes the growth and distribution of electric vehicles according to their model year.

This visualization helps identify:

* Growth in electric vehicle adoption
* Changes in EV popularity over time
* Years with the highest number of registered vehicles

### 🗺️ Total Vehicles by Location

Displays the geographical distribution of electric vehicles.

This visualization helps identify:

* Locations with high EV adoption
* Regional electric vehicle trends
* Areas with lower EV adoption

### 🏭 Total Vehicles by Manufacturer

Compares electric vehicle manufacturers based on their total number of vehicles.

This analysis helps identify:

* Leading EV manufacturers
* Popular automotive brands
* Manufacturer market distribution

### 🚘 Total Vehicles by Model

Displays the most commonly used electric vehicle models.

This visualization helps identify:

* Popular electric vehicle models
* Models with higher adoption
* Consumer preferences

### 🔋 Vehicles by Electric Vehicle Type

Compares:

* Battery Electric Vehicles — BEVs
* Plug-in Hybrid Electric Vehicles — PHEVs

This visualization shows the contribution and percentage of each vehicle category.

### 🌱 Vehicles by Clean Alternative Fuel Vehicle Eligibility

Analyzes electric vehicles according to their Clean Alternative Fuel Vehicle eligibility status.

---

## 🛠️ Tools and Technologies Used

| Tool or Technology  | Purpose                                      |
| ------------------- | -------------------------------------------- |
| Microsoft Power BI  | Dashboard development and data visualization |
| Power Query         | Data cleaning and transformation             |
| DAX                 | Creating calculated measures and KPIs        |
| Microsoft Excel/CSV | Dataset storage and management               |
| Data Modeling       | Organizing data and creating relationships   |
| Git                 | Version control                              |
| GitHub              | Project hosting and documentation            |

---

## 🧹 Data Cleaning and Preparation

The dataset was cleaned and transformed using **Power Query** before creating the dashboard.

The data preparation process included:

* Removing unnecessary columns
* Checking for missing values
* Handling null values
* Removing duplicate records
* Correcting column data types
* Renaming columns for better readability
* Standardizing categorical values
* Preparing numerical columns for analysis
* Creating calculated columns and measures

---

## 🧮 DAX Measures

DAX measures were used to calculate important dashboard metrics.

Example measures:

```DAX
Total Vehicles =
COUNTROWS('Electric Vehicle Data')
```

```DAX
Average Electric Range =
AVERAGE('Electric Vehicle Data'[Electric Range])
```

```DAX
Total BEV =
CALCULATE(
    [Total Vehicles],
    'Electric Vehicle Data'[Electric Vehicle Type]
        = "Battery Electric Vehicle (BEV)"
)
```

```DAX
Total PHEV =
CALCULATE(
    [Total Vehicles],
    'Electric Vehicle Data'[Electric Vehicle Type]
        = "Plug-in Hybrid Electric Vehicle (PHEV)"
)
```

```DAX
BEV Percentage =
DIVIDE(
    [Total BEV],
    [Total Vehicles],
    0
) * 100
```

```DAX
PHEV Percentage =
DIVIDE(
    [Total PHEV],
    [Total Vehicles],
    0
) * 100
```

---

## 📂 Project Structure

```text
Electric-Vehicle-Analysis-Dashboard/
│
├── Electric Vehicle Analysis Dashboard.pbix
├── Electric Vehicle Dataset.csv
├── dashboard.png
└── README.md
```

> The actual filenames may differ depending on the files available in the repository.

---

## 💡 Key Insights

The dashboard can help identify the following insights:

* Electric vehicle adoption has increased significantly over recent model years.
* Battery Electric Vehicles represent a major category in the EV market.
* Some manufacturers contribute a significantly larger number of electric vehicles than others.
* A small number of popular models account for a large portion of EV adoption.
* Electric vehicle adoption varies across different geographical locations.
* Electric range differs significantly among manufacturers and vehicle models.
* Interactive filters make it easier to perform detailed analysis based on different attributes.

---

## ▶️ How to Use the Dashboard

### 1. Clone the repository

```bash
git clone https://github.com/mdzakizafar/Electric-Vehicle-Analysis-Dashboard.git
```

### 2. Open the project folder

```bash
cd Electric-Vehicle-Analysis-Dashboard
```

### 3. Install Microsoft Power BI Desktop

Download and install **Microsoft Power BI Desktop** if it is not already installed.

### 4. Open the dashboard

Locate the `.pbix` file and open it using Power BI Desktop.

### 5. Explore the dashboard

Use the available:

* Filters
* Slicers
* Charts
* Maps
* KPI cards

to interact with the dashboard and explore the electric vehicle data.

---

## 🎯 Skills Demonstrated

This project demonstrates knowledge and practical experience in:

* Data Analysis
* Data Cleaning
* Data Transformation
* Exploratory Data Analysis
* Microsoft Power BI
* Power Query
* DAX
* Data Modeling
* KPI Development
* Interactive Dashboard Design
* Data Visualization
* Business Intelligence
* Data Storytelling

---

## 🔮 Future Improvements

The following improvements can be added in the future:

* Add year-over-year EV growth analysis
* Add manufacturer market-share analysis
* Include electric range comparisons
* Add advanced drill-through pages
* Add tooltip pages for detailed insights
* Include forecasting for future EV adoption
* Add vehicle price analysis
* Improve dashboard navigation
* Add additional interactive filters
* Publish the dashboard using Power BI Service
* Add more recent electric vehicle data

---

## 👨‍💻 Author

**Md Zaki Zafar**

B.Tech – Computer Science and Engineering
Data Science Specialization
Lovely Professional University

GitHub: https://github.com/mdzakizafar

---

## 🤝 Contributions

Suggestions and improvements are welcome.

To contribute:

1. Fork the repository.
2. Create a new branch.
3. Make the required improvements.
4. Commit your changes.
5. Push the branch to GitHub.
6. Create a Pull Request.

---

## ⭐ Support

If you find this Electric Vehicle Analysis Dashboard useful, consider giving the repository a ⭐.

Thank you for visiting the project!
