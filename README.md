# Buchhaltung — einfach, papierlos, unterwegs wie am Schreibtisch

Ein einziger Eingang. Claude ist der Buchhalter. Du bestätigst nur.

Du wirfst **jeden Beleg sofort** in einen einzigen Ordner (`00_Eingang`) — egal ob
abfotografierter Kassenbon, Rechnung aus der Mail oder Ausgangsrechnung aus Collmex.
Danach fragt dich das Werkzeug pro Beleg nur **Kampmann / Praevention.digital / Verein**
(mit Vorschlag) und sortiert ihn **umbenannt in den richtigen Monatsordner**. Die N26-Auszüge
werden automatisch abgeglichen. Quartalsweise entsteht das fertige DATEV-Paket für Kampmann.

## Dein Alltag

1. **Beleg erfassen** — mit *einer* Geste nach `00_Eingang`:
   - Papier: iPhone-Scan direkt in den Nextcloud-Ordner (ersetzend — Papier danach weg,
     siehe `docs/verfahrensdokumentation.md`).
   - Mail-Rechnung: Anhang „Teilen → In Dateien sichern → Nextcloud/00_Eingang".
   - Collmex-Ausgangsrechnung: landet automatisch im Eingang (Anbindung folgt).
   - Bank: einmal im Monat N26-**CSV + Monats-PDF** in den Eingang. (Kein Einzelklicken —
     die „Einzelauszüge je Buchung" erzeugt das Werkzeug selbst aus der CSV.)
2. **„Sortier den Eingang"** — pro Beleg: Wert / Datum / wofür, Dublettenwarnung,
   Mandant bestätigen. Sicheres läuft durch, nur Unsicheres wird gefragt.
3. **Ablegen** — umbenannt nach `JJJJ-MM-TT_Aussteller_Betrag€.pdf` in den Monatsordner,
   Eintrag ins Register.
4. **Bank-Abgleich** — matcht Beleg ↔ Buchung über Betrag/Datum, zeigt was fehlt.
5. **Quartalsweise** — DATEV-Paket für Kampmann (Beleg + Einzelbuchung je Buchung).

## Ordnerstruktur (in Nextcloud, auf iPhone + Mac synchron)

```
Buchhaltung/
├── 00_Eingang/                    # alles rein, egal was
├── 10_Kampmann/2026/
│   ├── 01_Januar/ … 12_Dezember/  # sortiert nach Belegdatum
│   ├── _Bank/                      # N26 CSV + Monats-PDF
│   └── _DATEV_Q2/                  # fertiges Quartalspaket (erst zum Quartal)
├── 20_PraeventionDigital/2026/01_Januar/ …
├── 30_Verein/2026/01_Januar/ …
└── _Wissen/                        # Gedächtnis: Zuordnungen, Register, „schon gesehen"
```

## Wo läuft was

- **Täglich / mobil:** schlanke Web-Seite (iPhone + Mac identisch), Gedächtnis liegt in
  Nextcloud `_Wissen/`, sodass beide Geräte dasselbe wissen.
- **Am Schreibtisch / gelegentlich:** Claude Code für Collmex, Mail-Abholung, großer
  Monatsabgleich und Quartals-DATEV-Paket.

## Grundsätze

- **Ersetzend/papierlos:** Der Scan ist das Original. Ablauf dokumentiert in
  `docs/verfahrensdokumentation.md`, damit du die Zettel wegwerfen darfst.
- **Belege bleiben in Nextcloud/iCloud** — nie im Git-Repo. Das Repo hält nur
  Code, Konfiguration, Doku und die gelernten Zuordnungen.

Siehe `docs/prozess.md` für Details.
