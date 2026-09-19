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
```
*Note: If the bucket `avatars` does not exist, the engine will dynamically create it on the disk.*

---

# 🔐 Authentifizierung & Storage (Deutsch)

ZeroDB sichert deine Daten durch eine strikte **Key-Based Role-Level Security (RLS)** Architektur und bietet native Endpunkte für die Registrierung von Endnutzern und das Hochladen von Binärdateien.

## 🔑 Sicherheitsrollen
- **Secret Admin Key (`zd_admin_...`)**: Wird beim ersten Start generiert. Erlaubt vollen Lese-/Schreibzugriff und das Löschen von Tabellen. Darf das Backend/den Server niemals verlassen.
- **Public Anon Key (`zd_anon_...`)**: Sicher für die Nutzung im Frontend (React, Flutter). Erlaubt das Einfügen und Abfragen von Daten, blockiert aber destruktive Aktionen (z.B. Tabellen löschen) und schützt Systemtabellen wie `_system_users`.

## 📱 Mobile Device Provisioning (QR)
Für Mobile-Entwickler (z.B. Flutter/Dart) bietet das ZeroDB Studio eine **Device Pairing** Funktion.
1. Öffne im Studio den Reiter "API & Configs".
2. Klicke auf **Device Pairing (QR)**.
3. Scanne den Code mit deiner App. Der Code liefert ein JSON `{ "url": "...", "key": "zd_anon_..." }`, mit dem sich deine App automatisch konfiguriert. Kein Hardcoding von IPs mehr!

## 📦 Storage Buckets
ZeroDB trennt Binärdateien (Bilder, PDFs) strikt von den NoSQL-Daten, damit das Write-Ahead Log extrem schnell bleibt.

**Datei via REST hochladen:**
```http
POST /api/storage/avatars/user123.jpg
Authorization: Bearer zd_anon_yourkey
Content-Type: image/jpeg

[Binäre Bilddaten]
```
*Hinweis: Wenn der Bucket `avatars` nicht existiert, wird er vom System in Millisekunden auf der Festplatte erstellt.*