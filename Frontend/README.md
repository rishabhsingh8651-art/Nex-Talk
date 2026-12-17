# Chattriva – Real-Time Chat Application

**Connect. Converse. Belong.**

Chattriva is a real-time messaging application built using the MERN stack. It allows users to communicate with each other through a modern and responsive interface, with secure authentication and real-time messaging functionality.

## 🚀 Features

- **User Authentication:** Secure user registration and login.
- **Real-Time Messaging:** Instant messaging using Socket.IO.
- **Online Users:** See which users are currently online.
- **Profile Management:** View and update user profile information.
- **Protected Routes:** Restrict access to authenticated users.
- **Responsive UI:** Modern interface built with React and Tailwind CSS.
- **Theme Support:** DaisyUI-powered theme customization.
- **Secure Authentication:** JWT-based authentication.

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- Tailwind CSS
- DaisyUI
- Zustand
- Axios
- Socket.IO Client
- React Router DOM
- React Hot Toast
- Lucide React

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- Socket.IO
- JSON Web Token (JWT)
- Bcrypt.js
- Cookie Parser
- CORS

## 📁 Project Structure

```text
Chattriva/
│
├── Backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── lib/
│   ├── server.js
│   └── package.json
│
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── store/
│   │   ├── lib/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/chattriva-chat-app.git
```

### 2. Navigate to the Project

```bash
cd chattriva-chat-app
```

### 3. Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file inside the Backend folder and configure your environment variables according to your backend code.

Example:

```env
PORT=5001
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Start the backend:

```bash
npm run dev
```

### 4. Frontend Setup

Open another terminal:

```bash
cd Frontend
npm install
npm run dev
```

Open the local URL shown in your terminal to access Chattriva.

## 🔐 Environment Variables

Configure the required environment variables before running the application.

Never upload your `.env` files or expose your database credentials and JWT secret on GitHub.


Example:

- Login Page
- Signup Page
- Home / Chat Page
- Profile Page
- Settings Page

## 👨‍💻 Author

**Rishabh Kumar**

GitHub: https://github.com/rishabhsingh8651-art

## 📄 License

This project is created for educational and learning purposes.
