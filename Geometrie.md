[Lagebeziehungen](#Lagebeziehungen)

[Vektoren](#Vektoren)

[Geraden](#Geraden)

[Ebenen](#Ebenen)

[Spiegeln](#Spiegeln)

[Sonstiges](#Sonstiges)

***

<div id=Lagebeziehungen>

## Lagebeziehungen

calculates everything that has to do with the position of points, lines and planes in relation to each other

Looks like this in Casio-Basic Code:
```
Lbl 0
ClrText
Menu "Lagebeziehungen", "Zurück", 1, "Punkt  - Punkt", 2, "Punkt  - Gerade", 3, "Punkt  - Ebene", 4, "Gerade - Gerade", 5, "Gerade - Ebene", 6, "Ebene  - Ebene", 7
Lbl 1
Prog "ABIG1 25"
Lbl 2
"Punkt - Punkt"
"P1"
"x1"? -> A
"y1"? -> B
"z1"? -> C
ClrText
"P2"
"x2"? -> D
"y2"? -> E
"z2"? -> F
(A - D)² + (B - E)² + (C - F)² -> G
ClrText
"d=√"
" ="
Locate 3, 2, √G
Locate 4, 1, G
Locate 1, 4, "->"
Locate 1, 5, "x="
Locate 4, 4, A
Locate 4, 5, B
Locate 4, 6, C
Locate 6, 5, "+t "
Locate 9, 4, D - A
Locate 9, 5, E - B
Locate 9, 6, F - C◢
Goto 0
Lbl 3
"Punkt - Gerade"
"P1"
"x1"? -> A
"y1"? -> B
"z1"? -> C
ClrText
"Gerade"
"x0"? -> D
"y0"? -> E
"z0"? -> F
"ax"? -> G
"ay"? -> H
"az"? -> I
A - D -> J
B - E -> K
C - F -> L
KI - LH -> M
LG - JI -> N
JH - KG -> O
G² + H² + I² -> P
M² + N² + O² -> Q
ClrText
"d=√"
Locate 4, 1, Q⌟P
" ="
Locate 3, 2, √Q⌟P◢
Goto 0
Lbl 4
"Punkt - Ebene"
"P1"
"x1"? -> A
"y1"? -> B
"z1"? -> C
"Ebene"
"ax+by+cz=d"
"a"? -> D
"b"? -> E
"c"? -> F
"d"? -> G
If D != 0 :Then
	1 -> I
	1 -> J
	(G - E - F)⌟D -> H
Else 
	
	If E != 0 :Then
		1 -> H
		1 -> J
		(G - D - F)⌟E -> I
	Else 
		
		1 -> H
		1 -> I
		(G - D - E)⌟F -> J
	IfEnd
IfEnd
Abs (AD - HD + BE - IE + CF - JF) -> K
D² + E² + F² -> L
ClrText
"d="
Locate 3, 1, K
"  /√"
Locate 5, 2, L
" ="
Locate 3, 3, K / √L◢
Goto 0
Lbl 5
"Gerade - Gerade"
"Gerade 1"
"x1"? -> A
"y1"? -> B
"z1"? -> C
"ax"? -> D
"ay"? -> E
"az"? -> F
ClrText
"Gerade 2"
"x2"? -> G
"y2"? -> H
"z2"? -> I
"bx"? -> J
"by"? -> K
"bz"? -> L
ClrText
If (DK = JE) And (DL = JF) And (EL = FK) :Then
	If (AK - GK = BJ - HJ) And (BL - HL = CK - IK) And (LA - LG = JC - JI) :Then
		"g1 = g2"◢
	Else 
		
		"g1 || g2"
		A - G -> P
		B - H -> Q
		C - I -> R
		QL - RK -> S
		RJ - PL -> U
		PK - QJ -> V
		S² + U² + V² -> W
		J² + K² + L² -> X
		"d=√"
		" "
		Locate 4, 2, W
		Locate 3, 3, "/√"
		Locate 5, 3, X
		" ="
		Locate 3, 4, √W⌟X◢
	IfEnd
Else 
	
	EL - FK -> M
	FJ - DL -> N
	DK - EJ -> O
	If MG + NH + OI = MA + NB + OC : Then If M = 0 :Then
			If N = 0 :Then
				(DH + AE - DB - GE)⌟(JE - DK) -> T
			Else 
				
			(FG + CD - AF - ID)⌟(LD - JF) -> T : IfEnd
		Else 
			
		(IE + BF - CE - HF)⌟(KF - LE) -> T : IfEnd
		"Schnittpunkt:"
		" "
		"S="
		" "
		Locate 4, 2, G + TJ
		Locate 4, 3, H + TK
		Locate 4, 4, I + TL
		"Winkel="
		acos Abs ((DJ + EK + FL)⌟(√((D² + E² + F²)(J² + K² + L²))) -> W
		sin (π⌟2) = 1 => 180W / π -> W
		(Int (100W)) / 100 -> W
		Locate 9, 5, W
		Locate 14, 5, "°"◢
	Else 
		
		"windschief"
		Abs (M(A - G) + N(B - H) + O(C - I)) -> Y
		M² + N² + O² -> Z
		"d="
		Locate 4, 2, Y
		"  /√"
		Locate 5, 3, Z
		" ="
		Locate 3, 4, Y⌟√Z◢
	IfEnd
IfEnd
Goto 0
Lbl 6
"Gerade - Ebene"
"Gerade"
"x0"? -> A
"y0"? -> B
"z0"? -> C
ClrText
"ax"? -> D
"ay"? -> E
"az"? -> F
ClrText
"Ebene"
"ax+by+cz=d"
"a"? -> P
"b"? -> Q
"c"? -> R
"d"? -> U
ClrText
If PD + QE + RF = 0 :Then
	If PA + QB + RC = U :Then
		"g  E"◢
	Else 
		
		"g || E"
		If P != 0 :Then
			1 -> H
			1 -> I
			(U - R - Q)⌟P -> G
		Else 
			
			If Q != 0 :Then
				1 -> G
				1 -> I
				(U - R - P)⌟Q -> H
			Else 
				
				1 -> H
				1 -> G
				(U - P - Q)⌟R -> I
			IfEnd
		IfEnd
		Abs (PA - PG + QB - QH + RC - RI) -> K
		P² + Q² + R² -> L
		"d="
		Locate 3, 2, K
		"  /√"
		Locate 5, 3, L
		" ="
		Locate 3, 4, K / √L◢
	IfEnd
Else 
	
	(U - PA - QB - RC)⌟(PD + QE + RF) -> T
	"Schnittpunkt:"
	" "
	"S="
	" "
	Locate 4, 2, A + TD
	Locate 4, 3, B + TE
	Locate 4, 4, C + TF
	asin Abs ((PD + QE + RF)⌟√((P² + Q² + R²)(D² + E² + F²))) -> W
	sin (π⌟2) = 1 => 180W / π -> W
	(Int (100W)) / 100 -> W
	"Winkel="
	Locate 9, 5, W
	Locate 14, 5, "°"◢
IfEnd
Goto 0
Lbl 7
"Bitte nur ganzzahligeKoeffizienten,       ggf. Erweitern notw."◢
ClrText
"Ebene - Ebene"
"ax+by+cz=d"
"Ebene 1"
"a"? -> H
"b"? -> G
"c"? -> F
"d"? -> E
"Ebene 2"
"a"? -> D
"b"? -> C
"c"? -> B
"d"? -> A
ClrText
If CH = DG And CF = BG And BH = FD :Then
	If (H != 0 And DE = HA) Or (G != 0 And EC = GA) Or (F != 0 And EB = FA) :Then
		"E1 = E2"◢
	Else 
		
		"E1 || E2"◢
		If H != 0 :Then
			1 -> J
			1 -> K
			(E - F - G)⌟H -> I
		Else 
			
			If G != 0 :Then
				1 -> I
				1 -> K
				(E - F - H)⌟G -> J
			Else 
				
				1 -> I
				1 -> K
				(E - H - G)⌟F -> K
			IfEnd
		IfEnd
		If D != 0 :Then
			1 -> M
			1 -> N
			(A - B - C)⌟D -> L
		Else 
			
			If C != 0 :Then
				1 -> N
				1 -> L
				(A - D - B)⌟C -> M
			Else 
				
				1 -> L
				1 -> M
				(A - C - D)⌟B -> N
			IfEnd
		IfEnd
		Abs (IH - LH + JG - MG + KF - NF) -> O
		H² + G² + F² -> P
		ClrText
		Locate 1, 2, "d="
		Locate 3, 2, O
		Locate 3, 3, "/√"
		Locate 5, 3, P
		Locate 2, 4, "="
		Locate 3, 4, O / √P◢
	IfEnd
Else 
	
	"Schnittgerade"
	GB - FC -> I
	FD - BH -> J
	HC - GD -> K
	If D != 0 :Then
		If J != 0 :Then
			(DE + HC - DG - HA)⌟J -> Z
			(A - C - BZ)⌟D -> X
			1 -> Y
		Else 
			
			(DE + BH - DF - HA)⌟﹣K -> Y
			(A - B - CY)⌟D -> X
			1 -> Z
		IfEnd
	Else 
		
		If C != 0 :Then
			If K != 0 :Then
				(CE + BG - FC - GA)⌟K -> X
				(A - B - DX)⌟C -> Y
				1 -> Z
			Else 
				
				(CE + DG - HC - GA)⌟﹣I -> Z
				(A - D - BZ)⌟C -> Y
				1 -> X
			IfEnd
		Else 
			
			If I != 0 :Then
				(BE + FD - BH - FA)⌟I -> Y
				(A - D - CY)⌟B -> Z
				1 -> X
			Else 
				
				(BE + FC - GB - FA)⌟﹣J -> X
				(A - C - DX)⌟B -> Z
				1 -> Y
			IfEnd
		IfEnd
	IfEnd
	GCD(I, J, K) -> θ
	I / θ -> I
	J / θ -> J
	K / θ -> K
	ClrText
	Locate 1, 4, "x="
	Locate 4, 3, X
	Locate 4, 4, Y
	Locate 4, 5, Z
	Locate 12, 4, "+t "
	Locate 15, 3, I
	Locate 15, 4, J
	Locate 15, 5, K
	Locate 1, 6, "Winkel="
	acos Abs ((HD + GC + FB)⌟√((H² + G² + F²)(D² + C² + B²))) -> W
	sin (π⌟2) = 1 => 180W / π -> W
	(Int (100W)) / 100 -> W
	Locate 9, 6, W
	Locate 14, 6, "°"◢
IfEnd
Goto 0
```

</div>

<div id=Vektoren>

## Vektoren

calculates everything that hat to do something with vectors e.g. converts points to vectors, vector to points, lenght of vectors, ...

Looks like this in Casio-Basic Code:
```
Lbl 0
ClrText
Menu "Vektoren", "Zurück", 1, "Vektor aus Pnkte", 2, "Punkt aus Vektor", 3, "Vektorlänge", 4, "Lineare Abhängigkeit", 5, "Einheitsvektor", 6, "zwei Vektoren", 7, "Dreiecksfläche", 8
Lbl 1
Prog "ABIG1 25"
Lbl 2
"x Punkt A"? -> A : "y Punkt A"? -> B : "z Punkt A"? -> C : ClrText
"x Punkt B"? -> D : "y Punkt B"? -> E : "z Punkt B"? -> F : ClrText
Locate 1, 1, "-->" : Locate 1, 2, "AB=" : Locate 5, 1, D - A : Locate 5, 2, E - B : Locate 5, 3, F - C
Locate 11, 1, "-->" : Locate 11, 2, "BA=" : Locate 15, 1, A - D : Locate 15, 2, B - E : Locate 15, 3, C - F
Locate 1, 4, "AB=√x²+y²+z²" : Locate 1, 5, "AB=" : Locate 4, 5, √((D - A) ^ 2 + (E - B) ^ 2 + (F - C) ^ 2)
Locate 2, 6, "A(" : Locate 4, 6, A : Locate 8, 6, "|" : Locate 9, 6, B : Locate 13, 6, "|" : Locate 14, 6, C : Locate 18, 6, ")"
Locate 2, 7, "B(" : Locate 4, 7, D : Locate 8, 7, "|" : Locate 9, 7, E : Locate 13, 7, "|" : Locate 14, 7, F : Locate 18, 7, ")"
Goto K
Lbl 3
"x Punkt A"? -> A : "y Punkt A"? -> B : "z Punkt A"? -> C : ClrText
"x Vektor"? -> D : "y Vektor"? -> E : "z Vektor"? -> F : ClrText
Locate 2, 2, "A(" : Locate 4, 2, A : Locate 8, 2, "|" : Locate 9, 2, B : Locate 13, 2, "|" : Locate 14, 2, C : Locate 18, 2, ")"
Locate 2, 3, "B(" : Locate 4, 3, A + D : Locate 8, 3, "|" : Locate 9, 3, B + E : Locate 13, 3, "|" : Locate 14, 3, C + F : Locate 18, 3, ")"
Locate 2, 5, "-->" : Locate 2, 6, "AB=" : Locate 6, 5, D : Locate 6, 6, E : Locate 6, 7, F
Locate 10, 5, "AB=√x²+y²+z²" : Locate 10, 6, "AB=" : Locate 13, 6, √((D) ^ 2 + (E) ^ 2 + (F) ^ 2)
Goto K
Lbl 4
"x Vektor"? -> A : "y Vektor"? -> B : "z Vektor"? -> C : ClrText
Locate 2, 2, "-->" : Locate 2, 3, "AB=" : Locate 6, 2, A : Locate 6, 3, B : Locate 6, 4, C
Locate 2, 6, "AB=√x²+y²+z²" : Locate 2, 7, "AB=" : Locate 5, 7, √((A) ^ 2 + (B) ^ 2 + (C) ^ 2)
Goto K
Lbl 5
ClrText
Menu "Lineare Abhängigkeit", "Zurück", 0, "x-y-Ebene", A, "x-y-z Ebene", B
Lbl A
"x Vektor 1"? -> A : "y Vektor 1"? -> B : ClrText
"x Vektor 2"? -> C : "y Vektor 2"? -> D : ClrText
A / B -> E : C / D -> F
Locate 1, 1, "-->" : Locate 1, 2, "AB=" : Locate 5, 1, A : Locate 5, 2, B
Locate 11, 1, "-->" : Locate 11, 2, "CD=" : Locate 15, 1, C : Locate 15, 2, D
Locate 2, 4, "x₁ * t = x₂"
If E = F : Then Locate 2, 5, "Linear Abhängig" : Locate 2, 6, "t = " : Locate 6, 6, E : IfEnd
If E != F : Then Locate 2, 5, "Linear Unabhängig" : IfEnd
Goto L
Lbl B
"x Vektor 1"? -> A : "y Vektor 1"? -> B : "z Vektor 1"? -> C : ClrText
"x Vektor 2"? -> D : "y Vektor 2"? -> E : "z Vektor 2"? -> F : ClrText
"x Vektor 3"? -> G : "y Vektor 3"? -> H : "x Vektor 3"? -> I : ClrText
A * E * I + D * H * C + G * B * F - C * E * G - F * H * A - I * B * D -> J
Locate 1, 1, "->" : Locate 1, 2, "a=" : Locate 3, 1, A : Locate 3, 2, B : Locate 3, 3, C
Locate 8, 1, "->" : Locate 8, 2, "b=" : Locate 10, 1, D : Locate 10, 2, E : Locate 10, 3, F
Locate 15, 1, "->" : Locate 15, 2, "c=" : Locate 17, 1, G : Locate 17, 2, H : Locate 17, 3, I
If J = 0 : Then Locate 2, 5, "Linear Abhängig" : IfEnd
If J != 0 : Then Locate 2, 5, "Linear Unabhängig" : IfEnd
Goto L
Lbl 6
"x Vektor"? -> A : "y Vektor"? -> B : "z Vektor"? -> C : ClrText
Locate 2, 2, "-->" : Locate 2, 3, "AB=" : Locate 6, 2, A : Locate 6, 3, B : Locate 6, 4, C
√((A) ^ 2 + (B) ^ 2 + (C) ^ 2) -> L
Locate 2, 5, "-->" : Locate 2, 6, "AB=" : Locate 7, 5, A * (1 / L) : Locate 7, 6, B * (1 / L) : Locate 7, 7, C * (1 / L)
Goto K
Lbl 7
"x Vektor 1"? -> A : "y Vektor 1"? -> B : "z Vektor 1"? -> C : ClrText
"x Vektor 2"? -> D : "y Vektor 2"? -> E : "z Vektor 2"? -> F : ClrText
√(A² + B² + C²) -> U
√(D² + E² + F²) -> V
A * D + B * E + C * F -> S
acos (S / U / V) -> W
B * F - C * E -> G
C * D - A * F -> H
A * E - B * D -> I
0.5UVsin W -> Z
"Betrag u:"
"Betrag v:"
"Winkel  :"
"u▫v     :"
"0.5|u*v|:"
"(aufgesp. Fläche)"
Locate 13, 1, U : Locate 19, 1, " LE"
Locate 13, 2, V : Locate 19, 2, " LE"
Locate 13, 3, W : Locate 19, 3, "°  "
Locate 13, 4, S
Locate 13, 5, Z : Locate 19, 5, " FE"◢
ClrText
"Vektor n = u*v:"
Locate 3, 4, "n =" : Locate 7, 4, H
Locate 7, 3, G
Locate 7, 5, I
Locate 2, 7, "|n|=" : Locate 6, 7, √(G² + H² + I²)◢
Goto 0
Lbl 8
Deg : Norm 1
"x Punkt A"? -> A : "y Punkt A"? -> B : "z Punkt A"? -> C : ClrText
"x Punkt B"? -> D : "y Punkt B"? -> E : "z Punkt B"? -> F : ClrText
"x Punkt C"? -> G : "y Punkt C"? -> H : "z Punkt C"? -> I : ClrText
' sides a, b and c
√((D - A) ^ 2 + (E - B) ^ 2 + (F - C) ^ 2) -> L
√((G - A) ^ 2 + (H - B) ^ 2 + (I - C) ^ 2) -> K
√((G - D) ^ 2 + (H - E) ^ 2 + (I - F) ^ 2) -> J
' angle gamma
((J) ^ 2 - ((K) ^ 2 + (L) ^ 2)) / ( - 2 * L * K) -> M
Locate 2, 6, "Area ="
Locate 9, 6, .5 * L * K * sin acos M
Locate 2, 2, "A(" : Locate 4, 2, A : Locate 8, 2, "|" : Locate 9, 2, B : Locate 13, 2, "|" : Locate 14, 2, C : Locate 18, 2, ")"
Locate 2, 3, "B(" : Locate 4, 3, D : Locate 8, 3, "|" : Locate 9, 3, E : Locate 13, 3, "|" : Locate 14, 3, F : Locate 18, 3, ")"
Locate 2, 4, "C(" : Locate 4, 4, G : Locate 8, 4, "|" : Locate 9, 4, H : Locate 13, 4, "|" : Locate 14, 4, I : Locate 18, 4, ")"
Goto K
Lbl K
0 -> K
Do : GetKey -> K : LpWhile K = 0
If K = 31 : Then Goto 0
	Lbl L
	0 -> K
	Do : GetKey -> K : LpWhile K = 0
If K = 31 : Then Goto 5

```

</div>

<div id=Geraden>

## Geraden

calculates everything that has to do with lines e.g. test weather a point is part of the given line, line from points, ...

Looks like this in Casio-Basic Code:
```
Lbl 0
ClrText
Menu "Geraden", "Zurück", 1, "Gerade aus Pnkte", 2, "Pnkte aus Gerade", 3, "Punktprobe", 4, "geg. Parameter", 3, "geg. Komponente", 5
Lbl 1
Prog "ABIG1 25"
Lbl 2
"x Punkt A"? -> A : "y Punkt A"? -> B : "z Punkt A"? -> C : ClrText
"x Punkt B"? -> D : "y Punkt B"? -> E : "z Punkt B"? -> F : ClrText
D - A -> G : E - B -> H : F - C -> I
Goto P
Lbl 3
"Stützvektor" : "x"? -> A : "y"? -> B : "z"? -> C : ClrText
"Richtungsvektor" : "ax"? -> G : "ay"? -> H : "az"? -> I : ClrText
"Parameter" : "r"? -> R
A + R * G -> D : B + R * H -> E : C + R * I -> F
Goto P
Lbl P
ClrText
Locate 2, 2, "A(" : Locate 4, 2, A : Locate 8, 2, "|" : Locate 9, 2, B : Locate 13, 2, "|" : Locate 14, 2, C : Locate 18, 2, ")"
Locate 2, 3, "B(" : Locate 4, 3, D : Locate 8, 3, "|" : Locate 9, 3, E : Locate 13, 3, "|" : Locate 14, 3, F : Locate 18, 3, ")"
Locate 1, 5, "g: x=" : Locate 4, 4, "->"
Locate 6, 4, A : Locate 6, 5, B : Locate 6, 6, C
Locate 11, 5, "+r*"
Locate 14, 4, G : Locate 14, 5, H : Locate 14, 6, I◢
Goto 0
Lbl 4
Prog "ABIG2 25"
Lbl 5
"Stützvektor" : "x"? -> A : "y"? -> B : "z"? -> C : ClrText
"Richtungsvektor" : "ax"? -> G : "ay"? -> H : "az"? -> I : ClrText
"Welche Komponente istgegeben?"
"x= (1)"
"y= (2)"
"z= (3)"? -> G
"Koordinate"? -> H
D != 0 And G = 1 => (H - A) / D -> I
E != 0 And G = 2 => (H - B) / E -> I
F != 0 And G = 3 => (H - C) / F -> I
ClrText
Locate 1, 2, "x="
Locate 1, 3, "y="
Locate 1, 4, "z="
Locate 1, 5, "Parameter"
Locate 1, 6, "="
Locate 3, 2, A + I * D
Locate 3, 3, B + I * E
Locate 3, 4, C + I * F
Locate 3, 6, I◢
Goto 0
```

</div>

<div id=Ebenen>

## Ebenen

calculates everything that has to do with planes

especially converting them into different forms

Looks like this in Casio-Basic Code:
```
Lbl 0
ClrText
Menu "Ebenen", "Zurück", 1, "Ebenengleichung", 2
Lbl 1
Prog "ABIG1 25"
Lbl 2
Menu "Wie ist E gegeben?", "Zurück", 0, "3 Punkte", A, "Koordinatenform", B, "Parameterform", C, "Hessesche N-Form ", D
Lbl A
"A(x,y,z)" : "x="? -> J : "y="? -> K : "z="? -> L : ClrText
"B(x,y,z)" : "x="? -> D : "y="? -> E : "z="? -> F : ClrText
"C(x,y,z)" : "x="? -> G : "y="? -> H : "z="? -> I
D - J -> D
E - K -> E
F - L -> F
G - J -> G
H - K -> H
I - L -> I
EI - FH -> A
FG - DI -> B
DH - EG -> C
For 19 -> T To 2 Step ﹣1
	If Frac (A⌟T) = 0 And Frac (B⌟T) = 0 And Frac (C⌟T) = 0 :Then
		A⌟T -> A
		B⌟T -> B
		C⌟T -> C
	IfEnd
Next
AJ + BK + CL -> M
Goto 9
Lbl B
ClrText
"ax+by+cz=d" : "a="? -> A : "b="? -> B : "c="? -> C : "d="? -> M
For 2 -> T To 19
	If Frac (A⌟T) = 0 And Frac (B⌟T) = 0 And Frac (C⌟T) = 0 And Frac (M⌟T) = 0 :Then
		A⌟T -> A
		B⌟T -> B
		C⌟T -> C
		M⌟T -> M
	IfEnd
Next
If A != 0 :Then
	﹣B -> D : A -> E : 0 -> F
	﹣C -> G : 0 -> H : A -> I
	M⌟A -> J : 0 -> K : 0 -> L
IfEnd
If B != 0 :Then
	﹣B -> D : A -> E : 0 -> F
	0 -> G : C -> H : ﹣B -> I
	0 -> J : M⌟B -> K : 0 -> L
IfEnd
If C != 0 :Then
	﹣C -> D : 0 -> E : A -> F
	0 -> G : ﹣C -> H : B -> I
	0 -> J : 0 -> K : M⌟C -> L
IfEnd
Lbl C
ClrText
"Stützvektor:" : "x="? -> J : "y="? -> K : "z="? -> L : ClrText
"1.Richtungsvektor:" : "x="? -> D : "y="? -> E : "z="? -> F : ClrText
"2.Richtungsvektor:" : "x="? -> G : "y="? -> H : "z="? -> I : ClrText
EI - FH -> A
FG - DI -> B
DH - EG -> C
For 2 -> T To 19
	If Frac (A⌟T) = 0 And Frac (B⌟T) = 0 And Frac (C⌟T) = 0 :Then
		A⌟T -> A
		B⌟T -> B
		C⌟T -> C
	IfEnd
Next
JA + KB + LC -> M
Goto 9
Lbl D
ClrText
"Ortsvektor zum Punkt" : "P(x,y,z)" : "x="? -> J : "y="? -> K : "z="? -> L : ClrText
"Normalenvektor:" : "x="? -> A : "y="? -> B : "z="? -> C
For 19 -> T To 2 Step ﹣1
	If Frac (A⌟T) = 0 And Frac (B⌟T) = 0 And Frac (C⌟T) = 0 :Then
		A⌟T -> A : B⌟T -> B : C⌟T -> C
	IfEnd
Next
If A != 0 :Then
	﹣B -> D : A -> E : 0 -> F
	﹣C -> G : 0 -> H : A -> I
IfEnd
If B != 0 :Then
	﹣B -> D : A -> E : 0 -> F
	0 -> G : C -> H : ﹣B -> I
IfEnd
If C != 0 :Then
	﹣C -> D : 0 -> E : A -> F
	0 -> G : ﹣C -> H : B -> I
IfEnd
AJ + BK + CL -> M
Goto 9
Lbl 9
ClrText
"Koordinatenform      ax+by+cz=d:"
Locate 3, 4, "a=" : Locate 5, 4, A
Locate 3, 5, "b=" : Locate 5, 5, B
Locate 3, 6, "c=" : Locate 5, 6, C
Locate 3, 7, "d=" : Locate 5, 7, M◢
ClrText
"Parameterform:"
Locate 1, 6, "x=" : Locate 1, 5, "->"
Locate 3, 5, J : Locate 3, 6, K : Locate 3, 7, L
Locate 6, 6, "+r"
Locate 8, 5, D : Locate 8, 6, E : Locate 8, 7, F
Locate 13, 6, "+s"
Locate 15, 5, G : Locate 15, 6, H : Locate 15, 7, I◢
ClrText
"H'sche N-Form:"
Locate 1, 6, "(x-"
Locate 4, 5, J : Locate 4, 6, K : Locate 4, 7, L
Locate 8, 6, ") ○"
Locate 12, 3, A : Locate 12, 4, B : Locate 12, 5, C
Locate 12, 6, "---    =0"
Locate 12, 7, "√" : Locate 13, 7, A² + B² + C²◢
Goto 2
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