Project working link: https://jellu28.github.io/Weather-app/
# 🌦️ Responsive Finnish Weather App

A sleek, modern, and fully responsive web application that provides real-time weather information using the OpenWeatherMap API. The interface and weather data are fully localized in Finnish.

![](img/screenshot.png)

## ✨ Features
- **Global Search:** Find current weather conditions for any city worldwide.
- **Finnish Localization:** Complete UI translation and localized weather descriptions (`lang=fi`).
- **Dynamic Date Formatting:** Automatically displays the current day, date, and month formatted according to Finnish standards.
- **Contextual Visuals:** Dynamic weather icons change automatically based on current weather states (Clear, Clouds, Rain, Drizzle, Snow, Thunderstorm, Mist/Fog).
- **Fully Responsive Design:** Optimized for seamless display on desktops, tablets, and smartphones.

## 🚀 How to Run Locally
1. Clone this repository to your local machine.
2. Get a free API Key from [OpenWeatherMap](https://openweathermap.org).
3. Open `index.html` in your code editor and replace the placeholder string with your actual API key:
   ```javascript
   const apiKey = "YOUR_API_KEY_HERE";
   ```
4. Open `index.html` directly in any standard web browser.

## 🛠️ Tech Stack
- HTML5
- CSS3 (Flexbox, Linear Gradients, Custom Google Fonts)
- Vanilla JavaScript (Async/Await Fetch API)

## 🔒 Security & API Key Management
To follow security best practices and prevent API key leaking, the actual `apiKey` variable has been replaced with a placeholder in the public repository. 

If you are a recruiter reviewing the live deployment on GitHub Pages, please note that the weather fetch will return an error unless a valid OpenWeatherMap API key is provided. You can test the application fully by cloning the repository and adding your own key locally.

