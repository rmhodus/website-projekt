# Audit Barrierefreiheit

Geprüft nach WCAG 2.2, Stufe A und AA, in Chrome (Playwright, headless) mit axe-core 4 (dieselbe Prüf-Engine wie accessibilitychecker.org und Lighthouse), dazu Prüfungen per Tastatur, Pixelmessung und Zoom. Alle 10 Seiten, je 320 und 1280 px, Light und Dark Mode, mit und ohne reduzierte Bewegung.

## Alle Seiten (11.12.2026, accessibilitychecker.org auf der Startseite: 78/100)

| Kriterium | Stufe | Prüfung | Ergebnis | Maßnahme |
|---|---|---|---|---|
| 1.3.1 Info and Relationships | A | accessibilitychecker.org / axe `p-as-heading` | nicht erfüllt: `<p class="footer-brand">FELLNESS</p>` sieht aus wie eine Überschrift, ist aber ein Absatz (alle 10 Seiten) | `<h2 class="footer-brand">`, Aussehen gleich: erledigt |
| 1.3.1 Info and Relationships | A (Best Practice) | accessibilitychecker.org / axe `region` | nicht erfüllt: Checkbox `#darkmode-toggle` stand vor `.site-wrapper`, außerhalb aller Landmarks | Checkbox in den `<header>`, CSS mit `.site-wrapper:has(#darkmode-toggle:checked)`: erledigt |

## Alle Seiten (12.12.2026)

| Kriterium | Stufe | Prüfung | Ergebnis | Maßnahme |
|---|---|---|---|---|
| alle automatisch prüfbaren A/AA-Kriterien | A/AA | axe-core, Regeln WCAG 2.0–2.2 A/AA, Best Practice, experimentell; 80 Kombinationen | erfüllt: 0 Verstöße | – |
| 1.1.1 Non-text Content | A | Name jedes Bildes im Tab **Accessibility** | erfüllt: alle Fotos mit beschreibendem Alt-Text, Sterne `aria-hidden` mit Text „5 von 5 Sternen“ | – |
| 1.4.1 Use of Color | A | ausgewählter Filter/Programm | erfüllt: Auswahl ist gefüllt **und** unterstrichen | – |
| 1.4.3 Contrast (Minimum) | AA | axe + Pixelmessung auf Musterflächen (index „Das Hotel“) | erfüllt: Fließtext 9,4:1, Überschrift 7,2:1; Dark Mode ≥ 6,5:1 | – |
| 1.4.4 Resize Text | AA | Schriftgröße 200 % bei 1280 px | nicht erfüllt: `wellness.html` Öffnungszeiten (`.schedule dd`) laufen 88 px aus der Karte; `buchung.html` E-Mail-Adresse 68 px aus der Seitenspalte | `.schedule` mit `minmax(0, …)` und `overflow-wrap: anywhere`, Umbruch für `mailto:`-Links: erledigt |
| 1.4.10 Reflow | AA | 320 px | erfüllt bis auf `wellness.html`: Bento-Karten 9 px breiter als der Inhalt | `.bento > * { min-width: 0; }`: erledigt |
| 1.4.11 Non-text Contrast | AA | Fokusrahmen und Feldrahmen im Color Picker | erfüllt: Fokus 10,3:1 (hell) / 9,5:1 (dunkel), Feldrahmen 7,3:1 | – |
| 1.4.12 Text Spacing | AA | Abstände nach WCAG bei 320 px | nicht erfüllt: `wellness.html` Bento 35 px (Wort „Schreibtischverspannung“), `buchung.html` Formular 10 px, `wellness-detail.html` 2 px zu breit | `min-width: 0` für Grid-Zellen, `overflow-wrap: break-word` in Bento-Karten, `.schedule` umbrechen: erledigt |
| 2.1.1 Keyboard | A | jede Seite nur mit `Tab`, `Leertaste`, Pfeiltasten | erfüllt: Menü, Dark Mode, Programme, Filter, FAQ, Formular bedienbar, keine Fokusfalle | – |
| 2.4.1 Bypass Blocks | A | `Tab`, `Enter`, `Tab` | erfüllt: erster Tab-Stopp „Zum Inhalt springen“ überspringt 8 Tab-Stopps in Header und Navigation | – |
| 2.4.7 Focus Visible | AA | mit `Tab` durch jede Seite | erfüllt: jeder Tab-Stopp hat einen 3-px-Rahmen; bei versteckten Checkboxen trägt das Label den Rahmen | – |
| 2.5.3 Label in Name | A | sichtbarer Text = Name (axe `label-content-name-mismatch`) | erfüllt | – |
| 2.5.8 Target Size | AA | axe `target-size` | erfüllt: Klickflächen mindestens 44 px | – |
| 3.1.1 Language of Page | A | `lang` im Quelltext | erfüllt: `lang="de"`, englische Wörter `lang="en"` | – |
| Bewegung | – | *prefers-reduced-motion: reduce* | erfüllt: alle Animationen nur in `@media (prefers-reduced-motion: no-preference)` | – |

## Offen (nur von Hand prüfbar)

- Screenreader-Durchlauf mit VoiceOver (macOS: `Cmd` + `F5`) auf Startseite und Buchung.
- Sprachsteuerung (macOS: Systemeinstellungen → Bedienungshilfen → Sprachsteuerung): „Klicke Zimmer“, „Klicke Aufenthalt buchen“. Der Dark-Mode-Schalter hat nur ein Symbol und heißt „Dunkles Design ein- oder ausschalten“; mit „Zeige Nummern“ erreichbar.
