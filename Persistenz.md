# Persistenz
## Speicherdateien
Der Spielstand wird in einem Ordner gespeichert, dessen Name der Name des Spielstands ist. Folgende Dateien sind dort enthalten:
* Allgemeindatei: Enthält allgemeine Informationen zum Spielstand.
  * Spielversionsnummer
  * Verstrichene Zeit
* Spielerdatei: Pro Spieler eine Datei, die fest benannt werden.
  * Spielername
  * Spielerfarbe
  * Ressourcenmanager
    * Lagerkapazität
    * Ressourcenmenge
      * Für jede Ressource die Anzahl, die enthalten ist (die Anzahl der verschiedenen Ressourcen wird anhand des Enums bestimmt)
  * Gebäudeliste
    * 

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

## Speichern

