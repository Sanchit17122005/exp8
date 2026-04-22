# JWT Authentication API

A REST API built with Node.js and Express implementing JWT (JSON Web Token) authentication.

## Setup

1. Install dependencies:
   npm install

2. Start the server:
   node index.js

Server runs on http://localhost:3001

## Features

- User login with username and password
- JWT token generation on successful login
- Protected routes using JWT verification
- Token expires in 1 hour

## API Endpoints

### Login
POST /api/login

Body:
{
  "username": "admin",
  "password": "1234"
}

Response:
{
  "token": "your_jwt_token_here"
}

### Protected Route
GET /api/protected

Headers:
Authorization: Bearer your_jwt_token_here

Response:
{
  "message": "Welcome admin",
  "user": { "id": 1, "username": "admin" }
}

## How It Works

1. User sends username and password to /api/login
2. Server verifies credentials and returns a JWT token
3. User includes the token in the Authorization header for protected routes
4. Server verifies the token and grants or denies access

## Tech Stack

- Node.js
- Express
- jsonwebtoken
- CORS
