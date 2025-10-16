<h1 align="center">✨ Full-Stack Chat App with Auth & Emails ✨</h1>

![Demo App](/frontend/public/screenshot-for-readme.png)

Highlights:

- 🔐 Custom JWT Authentication (no 3rd-party auth)
- ⚡ Real-time Messaging via Socket.io
- 🟢 Online/Offline Presence Indicators
- 🔔 Notification & Typing Sounds (with toggle)
- 📨 Welcome Emails on Signup (Resend)
- 🗂️ Image Uploads (Cloudinary)
- 🧰 REST API with Node.js & Express
- 🧱 MongoDB for Data Persistence
- 🚦 API Rate-Limiting powered by Arcjet
- 🎨 Beautiful UI with React, Tailwind CSS & DaisyUI
- 🧠 Zustand for State Management
- 🧑‍💻 Git & GitHub Workflow (branches, PRs, merges)
- 🚀 Easy Deployment (free-tier friendly with Sevalla)

---

## 🧪 .env Setup

### Backend (`/backend`)

```bash
PORT=3000
MONGO_URI=mongodb+srv://singhshreya7574_db_user:q4YCRq0Dx0bZrLNC@cluster0.mfqpihq.mongodb.net/ChitChatX?retryWrites=true&w=majority&appName=Cluster0

NODE_ENV=development

JWT_SECRET=LyjTUDM6PvCBe/SOqq3UUbgCvyL9jsszYCYPElFZcVnuyMA+CZpy70pHHoRVWevF5yySFLZ22Rm97iicXMZDvA==

RESEND_API_KEY=re_HrmJFAsa_A737ANDuPaR1uE5rQBppaY4C
EMAIL_FROM="onboarding@resend.dev"
EMAIL_FROM_NAME="Shreya Singh"

CLIENT_URL=http://localhost:5173

CLOUDINARY_CLOUD_NAME=dhb6gex3j
CLOUDINARY_API_KEY=987674183534555
CLOUDINARY_API_SECRET=RW1RZpCqMRAwvuA7MBMUs8IPAIA

ARCJET_KEY=ajkey_01k7ngpaf9e59tvyaw9g9baga8
ARCJET_ENV=development
```

---

## 🔧 Run the Backend

```bash
cd backend
npm install
npm run dev
```

## 💻 Run the Frontend

```bash
cd frontend
npm install
npm run dev
```
