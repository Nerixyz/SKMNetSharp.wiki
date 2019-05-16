LightingConsole ist der Hauptteil von SKMNet#. Hier werden alle Informationen gespeichert, die die Anlage sendet.

## Constructor

Eine Instanz wird mit `new LightingConsole(ip, settings)` erstellt.
### IP
Die IP wird als `string` übergeben. Sie ist die Adresse der Anlage.
Bsp.: `"127.0.0.1"` verbindet sich mit localhost (meist der NT Offline Editor).
Die IP sollte identisch zur Libra funktionieren.
### ConsoleSettings
Grundsätzliche Einstellungen für die Verbindung.
- **Alle Booleans** werden als sog. Steckbrief an die Anlage gesendet.
- **SKMType** ist der Verbindungstyp [0 = Normal, 1 = TSD, 2 = MLC].
- **Bedienstelle**, gibt die Bedienstelle an, die bei allen Paketen gesendet wird.
- **Logger**, setzt den Logger-Typen, der zZt. Debug-Informationen loggt. (kann `null` sein)


## Events

### Errored
`LightingConsole.Errored` gibt Fehler innerhalb SKMNet# an den Client weiter. Der jeweilige Fehler befindet sich in der Exception.


## Fields

### Stromkreise
Enthält alle `SK`, die an den Client gesendet wurden.
### ActiveSK
Enthält alle `SK`, die in deren `Attrib != 0` und somit meist aktiv oder in der Maske sind.
### Paletten
Enthält IFCB, SKG, BLK (Stimmungen), DYN und CUR_SEL Palettenlisten. Die Liste zu einer Palette bekommt man mit `Paletten[MLPal.Flag]`.
### MLCParameters
Enthält die MLCParameter-Einstellungen für einen Parameter (z.B.: Red). Man erhält den Wert für einen bestimmten Parameter mit `MLCParameters.Find()`.


## Senden von Paketen

Ein Paket wird mit `LightingConsole.Query(paket)` gesendet. Optional kann ein Callback gesetzt werden, welches die Antwort der Anlage den Fehlercode zurückgibt.


## Methoden

**callback** ist wie bei dem Senden von Paletten, das meist einfach ein Packet gesendet wird.
### EditPal
Erstellt, löscht und editiert eine Palette. 
*Create- und EditScene* sind nur Wrapper für diese Funktion.

**Parameter:**
- **name** gibt den Namen der Palette an
- **number** gibt die Palettennummer an (auf eine Nachkommastelle gerundet)
- **type** gibt den Palettentyp an [I, F, C, B, SKG, BLK, DYN]
- **param** gibt an, welche Parameter gespeichert werden sollen [alle, beteiligte oder geänderte]
- **select** gibt an, welche SK gespeichert werden sollen [alle, angewählte]
- **smode** gibt den Schreibmodus an [alle, POS, FW, LED, MEDIA]
- **action** gibt das Bearbeitungskommando an [create, rename, delete, update]
### Select
Wählt `SK` oder `SKG` an.

**awType** = Anwahltyp [absolut, addierend, subtrahierend]
### Tasten
Es gibt drei Möglichkeiten mit Tasten zu interagieren:
- **Drücken** (PushKey): Drückt die Taste und lässt sie wieder los
- **Halten** (HoldKey): Drückt die Taste
- **Loslassen** (ReleaseKey): Lässt die Taste los
### PushChanges
Sendet alle Intensitäten der als `dirty` markierten `SK` in der Liste `src` in das Register `dst`.