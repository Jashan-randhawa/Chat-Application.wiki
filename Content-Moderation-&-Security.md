# 🛡️ Content Moderation & Security

Emerald Chat features a built-in, zero-API-key content moderation engine designed to preserve conversation safety without relying on expensive third-party external services.

---

## 🔍 Moderation Engine Components

The server engine lives in `chatapp-server-master/utils/moderation.js` and evaluates every outbound dispatch across four layers:

### 1. Dual-Engine Profanity & Toxicity Filtering
- Integrates `leo-profanity` and `glin-profanity` to capture multi-lingual profane tokens.
- **Single-Letter Deobfuscator**: Catches spaced and punctuated evasion attempts (e.g., `f.u.c.k` or `f u c k` are automatically collapsed and flagged).

### 2. Threat & Hate Speech Escalation
- Evaluates severe threat patterns (violent threats, self-harm, hate speech).
- Immediately escalates severity to `high`, assigning an automated `Flagged` or `Inappropriate` label in MongoDB.

### 3. Spam & Phishing Link Detection
- **Crypto & Investment Scams**: Detects keyword patterns like `crypto giveaway`, `free bitcoin`, `double your investment`, etc.
- **Suspicious URL Shorteners**: Flags suspicious domains and link shorteners (`bit.ly`, `tinyurl.com`, `.xyz`, etc.) to protect users from malicious redirects.

### 4. Flood Rate Protection
- **Duplicate Message Flood**: Flags users sending identical text 3 or more times within a 60-second window.
- **Burst Rate Flood**: Flags rapid dispatches exceeding 8 messages within 60 seconds from the same user.

---

## 🔒 Authentication & API Security

- **JWT Tokens**: Secure authentication tokens signed with HS256 and transmitted in HTTP-only, `SameSite` cookies to prevent XSS exfiltration.
- **Password Hashing**: Passwords hashed with `bcryptjs` using 10 salt rounds.
- **Rate Limiting**: `express-rate-limit` prevents brute-force login and credential-stuffing attacks.
- **Helmet**: Secures HTTP headers against MIME sniffing, clickjacking, and cross-site scripting.
