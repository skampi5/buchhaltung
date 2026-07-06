# iPhone-Kurzbefehl „An Buchhaltung"

Ziel: Beim Scannen eines Papierbelegs oder beim Öffnen einer Rechnung in Mail den Beleg
**sofort** auslesen, den Mandanten in einem Tipp bestätigen, korrekt benennen und in den
richtigen Nextcloud-Monatsordner legen — danach kann das Papier weg.

Läuft über die App **Kurzbefehle** (Shortcuts). Erscheint im **Teilen-Menü** („Aktion").

## Einmalige Vorbereitung
- **Am Mac:** einmal pro Jahr die Monatsordner anlegen (macht `/jahr-anlegen`, kommt noch) —
  dann muss der Kurzbefehl keine Ordner erzeugen, nur Dateien ablegen.
- **Zwei Werte, die nur auf dem iPhone gespeichert werden:**
  1. **Claude API-Key** (`sk-ant-…`)
  2. **Nextcloud-App-Passwort** (Nextcloud → Einstellungen → Sicherheit → App-Passwort),
     plus deine WebDAV-Basis-URL: `https://DEINE-CLOUD/remote.php/dav/files/BENUTZER/`

## Aufbau des Kurzbefehls (Aktionen der Reihe nach)
1. **Erhält** aus dem Teilen-Menü: Bilder, PDFs, Dateien.
2. Falls Bild(er): **PDF erstellen** → Variable `Beleg`. (Scans/Anhänge, die schon PDF sind,
   direkt nehmen.)
3. **Base64-codieren** von `Beleg` → `B64`.
4. **Text**-Aktion mit dem Anfrage-Text (JSON) für Claude:
   ```json
   {"model":"claude-sonnet-4-5","max_tokens":500,
    "messages":[{"role":"user","content":[
      {"type":"document","source":{"type":"base64","media_type":"application/pdf","data":"<B64>"}},
      {"type":"text","text":"Lies diesen Beleg. Antworte NUR mit JSON: {\"aussteller\":\"\",\"betrag\":\"12,99\",\"datum\":\"2026-07-06\",\"zweck\":\"\",\"mandant_vorschlag\":\"kampmann|pd|verein\"}"}
    ]}]}
   ```
5. **Inhalte von URL abrufen** → POST `https://api.anthropic.com/v1/messages`
   - Header: `x-api-key` = dein Key, `anthropic-version` = `2023-06-01`,
     `content-type` = `application/json`
   - Anfragetext: das JSON aus Schritt 4.
6. **JSON auswerten:** `content` → erstes Element → `text` → daraus die Felder
   `aussteller`, `betrag`, `datum`, `zweck`, `mandant_vorschlag`.
7. **Menü zeigen** „Wohin?": Kampmann / Praevention.digital / Verein
   (Titel mit Vorschlag, z. B. „Vorschlag: Verein — Rewe 23,40 € 06.07.").
8. **Dateiname bauen:** `datum_Aussteller_Betrag€.pdf` (Sonderzeichen im Aussteller durch `_`
   ersetzen; Betrag mit Komma). Monat/Jahr aus `datum` ableiten (`07_Juli`).
9. **Dublettencheck (optional):** WebDAV `PROPFIND`/HEAD auf die Zieldatei — existiert sie,
   nachfragen „schon vorhanden — trotzdem ablegen?".
10. **Ablegen:** **Inhalte von URL abrufen** → `PUT`
    `…/BENUTZER/buchhaltung/<Mandant-Ordner>/<Jahr>/<MM_Monat>/<Dateiname>`
    - Authentifizierung: Basis (Benutzer + App-Passwort)
    - Anfragetext: die Datei `Beleg`.
11. **Mitteilung:** „✓ <Dateiname> → <Mandant>/<Monat>. Papier kann weg."

## Mandant-Ordner
| Auswahl | Ordner |
|---|---|
| Kampmann | `10_Kampmann` |
| Praevention.digital | `20_PraeventionDigital` |
| Verein | `30_Verein` |

## Verhältnis zum Mac
Der Kurzbefehl macht nur **benennen + ablegen**. Der Mac übernimmt weiterhin Bank-Abgleich
(`/abgleich`), das Lernen der Vorschläge und das Quartals-DATEV-Paket (`/datev`) — er liest
einfach die vom Kurzbefehl abgelegten Dateien.
