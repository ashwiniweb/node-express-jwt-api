
# Node.js Express JWT CRUD API

Ready-to-run Node.js + Express + MySQL JWT Authentication API.

## Features
- User Registration
- User Login
- JWT Authentication
- Protected Routes
- CRUD API
- MySQL Integration
- MVC Structure

## Tech Stack
- Node.js
- Express.js
- MySQL
- JWT
- Sequelize ORM

## Installation

```bash
npm install
```

## Setup Database

Create MySQL database:

```sql
CREATE DATABASE node_jwt_api;
```

## Configure Environment

Update `.env`

## Run Project

```bash
npm start
```

Server:

```
http://localhost:5000
```

## API Endpoints

### Auth
POST /api/auth/register
POST /api/auth/login

### Users
GET /api/users
POST /api/users
PUT /api/users/:id
DELETE /api/users/:id
