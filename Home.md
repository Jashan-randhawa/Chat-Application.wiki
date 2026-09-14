# 💎 Welcome to the Emerald Chat Wiki

Welcome to the official technical documentation and developer wiki for **Emerald Chat** (Repository: [Jashan-randhawa/Chat-Application](https://github.com/Jashan-randhawa/Chat-Application)).

Emerald Chat is an executive, real-time messaging, encrypted collaboration, and voice/video calling platform engineered with **React 18**, **TypeScript**, **Tailwind CSS**, **Node.js**, **Express**, **Socket.io**, and **WebRTC**, styled in an **Imperial Emerald** design system.

---

## 🧭 Wiki Directory

| Section | Description |
|---|---|
| 🚀 **[[Getting Started]]** | Prerequisites, environment setup, database config, and local development |
| 🏗️ **[[Architecture & Tech Stack]]** | Complete frontend, backend, database, state store, and directory architecture |
| ✨ **[[Features Guide]]** | Messaging, WhatsApp-style media attachments, 24h stories, and WebRTC calls |
| 🛡️ **[[Content Moderation & Security]]** | Profanity deobfuscator, spam/phishing filters, flood rate limits, and JWT auth |
| 🔌 **[[API & WebSocket Reference]]** | REST endpoint documentation, request/response models, and Socket.io events |
| 🌐 **[[Deployment Guide]]** | Production deployment for Vercel, Render, MongoDB Atlas, and Cloudinary |

---

## ⚡ Architecture at a Glance

```mermaid
graph TD
    Client["React 18 + Vite Frontend with Zustand"]
    Server["Express + Node.js Backend"]
    DB[("MongoDB Database")]
    Cloudinary[("Cloudinary Media CDN")]
    Socket["Socket.io WebSocket Server"]
    Peer["Peer Client for WebRTC Calls"]

    Client -->|REST API Requests| Server
    Client <-->|Bi-directional Events| Socket
    Socket <--> Server
    Server -->|CRUD Operations| DB
    Server -->|Upload Media & Avatars| Cloudinary
    Client <-->|Direct P2P Audio / Video Stream| Peer
```

---

## 🌟 Core Platform Features

- **💎 Imperial Emerald Design System** — Custom luxury glassmorphism palette (`#10b981`), dark/light theme toggle, and responsive navigation rail.
- **⚡ Sub-Millisecond Messaging Mesh** — Socket.io WebSocket connections, typing indicators, delivery receipts, and read receipts.
- **📎 WhatsApp-Style Selective Media Sharing** — Selective document & image upload with multi-file preview, list inspection, and captions.
- **📞 Peer-to-Peer Calling** — WebRTC mesh signaling with low-latency direct audio and video streams.
- **📸 24-Hour Stories & Status** — Ephemeral multimedia slides with real-time viewer tracking and automated expiration.
- **🛡️ Automated Content Moderation** — Dual-engine profanity detection (`leo-profanity` + `glin-profanity`), phishing URL filter, and burst/duplicate flood prevention.
- **🔒 Executive Admin Dashboard** — Real-time analytics, user dossiers, channel inspection, and one-click spam purges.
