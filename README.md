# Appointment Booking System

A full-stack web application for booking and managing medical appointments. Built with Next.js (App Router), Node.js (Express), and MySQL.

## Project Structure
- `backend/`: Node.js Express server providing the RESTful API
- `frontend/`: Next.js React application with Vanilla CSS styling
- `database/`: Contains the MySQL schema to initialize the database

## Prerequisites
- Node.js (v18+ recommended)
- MySQL Server (running locally or remote)

## Initial Setup

### 1. Database Setup
1. Open your MySQL client or terminal.
2. Run the provided schema file to create the database and table:
   ```bash
   mysql -u root -p < database/schema.sql
   ```
   *(Or just copy/paste the contents of `database/schema.sql` into MySQL Workbench / phpMyAdmin).*

### 2. Backend Setup
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies (already installed if using the automated setup):
   ```bash
   npm install
   ```
3. Ensure the `.env` file exists and has correct database credentials:
   ```env
   PORT=5000
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=your_password_here
   DB_NAME=appointment_db
   ```
4. Start the backend server:
   ```bash
   npm start
   ```
   *The server will run on `http://localhost:5000`.*

### 3. Frontend Setup
1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Next.js development server:
   ```bash
   npm run dev
   ```
4. Open your browser and navigate to `http://localhost:3000`.

---

## API Testing (cURL Examples)

You can use the following commands to test the backend API.

**1. Create a new Appointment (POST)**
```bash
curl -X POST http://localhost:5000/api/appointments \
-H "Content-Type: application/json" \
-d '{
  "patient_name": "Jane Doe",
  "doctor_name": "Dr. Gregory House",
  "appointment_date": "2024-05-15T14:30:00.000Z",
  "reason": "Routine Checkup"
}'
```

**2. Get All Appointments (GET)**
```bash
curl -X GET http://localhost:5000/api/appointments
```

**3. Get a Single Appointment (GET)**
```bash
curl -X GET http://localhost:5000/api/appointments/1
```

**4. Update an Appointment (PUT)**
```bash
curl -X PUT http://localhost:5000/api/appointments/1 \
-H "Content-Type: application/json" \
-d '{
  "patient_name": "Jane Doe",
  "doctor_name": "Dr. House",
  "appointment_date": "2024-05-16T14:30:00.000Z",
  "reason": "Follow-up",
  "status": "confirmed"
}'
```

**5. Delete an Appointment (DELETE)**
```bash
curl -X DELETE http://localhost:5000/api/appointments/1
```

## Features Complete
- Full CRUD API with Express.js
- Next.js responsive UI with glassmorphism/modern styling
- `mysql2/promise` DB pool connection
- REST endpoints gracefully handling errors & validations
- Reusable UI layout & custom components
