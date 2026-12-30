# Twitter-Clone-Project

A full stack Twitter clone built for learning.

## Tech stack

- **Frontend:** React, Vite, Redux Toolkit, React Router, Tailwind CSS, Axios
- **Backend:** Node.js, Express, MongoDB, Mongoose, JWT, bcrypt, Multer, Cloudinary

## Features

- Signup, login and logout with JWT cookies
- Create, edit and delete tweets, with image upload
- Like and unlike tweets
- Follow and unfollow users
- User profile with editable details and avatar

## Folder structure

- `03TwitterProjectBackend` - REST API (`/api/v2`)
- `03TwitterProjectFrontend` - React app

## Setup

You need Node.js 20.19+, MongoDB and a Cloudinary account.

```bash
git clone https://github.com/HiteshChoudhary4554/Twitter-Clone-Project.git
cd Twitter-Clone-Project
```

Create `03TwitterProjectBackend/.env`:

```env
PORT=8000
MONGODB_URL=mongodb://localhost:27017
FRONTEND_URL=http://localhost:5173
ACCESS_TOKEN_PRIVATE_KEY=your_long_random_secret
ACCESS_TOKEN_LIMIT=1d
REFRESH_TOKEN_PRIVATE_KEY=another_long_random_secret
REFRESH_TOKEN_LIMIT=10d
CLOUDINARY_KEY=your_cloud_name
API_KEY=your_api_key
API_SECRET=your_api_secret
```

Create `03TwitterProjectFrontend/.env`:

```env
VITE_SERVER=http://localhost:8000/api/v2
```

Start the backend:

```bash
cd 03TwitterProjectBackend
npm install
npm run dev
```

In a second terminal, from the root folder, start the frontend:

```bash
cd 03TwitterProjectFrontend
npm install
npm run dev
```

## Live Demo

🔗 [View live project](https://twitter-clone-project-nine.vercel.app/)

Open http://localhost:5173
