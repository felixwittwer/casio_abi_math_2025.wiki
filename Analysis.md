# Analysis

Kurvendisskussion

Tangente Normale

y=mx+n aus 2 Pkt

Neigungswinkel

Bogenlänge

[d(Punkt, Graph)](#d_punkt_graph)

Rotationsvolumen


***

<div id=d_punkt_graph>

## d(Punkt, Graph) 

Calculates maximum and minimum distance from a point (A|B) to a function f(x).

Looks like this in Casio-Basic Code

```
"Punkt (A|B)"
"A"? -> A
"B"? -> B
"Funktion"? -> Y14
"Intervall [a|b]"
"a"? -> E
"b"? -> F
"(√((A-X)²+(B-(Y14(X)))²))" -> Y15
"Minimaler (1) oder   maximaler (2) Abstand"? -> C
ClrText
Locate 6, 4, "Calculating"
Locate 4, 5, "Angabe von (x|d)"
C = 1 => FMin(Y15, E, F)◢
C = 2 => FMax(Y15, E, F)◢
```
</div>