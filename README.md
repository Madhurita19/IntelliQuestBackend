<div align="center">

# 🧠 IntelliQuest

### *Intelligent Learning, Limitless Growth*

[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4.0-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-6.2-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

<br/>

> A modern, full-stack **E-Learning platform** that empowers educators to create rich courses & interactive quizzes, and enables students to learn, practice, and track their progress — all in one beautifully crafted application.

<br/>

[🌐 Live Demo](https://react-ts-tta3.onrender.com) · [🐛 Report Bug](https://github.com/Madhurita19/IntelliQuest/issues) · [✨ Request Feature](https://github.com/Madhurita19/IntelliQuest/issues)

</div>

---

## 📑 Table of Contents

- [✨ Features](#-features)
- [🏗️ Architecture](#️-architecture)
- [🛠️ Tech Stack](#️-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🚀 Getting Started](#-getting-started)
- [⚙️ Environment Variables](#️-environment-variables)
- [🗄️ Database Schema](#️-database-schema)
- [🔌 API Endpoints](#-api-endpoints)
- [🌐 Deployment](#-deployment)
- [📸 Screenshots](#-screenshots)
- [🤝 Contributing](#-contributing)
- [📜 License](#-license)

---

## ✨ Features

### 🎓 For Students
| Feature | Description |
|---------|-------------|
| 📚 **Course Enrollment** | Browse, enroll in, and access structured courses with topics, subtopics, and videos |
| 🧩 **Interactive Quizzes** | Take timed quizzes with multiple-choice questions and get instant results |
| 📊 **Learning Dashboard** | Track enrolled courses, quiz scores, and learning progress with beautiful charts |
| 🤖 **AI ChatBot** | Get instant help with an integrated chatbot widget |
| 🔔 **Account Settings** | Update profile, upload profile pictures, and manage account preferences |
| 💳 **Razorpay Payments** | Seamlessly pay for premium courses via Razorpay integration |

### 👨‍🏫 For Instructors
| Feature | Description |
|---------|-------------|
| 📝 **Course Builder** | Create comprehensive courses with topics, subtopics, videos, and study materials |
| ❓ **Quiz Creator** | Design quizzes with custom questions, options, difficulty levels, and time limits |
| 📈 **Instructor Dashboard** | Monitor course performance, track enrollments, and view analytics |
| 📎 **Study Materials** | Upload PDFs and documents as supplementary course content |

### 🛡️ For Admins
| Feature | Description |
|---------|-------------|
| 👥 **User Management** | Search, view, update, and delete user accounts across the platform |
| 🏷️ **Role Management** | Promote users to Instructors, assign/revoke roles, handle role change requests |
| 📊 **Analytics Dashboard** | View platform-wide statistics — total users, courses, instructors, and engagement |
| ⚙️ **Platform Settings** | Configure system settings and manage the entire platform from a central hub |
| 📋 **Course Oversight** | View and manage all courses across the platform |

### 🔐 Security & Authentication
- 🔑 **JWT Token Authentication** — Stateless, secure session management
- 🌐 **Google OAuth 2.0** — One-click social login with Google
- 🔒 **BCrypt Password Hashing** — Industry-standard password encryption
- 🛡️ **Role-Based Access Control** — Three distinct roles: `USER`, `INSTRUCTOR`, `ADMIN`
- 📧 **OTP-Based Password Recovery** — Secure forgot-password flow via email

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT (Browser)                         │
│                                                                 │
│   React 19 + TypeScript + Vite + TailwindCSS + Radix UI        │
│   ┌───────────┐ ┌──────────────┐ ┌───────────────────────┐     │
│   │  Landing   │ │   Student    │ │  Instructor / Admin   │     │
│   │   Page     │ │  Dashboard   │ │     Dashboards        │     │
│   └───────────┘ └──────────────┘ └───────────────────────┘     │
│                           │                                     │
│                    Axios + JWT Token                             │
└───────────────────────────┼─────────────────────────────────────┘
                            │ HTTPS
┌───────────────────────────┼─────────────────────────────────────┐
│                    SERVER (REST API)                             │
│                                                                 │
│           Spring Boot 3.4.5 + Spring Security                   │
│   ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐      │
│   │  Auth    │ │  Course  │ │   Quiz   │ │   Payment    │      │
│   │Controller│ │Controller│ │Controller│ │  Controller  │      │
│   └─────────┘ └──────────┘ └──────────┘ └──────────────┘      │
│                           │                                     │
│              JPA / Hibernate ORM + Lombok                       │
└───────────────────────────┼─────────────────────────────────────┘
                            │ JDBC
┌───────────────────────────┼─────────────────────────────────────┐
│                     DATABASE                                    │
│               PostgreSQL (Render)                               │
│                                                                 │
│   Users · Courses · Topics · Videos · Quizzes · Enrollments    │
│   Payments · StudyMaterials · QuizResults · RoleRequests       │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

### Backend
| Technology | Purpose |
|------------|---------|
| **Java 21** | Core programming language |
| **Spring Boot 3.4.5** | Application framework & REST API |
| **Spring Security** | Authentication & authorization |
| **Spring Data JPA** | Database ORM with Hibernate |
| **PostgreSQL** | Production relational database |
| **JWT (jjwt 0.11.5)** | Stateless token authentication |
| **OAuth2 Client** | Google social login |
| **JavaMailSender** | Email OTP for password recovery |
| **Razorpay SDK** | Payment gateway integration |
| **Lombok** | Boilerplate code reduction |
| **Maven** | Build tool & dependency management |

### Frontend
| Technology | Purpose |
|------------|---------|
| **React 19** | UI library |
| **TypeScript 5.7** | Type-safe JavaScript |
| **Vite 6.2** | Lightning-fast dev server & bundler |
| **TailwindCSS 4.0** | Utility-first CSS framework |
| **Radix UI** | Accessible, unstyled UI primitives |
| **Recharts** | Data visualization (Bar, Pie, Line, Radial charts) |
| **Framer Motion** | Smooth animations & transitions |
| **Axios** | HTTP client with interceptors |
| **React Router 7** | Client-side routing |
| **React Hook Form + Zod** | Form management & validation |
| **Lucide React** | Beautiful icon library |
| **Sonner** | Toast notifications |
| **React Player** | Video playback for course content |
| **jsPDF + html-to-image** | PDF certificate generation |
| **Canvas Confetti** | Celebration animations for quiz results |

---

## 📂 Project Structure

```
IntelliQuest/
│
├── 📁 IntelliQuestBackend/          # Spring Boot Backend
│   ├── src/main/java/com/intelliquest/
│   │   ├── controller/              # 13 REST Controllers
│   │   │   ├── AuthController        # Login, Signup, JWT
│   │   │   ├── OAuthController       # Google OAuth2 callbacks
│   │   │   ├── AdminController       # Admin CRUD operations
│   │   │   ├── CourseController      # Course CRUD + enrollment
│   │   │   ├── QuizController        # Quiz CRUD + attempts
│   │   │   ├── StudentDashboardController  # Student stats & data
│   │   │   ├── InstructorDashboardController  # Instructor analytics
│   │   │   ├── ForgotPasswordController  # OTP password recovery
│   │   │   ├── RazorpayController    # Payment processing
│   │   │   └── ...
│   │   ├── model/                   # 16 JPA Entity Models
│   │   ├── dto/                     # 19 Data Transfer Objects
│   │   ├── repository/             # 13 Spring Data Repositories
│   │   ├── service/                # 14 Business Logic Services
│   │   └── security/               # JWT Filter, OAuth Handler, Config
│   ├── src/main/resources/
│   │   └── application.properties   # Configuration
│   └── pom.xml                      # Maven dependencies
│
├── 📁 react-ts/                     # React Frontend
│   ├── src/
│   │   ├── admin/                   # Admin Dashboard & Management
│   │   ├── UserDashboard/           # Student Dashboard & Courses
│   │   ├── Quiz/                    # Quiz Creator, Player & Results
│   │   ├── components/
│   │   │   ├── LandingPage/         # Hero, Features, FAQ, Team, etc.
│   │   │   ├── ui/                  # Reusable UI components (Radix)
│   │   │   └── ChatBotWidget.tsx    # AI ChatBot integration
│   │   ├── api/                     # API service layer (Axios)
│   │   ├── App.tsx                  # Route definitions
│   │   └── AuthContext.tsx          # Auth state management
│   ├── package.json
│   └── vite.config.ts
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Java 21** (JDK)
- **Node.js 18+** and **npm**
- **PostgreSQL 15+** (or a cloud instance)
- **Maven 3.8+**

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Madhurita19/IntelliQuest.git
cd IntelliQuest
```

### 2️⃣ Backend Setup

```bash
cd IntelliQuestBackend

# Set environment variables (see section below)
# Then build and run:
mvn clean install
mvn spring-boot:run
```

The backend server will start on `http://localhost:9092`

### 3️⃣ Frontend Setup

```bash
cd react-ts

# Install dependencies
npm install

# Create .env file
echo "VITE_API_URL=http://localhost:9092" > .env

# Start dev server
npm run dev
```

The frontend will start on `http://localhost:5173`

---

## ⚙️ Environment Variables

### Backend (`application.properties` / System Environment)

| Variable | Description | Example |
|----------|-------------|---------|
| `DB_URL` | PostgreSQL JDBC connection URL | `jdbc:postgresql://localhost:5432/intelliquest` |
| `DB_USERNAME` | Database username | `postgres` |
| `DB_PASSWORD` | Database password | `yourpassword` |
| `GOOGLE_CLIENT_ID` | Google OAuth2 Client ID | `xxxxx.apps.googleusercontent.com` |
| `GOOGLE_CLIENT_SECRET` | Google OAuth2 Client Secret | `GOCSPX-xxxxx` |
| `JWT_SECRET` | Secret key for JWT signing | `your-256-bit-secret` |
| `MAIL_USERNAME` | Gmail address for OTP emails | `you@gmail.com` |
| `MAIL_PASSWORD` | Google App Password (NOT regular password) | `xxxx xxxx xxxx xxxx` |
| `RAZORPAY_KEY_ID` | Razorpay API Key ID | `rzp_test_xxxxx` |
| `RAZORPAY_KEY_SECRET` | Razorpay API Secret | `xxxxx` |
| `FRONTEND_URL` | Frontend origin for CORS | `http://localhost:5173` |
| `APP_BACKEND_URL` | Backend base URL for dynamic links | `http://localhost:9092` |

### Frontend (`.env`)

| Variable | Description | Example |
|----------|-------------|---------|
| `VITE_API_URL` | Backend API base URL | `http://localhost:9092` |

---

## 🗄️ Database Schema

```mermaid
erDiagram
    USER ||--o{ COURSE : creates
    USER ||--o{ QUIZ : creates
    USER ||--o{ ENROLLMENT : enrolls
    USER ||--o{ QUIZ_RESULT : attempts
    USER ||--o{ PAYMENT : makes
    USER ||--|| USER_PROFILE_PICTURE : has
    USER ||--o{ ROLE_CHANGE_REQUEST : submits

    COURSE ||--o{ TOPIC : contains
    COURSE ||--o{ ENROLLMENT : has
    COURSE ||--o{ STUDY_MATERIAL : includes
    COURSE ||--o{ COURSE_OPTIONS : configures

    TOPIC ||--o{ SUBTOPIC : contains
    TOPIC ||--o{ VIDEO : includes

    QUIZ ||--o{ QUESTION : contains
    QUESTION ||--o{ OPTION : has
    QUIZ ||--o{ QUIZ_RESULT : produces

    ENROLLMENT ||--o{ LESSON_PROGRESS : tracks
```

### Key Entities

| Entity | Fields |
|--------|--------|
| **User** | `id`, `username`, `email`, `password`, `role` (USER/INSTRUCTOR/ADMIN), `enabled`, `createdAt` |
| **Course** | `courseId`, `title`, `description`, `price`, `category`, `level`, `language`, `thumbnail`, `published` |
| **Quiz** | `id`, `title`, `description`, `category`, `difficulty`, `timeLimit`, `thumbnail` |
| **Enrollment** | `id`, `user`, `course`, `enrolledAt` |
| **Payment** | `id`, `user`, `amount`, `razorpayOrderId`, `razorpayPaymentId`, `status` |

---

## 🔌 API Endpoints

### 🔓 Authentication (`/auth`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/auth/login` | Login with email & password |
| `POST` | `/auth/register` | Register a new user |
| `POST` | `/auth/admin/create` | Create an admin account |
| `GET` | `/auth/users/me` | Get authenticated user profile |
| `GET` | `/auth/users/role` | Get current user's role |
| `POST` | `/auth/forgot-password` | Send OTP to email |
| `POST` | `/auth/verify-otp` | Verify OTP code |
| `POST` | `/auth/reset-password` | Reset password with verified OTP |

### 📚 Courses (`/auth/courses`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/auth/courses` | List all published courses |
| `POST` | `/auth/courses/create` | Create a new course (Instructor) |
| `GET` | `/auth/courses/{id}` | Get course details |
| `GET` | `/auth/courses/{id}/thumbnail` | Get course thumbnail image |
| `POST` | `/auth/courses/{id}/enroll` | Enroll in a course |

### 🧩 Quizzes (`/auth/quiz`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/auth/quiz/all` | List all quizzes |
| `POST` | `/auth/quiz/create` | Create a new quiz (Instructor) |
| `GET` | `/auth/quiz/{id}` | Get quiz with questions |
| `POST` | `/auth/quiz/{id}/submit` | Submit quiz answers |
| `GET` | `/auth/quiz/results` | Get user's quiz results |

### 🛡️ Admin (`/auth/admin`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/auth/admin/users` | List all users |
| `PUT` | `/auth/admin/users/{id}/role` | Update user role |
| `DELETE` | `/auth/admin/users/{id}` | Delete a user |
| `GET` | `/auth/admin/dashboard-counts` | Platform statistics |
| `PUT` | `/auth/admin/users/{id}/assign-instructor` | Assign instructor role |

### 💳 Payments (`/auth/razorpay`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/auth/razorpay/create-order` | Create Razorpay payment order |
| `POST` | `/auth/razorpay/verify-payment` | Verify payment signature |

---

## 🌐 Deployment

IntelliQuest is deployed on **[Render](https://render.com)**:

| Service | URL |
|---------|-----|
| 🖥️ **Frontend** | [react-ts-tta3.onrender.com](https://react-ts-tta3.onrender.com) |
| ⚙️ **Backend** | [intelliquest-backend-4arm.onrender.com](https://intelliquest-backend-4arm.onrender.com) |
| 🗄️ **Database** | Render PostgreSQL (Internal) |

### Deployment Notes

- **Frontend**: Static site with SPA rewrite rule (`/* → /index.html`)
- **Backend**: Docker/JAR web service with environment variables configured
- **Database**: Render-managed PostgreSQL instance
- Free tier services may spin down after inactivity — first load may take ~30 seconds

---

## 📸 Screenshots

<div align="center">

> *Screenshots coming soon — contribute by opening a PR!*

</div>

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

### Made with ❤️ by Madhurita

[![GitHub](https://img.shields.io/badge/GitHub-Madhurita19-181717?style=for-the-badge&logo=github)](https://github.com/Madhurita19)

⭐ **Star this repo if you found it helpful!** ⭐

</div>
