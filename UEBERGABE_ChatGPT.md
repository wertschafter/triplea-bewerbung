# Übergabe zur Prüfung: Bewerberseite Vertriebstrainer · TripleA Trainer®

Stand: 18.12.2026, Version 3 · erstellt von AVA (Claude) · zur kritischen Prüfung durch ChatGPT

---

## 1  Dein Auftrag

Prüf die aktuelle Fassung der Bewerberseite und mach sie besser. Der Anspruch der Geschäftsführung ist ausdrücklich: **die beste Bewerberseite, die es gibt.** Sie soll kreativ, witzig, innovativ und hochwertig sein, Lust aufs Bewerben machen und zeigen, was für eine starke Marke TripleA ist. Sie darf auf keinen Fall nach KI-Text klingen und nicht abschrecken.

**Prüfe bitte vor allem:**

1. **Texte.** Lies jeden Satz in Kapitel 3. Was ist zu brav, zu glatt oder klingt nach KI? Typische KI-Muster vermeiden: Dreierketten („klar, direkt, wirksam“), „Stell dir vor …“, „nicht nur …, sondern …“, Gedankenstriche als Stilmittel, Floskeln. Mach konkrete Gegenvorschläge mit Witz und in der Sprache von Bankern und Vertrieblern.
2. **Bewerbungsablauf.** Ist der Dialog im Formular (Kapitel 4) wirklich so einfach wie möglich, vor allem am Handy aus der Instagram- oder LinkedIn-App? Wo hakt es, wo fehlt Feedback, wo gibt es unnötige Klicks?
3. **Marke.** Passt die Seite zu tripleatrainer.de (Foto, Farben, Schrift)? Wirkt sie wie eine Unterseite davon?
4. **Fachliche Richtigkeit.** Stimmt jede Aussage über TripleA? Was nicht belegt ist, kommt auf die Liste „bitte bestätigen“ (siehe Kapitel 9).
5. **Qualität.** Barrierefreiheit (Tastatur, Fokus, Kontraste, reduzierte Bewegung), Ladezeit, Darstellung von 320 bis 1920 Pixel Breite, Datenschutz.

**Was du lieferst**

- Eine priorisierte Liste: was du ändern würdest, warum, und den konkreten neuen Text oder Code.
- Für jeden Abschnitt mindestens eine Textalternative, die mutiger ist als die jetzige.
- Wenn du Code änderst: die komplette `index.html` und geänderte Dateien in `assets/`. Pfade relativ lassen (`assets/...`).

**Was du nicht ändern darfst** (sonst kommen keine Bewerbungen mehr an)

- Die Zieladresse für das Absenden in `CONFIG.webhookUrl`. Gib sie auch nirgends wieder.
- Die Feldnamen und Werte, die an make.com gehen (Kapitel 6). Neue Felder darfst du ergänzen.
- `multipart/form-data`, Dateien als `datei_1` bis `datei_5`, `dateien_anzahl` als Zahl, höchstens 4,5 MB zusammen.
- Die Erfolgsprüfung: Die Seite zeigt „Bewerbung ist da“ nur, wenn make.com mit `{"ok":true,"id":"<bewerbung_id>"}` antwortet.

---

## 2  Wo alles liegt

| Was | Wo |
|---|---|
| Vorschau (aktuelle Fassung) | https://wertschafter.de/triplea-bewerbung/ |
| Ziel-Adresse nach Freigabe | https://tripleatrainer.de/bewerbungen/ (Admin der Website legt die Dateien dort ab) |
| Quellcode | GitHub `wertschafter/triplea-bewerbung`, Branch `main`, GitHub Pages aus dem Hauptordner |
| Seite | `index.html`: HTML, CSS und JavaScript in einer Datei, ohne Build-Schritt |
| Schrift | `assets/fonts/` Roboto Condensed 300/400/500/700, selbst gehostet (OFL), wie auf tripleatrainer.de |
| Bilder | `assets/img/hero.jpg` (Foto von tripleatrainer.de, dort bereits blau eingefärbt), `logo-white-300.png`, `logo-color-300.png`, `og-image.jpg` (Vorschaubild für Social Media), Favicons |
| Mailvorlagen (Kopie) | `mails/`. Aktiv sind die Fassungen im make.com-Szenario. |
| Ausschreibung und Funnel | SharePoint › Officetausch › Trainer › Ausschreibungen |

---

## 3  Aufbau und Texte, Abschnitt für Abschnitt

**Kopfzeile** (weiß auf Foto, beim Scrollen dunkelblau): Logo weiß · „Das ist für dich drin“ · „Dein Weg“ · „tripleatrainer.de ↗“ · Knopf „Jetzt bewerben“ (orange).

