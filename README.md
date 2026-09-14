# FitTrack – Fitness & Workout Management Platform

FitTrack is a full-stack fitness and workout management web application designed to help users manage their fitness activities, track workouts, monitor progress, and maintain their health goals through an easy-to-use interface.

The application is developed using the **MERN Stack (MongoDB, Express.js, React.js, Node.js)** and follows a client-server architecture.

## 🚀 Features

### 👤 User Management

* User registration and login
* Secure authentication
* User profile management
* Personalized fitness information

### 🏋️ Workout Management

* Create and manage workout activities
* Track workout details
* View workout history
* Organize fitness activities

### 📊 Fitness Tracking

* Monitor workout progress
* Track fitness-related activities
* View historical workout information
* Maintain personal fitness records

### 🎯 User-Friendly Interface

* Responsive web interface
* Simple and intuitive navigation
* Mobile-friendly design
* Interactive React components

## 🛠️ Tech Stack

### Frontend

* React.js
* JavaScript
* HTML5
* CSS3
* React Router
* REST API integration

### Backend

* Node.js
* Express.js
* RESTful APIs

### Database

* MongoDB

### Development Tools

* Git
* GitHub
* VS Code
* npm

## 🏗️ Application Architecture

```text
                    ┌──────────────────────┐
                    │       User           │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   React Frontend     │
                    │      (Client)        │
                    └──────────┬───────────┘
                               │
                         REST API
                               │
                               ▼
                    ┌──────────────────────┐
                    │   Express + Node.js  │
                    │      Backend         │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      MongoDB         │
                    │       Database        │
                    └──────────────────────┘
```

## 📁 Project Structure

```text
FitTrack/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── assets/
│   │   └── App.js
│   └── package.json
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── config/
│   ├── server.js
│   └── package.json
│
└── README.md
```

> Update the folder names above if your actual repository structure is different.

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/poojakuver535/FitTrack.git
```

### 2. Navigate to the Project

```bash
cd FitTrack
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Install Frontend Dependencies

Open another terminal:

```bash
cd frontend
npm install
```

### 5. Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Replace the values with your local configuration.

**Do not commit `.env` files or database credentials to GitHub.**

## ▶️ Running the Application

### Start Backend

```bash
cd backend
npm start
```

The backend will run on:

```text
http://localhost:5000
```

### Start Frontend

In another terminal:

```bash
cd frontend
npm start
```

The frontend will run on:

```text
http://localhost:3000
```

## 🔄 Application Flow

```text
User
  │
  ▼
Registration / Login
  │
  ▼
Authentication
  │
  ▼
Fitness Dashboard
  │
  ├── Manage Profile
  │
  ├── Add Workout
  │
  ├── Track Activities
  │
  └── View Progress
  │
  ▼
MongoDB
```

## 🔐 Security

The application follows basic security practices including:

* Authentication and authorization
* Environment variables for sensitive configuration
* Server-side validation
* Protected API endpoints
* Secure database connection configuration

## 📡 REST API

The backend exposes RESTful APIs for communication between the frontend and backend.

Example API structure:

```text
/api/users
/api/auth
/api/workouts
/api/profile
```

> Update these endpoints according to the actual APIs implemented in the project.

## 🧪 Testing

The application can be tested locally by:

1. Starting the backend server.
2. Starting the React frontend.
3. Registering a new user.
4. Logging into the application.
5. Creating workout records.
6. Verifying stored data in MongoDB.
7. Testing the application's responsive interface.

## 📸 Screenshots

Add screenshots of the major screens here.

### Login

```text
Add login screenshot here
```

### Dashboard

```text
Add dashboard screenshot here
```

### Workout Tracking

```text
Add workout screenshot here
```

### Profile

```text
Add profile screenshot here
```

## 💡 Key Learning Outcomes

Through this project, I gained practical experience in:

* Building full-stack web applications
* React component development
* REST API development
* Node.js and Express.js backend development
* MongoDB database integration
* Frontend-backend communication
* Authentication and authorization
* Git and GitHub workflow
* Debugging and application testing
* Responsive web development

## 🚀 Future Enhancements

Planned improvements include:

* Workout analytics and visual dashboards
* BMI and calorie tracking
* Personalized workout recommendations
* Progress charts
* Nutrition tracking
* Notifications and reminders
* Advanced authentication
* Cloud deployment
* AI-powered fitness recommendations

## 🌐 Repository

**GitHub:**
https://github.com/poojakuver535/FitTrack

## 👩‍💻 Author

**Pooja S**

Computer Science and Engineering Graduate

GitHub:
https://github.com/poojakuver535

LinkedIn:
https://www.linkedin.com/in/pooja-s-79538827/

---

⭐ If you find this project useful, consider giving the repository a star.
