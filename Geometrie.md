[Lagebeziehungen](#Lagebeziehungen)

[Vektoren](#Vektoren)

[Geraden](#Geraden)

[Ebenen](#Ebenen)

[Spiegeln](#Spiegeln)

[Sonstiges](#Sonstiges)

***

<div id=Lagebeziehungen>

## Lagebeziehungen

Looks like this in Casio-Basic Code:
```

```

</div>

<div id=Vektoren>

## Vektoren

Looks like this in Casio-Basic Code:
```

```

</div>

<div id=Geraden>

## Geraden

Looks like this in Casio-Basic Code:
```

```

</div>

<div id=Ebenen>

## Ebenen

Looks like this in Casio-Basic Code:
```

```

</div>

<div id=Spiegeln>

## Spiegeln

mirros a point, line or plane relative to a point P(x|y|z)

Looks like this in Casio-Basic Code:
```
Lbl 6
"Punkt an             Punkt  (1)           Gerade (2)           Ebene  (3)"? -> L
ClrText
"Koordinaten Punkt    P(x|y|z)             x"? -> S
"y"? -> Y
"z"? -> Z
ClrText
L = 1 => Goto P
L = 2 => Goto G
L = 3 => Goto E
Lbl P
"Zentrum              Z(x|y|z)             x"? -> P
"y"? -> Q
"z"? -> T
ClrText
Goto H
Lbl G
"Gerade"
"x"? -> A
"y"? -> B
"z"? -> C
"ax"? -> D
"ay"? -> E
"az"? -> F
((D * S + E * Y + F * Z - D * A - B * E - F * C)⌟(D² + E² + F²)) -> R
ClrText
A + R * D -> P
B + R * E -> Q
C + R * F -> T
ClrText
Goto H
Lbl E
"Ebene"
"ax+by+cz=d"
"a"? -> A
"b"? -> B
"c"? -> C
"d"? -> D
(D - AS - BY - CZ) / (A² + B² + C²) -> M
S + AM -> P
Y + BM -> Q
Z + CM -> T
Goto H
Lbl H
ClrText
"Koordinaten des      Fußpunktes"
Locate 1, 4, "x"
Locate 1, 5, "y"
Locate 1, 6, "z"
Locate 4, 4, P
Locate 4, 5, Q
Locate 4, 6, T◢
ClrText
"Koordinaten des      Bildpunktes"
2 * P - S -> U
2 * Q - Y -> V
2 * T - Z -> W
Locate 1, 4, "x"
Locate 1, 5, "y"
Locate 1, 6, "z"
Locate 4, 4, U
Locate 4, 5, V
Locate 4, 6, W◢
Goto 0
```

</div>

<div id=Sonstiges>

## Sonstiges

all the stuff that didN't fit into the other categories

- Dreieck -> calculates things like sidelengths andangles based on points
- Viereck|Pyramide -> does the same like Dreieck but for a square or pyramid
- Flugzeugaufgabe -> is all about a specific kategorie of tasks dealing with the reconstuction of a simple airplane flight

Looks like this in Casio-Basic Code:
```
Lbl 7
Menu "Sonstiges", "Zurück", 0, "Dreieck", A, "Viereck|Pyramide", B, "Flugzeugaufgabe", C
Lbl A
Deg
ClrText
"A(a,b,c)  B(d,e,f)   C(g,h,i)"
"a="? -> A
"b="? -> B
"c="? -> C
ClrText
"d="? -> D
"e="? -> E
"f="? -> F
ClrText
"g="? -> G
"h="? -> H
"i="? -> I
((((E - B) * (I - C) - (F - C) * (H - B))² + ((F - C) * (G - A) - (D - A) * (I - C))² + ((D - A) * (H - B) - (E - B) * (G - A))²) / 4) -> 
√((D - A)² + (E - B)² + (F - C)²) -> J
√((G - D)² + (H - E)² + (I - F)²) -> K
√((G - A)² + (H - B)² + (I - C)²) -> L
acos ((K² + L² - J²) / (2KL)) -> Z
acos ((L² + J² - K²) / (2LJ)) -> X
acos ((J² + K² - L²) / (2KJ)) -> Y
1⌟2 * KL * sin Z -> F
ClrText
F = 0 => "Punkte kollinear,    kein Dreieck"◢
ClrText
"Seitenlaengen:"
"AB = √      ="
"BC = √      ="
"AC = √      ="
Locate 7, 2, J²
Locate 7, 3, K²
Locate 7, 4, L²
Locate 16, 2, J
Locate 16, 3, K
Locate 16, 4, L◢
ClrText
"Winkel:"
"α (BAC)="
"β (CBA)="
"γ (ACB)="
Locate 10, 2, X
Locate 20, 2, "° "
Locate 10, 3, Y
Locate 20, 3, "° "
Locate 10, 4, Z
Locate 20, 4, "° "◢
ClrText
Locate 1, 2, "A ="
Locate 5, 2, F
Locate 1, 3, "  ="
Locate 5, 3, "√"
Locate 6, 3, 
Locate 1, 4, "  ="
Locate 5, 4, "√("
Locate 7, 4, 4 * 
Locate 12, 4, "4)"◢
Goto 7
Lbl B
Deg
ClrText
"Vier Punkte ABCD"
"A"
"x="? -> A
"y="? -> B
"z="? -> C
ClrText
"B"
"x="? -> D
"y="? -> E
"z="? -> F
ClrText
"C"
"x="? -> G
"y="? -> H
"z="? -> I
ClrText
"D"
"x="? -> J
"y="? -> K
"z="? -> L
√((D - A)² + (E - B)² + (F - C)²) -> M
√((G - D)² + (H - E)² + (I - F)²) -> N
√((J - G)² + (K - H)² + (L - I)²) -> O
√((A - J)² + (B - K)² + (C - L)²) -> P
√((A - G)² + (B - H)² + (C - I)²) -> Q
√((D - J)² + (E - K)² + (F - L)²) -> R
D - A -> D
E - B -> E
F - C -> F
G - A -> G
H - B -> H
I - C -> I
J - A -> J
K - B -> K
L - C -> L
Abs (((J * (EI - FH)) + (K * (FG - DI)) + (L * (DH - EG)))) -> Y
ClrText
Y != 0 => Locate 1, 3, "nicht komplanar,"
Y != 0 => Locate 1, 4, "Pyramide"◢
Y = 0 => "komplanar, Viereck"◢
acos ((M² + P² - R²) / (2MP)) -> S
acos ((M² + N² - Q²) / (2MN)) -> T
acos ((N² + O² - R²) / (2NO)) -> U
acos ((P² + O² - Q²) / (2PO)) -> V
1⌟2 * MP * sin S + 0.5 * NO * sin U -> W
ClrText
"Seitenlängen:"
"AB = √      ="
"BC = √      ="
"CD = √      ="
"DA = √      ="
Locate 7, 2, M²
Locate 7, 3, N²
Locate 7, 4, O²
Locate 7, 5, P²
Locate 14, 2, M
Locate 14, 3, N
Locate 14, 4, O
Locate 14, 5, P◢
ClrText
"Winkel:"
"α bei A="
"β bei B="
"γ bei C="
"δ bei D="
Locate 10, 2, S
Locate 20, 2, "° "
Locate 10, 3, T
Locate 20, 3, "° "
Locate 10, 4, U
Locate 20, 4, "° "
Locate 10, 5, V
Locate 20, 5, "° "◢
ClrText
Y = 0 => Goto J
Y != 0 => Goto K
Lbl J
0.5 * √((EI - FH)² + (FG - DI)² + (DH - EG)²) -> A
0.5 * √((HL - IK)² + (IJ - GL)² + (GK - HJ)²) -> B
Locate 1, 2, "A="
Locate 8, 2, A + B
Locate 1, 3, "A =√"
Locate 8, 3, A²
Locate 1, 4, "A ="
Locate 8, 4, A
Locate 1, 5, "A =√"
Locate 8, 5, B²
Locate 1, 6, "A ="
Locate 8, 6, B◢
Goto 7
Lbl K
0.5 * √((EI - FH)² + (FG - DI)² + (DH - EG)²) -> A
Locate 1, 2, "Volumen (¹₆ Spatpr.)"
Locate 1, 3, "V   ="
Locate 7, 3, (1 / 6) * Y
Locate 1, 4, "A="
Locate 7, 4, A
Locate 1, 5, "h="
Locate 7, 5, 0.5 * Y / A◢
Goto 7
Lbl C
Menu "Flugzeugaufgabe", "Zurück", 7, "4 Punkte, Zeit t", M, "2 Geraden, Geschw.", N, "2 Pkt.,t ,1 Ger.", O
ClrText
Lbl M
"Startpunkt 1"
"x"? -> A
"y"? -> B
"z"? -> C
"Zielpunkt 1"
"x"? -> D
"y"? -> E
"z"? -> F
"Zeit 1"? -> M
ClrText
"Startpunkt 2"
"x"? -> G
"y"? -> H
"z"? -> I
"Zielpunkt 2"
"x"? -> J
"y"? -> K
"z"? -> L
"Zeit 2"? -> N
"Intervall [a|b]"
"a"? -> V
"b"? -> W
Lbl 9
Y=Type
"(√((A+X*((D-A)⌟M)-(G+X*((J-G)⌟N)))²+(B+X*((E-B)⌟M)-(H+X*((K-H)⌟N)))²+(C+X*((F-C)⌟M)-(I+X*((L-I)⌟N)))²))" -> 11
"Minimaler Abstand"
ClrText
Locate 6, 4, "Calculating"
FMin(Y11, V, W)◢
"Im Grafikmenü als Y11"◢
Goto 7
Lbl N
"Startpunkte beachten!Gerade 1"
"x"? -> A
"y"? -> B
"z"? -> C
"ax"? -> D
"ay"? -> E
"az"? -> F
"Geschwindigkeit 1"? -> M
ClrText
"Gerade 2"
"x"? -> G
"y"? -> H
"z"? -> I
"ax"? -> J
"ay"? -> K
"az"? -> L
"Geschwindigkeit 2"? -> N
"Intervall [a|b]"
"a"? -> V
"b"? -> W
(√(D² + E² + F²)) -> O
(√(J² + K² + L²)) -> P
Y=Type
"(√((A+((X*M*D)⌟O)-(G+((X*N*J)⌟P)))²+(B+((X*M*E)⌟O)-(H+((X*N*K)⌟P)))²+(C+((X*M*F)⌟O)-(I+((X*N*L)⌟P)))²))" -> 11
"Minimaler Abstand"
ClrText
Locate 6, 4, "Calculating"
FMin(Y11, V, W)◢
"Im Grafikmenü als Y11"◢
Goto 7
Lbl O
"Startpunkt 1"
"x"? -> A
"y"? -> B
"z"? -> C
"Zielpunkt 1"
"x"? -> D
"y"? -> E
"z"? -> F
"Zeit 1"? -> M
"Gerade 2"
"x"? -> G
"y"? -> H
"z"? -> I
"ax"? -> J
"ay"? -> K
"az"? -> L
"Geschwindigkeit 2"? -> N
"Intervall [a|b]"
"a"? -> V
"b"? -> W
√(J² + K² + L²) -> S
G + (J / S) * N -> J
H + (K / S) * N -> K
I + (L / S) * N -> L
√((J - G)² + (K - H)² + (L - I)²) / N -> N
Goto 9
```

</div>