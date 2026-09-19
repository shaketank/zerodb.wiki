# 🚀 Getting Started with ZeroDB
*(Scroll down for German / Auf Deutsch unten)*

ZeroDB is a high-performance, self-hosted Document Database (BaaS) written in Rust. It embraces the strict **"One Server = One App"** philosophy, providing extreme read/write speeds by writing directly to your SSD via a custom Write-Ahead Log (WAL) engine.

## 🏗️ Architecture & Philosophy
ZeroDB ships as a single, compiled binary with zero external dependencies. It combines four core components:
1. **Schema-less NoSQL Engine:** Auto-creates collections and documents on the fly.
2. **Binary Storage:** Integrated bucket system for fast asset streaming.
3. **Zero-Config Security:** Auto-generates cryptographic keys on first startup. No `.env` files needed.
4. **ZeroDB Studio:** A dark-mode web management interface served directly from the binary.

## 🐧 Installation (Linux VPS)
ZeroDB requires no Docker, no Node.js, and no Python. 

**1. Download & Extract**
Grab the latest `zerodb-linux-amd64.zip` from our Releases page and extract it on your server.

**2. Make Executable**
`chmod +x zerodb-server`

**3. Run the Database**
`./zerodb-server`

**4. Initial Setup (Zero-Config)**
Look at your terminal! On its first run, the engine creates your database and prints a highly secure **Master Admin Key** (`zd_admin_...`). Open your server's IP in your browser (e.g., `http://YOUR_IP:8085`), paste the key, and you are inside the Studio.

---

# 🚀 Getting Started mit ZeroDB (Deutsch)

ZeroDB ist ein extrem performantes, in Rust geschriebenes Backend-in-a-Box (BaaS). Es arbeitet nach der strikten **"One Server = One App"** Philosophie und erreicht durch ein direktes Write-Ahead Log (WAL) auf der SSD Lese- und Schreibgeschwindigkeiten am physischen Limit der Hardware.

## 🏗️ Architektur & Philosophie
ZeroDB wird als einzelne, kompilierte Binary ausgeliefert – ohne externe Abhängigkeiten. Es vereint vier Kernkomponenten:
1. **Schema-less NoSQL Engine:** Collections und Dokumente werden "on the fly" automatisch erstellt.
2. **Binary Storage:** Integriertes Bucket-System für das blitzschnelle Ausliefern von Assets.
3. **Zero-Config Security:** Generiert kryptografische Keys beim ersten Start automatisch. Keine `.env` Dateien nötig.
4. **ZeroDB Studio:** Ein im Server integriertes Dark-Mode Web-Dashboard zur visuellen Verwaltung.

## 🐧 Installation (Linux VPS)
ZeroDB erfordert kein Docker, kein Node.js und kein Python.

**1. Herunterladen & Entpacken**
Lade die aktuellste `zerodb-linux-amd64.zip` aus den Releases herunter und entpacke sie auf deinem Server.

**2. Ausführrechte setzen**
`chmod +x zerodb-server`

**3. Datenbank starten**
`./zerodb-server`

**4. Initial-Setup (Zero-Config)**
Beobachte dein Terminal! Beim ersten Start erstellt die Engine die Datenbank und druckt deinen **Master Admin Key** (`zd_admin_...`) aus. Öffne die IP deines Servers im Browser (z.B. `http://DEINE_IP:8085`), füge den Key ein und du bist im Studio.