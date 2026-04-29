# 🌦️ Weather Analytics & Reporting System

## 📌 Overview

This project is a **Python-based weather analytics system** that collects, stores, analyzes, and visualizes weather data for any city.

It integrates real-time data from APIs and provides:

* Daily weather insights
* Historical trend analysis
* Data visualization (bar charts, radar charts, time series)
* Future temperature forecasting visualization

---

## 🚀 Features

### 1. Current Day Report

* Displays:

  * Temperature (min / max)
  * Humidity
  * Wind speed
  * Pressure
* Includes **bar chart + radar chart visualization**

---

### 2. Historical Data Analysis

* Time-series temperature visualization
* Humidity vs wind speed trends
* Statistical insights:

  * Correlation matrix
  * Max / Min / Average temperature

---

### 3. Future Forecast Visualization

* Uses external API for prediction
* Displays:

  * Max / Min temperature trends

---

### 4. Data Persistence

* Stores weather data locally as CSV
* Prevents duplicate entries

---

## 🧠 Tech Stack

* Python
* pandas → data manipulation
* matplotlib → visualization
* numpy → numerical operations
* requests → API communication

---

## 📂 Project Structure

```
weather-analytics/
│── main.py
│── report.py
│── requirements.txt
│── README.md
│── .env.example
│
├── data/
├── screenshots/ here save your screenshots

```

---

## ⚙️ Installation

```bash
git clone https://github.com/RayanShaiaa-cmd/Smart-Data-Analyzer.git
cd Smart-Data-Analyzer
code . (To open it in vs code)
open terminal
pip install -r requirements.txt
```

---

## 🔑 Environment Setup

Create a `.env` file:

```
API_KEY=your_openweathermap_api_key
```

---

## ▶️ Usage

```bash
python main.py
```

Then choose from the menu:

```
1 → Today’s report  
2 → Specific date  
3 → Historical analysis  
4 → Future forecast  
5 → Save today’s data  
```

---

## 📊 Example Output

* Bar chart of weather features
* Radar chart visualization
* Time-series plots

*(Add screenshots here for better impact)*

---

## ⚠️ Known Issues

* CSV must exist before running (needs handling improvement)
* Some normalization logic needs refinement
* API error handling can be improved

---

## 🔧 Future Improvements

* Add GUI (Tkinter / Web App)
* Add machine learning forecasting
* Improve data validation
* Deploy as API

---

## 👨‍💻 Author

Rayan Shaiaa
AI Student | Data & ML Enthusiast

---

## ⭐ Why This Project Matters

This project demonstrates:

* Data engineering basics
* API integration
* Data analysis & visualization
* Clean modular Python design

---