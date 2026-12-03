<div align="center">

<img src="frontend/Expense-Tracker/public/expense-icon.svg" width="80" alt="Expense Tracker logo" />

# Expense Tracker

**Track every rupee. Understand every trend.**

A full-stack personal finance dashboard for managing income, expenses, and spending insights.

<a href="https://expensetracker-2corestudio.vercel.app/login">
  <img src="https://img.shields.io/badge/Live%20Demo-Open%20App-875CF5?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
</a>

</div>

---

## Features

- 📊 **Dashboard** — total balance, income, and expenses at a glance.
- 💸 **Transactions** — add, browse, and delete income and expense entries.
- 📈 **Insights** — interactive pie, bar, and line charts for spending trends.
- 📥 **Excel export** — download complete income and expense reports as `.xlsx`.
- 🔐 **Authentication** — JWT-protected routes with bcrypt-hashed passwords.
- 👤 **Profile** — update your name, email, password, and profile picture.
- 📱 **Responsive** — a clean experience on desktop, tablet, and mobile.

## Tech Stack

| Frontend | Backend |
| --- | --- |
| React 19 · Vite 7 | Node.js · Express 5 |
| Tailwind CSS 4 · Recharts | MongoDB · Mongoose |
| React Router 7 · Axios | JWT · bcrypt · Multer · XLSX |

## Getting Started

**Prerequisites:** Node.js 20.19+ and a MongoDB database.

### 1. Clone the repository

```bash
git clone https://github.com/webdev-siddharth/Expense-Tracker.git
cd Expense-Tracker
```

### 2. Run the backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```env
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=8000
CLIENT_URL=http://localhost:5173
```

```bash
npm run dev
```

### 3. Run the frontend

Open a new terminal from the project root:

```bash
cd frontend/Expense-Tracker
npm install
```

Create `frontend/Expense-Tracker/.env`:

```env
VITE_API_URL=http://localhost:8000
```

```bash
npm run dev
```

The app runs at **http://localhost:5173**.
