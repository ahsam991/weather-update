# 🌤 আবহাওয়া বট (Weather & Traffic Bot)

Welcome to the **আবহাওয়া বট** (Weather Bot) project! This is a dynamic, single-page web application designed to provide real-time weather information, animated weather effects, GPS-based route planning, and automated Telegram alerts for users in Bangladesh (and beyond).

## ✨ Features

- **Real-Time Weather:** Accurate current weather conditions, temperature (actual and "feels like"), humidity, wind speed, pressure, and precipitation via the Open-Meteo API.
- **7-Day Forecast:** View the upcoming week's weather with dynamically populated data.
- **Air Quality Index (AQI):** Stay healthy with real-time Air Quality data, categorizing air conditions into Good, Moderate, and Poor.
- **GPS tracking & Dynamic Route Planning:** Find the best route to your destination! Simply define where you want to go, and the app will use GPS to track your location, draw a route on an interactive Leaflet Map (powered by OSRM), and provide traffic & travel time estimates based on peak hours.
- **Animated Weather Backgrounds:** Experience a "live" UI! The app's background dynamically changes based on the weather condition (e.g., animated rain drops, moving clouds, or a pulsing sun effect).
- **Automated Telegram Bot Integration:** Connect your own Telegram Bot using your Bot Token and Chat ID to receive automated updates at specific times (Morning, Office commute, Noon, Evening, Night) or custom schedules.
- **Fully Responsive & Micro-Interactions:** Modern, glassmorphism UI with vibrant colors and engaging hover animations to make the layout feel alive.

## 🛠️ Technology Stack

- **Frontend Core:** HTML5, CSS3, Vanilla JavaScript
- **Map Integration:** Leaflet.js
- **APIs Used:**
  - **Open-Meteo:** For highly accurate Weather and Air Quality data
  - **Nominatim (OpenStreetMap):** For Geocoding (Location to Coordinates)
  - **OSRM (Open Source Routing Machine):** For GPS route calculations
  - **Telegram Bot API:** For sending scheduled alert messages

## 🚀 Setup & Usage Guide

To use this application, you do not need any complex server backend. It runs entirely in your web browser!

1. **Open the App:** Simply double click on the `weather-bot.html` file to open it in any modern web browser (e.g., Chrome, Firefox, Edge).
2. **Setup Location:**
   - In the "সেটআপ (Setup)" tab, either type the name of your desired location (e.g., "Dhaka" or "Mirpur") or click the `GPS` button to detect your accurate location automatically.
3. **Setup Telegram Alerts (Optional but highly recommended!):**
   - Go to Telegram and search for `@BotFather`.
   - Create a new bot (`/newbot`) and copy your **Bot Token**.
   - Start a chat with the `@userinfobot` to find your unique **Chat ID**.
   - Input both the Token and Chat ID into the Setup tab, and select the times you'd like to receive automatic updates.
   - Click **"বট চালু করুন" (Start Bot)**.
4. **View Weather & Route:**
   - Navigate to the **"আবহাওয়া (Weather)"** tab to view your forecast, AQI, and the new visual background effects.
   - Navigate to the **"ট্রাফিক (Traffic)"** tab to enter your destination and calculate your GPS route on the map!

## 🔧 Customization

The design system utilizes CSS Variables at the top of the `<style>` block. You can easily modify the primary colors, surface tones, and fonts by editing the `:root` variables in `weather-bot.html`.

Enjoy a more animated, feature-rich weather tracking experience!
