# Mini Social Media App

A full-stack social media application built using **Node.js**, **Express.js**, **MongoDB**, and **EJS**. The application allows users to register, authenticate securely using JWT, create posts, and manage their profile.

## Features

* User Registration
* User Login Authentication
* Password Hashing using bcrypt
* JWT-Based Authentication
* Protected Routes
* Create Posts
* User-Post Relationship using MongoDB References
* Dynamic UI with EJS Templates
* Cookie-Based Session Handling
* Logout Functionality

## Tech Stack

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Authentication & Security

* JWT (JSON Web Token)
* bcrypt
* cookie-parser

### Frontend

* EJS

## Project Structure

```bash
Mini_Project
│
├── models
│   ├── user.js
│   └── post.js
│
├── views
│   ├── index.ejs
│   ├── login.ejs
│   └── profile.ejs
│
├── app.js
├── package.json
├── package-lock.json
└── .gitignore
```

## Database Schema

### User Schema

```javascript
{
    username: String,
    name: String,
    age: Number,
    email: String,
    password: String,
    posts: [ObjectId]
}
```

### Post Schema

```javascript
{
    user: ObjectId,
    content: String,
    date: Date,
    likes: [ObjectId]
}
```

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd Mini-social-media-app
```

### Install Dependencies

```bash
npm install
```

### Start MongoDB

Ensure MongoDB is running locally on:

```bash
mongodb://127.0.0.1:27017/miniproject
```

### Run Application

```bash
node app.js
```

Server runs on:

```bash
http://localhost:3000
```

## Authentication Flow

1. User registers an account.
2. Password is hashed using bcrypt.
3. JWT token is generated after successful login.
4. Token is stored in cookies.
5. Protected routes verify JWT before granting access.

## Learning Outcomes

Through this project, I learned:

* RESTful Routing
* JWT Authentication
* Password Hashing with bcrypt
* MongoDB Relationships
* Mongoose Populate
* Cookie Management
* Server-Side Rendering using EJS
* Express Middleware
* CRUD Operations

## Future Improvements

* Like Posts
* Edit Posts
* Delete Posts
* Comments System
* User Profile Pictures
* Follow/Unfollow Users
* News Feed
* Cloud Deployment
* Responsive UI Design

## Author

**Prashant Padwal**

B.Tech Computer Science Engineering
Jaypee University of Information Technology (JUIT)

GitHub: https://github.com/codeanytimeprashant
