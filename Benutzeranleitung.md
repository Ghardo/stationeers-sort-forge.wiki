🇩🇪 Deutsch · [🇬🇧 English](User-Guide)

# SortForge – Benutzeranleitung

SortForge erstellt Programme für den **Logic Sorter** in Stationeers und gibt sie als IC10-Code aus. Statt Bits von Hand zu verschieben, stellst du die Filter in einer Liste zusammen und kopierst den fertigen Code auf deinen IC-Chip.

**Direkt im Browser öffnen:** https://ghardo.github.io/stationeers-sort-forge/

Es ist keine Installation und kein Konto nötig. Deine Einstellungen und Anweisungen werden automatisch im Browser gespeichert und sind beim nächsten Besuch wieder da.

---

## Inhalt

1. [Schnellstart](#schnellstart)
2. [Die Oberfläche im Überblick](#die-oberfläche-im-überblick)
3. [Einstellungen](#einstellungen)
4. [Anweisungen hinzufügen und bearbeiten](#anweisungen-hinzufügen-und-bearbeiten)
5. [Die Anweisungstypen](#die-anweisungstypen)
6. [Der Mode: All, Any, None](#der-mode-all-any-none)
7. [Die IC10-Ausgabe](#die-ic10-ausgabe)
8. [Bestehenden Code importieren](#bestehenden-code-importieren)
9. [Den Code im Spiel verwenden](#den-code-im-spiel-verwenden)
10. [Beispiele](#beispiele)
11. [Grenzen und Warnungen](#grenzen-und-warnungen)
12. [Häufige Fragen](#häufige-fragen)

---

## Schnellstart

1. Öffne SortForge und stelle oben rechts die Sprache ein (**DE** / **EN**).
2. Wähle unter **Gerät** den Anschluss, an dem dein Logic Sorter hängt (z. B. `d0`).
3. Wähle den **Mode** (Standard: `1 Any`).
4. Füge über die Buttons **+ Prefab**, **+ Sorting Class**, **+ Slot-Typ**, **+ Menge** oder **+ Limit** Anweisungen hinzu und fülle die Felder aus.
5. Klicke rechts im IC10-Bereich auf **Kopieren**.
6. Füge den Code im Spiel in den IC-Editor ein, speichere ihn auf den Chip und lass den Chip einmal laufen.

Items, auf die die Filter zutreffen, gehen beim Sorter in den **zweiten Ausgang**, alle anderen in den **ersten**.

---

## Die Oberfläche im Überblick

Die Seite ist in zwei Bereiche geteilt (auf schmalen Bildschirmen untereinander):

| Bereich | Inhalt |
| --- | --- |
| **Links: Editor** | Einstellungsleiste, Buttons zum Hinzufügen, die Liste der Anweisungen |
| **Rechts: IC10** | Der erzeugte Code, Zähler für Zeilen und Sorter-Slots, Warnungen und der **Kopieren**-Button |

In der Kopfzeile findest du außerdem den Link zum Quellcode auf GitHub und den Sprachumschalter.

Überall, wo ein kleines **ⓘ** steht, bekommst du per Mauszeiger (oder durch Antippen) eine kurze Erklärung. Auch die Hinzufügen-Buttons haben einen Tooltip.

---

## Einstellungen

Die Einstellungsleiste steht über der Anweisungsliste.

### Gerät

Der Anschluss am IC-Gehäuse, an dem der Logic Sorter hängt: `d0` bis `d5`. `db` ist das Gerät, in dem der Chip selbst steckt.

### Speicher leeren (clr)

Fügt am Anfang `clr <Gerät>` ein. Damit wird der komplette Speicher des Sorters gelöscht, bevor die neuen Anweisungen geschrieben werden.
**Empfohlen** – sonst können alte Anweisungen hinter den neuen stehen bleiben, wenn das neue Programm kürzer ist als das alte.

### Mode setzen

Fügt `s <Gerät> Mode <Wert>` ein. Im Auswahlfeld daneben legst du fest, wie die Filter kombiniert werden (siehe [Der Mode](#der-mode-all-any-none)). Ohne Haken bleibt der Mode, der im Sorter bereits eingestellt ist.

### Register

Das Hilfsregister (`r0` bis `r15`), in dem jede Anweisung zusammengebaut wird, bevor sie mit `put` in den Sorter geschrieben wird. Nimm ein Register, das der Rest deines Skripts nicht benutzt.
Beim Code-Stil `sll / or` erscheint ein zweites Auswahlfeld für ein weiteres Register.
Im Kompakt-Modus werden keine Register gebraucht – das Feld ist dann ausgegraut.

### Code-Stil

Reine Schreibweise – das Ergebnis im Sorter ist in beiden Fällen identisch.

- **ins (Bitfeld einfügen)** – kürzer, braucht nur ein Register. Standard.
- **sll / or** – die klassische Variante mit Schieben und Verodern, braucht ein zweites Register.

### Kompakt (vorberechnete Zahlen)

Berechnet jede Anweisung vorab als fertige Zahl. Pro Anweisung entsteht dann nur **eine** Zeile (`put d0 0 589827`). Ideal, wenn der Code sonst zu lang für einen Chip wird; dafür weniger gut lesbar.
Bei Prefab-Filtern wird der Prefab-Name als Kommentar hinter die Zeile geschrieben, damit der Code lesbar bleibt und sich später wieder importieren lässt.

> Hinweis: Wenn bei **Slot-Typ** ein Name eingetragen ist, den SortForge nicht kennt, kann die Zahl nicht vorab berechnet werden. Diese eine Anweisung wird dann im normalen Stil ausgegeben und das Spiel löst den Wert auf.

### Kommentare

Schreibt vor jede Anweisung eine Kommentarzeile mit Klartext, z. B. `# 0: SortingClass = Ores`. Praktisch zum Nachvollziehen, kostet aber eine zusätzliche Zeile pro Anweisung.

---

## Anweisungen hinzufügen und bearbeiten

### Hinzufügen

Über die Buttons in der Werkzeugleiste:

| Button | Fügt hinzu |
| --- | --- |
| **+ Prefab** | Prefab ist gleich |
| **+ Sorting Class** | Sorting Class vergleichen |
| **+ Slot-Typ** | Slot-Typ vergleichen |
| **+ Menge** | Menge vergleichen |
| **+ Limit** | Nächste Anweisung begrenzen |

Neue Anweisungen landen immer am Ende der Liste. Den Typ einer bestehenden Anweisung kannst du jederzeit über das Auswahlfeld in der Zeile ändern – dort gibt es zusätzlich **Prefab ist ungleich**.

### Aufbau einer Zeile

Jede Zeile in der Liste besteht aus:

1. **Nummer** – der Speicherplatz im Sorter (beginnt bei 0).
2. **Typ** – Auswahlfeld mit ⓘ-Erklärung.
3. **Felder** – je nach Typ: Prefab-Name, Bedingung, Sorting Class, Slot-Typ oder Zahl.
4. **Ergebniswert** – die fertige 64-Bit-Zahl, die im Sorter landet (Mauszeiger darüber zeigt den Hex-Wert). Ist die Anweisung fehlerhaft, steht hier stattdessen die Fehlermeldung in Rot.
5. **Aktionen**:
   - **▲ / ▼** – nach oben / unten verschieben
   - **⧉** – duplizieren (die Kopie erscheint direkt darunter)
   - **✕** – entfernen

### Alle löschen

**Alle löschen** rechts in der Werkzeugleiste entfernt nach einer Rückfrage alle Anweisungen. Die Einstellungen bleiben erhalten.

### Reihenfolge

Die Reihenfolge in der Liste ist die Reihenfolge im Sorter-Speicher. Sie ist vor allem für **Limit**-Anweisungen wichtig, weil diese sich immer auf die direkt folgende Anweisung beziehen.

---

## Die Anweisungstypen

### Prefab ist gleich / Prefab ist ungleich

Trifft auf genau einen Item-Typ zu (bzw. bei *ungleich* auf alle außer diesem).

- Trage den **Prefab-Namen** ein, z. B. `ItemIronOre` oder `ItemSteelIngot`. Daneben siehst du den daraus berechneten Hash (`#…`).
- Alternativ kannst du direkt den **Hash als Zahl** eintragen.
- Der Name darf keine Leerzeichen und keine Anführungszeichen enthalten.

Im Code erscheint der Name als `HASH("ItemSteelIngot")`, das Spiel rechnet ihn selbst um.

> Tipp: Den Prefab-Namen eines Items findest du im Spiel in der Stationpedia.

### Sorting Class vergleichen

Filtert nach der Kategorie eines Items. Wähle eine **Bedingung** und eine **Sorting Class**:

`Default`, `Kits`, `Tools`, `Resources`, `Food`, `Clothing`, `Appliances`, `Atmospherics`, `Storage`, `Ores`, `Ices`

### Slot-Typ vergleichen

Filtert nach dem Slot-Typ, in den ein Item passt. Das Feld ist ein freies Textfeld. Erlaubt sind:

- ein Name mit Präfix, z. B. `SlotClass.Ore`, `SlotClass.Battery`, `SlotClass.Ingot`
- ein Name ohne Präfix, z. B. `Ore`
- direkt eine Zahl

Bekannte Namen rechnet SortForge selbst aus. Bei unbekannten Namen steht als Ergebniswert „Wert wird im Spiel aufgelöst“ – der Code funktioniert trotzdem, solange das Spiel den Namen kennt.

### Menge vergleichen

Filtert nach der Stapelgröße. Wähle eine Bedingung und eine Zahl zwischen `0` und `65535`, z. B. `> 10` für Stapel mit mehr als 10 Items.

### Nächste Anweisung begrenzen

Begrenzt die **direkt folgende** Anweisung: Sie greift nur für die angegebene Anzahl an Items (`0` bis `2147483647`). Achte deshalb darauf, dass die Limit-Anweisung unmittelbar vor der Anweisung steht, die sie begrenzen soll.

### Bedingungen

Bei Sorting Class, Slot-Typ und Menge wählst du eine Bedingung:

| Anzeige | Bedeutung |
| --- | --- |
| `= Equals` | gleich |
| `> Greater` | größer als |
| `< Less` | kleiner als |
| `≠ NotEquals` | ungleich |

---

## Der Mode: All, Any, None

Der Mode legt fest, wie die Filter zusammen entscheiden, ob ein Item ein **Treffer** ist:

| Wert | Mode | Ein Item ist ein Treffer, wenn … |
| --- | --- | --- |
| `0` | **All** | **alle** Filter zutreffen |
| `1` | **Any** | **mindestens ein** Filter zutrifft |
| `2` | **None** | **kein** Filter zutrifft |

Treffer gehen in den **zweiten** Ausgang des Sorters, alles andere in den **ersten**.

Faustregeln:

- Mehrere Items **aussortieren** (Eisenerz *oder* Kupfererz *oder* …) → **Any**
- Ein Item muss **mehrere Bedingungen gleichzeitig** erfüllen (z. B. Erz *und* Stapel > 10) → **All**
- Alles **außer** bestimmten Items aussortieren → **None**

---

## Die IC10-Ausgabe

Rechts siehst du den fertigen Code, der sich bei jeder Änderung sofort aktualisiert.

- **Zeilen-Zähler** (`n / 128 Zeilen`) – wird rot, wenn der Code nicht mehr auf einen Chip passt.
- **Slot-Zähler** (`n / 32 Slots`) – wird rot, wenn du mehr Anweisungen hast, als der Sorter speichern kann.
- **Warnungen** – erscheinen rot unter der Kopfzeile (siehe [Grenzen und Warnungen](#grenzen-und-warnungen)).
- **Kopieren** – kopiert den Code in die Zwischenablage. Der Button ist gesperrt, solange eine Anweisung fehlerhaft ist.

Beispiel (Stil `ins`, Mode Any, Sorting Class = Ores und Prefab = ItemSteelIngot):

```
clr d0
s d0 Mode 1
move r0 SorterInstruction.FilterSortingClassCompare
ins r0 Equals 8 8
ins r0 SortingClass.Ores 16 16
put d0 0 r0
move r0 SorterInstruction.FilterPrefabHashEquals
ins r0 HASH("ItemSteelIngot") 8 32
put d0 1 r0
```

Dasselbe kompakt mit Kommentaren:

```
clr d0
s d0 Mode 1
# 0: SortingClass = Ores
put d0 0 589827
# 1: Prefab = ItemSteelIngot
put d0 1 931885190401 # ItemSteelIngot
```

---

## Bestehenden Code importieren

Du hast schon Sorter-Code – selbst geschrieben, aus einem Forum oder von SortForge? Dann kannst du ihn wieder in die Liste laden:

1. Klicke auf **IC10 importieren**.
2. Füge den Code in das Textfeld ein.
3. Klicke auf **Übernehmen**.

Was dabei passiert:

- Alle `put`-Anweisungen werden ausgewertet und als Liste übernommen (sortiert nach Speicherplatz).
- Erkannt werden alle drei Stile (`ins`, `sll / or`, kompakte Zahlen) sowie `define`, `alias`, `move`, `add`, `sub`, `and`, `or`, `xor`, `sll`, `HASH("…")`, Hex- (`$FF`) und Binärzahlen (`%1010`).
- **Gerät**, **Speicher leeren** und **Mode** werden aus `clr` bzw. `s … Mode …` übernommen.
- Prefab-Namen werden wiederhergestellt, wenn sie als `HASH("…")` oder als Kommentar in der Zeile stehen. Sonst erscheint der Hash als Zahl.
- Enthält die Liste schon Anweisungen, wirst du gefragt, ob sie ersetzt werden sollen.

Zeilen, die nichts mit dem Sorter zu tun haben (z. B. `yield`, `j`, Sprungmarken), werden übersprungen. Dazu und zu unbekannten Werten zeigt der Dialog **Warnungen** mit Zeilennummer an. Der Import wird trotzdem übernommen, der Dialog bleibt aber offen, damit du die Warnungen lesen kannst – schließe ihn dann mit **Schließen**.

---

## Den Code im Spiel verwenden

1. Verbinde den **Logic Sorter** und ein **IC-Gehäuse** (IC Housing) über ein Datennetz.
2. Stelle am IC-Gehäuse den Anschluss (z. B. `d0`) auf den Sorter ein – das muss zur Einstellung **Gerät** in SortForge passen.
3. Lege einen IC10-Chip ein, öffne den Editor (z. B. über einen Computer mit IC Editor Motherboard), füge den kopierten Code ein und exportiere ihn auf den Chip.
4. Schalte das Gehäuse ein. Der Code läuft einmal durch und schreibt die Anweisungen in den Sorter.

Der Code hat keine Schleife – er muss nur einmal laufen. Die Anweisungen bleiben danach im Sorter gespeichert. Du kannst den Chip anschließend wiederverwenden oder den Code als Teil eines größeren Skripts einbauen (dann ein freies Register wählen).

---

## Beispiele

### Alle Erze aussortieren

| Einstellung | Wert |
| --- | --- |
| Mode | `1 Any` |
| Anweisung 0 | Sorting Class vergleichen: `= Equals` `Ores` |

Erze → zweiter Ausgang, alles andere → erster Ausgang.

### Mehrere bestimmte Items aussortieren

| Einstellung | Wert |
| --- | --- |
| Mode | `1 Any` |
| Anweisung 0 | Prefab ist gleich: `ItemIronOre` |
| Anweisung 1 | Prefab ist gleich: `ItemCopperOre` |
| Anweisung 2 | Prefab ist gleich: `ItemGoldOre` |

### Nur größere Erzstapel aussortieren

| Einstellung | Wert |
| --- | --- |
| Mode | `0 All` |
| Anweisung 0 | Sorting Class vergleichen: `= Equals` `Ores` |
| Anweisung 1 | Menge vergleichen: `> Greater` `10` |

Nur Items, die Erz sind **und** einen Stapel von mehr als 10 haben, gehen in den zweiten Ausgang.

### Alles außer Eis aussortieren

| Einstellung | Wert |
| --- | --- |
| Mode | `2 None` |
| Anweisung 0 | Sorting Class vergleichen: `= Equals` `Ices` |

Alles, was **kein** Eis ist, geht in den zweiten Ausgang.

---

## Grenzen und Warnungen

| Warnung | Ursache | Lösung |
| --- | --- | --- |
| *n fehlerhafte Anweisung(en)* | Ein Pflichtfeld ist leer oder ungültig (die Zeile ist rot umrandet). | Fehlermeldung in der Zeile lesen und Feld korrigieren. |
| *Zu viele Zeilen für einen Chip* | Mehr als **128 Zeilen**. | **Kompakt** aktivieren, **Kommentare** abschalten oder auf mehrere Chips aufteilen. |
| *n Zeile(n) länger als 90 Zeichen* | IC10 erlaubt höchstens **90 Zeichen** pro Zeile. | Meist ein sehr langer Prefab-Name – Hash direkt als Zahl eintragen. |
| *Der Sorter hat nur 32 Speicherplätze* | Mehr als **32 Anweisungen**. | Anweisungen zusammenfassen, z. B. Sorting Class statt vieler einzelner Prefabs. |

Mögliche Fehlermeldungen in einer Zeile:

- *Prefab-Name fehlt* / *Prefab-Name darf keine Leerzeichen/Anführungszeichen enthalten*
- *Slot-Typ fehlt* / *Slot-Typ darf keine Leerzeichen enthalten*
- *Wert muss zwischen … und … liegen* (Menge oder Limit außerhalb des erlaubten Bereichs)

---

## Häufige Fragen

**Werden meine Daten irgendwo hochgeladen?**
Nein. SortForge läuft komplett im Browser. Einstellungen, Anweisungen und die Sprache werden nur im lokalen Speicher deines Browsers abgelegt.

**Wie fange ich neu an?**
**Alle löschen** entfernt alle Anweisungen. Die Einstellungen bleiben, bis du sie änderst.

**Kann ich den Code auf ein anderes Gerät übertragen?**
Kopiere den Code und importiere ihn auf dem anderen Gerät über **IC10 importieren**.

**Was ist der Unterschied zwischen `ins` und `sll / or`?**
Nur die Schreibweise. Beide erzeugen im Sorter exakt dieselben Werte. `ins` ist kürzer und braucht nur ein Register.

**Was bedeuten die Zahlen in der Spalte rechts in jeder Zeile?**
Das ist der fertige 64-Bit-Wert, den die Anweisung in den Sorter schreibt – genau die Zahl, die im Kompakt-Modus im Code steht. Fährst du mit der Maus darüber, siehst du ihn als Hex-Wert.

**Wo finde ich die technischen Details zum Bit-Layout?**
In der [README des Projekts](https://github.com/Ghardo/stationeers-sort-forge#instruction-layout) und im [Stationeers Community Wiki – Logic Sorter](https://stationeers-wiki.com/Logic_Sorter).

**Ich habe einen Fehler gefunden / einen Wunsch.**
Gerne als Issue auf [GitHub](https://github.com/Ghardo/stationeers-sort-forge/issues).
