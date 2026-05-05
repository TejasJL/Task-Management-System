
<h1 align="center">
  🚀 Task Management System
</h1>

<p align="center">
  <strong>A full-stack, role-based task management application built with the MERN stack (Supabase Edition).</strong><br>
  
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express.js-404D59?style=for-the-badge" alt="Express" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Vite-B73BFE?style=for-the-badge&logo=vite&logoColor=FFD62E" alt="Vite" />
</p>

<hr>

## ✨ Key Features

- **🔐 Secure Authentication:** JWT-based user authentication and encrypted password storage.
- **👥 Role-Based Access Control (RBAC):** 
  - **Admins:** Full control to create, edit, and assign tasks to users.
  - **Members:** View assigned tasks and update progress status.
- **☁️ Cloud Deployed:** Live and production-ready. Frontend hosted on Vercel, backend APIs hosted on Railway.

## 🛠️ Tech Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | React.js, Vite, React-Bootstrap, Axios, React Router DOM |
| **Backend** | Node.js, Express.js, JSON Web Tokens (JWT), bcryptjs |
| **Database** | Supabase (PostgreSQL) |
| **Deployment** | Vercel (Client), Railway (Server) |

## 🚀 Live Demo

- **Frontend Application:** https://task-management-system-8va5.vercel.app/


## 💻 Getting Started Locally

To get a local copy up and running, follow these simple steps.

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- A Supabase account and project

### Installation

**1. Clone the repository**
```bash
git clone [https://github.com/YourUsername/Task-Management-System.git](https://github.com/YourUsername/Task-Management-System.git)
cd Task-Management-System
```

**2. Setup the Backend**
```bash
cd backend
npm install
```
Create a `.env` file in the `backend` directory and add the following:
```env
PORT=5000
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_anon_key
JWT_SECRET=your_super_secret_jwt_key
```
Start the backend server:
```bash
npm run dev
```

**3. Setup the Frontend**
Open a new terminal window:
```bash
cd frontend
npm install
```
Start the Vite development server:
```bash
npm run dev
```

## 📂 Project Structure

```text
Task-Management-System/
├── backend/
│   ├── controllers/    # Route logic handlers
│   ├── routes/         # Express API routes
│   ├── middleware/     # JWT verification & RBAC logic
│   └── server.js        # Server entry point & Supabase connection
└── frontend/
    ├── src/
    │   ├── api/        # Axios configuration & interceptors
    │   ├── components/ 
    │   ├── pages/      # Application views (Login, Dashboard, etc.)
    │   └── App.jsx     # Main React component & Routing
    ├── vercel.json     # Vercel SPA routing configuration
    └── package.json
```

## 👨‍💻 About the Developer

Computer Science & Engineering graduate (Class of 2025) with specialized experience in MERN stack development and building scalable web applications, focusing on real-world project delivery.


### 📧 Contact Me
- **Mobile:** +919322559275
- **Email:** ftejas52@gmail.com
- **Location:** Pune, Maharashtra

---
*If you find this project useful, please consider giving it a ⭐!*



