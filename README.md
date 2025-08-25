# 🌦️ Weather Insights Dashboard - Power BI

![Weather Dashboard Preview](docs/dashboard-preview.jpg)

A **Power BI dashboard** that visualizes both **real-time weather data (via API)** and **historical weather trends (via dataset)**.  
It integrates **WeatherAPI.com** for live monitoring and uses **Excel/CSV data** for long-term insights.  

This project was built by combining learning resources and tutorials, particularly from [this YouTube video](https://youtu.be/P8HB8dMfKNc?si=rDl3lnRB9WINagpJ).  

---

## 🌍 Overview

The dashboard is designed to:
- Display **real-time weather conditions** (temperature, humidity, wind, AQI, PM10/PM2.5, solar radiation).  
- Visualize **historical weather trends** (rainfall, humidity, temperature ranges).  
- Provide **forecast analysis** (daily & hourly).  
- Offer **health suggestions** based on air quality.  

Perfect for smart cities 🌆, environmental monitoring 🌱, or learning Power BI + API integration.

---


## 🔧 Key Features

✅ **Live Data Integration**  
Connects to [WeatherAPI.com](https://www.weatherapi.com/) for real-time updates.  

✅ **Dynamic DAX Measures**  
- `AQI_StatusText`: Categorizes AQI (Good → Hazardous)  
- `PM10 Color`: Returns hex codes for conditional formatting  
- `AQI Suggestion`: Health advice based on pollution levels  

✅ **Auto-Refresh Ready**  
Configured for **scheduled refresh** in Power BI Service.  

✅ **Date Intelligence**  
Uses `TODAY()` and relative filters to show current context.  

✅ **Historical Analysis**  
Includes temperature, rainfall, and humidity trends from dataset.  

✅ **Modular Design**  
Separate measures and transformations for easy reuse.  

---

## 🚀 How to Use

### 1️⃣ Open in Power BI Desktop
- Download and open `Weather_Dashboard.pbix`  
- Ensure you have internet access (for API data)  

### 2️⃣ Update API Key (if needed)
- Go to **Transform Data > Power Query Editor**  
- Edit the query calling WeatherAPI  
- Replace placeholder API key with your own from [WeatherAPI.com](https://www.weatherapi.com/)  

⚠️ **Never commit your real API key to GitHub!**  

### 3️⃣ Refresh Data
- Click **Home → Refresh** to load latest weather + dataset values  

### 4️⃣ Publish to Power BI Service
- Go to **File → Publish → Publish to Power BI**  
- Enable **Scheduled Refresh** in the Service  

---

## 📈 Dashboard Preview

![Weather Dashboard Preview](docs/dashboard-preview.jpg)

| Visual | Description |
|--------|-------------|
| 🌡️ Current Conditions | Temp, humidity, wind, condition |
| 🎨 Air Quality Status | Color-coded AQI with status text |
| 💬 Health Suggestion | "Stay indoors", "Reduce outdoor time", etc. |
| 📅 Forecast Trends | Max/min temp, rain chance over 7 days |
| ☀️ Solar & UV | Radiation, UV index, sunrise/sunset |
| 📊 Historical Trends | Avg temp, rainfall, humidity |
| 🗺️ Geo Insights | Map-based weather visualization |

---

## 📐 DAX Measures Used

Below are the **main DAX measures** implemented in this project.

### 🔹 API-Based Measures

#### AQI_StatusText
```dax
AQI_StatusText = 
VAR AQI = ROUND(SELECTEDVALUE('Current'[current.air_quality.pm10]), 0)
RETURN
SWITCH(
    TRUE(),
    AQI <= 50, "Good",
    AQI <= 100, "Moderate",
    AQI <= 150, "Unhealthy for Sensitive",
    AQI <= 200, "Unhealthy",
    AQI <= 300, "Very Unhealthy",
    "Hazardous"
)
PM10 Color = 
VAR AQI = ROUND(SELECTEDVALUE('Current'[current.air_quality.pm10]), 0)
RETURN
SWITCH(
    TRUE(),
    AQI <= 50, "#43D946",
    AQI <= 100, "#fff570",
    AQI <= 150, "#ff9800",
    AQI <= 200, "#d99343",
    AQI <= 300, "#ff5b0f",
    "#d95243"
)
AQI Suggestion = 
VAR AQI = SELECTEDVALUE('Current'[current.air_quality.pm10])
RETURN
SWITCH(
    TRUE(),
    AQI <= 50, "Air is clean and healthy",
    AQI <= 100, "Acceptable air quality, stay active",
    AQI <= 150, "Sensitive groups should reduce outdoor time",
    AQI <= 200, "Limit prolonged outdoor exertion",
    AQI <= 300, "Avoid outdoor activity if possible",
    "Stay indoors, wear mask if outside"
)


---

### ✅ Final Notes

#### To use this `README.md`:
1. Save the entire content above into a file named `README.md`.
2. Place it in your project root folder.
3. Add these supporting files:
   - `docs/dashboard-preview.png` – screenshot of your dashboard
   - `docs/data-model.png` – from Power BI Model view
   - Fill `/dax-measures/`, `/power-query-scripts/`, etc.
4. Commit and push to GitHub.

Let me know if you'd like:
- A `SETUP_GUIDE.md`
- A `.gitignore` file
- Help uploading to GitHub

You're all set to publish a **professional, open-source Power BI project**! 🚀
<img src="docs/dashboard-preview.jpg" width="800">dashboard-preview.jpg