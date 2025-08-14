
# Friseur-Buchungssystem (Static, GitHub Pages)

## Dateien
- `index.html` – Kundenseite: Termine buchen, Link zum Admin-Login
- `admin_login.html` – Admin-Login (admin / 1234)
- `admin_dashboard.html` – Admin-Dashboard (zeigt alle Termine)

## Schnellstart (GitHub Pages)
1. Neues Repository erstellen (öffentlich).
2. Diese drei Dateien in das **Root** (Hauptverzeichnis) hochladen.
3. In den Repository-Settings → **Pages** → **Build and deployment**: Branch **main** + **/(root)** wählen und speichern.
4. Warte einen Moment: Deine Seite ist dann unter `https://<dein-user>.github.io/<repo-name>/` erreichbar.
   - Start-URL: `https://<dein-user>.github.io/<repo-name>/index.html`
   - Admin-Login: `https://<dein-user>.github.io/<repo-name>/admin_login.html`

## Hinweise
- Daten werden im `localStorage` des Browsers gespeichert.
- Um „echte“ Benutzerkonten oder E-Mail-Benachrichtigungen zu haben, bräuchte man ein Backend (z. B. Firebase/ Supabase).
