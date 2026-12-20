# REGELN.md — Farolux Onepager
Version: v0.1
Datum: 20.12.2026
Projekt: Farolux (GBP- und Sichtbarkeits-Service für Schweizer KMUs, später Österreich)

## Zielplattform & Hosting
- Statische Website (HTML, CSS, SVG) für GitHub Pages.
- Zielgeräte: Moderne Desktop- und Mobilbrowser (responsive, geprüft bei 1440px Desktop und 390px Mobile).
- Keine Build-Pipeline nötig, keine externen Tracker, keine Cookies, keine Drittanbieter-Fonts oder Analyse-Skripte (revDSG-freundlich).
- Kein Push und kein Live-Schalten auf farolux.ch ohne ausdrückliche Abnahme durch Aylx.

## Design & Assets (1:1 nach Aylx' Freigabe)
- Website-Richtung 5C: `/workspace/farolux-logos/farolux-website-5c-4d-hero-4c-lightbody.jpg`
- Logo-Hauptmotiv 8D: `/workspace/farolux-logos/farolux-logo-8d-APPROVED-hauptmotiv.jpg`
- Header-/Favicon-Optionen 6B & 6C: `/workspace/farolux-logos/farolux-logo-6b-header-option.jpg`, `/workspace/farolux-logos/farolux-logo-6c-header-option.jpg`
- Alle Grafiken und Icons als eigene, saubere 16-Bit-Pixel-Art-SVGs (`shape-rendering="crispEdges"`). Keine Stock-Bilder, keine modernen KI-Verläufe, kein Neon-Glow.
- Verboten: kein Auge, kein Wort «Ostschweiz», keine Ranking-, KI- oder Umsatz-Garantien, keine Fantasiezahlen oder erfundenen Referenzen.

## Sprache & Stil (Betriebsregel 12)
- Deutsch (de-CH): immer `ss` statt `ß`, per du, klar, konkret.
- Kein KI-Klang: keine Gedankenstriche (`—`) im Fliesstext, kein «nicht X, sondern Y», keine Dreiergruppen-Floskeln.

## Tests & Abnahme (Definition of Done)
- Automatische Checks: kein `ß`, kein `Ostschweiz`, keine Tracker, alle Pflichtstrings vorhanden, `prefers-reduced-motion` umgesetzt, keine Console-Errors.
- Playwright-Vorschau-Screenshots (Desktop Hero/Full, Mobile Hero/Full, Animationsvergleich).
- Prüfung in einer frischen Codex-Sitzung gegen Vorlagen 5C/8D und alle Vorgaben vor der Übergabe an Aylx.
