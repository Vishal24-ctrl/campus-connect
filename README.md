# CampusConnect — Open-Source Contribution & Issue Tracker for Campus

Aligned with **SDG 9 (Industry, Innovation and Infrastructure)** and **SDG 17 (Partnerships for the Goals)**.

## Tech Stack
- **Frontend:** React.js (Vite), HTML5, CSS3, JavaScript, React Router, Axios
- **Backend:** Node.js, Express.js, REST APIs, JWT, bcryptjs, express-validator
- **Database:** MongoDB, Mongoose

## Demo Accounts (Seeded)
- **Administrator:** `admin@campus.edu` / `Password123!`
- **Project Maintainer:** `maintainer@campus.edu` / `Password123!`
- **Contributor:** `contributor@campus.edu` / `Password123!`

## Local Setup & Run
1. Start MongoDB (`mongod`) on `mongodb://127.0.0.1:27017/campusconnect` (or update `server/.env`).
2. Install dependencies:
   ```bash
   npm run install:all
   ```
3. Seed sample campus projects, users, issues, and milestones:
   ```bash
   npm run seed
   ```
4. Run the backend and frontend in separate terminals:
   ```bash
   npm run dev:server
   npm run dev:client
   ```
   - Frontend: `http://localhost:5173`
   - Backend API: `http://localhost:5000`
