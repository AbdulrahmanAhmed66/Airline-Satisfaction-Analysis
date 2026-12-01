# ✈️ Airline Passenger Satisfaction Analysis

### 🔗 [My LinkedIn](https://www.linkedin.com/in/abdulrahman-ahmed66)  

### 📂 [View Project Repository](https://github.com/AbdulrahmanAhmed66/Airline-Satisfaction-Analysis/blob/main/Airline-Satisfaction-Analysis.ipynb)
---

## 📝 Introduction

<details>
<summary><strong>📌 Overview (click)</strong></summary>

### Overview

This project focuses on analyzing airline passenger satisfaction using Python.

The analysis explores different factors affecting passenger satisfaction, including customer demographics, travel preferences, flight characteristics, and service quality.

The main objective is to understand passenger behavior, identify satisfaction patterns, and explore how different airline services influence the overall passenger experience.

</details>

<details>
<summary><strong>📂 Data Sources (click)</strong></summary>

### Data Sources

The project uses an Airline Passenger Satisfaction dataset containing **129,880 records and 24 columns**.

The dataset includes information about passengers, flight details, travel preferences, service ratings, and overall satisfaction.

**▼ 📑 Main Dataset Features**

1. **Passenger Information**
   - `ID`
   - `Gender`
   - `Age`
   - `Customer Type`

2. **Flight Information**
   - `Type of Travel`
   - `Class`
   - `Flight Distance`
   - `Departure Delay`
   - `Arrival Delay`

3. **Service Ratings**
   - `Departure and Arrival Time Convenience`
   - `Ease of Online Booking`
   - `Check-in Service`
   - `Online Boarding`
   - `Gate Location`
   - `On-board Service`
   - `Seat Comfort`
   - `Leg Room Service`
   - `Cleanliness`
   - `Food and Drink`
   - `In-flight Service`
   - `In-flight Wifi Service`
   - `In-flight Entertainment`
   - `Baggage Handling`

4. **Target Variable**
   - `Satisfaction`

</details>

---

## 🎯 Case Study

This project addresses a real-world business problem where an airline needs to understand the factors influencing passenger satisfaction.

The analysis focuses on:

- Understanding overall passenger satisfaction.
- Analyzing satisfaction across different customer demographics.
- Comparing Business and Personal Travel experiences.
- Evaluating the relationship between passenger age and service ratings.
- Identifying service areas that may require improvement.
- Understanding how flight characteristics relate to customer experience.

---

## 📊 Main KPIs & Analysis Areas

- **👥 Total Passengers**
- **😊 Passenger Satisfaction Distribution**
- **⚧ Gender Distribution**
- **👤 Customer Type Distribution**
- **🎂 Passenger Age Distribution**
- **✈️ Type of Travel Analysis**
- **💺 Class Distribution**
- **📍 Flight Distance Distribution**
- **🕒 Departure and Arrival Delays**
- **📶 In-flight Wi-Fi Service Ratings**
- **🍽️ Food and Drink Ratings**
- **🪑 Seat Comfort Ratings**
- **🎬 In-flight Entertainment Ratings**
- **🧹 Cleanliness Ratings**
- **🛎️ On-board Service Ratings**

---

## ⚙️ Data Analysis Process

1. Imported the dataset using Pandas.
2. Explored the dataset using `head()`, `info()`, and other inspection methods.
3. Identified missing values using `isna().sum()`.
4. Removed missing values using `dropna()`.
5. Performed Exploratory Data Analysis (EDA).
6. Analyzed categorical variables using Count Plots.
7. Examined numerical distributions using Histograms and KDE plots.
8. Used Line Plots to explore service ratings across different passenger age groups.
9. Compared service ratings based on Type of Travel.
10. Created comparative visualizations to understand customer satisfaction patterns.

---

## 📐 Analysis Categories

**1. Passenger Demographics**

- Gender Distribution
- Passenger Age Distribution
- Customer Type Distribution

**2. Travel Behavior**

- Type of Travel
- Class Distribution
- Flight Distance Distribution

**3. Customer Satisfaction**

- Satisfaction Distribution
- Satisfaction by Gender
- Satisfaction by Customer Type
- Satisfaction by Type of Travel

**4. Service Quality Analysis**

- In-flight Wi-Fi Service
- Departure and Arrival Time Convenience
- Ease of Online Booking
- Gate Location
- Food and Drink
- Seat Comfort
- In-flight Entertainment
- On-board Service
- Check-in Service
- Cleanliness

**5. Comparative Analysis**

- Service Ratings by Age
- Service Ratings by Type of Travel
- Customer Satisfaction across Different Travel Categories

---

## 📈 Visualizations

The project uses different visualization techniques to explore the dataset:

- **Count Plots:** To analyze categorical variables and passenger satisfaction.
- **Histograms:** To understand passenger age and flight distance distributions.
- **KDE Plots:** To visualize numerical data distributions.
- **Line Plots:** To examine average service ratings across passenger age groups.
- **Grouped Bar Plots:** To compare service ratings across different travel categories.

---

## 🔍 Key Insights

The analysis investigates the following important questions:

1. **Passenger Satisfaction:** How are passengers distributed between Satisfied and Neutral or Dissatisfied categories?
2. **Customer Demographics:** How do passenger age and gender relate to satisfaction?
3. **Travel Preferences:** How does satisfaction differ between Business Travel and Personal Travel?
4. **Service Quality:** Which airline services show different rating patterns across passenger age groups?
5. **Customer Experience:** How do services such as Seat Comfort, Food and Drink, Cleanliness, and In-flight Entertainment contribute to the passenger experience?

*Note: Specific numerical findings should be added after reviewing the final charts and calculated results.*

---

## 💡 Conclusion

This project provides an exploratory analysis of airline passenger satisfaction using Python.

By examining passenger demographics, travel preferences, flight characteristics, and service quality ratings, the analysis helps identify patterns in customer experience and areas that may require improvement.

The findings can support airlines in understanding passenger expectations, improving service quality, and making data-driven decisions to enhance customer satisfaction.

---

## 🧰 Tools & Technologies Used

- **Python**
- **Pandas** – Data manipulation and cleaning.
- **NumPy** – Numerical operations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical data visualization.
- **Jupyter Notebook** – Data analysis environment.
