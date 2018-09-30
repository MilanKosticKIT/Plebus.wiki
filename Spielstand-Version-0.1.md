## Speichern

### Speicherdateien
Die Eingabe, Ausgabe kann mit einem Random Access File gelöst werden.
Der Spielstand wird in einem Ordner gespeichert, dessen Name der Name des Spielstands ist. Folgende Dateien sind dort enthalten:
* Allgemeindatei: Enthält allgemeine Informationen zum Spielstand.
  * Spielversionsnummer
  * Verstrichene Zeit
* Spielerdatei: Pro Spieler eine Datei, die fest benannt werden.
  * Spielername
  * Spielerfarbe
  * Ressourcenmanager
    * Lagerkapazität
    * [Ressourcenmenge](https://github.com/MilanKosticKIT/Plebus/wiki/Ressourcenmenge)
      * Für jede Ressource die Anzahl, die enthalten ist (die Anzahl und Reihenfolge der verschiedenen Ressourcen wird anhand des Enums bestimmt).
  * [Gebäudeliste](https://github.com/MilanKosticKIT/Plebus/wiki/Spielstand-Version-0.1-Gebaeudeliste)
    * Liste der einzelnen Gebäude jeweils nach Typ getrennt (die Anzahl und Reihenfolge der Gebäudetypen wird durch die Reihenfolge des Enums bestimmt).
* Karte
  * X Länge der Karte.
  * Y Länge der Karte.
  * Liste der Rasterfelder. Zeilenweise Speicherung der Tabelle. Im einzelnen Rasterfeld wird nur der Untergrund (int statt des Enums) gespeichert.  

## Laden
### Reihenfolge der Klassenerzeugung beim Laden
1. Rasterfeld (ohne Gebäude)
2. Spielfeld 
<br><br>
3. RessourcenMenge 
4. Ressourcenmanager 
5. Spieler (leere Produktionsliste) 
<br><br>
6. RessourcenMenge
7. Gebäude
***
[Programmversionen](https://github.com/MilanKosticKIT/Plebus/wiki/Programmversionen) > 
[Spielstand Version 0.1]()