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

```

</div>

<div id=Binomialverteilung>

## Binomialverteilung

Looks like this in Casio-Basic Code:
```

```

</div>

<div id=Normalverteilung>

## Normalverteilung

Looks like this in Casio-Basic Code:
```

```

</div>

<div id=Signifikanztest>

## Signifikanztest

Looks like this in Casio-Basic Code:
```

```

</div>