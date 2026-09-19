# 🚀 Getting Started with ZeroDB
*(Scroll down for German / Auf Deutsch unten)*

ZeroDB is a kompromisslos high-performance, self-hosted Document Database (BaaS) written in Rust. It embraces the strict **"One Server = One App"** philosophy, providing extreme read/write speeds by writing directly to your SSD via a custom Write-Ahead Log (WAL) engine.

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
```bash
chmod +x zerodb-server