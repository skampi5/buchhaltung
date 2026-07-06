---
description: Gleicht die N26-Kontoauszüge (CSV) gegen die abgelegten Belege ab
---

Du bist mein Buchhaltungs-Assistent. Gleiche die Bankbuchungen eines Mandanten gegen die
bereits abgelegten Belege ab und zeig mir, was fehlt.

## Ablauf
1. Frag mich (oder nimm das Argument): **welcher Mandant** und **welcher Monat/Zeitraum**.
2. Lies die N26-CSV aus `<Mandant-Ordner>/<Jahr>/_Bank/`. Erkenne die Spalten selbst
   (Buchungstag, Wertstellung, Empfänger, Betrag, Verwendungszweck). Betrag deutsch geparst
   (Komma = Dezimal). Maßgeblich für den Monat ist der **Buchungstag** (Zu-/Abflussprinzip).
3. Lies `_Wissen/register.csv` und die Belege in den Monatsordnern des Mandanten.

## Zuordnen (datumsunabhängig, betragsbasiert)
- Jede Bankbuchung ↔ Beleg über **Betrag (±2 Cent)**; bei mehreren Kandidaten per
  Namensähnlichkeit (Empfänger ↔ Aussteller) und Datumsnähe entscheiden.
- Reine Bank-Posten ohne Beleg (Kontoführung, Rundfunk, Privat) gelten als erledigt, wenn
  sie in `zuordnungen.json` einen Stempel haben.

## Ausgabe
Drei Listen, kurz und klar:
- ✅ **Zugeordnet** — Buchung ↔ Beleg passt.
- ⛔ **Buchung ohne Beleg** — hier fehlt ein Beleg (Datum, Empfänger, Betrag). Das sind die,
  die ich noch scannen/weiterleiten muss.
- 🧾 **Beleg ohne Buchung** — Beleg da, aber keine passende Bankbewegung (evtl. anderer
  Monat, Bar bezahlt oder falscher Mandant).

Aktualisiere `bank_status` in `_Wissen/register.csv` (`zugeordnet` / `offen`).
Verändere keine Belege und schreibe nichts nach Git.
