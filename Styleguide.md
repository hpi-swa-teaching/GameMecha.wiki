should be similar to morphic
use cascades
```
SomeClass>>doSomething
  "comment"
  | temp1 temp2 |
  self abandon.
```
indention:
```

```
Return:
```
^true
```
sei sparsam mit temporären Variablen (meist ist es besser eine neue Funktion anzulegen)
Blöcke:
```
submorphs do: [:aMorph | aMorph adaptToWorld: aWorld].
```
descriptive iterator names
no dot at end of block
return of last statement will be returned [nice to know]