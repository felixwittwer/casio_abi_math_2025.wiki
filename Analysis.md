[Kurvendisskussion](#kurvendiskussion)

[Tangente Normale](#tangente_normale)

[y=mx+n aus 2 Pkt](#y=mx+n_2pkt)

[Neigungswinkel](#neigungswinkel)

[Bogenlänge](#bogenlänge)

[d(Punkt, Graph)](#d_punkt_graph)

[Rotationsvolumen](#rotationsvolumen)


***

<div id=kurvendiskussion>

## Kurvendisskussion



</div>

<div id=tangente_normale>

## Tangente Normale



</div>

<div id=y=mx+n_2pkt>

## y=mx+n aus 2 Pkt



</div>

<div id=neigungswinkel>

## Neigungswinkel



</div>

</div>

<div id=bogenlänge>

## Bogenlänge



</div>

<div id=d_punkt_graph>

## d(Punkt, Graph) 

Calculates maximum and minimum distance from a point (A|B) to a function f(x).

Looks like this in Casio-Basic Code:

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

<div id=rotationsvolumen>

## Rotationsvolumen 

Calculates the Volume of a function f(x) when rotated.

Looks like this in Casio-Basic Code:

```
"f(x)="? -> Y14
"Intervall [a|b]"
"a="? -> A
"b="? -> B
ClrText
Locate 7, 4, "Calculating"
∫(Y14², A, B) -> O
πO -> V
ClrText
Locate 2, 3, "V="
Locate 5, 3, V
Locate 2, 4, " =π·"
Locate 6, 4, O
Locate 2, 6, "Als 'V' gespeichert"◢
```

</div>