# URL Shortener (MERN Stack)

A full-stack URL shortener application built using the MERN stack (MongoDB, Express, React, Node.js). This application allows users to generate short URLs, create QR codes, and handle redirections efficiently.

## Live Demo

https://mern-url-shortener-kappa.vercel.app/

## Features

- Shortens long URLs into compact, shareable links  
- Generates QR codes for each shortened URL  
- Redirects users to original URLs using unique short codes  
- RESTful API for URL creation and retrieval  
- Persistent storage using MongoDB  
- Responsive UI built with React  
- Input validation and error handling  
- Scalable backend architecture  

## Tech Stack

Frontend:
- React.js  
- Axios  
- Tailwind CSS

Backend:
- Node.js  
- Express.js  

Database:
- MongoDB (Mongoose)

Deployment:
- Vercel (Frontend)  
- Render (Backend)

## Project Structure

```
MERN-URL-shortener/
│
├── frontend/
│   ├── src/
│   └── public/
│
├── backend/
│   ├── models/
│   ├── routes/
│   └── server.js
│
└── README.md
```

## Installation and Setup

1. Clone the repository

git clone https://github.com/kpriya213/MERN-URL-Shortener.git  
cd MERN-URL-Shortener 

2. Setup Backend

cd server  
npm install  

Create a .env file in the server folder:

PORT=5000  
MONGO_URI=your_mongodb_connection_string  
BASE_URL=http://localhost:5000  
FRONTEND_URL=http://localhost:5173

Run backend:

npm start  

3. Setup Frontend

cd client  
npm install  
npm start  

## Environment Variables

Backend:
PORT  
MONGO_URI  
BASE_URL
FRONTEND_URL

Frontend:
API base URL pointing to backend

## Deployment

Frontend deployed on Vercel  
Backend deployed on Render  
Database hosted on MongoDB Atlas  

## Future Improvements

- User authentication using JWT  
- Analytics dashboard for click tracking  
- Custom short URLs  
- Link expiration feature  
- Rate limiting and security improvements  
