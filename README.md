# Dienstantritt – Landingpage & Pflichtseiten (statische Website)

Statische Website (reines HTML/CSS, **kein** Build-Tool, **kein** Framework) für die
Marketing-Landingpage und die rechtlich erforderlichen Seiten der App „Dienstantritt".

> Dieser Ordner ist bewusst **getrennt** vom Flutter-App-Code (`lib/`) und vom
> Flutter-`web/`-Build-Output-Ordner, um Kollisionen zu vermeiden. Erstellt vom
> landing-page-engineer. Doku: `.appagent/artifacts/landing-page.md`.

## Inhalt

| Datei | Zweck |
|---|---|
| `index.html` | Marketing-Landingpage (Hero, Features, Transparenz, FAQ, Store-Badges) |
| `datenschutz.html` | DSGVO-Datenschutzerklärung (Betreiberdaten eingesetzt; externe Schlussprüfung empfohlen) |
| `impressum.html` | Impressum nach § 5 DDG + § 18 Abs. 2 MStV (Betreiberdaten eingesetzt, B-1 erledigt) |
| `support.html` | Support & Kontakt + FAQ |
| `datenloeschung.html` | Daten & Löschung (Store-Anforderung „Account Deletion") |
| `assets/styles.css` | Designsystem-Stylesheet (Tokens aus design-spec §3) |
| `assets/logo.svg` | Platzhalter-Markenzeichen (Richtung A); finales Icon = technical-artist |
| `app-ads.txt` | AdMob-Autorisierung (Publisher-ID-Platzhalter) |
| `.well-known/apple-app-site-association` | iOS Universal Links (Template, optional) |
| `.well-known/assetlinks.json` | Android App Links (Template, optional) |
| `.nojekyll` | erzwingt Auslieferung des `.well-known`-Ordners durch GitHub Pages |
| `robots.txt` | Crawler-Steuerung / Sitemap-Platzhalter |

## Lokal ansehen

```bash
cd web/landing
python3 -m http.server 8080
# http://localhost:8080 im Browser öffnen
```

## Hosting (Empfehlung)

Eigenes **öffentliches** Repo `dienstantritt-web` mit GitHub Pages (passend zur Split-Architektur
ADR-22: Code-Repo bleibt privat). Details und Deploy-Schritte: `.appagent/artifacts/landing-page.md`.

## Vor Veröffentlichung zu füllen

- Pflichtseiten (Impressum/Datenschutz/Support/Datenlöschung): **Betreiberdaten eingesetzt,
  Platzhalter entfernt** (Stand 2026-06-01, legal-advisor). B-1 erledigt.
- Store-Badges in `index.html`: echte Store-Links nach Freigabe.
- `app-ads.txt`: echte AdMob-Publisher-ID.
- `.well-known/*`: App-IDs / Zertifikats-Fingerprints (nur falls App-Links genutzt).
- Kanonische Domain in `<link rel="canonical">`, OG-`og:image`, `robots.txt`-Sitemap.

**Rechtstexte sind final von legal-advisor freizugeben.**