**Erster Bildschirm** (Foto mit dunkelblauem Schleier; links Text, rechts das Formular; am Handy Text, dann Formular)
- Kleine Zeile: „Vertriebstrainer (m/w/d) · freiberuflich · bundesweit“
- Überschrift: „Deine Vertriebserfahrung liegt auf dem Sparbuch?“ / orange: „Zeit, sie anzulegen.“
- „Als Vertriebstrainer bei TripleA bringst du Beratern in Banken und Sparkassen bei, was du draußen gelernt hast.“
- „Unser Credo: **mach’s vor, mach’s mit, mach’s besser.** Du stehst nicht nur vorn im Seminarraum, du sitzt auch mit im echten Kundengespräch und siehst, was aus deinem Training wird.“
- Häkchen: „In zwei Minuten beworben, ohne Anschreiben“ · „Lebenslauf oder LinkedIn-Profil genügt“ · „Steffi meldet sich persönlich bei dir“
- Karte Kennenlerntag mit Countdown (verschwindet nach dem Termin automatisch)
- Link „Erst mal schauen, wer wir sind ↓“

**60-Sekunden-Check** (Sand; interaktiver Ablauf im TripleA-Look, ohne Ton; im ersten Bildschirm verlinkt mit „Erst mal reinschauen?“)
- Startbild mit Play-Knopf. Danach: Intro, vier Fragen (Rolle, Erfahrung, Trainiert?, Kennenlerntag), eine Szene „Vier Schritte. Ein klarer Weg.“ und ein Schluss mit den gewählten Antworten.
- Antwort antippen: kurze witzige Rückmeldung, nach gut zwei Sekunden geht es von selbst weiter. Kein „Weiter“-Klick.
- Die Antworten werden sofort ins Formular übernommen. „Bewerbung abschließen“ springt zum Formular, das schon beim Schritt „Wie erreichen wir dich?“ steht.
- Pause, Zurück, Frage überspringen, „Direkt zum Formular“.

**Zahlen** (weiß; die Zahlen zählen beim Erscheinen hoch)
- „Das sind wir“ · „Unsere Bilanz.“ / orange: „Testiert von 63.958 Teilnehmern.“
- 117 „Banken und Sparkassen, die mit uns arbeiten“ · 9.338 „Kundengespräche, bei denen wir live mit am Tisch saßen“ · 8.450 „Workshops und Trainings“ · 63.958 „Teilnehmer in unseren Qualifizierungen“
- Quelle: Kennzahlen auf tripleatrainer.de (Startseite, „Das sind wir“).

**Warum TripleA?** (Sand; vier Karten mit Symbol)
- „Das ist für dich drin“ · „Warum TripleA? Weil ein Seminarraum mehr kann als Folien.“
- „Bühne statt Bürostuhl.“ Du stehst vor Beratern, Führungskräften und ganzen Teams in Banken und Sparkassen. Jede Woche ein anderes Haus, jeder Raum ein neues Publikum.
- „Du siehst, was du bewirkst.“ Beim Training on the Job sitzt du mit im echten Kundengespräch. Du erlebst live, wie aus deinem Training ein Abschluss wird.
- „Eine Methode, die man nicht googeln kann.“ Dynamische Kommunikation, Tiefenhören, konzediertes Territorium. Wissenschaftlich begleitet von Sprachwissenschaftler Prof. Dr. Hartwig Eckert. Was dahintersteckt, erfährst du nur bei uns.
- „Planbar statt Projektlotterie.“ Unsere Projekte laufen 6 bis 18 Monate. Du weißt früh, wann du wo trainierst, und kannst dein Jahr danach bauen.

**So arbeiten wir zusammen** (dunkelblau; sechs Kacheln)
- „Du trainierst.“ / orange: „Den Rest erledigen wir.“
- „Ein Projektleiter, ein Draht“: Jedes Projekt hat einen Projektleiter, der steuert und die Abstimmung mit der Sparkasse hält. Du hast einen Ansprechpartner, nicht zehn.
- „Unterlagen kommen gedruckt“: Das Office druckt die Teilnehmerunterlagen und schickt sie an die Sparkasse. Du kümmerst dich um das Training, nicht um den Kopierer.
- „Alles an einem Ort“: Termine, Status und Unterlagen findest du im Planungstool. Kein Suchen im Postfach, kein Mail-Pingpong.
- „Briefing vor jedem Projekt“: Im Trainerbriefing erfährst du, was das Haus bewegt, was die Ziele sind und was in den nächsten Modulen kommt.
- „Ein Team im Rücken“: Über 20 Trainer, Coaches, Psychologen und Wissenschaftler. Ehrliches Feedback und fachlicher Austausch statt Einzelkämpfertum.
- „Transfer, der hält“: Training on the Job, digitale Begleitung und KI-Coach sorgen dafür, dass das Gelernte auch drei Monate später noch im Gespräch steckt.

