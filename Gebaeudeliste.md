Die Funktionsweise der Klasse ``GebaeudeListe``:
* Es gibt ein Enum Gebaeudetyp mit allen Gebaeudetypen drin (entweder in der Klasse oder außerhalb).
* Die Klasse enthält eine Map<Gebaeudetyp,List<? extends Gebaeude>>, in der alle Gebaeude gespeichert werden.
* Bei jeder Aktion muss per Gebaeudetyp-Parameter angegeben werden, auf welcher Liste diese ausgeführt werden soll.
