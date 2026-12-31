# BlogSpot

<div align="center">

**A full-stack blogging platform for publishing and discovering content.**

[![React](https://img.shields.io/badge/React-19-20232A?logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite)](https://vite.dev/)
[![Express](https://img.shields.io/badge/Express-5-000000?logo=express)](https://expressjs.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)

[Live repository](https://github.com/pavn005/BlogSpot)

</div>

## Overview

BlogSpot is a full-stack blog application that allows users to register, sign in, create posts, browse articles by category, upload images, edit their own posts, and delete their own posts. The frontend is built with React and Vite, while the backend exposes a REST-style API with Express and stores data in MySQL.

## Features

### Authentication

- User registration with username, email, and password
- Password hashing with bcrypt
- Login using a username and password
- JWT authentication stored in an HTTP-only `access_token` cookie
- Persistent frontend login state through local storage
- Logout endpoint that clears the authentication cookie
- Post update and delete authorization restricted to the post owner

### Posts

- Create and publish posts
- Edit existing posts
- Delete owned posts
- View all posts on the home page
- Filter posts by category
- Open a complete post detail page
- Display posts from the same category in a related-post menu
- Rich-text post content with React Quill
- Image uploads with Multer
- Relative post date display with Moment.js

### Supported Categories

- Art
- Science
- Technology
- Cinema
- Design
- Food

## Technology Stack

| Area | Technology | Purpose |
|---|---|---|
| Frontend | React 19 | Component-based user interface |
| Routing | React Router 7 | Client-side route and navigation management |
| Build tool | Vite 6 | Development server and production bundling |
| Styling | SCSS and CSS | Application layout and custom styling |
| HTTP client | Axios | Communication with the Express API |
| Rich-text editor | React Quill | Post title and content editing |
| Dates | Moment.js | Relative and formatted date display |
| Backend | Node.js and Express 5 | REST API and middleware |
| Database | MySQL with mysql2 | Persistent users and post storage |
| Authentication | JSON Web Token | Stateless signed authentication tokens |
| Password security | bcryptjs | Password hashing and verification |
| File uploads | Multer | Image upload handling |
| Cookies | cookie-parser | Reading the HTTP-only auth cookie |
| Cross-origin requests | CORS | Allowing frontend-to-backend communication |

## Architecture

```mermaid
flowchart LR
    Browser["Browser"]
    subgraph Client["React Client :5173"]
        Router["React Router"]
        Pages["Pages and Components"]
        Auth["AuthContext"]
    end
    subgraph Server["Express API :5000"]
        Routes["API Routes"]
        Controllers["Controllers"]
        JWT["JWT and Cookie Middleware"]
        Upload["Multer Upload Handler"]
    end
    subgraph Data["MySQL"]
        Users[("users")]
        Posts[("posts")]
    end
    Files[("client/public/uploads")]

    Browser --> Router
    Router --> Pages
    Pages --> Auth
    Pages -->|"Axios HTTP requests"| Routes
    Routes --> JWT
    Routes --> Controllers
    Routes --> Upload
    Controllers --> Users
    Controllers --> Posts
    Upload --> Files
    Files -->|"Image filename"| Pages
```

### Request Flow

1. A React page sends an Axios request to an Express route under `/api`.
2. Public routes return or modify content where allowed.
3. Protected routes read `access_token` from the HTTP-only cookie.
4. Express verifies the JWT and extracts the authenticated user ID.
5. Controllers use parameterized MySQL queries to access `users` or `posts`.
6. Multer stores uploaded image files in `client/public/uploads`.
7. The API returns JSON; React updates component state and renders the result.

## Project Structure

```text
BlogSpot/
├── client/
│   ├── public/
│   │   ├── uploads/             # Files uploaded with Multer
│   │   └── vite.svg
│   ├── src/
│   │   ├── components/
│   │   │   ├── Footer.jsx       # Shared footer
│   │   │   ├── Menu.jsx         # Related post sidebar
│   │   │   └── Navbar.jsx       # Navigation and auth controls
│   │   ├── context/
│   │   │   └── AuthContext.jsx  # Current user and login/logout state
│   │   ├── img/                 # Edit, delete, and logo assets
│   │   ├── pages/
│   │   │   ├── Home.jsx         # Post list and category filtering
│   │   │   ├── Login.jsx        # Login form
│   │   │   ├── Register.jsx     # Registration form
│   │   │   ├── Single.jsx       # Individual post and actions
│   │   │   └── Write.jsx        # Create and edit post editor
│   │   ├── App.jsx              # Application routes and layout
│   │   ├── main.jsx             # React entry point
│   │   ├── style.scss           # Main application styles
│   │   └── index.css
│   ├── package.json
│   └── vite.config.js
├── server/
│   ├── controllers/
│   │   ├── auth.js              # Register, login, and logout
│   │   ├── post.js              # Post CRUD operations
│   │   └── users.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── posts.js
│   │   └── users.js
│   ├── db.js                    # MySQL connection
│   ├── index.js                 # Express server entry point
│   └── package.json
└── README.md
```

## Prerequisites

- Node.js 18 or newer
- npm
- MySQL 8 or another compatible MySQL server
- A modern web browser

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/pavn005/BlogSpot.git
cd BlogSpot
```

### 2. Install frontend dependencies

```bash
cd client
npm install
```

### 3. Install backend dependencies

```bash
cd ../server
npm install
```

## Database Setup

Create the database and tables before starting the backend.

```sql
CREATE DATABASE blogdb;
USE blogdb;

CREATE TABLE users (
  id INT UNSIGNED NOT NULL AUTO_INCREMENT,
  username VARCHAR(255) NOT NULL UNIQUE,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  img VARCHAR(255),
  PRIMARY KEY (id)
);

CREATE TABLE posts (
  id INT UNSIGNED NOT NULL AUTO_INCREMENT,
  title VARCHAR(255) NOT NULL,
  `desc` LONGTEXT NOT NULL,
  img VARCHAR(255),
  cat VARCHAR(50),
  `date` DATETIME,
  uid INT UNSIGNED NOT NULL,
  PRIMARY KEY (id),
  CONSTRAINT fk_posts_users
    FOREIGN KEY (uid) REFERENCES users(id)
    ON DELETE CASCADE
);
```

### Database Configuration

Update `server/db.js` with credentials for your local MySQL instance:

```js
import mysql from "mysql2";

export const db = mysql.createConnection({
  host: "localhost",
  user: "root",
  password: "your-mysql-password",
  database: "blogdb"
});
```

The current project contains local configuration values in source control. Move database credentials and JWT secrets to environment variables before deploying or sharing the project.

## Running the Application

Open two terminals.

### Terminal 1: Start the backend

```bash
cd server
npm start
```

The Express server listens on `http://localhost:5000`.

### Terminal 2: Start the frontend

```bash
cd client
npm run dev
```

Open `http://localhost:5173` in a browser.

## Frontend Routes

| Route | Page | Description |
|---|---|---|
| `/` | Home | Lists posts, optionally filtered by category |
| `/login` | Login | Signs in an existing user |
| `/register` | Register | Creates a new user |
| `/write` | Write | Creates a new post |
| `/write?edit=:id` | Write | Opens the editor with an existing post |
| `/post/:id` | Single | Displays a single post |

## API Reference

Base URL:

```text
http://localhost:5000
```

### Authentication

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| `POST` | `/api/auth/register` | Register a user | No |
| `POST` | `/api/auth/login` | Authenticate and set `access_token` | No |
| `POST` | `/api/auth/logout` | Clear `access_token` | No |

Registration and login request bodies:

```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "secure-password"
}
```

Login requires `username` and `password`.

### Posts

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| `GET` | `/api/posts` | Get all posts | No |
| `GET` | `/api/posts?cat=tech` | Get posts in a category | No |
| `GET` | `/api/posts/:id` | Get one post joined with its author | No |
| `POST` | `/api/posts` | Create a post | Yes |
| `PUT` | `/api/posts/:id` | Update an owned post | Yes |
| `DELETE` | `/api/posts/:id` | Delete an owned post | Yes |

Post request body:

```json
{
  "title": "Getting Started with React",
  "desc": "<p>Post content in HTML format</p>",
  "cat": "tech",
  "img": "uploaded-image-name.jpg",
  "date": "2026-12-31 10:00:00"
}
```

Only a logged-in post owner can update or delete a post.

### Image Upload

| Method | Endpoint | Body | Authentication |
|---|---|---|---|
| `POST` | `/api/upload` | `multipart/form-data` with a `file` field | Yes |

Successful uploads return the generated filename as a JSON string. Files are stored under `client/public/uploads`.

## Database Schema

### `users`

| Column | Type | Purpose |
|---|---|---|
| `id` | `INT UNSIGNED` | Primary key |
| `username` | `VARCHAR(255)` | Unique username |
| `email` | `VARCHAR(255)` | Unique email address |
| `password` | `VARCHAR(255)` | bcrypt password hash |
| `img` | `VARCHAR(255)` | Optional profile image |

### `posts`

| Column | Type | Purpose |
|---|---|---|
| `id` | `INT UNSIGNED` | Primary key |
| `title` | `VARCHAR(255)` | Post title |
| `desc` | `LONGTEXT` | Rich-text HTML content |
| `img` | `VARCHAR(255)` | Uploaded image filename |
| `cat` | `VARCHAR(50)` | Post category |
| `date` | `DATETIME` | Post publication date |
| `uid` | `INT UNSIGNED` | Author foreign key |

## Available Scripts

### Frontend

Run these commands from `client/`:

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create an optimized production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

### Backend

Run this command from `server/`:

| Command | Description |
|---|---|
| `npm start` | Start the Express server with Nodemon |

## Configuration Notes

- The frontend currently calls `http://localhost:5000` directly.
- The backend allows requests from `http://localhost:5173`.
- CORS is configured with credentials enabled.
- The JWT signing key and database credentials are currently stored directly in source files.
- Uploaded files are stored in the repository's `client/public/uploads` directory.
- The upload filename combines the current timestamp with the original filename.
- Authentication uses an HTTP-only cookie, while the frontend also stores the user object in local storage.

## Troubleshooting

### Cannot connect to MySQL

- Confirm MySQL is running.
- Verify the host, username, password, and database name in `server/db.js`.
- Confirm the `blogdb`, `users`, and `posts` objects exist.

### Port already in use

- Stop the process using port `5000` for the API or `5173` for Vite.
- Update the frontend API URLs and backend CORS origin if changing ports.

### Login cookie is not sent

- Confirm the frontend Axios requests include `withCredentials: true`.
- Keep the frontend origin at `http://localhost:5173` unless CORS is updated.
- Confirm cookies are enabled in the browser.

### Image uploads fail

- Confirm `client/public/uploads` exists and is writable.
- Confirm the request uses `multipart/form-data` and a field named `file`.
- Confirm the backend server is started from the `server` directory.

## Security and Deployment Recommendations

Before a production deployment:

- Move database credentials and JWT secrets into environment variables.
- Use a strong, unique JWT signing key.
- Add server-side validation for users and post content.
- Configure production CORS and cookie settings.
- Set `secure: true` for HTTPS cookies and an appropriate `sameSite` policy.
- Use persistent object storage for uploaded images rather than repository files.
- Add rate limiting for login and registration endpoints.
- Sanitize rendered rich-text content or restrict allowed HTML.
- Add automated tests for authentication and post authorization.
- Add a database migration or initialization process.

## Known Project Limitations

- The frontend and backend currently use fixed `localhost` URLs.
- There is no environment-variable configuration included.
- The project has no license file.
- Automated test coverage is not included.
- The post date field should be handled consistently between frontend and backend.
- The UI does not currently include a confirmed draft-save workflow for the "Save as a draft" button.

## Contributing

1. Fork the repository.
2. Create a feature branch:

```bash
git checkout -b feature/your-feature
```

3. Make and test your changes.
4. Commit and push the branch:

```bash
git add .
git commit -m "Add your feature"
git push origin feature/your-feature
```

5. Open a pull request against `main`.