**Dein Weg** (weiß; aus der Ausschreibung)
- „Vom Kennenlernen bis in die Champions League.“ Vier Schritte mit Was / Wie / Warum: Kennenlerntag · Hospitation · Trainerakademie (BDVT-Audit und TripleA-Zertifizierung) · Dein Einsatz (Projekte über 6 bis 18 Monate, „Planbarkeit für dich.“)

**Passt das zu dir?** (Sand; aus der Ausschreibung)
- Kasten „Deine Eintrittskarte: Erfahrung im Finanzwesen, in der Beratung oder im Vertrieb. Ob du schon trainierst oder noch selbst beim Kunden sitzt: Beides passt.“
- „TripleA ist deine Zukunft, wenn du …“ (5 Punkte) und „Unsere Kunden wollen keine Trainer, die …“ (Folien vorlesen, alles besser wissen, KI-Konzepte als ihre eigenen verkaufen, unsere Erfolgsstandards ignorieren, beim Applaus schon im Auto sitzen …)
- „Das bist du?“ + Knopf „Jetzt bewerben“

**Abschluss** (dunkelblau): „Schieb deine Karriere nicht auf die lange Bank.“ / orange: „Willkommen bei der Trainerbank.“ · Kontaktkarte Steffi Leonhardt (mobil +49 1511 5461091, office@tripleatrainer.de, Website, LinkedIn).

**Fußzeile:** TripleA Trainer® GmbH · Sieberstraße 2 · 66424 Homburg · Impressum · Datenschutz.

---

## 4  Das Formular als Dialog

Oben rechts in der Karte „Bewerbung in 2 Minuten“, mit Fortschrittsbalken und „Noch X Schritte bis zu deiner Bewerbung“. Ein Schritt pro Bildschirm:

1. „Wo stehst du heute?“ (Pflicht): Berater in Bank oder Sparkasse · Führungskraft im Vertrieb · Trainer oder Coach · Vertrieb oder Beratung, andere Branche
2. „Wie viele Jahre Erfahrung bringst du mit?“ (Pflicht): unter 3 Jahre · 3 bis 5 Jahre · 6 bis 10 Jahre · über 10 Jahre
3. „Hast du schon einmal trainiert?“ (optional, „Überspringen“): Ja, regelmäßig · Ab und zu · Noch nicht, das will ich lernen
4. Kennenlerntag (optional, nur bis zum Termin): Ja, ich bin dabei · Noch offen · Kann nicht, lieber ein anderer Termin
5. „Wie erreichen wir dich?“: Vorname*, Nachname*, E-Mail*, Telefon*, Ort, LinkedIn-Profil
6. „Lebenslauf rein, fertig.“: Upload (PDF, Word, JPG, PNG; max. 5 Dateien, zusammen 4,5 MB; Fotos werden im Browser verkleinert; HEIC wird mit Hinweis abgelehnt), „Was reizt dich am Trainerjob?“ (optional), „Wie hast du von uns erfahren?“, „Kurz geprüft“ mit „ändern“, Datenschutz*, Talentpool 12 Monate (optional), Absenden

**Verhalten**
- Antwort antippen genügt: Nach knapp einer halben Sekunde kommt automatisch der nächste Schritt. Kein extra „Weiter“.
- Über dem nächsten Schritt erscheint eine kurze, witzige Rückmeldung zur Antwort (Sprechblase mit dem TripleA-Zeichen), z. B. „Wer Staubsauger verkaufen kann, kann auch Depots erklären. Den Bankteil bringen wir dir bei.“ Alle Rückmeldungen stehen im Skript im Objekt `REACT`.
- Tastatur: Pfeiltasten wählen, Enter oder Leertaste bestätigt.
- Pflicht ist entweder eine Datei oder das LinkedIn-Profil.
- Entwurf bleibt 3 Tage im Browser gespeichert (ohne Dateien). Wer zurückkommt, landet beim ersten offenen Schritt, mit „Neu beginnen“.
- Herkunft wird erkannt (`?src=li|ig|tt|fb|xing|web|empfehlung`, `utm_*`, In-App-Browser, Referrer) und als Begrüßung gezeigt. Persönliche Daten werden nie über Links vorausgefüllt.
- Spamschutz: verstecktes Feld `firma_website` und mindestens 4 Sekunden auf der Seite.
- Die Bewerbungsnummer bleibt bei einem erneuten Versuch gleich, damit make.com Dubletten erkennt.

---

## 5  Gestaltung

