# Newsletter Personalrat

Barrierearmes HTML-Grundgerüst für den Newsletter des Personalrats 57 (Kommunale Kinder-, Jugend- und Familienhilfe, Eigenbetrieb der Stadt Frankfurt am Main), optimiert für den Versand direkt aus Outlook.

## Inhalte

- `newsletter.html` – das Gerüst (Tabellen-Layout, Inline-CSS, 600 px breit)
- `logo-pr.png` – Logo des Personalrats

## Hinweise zur Verwendung

- Die Datei `newsletter.html` im Browser öffnen, Inhalt kopieren und in eine neue Outlook-Nachricht einfügen. Das Logo ggf. in Outlook erneut über „Bilder“ einfügen und den Alt-Text setzen.
- Platzhalter in eckigen Klammern `[ ... ]` sowie alle `example.org`-Links vor dem Versand ersetzen.
- Schrift Manrope mit Fallback Arial/Helvetica; Farben mit geprüften WCAG-Kontrasten (Dunkelblau `#0d278a`, Linkblau `#0032ff`, Hellgelb `#fdd574`). Orange und Hellblau nur dekorativ verwenden, nicht für Text.
- Termine als Liste statt als Datentabelle; Layout-Tabellen haben `role="presentation"`.
- Inhaltsverzeichnis „In dieser Ausgabe“ mit Sprunglinks zu den Abschnitten; jeder Abschnitt hat einen Rücklink „Zum Inhaltsverzeichnis“. Hinweis: Sprunglinks funktionieren in Outlook im Web und auf Mobilgeräten, das klassische Outlook für Windows unterstützt sie je nach Version nicht.
- Videos nur mit Untertiteln oder Transkript verlinken.
