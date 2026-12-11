# UNMASK Rechtsseite

> **ENTWURF – NICHT VERÖFFENTLICHEN**
>
> Diese statische Seite enthält die vorbereiteten Rechtstexte. Sie darf erst nach anwaltlicher Prüfung und Entfernung des Entwurfsbanners veröffentlicht werden.

## Vorschau-Deployment

Entwurf mit `noindex` und Entwurfsbanner:

https://louchenn.github.io/unmask-legal/

## Lokale Vorschau

```bash
cd legal-site
python3 -m http.server 8080
```

Dann öffnen: `http://localhost:8080/`

## Veröffentlichung ohne eigene Domain

Geeignet sind:

- Netlify
- Cloudflare Pages
- GitHub Pages (separates öffentliches Repository nur für die Rechtsseite)

Die App-Store-URLs wären dann z. B.:

- Datenschutz: `https://<projekt>.netlify.app/privacy.html`
- Support: `https://<projekt>.netlify.app/support.html`
- Impressum: `https://<projekt>.netlify.app/imprint.html`

## Vor Veröffentlichung entfernen

1. Entwurfsbanner in allen HTML-Dateien
2. `<meta name="robots" content="noindex,nofollow">`
3. `robots.txt` mit `Disallow: /`
4. Hinweis „Entwurf“ im Footer

## Wichtig

- Keine echten Gesundheitsdaten auf der Seite.
- Keine Begleitcodes oder Tokens veröffentlichen.
- Keine Rechtsseite ohne anwaltliche Prüfung live schalten.
