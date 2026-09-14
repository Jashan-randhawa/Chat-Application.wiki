# 🌐 Deployment Guide

This guide covers deploying **Emerald Chat** to production environments.

---

## 🗄️ 1. Database & Cloud Assets

### MongoDB Atlas
1. Create a free M0 cluster at [MongoDB Atlas](https://www.mongodb.com/atlas).
2. Create a Database User with read/write privileges.
3. Add `0.0.0.0/0` to Network Access (IP Whitelist) for cloud server hosting.
4. Copy your Connection String URI.

### Cloudinary
1. Register at [Cloudinary](https://cloudinary.com).
2. Note down your `Cloud Name`, `API Key`, and `API Secret` from the dashboard.

---

## 🖥️ 2. Backend Deployment (Render)

1. Fork or push the repository to your GitHub account.
2. Sign up on [Render](https://render.com) and click **New +** -> **Web Service**.
3. Connect your repository and configure:
   - **Root Directory**: `chatapp-server-master`
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
4. Add Environment Variables:
   - `NODE_ENV`: `production`
   - `PORT`: `10000` (or leave default)
   - `CLIENT_URL`: `https://your-frontend-domain.vercel.app`
   - `MONGO_URI`: *Your MongoDB connection string*
   - `JWT_SECRET`: *A secure random string*
   - `ADMIN_SECRET_KEY`: *A secure passphrase*
   - `CLOUDINARY_CLOUD_NAME`: *Cloudinary name*
   - `CLOUDINARY_API_KEY`: *Cloudinary key*
   - `CLOUDINARY_API_SECRET`: *Cloudinary secret*
5. Click **Deploy Web Service**.

---

## 🌐 3. Frontend Deployment (Vercel)

1. Sign in to [Vercel](https://vercel.com) and click **Add New** -> **Project**.
2. Select your repository.
3. Configure the Project Settings:
   - **Root Directory**: `chatapp-frontend-master`
   - **Framework Preset**: `Vite`
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
4. Add Environment Variable:
   - `VITE_SERVER`: `https://your-backend-app.onrender.com`
5. Click **Deploy**.

---

## 🔄 Post-Deployment Verification

1. Navigate to your Vercel URL.
2. Register a new user account with an avatar to verify Cloudinary media uploads.
3. Open a second incognito browser session, register another user, and test 1-on-1 real-time messaging and WebRTC video calling.
4. Visit `/admin` to verify administrative dashboard telemetry.
