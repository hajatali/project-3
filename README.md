# 🗄️ Project-3: Database Integration

Backend API with MongoDB database using Node.js and Express.

---

## 📖 Description

This project connects a backend API to a real MongoDB database.
It performs full CRUD operations - Create, Read, Update and Delete.

---

## 🚀 How to Run

1. Clone the repository
   git clone https://github.com/hajatali/Project-3.git
   cd Project-3

2. Install dependencies
   npm install

3. Create .env file and add your MongoDB URI
   MONGO_URI=your_mongodb_connection_string
   PORT=3000

4. Start the server
   node server.js

---

## 📡 API Endpoints

GET    /users      - Get all users
POST   /users      - Create a new user
PUT    /users/:id  - Update a user
DELETE /users/:id  - Delete a user

---

## Tech Stack

- Backend: Node.js, Express
- Database: MongoDB, Mongoose
- Environment: dotenv

---

## Author

Hajatali
GitHub: https://github.com/hajatali