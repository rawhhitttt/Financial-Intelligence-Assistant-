# FinSight AI

FinSight AI is an AI-powered financial intelligence platform that combines real-time market data, news aggregation, sentiment analysis, and machine learning models to help users make informed investment decisions.

## 🚀 Features

* Real-time stock market data and analytics
* AI-assisted stock trend prediction
* Financial news aggregation with sentiment analysis
* Personalized investment insights
* JWT-based authentication and secure session management
* Responsive dashboard for monitoring portfolios and market trends

## 🛠 Tech Stack

**Frontend**

* Next.js
* TypeScript
* TailwindCSS

**Backend**

* Node.js
* Express.js
* JWT Authentication

**Database**

* MySQL

**AI & ML**

* Python
* FastAPI
* FinBERT
* Gemini API

**Data Providers**

* Finnhub API
* Twelve Data API
* News API

---

## ⚙️ Environment Variables

Create a `.env` file and configure the following variables:

### Database

```bash
DB_HOST=
DB_PORT=
DB_USER=
DB_PASS=
DB_NAME=
```

### Authentication

```bash
JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=
```

### Firebase

```bash
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=

FIREBASE_ADMIN_PROJECT_ID=
FIREBASE_ADMIN_CLIENT_EMAIL=
FIREBASE_ADMIN_PRIVATE_KEY=
```

### External APIs

```bash
GEMINI_API_KEY=
NEWS_API_KEY=
FINNHUB_API_KEY=
TWELVE_DATA_API_KEY=
```

---

## 🚦 Running Locally

Clone the repository

```bash
git clone https://github.com/<username>/FinSight-AI.git

cd FinSight-AI
```

Install dependencies

```bash
npm install
```

Run the frontend

```bash
npm run dev
```

---

## 🧠 Running the ML Service

Navigate to the ML service

```bash
cd ml_service
```

Install dependencies

```bash
pip install -r requirements.txt
```

Start the FastAPI server

```bash
uvicorn app.main:app --reload --port 8001
```

The Next.js application automatically forwards prediction requests to the ML service.

---

## 📈 Deployment

The application can be deployed on Vercel with a production MySQL database and the required API credentials configured in Project Settings.

##
