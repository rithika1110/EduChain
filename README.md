# 🎓 EduChain — Student Credential Management Platform

EduChain is a student credential management platform designed to manage academic records, digital credentials, student documents, and placement activities. It provides role-based access and tools to manage and verify student information.

## ✨ Features

- 🔐 User authentication and access control
- 🎓 Student academic record management
- 📜 Digital credential management and verification
- 📁 Student document management
- 💼 Placement drive tracking
- 📊 Interview tracking
- 🔔 Notifications
- 👥 Student and administrator management

## 🛠️ Tech Stack

### Frontend
- React
- Axios
- React Router
- Chart.js
- QR Code libraries

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- bcryptjs

## 📂 Project Structure

```text
EduChain/
├── educhain-frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── .gitignore
│
├── educhain-backend/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
└── README.md
```

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/EduChain.git
cd EduChain
```

### 2. Setup Backend

```bash
cd educhain-backend
npm install
```

Create a `.env` file in the backend directory:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

Start the backend:

```bash
node server.js
```

### 3. Setup Frontend

Open a separate terminal:

```bash
cd educhain-frontend
npm install
npm start
```

## 🔑 Environment Variables

| Variable | Description |
|---|---|
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret key for JWT authentication |
| `PORT` | Backend server port |

## 🔒 Security

- Authentication using JWT
- Password hashing using bcryptjs
- Protected routes and authentication middleware
- Environment variables for sensitive configuration

## 📌 Purpose

EduChain aims to simplify academic credential management by providing a centralized platform for student records, digital credentials, documents, and placement-related activities.

