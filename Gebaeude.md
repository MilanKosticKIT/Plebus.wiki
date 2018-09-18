TBD

### Attribute
```
private int hoeheY  
private int breiteX  
private positionX  
private positionY  
private int gebaeudeStufe  
private Spieler besitzenderSpieler 
```

### Methoden
```
public abstract  Map<int,RessourcenMenge> getBaukosten()
public abstract Set<BaugrundTypen> getBaugrundTypen()  
public Spieler getBesitzendenSpieler() 
public void stufeErhoehen ()
```
## Erklärungen  

`private int gebaeudeStufe`  
  Spiegelt die aktuelle Stufe des Gebäudes wieder.  
  Beginnt bei 1 wenn das Gebäude gebaut wird und zählt kontinuierlich hoch.  

`public abstract getBaukosten () : Map<int,RessourcenMenge>`  
  Die int stellt die Verbesserungsstufe des Gebäudes dar.