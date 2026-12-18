# Übergabe Bewerberseite Vertriebstrainer · TripleA Trainer®

Stand: 18.12.2026 · erstellt von AVA (Claude) · für die Weiterbearbeitung durch ChatGPT

---

## 1  Dein Auftrag

Du übernimmst eine fertige, live geschaltete Bewerberseite. Überarbeite sie so, dass sich so viele passende Menschen wie möglich mit so wenig Hürden wie möglich bewerben. Das Ergebnis soll **intuitiver, professioneller und bewerberfreundlicher** sein.

**Was du verbessern sollst**

1. **Hürden senken.** Jeder Klick und jedes Feld muss sich lohnen. Prüfe, was weg kann, was optional werden kann und was sich automatisch erledigen lässt. Die meisten Besucher kommen am Handy aus der Instagram- oder LinkedIn-App.
2. **Erster Bildschirm.** Wer kommt, sieht sofort: Worum geht es, passt das zu mir, und hier kann ich mich bewerben. Das Formular bleibt ganz oben.
3. **Formular mit Liebe.** Klare Führung, freundliche Mikrotexte und spürbares Feedback bei Hover, Klick, Fokus und Fehlern. Dazu eine Erfolgsmeldung, die sich gut anfühlt. Nichts darf überlappen oder abgeschnitten sein, auf keiner Bildschirmbreite von 320 bis 1920 Pixel.
4. **Vertrauen.** Persönliche Ansprechpartnerin (Steffi Leonhardt), Datenschutz verständlich, keine leeren Versprechen.
5. **Qualität.** Barrierefreiheit (Tastatur, Fokus, Kontraste, `prefers-reduced-motion`) und schnelle Ladezeit. Keine externen Dienste, die Daten an Dritte schicken (keine Google Fonts, kein Tracking).

**Was du nicht ändern darfst** (sonst kommen keine Bewerbungen mehr an)

- Die **Webhook-Adresse** in `CONFIG.webhookUrl`.
- Die **Feldnamen**, die per `FormData` an make.com gehen (siehe Kapitel 5). Neue Felder darfst du ergänzen; bestehende Namen bleiben.
- Das Format: `multipart/form-data`, Dateien als `datei_1` bis `datei_5`, dazu `dateien_anzahl` als Zahl. Das make.com-Szenario zählt die Dateien über `dateien_anzahl`.
- Die **Obergrenze von 4,5 MB** für alle Dateien zusammen. make.com nimmt pro Aufruf höchstens 5 MB an.
- Die **Texte aus der Ausschreibung** (Kapitel 3) bleiben im Wortlaut. Neu formulieren darfst du nur deine eigenen Mikrotexte (Hinweise, Fehlermeldungen, Schrittüberschriften).

**Was du lieferst**

- Die komplette neue `index.html` als eine Datei, dazu geänderte oder neue Dateien in `assets/`.
- Eine kurze Liste: was geändert wurde und warum.
- Die Pfade der Assets bleiben relativ (`assets/...`), damit die Seite auf GitHub Pages läuft.

---

## 2  Was es gibt und wo es liegt

| Was | Wo |
|---|---|
| Live-Seite (Vorschau und Betrieb) | https://wertschafter.de/triplea-bewerbung/ |
| Öffentlicher Link (nach Weiterleitung) | https://tripleatrainer.de/bewerbungen → leitet auf die Live-Seite weiter |
| Quellcode | GitHub: https://github.com/wertschafter/triplea-bewerbung (Branch `main`, GitHub Pages aus dem Hauptordner) |
| Seite | `index.html`: HTML, CSS und JavaScript in einer Datei, ohne Build-Schritt |
| Schriften und Bilder | `assets/fonts/` (Barlow Semi Condensed, OFL-Lizenz), `assets/img/` (Logos, Bildbalken, Vorschaubild für Social Media, App-Symbol) |
| Mailvorlagen (Kopie) | `mails/`. Aktiv sind die Fassungen im make.com-Szenario. |
| make.com-Szenario | „TripleA · Bewerberseite Vertriebstrainer“, ID 9277640, Team „My Team“, Zone eu1 |
| Ablage der Bewerbungen (geplant) | SharePoint „Trainertausch“ › Freigegebene Dokumente › Officetausch › Trainer › Ausschreibungen › Eingang Bewerbungen |
| Ausschreibung, Funnel, Post-Texte | SharePoint › Officetausch › Trainer › Ausschreibungen (`261216_TripleA_Ausschreibung_Vertriebstrainer.docx`, `261216_Recruiting_Funnel_und_Redaktionsplan_Kennenlerntag.docx`) |

