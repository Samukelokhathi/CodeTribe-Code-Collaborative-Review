# 🤝 CodeTribe Code Collaborative Review

<img src="https://socialify.git.ci/Samukelokhathi/CodeTribe-Code-Collaborative-Review/image?language=1&owner=1&name=1&stargazers=1&theme=Light" alt="CodeTribe-Code-Collaborative-Review" width="640" height="320" />

A backend REST API for a collaborative code review platform built with Node.js, Express, TypeScript, and PostgreSQL.

The application provides user authentication, profile management, and project management functionality. Users can register as either a **Reviewer** or a **Submitter**, log in securely, manage their profiles, and create and retrieve projects.

This project was built to practice backend development, REST API design, authentication and authorization, database communication, and organizing a Node.js application using controllers, services, middleware, and models.

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/Samukelokhathi/CodeTribe-Code-Collaborative-Review.git
```

Navigate into the project:

```bash
cd CodeTribe-Code-Collaborative-Review
```

Install dependencies:

```bash
npm install
```

### Configure Environment Variables

Create a `.env` file in the root directory and add your PostgreSQL database credentials and JWT secret:

```env
PORT=3000

DB_USER=your_database_user
DB_HOST=localhost
DB_DATABASE=your_database_name
DB_PASSWORD=your_database_password
DB_PORT=5432

JWT_SECRET=your_jwt_secret
```

Make sure your PostgreSQL database is running and contains the tables required by the application.

### Start the Development Server

```bash
npm run dev
```

The API will be available at:

```text
http://localhost:3000
```

## ✨ Features

- 🔐 User registration and login
- 👥 Two user roles: Reviewer and Submitter
- 🔑 Secure password hashing using bcryptjs
- 🎟️ JWT-based authentication
- 🛡️ Protected API routes using authentication middleware
- 👤 Retrieve individual user profiles
- 📋 Retrieve all registered users
- ✏️ Update user profile information
- 🗑️ Delete user accounts
- 📁 Create new projects
- 📂 Retrieve all projects
- 🔒 Restrict profile updates and account deletion to the account owner
- 👥 Project membership management logic in the controller and service layers
- 🐘 PostgreSQL database integration
- 📦 Organized backend architecture using routes, controllers, services, and models

## 🛠️ Technologies Used

- Node.js
- Express.js
- TypeScript
- PostgreSQL
- `pg` – PostgreSQL database client
- JSON Web Token (JWT)
- bcryptjs – Password hashing
- dotenv – Environment variable management
- Nodemon – Automatic server restarting during development
- tsx – TypeScript execution

## 🔄 Application Flow

The application follows a layered backend architecture. Incoming requests are received by the Express server and directed to the appropriate routes. Routes connect requests to controllers, controllers delegate business logic to services, and services communicate with PostgreSQL through the database configuration.

```text
API Client
    |
    v
Express Server
    |
    v
Routes
    |
    v
Controllers
    |
    v
Services
    |
    v
Database Configuration
    |
    v
