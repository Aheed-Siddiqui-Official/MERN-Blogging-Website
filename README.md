# 🤖 AI-Enabled Full-Stack Blog App (MERN)

An AI-powered blogging platform built with the **MERN stack** — MongoDB, Express, React, and Node.js.  
This project integrates **Google Gemini AI** for content generation and **ImageKit** for media handling, featuring a full **admin dashboard** and production deployment on **Vercel**.

---

## ✨ Features

- 📝 **AI Blog Content Generation** using Google Gemini  
- 🛠️ **Admin Dashboard** to create, edit, and delete blogs  
- 💬 **Comment Management** for moderation and engagement  
- 🖼️ **Image Upload & Optimization** via ImageKit  
- 🔐 **Secure API Architecture** with proper validation  
- 🚀 **Production Deployment** on Vercel  

---

## 🛠️ Tech Stack

### Frontend
- React.js  
- Vite  
- Tailwind CSS  

### Backend
- Node.js  
- Express.js  
- MongoDB  

### AI & Media
- Google Gemini AI  
- ImageKit API  

### Deployment
- Vercel  

---

## 📁 Project Structure

root/
├── client/ # React frontend
│ ├── src/
│ ├── components/
│ ├── pages/
│ └── ...
├── server/ # Node.js backend
│ ├── controllers/
│ ├── routes/
│ ├── models/
│ └── services/
└── ...


---

## 🚀 Getting Started

### 1️⃣ Clone the repository
```bash
git clone <repo-url>
cd project

2️⃣ Install dependencies
cd client && npm install
cd ../server && npm install

3️⃣ Environment Variables
server/.envMONGO_URI=
GEMINI_API_KEY=
IMAGEKIT_PUBLIC_KEY=
IMAGEKIT_PRIVATE_KEY=
IMAGEKIT_URL_ENDPOINT=

client/.env
VITE_API_URL=

4️⃣ Run the project
cd server && npm run dev
cd client && npm run dev

🧪 Admin Dashboard
Create new blog posts
Generate content using AI
Upload and manage images
Edit or delete existing blogs
Moderate comments

🌐 Deployment
The application is deployed on Vercel, making it fast, scalable, and production-ready.

📌 Future Enhancements
User authentication & roles
Blog likes & bookmarks
SEO optimization
Analytics dashboard
