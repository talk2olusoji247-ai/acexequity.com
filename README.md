Acexequity - Demo Investment Platform
====================================

What's included
- Node.js + Express backend
- MongoDB models (User, Investment, Transaction)
- Auth (register/login) with JWT
- Dashboard routes: deposit-mock, invest, withdraw, dashboard
- Admin routes protected by ADMIN_TOKEN header
- Static frontend in /public (landing, register, login, dashboard, admin)
- .env.example for configuration

Quick start (local)
1. Install dependencies:
   npm install

2. Copy .env.example to .env and edit values (MONGO_URL, JWT_SECRET, ADMIN_TOKEN):
   cp .env.example .env

3. Start server:
   npm run dev

4. Visit http://localhost:5000

Notes
- This is a demo starter. Add real payment integration (Paystack/Flutterwave) and stronger validations for production.
- Do NOT use this project in production without security reviews.
