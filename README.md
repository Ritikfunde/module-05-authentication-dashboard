# Module 05 – Authentication & Dashboard

A full-stack blog application with MongoDB integration, JWT authentication, protected routes, and a personalized user dashboard.

## Features

- User registration and login
- Password hashing with bcryptjs
- JWT-based authentication
- Protected profile and dashboard APIs
- User-specific blog listing
- Create and publish blog posts
- Public homepage and individual blog detail page
- Logout functionality

## Tech Stack

- Node.js and Express.js
- MongoDB Atlas and Mongoose
- JSON Web Token (JWT)
- bcryptjs
- HTML, CSS and JavaScript

## Requirements

- Node.js 18 or later
- npm
- MongoDB Atlas account or local MongoDB instance

## Setup

1. Clone this repository.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Copy `.env.example` to `.env`.
4. Add your MongoDB connection string and a long, random JWT secret to `.env`.
5. Start the development server:

   ```bash
   npm run dev
   ```

6. Open `http://localhost:5000`.

## Environment Variables

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
```

Never commit your real `.env` file or database credentials.

## API Endpoints

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Register a user |
| POST | `/api/auth/login` | Public | Log in and receive JWT |
| GET | `/api/auth/me` | Protected | Get logged-in user's profile |
| GET | `/api/blogs` | Public | List all blogs |
| GET | `/api/blogs/:id` | Public | Get one blog |
| GET | `/api/blogs/my` | Protected | List logged-in user's blogs |
| POST | `/api/blogs` | Protected | Create a blog |

For protected endpoints, send this request header:

```text
Authorization: Bearer YOUR_JWT_TOKEN
```

## Test Checklist

- Register two different user accounts.
- Log in as the first user and create a blog.
- Log out and log in as the second user.
- Confirm the second user's dashboard does not display the first user's blog.
- Try opening `/api/blogs/my` without a token and confirm access is denied.
- Log out and confirm the dashboard sends you to the login page.

## Security Notes

This is an educational internship project. The frontend stores the JWT in `sessionStorage` for demonstration purposes. For production, consider HttpOnly, Secure, SameSite cookies, rate limiting, stricter CORS configuration, input validation, and other deployment security controls.

## Author

Ritik Funde