PostgreSQL
```

### Authentication Flow

1. A user submits their registration information.
2. The authentication controller validates the provided information.
3. The user service checks whether the email is already registered.
4. The password is hashed before being stored in the database.
5. The user logs in using their email and password.
6. The application verifies the password and generates a JWT.
7. The user sends the JWT with requests to protected endpoints.
8. Authentication middleware validates the token and loads the authenticated user.

### Project Management Flow

1. An authenticated user sends a request to create a project.
2. The project controller receives the project information.
3. The project service executes the database query.
4. PostgreSQL stores the project information.
5. The application returns the created project to the client.

## 🔗 API Endpoints

Base URL:

```text
http://localhost:3000
```

### Authentication Routes

These routes do not require an authentication token.

| Method | Endpoint             | Description             |
| ------ | -------------------- | ----------------------- |
| POST   | `/api/auth/register` | Register a new user     |
| POST   | `/api/auth/login`    | Log in an existing user |

**Registration request example:**

```json
{
  "name": "Samukelo",
  "email": "samukelo@example.com",
  "password": "password123",
  "role": "Reviewer"
}
```

Available roles:

```text
Reviewer
Submitter
```

**Login request example:**

```json
{
  "email": "samukelo@example.com",
  "password": "password123"
}
```

A successful login returns a JWT that must be used when accessing protected routes.

### User Routes

All user routes require a valid JWT.

| Method | Endpoint         | Description             |
| ------ | ---------------- | ----------------------- |
| GET    | `/api/users`     | Retrieve all users      |
| GET    | `/api/users/:id` | Retrieve a user by ID   |
| PUT    | `/api/users/:id` | Update a user's profile |
| DELETE | `/api/users/:id` | Delete a user's account |

### Project Routes

All project routes require a valid JWT.

| Method | Endpoint        | Description          |
| ------ | --------------- | -------------------- |
| POST   | `/api/projects` | Create a new project |
| GET    | `/api/projects` | Retrieve all projects |

**Create project request example:**

```json
{
  "name": "Collaborative Review Platform",
  "description": "A platform for managing collaborative code reviews."
}
```

### Authentication Header

For protected endpoints, include the JWT in the request headers:

```text
Authorization: Bearer YOUR_JWT_TOKEN
```

## 🧱 Backend Architecture

The application separates responsibilities into different layers to make the code easier to understand, maintain, and extend.

- **Server:** Initializes Express, configures middleware, mounts routes, and starts the application.
- **Routes:** Define API endpoints and connect them to the appropriate controllers.
- **Controllers:** Handle incoming requests, validate input, and return HTTP responses.
- **Middleware:** Protects routes by verifying JWT authentication tokens.
- **Services:** Handle business logic and database operations.
- **Models:** Define TypeScript interfaces and types used throughout the application.
- **Database Configuration:** Establishes the PostgreSQL connection using a connection pool.

## 📚 What I Learned

During this project I practiced:

- Building a REST API using Node.js and Express.
- Developing backend applications using TypeScript.
- Organizing backend code using a layered architecture.
- Creating API endpoints for authentication and user management.
- Implementing user registration and login.
- Hashing passwords securely using bcryptjs.
- Generating and verifying JSON Web Tokens.
- Protecting API routes using authentication middleware.
- Working with different user roles.
- Connecting a backend application to PostgreSQL.
- Writing database queries using the PostgreSQL `pg` package.
- Separating database operations into service files.
- Creating reusable controllers and route handlers.
- Defining reusable TypeScript interfaces and types.
- Handling HTTP status codes and API error responses.
- Using environment variables to manage sensitive configuration.
- Working with Git and GitHub to manage the project.

## 📁 Project Structure

```text
CodeTribe-Code-Collaborative-Review/
├── package.json
├── tsconfig.json
└── src/
    ├── server.ts
    ├── config/
    │   └── database.ts
    ├── controllers/
    │   ├── authController.ts
    │   ├── projectController.ts
    │   └── userController.ts
    ├── middleware/
    │   └── authMiddleware.ts
    ├── models/
    │   ├── express.d.ts
    │   ├── projects.types.ts
    │   └── user.types.ts
    ├── routes/
    │   ├── authRoutes.ts
    │   ├── projectRoutes.ts
    │   └── userRouter.ts
    └── services/
        ├── projectService.ts
        └── userService.ts
```

## 🔧 Run Application

Start the development server:

```bash
npm run dev
```

The server uses Nodemon and tsx to restart the application automatically when changes are detected during development.

## 🔗 Links

- 🔗 **GitHub Repository:** https://github.com/Samukelokhathi/CodeTribe-Code-Collaborative-Review
- 🔗 **Local API:** http://localhost:3000

---

**CodeTribe Code Collaborative Review** — A backend project focused on user authentication, project management, and collaborative development.
