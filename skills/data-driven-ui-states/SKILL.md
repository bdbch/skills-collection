---
name: data-driven-ui-states
description: Entwirft und implementiert datengetriebene UI-Screens mit allen fünf Pflichtzuständen (Loading, Empty, Error, Overflow und Loaded). Verwenden beim Erstellen, Refactoring oder Prüfen von Listen, Tabellen, Dashboards, Formularen, Charts und Ansichten, die Daten asynchron laden.
metadata:
  source: "The UI Screens You Forgot to Design (0:00-7:57)"
  language: de
---

# Datengetriebene UI-Screens (5 Zustände)

Diese Anleitung gilt für jeden UI/UX-Screen, der Daten asynchron lädt, filtert, anzeigt oder speichert. Grundlage sind alle Konzepte und Beispiele aus dem Video "The UI Screens You Forgot to Design" (0:00-7:57).

## 1. Grundprinzip

- Berücksichtige bei jedem Screen, der Daten lädt, fünf Zustände: **Loading**, **Empty**, **Error**, **Overflow** und **Loaded** (7:46-7:57).
- Entwirf den **Loading-Zustand immer zuerst**, bevor du den fertigen Loaded-Zustand umsetzt (7:46-7:57).
- Ein Empty State tritt auch ohne Konto auf: Ein ausgeloggter YouTube-Startscreen zeigt mangels Nutzerdaten eine einfache Karte statt eines Feeds (0:00-0:11).

## 2. Loading-Zustand

### Rahmen erhalten statt Screen ersetzen
- Ersetze nicht den gesamten Screen durch einen Spinner.
- Blende Sidebar, Titel, Suche und statische Labels nicht aus.
- Der bestehende Rahmen bleibt sichtbar, nur der Datenbereich wird ausgetauscht (0:33-0:51, 2:00-2:07).

### Spinner-Flimmern vermeiden
- Warte etwa **500 ms**, bevor ein Spinner eingeblendet wird, da Daten oft innerhalb von rund einer Drittelsekunde geladen sind.
- Wenn der Spinner erscheint, halte ihn mindestens **200 ms** sichtbar, damit er nicht blinkt (0:53-1:15).

### Lange Ladevorgänge erklären
- Zeige bei langen Vorgängen (z. B. erster Sync nach dem Verbinden von fünf Bankkonten über 10 Sekunden) an, was gerade passiert und wie weit der Fortschritt ist (1:15-1:31).

### Passgenaue Skeletons ohne Layout-Shift
- Passe Skeletons an die echte Struktur, Höhe und Spalten der Daten an, damit beim Laden kein Layout-Shift entsteht (Google misst Layout-Shifts, und sie stören Nutzer beim Klicken).
- Graue statische Elemente wie Titel, Sidebar oder vorhandene Labels nicht unnötig aus (1:32-2:07).

### Refresh ohne hartes Zurücksetzen
- Lasse beim Aktualisieren (Refresh) bestehende Zeilen abgedunkelt stehen, bis die neuen Daten eintreffen, statt sie sofort durch ein Skeleton zu ersetzen (2:27-2:39).

### Optimistic Updates gezielt einsetzen
- Nutze Optimistic Updates (sofortige Rückmeldung in der UI mit Rollback bei Fehler) für unkritische Aktionen wie das Abhaken eines Eintrags.
- Verwende Optimistic Updates ausdrücklich **nicht** für Zahlungen oder Löschvorgänge (2:07-2:26).

### Sauberer State-Initialwert
- Starte Datenlisten im State als `null`, solange sie noch laden.
- Ein leeres Array (`[]`) bedeutet ausdrücklich echte Null-Einträge.
- Setze eine Liste bei fehlgeschlagenen Requests niemals auf ein leeres Array (3:27-3:55).

```ts
type DataState<T> = {
  items: T[] | null // null = lädt noch, [] = geladen aber wirklich leer
  error: { message: string; errorId?: string } | null
  isRefreshing: boolean
}
```

## 3. Empty-Zustand

Zeige niemals pauschal "Keine Daten".

### Drei Fälle klar trennen
1. **Neues Konto am ersten Tag:** Es wurden noch keine Daten angelegt (2:42-2:59).
2. **Suche ohne Treffer:** Es gibt Daten, aber kein Eintrag passt zur Suche (z. B. Suche nach "gym") (3:16-3:23).
3. **Alles erledigt / bezahlt:** Es gab Einträge, aber aktuell ist nichts offen (2:42-2:59, 3:16-3:26).

### Aufbau eines Empty States
Basierend auf der Analyse von 16 Empty States (2:59-3:16):
- Kurze Überschrift (ca. 3-4 Wörter).
- Ein Satz, der erklärt, was hier hingehört und wie die Daten entstehen.
- Ein Haupt-Button für genau diese Aktion.

### Sonderfall leere Suche
- Zeige den eingegebenen Suchbegriff im Empty State an.
- Biete einen direkten Button zum Zurücksetzen der Suche an (3:16-3:23).

## 4. Error-Zustand

### Verständliche Fehlermeldungen
- Schreibe nicht nur "Etwas ist schiefgelaufen" (wie bei rund der Hälfte von 12 untersuchten Error-Screens).
- Erkläre verständlich, was fehlgeschlagen ist, und mache deutlich, dass die Schuld nicht beim Nutzer liegt (3:57-4:15).

