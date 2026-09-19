# 🔐 Authentication & Storage
*(Scroll down for German / Auf Deutsch unten)*

ZeroDB secures your data using a strict **Key-Based Role-Level Security (RLS)** architecture and provides native endpoints to handle user registration and binary file uploads.

## 🔑 Security Roles
- **Secret Admin Key (`zd_admin_...`)**: Auto-generated on first boot. Grants full CRUD access to all tables, including system configurations. Keep this entirely on your backend/server.
- **Public Anon Key (`zd_anon_...`)**: Safe to expose in your frontend applications (React, Flutter). Allows data insertion and querying, but strictly blocks destructive actions (like dropping collections) and denies access to `_system_users`.

## 📱 Mobile Device Provisioning (QR)
For mobile developers (e.g., Flutter/Dart), ZeroDB Studio includes a **Device Pairing** feature. 
1. Open the "API & Configs" page in your ZeroDB Studio.
2. Click **Device Pairing (QR)**.
3. Scan the QR code with your mobile app. It contains a JSON payload `{ "url": "...", "key": "zd_anon_..." }` to instantly auto-configure your app's HTTP client. No hardcoding required!

## 📦 Storage Buckets
ZeroDB automatically isolates binary files (Images, PDFs) from NoSQL data to ensure the database log stays hyper-fast.

**Upload a File via REST:**
```http
POST /api/storage/avatars/user123.jpg
Authorization: Bearer zd_anon_yourkey
Content-Type: image/jpeg

[Binary Data]