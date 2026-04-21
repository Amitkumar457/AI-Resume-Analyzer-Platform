# Interview AI

Interview AI is a full-stack web app that helps users prepare for interviews by generating an AI-based interview report from a resume, self-description, and job description. It also creates a tailored resume PDF for the selected role.

## Features

- User registration and login with cookie-based authentication
- Protected frontend routes for logged-in users
- Upload a PDF resume and extract its text
- Generate an AI interview report with:
  - match score
  - technical questions
  - behavioral questions
  - skill gaps
  - day-wise preparation plan
- View previous interview reports
- Generate a tailored resume PDF based on the report

## Tech Stack

- Frontend: React, Vite, React Router, Axios, Sass
- Backend: Node.js, Express
- Database: MongoDB with Mongoose
- AI: Google GenAI
- Other tools: Puppeteer, Multer, pdf-parse, JWT, bcrypt

## Project Structure

```text
interview-ai-yt/
|-- Backend/
|   |-- src/
|   |   |-- config/
|   |   |-- controllers/
|   |   |-- middlewares/
|   |   |-- models/
|   |   |-- routes/
|   |   |-- services/
|   |-- server.js
|
|-- Frontend/
|   |-- src/
|   |   |-- features/
|   |   |-- App.jsx
|   |   |-- app.routes.jsx
|   |-- index.html
|
|-- README.md
```

## Environment Variables

Create a `Backend/.env` file and add:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GOOGLE_GENAI_API_KEY=your_google_genai_api_key
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/interview-ai-yt.git
cd interview-ai-yt
```

### 2. Install backend dependencies

```bash
cd Backend
npm install
```

### 3. Install frontend dependencies

```bash
cd ../Frontend
npm install
```

## Run Locally

Open two terminals.

### Terminal 1: Start backend

```bash
cd Backend
npm run dev
```

Backend runs on `http://localhost:3000`

### Terminal 2: Start frontend

```bash
cd Frontend
npm run dev
```

Frontend runs on `http://localhost:5173`

## API Overview

### Auth Routes

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/logout`
- `GET /api/auth/get-me`

### Interview Routes

- `POST /api/interview/`
- `GET /api/interview/`
- `GET /api/interview/report/:interviewId`
- `POST /api/interview/resume/pdf/:interviewReportId`

## How It Works

1. User signs up or logs in.
2. User uploads a resume PDF or provides a self-description.
3. User adds the job description.
4. The backend extracts resume text and sends the combined input to Google GenAI.
5. The AI returns a structured interview report.
6. The report is stored in MongoDB and shown in the frontend.
7. The user can generate a tailored resume PDF from the saved interview report.

## Notes

- The frontend is currently configured to call the backend at `http://localhost:3000`.
- CORS is configured for `http://localhost:5173`.
- Resume uploads are handled as PDF files.

## Future Improvements

- Add deployment configuration
- Add better error handling on the frontend
- Add loading states and notifications
- Add unit and integration tests
- Add profile management and interview history filters

## Author

Built by Amit Kumar.
