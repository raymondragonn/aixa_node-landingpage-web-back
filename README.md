# Cosmetología Aixa API (Node.js)

REST API built with Express and MongoDB (Mongoose) for the Cosmetología Aixa website: service catalog and user accounts with JWT authentication.

**Category:** Work · Freelance client project (Node.js back end for the Cosmetología Aixa website)
**Status:** Prototype
**Stack:** Node.js · Express 4 · MongoDB · Mongoose 8 · JWT · Nodemailer

## Features

- Services CRUD at `/api/v1/services` with filtering, sorting, field limiting and pagination via query string
- User CRUD at `/api/v1/users`
- Sign up and log in with bcrypt-hashed passwords and JSON Web Tokens (`/signup`, `/login`)
- Forgot / reset password flow with tokens sent by email through Nodemailer (`/forgotPassword`, `/resetPassword/:token`)
- Authenticated password update (`/updateMyPassword`), `user` and `admin` roles
- Central error handling with a custom `AppError` and async wrapper

## Getting started

Prerequisites: Node.js and a MongoDB database (local or MongoDB Atlas).

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `config.env.example` to `config.env` (gitignored) and fill in these variables:
   `NODE_ENV`, `PORT`, `DATABASE` (MongoDB connection string with a `<db_password>` placeholder), `DATABASE_PASSWORD`,
   `JWT_SECRET`, `JWT_EXPIRES_IN`, `EMAIL_USERNAME`, `EMAIL_PASSWORD`, `EMAIL_HOST`, `EMAIL_PORT`.
3. Run:
   ```bash
   npm start            # nodemon server.js
   npm run start:prod   # NODE_ENV=production
   ```

The server listens on `PORT` (default 3000).

## Project structure

```
server.js       Loads config.env, connects to MongoDB, starts the server
app.js          Express app, middleware and routers
routes/         serviceRoutes, userRoutes
controllers/    service, user, auth and error controllers
models/         Service and User Mongoose models
utils/          APIFeatures, AppError, catchAsync, email
```
