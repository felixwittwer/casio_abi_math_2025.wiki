[Kombinatorik](#Kombinatorik)

[Vierfeldertafel](#Vierfeldertafel)

[Binomialverteilung](#Binomialverteilung)

[Normalverteilung](#Normalverteilung)

[Signifikanztest](#Signifikanztest)

***

***

<div id=Kombinatorik>

## Kombinatorik

Looks like this in Casio-Basic Code:
```
Lbl 2
"Anzahl aller Elemente"? -> N
ClrText
"Anzahl der gewählten Elemente"? -> K
ClrText
"mit (1) oder ohne (2)Zurücklegen"? -> 
ClrText
"Reihenfolge beachtet (ja->1) (nein->2)"? -> θ
ClrText
If  = 1 And θ = 1 :Then
	N ^ K -> T
	Goto P
Else 
	
	If  = 1 And θ = 2 :Then
		(N + K - 1)&fact; / ((N - 1)&fact; * K&fact;) -> T
		Goto P
	Else 
		
		If  = 2 And θ = 1 :Then
			(N&fact;) / (N - K)&fact; -> T
			Goto P
		Else 
			
			If  = 2 And θ = 2 :Then
				(N&fact;) / (K&fact;(N - K)&fact;) -> T
				Goto P
Lbl P
Locate 1, 3, "Anzahl MÖglichkeiten:"
Locate 1, 5, T◢
Goto 0
```

</div>

<div id=Vierfeldertafel>

## Vierfeldertafel

Looks like this in Casio-Basic Code:
```
Lbl 3
0 -> A : 0 -> B : 0 -> C : 0 -> D : 0 -> E : 0 -> F : 0 -> G : 0 -> H : 0 -> I : 0 -> V
"Welche Felder sind   gegeben und welche   Wahrscheinlichkeiten in % gehören dazu?"◢
Lbl L
ClrText
"    x               y  [7]    [8]   [9]                         [4]    [5]   [6]                          [1]    [2]   100  Fertig --> [0]"
RndFix(A, 2) -> A : RndFix(H, 2) -> H : RndFix(I, 2) -> I : RndFix(B, 2) -> B : RndFix(C, 2) -> C : RndFix(D, 2) -> D : RndFix(E, 2) -> E : RndFix(F, 2) -> F
If A != 0 : Then Locate 4, 2, "   " : Locate 4, 2, A : IfEnd
If B != 0 : Then Locate 11, 2, "   " : Locate 11, 2, B : IfEnd
If C != 0 : Then Locate 17, 2, "   " : Locate 17, 2, C : IfEnd
If D != 0 : Then Locate 4, 4, "   " : Locate 4, 4, D : IfEnd
If E != 0 : Then Locate 11, 4, "   " : Locate 11, 4, E : IfEnd
If F != 0 : Then Locate 17, 4, "   " : Locate 17, 4, F : IfEnd
If H != 0 : Then Locate 4, 6, "   " : Locate 4, 6, H : IfEnd
If I != 0 : Then Locate 11, 6, "   " : Locate 11, 6, I : IfEnd
Do : GetKey -> Z : LpWhile Z != 47 And Z != 74 And Z != 64 And Z != 54 And Z != 73 And Z != 63 And Z != 53 And Z != 72 And Z != 62 And Z != 71
ClrText
Z = 47 => Goto 0
Z = 74 => "p in %"? -> A
Z = 64 => "p in %"? -> B
Z = 54 => "p in %"? -> C
Z = 73 => "p in %"? -> D
Z = 63 => "p in %"? -> E
Z = 53 => "p in %"? -> F
Z = 72 => "p in %"? -> H
Z = 62 => "p in %"? -> I
Z = 71 => Goto M
Goto L
Lbl M
V + 1 -> V
Locate 1, 1, "ÜberprÜfe Lösbarkeit"
V > 200 => "Nicht lösbar"◢
V > 200 => Goto 0
H = A + D And I = E + B And C = A + B And F = D + E And H = 100 - I And C = 100 - F => Goto N
I > 0 => 100 - I -> H
H > 0 => 100 - H -> I
C > 0 => 100 - C -> F
F > 0 => 100 - F -> C
A > 0 And D > 0 => A + D -> H
E > 0 And B > 0 => E + B -> I
A > 0 And B > 0 => A + B -> C
D > 0 And E > 0 => D + E -> F
D > 0 And H > 0 => H - D -> A
I > 0 And B > 0 => I - B -> E
C > 0 And B > 0 => C - B -> A
F > 0 And E > 0 => F - E -> D
A > 0 And H > 0 => H - A -> D
I > 0 And E > 0 => I - E -> B
C > 0 And A > 0 => C - A -> B
F > 0 And E > 0 => F - D -> E
Goto M
Lbl N
"__|__x___|____|___  y |      |     |     __|______|_____|___   |      |     |     __|______|_____|___    |      |     |100"
RndFix(A, 2) -> A : RndFix(H, 2) -> H : RndFix(I, 2) -> I : RndFix(B, 2) -> B : RndFix(C, 2) -> C : RndFix(D, 2) -> D : RndFix(E, 2) -> E : RndFix(F, 2) -> F
Locate 4, 2, A
Locate 11, 2, B
Locate 17, 2, C
Locate 4, 4, D
Locate 11, 4, E
Locate 17, 4, F
Locate 4, 6, H
Locate 11, 6, I◢
ClrText
0 -> M
H / 100 * C / 100 = A / 100 => 1 -> M
M = 0 => Locate 1, 2, "x und y abhängig"◢
M = 1 => Locate 1, 2, "x und y unabhängig"◢
Goto 0
```

</div>

<div id=Binomialverteilung>

## Binomialverteilung

Looks like this in Casio-Basic Code:
```
Lbl 4
ClrText
Menu "Binomialverteilung", "ZurÜck", 0, "Verteilung", A, "n ermitteln", B, "k ermitteln", C, "B(n,p,k)->N(&mu;,σ)", D, "Stichprobengröβe", E
Lbl A
"Anzahl Versuche n"? -> E
ClrText
"Anzahl Treffer k"
"->mindestens"? -> A
"->hÖchstens"? -> B
ClrText
"Wahrscheinlichkeit p"? -> P
ClrText
0 -> S
For A -> I To B
	S + EI * P ^ I * (1 - P) ^ (E - I) -> S
Next
"P(X)=" : S◢
If A = B :Then
	Seq(0, X, 1, N, 1) -> List 5
	List->Mat(List 5)
	Seq(0, X, 1, N, 1) -> List 6
	List->Mat(List 6)
	(1 - P) ^ E -> U
	For 0 -> K To E
		K -> List 5[K + 1]
		U -> List 6[K + 1]
		U * (E - K) * P / ((K + 1) * (1 - P)) -> U
	Next
	List->Mat(List 5, List 6)◢
IfEnd
ClrText
Goto 4
Lbl B
"Anzahl der Treffer k"? -> I : ClrText
"Einzelwahrscheinlich﹣keit P in %"? -> P
"Gesamtwahrscheinlich﹣keit gröβer in %"? -> Q : ClrText
Locate 7, 4, "Calculating"
I -> E
E -> A
E - 1 -> E
Lbl 9
E + 1 -> E
1 - BinominalCD(I - 1, E, (P / 100)) -> S
S > Q => Goto 8
S < Q => Goto 9
Lbl 8
ClrText
Locate 1, 3, "n >=" : Locate 5, 3, E◢
Goto 4
Lbl C
"Anzahl der Versuche n"? -> E : ClrText
"Einzelwahrscheinlich﹣keit P"? -> P
"Gesamtwahrscheinlich﹣keit gröβer"? -> Q : ClrText
Locate 7, 4, "Calculating"
﹣1 -> I
0 -> S
Lbl X
1 + I -> I
ClrText
I = E => "Nicht gefunden"
S + EI * P ^ I * (1 - P) ^ (E - I) -> S
S < Q => Goto X
S > Q => Goto 7
Lbl 7
"k >=" : Locate 5, 1, I◢
Goto 4
Lbl D
"n"? -> N
"p"? -> P
"&mu;"
N * P◢
"σ"
√(N * P * (1 - P))◢
Goto 4
Lbl E
"Signifikanzniveau α  (1-n%﹣iges Konfidenz﹣intervall)"? -> A
"Genauigkeit (Länge   Konfidenzintervall)"? -> G
InvNormCD(A) -> A
"Stichprobenumfang" : A² / G²◢
Goto 4
```

</div>

<div id=Normalverteilung>

## Normalverteilung

Looks like this in Casio-Basic Code:
```
Lbl 5
Menu "Normalverteilung", "Zurück", 0, "Verteilung", F, "&mu; ermitteln", G, "σ ermitteln", H, "Grenze ermitteln", I
Lbl F
"Erwartungswert"? -> M
"Standardabweichung"? -> S : ClrText
"Welches Intervall?"
"linke Grenze"? -> A
"rechte Grenze"? -> B
&prob_P(;(B - M) / S) -> Q
&prob_P(;(A - M) / S) -> P
ClrText
"Wahrscheinlichkeit" : Q - P◢
Goto 5
Lbl G
"σ"? -> S
"[﹣∞|A] (1) od.       [A |B] (2) od.       [A |∞] (3)"? -> Q
ClrText
"Grenze A"? -> A
Q = 2 => "Grenze B"? -> B
"Wahrscheinlichkeit"? -> P
ClrText
Locate 7, 4, "Calculating"
Q = 2 => Solve(P = &prob_P(;((B - X) / S)) - (&prob_P(;((A - X) / S))), X) -> M
Q = 1 => A - (InvNormCD(P) * S) -> M
Q = 3 => ﹣(﹣InvNormCD(P) * S - A) -> M
ClrText
Locate 1, 3, "&mu;="
Locate 4, 3, M
Locate 1, 5, "Als 'M' gespeichert"◢
Goto 5
Lbl H
"&mu;"? -> M
"[﹣∞|A] (1) od.       [A |B] (2) od.       [A |∞] (3)"? -> Q
ClrText
"Grenze A"? -> A
Q = 2 => "Grenze B"? -> B
"Wahrscheinlichkeit"? -> P
ClrText
Locate 7, 4, "Calculating"
Q = 1 => (A - M) / (InvNormCD(P)) -> S
Q = 3 => ((M - A) / (InvNormCD(P))) -> S
Q = 2 => Solve(P = &prob_P(;((B - M) / X)) - (&prob_P(;((A - M) / X))), X) -> S
ClrText
Locate 1, 3, "σ=" : Locate 4, 3, S
Locate 3, 5, "Als 'S' gespeichert"◢
Goto 5
Lbl I
"Erwartungswert"? -> M
"Standardabweichung"? -> S
"Wahrscheinlichkeit"? -> P
ClrText
"[﹣∞|A] (1) od.       [A |∞] (2)"? -> Q
Q = 2 => InvNormCD(1 - P) * S + M -> G
Q = 1 => ﹣InvNormCD(1 - P) * S + M -> G
ClrText
Locate 1, 3, "Grenze="
Locate 9, 3, G
Locate 1, 5, "Als 'G' gespeichert"◢
Goto 5
```

</div>

<div id=Signifikanztest>

## Signifikanztest

Looks like this in Casio-Basic Code:
```
Lbl 6
Menu "Signifikanztest", "Zurück", 0, "Rechtsseitig", J, "Linksseitig", K, "Zweiseitig", O
Lbl J
3 -> T
Goto Z
Lbl K
2 -> T
Goto Z
Lbl O
1 -> T
Goto Z
Lbl Z
ClrText
"Nullhypothese p"? -> P
"Stichprobenumfang n"? -> N
"Signifikanzniveau α"? -> A
If T = 1 :Then
	A / 2 -> V
	A / 2 -> W
IfEnd
If T = 2 :Then
	A -> V
	0 -> W
IfEnd
If T = 3 :Then
	0 -> V
	A -> W
IfEnd
ClrText
InvBinominalCD(V, N, P) -> B
If BinominalCD(B, N, P) <= (V) :Then
	B -> U
Else 
	
	B - 1 -> U
IfEnd
InvBinominalCD(1 - (W), N, P) -> C
If BinominalCD(C - 1, N, P) > (1 - (W)) :Then
	C - 1 -> O
Else 
	
	C -> O
IfEnd
If U >= 0 :Then
	"Ablehnungs."
	""
	3 -> K
	2 -> L
	Locate 13, L - 1, "α="
	Locate 15, L - 1, Int (BinominalCD(U, N, P) * 10000 + 0.5) / 10000
	Locate K - 1, L, "["
	Locate K, L, 0
	K + 1 -> K
	Locate K, L, ",…,"
	K + 3 -> K
	Locate K, L, U
	U > 0 => K + Int (log (U) + 1) -> K
	U <= 0 => K + 1 -> K
	Locate K, L, "]"
Else 
	
	0 -> L
IfEnd
"Annahmebereich"
""
3 -> K
L + 2 -> L
Locate K - 1, L, "["
Locate K, L, U + 1
U + 1 > 0 => K + Int (log (U + 1) + 1) -> K
U + 1 <= 0 => K + 1 -> K
Locate K, L, ",…,"
K + 3 -> K
Locate K, L, O
O > 0 => K + Int (log (O) + 1) -> K
O <= 0 => K + 1 -> K
Locate K, L, "]"
If O < N :Then
	"Ablehnungs."
	""
	3 -> K
	L + 2 -> L
	Locate 13, L - 1, "α="
	Locate 15, L - 1, Int ((1 - BinominalCD(O, N, P)) * 10000 + 0.5) / 10000
	Locate K - 1, L, "["
	Locate K, L, O + 1
	O + 1 > 0 => K + Int (log (O + 1) + 1) -> K
	O + 1 <= 0 => K + 1 -> K
	Locate K, L, ",…,"
	K + 3 -> K
	Locate K, L, N
	K + Int (log (N) + 1) -> K
	Locate K, L, "]"
IfEnd◢
Goto 6
```

</div>