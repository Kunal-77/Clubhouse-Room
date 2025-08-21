# Clubhouse_Room 🎙️

A full-stack **Clubhouse-like Room Application** built with **React (Vite + TypeScript)** for the frontend and **Node.js + Express + TypeScript** for the backend.  

Users can join rooms, manage participants, and experience live audio-room functionality.

---

## 🚀 Features
- 🎧 Real-time audio rooms
- 👥 Manage participants (hosts, speakers, listeners)
- 🔑 User authentication
- ⚡ Fast frontend powered by Vite + React
- 🛠️ Backend with Express + TypeScript
- 📡 API integration between client and server

---

## 📂 Project Structure
```
Clubhouse_Room/
│── client/   # Frontend (React + Vite + TS)
│── server/   # Backend (Node.js + Express + TS)
```

---

## 🛠️ Tech Stack
- **Frontend:** React, Vite, TypeScript
- **Backend:** Node.js, Express, TypeScript
- **Package Manager:** npm
- **Dev Tools:** Nodemon, ESLint, Prettier

---

## ⚙️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/Clubhouse_Room.git
cd Clubhouse_Room
```

---

### 2. Setup Backend (Server)
```bash
cd server
npm install
```

Run the backend server:
```bash
npm run dev
```

---

### 3. Setup Frontend (Client)
Open a new terminal and run:
```bash
cd client
npm install
```

Start the frontend:
```bash
npm run dev
```

---

### 4. Access the App
- Frontend: `http://localhost:5173/`
- Backend: `http://localhost:5000/` (or configured port)

---

## 🧾 Available Scripts

### **Frontend**
- `npm run dev` → Start dev server  
- `npm run build` → Build for production  
- `npm run preview` → Preview production build  

### **Backend**
- `npm run dev` → Run with Nodemon  
- `npm run build` → Compile TypeScript  
- `npm start` → Run compiled JS  

---

## 🔧 Environment Variables
Create a `.env` file in the **server** directory:

```env
PORT=5000
DATABASE_URL=your_database_url_here
JWT_SECRET=your_secret_key
```

---

## 📤 Deployment Instructions

### **Step 1: Create GitHub Repository**
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/Clubhouse_Room.git
git push -u origin main
```

### **Step 2: Deploy Backend**
- Use **Render**, **Railway**, or **Heroku** for Node.js backend.
- Make sure to set environment variables.

### **Step 3: Deploy Frontend**
- Use **Vercel** or **Netlify** for frontend hosting.
- Update API base URL in frontend to point to your deployed backend.

---

## 📝 License
This project is licensed under the MIT License.

---

## 👨‍💻 Author
Developed by **Kunal Narkhede**
