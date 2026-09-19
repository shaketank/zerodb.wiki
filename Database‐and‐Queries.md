# ⚡ Database Engine & Queries
*(Scroll down for German / Auf Deutsch unten)*

ZeroDB is **schema-less**. You do not need to create tables or define schemas beforehand. The engine creates everything dynamically the moment it receives your first JSON payload.

## 📝 Inserting Data (CRUD)
Send a standard POST request to create or update a document. If the collection does not exist, ZeroDB creates it instantly.

**JavaScript Example:**
```javascript
const response = await fetch('http://YOUR_SERVER:8085/api/doc/projects/proj_01', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer zd_anon_...',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    title: 'New Architecture',
    status: 'Active',
    timestamp: Date.now()
  })
});
```

## 🔍 Advanced Querying
ZeroDB supports powerful engine-level querying, including pagination and sorting.

**Flutter/Dart Example:**
```dart
final response = await http.post(
  Uri.parse('http://YOUR_SERVER:8085/api/query'),
  headers: { 'Authorization': 'Bearer zd_anon_...', 'Content-Type': 'application/json' },
  body: jsonEncode({
    "collection": "projects",
    "field": "status",
    "operator": "==",
    "value": "Active",
    "sort_by": "timestamp",
    "sort_dir": "desc",
    "limit": 10
  })
);
```

## 🟢 Realtime WebSockets & Webhooks
Modern apps require live updates. Connect to the WebSocket endpoint to receive instant notifications when documents are inserted or deleted.

```javascript
const ws = new WebSocket('ws://YOUR_SERVER:8085/api/realtime?token=zd_anon_...');

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log(`Live Event: ${data.event} occurred in collection: ${data.collection}`);
  // Example Output: Live Event: INSERT occurred in collection: projects
};
```
Alternatively, configure **Webhooks** in the ZeroDB Studio to make the engine automatically POST payloads to external services (like Discord Bots or Email Servers) whenever a database change occurs.

---

# ⚡ Database Engine & Queries (Deutsch)

ZeroDB ist **schema-less** (schemalos). Du musst keine Tabellen anlegen oder Datentypen definieren. Die Engine erstellt die Datenbankstruktur dynamisch in dem Moment, in dem das erste JSON-Dokument ankommt.

## 📝 Daten speichern (CRUD)
Sende einen simplen POST-Request, um Dokumente zu erstellen oder zu aktualisieren. Existiert die Collection noch nicht, wird sie von ZeroDB sofort erstellt.

**JavaScript Beispiel:**
```javascript
const response = await fetch('http://DEIN_SERVER:8085/api/doc/projects/proj_01', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer zd_anon_...',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    title: 'Neue Architektur',
    status: 'Aktiv',
    timestamp: Date.now()
  })
});
```

## 🔍 Advanced Querying
Nutze komplexe Engine-Level Abfragen inklusive serverseitiger Paginierung und Sortierung.

**Flutter/Dart Beispiel:**
```dart
final response = await http.post(
  Uri.parse('http://DEIN_SERVER:8085/api/query'),
  headers: { 'Authorization': 'Bearer zd_anon_...', 'Content-Type': 'application/json' },
  body: jsonEncode({
    "collection": "projects",
    "field": "status",
    "operator": "==",
    "value": "Aktiv",
    "sort_by": "timestamp",
    "sort_dir": "desc",
    "limit": 10
  })
);
```

## 🟢 Realtime WebSockets & Webhooks
Moderne Apps brauchen Live-Updates. Verbinde dein Frontend mit dem integrierten WebSocket-Server und reagiere in Echtzeit auf Datenbankänderungen.

```javascript
const ws = new WebSocket('ws://DEIN_SERVER:8085/api/realtime?token=zd_anon_...');

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log(`Live Event: ${data.event} in Collection: ${data.collection}`);
  // Beispiel Output: Live Event: INSERT in Collection: projects
};
```
Alternativ kannst du im ZeroDB Studio **Webhooks** konfigurieren. Die Engine sendet dann bei jedem Insert/Delete vollautomatisch einen HTTP POST-Request an deine externen Server (z.B. für E-Mail Benachrichtigungen oder Discord Bots).