# Hinweise für Claude-Sessions in diesem Repository

Dieses Repository enthält die Webseite **carolinaratjen.de**.

## Verbindliche Regel: Die Webseite bleibt rein statisch

Diese Vorgabe gilt für alle aktuellen und **alle zukünftigen Commits**. Sie darf
nur geändert werden, wenn der Auftraggeber das ausdrücklich verlangt.

Erlaubt:
- HTML-Dateien
- CSS-Dateien
- Statische Assets, die im Repository liegen (Bilder, Icons, lokal gehostete Schriften, PDFs)

Nicht erlaubt:
- Serverseitiger Code jeder Art (PHP, Node.js, Python, CGI, Serverless-Funktionen usw.)
- Datenbanken, CMS (z. B. WordPress) oder Backend-Dienste
- Build-Schritte, Paketmanager oder Static-Site-Generatoren (kein `package.json`,
  kein `npm`, kein Bundler) – die Dateien im Repository werden so ausgeliefert, wie sie sind
- JavaScript (auch kein clientseitiges). Ausnahmen nur nach ausdrücklicher
  Freigabe durch den Auftraggeber.
- Externe Ressourcen: keine CDNs, keine Google Fonts, keine Tracking-/Analyse-Skripte,
  keine eingebetteten Drittanbieter-Inhalte (YouTube, Maps, Social-Media-Widgets).
  Alles wird aus diesem Repository selbst ausgeliefert.
- Formulare, die Daten absenden

## Hosting (Plesk)

Die Produktivseite wird auf einem Plesk-Server gehostet. Dass Plesk Funktionen wie
PHP, Node.js, Ruby, Laravel, WordPress (WP Toolkit), Datenbanken, CGI/FastCGI, SSI
oder geplante Aufgaben anbietet, heißt **nicht**, dass sie verwendet werden dürfen:

- **Kein PHP** – auch keine einzelne `.php`-Datei, kein `php.ini`/`.user.ini`.
- Kein Node.js, Ruby, Python, CGI, SSI, keine Datenbank, kein WordPress.
- Keine Plesk-Funktion voraussetzen, die nicht hier als genutzt dokumentiert ist.
  Neue Plesk-Funktionen nur nach ausdrücklicher Freigabe durch den Auftraggeber
  verwenden und dann hier eintragen.
- Keine Server-Details (IP-Adressen, Admin-URLs, Webhook-URLs, Zugangsdaten)
  in dieses öffentliche Repository schreiben.

## Sicherheit und Datenschutz

- **Das Repository ist öffentlich** und wird über GitHub Pages ausgeliefert
  (Vorschau: https://fqfd.github.io/carolinaratjen.de/, Quelle: dieser Branch, Ordner `/`).
  Alles, was committet wird – auch in der Historie – ist für jeden sichtbar.
  Daher nichts committen, was nicht veröffentlicht werden darf (Entwürfe mit
  vertraulichem Inhalt, interne Notizen, Kundendaten, Zugangsdaten).
- Die Content-Security-Policy im `<meta>`-Tag jeder HTML-Seite beibehalten
  (`default-src 'none'; style-src 'self'; img-src 'self'; ...`). Bei neuen
  Asset-Typen (z. B. Schriften) die Policy nur so weit wie nötig erweitern
  (z. B. `font-src 'self'`), niemals `'unsafe-inline'`, `'unsafe-eval'` oder fremde Domains.
- Keine Inline-Styles und keine Inline-Skripte – Styles gehören nach `assets/style.css`.
- Keine Zugangsdaten oder Schlüssel committen. Personenbezogene Daten nur, soweit sie
  für die Webseite freigegeben sind (siehe nächster Punkt).
- Jede HTML-Seite verlinkt im `<footer>` auf das Impressum (und, sobald vorhanden,
  auf die Datenschutzerklärung).
- Personenbezogene Daten im Impressum nur so übernehmen, wie sie vom Auftraggeber
  freigegeben wurden. Freigegeben sind derzeit: Name, Anschrift, E-Mail-Adresse.
  Die Telefonnummer ist ausdrücklich **nicht** zur Veröffentlichung freigegeben.
- Keine Inhalte erfinden: Texte, Kontaktdaten, Impressum und Datenschutzerklärung
  nur mit Angaben verwenden, die der Auftraggeber geliefert hat.

## Gestaltung

- Modernes, ruhiges Design: Karte mit leichtem Glas-Effekt vor weichen Farbflächen,
  Akzentverlauf Violett → Türkis, Systemschriften (keine Webfonts von außen).
- Alle Farben als CSS-Variablen in `:root` (`assets/style.css`); hellen und dunklen
  Modus (`prefers-color-scheme`) immer beide pflegen.
- Animationen nur per CSS und nur dezent; `prefers-reduced-motion` muss sie abschalten.
- Der Domainname wird auf den Seiten nicht angezeigt (Wunsch des Auftraggebers).
- Jede Änderung auf Smartphone-Breite (ca. 320–390 px) ohne horizontales Scrollen prüfen.

## Struktur

```
index.html          Startseite (derzeit: „Hier entsteht eine Webseite“)
impressum.html      Impressum (Angaben gemäß § 5 DDG)
assets/style.css    Gemeinsames Stylesheet
CLAUDE.md           Diese Hinweise
.nojekyll           Verhindert den Jekyll-Build bei GitHub Pages (nicht löschen)
```

## Lokale Vorschau

Die Seite kann direkt im Browser geöffnet werden (`index.html`). Für eine
Vorschau über HTTP genügt ein beliebiger statischer Webserver, z. B.:

```bash
python3 -m http.server 8000
```
