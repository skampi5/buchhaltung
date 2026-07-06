# Buchhaltung — einfach, papierlos, unterwegs wie am Schreibtisch

Ein einziger Eingang. Claude ist der Buchhalter. Du bestätigst nur.

Du leitest **jeden Beleg sofort** an eine einzige **E-Mail-Adresse** weiter — egal ob
abfotografierter Kassenbon, Rechnung aus der Mail oder Ausgangsrechnung aus Collmex.
Dein Mac holt das ab und fragt pro Beleg nur **Kampmann / Praevention.digital / Verein**
(mit Vorschlag) und sortiert ihn **umbenannt in den richtigen Monatsordner**. Die N26-Auszüge
werden automatisch abgeglichen. Quartalsweise entsteht das fertige DATEV-Paket für Kampmann.

**Mandant** = zu wem der Beleg gehört (Kampmann, Praevention.digital, Verein). Das ist die
einzige Frage, die pro Beleg übrig bleibt — und mit der Zeit schlägt der Mac sie selbst vor.

## Dein Alltag

1. **Beleg erfassen** — an *eine* E-Mail-Adresse weiterleiten (von überall):
   - Mail-Rechnung: einfach an die Buchhaltungs-Adresse weiterleiten.
   - Collmex-Ausgangsrechnung: Rechnungskopie geht automatisch an dieselbe Adresse.
   - Papier: iPhone-Scan (Notizen/Nextcloud) als Anhang an die Adresse mailen — ersetzend,
     Papier danach weg (siehe `docs/verfahrensdokumentation.md`).
   - Bank: einmal im Monat N26-**CSV + Monats-PDF** an die Adresse. (Kein Einzelklicken —
     die „Einzelauszüge je Buchung" erzeugt das Werkzeug selbst aus der CSV.)

   Der Mac legt alle abgeholten Anhänge in `00_Eingang` ab. Solange die E-Mail-Abholung
   noch nicht eingerichtet ist, kannst du Dateien auch direkt in `00_Eingang` legen.
2. **„Sortier den Eingang"** — pro Beleg: Wert / Datum / wofür, Dublettenwarnung,
   Mandant bestätigen. Sicheres läuft durch, nur Unsicheres wird gefragt.
3. **Ablegen** — umbenannt nach `JJJJ-MM-TT_Aussteller_Betrag€.pdf` in den Monatsordner,
   Eintrag ins Register.
4. **Bank-Abgleich** — matcht Beleg ↔ Buchung über Betrag/Datum, zeigt was fehlt.
5. **Quartalsweise** — DATEV-Paket für Kampmann (Beleg + Einzelbuchung je Buchung).

## Ordnerstruktur

Dieser Repo-Ordner liegt in deinem Nextcloud (auf iPhone + Mac synchron). Der Code wird
über Git versioniert, die Belege bleiben daneben liegen (per `.gitignore` aus Git ausgeschlossen).

```
buchhaltung/                       # dieser Ordner, in Nextcloud
├── .claude/commands/              # die Befehle für Claude Code (/sortiere, /abgleich …)
├── docs/  wissen/  config.json    # Code, Doku, Gedächtnis-Startwerte
│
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

- **Erfassen (mobil):** Beleg an die Buchhaltungs-Adresse weiterleiten — von überall.
- **Sortieren & Abgleich (am Mac):** Claude Code mit den Befehlen unten. Du sagst z. B.
  „sortier den Eingang" — reine Sprache, kein Programmieren.

## Befehle (Claude Code, auf dem Mac)

| Befehl | Was er tut | Status |
|---|---|---|
| `/sortiere` | Eingang durchgehen: auslesen, Dubletten prüfen, Mandant bestätigen, in Monatsordner ablegen | ✅ Stufe 1 |
| `/abgleich` | N26-CSV gegen die Belege abgleichen, Fehlendes zeigen | ✅ Stufe 1 |
| `/datev`    | Quartalspaket für Kampmann bauen (Beleg + Einzelbuchung je Buchung) | 🔜 Stufe 2 |
| E-Mail-Abholung + Collmex | Anhänge automatisch in `00_Eingang` holen | 🔜 Stufe 2 |

## Grundsätze

- **Ersetzend/papierlos:** Der Scan ist das Original. Ablauf dokumentiert in
  `docs/verfahrensdokumentation.md`, damit du die Zettel wegwerfen darfst.
- **Belege bleiben in Nextcloud/iCloud** — nie im Git-Repo. Das Repo hält nur
  Code, Konfiguration, Doku und die gelernten Zuordnungen.

Siehe `docs/prozess.md` für Details.
