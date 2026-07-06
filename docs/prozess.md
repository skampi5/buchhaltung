# Der Prozess im Detail

Ziel: So wenig Buchhaltung wie möglich. Du erfasst, das Werkzeug macht den Rest.

## 1. Erfassen — alles in einen Eingang

Ein einziger Zielordner: `00_Eingang`. Egal was, egal woher, egal von welchem Gerät.

| Quelle | So kommt es in den Eingang |
|---|---|
| Papierbeleg / EC-Kassenbon | iPhone: Nextcloud-App → Scannen → Ziel `00_Eingang`. Ersetzend, Papier danach weg. |
| Rechnung per Mail | Anhang öffnen → Teilen → „In Dateien sichern" → Nextcloud/00_Eingang. |
| Collmex-Ausgangsrechnung | Automatisch (Anbindung folgt) oder Collmex-Kopie per Mail → wie Mail-Rechnung. |
| N26-Kontoauszug | 1×/Monat: CSV-Export **und** Monats-PDF in `00_Eingang` (oder direkt `_Bank/`). |

**Wichtig zu N26:** Du klickst *keine* einzelne Buchung an. Die CSV enthält alle Buchungen;
den „Einzelauszug je Buchung", den der Steuerberater will, erzeugt das Werkzeug selbst.

## 2. Sortieren — „Sortier den Eingang"

Pro Beleg im Eingang:

1. **Auslesen** (Claude): Aussteller, Bruttobetrag, Datum, Zweck, USt, Richtung
   (Eingangs-/Ausgangsrechnung), Rechnungsnummer.
2. **Dublettencheck**: Fingerabdruck (Aussteller + Betrag + Datum, zusätzlich Datei-Hash).
   Schon gesehen → Warnung „hattest du schon am …, liegt in …".
3. **Mandant vorschlagen**: aus `wissen/zuordnungen.json` (gelernt) + Regeln. Du bestätigst
   Kampmann / Praevention.digital / Verein oder korrigierst — die Korrektur wird gelernt.
4. **Umbenennen & ablegen**: `JJJJ-MM-TT_Aussteller_Betrag€.pdf` in
   `<Mandant>/<Jahr>/<MM_Monat>/`. Monat = Belegdatum (bei Bank: Buchungstag).
5. **Register**: Zeile in `<Mandant>/<Jahr>/register.csv` (Datum, Aussteller, Betrag, Zweck,
   Datei, Belegtyp, Bank-Status).

Sicheres läuft ohne Rückfrage durch; gefragt wird nur, was unklar ist.

## 3. Bank-Abgleich

Sobald die N26-CSV eines Monats vorliegt:

- jede Buchung ↔ passender Beleg über **Betrag (±2 Cent)**, Datum als Nebenkriterium,
  datumsunabhängig (Rechnungsdatum ≠ Abbuchungsdatum ist normal);
- Ergebnis: „✓ zugeordnet", „⛔ Buchung ohne Beleg", „🧾 Beleg ohne Buchung";
- reine Bank-Posten ohne Beleg (Kontoführung, Rundfunk, Privat) bekommen einen Stempel
  statt eines Belegs.

## 4. Quartalspaket für DATEV (Kampmann)

Quartalsweise (nicht vorher), auf Zuruf:

- pro Buchung eine PDF = **Beleg + Einzelbuchung als Kontoauszug** (eine generierte
  Kontoauszugsseite genau für diese Buchung);
- gebündelt in `10_Kampmann/<Jahr>/_DATEV_Q<n>/`, fertig zum Hochladen in DATEV
  („Belege online / Belegtransfer").

## Namenskonvention

```
JJJJ-MM-TT_Aussteller_Betrag€.pdf
2026-02-14_Hetzner_17,88€.pdf
```

- Datum = Belegdatum (Bank: Buchungstag). Aussteller ohne Sonderzeichen.
  Betrag mit Komma. Bei Namensgleichheit `…_2.pdf` usw.
- Der Mandant steckt im Ordner, nicht im Namen.

## Das Gedächtnis (`_Wissen/` in Nextcloud)

- `zuordnungen.json` — Aussteller → Mandant (lernt aus deinen Bestätigungen).
- `register.csv` — alle erfassten Belege (auch für Dublettenprüfung über Sitzungen hinweg).
- `gesehen.json` — Fingerabdrücke bereits erfasster Belege.

Liegt in Nextcloud, damit iPhone und Mac dasselbe wissen. Im Git-Repo liegt nur die
Beispiel-/Startversion (`wissen/zuordnungen.example.json`).
