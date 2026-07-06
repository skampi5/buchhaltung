# GoBD-Checkliste — damit es später keine Probleme gibt

Ordnet die GoBD-Grundsätze unserem Ablauf zu. ✅ = umgesetzt · 🔧 = beim Bauen sicherstellen.
Am Ende einmal vom **Steuerberater bestätigen** lassen — dann bist du auf der sicheren Seite.

## Die Grundsätze

| GoBD-Grundsatz | Bedeutung | Bei uns |
|---|---|---|
| Nachvollziehbarkeit & Nachprüfbarkeit | Ein sachverständiger Dritter muss den Ablauf verstehen | ✅ `verfahrensdokumentation.md` + `prozess.md` + Register |
| Vollständigkeit | Kein Geschäftsvorfall fehlt | ✅ Bank-Abgleich (`/abgleich`) deckt Lücken auf |
| Richtigkeit | Beleg passt zum Geschäftsvorfall | ✅ Auslesen + deine Bestätigung des Mandanten |
| Zeitgerechte Erfassung | Zeitnah bei Erhalt erfassen | ✅ Sofort scannen/weiterleiten (Kurzbefehl) |
| Ordnung | Feste, wiederauffindbare Ablage | ✅ Mandant/Jahr/Monat + Namenskonvention |
| **Unveränderbarkeit** | Belege dürfen nachträglich nicht (unbemerkt) geändert werden | 🔧 siehe unten |

## Die vier Dinge, die wir beim Bauen sicherstellen (🔧)

1. **Originale nie verändern.**
   - E-Mail-Rechnung (schon PDF): **byte-genau** übernehmen, nur umbenennen — nicht neu „durch den PDF-Wolf" drehen.
   - Papier: Scan wird das Original (ersetzendes Scannen, durch `verfahrensdokumentation.md` gedeckt).
   - Strukturierte E-Rechnung (XRechnung/ZUGFeRD): im **Originalformat** aufbewahren.
2. **Integrität nachweisbar machen.** Beim Ablegen je Beleg einen **SHA-256-Hash** ins Register
   schreiben. Wird eine Datei später geändert, passt der Hash nicht mehr → Änderung sichtbar.
3. **Unveränderbarkeit der Ablage.** Nextcloud-**Versionierung + Papierkorb** aktiv lassen
   (Löschungen/Änderungen bleiben nachvollziehbar). Das **Register tamper-evident** halten
   (append-only bzw. versioniert), nicht einfach überschreiben.
4. **Aufbewahrung.** Belege für die gesetzliche Frist behalten — i. d. R. **8 Jahre**
   (Buchungsbelege, seit 2025) bzw. länger für bestimmte Unterlagen; **maschinell auswertbar**
   (PDF + CSV-Register). Fristen vom Steuerberater bestätigen lassen.

## Verantwortung / Grenzen
- Diese Checkliste ist Orientierung, keine Rechtsberatung.
- **Abnahme durch den Steuerberater** ist der letzte Schritt: `verfahrensdokumentation.md`
  ausfüllen + unterschreiben, diese Checkliste beilegen.
