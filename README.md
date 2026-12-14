# Weather App

A browser-based weather dashboard that provides current conditions and an upcoming forecast for any location supported by Visual Crossing.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Webpack](https://img.shields.io/badge/Webpack-8DD6F9?logo=webpack&logoColor=black)

## Overview

Weather App loads the weather for Kathmandu on startup and allows users to search for another city or region. The interface separates the current-day summary from the forecast, with responsive layouts for desktop and mobile screens.

### Features

- Search weather by city, address, or location
- View current temperature, conditions, and weather description
- Display daily high and low temperatures
- Monitor humidity, wind speed, UV index, and rain probability
- View sunrise and sunset times
- Switch between metric and US unit groups
- Browse the multi-day forecast in a scrollable panel
- Responsive glass-style interface with reduced-motion support

## Tech Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Page structure and search form |
| CSS3 | Responsive layout, styling, and animations |
| Vanilla JavaScript | Data fetching and DOM rendering |
| Webpack 5 | Bundling, CSS processing, and local development |
| Visual Crossing Timeline API | Weather and forecast data |
| dotenv / dotenv-webpack | Local API key configuration |

## Project Structure

```text
Weather-App/
├── src/
│   ├── data.js       # Visual Crossing API request
│   ├── index.html    # Application markup
│   ├── index.js      # Application behavior and rendering
│   └── style.css     # Layout and responsive styling
├── package.json      # Project dependencies and metadata
├── webpack.config.js # Development server and build configuration
└── README.md
```

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm
- A Visual Crossing API key

### 1. Clone the repository

```bash
git clone https://github.com/basnet194dipak/Weather-App.git
cd Weather-App
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure the API key

Create a `.env` file in the project root:

```dotenv
API_KEY=your_visual_crossing_api_key
```

The value is loaded by `dotenv` and injected into the browser bundle by `webpack.config.js`. Do not add real API credentials to source control or commit a populated `.env` file.

### 4. Start the development server

```bash
npx webpack serve
```

Open `http://localhost:8080` in a browser. The port may differ if it is already in use.

### 5. Create a production build

```bash
npx webpack
```

Generated files are placed in the `dist/` directory.

## Usage

1. The app automatically displays weather for Kathmandu.
2. Enter a city or location in the search field and select **Submit**.
3. Use the unit toggle to request metric or US unit data.
4. Review the current conditions on the left and upcoming days on the right.

## Data Source

Weather data is retrieved from the Visual Crossing Timeline API:

```text
https://weather.visualcrossing.com/VisualCrossingWebServices/rest/services/timeline/{location}?unitGroup={metric}&key={API_KEY}
```

API availability and returned values depend on the configured Visual Crossing account and network connectivity.

## Browser Support

The interface uses modern HTML, CSS, JavaScript, and Fetch API features. Recent releases of Chrome, Edge, Firefox, and Safari are recommended.

## Available Packages

The development dependencies include:

- `webpack` and `webpack-cli`
- `webpack-dev-server`
- `html-webpack-plugin`
- `html-loader`
- `style-loader`
- `css-loader`
- `dotenv`
- `dotenv-webpack`

## Author

Created by [Dipak Basnet](https://github.com/basnet194dipak).
