[Kurvendisskussion](#kurvendiskussion)

[Tangente Normale](#tangente_normale)

[y=mx+n aus 2 Pkt](#y=mx+n_2pkt)

[Neigungswinkel](#neigungswinkel)

[Bogenlänge](#bogenlänge)

[d(Punkt, Graph)](#dpunkt-graph)

[Rotationsvolumen](#rotationsvolumen)


***

<div id=kurvendiskussion>

## Kurvendisskussion

Let's you calculate things like symmetry, Sattelpunkte and global extrema that aren't supported by the original casio GRAPH menu.

All menu options with "[" at the and make use of the Intervall specified at the beginning.

In general the function Sattelpunkte is able to calculate multiple different Sattelpunkte but in real use the SolveN function has dificulties to calculate for large functions.

Looks like this in Casio-Basic Code:
```
"Funktion"? -> Y11
Lbl H
"zu untersuchendes    Intervall [a;b]      a"? -> A
"b"? -> B
Lbl K
ClrText
Menu "Kurvendiskussion", "Zurück", 0, "Nullstellen", D, "Globale Extrema[", E, "Sattelpunkte", F, "Symmetrie", G, "Zeichnen       [", H, "Intervall ändern", I
Lbl D
"Nullstellen der Fnkt."
SolveN(Y11)◢
Goto K
Lbl E
ClrText
"Globales Minimum"
FMin(Y11, A, B)◢
"Globales Maximum"
FMax(Y11, A, B)◢
Goto K
Lbl F
ClrList 21 : ClrList 22 : ClrList 23 : ClrList 24
"Achtung nur          Annäherung durch TR"
"&#7F26;Y11,X)" -> Y16 : "&#7F27;Y11,X)" -> Y17
Prog "ABIA2 25"
1 -> Z
For 1 -> X To Dim List 21
	For 1 -> Y To Dim List 22
		If List 21[X] = List 22[Y] :Then
			List 21[X] -> List 23[Z] : Z + 1 -> Z
		IfEnd
	Next
Next
1 -> Z
0 -> S
"Checking f'''(X)!=0"
For 1 -> X To Dim List 23
	If Y17(List 23[X] - 0.001) > 0 And Y17(List 23[X] + 0.001) < 0 Or Y17(List 23[X] - 0.001) < 0 And Y17(List 23[X] + 0.001) > 0 :Then
		List 23[X] -> List 24[Z] : Z + 1 -> Z : 1 -> S
	IfEnd
Next
ClrText
If S = 0 :Then
	"keine Sattelpunkte"
IfEnd
If S = 1 :Then
	"Sattelpunkte:"
	For 1 -> X To Dim List 24
		Locate 1, X + 2, "(" : Locate 2, X + 2, List 24[X] : Locate 10, X + 2, "|" : Locate 11, X + 2, 11(List 24[X]) : Locate 19, X + 2, ")"
	Next◢
IfEnd
Goto K
Lbl G
ClrText
0 -> S
Y11(X) = Y11(﹣X) => 1 -> S
﹣Y11(﹣X) = Y11(X) => 2 -> S
S = 1 => Locate 1, 2, "achsensymmetr. zu x=0"◢
S = 2 => Locate 1, 2, "punktsymmetr. z (0|0)"◢
S = 0 => Locate 1, 2, "keine Symmetie"◢
Goto K
Lbl H
ViewWindow A, B, 1, ﹣10, 10
Graph Y=Y11◢
Goto K
```

</div>

<div id=tangente_normale>

## Tangente Normale

Calculates tangents and normals 

a) directly on a point of the function

b) from a point outside of the function

Looks like this in Casio-Basic Code:

```
"MX+N" -> 12
"AX+B" -> 13
Menu "Tangenten &amp; Normalen", "Zurück", 0, "auf dem Graphen", A, "von außerhalb", B
Lbl A
ClrText
"Funktion f(x)"? -> Y11
"x"? -> S
Y11(S) -> F
d/dx(Y11, S) -> M
ClrText
F - MS -> N
﹣1⌟M -> A
F - AS -> B
Locate 2, 2, "t=mx+n"
Locate 2, 3, "m="
Locate 2, 4, "n="
Locate 4, 3, M
Locate 4, 4, N
Locate 3, 5, "n=ax+b"
Locate 3, 6, "a="
Locate 3, 7, "b="
Locate 5, 6, A
Locate 5, 7, B◢
ClrGraph
ViewWindow S - 5, S + 5, 1, Y11(S) - 5, Y11(S) + 5
Graph Y=Y11
Tangent Y11, S
Normal Y11, S◢
```

</div>

<div id=y=mx+n_2pkt>

## y=mx+n aus 2 Pkt

Calculates a linear function from two given points.

Looks like this in Casio-Basic Code:

```
"(A|B) und (C|D)"
"A"? -> A
"B"? -> B
"C"? -> C
"D"? -> D
(D - B) / (C - A) -> M
B - A * M -> N
ClrText
Locate 3, 2, "y=mx+n"
Locate 3, 3, "m="
Locate 3, 4, "n="
Locate 5, 3, M
Locate 5, 4, N
Locate 3, 5, "Nullstelle:"
Locate 15, 5, ﹣N / M
Locate 3, 6, "Winkel:"
Locate 11, 6, atan M
Locate 15, 6, "°      "◢
﹣N / M -> R
ClrGraph
ViewWindow ﹣Abs (R) - 5, Abs (R) + 5, 1, (﹣Abs N) - 5, (Abs N) + 5
Graph Y=MX + N◢
"MX+N" -> Y11
```

</div>

<div id=neigungswinkel>

## Neigungswinkel

Calculates the increase of a function at a specific point in percent %.

Looks like this in Casio-Basic Code:

```
"Funktion"? -> Y11
"Stelle x0"? -> C
ClrText
Locate 3, 3, "α="
Locate 6, 3, atan d/dx(Y11, C)
Locate 12, 3, "°         "
Locate 3, 5, "entspr."
Locate 11, 5, d/dx(Y11, C) * 100
Locate 17, 5, "%         "◢
```

</div>

</div>

<div id=bogenlänge>

## Bogenlänge

Imagine a function like a rope, if you would pull it tight it would represent a lentgh. This length can be calculated with the help of this menu.

Looks like this in Casio-Basic Code:

```
"f(x)"? -> Y14
"Intervall [a|b]"
"a"? -> A
"b="? -> B
"&#7F26;Y14,X)" -> Y15
ClrText
Locate 7, 4, "Calculating"
∫(√(1 + (Y15)²), A, B) -> L
"" -> Y14
"" -> Y15
ClrText
Locate 2, 2, "Bogenlänge:"
Locate 2, 4, "L="
Locate 4, 4, L
Locate 2, 6, "Als 'L' gespeichert"◢
```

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