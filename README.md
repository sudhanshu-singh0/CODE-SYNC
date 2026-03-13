# CodeSync 🚀

**A real-time collaborative code editor** — built by **Sudhanshu Singh**

CodeSync is a platform where multiple users can join a shared room, collaborate on code simultaneously, chat, draw, run code, and use an AI-powered Copilot — all in real time.

---

## 🔮 Features

- 💻 Real-time collaboration on code editing across multiple files
- 📁 Create, open, edit, save, delete, and organize files and folders
- 💾 Download the entire codebase as a ZIP file
- 🚀 Unique room generation with room ID for collaboration
- 🌍 Comprehensive language support for versatile programming
- 🌈 Syntax highlighting for various file types with auto-language detection
- ▶️ Code Execution: Run code directly within the collaboration environment
- ⏱️ Instant updates and synchronization of code changes across all files and folders
- 📣 Notifications for user join and leave events
- 👥 User presence list with online/offline status indicators
- 💬 Real-time group chatting functionality
- 🎩 Real-time tooltip displaying users currently editing
- 💡 Auto suggestion based on programming language
- 🔠 Option to change font size and font family
- 🎨 Multiple themes for personalized coding experience
- 🖌️ Collaborative Drawing: Draw and sketch together in real-time
- 🤖 Copilot: AI-powered assistant that generates code — insert, copy, or replace content seamlessly

---

## 💻 Tech Stack

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=react-router&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![NodeJS](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![ExpressJS](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)
![Socket io](https://img.shields.io/badge/Socket.io-ffffff?style=for-the-badge)
![Git](https://img.shields.io/badge/GIT-E44C30?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

---

## ⚙️ Installation

### Manual Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/sudhanshu-singh/codesync.git
   ```

2. **Create `.env` files:**

   Inside `client/`:
   ```
   VITE_BACKEND_URL=<your_server_url>
   ```

   Inside `server/`:
   ```
   PORT=3000
   ```

3. **Install dependencies:**
   ```bash
   cd client && npm install
   cd server && npm install
   ```

4. **Start the servers:**
   ```bash
   # Backend
   cd server && npm run dev

   # Frontend
   cd client && npm run dev
   ```

5. **Open the app:** `http://localhost:5173/`

---

## 👤 Author

**Sudhanshu Singh**

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
