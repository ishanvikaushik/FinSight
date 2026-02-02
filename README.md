
# 💰 FinSim

**Personal Finance Decision Simulator & Risk Analysis Platform**

FinSim is a simulation-based web application that helps users understand the **long-term impact of everyday financial decisions**—such as spending, saving, debt, and investing—using **data analytics, machine learning, and AI-generated insights**.

Instead of tracking real transactions, FinSim focuses on **decision-making behavior**, allowing users to experiment safely, observe consequences, and build financial awareness without real-world risk.

Think of it as a **financial sandbox** — not a budgeting app, but a system that teaches *why* certain financial choices fail or succeed over time.

---

##  Table of Contents

* Overview
* System Architecture
* User Journey Flow
* Key Features
* Tech Stack
* Application Architecture
* API Design Overview
* Simulation & Analytics Logic
* Machine Learning Layer
* AI Insight Engine
* Security & Data Ethics
* Environment Setup
* Deployment
* Branching Strategy
* Future Enhancements
* License

---

##  Overview

FinSim allows users to:

* Simulate personal finance scenarios without real money
* Model income, expenses, savings, debt, and investments
* Visualize long-term financial outcomes month-by-month
* Analyze financial risk using analytics & ML
* Receive AI-generated explanations of financial decisions
* Use the app as a **real deployed product**, not a local demo

This project is built using **real-world engineering practices**, emphasizing **data-driven reasoning**, **system design**, and **measurable outcomes**, making it suitable for both learning and portfolio showcasing.

---

##  Core Philosophy

> *Financial mistakes are rarely immediate — their consequences compound silently.*

FinSim is designed to surface:

* Hidden trade-offs
* Delayed consequences
* Behavioral patterns
* Risk accumulation over time

---

##  System Architecture

### High-Level Architecture

```
Frontend (React + Vite)
        |
        | REST API
        ↓
Backend (FastAPI)
        |
        | ORM
        ↓
SQLite / PostgreSQL
        |
        ├── Analytics Engine
        ├── ML Models
        └── AI Insight Engine
```

* Frontend and backend are **independently deployed**
* No real financial data is stored
* All insights are generated from **simulated scenarios**

---

##  User Journey Flow

1. User enters hypothetical financial details:

   * Income
   * Expenses
   * Debt
   * Savings
   * Investment choice

2. System simulates month-by-month outcomes

3. User views:

   * Cash flow trends
   * Debt growth
   * Financial stress indicators

4. ML classifies financial behavior profile

5. AI explains:

   * Why risk is high or low
   * What decisions caused it
   * What trade-offs were involved

---

##  Key Features

###  Financial Scenario Simulation

* Month-wise cash flow modeling
* Debt accumulation logic
* Emergency fund depletion tracking
* Investment growth simulation

---

###  Analytics & Risk Metrics

Computed metrics include:

* Savings rate
* Lifestyle inflation index
* Emergency fund coverage (months)
* Debt dependency ratio
* Financial stress probability

All metrics are **deterministic and explainable**.

---

###  Exploratory Data Analysis (EDA)

* Synthetic financial data generation
* Pattern discovery across simulated users
* Correlation analysis between decisions and outcomes
* Used to validate assumptions and guide ML models

---

###  Machine Learning Layer

* **Clustering (KMeans)**
  Classifies users into behavioral profiles:

  * Spender
  * Balanced
  * Saver

* **Regression Models**
  Predict time-to-financial-stress based on user parameters

ML is used as a **supporting tool**, not as a black box.

---

###  AI Insight Engine

* Converts analytics into human-readable explanations
* Explains *why* a decision is risky or sustainable
* Highlights long-term trade-offs and compounding effects

Example:

> “Although income is high, lifestyle inflation increases financial stress probability by 1.7× within 9 months.”

---

###  Visualization Dashboard

* Cash balance over time
* Debt growth curves
* Stress probability trends
* Behavioral profile classification

---

## 🛠 Technology Stack

| Layer      | Technology                | Purpose                 |
| ---------- | ------------------------- | ----------------------- |
| Frontend   | React, Vite, Tailwind CSS | UI & visualization      |
| Backend    | Python, FastAPI           | REST API                |
| Database   | SQLite / PostgreSQL       | Data storage            |
| Analytics  | Pandas, NumPy             | Data processing         |
| ML         | Scikit-learn              | Clustering & prediction |
| AI         | LLM API                   | Insight generation      |
| Charts     | Recharts / Chart.js       | Visualization           |
| Deployment | Vercel, Render            | Hosting                 |

---

##  Application Architecture

### Frontend

* Component-based React architecture
* Pages:

  * Financial Input
  * Simulation Results
  * Analytics Dashboard
* API service layer for backend communication

### Backend

* Modular FastAPI structure
* Clear separation of:

  * Simulation logic
  * Analytics
  * ML inference
  * AI insight generation

---

##  API Design Overview

### Simulation

```
POST /simulate
```

Runs a financial simulation and returns outcomes

### Analytics

```
GET /analytics
```

Returns computed financial metrics

### ML Insights

```
GET /risk-profile
```

Returns behavioral cluster and risk percentile

### AI Explanation

```
POST /insights
```

Returns AI-generated financial explanation

---

##  Simulation & Analytics Logic

1. Initialize monthly state
2. Apply income and expenses
3. Update debt and savings
4. Apply investment growth
5. Track stress indicators
6. Repeat for N months
7. Aggregate results for analytics

This logic is:

* Deterministic
* Testable
* Extendable

---

##  Security & Data Ethics

* No real financial data required
* No transaction handling
* Educational & simulation-only
* No financial advice
* Transparent assumptions
* Environment variables used for secrets

---

##  Environment Setup

### Backend `.env`

```
PORT=8000
AI_API_KEY=
```

### Frontend `.env`

```
VITE_API_BASE_URL=https://your-backend-url.onrender.com
```

---

##  Deployment

### Backend

* Hosted on Render
* Auto-deploy from GitHub
* Environment variables configured securely

### Frontend

* Hosted on Vercel
* Auto-deploy on push
* Connected via environment variables

---

##  Branching Strategy

```
main        → stable, deployed version
development → active development
feature/*  → individual features
```

Clean commit history is maintained for clarity.

---

##  Future Enhancements

* User authentication & history
* Monte Carlo simulations
* Salary growth & inflation modeling
* Strategy comparison mode
* Mobile version
* Recommendation engine
* Gamified decision challenges

---

##  License

This project is licensed under the **MIT License**.

---

##  Why This Project Matters

FinSim demonstrates:

* Full-stack development
* Data analytics & EDA
* Applied machine learning
* AI integration with explainability
* System thinking & decision modeling
* Real deployment & engineering discipline


