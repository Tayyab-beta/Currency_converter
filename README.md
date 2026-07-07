# Currency Converter

A real-time currency converter web app that fetches live exchange rates using an external API, with country flags for a clean visual experience.

## 🔗 Live Demo
https://tayyab-beta.github.io/currency-converter/

## 🛠️ Built With
- HTML5
- CSS3
- JavaScript (Vanilla)
- Exchange Rate API

## ✨ Features
- Convert between multiple currencies with live, up-to-date exchange rates
- Dropdown selectors for "From" and "To" currencies
- Country flags automatically update based on the selected currency
- Clean, responsive card-based UI
- Real-time API calls triggered on button click

## 📚 What I Learned
- Making asynchronous API calls with `fetch()` and handling responses
- Working with JSON data from a third-party API
- Dynamically updating the DOM (flags, results) based on user input
- Handling dropdown `onchange` events in vanilla JavaScript
- Basic error handling for failed API requests

## ⚙️ How It Works
1. User enters an amount and selects "From" and "To" currencies
2. On clicking "Get Exchange Rate," the app calls the exchange rate API
3. The API returns the current conversion rate
4. The app calculates and displays the converted amount, updating the flags to match the selected currencies

## 🚀 Getting Started
Clone the repo and open `index.html` in your browser:
\```bash
git clone https://github.com/Tayyab-beta/currency-converter.git
\```
