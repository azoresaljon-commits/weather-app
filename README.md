# Weather App

A beautiful weather application built with Vue.js 3 and Tailwind CSS.

## Features

- 🔍 Search weather by city name
- 🌡️ Display current temperature, humidity, and wind speed
- 🎨 Beautiful glassmorphism UI with gradient background
- 📱 Fully responsive design
- 🌐 Integration with OpenWeatherMap API

## Project Setup

### Install Dependencies

```bash
npm install
```

### Development Server

```bash
npm run dev
```

The app will open at `http://localhost:3000`

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Configuration

Before using the app:

1. Get a free API key from [OpenWeatherMap](https://openweathermap.org/api)
2. Open `src/App.vue` and replace `YOUR_API_KEY` with your actual API key
3. Search for any city to get weather information

## Technologies Used

- **Vue.js 3** - Progressive JavaScript framework
- **Vite** - Next generation frontend tooling
- **Tailwind CSS** - Utility-first CSS framework
- **Axios** - HTTP client
- **PostCSS** - CSS transformation tool

## Project Structure

```
weather-app/
├── src/
│   ├── App.vue          # Main Vue component
│   ├── main.js          # Application entry point
│   └── style.css        # Global styles with Tailwind
├── index.html           # HTML template
├── vite.config.js       # Vite configuration
├── tailwind.config.js   # Tailwind configuration
├── postcss.config.js    # PostCSS configuration
└── package.json         # Project dependencies
```

## License

MIT
