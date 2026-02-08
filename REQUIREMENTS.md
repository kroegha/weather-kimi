# Pretoria Weather App — Requirements

## Overview
Single-page weather application showing current and forecasted weather for Pretoria, South Africa with dynamic, animated graphics that respond to real-time weather conditions.

## Technical Stack
- **Single HTML file** with embedded CSS and JavaScript (no build tools)
- **Weather API:** Open-Meteo (free, no API key required)
- **Location:** Pretoria, South Africa (-25.7479, 28.2293)
- **Deployment:** Static file served via Dokploy at weather.fisher-tech.com

## Functional Requirements

### Current Weather Display
- Current temperature (°C)
- "Feels like" temperature
- Weather condition description (Clear, Cloudy, Rain, Thunderstorm, etc.)
- Humidity percentage
- Wind speed and direction
- UV Index
- Sunrise and sunset times
- Last updated timestamp

### Forecast
- 7-day forecast with daily high/low temperatures
- Weather condition icons for each day
- Day names (Mon, Tue, etc.)
- Precipitation probability per day

### Hourly Forecast
- Next 12 hours shown as a horizontal scrollable bar
- Temperature and condition icon per hour

## Visual/Design Requirements

### Dynamic Background
- **Clear/Sunny:** Gradient sky blue to light blue with animated sun (CSS radial gradient + glow animation)
- **Cloudy:** Grey gradient with floating cloud elements (CSS animated)
- **Rain:** Dark blue-grey gradient with animated falling raindrops (CSS keyframe animations)
- **Thunderstorm:** Dark gradient with lightning flash effects (CSS animation)
- **Snow:** Light grey-white gradient with animated falling snowflakes
- **Night:** Dark navy-to-black gradient with twinkling star animations
- Day/night determined by current time vs sunrise/sunset

### Dynamic Weather Elements
- Animated weather icon (large, center of hero section) — pure CSS/SVG, no external images
- Animated particles matching conditions (rain drops, snowflakes, sun rays)
- Smooth transitions between states when data refreshes

### Layout & Typography
- Mobile-first responsive design
- Clean, modern card-based layout
- Large hero section with current temp + condition
- Forecast cards below
- Font: system font stack (no external fonts required)
- Glassmorphism effect on cards (backdrop-filter: blur)

### Color Palette
- Adapts to weather: warm tones for sunny, cool tones for rain, dark for storms
- White/light text on dynamic backgrounds
- Semi-transparent card backgrounds

## Non-Functional Requirements
- Auto-refresh every 15 minutes
- Graceful error handling (show last cached data if API fails)
- Loading skeleton while fetching
- Total file size under 50KB
- Works in all modern browsers (Chrome, Firefox, Safari, Edge)
- No external dependencies (no jQuery, no React, no CDN imports)
- Pure HTML + CSS + vanilla JavaScript

## Open-Meteo API
- Endpoint: `https://api.open-meteo.com/v1/forecast`
- Parameters: `latitude=-25.7479&longitude=28.2293&current=temperature_2m,relative_humidity_2m,apparent_temperature,weather_code,wind_speed_10m,wind_direction_10m,uv_index&hourly=temperature_2m,weather_code&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max,sunrise,sunset&timezone=Africa/Johannesburg&forecast_days=7`

## Acceptance Criteria
1. Page loads and shows current Pretoria weather within 3 seconds
2. Background dynamically changes based on current weather condition
3. CSS animations run smoothly (no jank)
4. 7-day forecast displays correctly
5. Hourly scroll bar works on mobile and desktop
6. Night mode activates after sunset
7. All data refreshes automatically
8. No console errors
9. Works without any API keys
