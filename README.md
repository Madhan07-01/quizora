# Quizora

Quizora is a gamified quiz platform for creating quiz sessions, inviting participants with a room code, and tracking results and XP.

## Screenshots

| Home | Dashboard |
| --- | --- |
| ![Quizora home page](quizora/public/screenshots/landing.png) | ![Quizora dashboard](quizora/public/screenshots/dashboard.png) |

| Create a quiz | Join a quiz |
| --- | --- |
| ![Quiz creation form](quizora/public/screenshots/create-quiz.png) | ![Join quiz page](quizora/public/screenshots/join-quiz.png) |

| Global leaderboard | Login |
| --- | --- |
| ![Global leaderboard sign-in prompt](quizora/public/screenshots/leaderboard.png) | ![Login page](quizora/public/screenshots/login.png) |

The global leaderboard requires a signed-in Firebase user. The screenshot shows the signed-out state.

## Features

- Create multiple-choice quiz sessions with difficulty, marks, and optional timers.
- Share a generated room code so participants can join a quiz.
- Play quizzes and view results and room leaderboards.
- Track quiz activity, XP, badges, and profile statistics.
- Sign in with Firebase Authentication; user and quiz data use Firebase/Firestore alongside the API.
- Responsive React interface with dark/light theme support.

## Tech stack

- **Frontend:** React 19, Vite, React Router, Tailwind CSS, Firebase, and Framer Motion.
- **Backend:** Java 17+, Spring Boot, Spring Data JPA, and PostgreSQL.
- **Build tools:** npm and Maven.

## Requirements

- Node.js 20.19+ or 22.12+ and npm.
- Java 17 or newer and Maven.
- PostgreSQL for backend quiz and participant data.
- Firebase project configuration for authentication, Firestore, and authenticated features.

## Getting started

### 1. Configure the frontend

The frontend reads its Firebase web configuration and API base URL from `quizora/.env`. See [`quizora/.env.example`](quizora/.env.example) for the variable names. Set the Firebase values from your Firebase project's web app configuration, and point `VITE_API_URL` at the backend (by default, `http://localhost:8081/api`).

### 2. Install frontend dependencies and start Vite

From the repository root:

```powershell
Set-Location quizora
npm ci
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

### 3. Start the backend (optional for browsing the frontend)

Start PostgreSQL and create a database and user that the backend can access. The backend defaults to port `8081` and database `quizora_db`. Override the datasource with your own local credentials; for example, in PowerShell:

```powershell
$env:SPRING_DATASOURCE_URL = "jdbc:postgresql://localhost:5432/quizora_db"
$env:SPRING_DATASOURCE_USERNAME = "<your-database-user>"
$env:SPRING_DATASOURCE_PASSWORD = "<your-database-password>"
$env:APP_FIREBASE_ENABLED = "false"
Set-Location quizora-backend
mvn spring-boot:run
```

Disabling Firebase Admin is suitable only when running locally without a service-account file. For Firebase-backed server features, enable Firebase Admin and configure `APP_FIREBASE_CREDENTIALS` to point to a service-account JSON file kept outside the repository. Never commit service-account credentials.

The backend health endpoint is `http://localhost:8081/api/health`.

## Useful commands

Run these frontend commands from `quizora/`:

```powershell
npm run dev
npm run build
npm run preview
npm run lint
```

Run backend tests from the repository root:

```powershell
mvn -f quizora-backend/pom.xml test
```

## Project layout

```text
quizora/             React/Vite frontend
  src/pages/         Home, dashboard, quiz, leaderboard, profile, and auth pages
  public/screenshots README screenshots captured from the running app
quizora-backend/     Spring Boot REST API
```
