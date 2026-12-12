# Anforderungen an die Barrierefreiheit

Gilt für jede Seite von FELLNESS. Maßstab ist die WCAG 2.2: Stufe A ist Pflicht, Stufe AA ist das Ziel (Vorgabe DHBW Webseiten-Projekt). Jede Anforderung nennt ein Erfolgskriterium und eine Prüfung.

| Kriterium | Anforderung | Prüfung |
|---|---|---|
| 1.1.1 Non-text Content (A) | Jedes Bild mit Inhalt hat einen Alt-Text, der den Inhalt nennt. Ein Bild ohne Inhalt hat `alt=""`, Sterne und Symbole haben `aria-hidden="true"` und einen Text für Screenreader. | Im Tab **Accessibility** hat jedes Bild mit Inhalt einen Namen. |
| 1.3.1 Info and Relationships (A) | Jedes Feld hat ein Label. Überschriften, Listen, Tabellen und Landmarks (`header`, `nav`, `main`, `footer`) sind mit den passenden Elementen ausgezeichnet. Text, der wie eine Überschrift aussieht, ist eine Überschrift. | Im Tab **Accessibility** hat jedes Feld einen Namen; axe meldet keine Inhalte außerhalb von Landmarks. |
| 1.4.1 Use of Color (A) | Farbe ist nie das einzige Merkmal einer Information. Ausgewählte Filter und Programme sind zusätzlich unterstrichen. | Mit **Emulate vision deficiencies: Deuteranopia** ist jede Information erkennbar. |
| 1.4.3 Contrast (Minimum) (AA) | Text hat mindestens 4,5:1 Kontrast zum Hintergrund, großer Text 3:1. | Kontrast im Tooltip des **Inspect mode**, im Light Mode und im Dark Mode |
| 1.4.4 Resize Text (AA) | Bei 200 % Zoom und bei 200 % Schriftgröße geht kein Inhalt verloren. | Zoom 200 % in Chrome; Firefox: *Ansicht → Zoom → Nur Text zoomen* |
| 1.4.10 Reflow (AA) | Bei 320 px Breite (entspricht 400 % Zoom) gibt es keinen waagerechten Scrollbalken. Ausnahme: Tabellen scrollen in ihrem eigenen Rahmen. | Device Toolbar 320 px |
| 1.4.11 Non-text Contrast (AA) | Rahmen von Feldern und Buttons und der Fokusrahmen haben mindestens 3:1 zur angrenzenden Fläche. | Farbe probeweise als Textfarbe setzen und den Kontrast im Color Picker ablesen |
| 1.4.12 Text Spacing (AA) | Mit größerem Zeilen-, Absatz-, Buchstaben- und Wortabstand läuft kein Text aus seinem Kasten. | Text-Spacing-Bookmarklet bei 320 px |
| 2.1.1 Keyboard (A) | Jede Funktion ist mit der Tastatur bedienbar: Menü, Dark Mode, Programm-Auswahl, Bewertungsfilter, FAQ, Formular. | Jede Seite ohne Maus bedienen |
| 2.3.3 Animation from Interactions (AAA, freiwillig) | Bei „Bewegung reduzieren“ im System läuft keine Animation. | DevTools → Rendering → *prefers-reduced-motion: reduce* |
| 2.4.1 Bypass Blocks (A) | Der erste Tab-Stopp ist ein Link zum Hauptinhalt. | Seite neu laden, `Tab`, `Enter`, `Tab`: Der Fokus steht auf dem ersten Link im Hauptinhalt. |
| 2.4.2 Page Titled (A) | Jede Seite hat einen eigenen, beschreibenden `<title>`. | Tab-Titel im Browser |
| 2.4.7 Focus Visible (AA) | Jedes Element mit Fokus hat einen sichtbaren Rahmen. | Mit `Tab` durch die Seite: Der Fokus ist auf jedem Tab-Stopp zu sehen. |
| 2.5.3 Label in Name (A) | Der sichtbare Text eines Bedienelements steckt in seinem Namen, damit Sprachsteuerung („Klicke Zimmer“) funktioniert. | macOS Sprachsteuerung bzw. Windows Sprachzugriff: jeden Link mit seinem sichtbaren Text ansagen |
| 2.5.8 Target Size (Minimum) (AA) | Klickflächen sind mindestens 24 × 24 px groß (bei uns 44 px). | axe-Regel `target-size` |
| 3.1.1 / 3.1.2 Language (A/AA) | `lang="de"` auf jeder Seite, englische Wörter mit `lang="en"`. | Quelltext |
| 3.3.2 Labels or Instructions (A) | Pflichtfelder sind im Label mit * markiert und oben erklärt. | Formular auf `buchung.html` |