---

## 3  Inhalt und Sprache

**Zielgruppe:** Menschen mit Erfahrung im Finanzwesen, in der Beratung oder im Vertrieb. Gesucht werden freiberufliche Vertriebstrainer (m/w/d) für Banken und Sparkassen, bundesweit.

**Ton:** Du-Form, klar, direkt, warm. Keine Floskeln.

**Verbindliche Sprachregeln**
- **Niemals gendern.** Also „Berater“, „Trainer“, „Mitarbeiter“, „Teilnehmer“. Kein Sternchen, kein Doppelpunkt, keine Paarformen, keine Partizipien wie „Mitarbeitende“. „(m/w/d)“ steht nur dort, wo die Stelle genannt wird.
- Schreibweise: **TripleA Trainer®**, ohne Leerzeichen zwischen „Triple“ und „A“. Ausnahme ist der Satz aus der Ausschreibung: „Vier Gründe, mit Triple A Group vor die Gruppe zu treten.“
- Nicht verwenden: „jederzeit“ (als Versprechen von Verfügbarkeit), „begrüßen zu dürfen“, „wir möchten“, „uns ist wichtig“.
- „Abnahmegarantie“ steht bewusst **nicht** auf der Seite, bis geklärt ist, ob sie im Trainervertrag steht. Im Schritt „Dein Einsatz“ heißt es daher nur „Planbarkeit für dich.“
- Kontakt: Steffi Leonhardt, Büronummer +49 6841 187 347-0, office@tripleatrainer.de. Keine Handynummer.

**Texte im Wortlaut der Ausschreibung (nicht umformulieren)**
- Überschrift: „Vertrieb kannst du. Jetzt bring es anderen bei.“
- „Freiberufliche Vertriebstrainer (m/w/d) für Banken und Sparkassen. Bundesweit.“
- „Du kennst den Moment, wenn ein Kunde wirklich zuhört, und weißt, welche Frage an welcher Stelle ein Gespräch dreht. Stell dir vor, ein ganzer Raum voller Berater kann das auch … Dank dir.“
- „Starten mit TripleA geht nur mit: Erfahrung im Finanzwesen, in der Beratung oder im Vertrieb. Ob du schon trainierst oder noch selbst beim Kunden sitzt: Beides passt.“
- Vier Gründe 01 bis 04, „Dein Weg“ mit vier Schritten (Was / Wie / Warum), „Passt das zu dir?“ mit zwei Listen, Schlusssatz „Schieb deine Karriere nicht auf die lange Bank. Willkommen bei der Trainerbank.“ Alles steht so in der aktuellen `index.html`.

**Kennenlerntag:** Samstag, 30.01.2027, 10 bis 16 Uhr, TripleA Zentrale, Sieberstraße 2, 66424 Homburg. Im Skript unter `CONFIG.event` hinterlegt. Hinweis, Frage und Countdown verschwinden nach dem Termin automatisch.

---

## 4  Gestaltung (TripleA Corporate Design)

