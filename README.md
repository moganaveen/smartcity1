# 🏙️ AI-Powered Real-Time Smart Civic Ecosystem

> **"Connecting Citizens, AI, and Real-Time Services for a Smarter Society"**

A next-generation intelligent platform combining **smart governance, AI, real-time systems, disaster management, healthcare, employment, and environment protection** into one integrated ecosystem.

---

## 🚀 Quick Start

### Prerequisites
- **Node.js** 18+ and npm
- **MongoDB** (local or Atlas)
- **Python 3.9+** (for AI server)

### 1. Frontend
```bash
cd frontend
npm install
npm run dev
```
Frontend runs at: **http://localhost:5173**

### 2. Backend
```bash
cd backend
npm install
node server.js
```
Backend API runs at: **http://localhost:5000**

### 3. AI Server (Optional)
```bash
cd ai-server
pip install -r requirements.txt
python app.py
```
AI Engine runs at: **http://localhost:5001**

---

## 📁 Project Structure

```
smartcity/
├── frontend/                 # React + Vite + Tailwind CSS
│   ├── src/
│   │   ├── context/          # AuthContext, SocketContext
│   │   ├── layouts/          # DashboardLayout, Sidebar, Navbar
│   │   ├── pages/            # 11 dashboard panels + auth pages
│   │   ├── services/         # Axios API service
│   │   └── index.css         # Design system (glassmorphism, neon)
│   └── vite.config.js
├── backend/                  # Node.js + Express + Socket.io
│   ├── controllers/          # 8 controllers
│   ├── models/               # 7 MongoDB models
│   ├── routes/               # 8 route files
│   ├── middleware/            # JWT auth + role check
│   ├── sockets/              # Socket.io event handler
│   ├── services/             # Email service
│   └── server.js
└── ai-server/                # Python + Flask AI engine
    ├── app.py                # 6 AI endpoints
    └── requirements.txt
```

---

## 🎯 Features

| Module | Description |
|--------|------------|
| 📊 Dashboard | Real-time analytics with animated charts |
| 📝 Complaints | AI-prioritized civic issue tracking |
| 🚨 Emergency | SOS button, disaster alerts, shelter finder |
| 🧠 AI Monitoring | Threat detection, predictions, radar |
| 🗺️ Live Map | Leaflet map with real-time markers |
| 🏥 Healthcare | Hospital finder, AI symptom checker |
| 💼 Jobs | Job listings, placement hub, resume builder |
| 🙋 Volunteers | Events, leaderboard, reward points |
| 🌱 Environment | AQI, water quality, noise, waste data |
| 🔔 Notifications | Real-time notification center |
| ⚙️ Admin | User management, system health |

---

## 🛠️ Technologies

**Frontend:** React.js, Vite, Tailwind CSS, Framer Motion, Recharts, Leaflet, Socket.io Client  
**Backend:** Node.js, Express.js, Socket.io, JWT, Mongoose, Nodemailer  
**Database:** MongoDB  
**AI Server:** Python, Flask, TensorFlow (simulated)  
**Real-Time:** Socket.io, WebSockets

---

## 🔐 Security

- JWT Authentication
- Role-based Access Control (6 roles)
- Encrypted passwords (bcrypt)
- Rate limiting
- Helmet security headers

---

## 👥 User Roles

| Role | Access |
|------|--------|
| Citizen | Report issues, track status |
| Admin | Full system management |
| Authority | Resolve complaints |
| Volunteer | Join events, earn points |
| Hospital | Emergency support |
| Company | Post jobs |

---

## 📡 Real-Time Features

- Live dashboard stat updates
- Real-time complaint tracking
- Emergency alert broadcasting
- Activity feed streaming
- Volunteer location tracking
- Socket.io bidirectional events

---

## 🤖 AI Capabilities

- Image classification (YOLO-based)
- Complaint priority prediction
- Disaster risk forecasting
- Pollution trend analysis
- Emergency route optimization (A* + Dijkstra)
- AI chatbot assistant

---

## 📦 Deployment

| Service | Platform |
|---------|----------|
| Frontend | Vercel / Netlify |
| Backend | Render / Railway |
| Database | MongoDB Atlas |
| AI Server | Railway / AWS |

---

## 📄 License

MIT License — Built for Smart City & Community Development
