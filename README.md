# 📈 Stock Warriors

**Stock Warriors** is a cyberpunk-themed, risk-free stock trading simulator designed to teach financial literacy. Millions of new investors lose real money due to a steep learning curve. We solve this by providing a gamified sandbox where users start with ₹1,00,000 in virtual capital to trade real stocks using live market data. 

## ✨ Key Features
* **Live Market Data:** Fetches real-time NSE/BSE stock prices using the Yahoo Finance API.
* **Portfolio Tracking:** Calculates total invested capital, current value, and live Unrealized/Realized P&L.
* **Interactive Charts:** Features custom sparklines and 7-day historical price charts for technical analysis.
* **Market Intelligence:** Streams live news with basic algorithmic sentiment analysis (Bullish/Bearish/Neutral).
* **Global Leaderboard:** Ranks players by net worth and percentage gains to foster a competitive learning environment.
* **Cyberpunk Terminal UI:** A highly immersive, neon-themed interface complete with sound effects and responsive design.

## 🛠️ Tech Stack
* **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+), Bootstrap 5, Chart.js
* **Backend:** Python, Flask, Flask-SQLAlchemy, Flask-JWT-Extended, Flask-CORS
* **APIs:** `yfinance` (Yahoo Finance)

## 🚀 How to Run Locally

If you'd like to run this project on your own machine, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/stock-warriors.git
   cd stock-warriors
   ```

2. **Create a virtual environment & activate it:**
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\activate
   # On Mac/Linux:
   source venv/bin/activate
   ```

3. **Install the required dependencies:**
   ```bash
   pip install flask flask-cors flask-sqlalchemy flask-jwt-extended werkzeug yfinance requests
   ```

4. **Run the backend server:**
   ```bash
   python app.py
   ```

5. **Open the Game:**
   Simply double-click the `index.html` file to open it in your browser, or serve it using a local live server.

## 👨‍💻 Author
Built by a 12th-grade PCM student merging a passion for entrepreneurship with self-taught full-stack development.
