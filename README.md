# Mini Social Media App

A simple full-stack social media application built with **Node.js**, **Express.js**, **MongoDB**, and **EJS**. The project demonstrates user authentication, post management, profile customization, and basic social interactions while following backend development fundamentals.

## Features

* Secure user registration and login
* JWT-based authentication
* Password hashing using bcrypt
* Create and manage posts
* Edit posts
* Like and unlike posts
* Upload profile pictures using Multer
* User profile management
* MongoDB document relationships using Mongoose
* Protected routes using authentication middleware

## Tech Stack

**Backend**

* Node.js
* Express.js

**Database**

* MongoDB
* Mongoose

**Frontend**

* EJS
* HTML
* CSS

**Authentication & Security**

* JWT (JSON Web Token)
* bcrypt
* cookie-parser

**File Upload**

* Multer

## Project Structure

```text
Mini-social-media-app
│
├── config
├── models
├── public
├── views
├── app.js
├── package.json
└── .gitignore
```

## How It Works

* Users register with their personal details.
* Passwords are securely hashed before being stored.
* After login, a JWT token is generated and stored in cookies.
* Authenticated users can create, edit, like, and unlike posts.
* Users can upload a profile picture.
* User-post relationships are managed using MongoDB references and Mongoose's `populate()` method.

## What I Learned

This project helped me understand:

* Authentication using JWT
* Password encryption with bcrypt
* Express routing and middleware
* MongoDB relationships
* Mongoose `populate()`
* CRUD operations
* File uploads with Multer
* Cookie-based authentication
* Server-side rendering with EJS
* Git and GitHub workflow

## Future Enhancements

* Delete posts
* Comments on posts
* Follow/Unfollow users
* News feed
* Search users
* Responsive UI
* Cloud deployment

## Repository

GitHub: https://github.com/codeanytimeprashant/Mini-social-media-app


