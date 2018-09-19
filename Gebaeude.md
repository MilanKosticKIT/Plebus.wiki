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
public abstract RessourcenMenge getVerbesserungsKosten()  
public abstract Set<BaugrundTypen> getBaugrundTypen()  
public Spieler getBesitzendenSpieler() 
public void stufeErhoehen (). 
```
## Erklärungen  
Beim Bauen wird der Konstruktion aufgerufen.
#### Attribute
`private int gebaeudeStufe`  
  Spiegelt die aktuelle Stufe des Gebäudes wieder.  
  Beginnt bei 1 wenn das Gebäude gebaut wird und zählt kontinuierlich hoch.  
<br>

#### Methoden  

`public abstract getVerbesserungsKosten () : RessourcenMenge`  
  Gibt die RessourcenMenge zurück, in der die Kosten zum Verbessern des Gebäudes stehen.  
<br>
`public abstract Set<BaugrundTypen> getBaugrundTypen`  
**TBD**  
<br>
`public Spieler getBesitzendenSpieler()`  
**TBD**  
<br>
`public void stufeErhoehen`  
**TBD**  