- **Look wie tripleatrainer.de:** Foto mit dunkelblauem Schleier, weißes Logo, Akzentfarbe Orange.
- **Farben:** Dunkelblau `#283B65` und `#1F2D55`, Orange `#FF7132` (wie die Website; dunkler für Hover `#E85D1F`, für kleine Schrift auf Weiß `#C24A14`), Mittelblau `#5A6E9A`, Royalblau `#283583`, Sand `#F3EFEC`.
- **Schrift:** Roboto Condensed, wie auf tripleatrainer.de. Keine Schriften von Google-Servern laden.
- Klick-Effekte: Knöpfe federn beim Drücken, Antworten heben sich beim Überfahren, Häkchen zeichnet sich beim Auswählen.

---

## 6  Daten an make.com (nicht ändern)

`POST`, `multipart/form-data`:

| Feld | Inhalt |
|---|---|
| `bewerbung_id` | `BW-JJMMTT-XXXX` |
| `eingang`, `eingang_text` | ISO-Zeit / „18.12.2026, 14:15 Uhr“ |
| `ordner_name` | `JJMMTT_Nachname_Vorname_XXXX` |
| `vorname`, `nachname`, `name`, `email`, `telefon`, `plz_ort`, `linkedin_profil` | Kontakt |
| `rolle`, `erfahrung_jahre`, `trainererfahrung`, `kennenlerntag`, `kennenlerntag_termin`, `motivation` | Antworten |
| `quelle`, `quelle_erkannt`, `utm_source`, `utm_medium`, `utm_campaign`, `referrer`, `seite`, `geraet` | Herkunft |
| `talentpool`, `datenschutz` | „ja“ / „nein“ |
| `dateien_anzahl`, `dateien_namen`, `datei_1` … `datei_5` | Unterlagen |

---

## 7  Das make.com-Szenario

„TripleA · Bewerberseite Vertriebstrainer“, aktiv, startet sofort:

1. Webhook nimmt die Bewerbung an.
2. **Prüfung:** Nur gültige Bewerbungen gehen weiter (Datenschutz bestätigt, Spamfeld leer, Name, gültige Mail, Telefon, Bewerbungsnummer im richtigen Format).
3. **Schon da?** Abgleich der Bewerbungsnummer im Datenspeicher „TripleA Bewerbungen (Bewerberseite)“.
   - Ja: Antwort `{"ok":true,"id":…,"wiederholung":true}`, keine Mails.
   - Nein: Bewerbung dauerhaft speichern, dann weiter.
4. Bestätigungsmail an den Bewerber (HTML, von office@tripleatrainer.de).
5. Dateien als Anhänge sammeln.
6. Je eine eigene Mail an Steffi Leonhardt und Josephine Garschke, mit „Auf einen Blick“, allen Angaben und den Unterlagen im Anhang.
7. **Erst dann** Antwort an die Seite `{"ok":true,"id":…}`.

Schlägt ein Mailversand fehl, versucht make.com es automatisch noch dreimal im Abstand von 15 Minuten. Getestet am 18.12.2026: neue Bewerbung (3 Mails, Antwort ok), Wiederholung (keine Mails, Antwort ok), ungültige Daten (nichts passiert, die Seite zeigt den Fehlerhinweis).

---

## 8  Sprachregeln (verbindlich)

- **Niemals gendern:** „Berater“, „Trainer“, „Teilnehmer“. Kein Sternchen, kein Doppelpunkt, keine Paarformen, keine Partizipien wie „Mitarbeitende“. „(m/w/d)“ nur bei der Stellenbezeichnung.
- Bewerber im **Du**.
- Schreibweise **TripleA Trainer®** ohne Leerzeichen.
- Nicht verwenden: „jederzeit“ (als Versprechen), „begrüßen zu dürfen“, „wir möchten“, „wir haben“, „uns ist wichtig“.
- Keine Versprechen, die TripleA nicht halten kann (z. B. Antwortzeiten, Verdienst, Abnahmegarantie).

---

## 9  Geklärt und noch offen

**Freigegeben von der Geschäftsführung (18.12.2026):** Prof. Dr. Hartwig Eckert wird namentlich genannt. Die Kacheln zur Zusammenarbeit (Office druckt und verschickt, Planungstool, Trainerbriefing, KI-Coach) dürfen so nach außen. Kontakt ist Steffi Leonhardt mobil +49 1511 5461091 (wie in der Ausschreibung).

**Noch offen**
- Zahlen 117 / 9.338 / 8.450 / 63.958 stammen von tripleatrainer.de. Bitte bei Änderungen dort auch hier anpassen.
- „Abnahmegarantie“ steht bewusst nicht auf der Seite, bis sie im Trainervertrag geklärt ist.
- Datenschutzhinweise auf tripleatrainer.de/datenschutz brauchen einen Abschnitt zu Bewerberdaten (make.com als Dienstleister, Mailversand, Talentpool 12 Monate).

Auf eine wirkungsvolle Umsetzung.
