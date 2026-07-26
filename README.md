# Temporäre Paromaró-Website

Die Wortmarke wird als echte SVG-Grafik eingebunden.

## Schrift

Im CSS ist `Suisse Int'l` als bevorzugte Schrift angegeben. Damit sie auf der
öffentlichen Website tatsächlich für alle Besucher erscheint, werden lizenzierte
Webfont-Dateien benötigt, am besten im Format `.woff2`.

Ohne eingebundene Webfonts nutzt der Browser automatisch:
Helvetica Neue → Helvetica → Arial.

Sobald die Webfont-Dateien vorhanden sind, können sie in einem Ordner `fonts`
abgelegt und über `@font-face` in `styles.css` eingebunden werden.

## Dateien

- `index.html`
- `styles.css`
- `assets/logo.svg`
- `assets/ast-1.svg`
- `assets/ast-2.svg`
