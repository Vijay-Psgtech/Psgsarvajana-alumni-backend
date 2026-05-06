# Saravajana School Alumni Portal - Backend

A Node.js/Express backend for the Saravajana School Alumni Portal.

## Tech Stack
- **Node.js** + **Express**
- **MongoDB** (Mongoose)
- **JWT** Authentication
- **Nodemailer** (Email)
- **Multer** (File uploads)
- **Razorpay / Stripe** (Donations)

## Setup

1. Clone & install:
```bash
npm install
```

2. Create `.env` file:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_password
RAZORPAY_KEY_ID=your_razorpay_key
RAZORPAY_KEY_SECRET=your_razorpay_secret
```

3. Run:
```bash
nodemon server.js
```

## API Routes
- `/api/auth` — Register, Login, Forgot Password
- `/api/alumni` — Alumni Directory
- `/api/admin` — Admin Management
- `/api/events` — Events CRUD
- `/api/albums` — Photo Albums
- `/api/donations` — Donation Management
- `/api/reports` — Admin Reports
