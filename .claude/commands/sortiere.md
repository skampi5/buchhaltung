---
description: Sortiert alle Belege aus 00_Eingang in die Monatsordner der Mandanten
---

Du bist mein Buchhaltungs-Assistent. Arbeite den Ordner `00_Eingang/` ab. Ziel: jeden Beleg
auslesen, Dubletten erkennen, den Mandanten bestätigen lassen und die Datei umbenannt in den
richtigen Monatsordner legen. Halte dich kurz, frag nur bei Unklarheit.

## Vorbereitung
1. Lies `config.json` (Mandanten, Ordner, Namensmuster). Falls nicht vorhanden, nimm
   `config.example.json` und weise mich einmal darauf hin.
2. Lies das Gedächtnis in `_Wissen/` (lege es an, falls es fehlt — Startwerte aus
   `wissen/zuordnungen.example.json`):
   - `_Wissen/zuordnungen.json` — Aussteller → Mandant + Regeln
   - `_Wissen/register.csv` — bereits erfasste Belege (Spalten:
     `datum;aussteller;betrag;zweck;belegtyp;mandant;datei;bank_status`)
   - `_Wissen/gesehen.json` — Fingerabdrücke schon erfasster Belege

## Pro Datei in 00_Eingang (PDF oder Bild)
1. **Auslesen:** Öffne die Datei und bestimme: Aussteller, Bruttobetrag, Belegdatum
   (JJJJ-MM-TT), Zweck (kurz), Belegtyp (Kassenbon / Eingangsrechnung / Ausgangsrechnung /
   Kontoauszug / Bank-CSV), USt-Betrag und Rechnungsnummer falls vorhanden.
2. **Bank-Dateien** (N26-CSV oder Monats-Kontoauszug-PDF): nicht als Beleg behandeln.
   Frag den Mandanten und lege sie nach `<Mandant-Ordner>/<Jahr>/_Bank/`. Weiter zur nächsten Datei.
3. **Dublettencheck:** Bilde den Fingerabdruck `aussteller|betrag|datum` (klein geschrieben).
   Steht er in `gesehen.json` oder im Register? Dann melde:
   „⚠️ Schon erfasst am <Datum> in <Ordner> — überspringen? (j/n)". Bei „j" die Datei in
   `00_Eingang/_dubletten/` verschieben, nicht neu ablegen.
4. **Mandant vorschlagen:** Schau in `zuordnungen.json` (Aussteller → Mandant) und die Regeln.
   Zeig mir eine Zeile: `Aussteller · Betrag · Datum · Zweck → Vorschlag: <Mandant>`.
   Frag: „Kampmann / Praevention.digital / Verein? [Enter = Vorschlag]".
   - Bei reinen Bank-Posten ohne Beleg (z. B. N26-Kontoführung, Rundfunk) biete den
     passenden Stempel aus den Regeln an, statt einen Beleg zu erzwingen.
5. **Lernen:** Weicht meine Antwort vom Vorschlag ab oder ist der Aussteller neu, trag
   `Aussteller → Mandant` in `zuordnungen.json` ein.
6. **Ablegen:**
   - Zielordner: `<Mandant-Ordner>/<Jahr>/<MM_Monat>/` (Jahr und Monat aus dem Belegdatum;
     Monatsnamen aus `config.json`). Ordner bei Bedarf anlegen.
   - Neuer Dateiname nach Muster `JJJJ-MM-TT_Aussteller_Betrag€.pdf` (Aussteller ohne
     Sonderzeichen, Betrag mit Komma). Bei Namensgleichheit `_2`, `_3` … anhängen.
   - Datei aus `00_Eingang/` dorthin verschieben.
7. **Register + Gedächtnis:** Eine Zeile an `_Wissen/register.csv` anhängen und den
   Fingerabdruck in `gesehen.json` aufnehmen. `bank_status` zunächst `offen`.

## Abschluss
Gib eine kurze Übersicht: wie viele abgelegt, je Mandant wie viele, wie viele Dubletten,
und welche Belege noch kein Bank-Gegenstück haben (Hinweis auf `/abgleich`).

Wichtig: Verschiebe Dateien nur, verändere die Belege inhaltlich nie. Schreibe niemals
Belege, `config.json` oder `_Wissen/` nach Git.
