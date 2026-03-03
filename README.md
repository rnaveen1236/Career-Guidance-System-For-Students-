# 🎯 Career Success Platform

A full-stack **Career Guidance & Assessment Platform** that helps users discover suitable career paths through intelligence tests, psychometric assessments, and personalized career roadmaps.

---

## 🚀 Project Overview

The Career Success Platform provides:

* 🔐 User Authentication (Signup / Login with JWT)
* 🧠 Intelligence Assessment Test
* 📊 Psychometric Test
* 🎯 Career Match Recommendations
* 🗺️ Personalized Career Roadmap
* 📈 User Dashboard

The platform uses a **Node.js + Express + MySQL backend** and a **Bootstrap-based frontend UI**.

---

## 🏗️ Project Structure

```
career-guidance-platform/
│
├── index.html              # Landing Page
├── dashboard.html          # User Dashboard
├── careers.html            # Career Matches Page
├── intelligence.html       # Intelligence Test
├── psychometric.html       # Psychometric Test
├── roadmap.html            # Career Roadmap
│
├── style.css               # Global Styles
│
├── server.js               # Express Backend Server
├── package.json            # Backend Dependencies
├── package-lock.json
│
└── settings.json           # Live Server Config
```

---

## 🛠️ Technologies Used

### 🔹 Frontend

* HTML5
* CSS3
* Bootstrap 5
* Bootstrap Icons
* Google Fonts (Inter)

### 🔹 Backend

* Node.js
* Express.js
* MySQL
* JWT Authentication
* bcryptjs (Password hashing)
* CORS
* dotenv

---

## 📦 Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/career-guidance-platform.git
cd career-guidance-platform
```

---

### 2️⃣ Install Backend Dependencies

```bash
npm install
```

---

### 3️⃣ Configure MySQL Database

Create a database:

```sql
CREATE DATABASE career_guidance;
```

Create users table:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    password VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

### 4️⃣ Update Database Credentials

In `server.js`, update:

```js
const db = mysql.createConnection({
    host: 'localhost',
    user: 'root',
    password: 'your_password',
    database: 'career_guidance'
});
```

---

### 5️⃣ Start the Server

```bash
npm start
```

For development (auto-restart):

```bash
npm run dev
```

Server runs at:

```
http://localhost:3000
```

---

## 🔐 Authentication System

* Passwords are hashed using **bcrypt**
* JWT tokens are generated on login/signup
* Token expiration: 24 hours
* Protected API endpoints use JWT verification

---

## 📊 Features

### ✅ User Authentication

* Secure Signup
* Login with JWT
* Profile retrieval

### ✅ Intelligence Test

* Multiple-choice rating system
* Score calculation
* Career intelligence mapping

### ✅ Psychometric Test

* Personality-based evaluation
* Behavioral insights

### ✅ Career Match System

* Displays career suggestions
* Match percentage display
* Career description & skills

### ✅ Career Roadmap

* Step-by-step timeline
* Skills tracking
* Milestones
* Recommended resources

---

## 📡 API Endpoints

| Method | Endpoint       | Description       |
| ------ | -------------- | ----------------- |
| POST   | `/api/signup`  | Register new user |
| POST   | `/api/login`   | Login user        |
| GET    | `/api/profile` | Get user profile  |

---

## 🔒 Security Notes

⚠️ For production:

* Move JWT secret to `.env`
* Do NOT hardcode database password
* Enable HTTPS
* Use environment variables
* Validate user input properly

---

## 🌟 Future Improvements

* AI-based career recommendation engine
* Admin dashboard
* Result analytics
* Email verification system
* Forgot password feature
* Deployment on cloud (Render / Railway / VPS)

---

## 📌 Applications

* Career counseling platforms
* School & college guidance systems
* Student assessment systems
* EdTech solutions

---

⭐ If you find this project useful, consider giving it a star!
