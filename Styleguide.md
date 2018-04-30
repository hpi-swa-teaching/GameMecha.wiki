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
return:
```
^true
```
Temporary Variables

sei sparsam mit temporären Variablen (meist ist es besser eine neue Funktion anzulegen)
Blöcke:

descriptive iterator names

no dot at end of block

return of last statement will be returned [nice to know]

```
submorphs do: [:aMorph | aMorph adaptToWorld: aWorld].
```
Category Names:

stepping and presenter

initialization


Cascaden:

benutzt sie!
