# ✨ Features Guide

Emerald Chat combines enterprise communication capabilities with a sleek social-chat experience.

---

## 💬 1. Real-Time Chat & Group Messaging

- **One-on-One Direct Messaging**: Instant, private communication between friends.
- **Group Channels**: Create groups with custom avatars, add/remove members, assign administrative controls, and rename group titles in real time.
- **Live Typing Indicators**: Displays real-time typing indicators when conversational peers are composing messages (`START_TYPING` / `STOP_TYPING`).
- **Presence & Delivery Receipts**: Track whether contacts are online (`ONLINE_USERS`), message delivery, and read receipts (`MESSAGE_READ`).

---

## 📎 2. WhatsApp-Style Selective Media Sharing

Emerald Chat supports rich multimedia attachments with an interactive preparation dock:
- **Multiple File Previews**: Select multiple images or documents simultaneously and preview each file before sending.
- **Selective Inspection**: Browse through thumbnails in a carousel/list layout and selectively remove unwanted attachments before dispatching.
- **Captions**: Attach contextual commentary to document and image dispatches.
- **Secure Cloud Storage**: Files are processed using in-memory streams and stored on Cloudinary CDN.

---

## 📸 3. 24-Hour Stories & Status

Share moments with friends using ephemeral status slides:
- **Text & Media Slides**: Post short text updates with custom colored backgrounds or upload image stories.
- **Viewer Tracking**: See which friends have opened and viewed each status slide.
- **Auto-Expiration**: Status updates automatically expire after 24 hours.

---

## 📞 4. Peer-to-Peer WebRTC Voice & Video Calling

Built-in WebRTC mesh signaling enables direct browser-to-browser voice and video calling:
- **Signaling via Socket.io**: ICE candidate negotiation, offer creation, and answer exchange occur over WebSocket connections.
- **Low Latency**: Once negotiated, peer audio/video media streams flow directly between participants without server bandwidth bottlenecks.
- **Media Controls**: In-call camera toggle, microphone mute/unmute, and call termination.

---

## 🛡️ 5. Admin Control Center

An administrative portal accessible via `/admin`:
- **Dashboard Telemetry**: Active user count, message frequency charts, group statistics, and moderation alerts.
- **User Management**: Inspect user dossiers, activity logs, and ban/remove malicious accounts.
- **Chat & Message Auditing**: Global channel inspection and 1-click purging of spam or abusive messages.
