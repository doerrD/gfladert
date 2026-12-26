# Gfladert!

Ein satirisches Browserspiel, das in einem frei erfundenen Sipbachzell spielt. Autos fladern, Knödel werfen, Aufträge für Oma Resi erledigen. Eigene Figuren, Geschichte, Karte und Grafik. Privat gemacht, nicht kommerziell.

Im echten Leben: nix fladern.

## Spielen

Läuft im Browser am Handy und am PC. Es braucht keine Installation. Der Spielstand liegt nur im Browser des jeweiligen Geräts.

| Aktion | Handy | PC |
|---|---|---|
| Gehen, fahren | links ziehen | WASD |
| Einsteigen, aussteigen | Fladern / Raus | E |
| Knödel werfen | Knödel | F |
| Rennen, Drift | gedrückt halten | Leertaste |
| Bremse | Bremse | Umschalttaste |
| Hupe, Radio, Karte | Knöpfe, Karte antippen | H, R, M |

## Aufbau

- `site/` wird veröffentlicht: das Spiel in `index.html`, dazu die Musik
- `.github/workflows/pages.yml` stellt `site/` bei jedem Push auf `main` online

Lokal testen: `python -m http.server 8000 -d site`, dann http://localhost:8000 öffnen.

## Rechte

© 2026 Dominik. Alle Rechte vorbehalten.

Logo, Musik, Geräusche, Schriften und three.js gehören ihren jeweiligen Urhebern und stehen unter deren eigenen Bedingungen. Die Liste samt Lizenztexten steht in [site/THIRD-PARTY.md](site/THIRD-PARTY.md). Das Logo von Ebner Blechtechnik wird mit Erlaubnis verwendet.

Dorfplan, Figuren, Vereine und Geschichten sind frei erfunden.
