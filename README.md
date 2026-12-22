# Habit — dein persönlicher Habit-Tracker

Eine responsive, installierbare Habit-Tracker-Web-App als erste Version.

## Bereits enthalten
- Dashboard mit Tagesfortschritt, Serien und Erfolgsquote
- Habits erstellen, bearbeiten und abhaken
- Kategorien und Farbschema (hell/dunkel)
- Wochenübersicht und Statistiken
- JSON-Export und -Import
- Grundgerüst als Progressive Web App (PWA), inklusive Offline-App-Shell

## Lokal gespeicherte Daten
Diese erste Version speichert Habits und Check-ins im Browser (localStorage). Sie synchronisiert noch nicht zwischen Geräten. Für geräteübergreifende Synchronisierung wird im nächsten Schritt ein Backend mit Benutzerkonten und Datenbank (z. B. Supabase) eingerichtet.

## Benachrichtigungen
Die App kann Browser-Benachrichtigungen erlauben und bei erreichten Serien-Meilensteinen eine Nachricht anzeigen, solange die App geöffnet ist. Zuverlässige geplante Push-Benachrichtigungen bei geschlossener App benötigen einen Push-Dienst, Server-Scheduling, VAPID-Schlüssel und einen passenden Backend-Endpunkt. Diese Infrastruktur ist noch nicht eingerichtet. Insbesondere iOS-Web-Push setzt eine zum Home-Bildschirm hinzugefügte Web-App und eine erteilte Berechtigung voraus.

## Veröffentlichung mit GitHub Pages
1. Repository Settings → Pages öffnen.
2. Unter Build and deployment „Deploy from a branch“ wählen.
3. Branch `main`, Ordner `/ (root)` auswählen und speichern.
4. Nach dem Deployment ist die App unter `https://c42gfdjtdb-dev.github.io/Habit-App/` erreichbar.

## Nächste Ausbaustufen
1. Cloud-Konten und Synchronisierung (Supabase; Zugangsdaten nur über sichere Konfiguration, niemals Service-Role-Keys im Frontend).
2. Wiederkehrende Zeitpläne und serverseitige Push-Erinnerungen.
3. Fortschrittsansichten, Habit-Details und feinere Auswertungen.
