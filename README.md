# 🌦️ Weather App

A modern weather application that provides real-time weather information for cities around the world using the OpenWeather API. The application features a clean glassmorphism UI, smooth animations, responsive design, and location-based weather detection.

![Weather App Banner](./assets/weather-preview.png)

---

## 🔗 Links

🌐 [Live Website](https://live-weather-forecasting.vercel.app)

💻 [Source Code](https://github.com/adityak71/weather-app)

👨‍💼 [LinkedIn](https://www.linkedin.com/in/aditya-kumar-lpu)

---

## ✨ Features

### 🌍 Location Based Weather

* Detects user's current location using Geolocation API.
* Fetches real-time weather data automatically.
* Displays country flag dynamically.

### 🔍 Search Weather

* Search weather information for any city worldwide.
* Instant weather updates.
* Clean search interface with responsive design.

### 📊 Weather Information

* Current temperature.
* Weather condition description.
* Wind speed.
* Humidity.
* Cloud percentage.
* Country information.

### 🎨 Modern UI

* Glassmorphism design.
* Responsive layout.
* Animated weather icons.
* Interactive weather cards.
* Smooth transitions and hover effects.
* Mobile-friendly interface.

---

## 🛠️ Tech Stack

### Frontend

* HTML5
* CSS3
* JavaScript (Vanilla JS)

### APIs

* OpenWeather API
* Geolocation API

### Deployment

* Vercel

---

## 📂 Project Structure

```bash
Weather-App/
│
├── assets/
│   ├── cloud.png
│   ├── favicon.ico
│   ├── humidity.png
│   ├── location.png
│   ├── search.png
│   ├── wind.png
│   ├── weather-preview.png
│   └── loading.gif
│
├── css/
│   └── style.css
│
├── script/
│   └── app.js
│
├── index.html
└── README.md
```

---

## 🧠 Key Learnings

### JavaScript

#### Tab Switching Logic

One of the most important concepts implemented in this project was tab switching.

Learned how to:

* Identify currently active tab.
* Remove active state from previous tab.
* Add active state to selected tab.
* Hide unnecessary containers.
* Show only relevant sections.

Example workflow:

```javascript
Remove Active Class
↓
Hide Previous Section
↓
Activate New Tab
↓
Show Corresponding Section
```

---

### DOM Manipulation

Learned how to:

* Select elements using data attributes.
* Update content dynamically.
* Manipulate classes using:

```javascript
classList.add()
classList.remove()
classList.contains()
```

* Create reusable UI update functions.

---

### API Handling

Learned:

* Fetch API
* Async/Await
* Error Handling
* JSON Parsing

Example Flow:

```javascript
Request Data
↓
Loading Screen
↓
API Response
↓
Extract Required Data
↓
Update UI
↓
Hide Loader
```

---

### Geolocation API

Learned how to:

* Request location permission.
* Store coordinates.
* Use latitude and longitude for API requests.
* Handle permission denial cases.

---

## 🎨 CSS Learnings

### Glassmorphism

Implemented:

* backdrop-filter
* transparency
* blur effects
* modern card styling

---

### Flexbox

Used extensively for:

* Centering elements
* Card layouts
* Responsive design
* Navigation tabs

---

### Animations

Implemented:

### Floating Animation

```css
@keyframes float
```

Used for weather icons.

---

### Fade-In Effects

```css
@keyframes fadeInUp
```

Used when displaying weather information.

---

### Hover Effects

Created interactive cards using:

```css
transform: translateY()
transition
box-shadow
```

---

## ⚡ Challenges Faced

### 1. API Integration

Challenge:

* Understanding API response structure.
* Extracting nested data correctly.

Solution:

* Used console logging.
* Explored JSON structure carefully.

---

### 2. Tab Management

Challenge:

Switching between:

* Your Weather
* Search Weather

without UI conflicts.

Solution:

Created a centralized tab switching function and controlled visibility using CSS classes.

---

### 3. Geolocation Permissions

Challenge:

Users may deny location access.

Solution:

Created a dedicated permission screen and fallback workflow.

---

### 4. Loading States

Challenge:

Preventing blank screens while waiting for API response.

Solution:

Implemented loading containers and proper UI transitions.

---

### 5. Responsive Layout

Challenge:

Weather cards breaking on smaller screens.

Solution:

Used:

```css
flex-wrap
media queries
responsive widths
```

to ensure proper display across devices.

---

## 🔮 Future Improvements

* 5-Day Weather Forecast
* Hourly Forecast
* Dark / Light Theme Toggle
* Weather Maps Integration
* Air Quality Index
* Sunrise & Sunset Information
* Recent Search History
* Weather Based Backgrounds
* PWA Support
* Voice Search

---

## 📸 Screenshots

### Home Page

![Home Page Preview](./assets/weather-preview.png)

### Search Weather

![Search weather Preview](./assets/search-weather-preview.png)


## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/adityak71/Weather-App.git
```

Navigate to project folder:

```bash
cd weather-app
```

Open:

```bash
index.html
```

Or use Live Server.

---

## 🤝 Contributing

Contributions are welcome.

Feel free to fork the repository and submit a pull request.

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Aditya Kumar**

Computer Science Engineering Student

Built with ❤️ while learning modern JavaScript, API integration, DOM manipulation, responsive design, and UI development.
