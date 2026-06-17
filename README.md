# 👥 Employee Management System

A full-stack Employee Management System built with Node.js, Express, MongoDB, and vanilla JavaScript frontend.

## 🚀 Features

- 🔐 JWT Authentication (Register & Login)
- 👤 Employee CRUD Operations (Create, Read, Update, Delete)
- 🔍 Search employees by name, email, position
- 🎯 Filter by position
- 📄 Pagination
- 💰 Salary display in Indian format (₹)
- 📱 Responsive UI

## 🛠️ Tech Stack

**Backend:**
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- JWT (jsonwebtoken)
- bcryptjs
- CORS

**Frontend:**
- HTML5
- CSS3
- Vanilla JavaScript
- Fetch API

## 📁 Project Structure

```
PRODIGY_FS_02/
├── backend/
│   ├── models/
│   │   ├── Employee.js
│   │   └── User.js
│   ├── routes/
│   │   ├── employeeRoutes.js
│   │   └── authRoutes.js
│   ├── middleware/
│   ├── .env
│   ├── server.js
│   └── package.json
└── frontend/
    └── index.html
```

## ⚙️ Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/guru-sud/PRODIGY_FS_02.git
cd PRODIGY_FS_02
```

### 2. Install backend dependencies
```bash
cd backend
npm install
```

### 3. Create `.env` file inside `backend/`
```env
PORT=5000
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_secret_key
```

### 4. Run the backend
```bash
npm run dev
```

### 5. Open the frontend
Open `frontend/index.html` directly in your browser.

## 🔗 API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login user |

### Employees
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/employees` | Get all employees |
| POST | `/api/employees` | Add new employee |
| PUT | `/api/employees/:id` | Update employee |
| DELETE | `/api/employees/:id` | Delete employee |

## 📸 Screenshots

### Login Page
> JWT secured login with Register/Sign In tabs

### Dashboard
> Employee list with Search, Filter, Pagination and CRUD actions

## 🌐 Live Demo

> Open `frontend/index.html` after starting the backend on `localhost:5000`

## 👨‍💻 Author

**Guru Sud**
- GitHub: [@guru-sud](https://github.com/guru-sud)

## 📝 License

This project is part of **Prodigy InfoTech Full Stack Internship** — Task 02.
