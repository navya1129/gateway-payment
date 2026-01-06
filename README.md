
# 💳 Payment Gateway with Multi-Method Processing & Hosted Checkout

A fully containerized payment gateway platform inspired by solutions like Razorpay and Stripe.  
This project showcases an end-to-end payment flow, merchant operations, and hosted checkout integration using a scalable, production-style architecture.

---

## 📌 Project Summary

This system enables:

- Merchant authentication and onboarding
- Secure creation and management of payment orders
- Support for multiple payment methods (UPI and Cards)
- A hosted checkout interface for customers
- A merchant dashboard displaying real-time transaction data

The main focus of this project is on backend API design, payment validations, transaction state handling, and seamless frontend-backend integration.

---

## ✨ Key Features

### 🔐 Merchant Capabilities
- Login and authentication
- View API key and secret
- Monitor total transactions
- Track successful payments
- Calculate payment success rate
- Access full transaction history

### 💰 Payment Capabilities
- UPI payments with proper VPA validation
- Card payment processing with validations
- Order-driven payment lifecycle
- Clear success and failure transaction states

### 🧾 Checkout Flow
- Dedicated hosted checkout page
- Simple and intuitive payment method selection
- Secure linkage between orders and payments

---

## 🧱 Technology Stack

| Layer | Technology |
|------|------------|
| Backend | Node.js, Express |
| Database | PostgreSQL |
| Dashboard | HTML, CSS, JavaScript |
| Checkout Page | HTML, CSS, JavaScript |
| Containerization | Docker, Docker Compose |

---

## 🐳 Containerized Architecture

All services are containerized and can be launched using a single Docker Compose command.

### 🔌 Service Ports

| Service | Port |
|-------|------|
| API | 8000 |
| Merchant Dashboard | 3000 |
| Checkout Page | 3001 |
| PostgreSQL | 5432 |

---

## 🗄️ Database Design

The backend uses a relational PostgreSQL database with the following tables:

- Merchants
- Orders
- Payments

### Design Considerations
- Strong foreign key relationships
- Indexed columns for faster queries
- Automatic timestamp tracking
- Transaction-safe payment records

---

## 🧪 Auto-Seeded Test Merchant

For testing purposes, a test merchant is created automatically at application startup.

### 🔑 Dashboard Access
- URL: http://localhost:3000/login.html
- Email: test@example.com
- Password: Any value

---

## ▶️ Running the Application

### Requirements
- Docker
- Docker Compose

### Start Services
```bash
docker-compose up -d
```

---

## 🧪 Testing Options

The application can be tested using:

### 🌐 Browser-Based Testing
- Merchant Dashboard
- Hosted Checkout Page

### 🔌 API Testing Tools
- Postman
- curl

All APIs, validations, and payment flows are implemented strictly according to the provided specifications.

---

## ✅ Project Readiness

✔ All mandatory features completed  
✔ Backend APIs validated  
✔ Frontend pages operational  
✔ Docker setup verified  
✔ Ready for evaluation and submission  

---

## 👤 Author

**Krishna Tulasi Satti**