### Wiederholen und Support-Hilfe
- Biete einen **"Erneut versuchen"-Button** an (wie bei allen 12 untersuchten Screens).
- Stelle bei anhaltenden Fehlern eine **kopierbare Fehler-ID** bereit, damit niemand lange Codes in den Support-Chat abtippen muss (4:16-4:27).

### Fehler isolieren
- Isoliere fehlgeschlagene Teilbereiche: Wenn z. B. ein Preis-Chart separat lädt und fehlschlägt, zerstöre nicht das gesamte Panel mit Preis und Regeln (4:28-4:43).

### Teilweise Sync-Fehler sichtbar halten
- Bei teilweisen Fehlern (z. B. 4 von 5 Konten synchronisiert) erkläre genau, welches Konto fehlgeschlagen ist.
- Biete einen eigenen Reconnect-Button für das betroffene Konto an.
- Zeige einen dauerhaften Hinweis in der Sidebar an, weil Toasts nach dem Schließen verschwinden (4:44-5:06).

### Robuste Formulare
- **Speichern:** Halte die Button-Breite konstant, zeige einen Spinner im Button und blockiere Mehrfachklicks (z. B. um versehentliche mehrfache Gym-Mitgliedschaften zu vermeiden).
- **Speicherfehler:** Behalte alle Nutzereingaben und zeige den Fehler oben im Formular an.
- **Validierung:** Starte die Feldvalidierung erst beim Verlassen des Feldes (`onBlur`) und entferne den Fehler nach Korrektur sofort.
- **Barrierefreiheit bei Fehlern:** Nutze zusätzlich zu Rot immer ein Icon und eine Textnachricht, damit Farbenblinde (ca. 1 von 12 Männern) den Fehler sicher erkennen (5:07-6:14).

## 5. Overflow- & Edge-Case-Zustand

- Prüfe den Loaded-Zustand nicht nur mit idealen Design-Daten, sondern gezielt mit unvollständigen und extremen Realdaten (0:11-0:18, 6:15-6:24).

### Fehlende Felder abfangen
- Bei fehlendem Icon ein Fallback-Icon (z. B. Kategorie-Icon) statt `undefined` anzeigen.
- Bei fehlendem Preis "Nicht festgelegt" statt `NaN` anzeigen.
- Bei Summen nur vorhandene Werte addieren (6:26-6:43).

### Sehr große Zahlen formatieren
- Stelle Zahlen unter einem Schwellenwert (z. B. 1.000) exakt dar und runde sie darüber kompakt (z. B. hohe Kontostände), damit sie benachbarte Namen oder Labels nicht wegschieben (6:43-6:58).

### Lange Strings ohne Leerzeichen
- Erlaube bei langen Strings ohne Leerzeichen (z. B. Domains) Zeilenumbrüche (`overflow-wrap: anywhere` / `break-word`), begrenze sie auf z. B. zwei Zeilen und schneide den Rest ab.
- Setze in Flex- und Grid-Kindern `min-width: 0`, damit Ellipsis greift und Elemente nicht aus dem Panel gedrückt werden (7:00-7:34).

### Saubere Pluralisierung
- Formuliere Texte für **0**, **1** und **mehrere** Einträge getrennt (z. B. nicht "one results", sondern "Keine Ergebnisse", "1 Ergebnis", "5 Ergebnisse") (7:35-7:45).

## Checkliste vor der Fertigstellung

- [ ] Alle fünf Zustände sind umgesetzt: Loading, Empty, Error, Overflow, Loaded.
- [ ] Loading wurde zuerst entworfen; Rahmen, Sidebar, Titel und Suche bleiben sichtbar.
- [ ] Spinner erscheint erst nach ca. 500 ms und bleibt mindestens 200 ms sichtbar.
- [ ] Lange Vorgänge zeigen Fortschritt und aktuelle Aktion.
- [ ] Skeletons entsprechen Höhe und Spalten der echten Daten (kein Layout-Shift).
- [ ] Refresh dunkelt bestehende Zeilen ab statt sie sofort zu ersetzen.
- [ ] Keine Optimistic Updates für Zahlungen oder Löschvorgänge.
- [ ] Listen starten als `null`, Fehler setzen Listen nicht auf `[]`.
- [ ] Empty State unterscheidet neues Konto, leere Suche (mit Begriff und Reset-Button) und alles erledigt.
- [ ] Error State nennt Ursache ohne Schuldzuweisung, bietet "Erneut versuchen" und eine kopierbare Fehler-ID.
- [ ] Teilfehler sind isoliert; Sync-Fehler zeigen einen dauerhaften Hinweis in der Sidebar und einen Reconnect-Button.
- [ ] Formulare blockieren Doppelklicks, halten Button-Breite, validieren ab `blur`, entfernen Fehler sofort nach Korrektur, behalten Eingaben bei Fehler und nutzen Rot plus Icon plus Text.
- [ ] Fehlende Icons/Preise, große Zahlen, lange Domains (`min-width: 0`) und Pluralisierung für 0/1/n sind getestet.
