# SecureDocs – Authentication and Authorization Lab

**Student:** Newvika Patel (N01736248)
**Course:** Modern Web Technologies
**Lab:** Authentication and Authorization in Web Applications

---

## Project Overview

SecureDocs is a secure web application that demonstrates authentication and authorization concepts using a full-stack architecture.
The system allows users to create accounts, log in securely, and manage private documents.

Only authenticated users can access protected routes, and each user can manage only their own documents.

---

## Technologies Used

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* Express-session
* bcrypt

### Frontend

* Angular

---

## Features

* User registration with secure password hashing
* Login authentication using bcrypt
* Session-based authentication using Express-session
* Protected routes for document management
* Document CRUD operations (Create, Read, Update, Delete)
* Authorization middleware for secure access control
* Document ownership verification
* Logout functionality
* Last visited document tracking using browser cookies

---

## Backend Architecture

The backend follows a modular architecture separating responsibilities into controllers, middleware, models, and routes.

```
securedocs-backend
│
├── config
│   db.js
│
├── controllers
│   authController.js
│   documentController.js
│
├── middleware
│   authMiddleware.js
│   authorizationMiddleware.js
│
├── models
│   User.js
│   Document.js
│
├── routes
│   authRoutes.js
│   documentRoutes.js
│
├── app.js
└── package.json
```

* **Controllers** contain the application logic.
* **Routes** define API endpoints.
* **Middleware** handles authentication and authorization checks.
* **Models** define MongoDB schemas for users and documents.

---

## Frontend Structure

```
securedocs-frontend
│
├── src
│   ├── app
│   │   ├── core
│   │   │   ├── services
│   │   │   │   document.service.ts
│   │   │   │   auth.service.ts
│   │   │   └── guards
│   │   │       auth.guard.ts
│   │   │
│   │   ├── pages
│   │   │   ├── login
│   │   │   ├── register
│   │   │   ├── documents
│   │   │   └── document-form
│   │   │
│   │   └── app.routes.ts
│   │
│   └── main.ts
```

---

## How to Run the Application

### Start Backend

Open terminal and run:

```
cd securedocs-backend
npm install
npm run dev
```

Backend runs at:

```
http://localhost:3000
```

---

### Start Frontend

Open another terminal and run:

```
cd securedocs-frontend
npm install
npm start
```

Frontend runs at:

```
http://localhost:4200
```

---

## Screenshots

Screenshots demonstrating system functionality are included in the **Screenshots** folder:

* User Registration
* Successful Login
* Session Cookie
* Protected Route Access
* Document Creation
* Document Retrieval
* Logout Operation

