# Weather App

A simple vanilla JavaScript weather app that lets you search for a city and view its current weather using the OpenWeather API.

## Features

- Search weather by city name
- Shows current temperature in Celsius
- Displays weather description and icon
- Handles empty or invalid city input with user-friendly messages

## Tech Stack

- HTML
- CSS
- JavaScript (no framework)
- OpenWeather Geocoding API + Current Weather API

## Project Structure

- `/home/runner/work/weather-app/weather-app/index.html` – App layout and script includes
- `/home/runner/work/weather-app/weather-app/styles.css` – Styling
- `/home/runner/work/weather-app/weather-app/script.js` – Weather fetch/search logic
- `/home/runner/work/weather-app/weather-app/config.js` – Local API key config (not committed)

## Setup

1. Get an API key from [OpenWeather](https://openweathermap.org/api).
2. In the project root, create `config.js`:

```js
const config = {
  WEATHER_API_KEY: "your_api_key_here"
};
```

3. Open `/home/runner/work/weather-app/weather-app/index.html` in your browser.

## Usage

1. Enter a city name in the search box.
2. Click **Search**.
3. View current weather details.

## Notes

- `config.js` is ignored by git (`.gitignore`) to help keep your API key private.
- The geocoding request currently appends a fixed country code (`1`) in `script.js`.
