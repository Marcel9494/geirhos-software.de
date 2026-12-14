# geirhos-software.de – Webseite

Statische Landingpage für **Haushaltsbuch – Budget Tracker**. Kein Build-Schritt nötig: Der Ordnerinhalt ist die fertige Webseite.

## Inhalt

| Datei / Ordner | Zweck |
|---|---|
| `index.html` | Landingpage |
| `impressum.html` | Impressum (§ 5 DDG) |
| `datenschutz.html` | Datenschutzerklärung der Webseite (Hosting über GitHub Pages) |
| `css/style.css` | Gemeinsame Styles |
| `img/` | App-Icon, Favicon, Screenshots |
| `fonts/` | Montserrat und Inter, lokal eingebunden (keine Google Fonts) |
| `CNAME` | Eigene Domain für GitHub Pages |
| `.nojekyll` | GitHub Pages liefert die Dateien unverändert aus |

## Online bringen (GitHub Pages)

1. Neues öffentliches Repository anlegen, z. B. `geirhos-software.de`. Nicht `marcel9494.github.io` verwenden, damit sich die Adressen der App-Datenschutzerklärung nicht ändern.
2. Den **Inhalt** dieses Ordners hochladen, sodass `index.html` und `CNAME` direkt im Hauptverzeichnis des Repos liegen.
3. **Settings → Pages**: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`. Custom domain: `geirhos-software.de`.
4. Bei INWX die DNS-Einträge setzen (Brevo-Einträge stehen lassen):

| Typ | Name | Wert |
|---|---|---|
| A | @ (leer) | 185.199.108.153 |
| A | @ (leer) | 185.199.109.153 |
| A | @ (leer) | 185.199.110.153 |
| A | @ (leer) | 185.199.111.153 |
| CNAME | www | marcel9494.github.io |

5. Sobald möglich in Settings → Pages **Enforce HTTPS** aktivieren.

Lokal ansehen: `index.html` im Browser öffnen.
