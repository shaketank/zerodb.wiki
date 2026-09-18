# Getting Started mit ZeroDB

ZeroDB ist nicht einfach nur eine weitere Datenbank. Es ist ein komplettes Backend-in-a-Box (BaaS), das nach der **"One Server = One App"** Philosophie arbeitet. 

Anstatt Ressourcen mit hunderten anderen Nutzern in einer Cloud zu teilen, hostest du ZeroDB selbst. Die Rust-basierte Write-Ahead Log (WAL) Engine schreibt Daten direkt auf deine SSD, was zu extremen Lese- und Schreibgeschwindigkeiten führt.

## Die Architektur
ZeroDB besteht aus drei Komponenten:
1. **Der Server (`zerodb-server`):** Das Rust-Backend, das HTTP- und WebSocket-Anfragen verarbeitet.
2. **Das ZeroDB Studio:** Ein integriertes Dashboard (Web-UI), das automatisch unter `http://127.0.0.1:5051` erreichbar ist. Hier verwaltest du Keys, Daten und Nutzer.
3. **Die SDKs:** Offizielle Wrapper, die du in dein Frontend einbaust (z. B. React, Vue oder Node.js). 

> 💡 **Roadmap:** Aktuell unterstützen wir nativ JavaScript/TypeScript. Da moderne Anwendungen oft direkt für Android und iOS entwickelt werden, steht ein offizielles Dart/Flutter SDK als nächster großer Meilenstein auf dem Plan.

## Installation des Servers

### Windows
Führe diesen Befehl als Administrator in der PowerShell aus:
```powershell
irm [https://raw.githubusercontent.com/shaketank/zerodb/main/install.ps1](https://raw.githubusercontent.com/shaketank/zerodb/main/install.ps1) | iex