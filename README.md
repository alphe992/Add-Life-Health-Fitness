# Paradise Health & Fitness 🏋️‍♂️🥗📊

> **All-in-One Health, Fitness & Nutrition Tracking Web Application**  
> Developed with modern HTML5, CSS3, and Vanilla JavaScript with interactive visual analytics and a responsive, mobile-first interface.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Vanilla JS](https://img.shields.io/badge/JavaScript-ES6+-yellow.svg)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![CSS3](https://img.shields.io/badge/CSS3-Mobile--First-blue.svg)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Chart.js](https://img.shields.io/badge/Analytics-Chart.js-ff6384.svg)](https://www.chartjs.org/)

---

## 🌟 Overview

**Paradise Health & Fitness** is an intuitive, all-in-one web application designed to help users track workouts, plan and monitor daily nutrition, record vital physical metrics, and visualize progress through responsive visual analytics. Engineered with a mobile-first philosophy, it features offline-ready client-side persistence via LocalStorage, zero backend installation overhead, and a sleek dark fitness dashboard.

---

## ✨ Key Features

### 1. 📊 Interactive Visual Analytics
- **Calorie Balance Trend**: Interactive bar and line charts comparing daily calorie intake (nutrition) against calories burned (exercise) with a net target baseline.
- **Workout Volume by Category**: Donut chart visualizing workout time distribution across Strength, Cardio, HIIT, Mobility/Yoga, Walking, and Sports.
- **Weight & BMI Progression**: Smooth time-series line chart monitoring body weight against customized target goals.
- **Sleep & Recovery Consistency**: Bar chart displaying nightly sleep duration against recommended 8-hour sleep targets.
- **Multi-Range Filtering**: Seamlessly toggle between 7-Day, 14-Day, and 30-Day performance windows.

### 2. 🏋️ Intuitive Workout Logging
- Comprehensive workout logging with fields for name, category, duration, calories burned, intensity level, and set/rep notes.
- Quick 1-click workout presets (e.g., *5K Outdoor Run*, *Upper Body Push & Pull*, *HIIT Blast*, *Recovery Yoga*).
- Category filtering tabs and instant deletion with real-time calorie burn recalculations.

### 3. 🥗 Daily Nutrition & Hydration Tracker
- Categorized meal logging for Breakfast, Lunch, Dinner, and Snacks.
- Real-time macronutrient breakdown for **Protein**, **Carbohydrates**, and **Healthy Fats** with progress bars and macro ratio donut chart.
- Interactive water tracker with visual bottle level and quick **+250ml** and **+500ml** logging buttons.

### 4. 💓 Daily Metrics & Vitals
- **BMI Calculator**: Automatic BMI calculation from height and weight with instant health status indicators (Underweight, Normal, Overweight, Obese).
- Sleep tracker logging duration and qualitative ratings (Restful, Fair, Restless).
- Resting heart rate (bpm) and daily mood/energy indicators.

### 5. 📱 Responsive, Mobile-First Design
- Dedicated bottom navigation bar on mobile devices (< 840px) with minimum 44px touch targets.
- Clean header navigation bar on tablet and desktop screens.
- Modern dark mode aesthetic with high-contrast accents (Electric Cyan, Emerald, Amber, Rose).
- Micro-interactions, animated metric progress bars, and custom toast notifications.

### 6. 💾 Client-Side Storage & Data Portability
- Persistent state management using browser `localStorage`.
- **1-Click 14-Day Demo Data Seeder**: Instant demonstration mode populating realistic history for workouts, meals, vitals, and charts.
- **JSON Export & Import**: Easy backup and restoration of user data across devices without privacy risks.

---

## 🛠️ Tech Stack & Architecture

- **Markup**: HTML5 (Semantic elements: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`)
- **Styling**: Modern CSS3 (CSS Variables, Flexbox, CSS Grid, Media Queries, Keyframe Animations)
- **Scripting**: Modern Vanilla JavaScript (ES6+ Classes, Event-driven architecture, CustomEvents, LocalStorage API)
- **Data Visualization**: [Chart.js](https://www.chartjs.org/) via CDN
- **Icons**: [Lucide Icons](https://lucide.dev/) via CDN

---

## 📁 Project Structure

```text
paradise-health-fitness/
├── index.html            # Main single-page application shell & semantic layout
├── css/
│   └── style.css         # Design system, CSS variables, mobile-first layout & themes
├── js/
│   ├── store.js          # State management, LocalStorage CRUD, streaks & demo data seeder
│   ├── charts.js         # Chart.js initialization, configuration, and dynamic updates
│   ├── ui.js             # UI view controller, modal handlers, toast manager & DOM renderer
│   └── app.js            # Application bootstrap and initialization
└── README.md             # Project documentation & resume showcase
```

---

## 🚀 Getting Started

### Option 1: Direct File Open
No build tools or Node.js environment required! Simply double-click `index.html` or open it in any modern browser:
```bash
# On Windows
start index.html
```

### Option 2: Local HTTP Server (Recommended)
Using Python or Node.js live-server:
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js npx serve
npx serve .
```
Then visit `http://localhost:8000` in your web browser.

---

## 💼 Resume & Interview Showcase

If you are featuring this project on your resume or portfolio, here are polished bullet points and technical talking points:

### 📄 Optimized Resume Bullet Points:
- **Bullet 1 (Impact-Driven)**: *Architected and launched **Paradise Health & Fitness**, an all-in-one health and fitness SPA using HTML5, CSS3, and Vanilla JavaScript, enabling seamless logging of workouts, meals, hydration, and daily vitals with 100% offline persistence.*
- **Bullet 2 (Technical & UX)**: *Engineered interactive visual analytics with Chart.js, rendering multi-series caloric balances, macronutrient distributions, and weight trends across configurable 7, 14, and 30-day lookback windows.*
- **Bullet 3 (Responsive Engineering)**: *Designed a mobile-first responsive interface featuring dynamic bottom-navigation, accessible modals, and a zero-dependency LocalStorage state manager with JSON backup/restore capabilities.*

### 🎙️ Technical Interview Talking Points:
1. **State Management**: *"I designed a modular event-driven Store class using the browser's LocalStorage. Whenever data is modified, it emits a decoupled custom event (`fitness-data-updated`) that triggers reactive updates in the UI and Chart managers."*
2. **Performance & Visualization**: *"Rather than re-rendering heavy canvas objects repeatedly, `AnalyticsManager` destroys and re-instantiates Chart.js instances cleanly with tailored dark-mode color palettes and responsive aspect ratios."*
3. **Mobile-First UX**: *"I implemented a dual navigation system that serves a bottom navigation bar for mobile touchscreens and automatically switches to an expanded header navigation on desktop viewports."*

---

## 📄 License

This project is licensed under the MIT License - feel free to use and modify for personal and commercial projects.
