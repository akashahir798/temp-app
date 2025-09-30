# Aurora Weather

Aurora Weather is a sleek, single-page web application that provides real-time weather information with a modern glassmorphism UI and an animated aurora background. Built entirely in a single HTML file, it combines HTML, CSS, and JavaScript to create an immersive experience for checking current weather conditions anywhere in the world.[1]

## Description

This project fetches live weather data from WeatherAPI.com and displays it in an elegant, responsive interface. The design features a dark theme with subtle gradients, blurred glass panels, and dynamic animations that mimic aurora lights. It's optimized for both desktop and mobile devices, making it easy to search for cities and view key metrics like temperature, air quality, and more.[1]

## Features

- **Search Functionality**: Enter a city name (e.g., London, New York, Delhi) to get instant weather updates.[1]
- **Current Weather Display**: Shows temperature, feels-like temperature, condition icon, humidity, wind speed, UV index, and location details.[1]
- **Air Quality Index (AQI)**: Includes a color-coded gauge and label based on US EPA standards, with categories from "Good" to "Hazardous".[1]
- **Unit Toggle**: Switch between Celsius (°C) and Fahrenheit (°F) with a simple button interface.[1]
- **Animated Background**: A mesmerizing aurora effect using CSS gradients and animations for a visually appealing experience.[1]
- **Condition Icons**: Custom SVG icons for various weather types like rain, thunder, snow, fog, cloudy, and clear, with day/night variations.[1]
- **Error Handling**: Displays messages for invalid locations or network issues.[1]
- **Responsive Design**: Adapts to different screen sizes, with layout adjustments for mobile devices.[1]
- **Local Storage**: Remembers the last searched city for quick reloads.[1]

## Setup

Since this is a single-file project, no complex installation is required:

1. Download or copy the `index.html` file.
2. Obtain a free API key from [WeatherAPI.com](https://www.weatherapi.com/) (sign up required).
3. Open the file in a text editor and replace the placeholder API key in the JavaScript section: `const APIKEY = 'f7d2f6a89e57427b889151219252709';` with your own key.[1]
4. Save the file and open it in any modern web browser.

Note: The app uses HTTPS for API calls to avoid mixed-content issues on secure sites.[1]

## Usage

1. Open `index.html` in your browser.
2. Type a city name in the search bar and press "Get Weather" or Enter.
3. View the weather details in the main card.
4. Toggle between °C and °F using the unit buttons.
5. The app defaults to London on first load if no previous city is stored.[1]

For development, you can edit the HTML/CSS/JS directly in the file. It's self-contained, so no external dependencies are needed beyond the browser and internet connection for API fetches.[1]

## Technologies Used

- **HTML5**: For structure and semantics.
- **CSS3**: For styling, animations, glassmorphism effects, and responsive layouts using media queries.[1]
- **JavaScript (ES6+)**: For API integration, DOM manipulation, event handling, and dynamic rendering.[1]
- **External API**: WeatherAPI.com for real-time weather and AQI data.[1]

This project demonstrates clean, efficient web development practices and can be a great starting point for learning about APIs, responsive design, and UI animations. If you encounter issues, ensure your API key is valid and check the browser console for errors.

[1](https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/87422654/ebac63f4-eda5-4314-91ff-08356d402367/index.html)
