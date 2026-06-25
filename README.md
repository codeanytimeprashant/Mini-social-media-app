# Mini Social Media App

A full-stack social media application built using **Node.js**, **Express.js**, **MongoDB**, and **EJS**. This project was developed to strengthen my understanding of backend development concepts such as authentication, database relationships, CRUD operations, and file uploads.

## Features

* User Registration and Login
* Secure Authentication using JWT
* Password Hashing with bcrypt
* Cookie-Based Authentication
* Create New Posts
* Edit Existing Posts
* Like and Unlike Posts
* Upload Profile Picture using Multer
* Protected Routes
* MongoDB Relationships using Mongoose
* Dynamic Server-Side Rendering with EJS

## Tech Stack

### Backend

* Node.js
* Express.js

### Database

* MongoDB
* Mongoose

### Frontend

* EJS
* HTML
* CSS

### Authentication & Security

* JSON Web Token (JWT)
* bcrypt
* cookie-parser

### File Upload

* Multer

## Project Structure

```text
Mini-social-media-app
│
├── config/
│   └── multerconfig.js
│
├── models/
│   ├── post.js
│   └── user.js
│
├── public/
│   └── images/
│       └── uploads/
│
├── views/
│   ├── index.ejs
│   ├── login.ejs
│   ├── profile.ejs
│   ├── profileupload.ejs
│   └── edit.ejs
│
├── app.js
├── package.json
├── package-lock.json
├── README.md
└── .gitignore
```

## Application Workflow

* Users can register and log in securely.
* Passwords are hashed before being stored in MongoDB.
* JWT tokens are generated after successful login and stored in cookies.
* Authenticated users can create posts.
* Users can edit their own posts.
* Posts can be liked and unliked.
* Users can upload and update their profile picture.
* User-post relationships are managed using MongoDB references and Mongoose's `populate()` method.

## Concepts Practiced

This project helped me learn and practice:

* Express.js Routing
* RESTful APIs
* Middleware
* JWT Authentication
* Password Hashing
* CRUD Operations
* MongoDB Relationships
* Mongoose Populate
* File Uploads with Multer
* Cookie Handling
* Server-Side Rendering with EJS
* Git & GitHub Workflow

## Future Improvements

* Delete Posts
* Comments System
* Follow / Unfollow Users
* Search Users
* User Profiles
* Responsive UI
* Cloud Deployment


GitHub: https://github.com/codeanytimeprashant
