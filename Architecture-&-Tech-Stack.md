# 🏗️ Architecture & Tech Stack

Emerald Chat is built with a decoupled client-server architecture designed for high-concurrency real-time communication.

---

## 💻 Tech Stack Summary

### Frontend (`chatapp-frontend-master`)
- **Core Framework**: React 18 + Vite
- **Language**: TypeScript
- **Styling**: Tailwind CSS, Lucide React Icons, Framer Motion
- **UI Components**: Radix UI / shadcn-inspired modular design system
- **State Management**: Zustand (`useAppStore`)
- **Networking**: Axios (REST) + Socket.io-client (WebSockets)
- **WebRTC**: Browser native RTCPeerConnection with STUN server configuration
- **Data Visualization**: Chart.js + react-chartjs-2 (for admin telemetry)

### Backend (`chatapp-server-master`)
- **Runtime**: Node.js (ES Module format)
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Real-Time Protocol**: Socket.io Server (WebSocket with HTTP long-polling fallback)
- **Authentication**: Stateless JSON Web Tokens (JWT HS256) stored in HTTP-only cookies
- **File Uploads**: Multer (in-memory buffer) + Cloudinary SDK v2
- **Moderation**: `leo-profanity`, `glin-profanity`, and custom token-deobfuscator heuristics
- **Security**: Helmet, CORS whitelist, Express Rate Limit, bcryptjs password hashing

---

## 📂 Project Directory Structure

```
Chat-Application/
├── chatapp-frontend-master/         # React 18 + Vite client
│   ├── public/                      # Static assets (favicons, SVGs)
│   └── src/
│       ├── assets/                  # Images and audio assets
│       ├── components/              # Modular UI components
│       │   ├── auth/                # ProtectRoute, LoginForm, RegisterForm
│       │   ├── dialogs/             # AddMemberDialog, ConfirmDeleteDialog, FileMenu
│       │   ├── layout/              # Header, AppLayout, AdminLayout, Loaders
│       │   ├── shared/              # AvatarCard, UserItem, MessageComponent, Table
│       │   └── specific/            # ChatList, Search, Notifications, NewGroup, Charts
│       ├── constants/               # Route definitions, event types, sample data
│       ├── hooks/                   # Custom hooks (useErrors, useSocketEvents)
│       ├── pages/                   # Views: Home, Chat, Groups, Login, Admin
│       ├── store/                   # Zustand state store
│       └── utils/                   # Validators and formatting utilities
│
└── chatapp-server-master/           # Node.js + Express backend
    ├── constants/                   # Event names, config parameters
    ├── controllers/                 # Business logic: user, chat, admin, status
    ├── lib/                         # Validation rules and helper functions
    ├── middlewares/                 # JWT auth, Multer upload, error handlers
    ├── models/                      # Mongoose schemas: User, Chat, Message, Request, Status
    ├── routes/                      # Express route endpoints
    ├── seeders/                     # Mock data generators for testing
    ├── utils/                       # Cloudinary features & content moderation heuristics
    └── app.js                       # Server initialization & Socket.io event bus
```

---

## 🔄 Real-Time Message Flow

```mermaid
sequenceDiagram
    autonumber
    actor Alice as User A (Sender)
    participant Client as React Client
    participant Server as Node.js Socket.io Server
    participant Mod as Moderation Engine
    participant DB as MongoDB
    actor Bob as User B (Recipient)

    Alice->>Client: Types message & hits Send
    Client->>Server: emit("NEW_MESSAGE", { chatId, members, message })
    Server->>Mod: Run spam, profanity & flood check
    Mod-->>Server: Result: Safe or Flagged
    Server->>DB: Save Message with moderation tag
    Server->>Bob: emit("NEW_MESSAGE", messageForRealTime)
    Server->>Alice: emit("NEW_MESSAGE_ALERT", { chatId })
    Bob->>Server: emit("MESSAGE_READ", { messageId, chatId })
    Server->>Alice: emit("MESSAGE_READ", { messageId })
```
