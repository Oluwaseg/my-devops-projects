# Project 3 – MERN Todo Application on AWS EC2

## Overview

This project is a simple Todo application built using the MERN stack and deployed on an AWS EC2 instance.

The system consists of:

- MongoDB (Database)
- Express.js (Backend framework)
- Node.js (Runtime environment)
- React (Frontend UI using Vite)

The backend exposes REST API endpoints that allow creating, reading, and deleting todos. The frontend consumes these APIs and displays data in the browser.

---

## Architecture Flow

Client (React Vite) → Express API (Node.js) → MongoDB Atlas

---

## Tech Stack

- Node.js (v20.x used)
- Express.js
- MongoDB Atlas
- React (Vite)
- Axios
- AWS EC2 (Ubuntu 22.04)

---

## Project Setup Summary

### Backend Setup

- Initialized Node project using `npm init`
- Installed dependencies:
  - express
  - dotenv
  - mongoose
  - cors
- Created REST API routes:
  - GET /api/todos
  - POST /api/todos
  - DELETE /api/todos/:id
- Connected to MongoDB Atlas using environment variables

### Frontend Setup

- React project created using Vite (not CRA)
- Axios used for API communication
- Proxy configured for backend connection

---

## Screenshots / Images

### Dependencies Installation

![Backend Dependencies](images/backend-dependencies.png)

### MongoDB Connection Setup

![MongoDB Connection](images/mongodb-connnect.png)

### NPM Initialization

![NPM Init](images/npm-init.png)

### Node Version Check

![Node Version](images/node-version.png)

### Database Cluster Setup

![MongoDB Cluster](images/db-cluster.png)

### API Running Test

![API Running](images/tets-api-running.png)

### API Test Script

![API Test Script](images/test-script-for-api-demo.png)

### Frontend Todo Page

![Todo Page](images/todo-page.png)

---

## Errors Faced and Fixes

### 1. Cannot GET /api/todos

Problem:

- Route was not correctly hit or backend not returning JSON properly.

Fix:

- Ensured `app.use('/api', routes)` was correctly configured
- Verified routes file exports properly
- Restarted server after changes

---

### 2. EC2 Public URL SSL Error (ERR_SSL_PROTOCOL_ERROR)

Problem:

- Accessing backend using https instead of http

Fix:

- Used correct URL:
  http://<public-ip>:5000

---

### 3. Vite “Blocked request host not allowed”

Problem:

- React frontend blocked EC2 domain

Fix:

- Added EC2 public DNS to Vite config:

```js
server: {
  allowedHosts: ['ec2-xx-xx-xx.compute-1.amazonaws.com'];
}
```

---

### 4. MongoDB Connection Issues

Problem:

- Backend failed to connect to database

Fix:

- Corrected `.env` MongoDB URI
- Allowed IP access (0.0.0.0/0) in MongoDB Atlas

---

### 5. Node Version Warning (v18 deprecated)

Problem:

- Node 18 deprecated warning during setup

Fix:

- Upgraded to Node.js v20.x LTS

---

### 6. Swap File Error in Vim (.index.js.swp)

Problem:

- Previous crashed edit session detected

Fix:

- Removed swap file or recovered using vim recovery mode

---

## Key Learnings / Challenges

- Proper EC2 security group configuration is critical
- API debugging requires checking backend route mounting
- MongoDB Atlas IP whitelist must be configured correctly
- Vite requires host whitelisting when using remote servers
- Running frontend + backend separately needs careful port management
- Node version compatibility matters in deployment environments

---

## How to Run Project

### Backend

cd Todo
node index.js

### Frontend

cd client
npm install
npm run dev

---

## API Endpoints

- GET /api/todos → Get all todos
- POST /api/todos → Create todo
- DELETE /api/todos/:id → Delete todo

---

## Status

Project is fully functional and deployed on AWS EC2.
