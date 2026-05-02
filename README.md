# Ethara Task Manager 🚀

A high-fidelity, production-grade Team Task Management application built with the PERN stack (**PostgreSQL, Express, React, Node**). Designed for modern teams, it features a premium UI, real-time collaboration tools, and a tactile Kanban experience.

## ✨ Premium Features

*   **💎 High-Fidelity UI:** Built with **Plus Jakarta Sans** typography and a custom **Indigo-Violet design system**.
*   **📋 Tactile Kanban Board:** Fully interactive drag-and-drop task management with physics-based card rotation and persistent reordering.
*   **👥 Collaborative Teams:** Create teams and onboard members instantly using unique **6-character Join Codes**.
*   **🔀 Task Splitting:** Break down complex work by splitting large tasks into multiple **hierarchical subtasks**.
*   **📝 Markdown Support:** Task descriptions support full Markdown formatting with a live preview toggle.
*   **🕵️ Activity Log:** Transparency for Every Project—see exactly who did what and when.
*   **💬 Task Discussions:** Integrated commenting system with user avatars and relative timestamps.
*   **🌓 Dark Mode:** Sleek, high-contrast dark theme that persists across sessions.
*   **📱 100% Responsive:** Optimized experience across mobile, tablet, and ultra-wide monitors.

## 🛠️ Tech Stack

*   **Frontend:** React (Vite 5), Tailwind CSS, Framer Motion, Zustand (State), React Query.
*   **Backend:** Node.js, Express.js, Prisma ORM, JWT, Bcrypt.
*   **Database:** PostgreSQL.
*   **Testing/Validation:** Zod (Schema Validation), TypeScript (Strict Mode).

---

## 🚀 Local Setup

### 1. Prerequisites
*   Node.js (v20.19+ or v22.12+)
*   PostgreSQL database instance

### 2. Installation
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/Ethara_Task_Manager.git
cd Ethara_Task_Manager

# Install all dependencies (Monorepo root)
npm run install:all
```

### 3. Environment Configuration
Create a `.env` file in the `backend/` directory:
```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/taskmanager"
JWT_SECRET="your_secure_random_string"
PORT=5050
NODE_ENV="development"
```

### 4. Database Setup
```bash
cd backend
npx prisma migrate dev --name init
```

### 5. Start Development Server
```bash
# From the root directory
npm run dev
```
*   **Frontend:** `http://localhost:5173`
*   **Backend:** `http://localhost:5050`

---

## ☁️ Deployment (Railway)

This project is optimized for a single-service **Monorepo deployment** on Railway.

1.  **Connect Repo:** Link your GitHub repository to a new Railway project.
2.  **Add Database:** Provision a PostgreSQL plugin in the Railway canvas.
3.  **Environment Variables:** Set `JWT_SECRET`, `NODE_ENV=production`, and `VITE_API_URL=/api`.
4.  **Build Settings:** 
    *   **Build Command:** `npm run build && cd backend && npx prisma migrate deploy`
    *   **Start Command:** `npm start`
5.  **Networking:** Generate a public domain in the Railway settings.

---

## 📖 How to Use

1.  **Bootstrap Admin:** The **very first user** to register automatically becomes a global **ADMIN**.
2.  **Create a Team:** Go to the "Teams" tab to generate your first join code.
3.  **Launch Projects:** Use the emoji and color picker to customize your workspaces.
4.  **Drag & Drop:** Move tasks between columns; the order is saved permanently to the database.
5.  **Split Work:** Click on any task and use the "Split" feature for granular control.

## 📄 License
Ethara Task Manager is open-source software licensed under the [MIT license](LICENSE).
