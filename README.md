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
| `app-ads.txt` | AdMob-Autorisierung mit produktiver Publisher-ID |
| `sitemap.xml` | Sitemap für die fünf öffentlichen HTML-Seiten |
| `.well-known/apple-app-site-association` | iOS Universal Links (Template, optional) |
| `.well-known/assetlinks.json` | Android App Links (Template, optional) |
| `.nojekyll` | erzwingt Auslieferung des `.well-known`-Ordners durch GitHub Pages |
| `robots.txt` | Crawler-Steuerung / Sitemap-Platzhalter |

## Lokal ansehen

```bash
cd dienstantritt-web
python3 -m http.server 8080
# http://localhost:8080 im Browser öffnen
```

## Hosting (Empfehlung)

Eigenes **öffentliches** Repo `dienstantritt-web` mit GitHub Pages (passend zur Split-Architektur
ADR-22: Code-Repo bleibt privat). Details und Deploy-Schritte: `.appagent/artifacts/landing-page.md`.

## Veröffentlichungsstand

- Pflichtseiten (Impressum/Datenschutz/Support/Datenlöschung): **Betreiberdaten eingesetzt,
  Platzhalter entfernt** (Stand 2026-06-01, legal-advisor). B-1 erledigt.
- Der iOS-Store-Badge verlinkt die veröffentlichte App; Google Play bleibt bis zur Veröffentlichung als „bald" markiert.
- `app-ads.txt` enthält die produktive AdMob-Publisher-ID.
- `.well-known/*`: App-IDs / Zertifikats-Fingerprints (nur falls App-Links genutzt).
- Canonical-, Open-Graph- und Sitemap-URLs zeigen auf die aktuelle GitHub-Pages-Domain.

**Rechtstexte sind final von legal-advisor freizugeben.**
