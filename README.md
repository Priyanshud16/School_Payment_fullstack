🎓 School Payment & Dashboard Application

A full-stack microservice-based application for managing School Payments & Transactions.
It consists of a secure backend (Node.js + MongoDB) and a modern frontend (React.js + Vite + Tailwind CSS).

🚀 Live Demo

Frontend (Vercel) 👉 School Payment Dashboard

Login Credentials:

Email: priyanshuharrdy@gmail.com

Password: PPdd@@1234

Backend (Render) 👉 School Payment API

🛠️ Tech Stack
Backend

Node.js (Express/NestJS)

MongoDB Atlas

JWT Authentication

Payment Gateway Integration (Edviron API)

Render Hosting

Frontend

React.js (Vite)

Tailwind CSS

Axios for API calls

React Router DOM for navigation

Vercel Hosting

📂 Project Structure
Backend
backend/
│── src/
│   ├── models/          # Mongoose Schemas
│   ├── routes/          # API Routes
│   ├── controllers/     # Business logic
│   ├── middlewares/     # JWT & validation
│   ├── utils/           # Helpers (logging, errors)
│   └── server.js        # Entry point
│── .env                 # Environment variables
│── package.json

Frontend
frontend/
│── src/
│   ├── pages/           # Dashboard pages
│   ├── components/      # Reusable UI components
│   ├── hooks/           # Custom hooks
│   ├── context/         # Auth context
│   └── main.jsx         # App entry point
│── .env
│── package.json

⚙️ Environment Setup
Backend .env
# Server Config
PORT=5000

# Database
MONGODB_URI=mongodb+srv://<your-connection-string>

# JWT Config
JWT_SECRET=Masai_Priyanshu
JWT_EXPIRE=7d

# Payment Gateway Config
PAYMENT_BASE_URL=https://dev-vanilla.edviron.com/erp
PAYMENT_API_KEY=<your-api-key>
PG_KEY=edvtest01
SCHOOL_ID=65b0e6293e9f76a9694d84b4
PAYMENT_CALLBACK_URL=http://localhost:5000/api/payment/callback

Frontend .env
VITE_API_BASE_URL=http://localhost:5000/api
VITE_APP_NAME="School Payment Dashboard"
VITE_APP_VERSION=1.0.0
VITE_ENABLE_DARK_MODE=true
VITE_PAYMENT_GATEWAY_ENABLED=true
PAYMENT_CALLBACK_URL=http://localhost:5000/api/payment/callback

🔑 API Endpoints
Authentication

POST /auth/login → Login user (JWT issued)

Payments

POST /create-payment → Create a payment collect request & redirect to gateway

POST /webhook → Payment gateway callback (updates transaction in DB)

Transactions

GET /transactions → Fetch all transactions (with pagination & sorting)

GET /transactions/school/:schoolId → Fetch transactions for a specific school

GET /transaction-status/:custom_order_id → Check transaction status

🎨 Frontend Features

Transactions Overview

Paginated & searchable list

Filters: status, school_id, date range

Sorting (asc/desc)

URL-persisted filters

Transaction Details by School

Search/dropdown for school_id

List of related transactions

Transaction Status Check

Search by custom_order_id

Real-time transaction status

Extras

Dark Mode toggle 🌙

Responsive design 📱💻

Hover effects on transaction tables

📊 Database Schemas
Order Schema
{
  _id: ObjectId,
  school_id: String,
  trustee_id: String,
  student_info: {
    name: String,
    id: String,
    email: String
  },
  gateway_name: String
}

Order Status Schema
{
  collect_id: ObjectId, // reference to Order
  order_amount: Number,
  transaction_amount: Number,
  payment_mode: String,
  payment_details: String,
  bank_reference: String,
  payment_message: String,
  status: String,
  error_message: String,
  payment_time: Date
}

Webhook Logs Schema
{
  payload: Object,
  received_at: Date
}

📦 Installation & Running Locally
Backend
cd backend
npm install
npm run dev

Frontend
cd frontend
npm install
npm run dev

📄 API Testing

Use Postman to test APIs

A Postman Collection is included in the repository

Simulate Webhook Events via Postman to validate payment updates

🔐 Security Best Practices

JWT authentication for all protected routes

Input validation & sanitization

Secure environment variables via .env

Enable CORS & HTTPS in production

Indexed important DB fields for faster queries

📌 Deployment

Backend → Hosted on Render

Frontend → Hosted on Vercel

📝 Submission Links

Backend (GitHub): Repository Link

Frontend (GitHub): Repository Link

Backend Live: Render API

Frontend Live: Vercel App

👨‍💻 Author

Priyanshu Dwivedi
Frontend & MERN Developer 🚀 | Building Scalable Web Apps
