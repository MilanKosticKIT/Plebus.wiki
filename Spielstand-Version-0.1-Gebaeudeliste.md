Die Anzahl und Reihenfolge der Listen der Gebäudetypen wird durch die Reihenfolge des Enums [Gebäudetypen](https://github.com/MilanKosticKIT/Plebus/wiki/GebaeudeTypen) bestimmt.  
Einzelne Gebäude werden durch das Trennzeichen **TBD** getrennt.  
Einzelne Listen werden durch ein zusätzliches Trennzeichen nach dem Trennzeichen (für das beenden eines Gebäudes) getrennt.  
<br>
Für alle Gebäude werden zuerst die Daten für Gebäude in folgender Reihenfolge gespeichert:  

### Gebäude
* int positionX
* int positionY
* int gebaeudeStufe

<br>
Für ErzeugendenGebaeude werden dann folgende Attribute angehängt:  

### ErzeugerGebaeude
* long produktionAnfangZeitpunkt
* long produktionEndeZeitpunkt
* long arbeitsFortschritt

Bei Wohnhaus allerdings werden nach den Gebäudedaten die folgenden angehängt:
### Wohnhaus
* long produktionAnfangZeitpunkt
* long produktionEndeZeitpunkt
* int bewohnerAnzahl