| Farbe | Hex | Einsatz |
|---|---|---|
| Dunkelblau | `#283B65` | Überschriften, Flächen, Formularkopf, Buttons |
| Mittelblau | `#6377A2` | zweite Ebene, Symbole, Hinweise |
| Royalblau | `#273583` | sparsam: Fokus, „blauer Faden“, Logo-Blau |
| Terrakotta | `#CB6E58` | Signalfarbe: Absenden, erledigte Schritte, Fehler |
| Warmgrau | `#AFA69A` | Nebeninfos |
| Hellgrau | `#CAC4BC` | ruhige Flächen |
| Sand | `#F3EFEC` / `#E8E4DF` | Hintergrund |

- **Schrift:** Arial Nova Cond Light (TripleA-Hausschrift; wo installiert, wird sie genutzt). Als Ersatz ist **Barlow Semi Condensed** aus `assets/fonts/` eingebunden. Keine Schriften von Google laden (Datenschutz).
- **Logo:** `assets/img/logo-color-300.png` auf hellem Grund, `logo-white-300.png` auf dunklem Grund. Immer transparent, nie auf weißem Kasten.
- **Bildwelt:** Trainingsfoto in drei schrägen Balken nach der Form des Logos (`bar1–3.webp`). Sie fahren beim Laden einzeln ein. Die Balken liegen **nie hinter Text**: Auf Bildschirmen unter 1100 Pixel Breite sind sie ausgeblendet.
- **Leitmotiv „blauer Faden“:** Fortschrittslinie oben beim Scrollen, Linie unter dem aktiven Feld, Fortschritt im Formular.

---

## 5  Technik der Seite

**Aufbau `index.html`:** Kopfzeile → erster Bildschirm (links Botschaft, rechts Formularkarte; am Handy Überschrift → Formular → Text) → Voraussetzung → Vier Gründe → Dein Weg → Passt das zu dir? → Abschluss mit Kontakt → Fußzeile.

**Formular in drei Schritten**
1. Kontakt: Vorname*, Nachname*, E-Mail*, Telefon*, Ort (optional), LinkedIn-Profil (optional)
2. Erfahrung: „Wo stehst du heute?“*, „Jahre Erfahrung“*, „Hast du schon trainiert?“ (optional), „Kennenlerntag“ (optional, nur bis zum Termin), Motivation (optional, max. 800 Zeichen)
3. Unterlagen: Upload (PDF, Word, JPG, PNG; max. 5 Dateien; zusammen max. 4,5 MB; Fotos werden im Browser auf 2000 Pixel und JPEG verkleinert). Pflicht ist **entweder** eine Datei **oder** das LinkedIn-Profil. Dazu „Wie hast du von uns erfahren?“ (optional), Kurz-Zusammenfassung mit „ändern“, Datenschutz* und Talentpool 12 Monate (optional).

**Komfort-Funktionen**
- Herkunft wird erkannt: `?src=li|ig|tt|fb|xing|web|empfehlung` oder `utm_source`. Außerdem werden die In-App-Browser von Instagram, LinkedIn, Facebook und TikTok sowie der Referrer ausgewertet. Die Quelle wird vorbelegt und der Besucher persönlich begrüßt.
- Persönliche Links füllen das Formular vor: `?vorname=Anna&nachname=…&email=…&telefon=…&ort=…&linkedin=…`
- Entwurf wird 14 Tage im Browser gespeichert (`localStorage`, ohne Dateien), mit „Neu beginnen“.
- `autocomplete`-Attribute, damit Handys Name, Mail und Telefon mit einem Tippen ausfüllen.
- Spamschutz: verstecktes Feld `firma_website` und eine Mindestzeit von 4 Sekunden.
- Vorschau-Schutz: Lokal (`file:`) oder in Claude-Vorschauen wird nichts versendet.

**Daten an make.com** (`POST` an `CONFIG.webhookUrl`, `multipart/form-data`). Diese Namen nicht ändern:

| Feld | Inhalt |
|---|---|
| `bewerbung_id` | z. B. `BW-261218-K7QF` (wird auch dem Bewerber angezeigt) |
| `eingang` / `eingang_text` | ISO-Zeit / „18.12.2026, 14:15 Uhr“ (Berliner Zeit) |
| `ordner_name` | `JJMMTT_Nachname_Vorname_XXXX` (für die SharePoint-Ablage) |
| `vorname`, `nachname`, `name`, `email`, `telefon`, `plz_ort`, `linkedin_profil` | Kontakt |
| `rolle`, `erfahrung_jahre`, `trainererfahrung`, `kennenlerntag`, `kennenlerntag_termin`, `motivation` | Erfahrung |
| `quelle`, `quelle_erkannt`, `utm_source`, `utm_medium`, `utm_campaign`, `referrer`, `seite`, `geraet` | Herkunft |
| `talentpool`, `datenschutz` | „ja“ / „nein“ |
| `dateien_anzahl`, `dateien_namen` | Anzahl als Zahl, Namen mit Komma getrennt |
| `datei_1` … `datei_5` | die Dateien (lückenlos ab 1) |

Antwort von make.com: `200 {"ok":true}`. CORS ist offen. Bei Fehler zeigt die Seite einen Hinweis mit der Mailadresse office@tripleatrainer.de als Ausweg.

---

## 6  Das make.com-Szenario

„TripleA · Bewerberseite Vertriebstrainer“ (ID 9277640), aktiv, startet sofort bei jeder Bewerbung:

1. **Webhook** nimmt die Bewerbung an.
2. **Antwort an die Seite** `{"ok":true}`.
3. **Bestätigung an den Bewerber**: HTML-Mail von office@tripleatrainer.de, Antworten gehen an office@.
4. **Dateien durchzählen** (Repeater 1 bis `dateien_anzahl` + 1).
5. **Dateien als Anhänge sammeln** (Aggregator, Filter `i ≤ dateien_anzahl`).
6. **Empfänger Office** (Iterator über steffi.leonhardt@ und josephine.garschke@tripleatrainer.de).
7. **Info ans Office**: je eine eigene Mail an Steffi und an Josephine, mit hoher Wichtigkeit. Antworten gehen direkt an den Bewerber. Die Mail enthält „Auf einen Blick“, Buttons „Anrufen“ und „Antworten“, Kontakt, Erfahrung, Motivation, Herkunft, Talentpool und Bewerbungsnummer. Die Unterlagen hängen an.

**Jede Bewerbung löst also drei Mails aus.** Die Mails nutzen die Verbindung „F03“ und gehen als office@tripleatrainer.de raus.

**Nächster Ausbau (vorbereitet, wartet auf Freigabe):** Die Unterlagen kommen nach SharePoint (Eingang Bewerbungen › `ordner_name`), und die Office-Mail bekommt statt Anhängen den Button „Unterlagen öffnen“ mit Link und Pfad direkt zum Ordner. Die Vorlage dafür liegt in `mails/mail_2_info_office_sharepoint.html`, Platzhalter `[[ORDNER_LINK]]`. Dafür muss die Microsoft-365-Verwaltung der App „Make“ den SharePoint-Zugriff freigeben (Administratorzustimmung).

---

## 7  So testest du

1. Seite öffnen (am Handy und am Rechner), drei Schritte durchklicken, Fehler provozieren (leere Pflichtfelder, falsche Mail).
2. Eine echte Testbewerbung mit Namen „TEST … (bitte ignorieren)“ abschicken. Dabei gehen echte Mails an die eigene Adresse sowie an Steffi und Josephine.
3. In make.com unter Verlauf prüfen: grün, acht Operationen.

---

## 8  Offen

- Administratorzustimmung für SharePoint in make.com, danach Umstellung auf Ordner-Link (macht AVA)
- Weiterleitung tripleatrainer.de/bewerbungen auf die Live-Seite, inklusive der Parameter `?src=…`
- Datenschutzhinweise auf tripleatrainer.de/datenschutz: Bewerberdaten, make.com, Speicherung im Talentpool
- Abnahmegarantie im Trainervertrag klären

Auf eine wirkungsvolle Umsetzung.
