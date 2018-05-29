müssen SWA Studenten den Code verstehen?
	- nein nicht unbedingt, aber Code sollte so sein, dass man reingucken
	- ruhig auch Beispiele mit Text dokumentiert
	
	
Acceptance Tests mit Text und auch automatisiert durchlaufen lassen


Kollisionserkennung 
	Kollisionscode opptimieren
	evtl mit Datanstrukturen (spatial Hash, Quadtree)
	
	
Textlayouter benutzt evtl Pixelgenaue Kollision.


performance tests


evtl. profiling möglichkeiten bei der Kollision einbauen


QUALITY OVER QUANTITY


is it normal to spend 2/3 of time with writing and debugging tests?
>>>it is normal :)


Unterschied bounds, full boundsAntworten
bounds verwenden



Questions to patrick concerning collision
TranslationMorph?
>>ja verwendenGM

existing intersection methods?
nur die, die man findet, wenn man nach intersects sucht, glaube ich

Achtung es gibt schon was um die rotaierten koordinaten zu bekommen >>> sollen das nehmen

Können wir onside customer als practice vorstellen
können onside customer nehmen, aber sollten das nochmal ansehen. Hier auch besonderen anforderungen das es library werden soll (interne Anforderungen sind auch externe)


his ideas?
>>>Kollision performanter machen

Should we test collision hierarchically?
>>>entweder das testen weiter refactorn aber is abstract nicht unbedingt nötig
>>>einige methoden, wie das add morph oder so müssen aber glaube nicht alle methoden hierarchisch machen
