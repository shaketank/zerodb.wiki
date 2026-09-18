# 🔐 Authentication & Storage

ZeroDB bringt eine voll integrierte Nutzerverwaltung und einen Dateispeicher (Storage Buckets) mit, die nahtlos in das SDK integriert sind.

## 👤 Authentication (Identity)
Du musst keine eigenen Passwörter mehr hashen. ZeroDB nutzt serverseitiges bcrypt-Hashing und generiert sichere Session-Token.

### Nutzer registrieren (Signup)
```javascript
const response = await db.auth.signup('user@app.de', 'sicheresPasswort123!');

if (response.status === 'success') {
    console.log('Nutzer erfolgreich erstellt! User-ID:', response.user.id);
} else {
    console.error('Fehler:', response.message);
}
```

### Nutzer einloggen (Login)
```javascript
const session = await db.auth.login('user@app.de', 'sicheresPasswort123!');

if (session.status === 'success') {
    console.log('Eingeloggt! Session Token:', session.session_token);
    // Tipp: Speichere das Token im localStorage deiner App
}
```
> 💡 **Tipp:** Du kannst alle registrierten Nutzer jederzeit im **ZeroDB Studio** unter dem Reiter "Identity" einsehen und verwalten.

---

## 📦 Storage (Dateien hochladen)
Speichere Bilder, PDFs oder Binärdaten. Dateien umgehen den WAL-Log der Datenbank für maximale Performance und werden direkt in das lokale Dateisystem (im Ordner `/storage`) geschrieben.

### Datei-Upload aus dem Browser
Erstelle ein einfaches HTML-Input:
```html
<input type="file" id="filePicker">
```

Und lade die Datei mit dem SDK hoch:
```javascript
const fileInput = document.getElementById('filePicker');
const file = fileInput.files[0];

if (file) {
    // Lädt die Datei in den Bucket "avatars" hoch
    const upload = await db.storage.upload('avatars', file);
    
    console.log('Erfolgreich hochgeladen!');
    console.log('Die Datei ist jetzt erreichbar unter:', upload.url);
}
```