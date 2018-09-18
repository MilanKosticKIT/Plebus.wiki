TBD

### Attribute
```
private int hoeheY  
private int breiteX  
private positionX  
private positionY  
private int gebaeudeStufe  
private Map<int,RessourcenMenge> verbesserungsKosten  
private Spieler besitzenderSpieler 
```

### Methoden
```
public **static**  RessourcenMenge getBauKosten()  
public abstract RessourcenMenge getVerbesserungsKosten()  
public abstract Set<BaugrundTypen> getBaugrundTypen()  
public Spieler getBesitzendenSpieler() 
public void stufeErhoehen (). 
```
## Erklärungen  

Beim Bauen wird der Konstruktion aufgerufen aufgerufen

`private int gebaeudeStufe`  
  Spiegelt die aktuelle Stufe des Gebäudes wieder.  
  Beginnt bei 1 wenn das Gebäude gebaut wird und zählt kontinuierlich hoch.  

`public abstract getVerbesserungsKosten () : RessourcenMenge`  
  Gibt die RessourcenMenge zurück, in der die Kosten zum Verbessern des Gebäudes stehen.