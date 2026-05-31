# ⚡ NEXUS — KI Multi-App
## Installationsanleitung für Samsung Galaxy S22

---

## 📲 SCHRITT 1 — Groq API-Key holen (kostenlos, 1 Minute)

1. Gehe auf: **https://console.groq.com**
2. Klicke auf "Sign Up" (kostenlos, keine Kreditkarte!)
3. Melde dich an (Google-Login möglich)
4. Klicke links auf **"API Keys"**
5. Klicke **"Create API Key"**
6. Kopiere den Key (beginnt mit `gsk_...`)
7. **Fertig!** Groq ist 100% kostenlos ohne Limits für normale Nutzung.

---

## 📲 SCHRITT 2 — App auf Samsung S22 installieren

### Option A: Direkt aus dem Browser (empfohlen)
1. Öffne **Chrome** auf deinem S22
2. Öffne die **index.html** Datei (oder hoste sie, siehe unten)
3. Chrome zeigt unten ein Banner: **"Zum Startbildschirm hinzufügen"** → Tippe darauf
4. NEXUS erscheint als App-Icon auf deinem Homescreen!
5. Tippe das Icon → App öffnet sich wie eine echte App (kein Browser-Header)

### Option B: Über GitHub Pages (empfohlen für dauerhaften Zugriff)
1. Erstelle ein kostenloses Konto auf **github.com**
2. Erstelle ein neues Repository namens `nexus-app`
3. Lade alle Dateien hoch (index.html, manifest.json, sw.js, icon-192.png, icon-512.png)
4. Gehe zu Settings → Pages → Source: "Deploy from branch: main"
5. Deine App ist jetzt unter `https://DEINNAME.github.io/nexus-app` erreichbar!
6. Öffne diese URL in Chrome auf dem S22 → "Zum Startbildschirm hinzufügen"

### Option C: Über einen lokalen Server testen
```bash
# Python installiert? Dann:
cd nexus-app
python3 -m http.server 8080
# Öffne: http://localhost:8080
```

---

## ✦ SCHRITT 3 — App verwenden

1. Tippe das **NEXUS Icon** auf deinem Homescreen
2. Gehe zu **Home** → Gib deinen Groq API-Key ein → "Key speichern"
3. Fertig! Die KI ist jetzt aktiv.

### 🛑 STOPP-Button
- Tippe **"⏹ STOPP"** oben rechts — KI hat sofort keinen Zugriff mehr
- Ein roter Sperrbildschirm erscheint
- Tippe **"▶ KI STARTEN"** um wieder zu aktivieren

---

## 🤖 Was die KI kann

| Funktion | Beschreibung |
|----------|-------------|
| 📧 Emails schreiben | Vollständige professionelle Emails |
| ♪ TikTok Scripts | Virale Video-Scripts mit Hooks |
| ◆ Discord Nachrichten | Fertige Nachrichten ausformulieren |
| 📋 Anleitungen | Schritt-für-Schritt für alle Aktionen |
| 💡 Video-Ideen | KI-generierte Content-Ideen |
| 📅 Content-Plan | 7/30-Tage Pläne mit Zeitplan |
| 📊 Analyse | Account-Analyse & Wachstumstipps |

---

## ❓ Häufige Fragen

**Ist Groq wirklich kostenlos?**
Ja! Groq bietet ein großzügiges kostenloses Kontingent. Für normale Creator-Nutzung reicht es locker.

**Werden meine Daten gespeichert?**
Nein. Dein API-Key wird nur lokal auf deinem Gerät gespeichert (localStorage). Keine Daten gehen an uns.

**Warum kann die KI nicht direkt auf TikTok/Discord zugreifen?**
TikTok und Discord erlauben keinen automatischen API-Zugriff für Drittanbieter-Apps aus Sicherheitsgründen. Die KI erstellt dir stattdessen fertige Texte, Anleitungen und Inhalte die du dann mit einem Tap kopieren und einfügen kannst.

**Wie aktualisiere ich die App?**
Lade einfach die neue index.html über die alte. Der Service Worker aktualisiert sich automatisch.

---

## 🔑 Sicherheit

- Dein Groq API-Key wird **nur lokal** in deinem Browser gespeichert
- Die App sendet Anfragen **direkt** von deinem Gerät an Groq — kein Zwischenserver
- Mit dem STOPP-Button wird die KI **sofort** deaktiviert

---

*NEXUS v1.0 — Powered by Groq (Llama 3.3 70B)*
