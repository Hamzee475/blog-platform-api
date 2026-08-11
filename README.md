# Blog Platform API with JWT Authentication

A secure RESTful backend API built with **Node.js**, **Express**, and **MongoDB Atlas** for a blogging platform. This project includes user registration, password hashing, and JWT-based authentication to protect write operations. Created for Week 2 of the Live Pakistan Internship Program.

---

## 🚀 Tech Stack

- **Runtime Environment:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB Atlas (Cloud Database)
- **ODM:** Mongoose
- **Security:** JSON Web Tokens (jsonwebtoken) & Password Hashing (bcryptjs)
- **API Testing:** Postman

---

## 📌 Features & API Endpoints

### 🔓 Public Endpoints (No Authentication Required)
| Method | Endpoint | Description | Status Code |
| :--- | :--- | :--- | :--- |
| `POST` | `/register` | Register a new user with a hashed password | `201 Created` / `400 Bad Request` |
| `POST` | `/login` | Authenticate user and return a JWT token | `200 OK` / `401 Unauthorized` |
| `GET` | `/posts` | Retrieve all blog posts with author details | `200 OK` |
| `GET` | `/posts/:id` | Retrieve a single blog post by its ID | `200 OK` / `404 Not Found` |

### 🔒 Protected Endpoints (JWT Token Required via Bearer Header)
| Method | Endpoint | Description | Status Code |
| :--- | :--- | :--- | :--- |
| `POST` | `/posts` | Create a new blog post | `201 Created` / `401 Unauthorized` |
| `PUT` | `/posts/:id` | Update a post (Only allowed if you are the author) | `200 OK` / `403 Forbidden` / `404 Not Found` |
| `DELETE` | `/posts/:id` | Delete a post (Only allowed if you are the author) | `200 OK` / `403 Forbidden` / `404 Not Found` |

---

## 🛠️ Project Setup & Installation Instructions

### 1. Prerequisites
Ensure you have **Node.js** and **npm** installed on your system.

### 2. Clone the Repository
```bash
git clone [https://github.com/Hamzee475/blog-platform-api.git](https://github.com/Hamzee-475/blog-platform-api.git)
cd blog-platform-api