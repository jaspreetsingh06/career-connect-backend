# CareerConnect API

REST API for the [CareerConnect](https://github.com/jaspreetsingh06/career-connect-app) job portal, built with **Node.js**, **Express** and **MongoDB**. It serves job listings and handles user signup, login and JWT-protected routes.

🔗 **Live API:** [https://career-connect-backend-169o.onrender.com/api/jobs](https://career-connect-backend-169o.onrender.com/api/jobs)

> ⏳ Hosted on a free tier, so the first request after inactivity may take up to a minute.

## 🛠️ Tech Stack

Node.js, Express, MongoDB Atlas, Mongoose, JSON Web Tokens (JWT), bcryptjs, CORS, dotenv

## 📡 API Endpoints

| Method | Endpoint | Access | Description |
|---|---|---|---|
| GET | `/api/jobs` | Public | Get all jobs |
| GET | `/api/jobs/:id` | Public | Get a single job by id |
| POST | `/api/auth/signup` | Public | Register a new user |
| POST | `/api/auth/login` | Public | Log in and receive a JWT |
| GET | `/api/auth/me` | Protected | Get the logged-in user |

Protected routes need this header:

```
Authorization: Bearer <token>
```

### Example: signup

```json
POST /api/auth/signup
{ "name": "Test User", "email": "test@example.com", "password": "123456" }
```

### Example: login response

```json
{
  "message": "Login successful",
  "token": "<jwt>",
  "user": { "id": "...", "name": "Test User", "email": "test@example.com" }
}
```

## 🔐 How Auth Works

- Passwords are hashed with **bcrypt** before saving, so plain passwords are never stored
- Login verifies the password with `bcrypt.compare` and returns a **JWT** (payload: user id, expires in 7 days)
- `authMiddleware` verifies the token, attaches the user to `req.user` (without the password) and calls `next()`
- Invalid or missing tokens get a `401`
- Login errors use one generic message, "Invalid email or password"

## 🚀 Getting Started

```bash
git clone https://github.com/jaspreetsingh06/career-connect-backend.git
cd career-connect-backend
npm install
```

Create a `.env` file:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
```

```bash
# Add sample jobs to the database
npm run seed

# Start the dev server
npm run dev
```

The API runs at `http://localhost:5000`.

## 📁 Project Structure

```
career-connect-backend/
├── data/
│   └── jobs.js              # sample jobs for seeding
├── middleware/
│   └── authMiddleware.js    # JWT verification
├── models/
│   ├── Job.js
│   └── User.js
├── routes/
│   ├── jobRoutes.js
│   └── authRoutes.js
├── seed.js
├── server.js
└── package.json
```

## ⚠️ Known Limitations

- Basic validation (no email format check yet) and no automated tests
- CORS currently allows all origins
- No rate limiting on auth routes

## 🔮 Roadmap

- [ ] Save jobs and apply to jobs (protected routes)
- [ ] Recruiters can create, update and delete jobs
- [ ] Server-side search and pagination
- [ ] Input validation with a library, plus rate limiting
- [ ] Automated tests

## 👤 Author

**Jaspreet Singh**

GitHub: [@jaspreetsingh06](https://github.com/jaspreetsingh06)
