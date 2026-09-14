# 🚀 Getting Started

This guide walks you through setting up and running **Emerald Chat** locally on your machine.

---

## 📋 Prerequisites

Ensure you have the following installed on your system:
- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher (bundled with Node)
- **MongoDB**: Local MongoDB instance or free cluster on [MongoDB Atlas](https://www.mongodb.com/atlas)
- **Cloudinary Account**: Free account on [Cloudinary](https://cloudinary.com) for image and media asset storage

---

## ⚙️ Environment Configuration

Emerald Chat consists of two components: the backend Express server (`chatapp-server-master`) and the frontend React application (`chatapp-frontend-master`).

### 1. Backend Environment Setup

Navigate to `chatapp-server-master/` and create a `.env` file:

```env
PORT=3000
NODE_ENV=development
CLIENT_URL=http://localhost:5173
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/emeraldchat?retryWrites=true&w=majority
JWT_SECRET=your_super_secret_jwt_key_here
ADMIN_SECRET_KEY=your_admin_master_secret_passphrase
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

### 2. Frontend Environment Setup

Navigate to `chatapp-frontend-master/` and create a `.env` file:

```env
VITE_SERVER=http://localhost:3000
```

---

## 📦 Installation & Local Execution

### Step 1: Start the Backend Server

```bash
cd chatapp-server-master

# Install dependencies
npm install

# Start development server
npm start
```
The server will start listening at `http://localhost:3000`.

### Step 2: Start the Frontend Client

In a separate terminal:

```bash
cd chatapp-frontend-master

# Install dependencies
npm install

# Start Vite development server
npm run dev
```
Open your browser and navigate to `http://localhost:5173`.

---

## 🔑 Default Admin Access

To access the Admin Control Center:
1. Navigate to `http://localhost:5173/admin`
2. Enter the secret key configured in `ADMIN_SECRET_KEY` in your backend `.env`.
3. From here you can inspect all users, monitor active chats, view system analytics, and moderate flagged messages.
