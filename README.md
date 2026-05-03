# CityLens Fullstack

## Project Structure
```
citylens-fullstack/
├── backend/      → Node.js + Express API (port 5000)
└── frontend/     → React app (port 3000)
```

## Setup — Run Both Servers

### Terminal 1 — Start Backend
```bash
cd backend
npm install
npm run dev
```
API runs at http://localhost:5000

### Terminal 2 — Start Frontend
```bash
cd frontend
npm install
npm start
```
App runs at http://localhost:3000

## API Endpoints
- GET /api/states
- GET /api/states/:name
- GET /api/cities?state=Bihar
- GET /api/ranking?indicator=crime
- GET /api/summary
- GET /api/search?q=delhi
