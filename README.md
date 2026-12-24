# 🏛️ GrievanceHub

<div align="center">

![GrievanceHub Banner](https://img.shields.io/badge/GrievanceHub-Empowering%20Citizens-10b981?style=for-the-badge&logo=shield)

**Empowering Citizens, Enhancing Accountability**

A modern full-stack civic engagement platform that connects citizens directly with local authorities to report, monitor, and resolve community issues with speed, security, and transparency.

[![React](https://img.shields.io/badge/React-19.0-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Express%205-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB%20%2F%20Mongoose-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Firebase](https://img.shields.io/badge/Auth-Firebase%20Auth-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Supabase](https://img.shields.io/badge/Cloud-Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)
[![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind%20CSS%20v4-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Framer Motion](https://img.shields.io/badge/Animations-Framer%20Motion-0055FF?style=flat-square&logo=framer&logoColor=white)](https://www.framer.com/motion/)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [API Endpoints](#-api-endpoints)
- [Environment Variables](#-environment-variables)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#1-backend-setup)
  - [Frontend Setup](#2-frontend-setup)
- [Deployment](#-deployment)
- [Team & Contributors](#-team--contributors)
- [License](#-license)

---

## 🌟 Overview

Civic issues like potholes, broken streetlights, illegal dumping, and water supply disruptions often go unresolved due to bureaucratic friction and lack of visibility. **GrievanceHub** bridges this gap by providing an intuitive platform where citizens can:

- **Report issues instantly** with photo evidence, geolocation, and descriptions.
- **Maintain privacy** through optional anonymous reporting.
- **Track grievance progress** in real-time using a 6-character unique tracking code.
- **Enable administrators** to review, update, and manage grievances efficiently.

---

## ✨ Key Features

- 📸 **Visual Evidence & Media Upload**: Upload photos of civic complaints with automatic base64 conversion and live image previews.
- 🔢 **Unique Tracking Code**: Generates a short, shareable unique code for every grievance submission.
- 🔍 **Real-Time Issue Tracking**: Check grievance lifecycle stage (`Under Review`, `In Progress`, `Resolved`, `Rejected`) with full issue details and status badges.
- 🔐 **Dual Authentication**: Seamless user onboarding with Firebase Authentication (Email/Password & Google Sign-In), alongside support for anonymous reports.
- 📊 **Community Transparency Board**: Public overview of reported issues and their resolution statuses.
- 🛡️ **Admin Portal**: Dedicated management interface for authorities to inspect submissions, verify details, and update grievance statuses.
- 🎨 **Modern & Interactive UI**: Fluid animations with **Framer Motion**, dynamic vector graphics with **Lottie React**, and styling with **Tailwind CSS v4**.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Client["Frontend (React 19 + Vite)"]
        UI[User Interface]
        AuthUI[Firebase Auth - Email & Google]
        UploadView[Upload & Media Form]
        TrackView[Tracking & Status Search]
        AdminView[Admin Dashboard]
    end

    subgraph BackendAPI["Backend (Node.js & Express 5)"]
        Server[Express Server]
        PhotoRouter["/api/photos API Endpoints"]
    end

    subgraph DataStore["Data & Auth Providers"]
        MongoDB[(MongoDB Atlas - Grievances)]
        Firebase[(Firebase Auth Service)]
        Supabase[(Supabase Database)]
    end

    UI --> AuthUI --> Firebase
    UI --> UploadView --> PhotoRouter
    UI --> TrackView --> PhotoRouter
    UI --> AdminView --> Supabase
    PhotoRouter --> MongoDB
```

---

## 🛠️ Tech Stack

### **Frontend**
- **Framework**: [React 19](https://react.dev/) with [Vite 6](https://vitejs.dev/)
- **Routing**: [React Router v7](https://reactrouter.com/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) with `@tailwindcss/vite`
- **Animations**: [Framer Motion](https://www.framer.com/motion/) & [Lottie React](https://github.com/Gamote/lottie-react)
- **Icons**: [Lucide React](https://lucide.dev/) & [React Icons](https://react-icons.github.io/react-icons/)
- **Authentication**: [Firebase Auth](https://firebase.google.com/docs/auth)
- **Database Client**: [@supabase/supabase-js](https://supabase.com/docs/reference/javascript/installing)

### **Backend**
- **Runtime**: [Node.js](https://nodejs.org/)
- **Framework**: [Express 5](https://expressjs.com/)
- **Database ODM**: [Mongoose 9](https://mongoosejs.com/) / [MongoDB](https://www.mongodb.com/)
- **Utilities**: `dotenv`, `cors`, `uuid`

---

## 📂 Project Structure

```
Grivence/
├── backend/                  # Express & MongoDB backend
│   ├── models/
│   │   └── Photo.js          # Mongoose Grievance Schema
│   ├── .env                  # Backend environment configuration
│   ├── package.json          # Backend dependencies and scripts
│   └── server.js             # Express application entry point
├── public/                   # Static assets & icons
├── src/                      # Frontend source code
│   ├── assets/               # Lottie animations (.json) and SVGs
│   ├── pages/
│   │   ├── About.jsx         # Mission, team, and platform info
│   │   ├── AdminPanel.jsx    # Grievance status administration
│   │   ├── Footer.jsx        # Footer component
│   │   ├── Home.jsx          # Hero section, statistics, and CTA
│   │   ├── Login.jsx         # Firebase Email & Google authentication
│   │   ├── Navbar.jsx        # Responsive navigation with auth state
│   │   ├── UploadPhoto.jsx   # Issue reporting with photo upload
│   │   └── ViewPhoto.jsx     # Live tracking by tracking code
│   ├── firebaseConfig.js     # Firebase client initialization
│   ├── supabase.js           # Supabase client initialization
│   ├── Layout.jsx            # Shared page layout wrapper
│   ├── Report.jsx            # Public reports overview component
│   ├── App.jsx               # Root App component
│   ├── index.css             # Tailwind CSS entry point
│   └── main.jsx              # React DOM mounting & router setup
├── eslint.config.js          # ESLint configuration
├── index.html                # HTML entry template
├── package.json              # Frontend dependencies and scripts
├── vercel.json               # Vercel deployment rewrite rules
└── vite.config.js            # Vite configuration
```

---

## 📡 API Endpoints

Base URL: `/api/photos` (Production: `https://grivencebackendw.onrender.com/api/photos`). The frontend builds this path from `VITE_API_BASE_URL`.

| Method | Endpoint | Description | Request Body / Params |
|---|---|---|---|
| `POST` | `/api/photos` | Submit a new grievance report | `{ code, image_url, description, location }` |
| `GET` | `/api/photos/:code` | Retrieve grievance details by tracking code | Route param `:code` |
| `GET` | `/api/photos` | Fetch all grievances (sorted latest first) | None |

---

## 🔑 Environment Variables

### 1. Frontend Environment Variables (`/.env`)

Create a `.env` file in the root directory:

```env
# Firebase Authentication
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_app_id

# Backend API base URL (the frontend appends /api/photos)
VITE_API_BASE_URL=http://localhost:5000

# Supabase (Optional / Admin Management)
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

For preview or production deployments, set `VITE_API_BASE_URL` to that environment's backend origin (for example, `https://grivencebackendw.onrender.com`). If unset, the frontend uses `http://localhost:5000`.

### 2. Backend Environment Variables (`/backend/.env`)

Create a `.env` file in the `backend/` directory:

```env
PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/grievance_db?retryWrites=true&w=majority
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)
- [MongoDB](https://www.mongodb.com/) instance (local or MongoDB Atlas)
- [Firebase Project](https://console.firebase.google.com/) with Authentication enabled

---

### 1. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure your environment variables in `backend/.env`.

4. Start the Express server:
   ```bash
   node server.js
   ```
   The backend server will run on `http://localhost:5000`.

---

### 2. Frontend Setup

1. In a new terminal, navigate to the project root:
   ```bash
   cd ..
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure your frontend environment variables in `.env`.

4. Launch the Vite development server:
   ```bash
   npm run dev
   ```
   Open `http://localhost:5173` in your browser.

---

## 🚢 Deployment

### Frontend (Vercel)
The project includes a `vercel.json` file pre-configured for SPA client-side routing.
1. Connect your repository to [Vercel](https://vercel.com).
2. Set the build command to `npm run build` and output directory to `dist`.
3. Configure the frontend environment variables (`VITE_API_BASE_URL`, `VITE_FIREBASE_*`, `VITE_SUPABASE_*`).
4. Deploy!

### Backend (Render / Railway / VPS)
1. Deploy the `backend/` directory as a Node Web Service.
2. Build command: `npm install`.
3. Start command: `node server.js`.
4. Add the `MONGO_URI` and `PORT` environment variables.

---

## 👥 Team & Contributors

<div align="center">

| Avatar | Contributor | Role | Socials |
|:---:|:---:|:---:|:---:|
| <img src="public/Shovon.jpg" width="70px" style="border-radius:50%;" onerror="this.src='https://github.com/Shovon0004.png'"/> | **Shovon Halder** | Lead Developer | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github)](https://github.com/Shovon0004) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/shovon-halder-5ab775266/) [![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=flat-square&logo=x)](https://x.com/SHalder0004) |
| <img src="public/Aishi.jpg" width="70px" style="border-radius:50%;" onerror="this.src='https://github.com/Aishi4.png'"/> | **Aishi Mahapatra** | UI/UX Designer | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github)](https://github.com/Aishi4) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/aishi-mahapatra-1058562b0/) |

</div>

---

## 📄 License

This project is licensed under the [ISC License](LICENSE).

---

<div align="center">
  <sub>Built with ❤️ for better communities and transparent civic governance.</sub>
</div>
