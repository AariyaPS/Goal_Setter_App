GoalSetter is a full-stack Goal Management application built using the MERN stack.
It allows authenticated users to create, view, and delete personal goals with a clean and responsive UI.

The project demonstrates real-world usage of authentication, protected routes, Redux Toolkit, REST APIs, and full CRUD operations.

🚀 Features

🔐 User Authentication (Register / Login / Logout)

🛡️ Protected Dashboard (accessible only after login)

➕ Create new goals

📋 View all user-specific goals

❌ Delete goals

⏱️ Timestamped goal entries

🔄 State management using Redux Toolkit

🎨 Responsive UI with modern styling

🔔 Toast notifications for success & error handling

🛠️ Tech Stack

Frontend

React (Vite)
React Router DOM
Redux Toolkit
React Redux
React Toastify
CSS (custom styling)

Backend

Node.js
Express.js
MongoDB
Mongoose
JSON Web Tokens (JWT)
bcryptjs

How the App Works

User Authentication
Users register and log in using email & password.
JWT is generated and stored securely.
Protected routes prevent unauthorized access.

Dashboard

Displays a welcome message and the user’s goals.
Users can add new goals using the input form.
Each goal shows its creation timestamp.

State Management
Redux Toolkit handles authentication and goal state.
Async actions manage API calls and loading states.

Backend API

RESTful APIs built with Express.
MongoDB stores users and goals.
Middleware validates JWT for protected routes.

🧪 Environment Variables

Create a .env file in the backend directory:

NODE_ENV=development
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret