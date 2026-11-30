# 🏥 PH Healthcare System — Backend

A RESTful backend API for a doctor appointment and healthcare management platform. PH Healthcare is designed to connect patients, doctors, and administrators through a centralized healthcare system.

**Current Status:** Early Development — Authentication is currently implemented. Appointment management, doctor schedules, payments, and other platform modules are planned.(not fully completed)

**Tech Stack:** Node.js · Express 5 · TypeScript · Prisma 7 · PostgreSQL · JWT Authentication

---
## 🌐 Live API

**Production URL:** [https://ph-healthcare-backend-lac.vercel.app/](https://ph-healthcare-backend-lac.vercel.app/)

**Health Check:** [https://ph-healthcare-backend-lac.vercel.app/](https://ph-healthcare-backend-lac.vercel.app/)

**Local Development:** `http://localhost:5000`

**API Base Path:** `/api/v1`

The backend is deployed on Vercel. The health-check endpoint can be used to verify that the API is responding.

## 📖 Overview

PH Healthcare System is a backend project designed to provide the foundation for a doctor appointment platform.

The system is intended to support three primary user groups:

- **Patients:** Register, manage their accounts, and book medical consultations.
- **Doctors:** Manage their availability and handle patient consultations.
- **Administrators:** Manage users and oversee platform operations.

The current implementation focuses on the authentication foundation. Patients can register, log in, and retrieve their authenticated profile.

Other healthcare management features are part of the project requirements but have not yet been implemented.

---

## ✨ Features

### 🔐 Authentication

- Patient registration with name, email, and password.
- User login with email and password.
- JWT-based authentication.
- Access token and refresh token generation.
- Authenticated profile retrieval.
- Role-based authentication middleware.
- Password hashing using bcrypt.

### 👤 User & Role Management

The database schema defines four user roles:

| Role | Description |
|---|---|
| `SUPER_ADMIN` | Highest-level platform administrator |
| `ADMIN` | Platform administrator |
| `DOCTOR` | Healthcare professional |
| `PATIENT` | Registered patient |

**Current implementation:** Public registration creates patient accounts only. Other roles are defined in the schema but are not yet available through registration or a dedicated administration module.

### 🚧 Planned Features

The following features are part of the project requirements but are not currently implemented:

- Doctor management and profiles.
- Doctor availability and scheduling.
- Appointment booking and management.
- Patient-doctor consultation workflows.
- Payment management.
- Administrative dashboard and management operations.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Runtime | Node.js 20+ |
| Backend Framework | Express.js 5 |
| Programming Language | TypeScript |
| Database | PostgreSQL 14+ |
| ORM | Prisma 7 |
| Authentication | JSON Web Tokens (JWT) |
| Password Hashing | bcrypt |
| Development | tsx |
| Code Quality | Biome |
| Package Manager | npm |

---

## 📁 Project Structure

```text
PH-Healthcare-Backend/
│
├── prisma/
│   ├── schema/
│   │   ├── schema.prisma
│   │   ├── user.prisma
│   │   ├── patient.prisma
│   │   └── enums.prisma
│   │
│   └── migrations/
│
├── src/
│   ├── server.ts
│   ├── app.ts
│   │
│   ├── generated/
│   │   └── prisma/                 # Generated Prisma Client
│   │
│   └── app/
│       ├── config/
│       │   └── index.ts
│       │
│       ├── lib/
│       │   └── prisma.ts
│       │
│       ├── middleware/
│       │   ├── checkAuth.ts
│       │   ├── globalErrorHandler.ts
│       │   └── notFound.ts
│       │
│       ├── utils/
│       │   ├── catchAsync.ts
│       │   ├── jwt.ts
│       │   └── sendResponse.ts
│       │
│       └── module/
│           └── auth/
│               ├── auth.route.ts
│               ├── auth.controller.ts
│               ├── auth.service.ts
│               └── auth.interface.ts
│
├── .env.example
├── biome.json
├── package.json
├── prisma.config.ts
├── tsconfig.json
└── README.md
```

### Architecture

The backend follows a modular architecture with clear separation of responsibilities:

- **Routes:** Define API endpoints and connect middleware with controllers.
- **Controllers:** Handle HTTP requests and responses.
- **Services:** Contain business logic and database operations.
- **Interfaces:** Define TypeScript types for module-specific data.
- **Middleware:** Handle authentication, authorization, and error processing.
- **Utilities:** Provide reusable helpers for JWT, asynchronous handling, and standardized responses.

New modules are intended to follow the same structure under `src/app/module/`.

---

## 🚀 Getting Started

Follow these instructions to run the backend locally.

### Prerequisites

Make sure you have the following installed:

| Tool | Version | Check |
|---|---|---|
| Node.js | 20+ | `node -v` |
| PostgreSQL | 14+ | `psql -V` |
| npm | Included with Node.js | `npm -v` |

### 1. Clone the Repository

```bash
git clone https://github.com/Shashuvo/PH-Healthcare-Backend.git

cd PH-Healthcare-Backend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create your environment file:

```bash
cp .env.example .env
```

Configure your PostgreSQL connection and authentication settings in `.env`.

Example database configuration:

```env
DATABASE_URL="postgresql://YOUR_USERNAME:YOUR_PASSWORD@localhost:5432/ph_healthcare?schema=public"
```

The project uses the following environment variables:

| Variable | Description |
|---|---|
| `NODE_ENV` | Application environment |
| `PORT` | Server listening port |
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_ACCESS_SECRET` | Access token signing secret |
| `JWT_REFRESH_SECRET` | Refresh token signing secret |
| `JWT_ACCESS_EXPIRES_IN` | Access token expiration |
| `JWT_REFRESH_EXPIRES_IN` | Refresh token expiration |
| `BCRYPT_SALT_ROUNDS` | Configured password-hashing setting; currently not used by the hashing implementation |
| `BACKEND_URL` | Backend URL; currently not used |
| `FRONTEND_URL` | Frontend origin allowed by CORS |

**Important:** Replace the placeholder JWT secrets before deployment. Generate secure secrets with:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 4. Generate Prisma Client

```bash
npx prisma generate
```

This generates the Prisma Client inside:

```text
src/generated/prisma/
```

The generated directory is git-ignored, so this step is required after cloning the repository.

Run the command again whenever you modify the Prisma schema.

### 5. Run Database Migrations

```bash
npx prisma migrate dev
```

This applies the existing database migrations and creates the required tables.

### 6. Start the Development Server

```bash
npm run dev
```

The backend runs at:

```text
http://localhost:5000
```

You should see a successful database connection followed by a message indicating that the server is running.

### 7. Verify the Server

Send a GET request to:

```http
GET http://localhost:5000/
```

Expected response:

```json
{
  "success": true,
  "message": "Welcome to PH Healthcare System Backend"
}
```

---

## 📡 API Endpoints

**Base URL:** `http://localhost:5000`

API prefix: `/api/v1`

### 🔐 Authentication

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| `POST` | `/api/v1/auth/register` | Public | Register a new patient |
| `POST` | `/api/v1/auth/login` | Public | Authenticate a patient |
| `GET` | `/api/v1/auth/me` | Required | Retrieve the authenticated user's profile |
| `POST` | `/api/v1/auth/refresh-token` | Refresh token cookie | Request new authentication tokens |

### 🩺 Health Check

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| `GET` | `/` | Public | Check whether the server is running |

### Request Examples

**Patient Registration**

```http
POST /api/v1/auth/register
Content-Type: application/json
```

```json
{
  "name": "Test Patient",
  "email": "patient@example.com",
  "password": "password123"
}
```

**Patient Login**

```http
POST /api/v1/auth/login
Content-Type: application/json
```

```json
{
  "email": "patient@example.com",
  "password": "password123"
}
```

**Get Authenticated Profile**

```http
GET /api/v1/auth/me
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### Standard API Response

Responses generated through the shared response utility follow this structure:

```json
{
  "success": true,
  "statusCode": 200,
  "message": "Request successful",
  "data": {}
}
```

---

## 🔒 Security & Architecture

### JWT Authentication

The system uses JSON Web Tokens for authentication.

- Access tokens authenticate protected API requests.
- Refresh tokens are used to request new tokens.
- Authentication middleware verifies JWT signatures.
- Role-based checks restrict access according to the roles allowed by a route.
- The authenticated user is checked against the database.

### Authorization Header

For authenticated requests, send the access token using:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

The authentication middleware also accepts a raw token without the `Bearer` prefix.

**Important:** Registration and login return tokens in the JSON response body as well as setting cookies. For the current implementation, use the tokens returned in the response body. The cookie configuration may cause modern browsers to reject the cookies because `SameSite=None` is configured with `Secure=false`.

### Modular Backend Architecture

The project separates routing, controllers, services, and interfaces to keep business logic organized and make future modules easier to maintain.

---

## 🗄️ Database Schema (Overview)

The project uses PostgreSQL with Prisma ORM.

The Prisma schema is divided into multiple files under `prisma/schema/`.

### Current Models

| Model | Description |
|---|---|
| `User` | Stores user account information and authentication-related data |
| `Patient` | Stores patient-specific information associated with a user |

### Relationships

- A `User` can have at most one associated `Patient`.
- The relationship between `User` and `Patient` is one-to-one.
- Patient registration creates both records through a nested Prisma operation.
- Both models include `isDeleted` and `deletedAt` fields for a planned soft-deletion approach.

**Current limitation:** Soft deletion is not implemented yet, and there is no account deletion endpoint.

### Enums

The schema currently defines:

- `Role`
- `UserStatus`
- `Gender`

---

## 🔄 Current User Workflows

### Patient Registration

```text
Patient
   │
   ▼
Submit Registration Details
   │
   ▼
Auth Route
   │
   ▼
Auth Controller
   │
   ▼
Auth Service
   │
   ▼
Create User + Patient Records
   │
   ▼
Return Authentication Tokens
```

### Patient Login

```text
Patient
   │
   ▼
Submit Email & Password
   │
   ▼
Auth Controller
   │
   ▼
Auth Service
   │
   ▼
Verify Credentials
   │
   ▼
Generate JWT Tokens
   │
   ▼
Return Authentication Response
```

### Protected Profile Access

```text
Client Request
   │
   ▼
Authorization Header / Cookie
   │
   ▼
JWT Verification
   │
   ▼
Role Authorization
   │
   ▼
Database User Verification
   │
   ▼
Return Authenticated Profile
```

---

## ⚠️ Known Limitations

This repository is an early development build. Keep the following limitations in mind:

- Authentication is currently the only implemented feature module.
- Registration creates patient accounts only.
- Doctor, admin, and super-admin management modules are not implemented.
- Appointment booking, scheduling, and payment functionality are planned.
- Request validation has not been implemented.
- The global error handler currently returns HTTP 500 for errors, even when it determines another status code internally.
- `BCRYPT_SALT_ROUNDS` is not yet connected to password hashing; the current implementation uses a hardcoded value of `8`.
- Environment variables are not validated at application startup.
- Automated tests are not implemented yet.

These limitations describe the current codebase and should not be interpreted as setup problems.

---

## 📜 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server with automatic reload |
| `npm run build` | Type-check and compile the TypeScript project |
| `npm run start` | Start the application without development watch mode |

### Prisma Commands

| Command | Description |
|---|---|
| `npx prisma generate` | Generate Prisma Client |
| `npx prisma migrate dev` | Create and apply database migrations |
| `npx prisma studio` | Open Prisma Studio at `http://localhost:5555` |

**Note:** The current `npm run start` script runs the TypeScript source through `tsx`. The emitted build output is not directly runnable with Node's native ESM loader because of the project's extensionless relative imports.

---

## 🧑‍💻 Author

**MD. Shahariat Hossen**

GitHub: [@Shashuvo](https://github.com/Shashuvo)

---

## 📄 License

No license has currently been specified for this repository.