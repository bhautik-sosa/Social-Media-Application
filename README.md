# Social Media Application

A full-stack social media platform built with Node.js, Express, MongoDB for the backend, and React for the frontend. This application allows users to register, login, create posts, like and comment on posts, follow/unfollow users, and engage in real-time chat.

## 🏗️ Architecture Diagram

The application follows a client-server architecture with real-time capabilities:

```
┌─────────────────┐
│     User        │
└────────┬────────┘
         │
         v
┌─────────────────────────────────────┐
│         Frontend (React)            │
│  ┌────────────────────────────┐     │
│  │    Components              │     │
│  │  ┌──────────────────────┐  │     │
│  │  │  Auth, Posts, Chat   │  │     │
│  │  │      (Axios)         │  │     │
│  │  └──────────────────────┘  │     │
│  └────────────────────────────┘     │
└─────────────────────────────────────┘
         │
         v
┌─────────────────────────────────────┐
│       Backend (Express.js)          │
│  ┌────────────────────────────┐     │
│  │    API Controllers         │     │
│  │  ┌──────────────────────┐  │     │
│  │  │  Auth, Users, Posts  │  │     │
│  │  │  Chat, Messages      │  │     │
│  │  └──────────────────────┘  │     │
│  │  ┌──────────────────────┐  │     │
│  │  │  Middleware          │  │     │
│  │  │  (JWT, Passport)     │  │     │
│  │  └──────────────────────┘  │     │
│  └────────────────────────────┘     │
└─────────────────────────────────────┘
         │
         v
┌─────────────────────────────────────┐
│       Database & Real-time          │
│  ┌────────────────────────────┐     │
│  │    MongoDB (Mongoose)      │     │
│  │  ┌──────────────────────┐  │     │
│  │  │  Socket.io           │  │     │
│  │  │  (Real-time Chat)    │  │     │
│  │  └──────────────────────┘  │     │
│  └────────────────────────────┘     │
└─────────────────────────────────────┘
```

- **Frontend**: Handles user interface and interactions using React components.
- **Backend**: Manages business logic, authentication, and API endpoints with Express.js.
- **Database & Real-time**: Stores data in MongoDB and enables instant messaging via Socket.io.

## 📋 Features

- 🔐 **User Authentication**: Register and login with JWT-based authentication.
- 👤 **User Profiles**: View and edit user profiles, follow/unfollow other users.
- 📝 **Posts**: Create, view, like, comment, and delete posts.
- 📰 **News Feed**: Personalized feed based on followed users.
- 💬 **Real-time Chat**: Instant messaging with Socket.io.
- 🔍 **Find People**: Discover and connect with other users.
- 📱 **Responsive UI**: Built with React, Chakra UI, and Material UI for a modern interface.

## 🛠️ Tech Stack

### Backend
- **Node.js**: JavaScript runtime.
- **Express.js**: Web framework for Node.js.
- **MongoDB**: NoSQL database with Mongoose ODM.
- **Passport.js**: Authentication middleware.
- **JWT**: JSON Web Tokens for secure authentication.
- **Socket.io**: Real-time communication for chat.
- **bcryptjs**: Password hashing.
- **CORS**: Cross-origin resource sharing.

### Frontend
- **React**: JavaScript library for building user interfaces.
- **React Router**: Client-side routing.
- **Axios**: HTTP client for API requests.
- **Chakra UI & Material UI**: UI component libraries.
- **Socket.io-client**: Client for real-time chat.
- **React Toastify**: Notifications.

## 📋 Prerequisites

Before running this application, ensure you have the following installed:

- **Node.js** (version 14 or higher)
- **npm** or **yarn**
- **MongoDB** (local or cloud instance, e.g., MongoDB Atlas)

## 📦 Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/social-media-app.git
   cd social-media-app
   ```

2. **Install backend dependencies**:
   ```bash
   cd backend
   npm install
   ```

3. **Install frontend dependencies**:
   ```bash
   cd ../frontend
   npm install
   ```

4. **Set up environment variables**:
   Create a `.env` file in the `backend` directory with the following variables:
   ```
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/socialmedia
   JWT_SECRET=your_jwt_secret_key
   ```

   Replace `MONGODB_URI` with your MongoDB connection string if using a cloud service.

## 🚀 Running the Application

1. **Start the backend server**:
   ```bash
   cd backend
   npm run dev
   ```
   The server will run on `http://localhost:5000`.

2. **Start the frontend**:
   Open a new terminal and run:
   ```bash
   cd frontend
   npm start
   ```
   The app will be available at `http://localhost:3000`.

3. **Access the application**:
   - Open your browser and go to `http://localhost:3000`.
   - Register a new account or login with existing credentials.

## 🔗 API Endpoints

### Authentication
- `POST /api/users/register` - Register a new user
- `POST /api/users/login` - Login user

### Users
- `GET /api/users` - Get all users (authenticated)
- `GET /api/users/:userId` - Get user by ID
- `PUT /api/users/update/:userId` - Update user profile
- `PUT /api/users/follow` - Follow a user
- `PUT /api/users/unfollow` - Unfollow a user
- `GET /api/users/findpeople/:userId` - Find people to follow

### Posts
- `POST /api/post/:userId` - Create a new post
- `GET /api/post/feed/:userId` - Get news feed
- `PUT /api/post/like` - Like a post
- `PUT /api/post/unlike` - Unlike a post
- `PUT /api/post/comment` - Comment on a post
- `PUT /api/post/uncomment` - Remove comment
- `DELETE /api/post/:postId` - Delete a post

### Chat
- `POST /api/chat` - Access or create a chat
- `GET /api/chat` - Fetch user's chats

### Messages
- `GET /api/message/:chatId` - Get all messages in a chat
- `POST /api/message` - Send a message

## 📁 Project Structure

```
social-media-app/
├── backend/
│   ├── package.json
│   ├── src/
│   │   ├── server.js
│   │   ├── config/
│   │   │   ├── db.config.js
│   │   │   ├── env.config.js
│   │   │   └── passport.config.js
│   │   ├── Controllers/
│   │   │   ├── auth/
│   │   │   ├── chat/
│   │   │   ├── Posts/
│   │   │   └── users/
│   │   ├── middleware/
│   │   ├── Routes/
│   │   ├── Schema/
│   │   ├── utils/
│   │   └── validation/
│   └── ...
├── frontend/
│   ├── package.json
│   ├── src/
│   │   ├── index.js
│   │   ├── component/
│   │   ├── Context/
│   │   ├── Routing/
│   │   ├── utils/
│   │   └── ...
│   └── ...
└── README.md
```

## 🙏 Acknowledgments

- Inspired by popular social media platforms.
- Built with open-source libraries and frameworks.