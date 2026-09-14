# 🔌 API & WebSocket Reference

Comprehensive guide to Emerald Chat REST endpoints and Socket.io real-time events.

---

## 🌐 REST API Endpoints

Base URL: `http://localhost:3000/api/v1`

### 👤 User Endpoints (`/user`)

| Method | Endpoint | Description | Auth Required |
|---|---|---|:---:|
| `POST` | `/new` | Register a new user account with avatar | No |
| `POST` | `/login` | Authenticate user & issue JWT cookie | No |
| `GET` | `/me` | Fetch authenticated user profile | Yes |
| `PUT` | `/profile` | Update profile information and avatar | Yes |
| `GET` | `/logout` | Invalidate session & clear auth cookie | Yes |
| `GET` | `/search?name=` | Search registered users by username | Yes |
| `PUT` | `/sendrequest` | Send friend request (`userId`) | Yes |
| `PUT` | `/acceptrequest` | Accept/reject friend request (`requestId`, `accept`) | Yes |
| `GET` | `/notifications` | Get pending notifications & friend requests | Yes |
| `GET` | `/friends` | List all friends of the current user | Yes |

### 💬 Chat Endpoints (`/chat`)

| Method | Endpoint | Description | Auth Required |
|---|---|---|:---:|
| `POST` | `/new` | Create new group chat (`name`, `members[]`) | Yes |
| `GET` | `/my` | Retrieve all 1-on-1 and group chats for user | Yes |
| `GET` | `/my/groups` | Retrieve only groups created by user | Yes |
| `PUT` | `/addmembers` | Add members to an existing group | Yes |
| `PUT` | `/removemember` | Remove member from group | Yes |
| `DELETE` | `/leave/:id` | Leave a group chat | Yes |
| `POST` | `/message` | Upload attachments & send media message | Yes |
| `GET` | `/message/:id` | Fetch paginated chat message history | Yes |
| `PUT` | `/message/:id/read` | Mark message as read | Yes |
| `GET` | `/:id` | Get group details (members, admin info) | Yes |
| `PUT` | `/:id` | Rename group | Yes |
| `DELETE` | `/:id` | Delete group or direct chat | Yes |

### 📸 Status Endpoints (`/status`)

| Method | Endpoint | Description | Auth Required |
|---|---|---|:---:|
| `GET` | `/` | Fetch all active 24h stories from friends | Yes |
| `POST` | `/` | Upload new status slide (text or image) | Yes |
| `PUT` | `/:statusId/view/:slideId` | Mark a status slide as viewed | Yes |
| `DELETE` | `/:statusId/slide/:slideId` | Delete a specific status slide | Yes |

### 🛡️ Admin Endpoints (`/admin`)

| Method | Endpoint | Description | Auth Required |
|---|---|---|:---:|
| `POST` | `/verify` | Verify admin secret passphrase | No |
| `GET` | `/logout` | Admin logout | Yes |
| `GET` | `/stats` | Aggregate dashboard statistics | Admin Only |
| `GET` | `/users` | List all system users | Admin Only |
| `DELETE` | `/users/:id` | Delete user account | Admin Only |
| `GET` | `/chats` | List all system chats | Admin Only |
| `DELETE` | `/chats/:id` | Purge chat channel | Admin Only |
| `GET` | `/messages` | List all messages & moderation flags | Admin Only |
| `DELETE` | `/messages/:id` | Purge message & media asset | Admin Only |

---

## ⚡ Socket.io Real-Time Events

### Client to Server Events
- `NEW_MESSAGE`: Send a real-time message to a chat.
- `START_TYPING`: Broadcast typing indicator for chat ID.
- `STOP_TYPING`: Stop typing indicator for chat ID.
- `CHAT_JOINED`: User entered a chat view.
- `CHAT_LEAVED`: User exited a chat view.
- `CALL_OFFER`: Initiate WebRTC video/voice call to peer.
- `CALL_ANSWER`: Return WebRTC SDP answer.
- `ICE_CANDIDATE`: Exchange ICE candidate for peer connection.
- `CALL_ENDED`: Terminate ongoing WebRTC call.

### Server to Client Events
- `NEW_MESSAGE`: Delivered message payload to active participants.
- `NEW_MESSAGE_ALERT`: Notification badge increment for offline/unfocused users.
- `START_TYPING` / `STOP_TYPING`: Live typing notification from peer.
- `ONLINE_USERS`: Array of active user IDs currently connected to the WebSocket server.
- `MESSAGE_DELIVERED`: Delivered status update.
- `MESSAGE_READ`: Read receipt status update.
- `STATUS_UPDATED`: Real-time status update broadcast.
