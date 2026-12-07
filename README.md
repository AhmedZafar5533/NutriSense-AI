# NutriSense-AI

NutriSense-AI is a full-stack nutrition and fitness tracking application with AI-powered meal recognition and fitness guidance.

## Features

- Upload meal photos and identify food with a 101-class EfficientNet-B0 model
- Review estimated nutrition data and log meals
- Track meal history and daily or weekly nutrition statistics
- Manage upcoming meals, meal recommendations, goals, and profile data
- Chat with an AI fitness assistant powered by Google Gemini
- Register, sign in, reset passwords, and maintain user sessions

## Tech Stack

| Service | Technology |
| --- | --- |
| Frontend | React 19, Vite, Tailwind CSS, Zustand, Recharts |
| Backend | Node.js, Express 5, MongoDB/Mongoose, Passport |
| AI model | Python, FastAPI, PyTorch, timm, EfficientNet-B0 |
| AI assistant | Google Gemini |

## Project Structure

```text
NutriSense-AI/
├── Frontend/       React and Vite client
├── Backend/        Express API and MongoDB models
└── Model/          FastAPI food-image classification service
```

## Prerequisites

- Node.js 18 or newer
- npm
- Python 3.10 or newer
- MongoDB, either local or hosted (for example, MongoDB Atlas)
- A Google Gemini API key
- SMTP credentials for password-reset emails

## Local Setup

The frontend, backend, and model service run as separate processes.

### 1. Start the food classification service

```bash
cd Model
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload --host 0.0.0.0 --port 8000
```

The model files `efficientnet_b0_epoch5.safetensors` and `food101_classes.txt` must remain in `Model/`.

Health check:

```text
http://localhost:8000/health
```

### 2. Configure and start the backend

Create `Backend/.env`:

```dotenv
MONGO_URI=mongodb://127.0.0.1:27017/fitness
SESSION_SECRET=replace-with-a-long-random-value
JWT_RESET_KEY=replace-with-a-separate-random-value
FRONTEND_URL=http://localhost:5173
CLIENT_URL=http://localhost:5173
PORT=3000

GEMINI_API_KEY=your-gemini-api-key

EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@example.com
EMAIL_PASS=your-smtp-password
```

Install and run the API:

```bash
cd Backend
npm install
node server.js
```

For automatic restarts during development, `nodemon` is installed:

```bash
npx nodemon server.js
```

The API runs at `http://localhost:3000`.

### 3. Configure and start the frontend

Create `Frontend/.env`:

```dotenv
VITE_API_URL=http://localhost:3000/api
```

Install and run the client:

```bash
cd Frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

## Environment Variables

### Backend

| Variable | Purpose |
| --- | --- |
| `MONGO_URI` | MongoDB connection string used by Mongoose and session storage |
| `SESSION_SECRET` | Secret used to sign Express session cookies |
| `JWT_RESET_KEY` | Secret used to create and verify password-reset tokens |
| `FRONTEND_URL` | Allowed CORS origin |
| `CLIENT_URL` | Frontend URL included in password-reset links |
| `PORT` | Backend port; defaults to `3000` |
| `GEMINI_API_KEY` | Google Gemini API key for chat and recommendations |
| `EMAIL_HOST` | SMTP host; defaults to `smtp.gmail.com` |
| `EMAIL_PORT` | SMTP port; defaults to `587` |
| `EMAIL_USER` | SMTP account used to send password-reset emails |
| `EMAIL_PASS` | SMTP account password or app password |

### Frontend

| Variable | Purpose |
| --- | --- |
| `VITE_API_URL` | Base URL for the Express API, including `/api` |

## Main API Routes

| Area | Base route |
| --- | --- |
| Authentication | `/api/auth` |
| Meals | `/api/meals` |
| AI chat | `/api/chat` |
| Profile | `/api/profile` |
| Dashboard | `/api/dashboard` |

The FastAPI model exposes:

- `GET /health` - service status
- `POST /predict` - classifies a base64-encoded image

## Available Frontend Commands

Run these from `Frontend/`:

```bash
npm run dev      # Start the Vite development server
npm run build    # Create a production build
npm run preview  # Preview the production build
npm run lint     # Run ESLint
```

## Development Notes

- Use strong, separate values for `SESSION_SECRET` and `JWT_RESET_KEY`.
- Meal uploads are stored in `Backend/uploads/` and must be retained by the deployed backend.
- The backend sends image prediction requests to `http://localhost:8000/predict`; update this URL if the model service is hosted elsewhere.
- Uploaded image and profile image URLs currently assume local services on ports `3000` and `8000`.
- Both the backend and model service must be running for meal image recognition to work.
