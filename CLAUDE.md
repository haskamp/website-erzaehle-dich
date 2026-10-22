# Erzähl dich – Website (erzaehldich-portugal.de)

Statische Website für die Workshops "Erzähl dich – Schreiben in Portugal" (Bettina Haskamp und Susanne Tenzler-Heusler). Reines HTML/CSS/Vanilla-JS, kein Build-Schritt. Die HTML-Dateien sind die Quelle.

## Struktur
- index.html, angebote.html, ueber-uns.html, stimmung-und-stimmen.html, kontakt.html, impressum.html, datenschutz.html
- style.css (Farben als CSS-Variablen oben), main.js (nur mobiles Menü)
- fonts/ (Karla, Lora lokal), images/ (WebP, max. 1600 px)

## Regeln
- Keine Cookies, kein Tracking, keine externen Fonts/CDNs, keine Frameworks.
- Anrede "du/euch", warmer, ruhiger Ton. Zielgruppe: Menschen, die ihre Geschichte aufschreiben wollen (oft älter).
- Barrierefreiheit: Fließtext ≥ 19 px, Zeilenhöhe 1,6, Tap-Ziele ≥ 48 px, sichtbarer Fokus, AA-Kontrast, Alt-Texte, Skip-Link, reduced-motion beachten.
- Kontakt per mailto mit Betreff (kein Formular, kein Backend). Aktuelle Adresse: info@bettina-haskamp.de.
- Farben: warmes Blau (--blue, --sky) und Gelb (--sun, --butter) auf Creme.

## Offene Punkte (`.todo`-Markierungen im HTML suchen: `grep -rn 'class="todo"' *.html`)
- Neue Termine/Starttermine und finale Texte (Über uns, Stimmen) werden nachgeliefert.
- Impressum: Umsatzsteuer klären (§ 19 UStG vs. Preise "zzgl. MwSt."), Mitanbieterin Susanne Tenzler-Heusler / Brandvorwerk-PR klären. Impressum und Datenschutz rechtlich prüfen lassen.
- Videos (YouTube-IDs) und Social-Links fehlen; Datenschutz-Abschnitt YouTube nur gültig, wenn Videos eingebunden werden.
- Echtes Logo (Welle/Stift laut Flyer) fehlt, aktuell Wortmarke.
- Einwilligung der abgebildeten Personen (Recht am eigenen Bild) und Buchcover in Fotos prüfen; Bildzuordnung (Team = team-terrasse, team-unterlagen) bei Bedarf ändern.
- Kontakt-Adresse bestätigen (alt: schreibretreat@brandvorwerk-pr.de).

## Hosting
- Repo: https://github.com/haskamp/website-erzaehle-dich.git (Branch main)
- Cloudflare Pages via GitHub: Production branch main, Framework None, Build command leer, Output directory `/`.
- Domain bleibt bei STRATO (Registrar). Nameserver bei STRATO auf Cloudflare umstellen; in Cloudflare alte A/AAAA-Einträge löschen, Custom domain im Pages-Projekt hinzufügen (setzt CNAME auf `<projekt>.pages.dev`).
- E-Mail-Einträge unbedingt behalten (MX, SRV `_autodiscover`, TXT/DKIM/DMARC, CNAME `autoconfig` auf "DNS only").
- Rollback: Nameserver bei STRATO zurückstellen.
