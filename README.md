# 🌦️ Classy Weather — Weather Forecast App

Classy Weather is a clean and simple **React weather forecast application** built using **class-based components**. The app allows users to search for a location and view a multi-day weather forecast, including temperature ranges and weather conditions, powered by the **Open-Meteo API**.

This project intentionally uses **React class components** to demonstrate understanding of lifecycle methods and state management in legacy and enterprise React codebases.

## 🚀 Live Demo

👉 **Netlify Deployment:** https://ahish-classy-weather.netlify.app/
👉 **GitHub Repository:** https://github.com/T-Ahish/classy-weather

## 🎯 Features

- Search weather by city or location name
- Fetch geolocation data and weather forecast dynamically
- Display multi-day weather forecast
- Weather icons based on weather codes
- Temperature range (min / max) display
- Country flag display based on location
- Loading state handling
- Search persistence using localStorage
- Clean and minimal UI

## 🧠 What I Learned

This project helped reinforce important React concepts, especially around **class-based components**, including:

- Managing component state using `this.state`
- Handling side effects with lifecycle methods (`componentDidMount`, `componentDidUpdate`)
- Performing asynchronous API calls using `fetch`
- Error handling in async operations
- Persisting user input using `localStorage`
- Conditional rendering based on loading and data availability
- Structuring UI logic inside render methods
- Working with external APIs and data transformation

## 🛠️ Tech Stack

- React (Class Components)
- JavaScript (ES6+)
- HTML5
- CSS3
- Open-Meteo API

## 📁 Project Structure

```
src/
  components/
      Day.js
      Input.js
      Weather.js
  utils/
      convertToFlag.js
      formatDay.js
      getWeatherIcon.js
  App.js
  index.js
  index.css
public/
  index.html
  manifest.json
  robots.txt
```

## ▶️ Getting Started

Clone the repository:

```bash
git clone https://github.com/T-Ahish/classy-weather.git
```

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm start
```

The application will be available at:

```
http://localhost:3000
```

## 📸 Screenshots

```
./screenshots/classy-weather-1.png
./screenshots/classy-weather-2.png
```

## ✅ Possible Improvements

- Convert class components to functional components with hooks
- Add error messages for invalid locations
- Add temperature unit toggle (°C / °F)
- Improve accessibility and keyboard navigation
- Add caching to reduce repeated API calls

## 📜 License

This project is licensed under the **MIT License**.

## ⭐ Author

**Ahish T**  
Frontend Engineer | React | Next.js | TypeScript  
GitHub: https://github.com/T-Ahish  
LinkedIn: https://www.linkedin.com/in/ahish-t

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss improvements.
