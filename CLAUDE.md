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

## Pflege
- Neuer Termin: Startseite (Kasten im Bild, Portugal-Kachel) und angebote.html (Portugal, Beschreibung im Kopf).
- Design, Bilder und style.css nicht ohne ausdrücklichen Auftrag ändern.
- Vor jedem Push die Freigabe von Bettina einholen.
- _redirects leitet die alten STRATO-Adressen weiter. .assetsignore hält interne Dateien von der Website fern.

## Hosting
- Repo: https://github.com/haskamp/website-erzaehle-dich.git (Branch main)
- Cloudflare Workers (statische Dateien) via GitHub, Branch main: website-erzaehle-dich.haskamp-lennard.workers.dev
- Domain bleibt bei STRATO (Registrar). Nameserver bei STRATO auf Cloudflare umstellen; in Cloudflare alte A/AAAA-Einträge löschen, Custom domain beim Worker hinzufügen.
- E-Mail-Einträge unbedingt behalten (MX, SRV `_autodiscover`, TXT/DKIM/DMARC, CNAME `autoconfig` auf "DNS only").
- Rollback: Nameserver bei STRATO zurückstellen.
