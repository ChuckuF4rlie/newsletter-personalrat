# Newsletter Personalrat

Barrierearmes HTML-Grundgerüst für den Newsletter des Personalrats 57 (Kommunale Kinder-, Jugend- und Familienhilfe, Eigenbetrieb der Stadt Frankfurt am Main), optimiert für den Versand direkt aus Outlook.

## Inhalte

- `generator.html` – Bildschirm-Oberfläche zum Erstellen neuer Ausgaben (siehe unten)
- `newsletter.html` – das Gerüst als Referenz und zum direkten Bearbeiten (Tabellen-Layout, Inline-CSS, 600 px breit)
- `logo-pr.png` – Logo des Personalrats

## Newsletter-Generator (für Redaktion ohne HTML-Kenntnisse)

1. `generator.html` im Browser öffnen (Doppelklick, keine Installation, funktioniert offline).
2. Ausgabe, Abschnitte, Termine, Links und bei Bedarf die Mitgliederliste (Name und Funktion) eintragen. Die Kontaktdaten (Adresse, Telefon, E-Mail) sind fest hinterlegt und werden automatisch ausgegeben. Bei Fotos ist ein Alt-Text Pflicht; das Formular weist auf fehlende Angaben hin. Pro Foto lassen sich die Anzeigegröße (200/350/552 px), eine Quellenangabe (erscheint als Bildunterschrift „Foto: …“) und ein Link zur Vollansicht hinterlegen. Damit Empfänger die Vollansicht per Klick öffnen können, muss das Foto unter einer für sie erreichbaren Adresse liegen (z. B. Intranet); ohne diesen Link funktioniert die Vollansicht nur in der lokalen Browser-Vorschau.
3. „Newsletter erzeugen“ klicken, dann die HTML-Datei herunterladen. Logo, Fotos und die erzeugte Datei in einen gemeinsamen Ordner legen.
4. Optional die Foto-Liste (TXT) herunterladen: Sie nennt je Foto die Datei, den Abschnitt und den Alt-Text für das manuelle Einfügen in Outlook.
5. Erzeugte Datei im Browser öffnen, alles kopieren, in Outlook einfügen (Details oben unter „Hinweise zur Verwendung“).

Feste Bestandteile (Logo, Impressum, Farben, Grundstruktur) sind im Generator hinterlegt und im Formular nicht veränderbar. Stammdaten pflegt eine administrierende Person direkt in `generator.html` (Konstanten `LOGO_SRC`, `LOGO_ALT`, `PR_ADRESSE_HTML`, `PR_TELEFON`, `PR_EMAIL`, `IMPRESSUM_HTML`, `IMPRESSUM_KONTAKT_HTML`, `FUSS_LINKS_HTML` im Script-Block `newsletter-builder`). Die Kontaktdaten sind hinterlegt: Bernhard-Grzimek-Allee 12-14, 60316 Frankfurt am Main, Telefon 069/ 212-37835, E-Mail 57.Personalrat@stadt-frankfurt.de. Sie gelten für jede Ausgabe. Weitere Platzhalter: `[Name, Funktion]` im Impressum sowie die `example.org`-Links (Impressum, Datenschutz, Abmelden) in `FUSS_LINKS_HTML` bzw. `newsletter.html`.

## Hinweise zur Verwendung

- Die Datei `newsletter.html` im Browser öffnen, Inhalt kopieren und in eine neue Outlook-Nachricht einfügen. Das Logo ggf. in Outlook erneut über „Bilder“ einfügen und den Alt-Text setzen.
- Platzhalter in eckigen Klammern `[ ... ]` sowie alle `example.org`-Links vor dem Versand ersetzen.
- Schrift Manrope mit Fallback Arial/Helvetica; Farben mit geprüften WCAG-Kontrasten (Dunkelblau `#0d278a`, Linkblau `#0032ff`, Hellgelb `#fdd574`). Orange und Hellblau nur dekorativ verwenden, nicht für Text.
- Termine als Liste statt als Datentabelle; Layout-Tabellen haben `role="presentation"`.
- Inhaltsverzeichnis „In dieser Ausgabe“ mit Sprunglinks zu den Abschnitten; jeder Abschnitt hat einen Rücklink „Zum Inhaltsverzeichnis“. Hinweis: Sprunglinks funktionieren in Outlook im Web und auf Mobilgeräten, das klassische Outlook für Windows unterstützt sie je nach Version nicht.
- Videos nur mit Untertiteln oder Transkript verlinken.
