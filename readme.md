# Portfolio & Blog Website 📚

This project is a Personal Portfolio & Blog Website built using Next.js. It provides a platform to showcase your portfolio, blog posts, and manage them through an authenticated dashboard. The website allows users to explore various pages like home, projects, blogs, and contact, while also offering an admin panel for managing content such as blog posts, projects, and messages

[![Live Demo](https://img.shields.io/badge/Live_Demo-Available-green)](https://humayun-portfolio-and-blog-website.vercel.app)

Live :

```
https://humayun-portfolio-and-blog-website.vercel.app
```
```
NODE_ENV=development
PORT=8080
# DATABASE_URL=mongodb+srv://portfolio1:NaL8uFK4V4xDaa24@cluster0.uij78.mongodb.net/my-portfolio?retryWrites=true&w=majori                  ty&appName=Cluster0
DATABASE_URL=mongodb+srv://portfolio1:NaL8uFK4V4xDaa24@juyel.zm7wayi.mongodb.net/?retr              yWrites=true&w=majority&appName=JUYEL
EMAIL="mdhumayunkabirbd333@gmail.com"
APP_PASS="ziukjcapqrfnvkza"


BCRYPT_SALT_ROUNDS=12
JWT_ACCESS_SECRET=f47e8d5c3b9a2e6d0a1c8d3e4f5b7a6c9d2b1e0f3a4e7d6
JWT_REFRESH_SECRET=c4e9a7d6f2b5a8c3d1e0b6a2f3d9e7f5b8a6c0d4e2f1c3a7
JWT_ACCESS_EXPIRES_IN=1d
JWT_REFRESH_EXPIRES_IN=365d

STORE_ID=humay679766906f0c4
STORE_PASS=humay679766906f0c4@ssl
```

# 🔹 Features

## 1️⃣ Public Pages (Accessible to All Users)

### Home Page (/):

- Displays an introduction with your name, bio, and
- profile picture.
- Showcases your skills using icons or skill bars.
- Highlights featured projects, either static or fetched from an API.
- Provides a resume download button.

### Projects Page (/projects):

- Lists all your projects with images, descriptions, and links.
- Clicking on a project opens a detailed page (/projects/[id]).

### Blog Page (/blog):

- Displays a list of blog posts fetched from an API or JSON file.
- Clicking on a blog opens a detailed blog page (/blog/[id]).
### Contact Page (/contact):

- Contains a contact form where users can send messages (name, email, and message).
- Messages are saved in local storage or a database

## 2️⃣ Dashboard (Only for Logged-in Users)
### Login (/dashboard):

- Uses Next Auth for social login.
- Only authenticated users can access the dashboard.
### Blog Management (/dashboard/blogs):

- Allows users to create, read, edit, or delete blog posts.
- Form with fields like title, content, image, and category.
### Project Management (/dashboard/projects):

- Allows users to perform CRUD (Create, Read, Update, Delete) operations on projects.
- Upload project image, title, live link, descriptions, etc.
### Message Management (/dashboard/messages):

- Displays all the messages submitted from the contact form.

## Tech Stack 💻

#  Project Setup Guide

![Project Stack](https://img.shields.io/badge/Full_Stack-Project-blueviolet)

## Technology Stack 🔧



**Backend**  
![TypeScript](https://img.shields.io/badge/TypeScript-blue)
![Node.js](https://img.shields.io/badge/Node.js-green)
![Express](https://img.shields.io/badge/Express-lightgrey)
![MongoDB](https://img.shields.io/badge/MongoDB-green)



## Development Setup 🛠️

### Frontend Setup

## Installation 🛠️

1. Clone repository

```
Clone Repository : https://github.com/HumayunKabirSobuj/humayun-portfolio-and-blog-website-server.git
```

2. cd humayun-portfolio-and-blog-website-server


```
npm install
```

1. Create .env file

```
VITE_API_LINk : <provide your api link here>
NODE_ENV=<provide your NODE_ENV  here>
PORT=<provide your api port here>
DATABASE_URL=<provide your DATABASE_URL here>

```

4. Run Project

```
npm run start:dev
```

Developed with ❤️ by [Md. Humayun Kabir Sobuj]

Contact: devhumayun@gmail.com
