should be similar to morphic

use cascades

no empty lines at begining
```
SomeClass>>doSomething
  "comment"
  | temp1 temp2 |
  self abandon.
```
### indention:
```
^someObject
  message;
    veryLongKeywordMessageWith: aParameter1
    with: aParameter2
    with: aParameter2;
  yourself;
```
### return:
```
^true
```
Temporary Variables

sei sparsam mit temporären Variablen (meist ist es besser eine neue Funktion anzulegen)
### Blöcke:

descriptive iterator names

no dot at end of block

return of last statement will be returned [nice to know]

```
submorphs do: [:aMorph | aMorph adaptToWorld: aWorld].
```
### Category Names:

stepping and presenter

initialization
