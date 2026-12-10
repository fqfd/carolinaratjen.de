# Hinweise für Claude-Sessions in diesem Repository

Dieses Repository enthält die Webseite **carolinaratjen.de**. Die Seite soll später
Yoga und psychologische Beratung vorstellen. Inhalte dazu liefert der Auftraggeber –
bis dahin keine Texte, Angebote, Preise oder Bilder dazu erfinden.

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

## Branches und Ablauf

| Branch | Zweck | Ausgeliefert über |
|---|---|---|
| `main` | Produktion (Standard-Branch) | Plesk (Produktivseite) |
| `testing` | Vorschau und Abnahme | GitHub Pages: https://fqfd.github.io/carolinaratjen.de/ |

Verbindlicher Ablauf für jede Änderung:

1. Änderungen kommen **immer zuerst nach `testing`** (committen und nach `testing` pushen).
   Nie direkt nach `main`.
2. Danach dem Auftraggeber **immer den Vorschau-Link** ausgeben:
   https://fqfd.github.io/carolinaratjen.de/ – bei Änderungen an einer bestimmten Seite
   zusätzlich deren direkten Link (z. B. https://fqfd.github.io/carolinaratjen.de/impressum.html).
   Hinweis: GitHub Pages braucht nach dem Push oft einige Minuten, bis der neue Stand sichtbar ist.
3. Dann **fragen, ob `testing` nach `main` gemergt werden soll**.
4. Nach `main` nur nach ausdrücklicher Bestätigung durch den Auftraggeber, und nur den
   geprüften Stand von `testing` (Fast-Forward von `testing` nach `main`).

Weitere Regeln:

- Keine weiteren Branches dauerhaft auf GitHub anlegen. Falls die Umgebung einen
  Arbeits-Branch (z. B. `claude/…`) vorgibt, ihn nach der Übernahme nach `testing` auf
  GitHub wieder löschen.
- Auf `main` und `testing` keine Historie umschreiben (kein Force-Push, kein Rebase).
- Auch `testing` ist öffentlich (Repository und Pages-Vorschau). Vertrauliches gehört
  auf keinen Branch.
- Wie `main` auf den Plesk-Server gelangt, ist hier noch nicht dokumentiert. Keine
  automatische Auslieferung (z. B. Git-Anbindung in Plesk, Webhooks, GitHub Actions)
  einrichten oder voraussetzen ohne ausdrückliche Freigabe durch den Auftraggeber.

## Sicherheit und Datenschutz

- **Das Repository ist öffentlich** und wird über GitHub Pages ausgeliefert
  (Vorschau: https://fqfd.github.io/carolinaratjen.de/, Quelle: Branch `testing`, Ordner `/`).
  Alles, was committet wird – auch in der Historie – ist für jeden sichtbar.
  Daher nichts committen, was nicht veröffentlicht werden darf (Entwürfe mit
  vertraulichem Inhalt, interne Notizen, Kundendaten, Zugangsdaten).
- Die Content-Security-Policy im `<meta>`-Tag jeder HTML-Seite beibehalten
  (`default-src 'none'; style-src 'self'; img-src 'self'; font-src 'self'; ...`). Bei neuen
  Asset-Typen die Policy nur so weit wie nötig erweitern, niemals `'unsafe-inline'`, `'unsafe-eval'` oder fremde Domains.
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

## Gestaltung (Hallmark, Theme „Hedgerow“)

Das Design folgt dem Skill **Hallmark** (https://github.com/nutlope/hallmark,
geprüfter Stand: Commit `04977e1`), Theme **Hedgerow**, Farbvariante `hedge`.

- Immer dunkel: **tiefes Rot** als Grund, Cremeweiß als Schrift, ein helles Rosé
  als einziger Akzent (Wunsch der Auftraggeberin, Dez. 2026; ursprünglich Hedgerow-Grün).
  Die roten Farbwerte stehen als Token-Überschreibung oben in `assets/style.css`;
  `<meta name="theme-color">` passend halten. Es gibt bewusst **keinen** hellen Modus.
- Schriften: **Prata** (Überschriften, nur Gewicht 400) und **Manrope** (Text).
  Beide liegen in `assets/fonts/` und stehen unter der SIL Open Font License 1.1
  (`assets/fonts/OFL-*.txt` – die Lizenzdateien nicht entfernen).
  **Niemals** Google Fonts, Fontshare o. Ä. einbinden, auch wenn Hallmark das vorschlägt.
  Neue Schriften nur nach Lizenzprüfung (Selbsthosten muss erlaubt sein).
- `assets/tokens.css` und `assets/base.css` stammen aus `theme.mjs scaffold hedgerow`
  und werden nicht von Hand umgebaut (Farbänderungen als Überschreibung in `style.css`). Seitenspezifisches steht in `assets/style.css`.
- Die ersten Zeilen von `assets/style.css` sind der Hallmark-Stempel; bei
  Designänderungen aktualisieren.
- Hallmark-Regeln, die hier gelten: alle Farben/Schriften über Tokens, kein
  `transition: all`, `overflow-x: clip` statt `hidden`, kein Eyebrow/Label in
  gesperrten Großbuchstaben, keine Statuspunkte, keine Pfeile direkt am Linktext,
  kein Lila-Blau-Verlauf, keine erfundenen Zahlen/Zitate/Logos.
- Was Hallmark sonst mitbringt, aber hier **nicht** erlaubt ist: das Bild-Slot-Skript
  (`hallmarkSlots`), Bilder von fremden Servern, Canvas-/JS-Effekte.
- Der Domainname wird auf den Seiten nicht angezeigt (Wunsch des Auftraggebers).
- Vor jedem Commit prüfen: Linter ohne Fehler, kein horizontales Scrollen bei 320–390 px.

Linter ausführen (Hallmark außerhalb des Repositorys klonen; der Linter schreibt
einen Ordner `.hallmark/` ins aktuelle Verzeichnis, der nicht committet wird):

```bash
git clone https://github.com/nutlope/hallmark.git /tmp/hallmark
```

```bash
node /tmp/hallmark/skills/hallmark/scripts/sloplint.mjs index.html impressum.html --genre editorial
```

## Struktur

```
index.html          Startseite (derzeit: „Hier entsteht eine Webseite“)
impressum.html      Impressum (Angaben gemäß § 5 DDG)
assets/style.css    Seiten-Stylesheet (Hallmark-Stempel, importiert tokens.css und base.css)
assets/tokens.css   Hedgerow-Farben, Schriften, Abstände (aus Hallmark-Scaffold)
assets/base.css     Grundregeln (aus Hallmark-Scaffold)
assets/fonts/       Prata und Manrope (woff2) mit OFL-Lizenzdateien
CLAUDE.md           Diese Hinweise
.gitignore          Hält .hallmark/ (Linter-Ausgabe) aus dem Repository
.nojekyll           Verhindert den Jekyll-Build bei GitHub Pages (nicht löschen)
```

## Lokale Vorschau

Die Seite kann direkt im Browser geöffnet werden (`index.html`). Für eine
Vorschau über HTTP genügt ein beliebiger statischer Webserver, z. B.:

```bash
python3 -m http.server 8000
```
