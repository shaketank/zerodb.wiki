# 💾 Database & Queries

ZeroDB nutzt ein schemaloses NoSQL-Design. Du musst keine Tabellen vorher anlegen. Sobald du ein Dokument in eine neue Collection (z. B. `kunden`) speicherst, wird diese automatisch erstellt.

## 🔌 Initialisierung (SDK)

Installiere zuerst das NPM-Package in deinem Projekt:
```bash
npm install zerodb-client
```

Verbinde dich mit deiner Datenbank:
```javascript
import { createClient } from 'zerodb-client';

// Ersetze die URL mit deiner Cloudflare-Domain oder localhost
const db = createClient('[https://deine-cloudflare-domain.com/api](https://deine-cloudflare-domain.com/api)', 'zd_anon_dein_key');
```

---

## 📝 CRUD Operationen

### 1. Dokument erstellen oder überschreiben (`insert`)
```javascript
await db.collection('orders').insert('ord_123', {
    item: 'Gaming Laptop RTX 4090',
    price: 2999,
    status: 'pending'
});
```

### 2. Partielles Update (`update`)
Wenn du nur bestimmte Felder ändern willst, ohne das restliche Dokument zu löschen:
```javascript
await db.collection('orders').update('ord_123', {
    status: 'shipped' // Nur der Status ändert sich, 'item' und 'price' bleiben erhalten
});
```

### 3. Dokument abrufen (`get`) und löschen (`delete`)
```javascript
// Abrufen
const order = await db.collection('orders').get('ord_123');
console.log(order.data);

// Löschen
await db.collection('orders').delete('ord_123');
```

---

## 🔍 Advanced Queries (Suchen & Filtern)
ZeroDB verarbeitet komplexe Suchanfragen direkt auf dem Rust-Server. Du kannst Bedingungen aneinanderreihen:

```javascript
const results = await db.collection('orders').query()
    .where('status', '==', 'shipped')
    .where('price', '>', 1000)
    .orderBy('price', 'desc')
    .limit(5)
    .execute();

console.log(`Gefunden: ${results.matches} Dokumente`);
```
*Unterstützte Operatoren: `==`, `!=`, `<`, `<=`, `>`, `>=`, `contains`*

---

## ⚡ Realtime WebSockets
Verwandle deine statische App in eine Live-Anwendung. Abonniere den kompletten Datenstrom deiner Datenbank mit einem einzigen Befehl:

```javascript
db.subscribe((event) => {
    if (event.collection === 'orders' && event.event === 'INSERT') {
        console.log('Neue Bestellung reingekommen! ID:', event.id);
    }
});
```