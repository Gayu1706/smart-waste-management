# ♻️ Smart Waste Management System

## 📌 Project Overview
The Smart Waste Management System is a web-based application developed using the MERN Stack. It helps users report waste problems in their areas and allows administrators to manage and monitor waste reports efficiently.

## 🎯 Objectives
- To maintain a clean and healthy environment.
- To allow users to report garbage problems online.
- To help administrators manage waste complaints.
- To track the status of waste reports.

## 🛠️ Technologies Used

**Frontend:**
- React.js
- HTML
- CSS
- JavaScript
- Bootstrap

**Backend:**
- Node.js
- Express.js

**Database:**
- MongoDB

**Tools:**
- Visual Studio Code
- MongoDB Compass
- Postman
- Git & GitHub

## ✨ Features

### User Module
- User Registration
- User Login
- Report Waste Problems
- View My Reports
- Delete Eligible Reports
- Track Report Status

### Admin Module
- Admin Login
- View All Waste Reports
- Update Report Details
- Manage Waste Report Status
- Delete Eligible Reports

## 🔐 Authentication
- JWT-based authentication
- Password encryption using bcryptjs
- Role-based access control for Admin and Users

## 📂 Project Modules
1. User Authentication
2. Waste Report Management
3. Admin Dashboard
4. Report Status Management
5. Database Management

## ⚙️ Installation and Setup

### 1. Clone Repository
```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Backend Setup
```bash
cd server
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the backend folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

### 4. Start Backend
```bash
node index.js
```

### 5. Frontend Setup
Open the frontend folder:

```bash
npm install
npm run dev
```

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/users/register | User Registration |
| POST | /api/users/login | User Login |
| POST | /api/waste | Create Waste Report |
| GET | /api/waste/my | View My Reports |
| GET | /api/waste | View All Reports (Admin) |
| PUT | /api/waste/:id | Update Report (Admin) |
| PUT | /api/waste/:id/status | Update Status (Admin) |
| DELETE | /api/waste/:id | Delete Report |

## 🌱 Future Enhancements
- Google Maps Integration
- Email Notifications
- Waste Collection Tracking
- Real-time Notifications
- Mobile Application

## 👩‍💻 Developed By
**Gayathri.R**

Bachelor of Computer Applications (BCA)

## 📌 Conclusion
The Smart Waste Management System provides an efficient way to report and manage waste-related problems. It helps improve waste management and supports a cleaner environment.