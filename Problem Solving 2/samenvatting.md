# Samenvatting Problem Solving 2 (hoofdstuk 1 tot en met 7)

**Bronnen:** cursus 12456 (V5R040), de wxMaxima-werkbladen van de lessen (21/09 tot 30/11), het voorbeeldexamen en de 11 lesopnames.

> De lesopnames zijn automatisch uitgeschreven (ongeveer 18 uur). Ik heb die tekst gericht doorzocht op examentips, werkwijze en veelgemaakte fouten, en niet woord voor woord nagelezen. De oefeningen zelf komen uit de werkbladen en de cursus. De les van 7/12 en later stond niet bij de opnames.

**Legende**

- 🎯 = de docent zegt in de opname dat dit op het examen komt (of heel waarschijnlijk is)
- ⌨️ = commando dat je moet kunnen typen
- ⚠️ = veelgemaakte fout volgens de docent
- 💡 = eigen toelichting

**Inhoud**

1. [Examen: wat komt er?](#examen-wat-komt-er)
2. [wxMaxima-spiekblad](#wxmaxima-spiekblad)
3. [H1 Matrices](#h1-matrices)
4. [H2 Determinant, inverse, Hill](#h2-determinant-inverse-en-hill)
5. [H3 Stelsels](#h3-stelsels)
6. [H4 Grafen en evolutiematrices](#h4-grafen-en-evolutiematrices)
7. [H5 Eigenwaarden, macht, SVD](#h5-eigenwaarden-macht-van-een-matrix-svd)
8. [H6 Getaltheorie en RSA](#h6-getaltheorie-en-rsa)
9. [H7 Recurrente betrekkingen](#h7-recurrente-betrekkingen)
10. [Voorbeeldexamen volledig uitgewerkt](#voorbeeldexamen-volledig-uitgewerkt)
11. [Inzichtsvragen](#inzichtsvragen)
12. [Overzicht van de lesopnames](#overzicht-van-de-lesopnames)

---

# Examen: wat komt er?

Uitsluitend oefeningen plus korte inzichtsvragen (waar/vals, altijd/soms/nooit). wxMaxima en rekentoestel mogen.

| Vraag | Wat de docent erover zegt |
|---|---|
| 🎯 **Matrix met een parameter** (stijl oef. 2.21) | "Standaard mijn eerste vraag op het examen": wanneer bestaat de inverse (niet), inverse berekenen **met `rref`**, daarna Hill |
| 🎯 **RSA: decoderingsexponent d** | "100% zeker". Met het **algoritme van Euclides**. Het coderen of decoderen van een bericht zelf vraagt hij **niet** |
| 🎯 **Stelsel uit een vraagstuk** | Oplossen met Gauss-Jordan (`rref`). Oef. 3.4 en 3.8 zijn oude examenvragen |
| 🎯 **Graaf / evolutiematrix** | Oude examenvraag: vliegen met 4 knopen (oef. 4.10), "warm aanbevolen" |
| 🎯 **Recurrente betrekking** | Eerst beslissen: homogeen of niet. Oef. 7.22 (champagneglazen) is een oude examenvraag |
| **Macht van een matrix / SVD** | Zitten in het voorbeeldexamen. Er komen geen complexe eigenwaarden |
| **Waar/vals** | Bijvoorbeeld over matrixeigenschappen, IBAN-controle, modulorekenen |

**Praktisch**

- De **voorbeeldbestanden** (met o.a. `rref` en `columndiv`) staan op de examen-pc. Bekijk vooraf in welk bestand wat zit. Kopieer `rref`, typ het niet over.
- Internet mag niet. Alfabetnummers kun je in Excel zetten of op papier schrijven.
- ⚠️ **Typfouten bij het overnemen van een matrix** zijn volgens hem de meest gemaakte fout. Hij rekent verder met je fout, tot de oefening te simpel of zinloos wordt. Controleer dus altijd.
- Schrijf een **antwoordzin** en controleer je resultaat in Maxima.

---

# wxMaxima-spiekblad

## Basis ⌨️

| Doel | Commando |
|---|---|
| Uitvoeren | `Ctrl+Enter` of `Shift+Enter`, alles opnieuw: `Ctrl+R` |
| Waarde toekennen | `a:4;` |
| Functie definiëren | `f(x):=x^2-4;` |
| Vergelijking | `vgl:f(x)=0;` en `solve(vgl);` |
| Output verbergen | eindig met `$` in plaats van `;` |
| Vorig resultaat | `%` |
| Variabele wissen | `kill(a);` `remvalue(a);` `remvalue(all);` `kill(all);` |
| Decimaal | `float(%);` |
| Uitwerken / ontbinden | `expand(%);` / `factor(%);` |
| Waarde invullen | `substitute(m=4,A);` |
| Lus | `for z:4 thru 15 step 7 do print(z);` |

Decimalen met een **punt** (`0.05`). Een maalteken `*` is altijd verplicht.

⚠️ `:` is toekennen, `:=` is een functie, `=` is een vergelijking.
⚠️ `kill(all)` wist ook `rref` en `columndiv`. Laad ze daarna opnieuw. `remvalue(all)` wist alleen waarden.

## Matrices ⌨️

| Doel | Commando |
|---|---|
| Ingeven | `A:matrix([1,2,3],[4,5,6]);` |
| Element rij 2, kolom 3 | `A[2][3];` |
| Eenheidsmatrix | `I3:ident(3);` |
| Scalaire matrix | `diagmatrix(3,2);` |
| Getransponeerde | `transpose(A);` |
| Som / getal maal matrix | `A+B;` / `2*A;` |
| **Matrixproduct** | `A.B;` (**punt**) |
| **Matrixmacht** | `A^^3;` (**dubbel dakje**) |
| Inverse (controle) | `A^^(-1);` |
| Determinant | `determinant(A);` |
| Spoor | `mat_trace(A);` |
| Kolommen toevoegen | `addcol(A,ident(3));` |
| Kolommen 1, 2, 3 schrappen | `submatrix(M,1,2,3);` |
| Rij 1 en kolom 2 schrappen | `submatrix(1,M,2);` |

⚠️ `A*B` en `A^2` werken **element per element** (Hadamard). Je krijgt **geen foutmelding**, maar wel een fout resultaat.

## Zelf te laden commando's ⌨️

```maxima
rref(A):=block([p,q,k],[p,q]:matrix_size(A),A:echelon(A),
    k:min(p,q),
    for i thru min(p,q) do (if A[i,i]=0 then (k:i-1,return())),
    for i:k thru 2 step -1 do (for j from i-1 thru 1 step -1 do
        A:rowop(A,j,i,A[j,i])),
    A)$

columndiv(A,i,a):=columnop(A,i,i,1-1/a);
```

## Alles per hoofdstuk op een rij

| Onderwerp | Sleutelcommando's |
|---|---|
| Inverse | `addcol`, `rref`, `submatrix` |
| Stelsel | `augcoefmatrix`, `columndiv(..,-1)`, `rref`, `solve` |
| Ongelijkheden | `load(fourier_elim)$`, `fourier_elim([..],[z]);` |
| Eigenwaarden | `charpoly(A,%lambda)`, `eigenvalues(A)`, `eigenvectors(A)` |
| Norm van een vector | `mat_norm(matrix([1,0,-1]),frobenius);` |
| Veeltermdeling | `divide(%lambda^20,kv,%lambda);` |
| Getaltheorie | `gcd`, `lcm`, `factor`, `divide`, `mod`, `totient`, `primep` |
| Coëfficiënt | `coeff(ingevuld,n,1);` |

---

# H1 Matrices

## Kernpunten

- Dimensie = **rijen × kolommen**.
- **Optellen:** alleen bij gelijke dimensies.
- **Product:** `(m×n).(n×p) = (m×p)`. De middelste getallen moeten gelijk zijn.
- Machten: alleen bij vierkante matrices.

| Type | Kenmerk |
|---|---|
| Symmetrisch | `A^T = A` |
| Bovendriehoeks | Nullen onder de hoofddiagonaal |
| Diagonaal | Alleen de hoofddiagonaal kan verschillen van 0 |
| Scalair | Diagonaal met overal hetzelfde getal |
| Eenheidsmatrix `I` | Neutraal element: `A.I = I.A = A` |
| Nilpotent | Een macht is de nulmatrix. **Index** = kleinste zo'n macht |

**Matrices gedragen zich niet als getallen**

- `A.B ≠ B.A` in het algemeen
- `A.B = 0` betekent niet dat A of B nul is (nuldelers)
- `(A+B)² = A² + 2AB + B²` geldt alleen als `AB = BA`
- Schrappen (`CA = CB ⇒ A = B`) mag alleen als C regulier is

## Oefeningen ⌨️

**Oef 1.2: is A een oplossing van X² − 4X − 5I = 0?** Invullen, niet `solve` gebruiken.

```maxima
A:matrix([1,2,2],[2,1,2],[2,2,1])$
I3:ident(3)$
A^^2-4*A-5*I3;     /* nulmatrix -> ja */
```

⚠️ `solve` werkt **niet** met matrices als onbekende, en het getal 5 moet `5*I3` worden.

**Oef 1.6: 2A + 3X = B.** Zelf omvormen: `X = 1/3 (B − 2A)`

```maxima
A:matrix([0,2,1],[-4,-6,1])$
B:matrix([3,-2,-1],[-2,-3,2])$
X:1/3*(B-2*A);     /* [1,-2,-1],[2,3,0] */
```

**Oef 1.8: index van een nilpotente matrix**

```maxima
N:matrix([-4,2,-1],[-8,4,-2],[-2,1,0])$
N^^2;  N^^3;       /* N^^3 is nul -> index 3 */
```

**Oef 1.13: voedingswaarde.** V is (8×4) per 100 g, M is (8×1) hoeveelheden in eenheden van 100 g.

```maxima
transpose(V).M;    /* (4x8).(8x1) = 2849 cal, 107 prot, 106.05 vet, 358.25 kh */
```

💡 Denk bij toepassingen eerst na over dimensies: welke rijen en kolommen moeten tegen elkaar wegvallen?

---

# H2 Determinant, inverse en Hill

## Determinant

- 2×2: `ad − bc`. 3×3: regel van Sarrus. Groter: `determinant(A)`.
- Driehoeksmatrix: product van de diagonaal.

| Eigenschap | |
|---|---|
| `det(A^T) = det(A)` | alles wat voor rijen geldt, geldt voor kolommen |
| Twee rijen verwisselen | teken verandert |
| Rij × k | determinant × k |
| **`det(kA) = k^n det(A)`** | niet gewoon k! |
| Veelvoud van een rij bij een andere optellen | blijft gelijk |
| `det(AB) = det(A) det(B)` | altijd |
| `det(A+B) = det(A)+det(B)` | **vals** in het algemeen |
| `det(A^-1) = 1/det(A)` | als A regulier is |

**Op zicht nul:** nulrij, twee gelijke of evenredige rijen, of één rij is een lineaire combinatie van andere. Alles geldt ook voor kolommen.

```maxima
/* oef 2.6: voor welke p is det = 10 ? */
M:matrix([p,-1,4],[2,0,p-2],[3,p+2,-1])$
solve(determinant(M)=10);          /* p=-2, p=1+sqrt(6), p=1-sqrt(6) */
/* oef 2.13b: wanneer singulier ? */
B:matrix([m-1,6,m],[5,m,2],[-1,-3,1])$
factor(determinant(B));            /* 2(m-8)(m+3) */
```

## Inverse matrix 🎯

**A is regulier ⇔ det(A) ≠ 0 ⇔ A^-1 bestaat.** Anders is A singulier.

**Werkwijze:** `[A | I] → rref → [I | A^-1]`

```maxima
B:matrix([1,0,3],[4,-1,6],[0,1,5])$
BI:addcol(B,ident(3))$
rref(BI);
Binv:submatrix(%,1,2,3);           /* linkerhelft wegknippen */
B^^(-1);                           /* controle */
```

⚠️ Verschijnt links **geen** eenheidsmatrix, dan is de matrix singulier en is de rechterkant betekenisloos.

### Matrixvergelijkingen ⚠️ volgorde

| Vergelijking | Oplossing |
|---|---|
| `AX = B` | `X = A^-1 . B` (links) |
| `XA = B` | `X = B . A^-1` (rechts) |

```maxima
/* oef 2.19 */
Ainv.(3*B-C);      /* AX + C = 3B */
-2*C.Binv;         /* XB + 2C = 0 */
```

### Parameteroefening (oef 2.21) 🎯

```maxima
A:matrix([m+1,1,3],[2,1,m+2],[2,m,3])$
solve(determinant(A)=0);           /* m=1 of m=-5 */
A0:substitute(m=0,A)$
rref(addcol(A0,ident(3)));
submatrix(%,1,2,3);
A0^^(-1);                          /* controle */
```

**Antwoordzin:** "De inverse bestaat als m ≠ 1 **en** m ≠ −5."
⚠️ Lees of er "bestaat" of "bestaat niet" staat.

## Codeertechniek van Hill 🎯

1. Letters → nummers: A=1, B=2, ..., Z=26, **spatie=0**.
2. Zet de getallen **kolom per kolom** in een matrix met n rijen (n = grootte sleutel). Aanvullen met 0.
3. **Coderen:** `S . B` (sleutel **links**). **Decoderen:** `S^-1 . C`.
4. Resultaat kolom per kolom aflezen.

```maxima
/* handig: rijen intypen en dan transponeren */
C:transpose(matrix([24,62,-22,32],[0,74,-65,85],[18,65,-24,14],[36,64,14,24]))$
A4inv.C;
```

| A | B | C | D | E | F | G | H | I | J | K | L | M |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| **N** | **O** | **P** | **Q** | **R** | **S** | **T** | **U** | **V** | **W** | **X** | **Y** | **Z** |
| 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 |

⚠️ Vergeten te transponeren, of rechts vermenigvuldigen. Krijg je breuken, negatieve getallen of getallen boven 26, dan is er iets mis.
**Voordeel van Hill:** dezelfde letter wordt meestal een ander getal, dus letterfrequenties helpen niet.

---

# H3 Stelsels

## Vast stappenplan ⌨️ 🎯

```maxima
stelsel:[2*x+y+z=-1, x+2*y+z=1, x+y+2*z=0]$
AB:augcoefmatrix(stelsel,[x,y,z]);   /* geeft [A | -B] */
AB:columndiv(AB,4,-1);               /* laatste kolom van teken: [A | B] */
rref(AB);
solve(stelsel);                      /* controle */
```

Het getal in `columndiv` = **aantal onbekenden + 1**.

| Wat zie je na `rref`? | Besluit |
|---|---|
| Links eenheidsmatrix | **Eén** oplossing |
| Rij `0 0 0 | 1` | **Strijdig**, geen oplossing |
| Rij `0 0 0 | 0` of minder vergelijkingen dan onbekenden | Meestal **oneindig veel** oplossingen |

⚠️ Een nulrij betekent niet automatisch oneindig veel oplossingen. Bij meer vergelijkingen dan onbekenden kan er toch één oplossing zijn. Kijk naar het aantal onbekenden dat overblijft.

De **methode van de inverse** `X = A^-1.B` werkt alleen bij een vierkant stelsel met een reguliere A. **Gauss** maakt een trap van nullen, **Gauss-Jordan** werkt door tot de eenvoudigste vorm.

## Vraagstuk met één oplossing

**Oef 3.4 (oude examenvraag):** 222 leden; Vlamingen = dubbel van Walen + Duitstaligen; na vertrek van 120 Vlamingen zijn Walen het dubbel van de rest.

```maxima
stelsel:[V+W+D=222,(W+D)*2=V,W=(V-120+D)*2]$
rref(columndiv(augcoefmatrix(stelsel,[V,W,D]),4,-1));   /* 148, 68, 6 */
```

💡 **Leeftijden:** "binnen 3 jaar" geldt voor **iedereen**: `j+3 = 2*(z1+3)`.

## Vraagstuk met meerdere gehele oplossingen ✳️

**Oef 3.6:** 100 knikkers voor 20 euro, prijzen 0,05 / 0,40 / 1 euro.

```maxima
stelsel:[x+y+z=100,0.05*x+0.40*y+1*z=20]$
rref(columndiv(augcoefmatrix(stelsel,[x,y,z]),4,-1));
/* aflezen:  x = 400/7+12/7*z   y = 300/7-19/7*z */
load(fourier_elim)$
fourier_elim([400/7+12/7*z>=0,300/7-19/7*z>=0,z>=0],[z]);
float(%);                            /* z tussen 0 en 15,79 */
for z:0 thru 15 do print([400/7+12/7*z,300/7-19/7*z,z]);
```

Kies alleen de regels met **gehele** getallen: (64, 32, 4) en (76, 13, 11).

**Werkwijze:** (1) stelsel → rref, (2) alles uitdrukken in de vrije variabele, (3) voorwaarden als ongelijkheden, (4) lus en gehele oplossingen eruit halen.

- "Van elke soort minstens één" → `>0`. "Aantal" → `>=0`.
- Oef 3.8 (kriebelbeestjes): `8*s+6*k=394`, `w+s+k=69`, met `w>k` en `s>k`. Oplossingen (wormen, spinnen, kevers): (19,47,3), (18,44,7), (17,41,11), (16,38,15).
- ⚠️ Let op tekens bij het overbrengen naar het andere lid.

---

# H4 Grafen en evolutiematrices

## Grafen

- **Knoop** (vertex), **zijde** (edge), **graad** = aantal zijden in een knoop.
- **Euler-pad** (elke zijde precies één keer) bestaat ⇔ samenhangend en **0 of 2** knopen met oneven graad.
- **Euler-cykel** (ook terug naar start) bestaat ⇔ samenhangend en **alle** graden even.
- Königsberg: graden 3, 5, 3, 3, dus geen van beide.
- **Niet-gerichte** graaf → symmetrische matrix. **Gerichte** graaf → meestal niet.

## Evolutiematrix opstellen 🎯

**Kolom = VAN, rij = NAAR.**

- **Markov / overgang:** elke kolom heeft som **1**.
- **Leslie / populatie:** eerste rij = nakomelingen, onder de diagonaal = overlevingskansen. Kolomsom hoeft niet 1 te zijn.

⚠️ Niet alle getallen staan in de tekst. "10% naar B, 20% naar Z, **de rest blijft**" → zelf 70% invullen.
⚠️ Let op de **periode**: als de matrix een stap van 5 jaar is, dan is 10 jaar `M^^2`.

```maxima
/* oef 4.5: computermerken A, B, zonder merk */
M:matrix([0.70,0.15,0.15],[0.10,0.75,0.05],[0.20,0.10,0.80])$
B:matrix([0.20],[0.30],[0.50])$
M.B;            /* na 5 jaar:  0.26 ; 0.27 ; 0.47   */
(M^^2).B;       /* na 10 jaar: 0.293 ; 0.252 ; 0.455 */
```

## Stabiele toestand 🎯

Los op: `(M − I) X = 0` **en** de som is 100%.

1. Trek 1 af van elk diagonaalelement.
2. Voeg een kolom nullen toe.
3. Voeg onderaan de rij `[1,1,1,1]` toe (of het totaal: `[1,1,1,1700]`).
4. `rref`.

```maxima
MIX:matrix([-0.3,0.15,0.15,0],[0.1,0.75-1,0.05,0],[0.2,0.1,-0.2,0],[1,1,1,1])$
float(rref(MIX));          /* 0.333 ; 0.222 ; 0.444 */
float((M^^10).B);          /* controle: benadert dezelfde waarden */
```

> **Fout in de cursus:** bij de oplossing van oef 4.5(c) zijn A en B omgewisseld. Narekenen geeft **A 33,33%, B 22,22%, merkloos 44,44%**, zoals ook in het lesbestand staat.

💡 Typ breuken (`7/10`) in plaats van decimalen, dan blijft `rref` exact.

**Geen stabiele toestand?** Dan is het stelsel strijdig (rij `0 = 1`), zoals bij de vliegen in oef 4.10.

**Andere resultaten:** kevers (vb 4.1): 72,73% / 18,18% / 9,09%. Treinstellen (oef 4.6): 1600 rijdend, 80 klein, 20 groot onderhoud. Restaurants (oef 4.8): kans 2/3 om overmorgen weer Belgisch te eten, op lange termijn 40/30/30.

```maxima
/* oef 4.10: vliegen, 4 knopen */
M:matrix([0,0.5,1.2,2.5],[0.6,0,0,0],[0,0.5,0,0],[0,0,0.5,0])$
B:matrix([3000],[2500],[1500],[1000])$
M.B; (M^^2).B; (M^^10).B;
MIX:matrix([0-1,0.5,1.2,2.5,0],[0.6,0-1,0,0,0],[0,0.5,0-1,0,0],[0,0,0.5,0-1,0],[1,1,1,1,1])$
rref(MIX);                 /* onderste rij 0=1 -> strijdig */
```

---

# H5 Eigenwaarden, macht van een matrix, SVD

## Definitie

`A v = λ v` met `v ≠ 0`. Eigenwaarden zijn de oplossingen van `det(A − λI) = 0` (karakteristieke vergelijking).

```maxima
A:matrix([2,1,1],[2,3,2],[3,3,4])$
factor(charpoly(A,%lambda));     /* -(λ-7)(λ-1)^2 */
eigenvectors(A);
```

**Output lezen:** `[[[7,1],[1,2]], [[[1,2,3]], [[1,0,-1],[0,1,-1]]]]`

- `[7,1]` = de eigenwaarden, `[1,2]` = hun **algebraïsche multipliciteit**.
- Daarna per eigenwaarde de lijst eigenvectoren. Het **aantal** is de **meetkundige multipliciteit**.
- Volgorde en veelvouden kunnen verschillen van de cursus. Controleer met `A.v = 7*v`.

**Manueel:** `rref` op `[A − λI | 0]`, kies een waarde voor de vrije variabele.

## Eigenschappen

1. `spoor(A)` = som van de eigenwaarden, `det(A)` = product (met multipliciteit).
2. `1/λ` is eigenwaarde van `A^-1`, met dezelfde eigenvector.
3. Meetkundige ≤ algebraïsche multipliciteit.
4. Een reële **symmetrische** matrix heeft altijd reële eigenwaarden en is **altijd diagonaliseerbaar**, met `P^T` in plaats van `P^-1` als je de vectoren normeert.
5. **Cayley-Hamilton:** de karakteristieke veelterm annuleert A.
6. **Minimale veelterm:** laagste graad die A annuleert. Bij een diagonaliseerbare matrix komt elke factor `(λ − λi)` maar **één keer** voor.

### Wanneer is A diagonaliseerbaar? 🎯 (samenvatting uit de les)

- A is symmetrisch, **of**
- alle eigenwaarden komen één keer voor, **of**
- voor elke eigenwaarde: algebraïsche = meetkundige multipliciteit (evenveel eigenvectoren als multipliciteit), **of**
- de minimale veelterm heeft enkel factoren tot de eerste macht.

```maxima
/* oef 5.1a */
M:matrix([1,-3,3],[3,-5,3],[6,-6,4])$
P:matrix([1,1,0],[1,0,1],[2,-1,1])$   /* eigenvectoren als KOLOMMEN */
P^^(-1).M.P;                          /* diagonaal 4, -2, -2 */
-(M-4*ident(3)).(M+2*ident(3));       /* 0 -> minimale veelterm klopt */
```

## Macht van een matrix ✏️

Voorbeeld: `A^20` met `A = [2,0,2],[0,4,0],[2,0,2]`, eigenwaarden 0 (1×) en 4 (2×).

**Methode 1: karakteristieke veelterm** (werkt altijd)

```maxima
kv:expand(charpoly(A,%lambda));
divide(%lambda^20,kv,%lambda);       /* [quotient, REST] */
1305670057984*A^^2-4947802324992*A;  /* rest met A ingevuld */
```

**Methode 2: minimale veelterm** (als A diagonaliseerbaar is, korter)

```maxima
mv:(%lambda-0)*(%lambda-4);
divide(%lambda^20,mv,%lambda);
274877906944*A;
```

**Methode 3: diagonaliseren** `A^m = P . D^m . P^-1`

```maxima
P:matrix([1,1,0],[0,0,1],[-1,1,0])$
D20:matrix([0^20,0,0],[0,4^20,0],[0,0,4^20])$
P.D20.P^^(-1);
```

⚠️ **Constante term van de rest × eenheidsmatrix.** Rest `265720λ − 265719` wordt `265720*B-265719*ident(3)`.
⚠️ De volgorde in D moet overeenkomen met de volgorde van de kolommen in P.
Controle: `A^^20;`

## SVD: A = U . S . W^T ✏️

Voor een (m×n)-matrix: **U (m×m), S (m×n), W (n×n)**.

| Stap | Doe | Commando |
|---|---|---|
| 1 | `B = A^T.A` | `B:transpose(A).A;` |
| 2 | Eigenwaarden van B, **groot naar klein** | `eigenvectors(B);` |
| 3 | `σi = √λi` op de diagonaal van S, aanvullen met 0 | `S:matrix([sqrt(8),0,0],[0,sqrt(2),0]);` |
| 4 | Eigenvectoren **normeren**, als kolommen in W, zelfde volgorde | `mat_norm(matrix([1,1,0]),frobenius);` |
| 5 | `Ui = 1/σi . A.Wi` | zie onder |
| 6 | Ontbrekende kolom van U: genormeerde vector loodrecht op de andere | "op zicht" |
| 7 | Controle | `U.S.transpose(W);` moet A geven |

```maxima
A:matrix([2,2,0],[-1,1,0])$
W:matrix([1/sqrt(2),1/sqrt(2),0],[1/sqrt(2),-1/sqrt(2),0],[0,0,1])$
W1:submatrix(W,2,3)$   U1:1/sqrt(8)*A.W1;
W2:submatrix(W,1,3)$   U2:1/sqrt(2)*A.W2;
U:addcol(U1,U2);
U.S.transpose(W);      /* = A */
```

⚠️ De eigenwaarde 0 komt niet als singuliere waarde, maar de bijhorende eigenvector staat **wel** (als laatste) in W.
⚠️ Maxima geeft de eigenwaarden niet gesorteerd. Sorteer zelf en neem de vectoren mee.

**Nut:** met alleen de grootste singuliere waarde heb je al een goede benadering van A. Zo comprimeer je afbeeldingen.

---

# H6 Getaltheorie en RSA

## Algoritme van Euclides 🎯✏️

Deel telkens de grootste door de kleinste. De **laatste rest die niet nul is** is de ggd.

**ggd(420, 756) als lineaire combinatie (oef 6.3a)**

```
756 = 1*420 + 336   ->  336 = 756 - 1*420
420 = 1*336 + 84    ->   84 = 420 - 1*336
336 = 4*84  + 0
```

⌨️ De truc met `g`: elk getal krijgt een `g` ervoor, **behalve het quotiënt**.

```maxima
divide(756,420);  divide(420,336);  divide(336,84);   /* [quotient, rest] */
g336:g756-1*g420;
g84:g420-1*g336;
expand(g84);              /* 2*g420 - g756 */
2*420-1*756;              /* controle: 84 */
```

⚠️ Typfouten zoals 336 → 366. Het resultaat mag alleen de **twee startgetallen** bevatten, anders heb je je vertypt.

Andere commando's: `gcd(a,b)`, `lcm(a,b)`, `factor(a)`.

## Modulorekenen

- `a ≡ b mod n`: zelfde rest bij deling door n.
- **a heeft een inverse modulo n ⇔ ggd(a, n) = 1.** Controleer dit altijd eerst.
- ⚠️ **Breuken bestaan niet bij modulorekenen.** Een breuk als antwoord is volgens de docent meteen fout.

**Inverse zoeken:** schrijf 1 als lineaire combinatie. De coëfficiënt bij a is de inverse.
`1 = 5·7 − 2·17` → modulo 17: `1 = 5·7` → inverse van 7 is **5**.
Negatief? `mod(-4,17);` geeft 13.

**Vergelijking (oef 6.7a):** `4x + 15 ≡ 7 mod 17`

1. `4x ≡ −8 ≡ 9`
2. Inverse van 4 is 13, want `1 = 1·17 − 4·4`
3. `x ≡ 13·9 = 117 ≡ 15 mod 17`

(b) `7x + 13 ≡ 2` → `7x ≡ 6` → `x ≡ 5·6 = 30 ≡ 13`.

## Totiëntfunctie van Euler

φ(n) = aantal getallen kleiner dan n die onderling ondeelbaar zijn met n.

- p priem: `φ(p) = p − 1`
- `φ(n) = n (1 − 1/p)(1 − 1/q)...` over de **verschillende** priemfactoren
- p en q verschillende priemgetallen: **`φ(pq) = (p−1)(q−1)`**
- Voorbeelden: φ(120) = 32, φ(12600) = 2880

**Stelling van Euler:** als ggd(a, n) = 1 dan `a^φ(n) ≡ 1 mod n`. Gevolg: inverse van a is `a^(φ(n)−1) mod n`.

```maxima
totient(120);
mod(12345^(totient(99484)-1),99484);   /* 18825 = inverse van 12345 */
```

## IBAN-controle

BE + controlecijfers verplaatsen naar achteren, met B=11, E=14. Het getal moet `≡ 1 mod 97` zijn.
`BE44 2860 5608 9145` → `mod(286056089145111444,97);` geeft 1, dus correct.
Dit is **foutendetecterend**. **Foutenverbeterend** (bv. cd met kras) herstelt ook fouten.

## RSA: d bepalen 🎯🎯

| Symbool | Betekenis |
|---|---|
| `n = p·q` | modulus |
| `e` | coderingsexponent, ggd(e, φ(n)) = 1 |
| `d` | decoderingsexponent, `d·e ≡ 1 mod φ(n)` |
| (n, e) publiek | d privé |

Coderen `C = B^e mod n`, decoderen `B = C^d mod n`. **Veiligheid:** het ontbinden van heel grote n in priemfactoren is praktisch onmogelijk.

**Stappen**

1. Controleer: n is een product van **twee priemgetallen** (`factor(n)`).
2. Bereken `φ(n) = (p−1)(q−1)`.
3. Controleer `gcd(e, φ(n)) = 1`.
4. Euclides op **φ(n) en e**.
5. Schrijf 1 als lineaire combinatie. De coëfficiënt bij e is d.
6. Negatief? φ(n) optellen.

**Oef 6.16: n = 168551, e = 2021**

```maxima
factor(168551);                  /* 41*4111 */
phi_n:40*4110;                   /* 164400 */
gcd(2021,phi_n);                 /* 1 -> ok */
/* 164400=81*2021+699 ; 2021=2*699+623 ; 699=1*623+76 ; 623=8*76+15 ; 76=5*15+1 */
g699:g164400-81*g2021;  g623:g2021-2*g699;  g76:g699-1*g623;
g15:g623-8*g76;         g1:g76-5*g15;
expand(g1);                      /* 133*g164400 - 10819*g2021 */
mod(-10819,164400);              /* d = 153581 */
mod(153581*2021,164400);         /* controle: 1 */
```

⚠️ **Modulo φ(n), niet modulo n.** Dat is de klassieke fout.
💡 Bij het opdelen in blokjes begin je **van rechts**. Dit hoef je op het examen niet uit te voeren.

---

# H7 Recurrente betrekkingen

## Typeren

- **Lineair**: exponenten van de termen zijn 1.
- **Homogeen**: geen extra term.
- **Orde**: hoeveel niveaus terug.
- We werken alleen met constante coëfficiënten.

## Homogeen: 3 stappen ✏️

⌨️ Begin elke oefening met `remvalue(all);`

1. **Karakteristieke vergelijking:** laagste index → `r^0`, volgende → `r^1`, ... Los op.
2. **Algemene oplossing**

| Situatie | Algemene oplossing |
|---|---|
| Orde 1 | `A*r^n` |
| Orde 2, twee oplossingen (D > 0) | `A*r1^n + B*r2^n` |
| Orde 2, één oplossing (D = 0) | `A*r^n + B*n*r^n` |

3. **A en B** bepalen met de gegeven termen (orde 1: één term, orde 2: twee termen).

```maxima
/* t(n+1)=t(n)+2*t(n-1), t(2)=1, t(7)=65 */
remvalue(all);
solve(r^2=r^1+2*r^0);              /* 2 en -1 */
t(n):=A*2^n+B*(-1)^n;
solve([t(2)=1,t(7)=65]);           /* A=1/2, B=-1 */
A:1/2; B:-1;
t([1,2,3,4,5,6,7,8,9,10]);         /* 2,1,5,7,17,31,65,127,257,511 */
```

⚠️ **Haakjes** rond negatieve grondtallen en breuken: `(-1/2)^n`, niet `-1/2^n`.
⚠️ D = 0: vergeet de **extra factor n** niet. Zo niet, dan wordt het stelsel voor A en B strijdig.
⚠️ Let op de volgorde in de opgave: `3*a(n-1) - a(n) = 0` wordt `3*r^0 - r^1 = 0`.

**Oef 7.5** (elk getal is het gemiddelde van zijn buren): `r^1 = (r^0+r^2)/2` → r = 1 dubbel → `t(n) = 4n − 3`, `t(100) = 397`.

## Niet-homogeen: 4 stappen ✏️🎯

`AO niet-homogeen = AO homogeen + particuliere oplossing`

1. Karakteristieke vergelijking van de **homogene** versie (extra term weglaten).
2. Homogene oplossing `aH(n)` met nog onbekende A en B.
3. **Particuliere oplossing**: "copy-paste" van de extra term, met onbekende coëfficiënten.

| Extra term | Voorstel |
|---|---|
| getal (30) | `C` |
| `12n` of `4n` | `C*n + E` (**volledige** veelterm!) |
| `12n²` | `C*n² + E*n + F` |

   **Overlapt** (een deel van) het voorstel met `aH`? Vermenigvuldig **alles** met `n`, en zo nodig met `n²`. Vul daarna in de **originele** vergelijking in.

4. **Pas nu** A en B bepalen, met `a(n) = aH(n) + aP(n)`.

⚠️ Volgorde van stap 3 en 4 niet omwisselen: het lijkt te lukken, maar het resultaat is fout.
⚠️ Krijg je iets als `0 = 12n`, dan deugt je voorstel niet: er is overlap.

**Voorbeeld 7.7:** `a(n) − 2a(n−1) + a(n−2) = 12n`, `a(0)=0`, `a(1)=6`

```maxima
remvalue(all);
solve(r^2-2*r+1=0);                     /* r=1 dubbel */
aH(n):=A*1^n+B*n*1^n;                   /* A + B n */
/* C*n+E overlapt volledig, *n overlapt nog, dus *n^2 */
aP(n):=(C*n+E)*n^2;
ingevuld:expand(aP(n)-2*aP(n-1)+aP(n-2)=12*n);
solve([coeff(ingevuld,n,1),coeff(ingevuld,n,0)]);   /* C=2, E=6 */
C:2; E:6;
a(n):=aH(n)+aP(n);
solve([a(0)=0,a(1)=6]);                 /* A=0, B=-2 */
A:0; B:-2;
a(n);  a(10);
```

Resultaat: `a(n) = 2n³ + 6n² − 2n` en `a(10) = 2580`.

> In de cursus staat bij dit voorbeeld in de code `a2:-6`. Dat is een tikfout, de uitwerking erboven geeft correct **−2**.

**Torens van Hanoï (oef 7.15):** `H(n) = 2H(n−1) + 1`, `H(2) = 3` → `H(n) = 2^n − 1`.
Redenering: verplaats n−1 schijven, dan de onderste, dan weer n−1 schijven.

```maxima
remvalue(all);
HH(n):=A*2^n;  HP(n):=C;
solve(HP(n)=2*HP(n-1)+1);       /* C=-1 */
C:-1;  H(n):=HH(n)+HP(n);
solve(H(2)=3);                  /* A=1 */
A:1;  H(64);
```

64 schijven aan één zet per seconde duurt ongeveer **585 miljard jaar** (in de opname wordt 58 miljard gezegd, narekenen geeft 5,85 × 10¹¹).

## Zelf een betrekking opstellen

Reken eerst de kleine gevallen uit (n = 1, 2, 3) en zoek: *wat komt erbij van n−1 naar n?*

| Vraagstuk | Betrekking | Expliciet |
|---|---|---|
| Obligatie 4,5% | `w(n) = 1.045 w(n−1)` | `10000 · 1.045^n`, na 8 jaar 14221,01 |
| Konijnen (Fibonacci) | `k(n) = k(n−1) + k(n−2)` | k(13) = 233 |
| Parkeren moto/auto | `p(n) = p(n−1) + p(n−2)` | p(20) = 10946 |
| Maandelijks sparen 200 aan 0,5% | `K(n) = 1.005 (K(n−1) + 200)` | `40200 · 1.005^n − 40200`, na 12 maanden 2479,45 |
| Bubble sort | `T(n) = T(n−1) + (n−1)` | `(n² − n)/2` |
| Kanonballen | `K(n) = K(n−1) + n²` | K(10) = 385 |
| Driehoeksgetallen | `D(n) = D(n−1) + n` | `n(n+1)/2`, D(100) = 5050 |
| 🎯 Champagneglazen | `C(n) = C(n−1) + n(n+1)/2` | `n(n²/6 + n/2 + 1/3)`, C(20) = 1540, 45000 glazen → **64 lagen** (45760) |
| Jenga-toren | `J(n) = J(n−1) + 2n + 1` | `n² + 2n` |

> In de oplossingen van de cursus staat bij het sparen `1,05^n`. Dat moet `1,005^n` zijn (de uitkomst 2479,45 en 57 maanden kloppen alleen daarmee).

---

# Voorbeeldexamen volledig uitgewerkt

**1. Matrix met parameter + Hill** 🎯

```maxima
A:matrix([0,2*m-6,0,0],[m-2,1,m,0],[0,2,1-m,-2],[0,0,1,m]);
factor(determinant(A));
solve(determinant(A)=0);            /* m=3, m=2, m=-1 */
A4:substitute(m=4,A);
rref(addcol(A4,ident(4)));
A4inv:submatrix(%,1,2,3,4);
C:transpose(matrix([24,62,-22,32],[0,74,-65,85],[18,65,-24,14],[36,64,14,24]))$
A4inv.C;                            /* ALLES IS IN ORDE */
B:transpose(matrix([13,9,19,19],[9,5,0,22],[15,12,2,18],[1,3,8,20]))$
A4.B;                               /* gecodeerd antwoord */
```

(a) De inverse bestaat **niet** voor m = 3, m = 2 en m = −1 (determinant is dan 0).
(d) 18 111 −77 95 10 23 −34 88 24 50 −18 74 6 37 −58 88

**2. X = (2I₃ + AB)²**

```maxima
(2*ident(3)+A.B)^^2;    /* [-22,-132,566],[-36,-282,1062],[-86,-696,2701] */
```

**3. Driegeslacht**

```maxima
stelsel:[M+W+L=110,W+M+16=L,L+M+1=2*W]$
rref(columndiv(augcoefmatrix(stelsel,[M,W,L]),4,-1));
```

Maxim is 10, Wim 37, Lucien 63.

**4. Voetbalsupporters**

```maxima
M:matrix([0.7,0.2],[0.3,0.8])$
rref(matrix([7/10-1,2/10,0],[3/10,8/10-1,0],[1,1,1]));
```

Evolueert naar 40% ploeg A en 60% ploeg B.

**5. A^25 met A = [1,−2],[−2,1]**

```maxima
eigenvectors(A);                               /* 3 en -1 */
divide(%lambda^25,(%lambda-3)*(%lambda+1),%lambda);
211822152361*A+211822152360*ident(2);          /* vergeet ident(2) niet */
```

**6. SVD van M = [0,1,0],[1,1,1],[0,1,0]**
Eigenwaarden van `M^T.M`: 4, 1, 0 → S heeft diagonaal 2, 1, 0.
W met kolommen `(1,2,1)/√6`, `(1,−1,1)/√3`, `(1,0,−1)/√2`.
U met kolommen `(1,2,1)/√6`, `(−1,1,−1)/√3` en op zicht `(1,0,−1)/√2`. Controle: `U.S.transpose(W);`

**7. RSA met n = 14077, e = 1931** 🎯

```
14077 = 7*2011   ->  φ(n) = 6*2010 = 12060
12060=6*1931+474 ; 1931=4*474+35 ; 474=13*35+19 ; 35=1*19+16 ; 19=1*16+3 ; 16=5*3+1
```

```maxima
g474:g12060-6*g1931; g35:g1931-4*g474; g19:g474-13*g35;
g16:g35-1*g19; g3:g19-1*g16; g1:g16-5*g3;
expand(g1);             /* 3791*g1931 - 607*g12060 */
```

**d = 3791**

**8. a(n) − 6a(n−1) + 9a(n−2) = 0, a(0) = −1, a(4) = 0**

```maxima
solve(r^2-6*r+9=0);                 /* r=3 dubbel */
a(n):=A*3^n+B*n*3^n;
solve([a(0)=-1,a(4)=0]);            /* A=-1, B=1/4 */
A:-1; B:1/4; a(20);                 /* 13947137604 */
```

**9. Jenga** `J(n) = J(n−1) + 2n + 1`, `J(1) = 3`

```maxima
remvalue(all);
JH(n):=A*1^n;
JP(n):=(B*n+C)*n;                   /* constante overlapt, dus *n */
ingevuld:expand(JP(n)=JP(n-1)+2*n+1);
solve([coeff(ingevuld,n,1),coeff(ingevuld,n,0)]);   /* B=1, C=2 */
B:1; C:2;  J(n):=JH(n)+JP(n);
solve(J(1)=3);                      /* A=0 */
A:0; J(21);                         /* 483 blokken */
```

---

# Inzichtsvragen

| Stelling | Antwoord |
|---|---|
| `(A+B)² = A²+2AB+B²` voor alle matrices | **Vals**, enkel als AB = BA |
| Uit CA = CB volgt A = B | **Vals**, enkel als C regulier is |
| `det(A+B) = det(A)+det(B)` | **Vals** |
| `det(2A) = 2 det(A)` voor een 3×3 | **Vals**, `2³ det(A)` |
| Een nilpotente matrix heeft determinant 0 | **Waar** |
| Elke diagonaalmatrix commuteert met elke matrix | **Vals**, enkel scalaire matrices |
| Elke singuliere matrix heeft eigenwaarde 0 | **Waar**, want det = product van eigenwaarden |
| Elke reële n×n-matrix heeft n reële eigenwaarden | **Vals**, bv. `[0,1],[-1,0]` |
| Elke symmetrische matrix is diagonaliseerbaar | **Waar** |
| Een matrix met een dubbele eigenwaarde is nooit diagonaliseerbaar | **Vals**, kijk naar de meetkundige multipliciteit |
| Een graaf met een Euler-cykel heeft ook een Euler-pad | **Waar** |
| Een stelsel met een nulrij heeft altijd oneindig veel oplossingen | **Vals** |
| 6 heeft een inverse modulo 9 | **Vals**, ggd = 3 |
| Modulo een priemgetal heeft elke klasse behalve 0 een inverse | **Waar** |
| Bij RSA is d de inverse van e modulo n | **Vals**, modulo φ(n) |
| Elke evolutiematrix heeft een stabiele toestand | **Vals**, bv. oef 4.10 |
| `φ(n)` is even voor n ≥ 3 | **Waar** |

---

# Overzicht van de lesopnames

| Les | Onderwerp | Onthoud vooral |
|---|---|---|
| 1 (21/09) | Matrices, bewerkingen | Punt tegenover ster, `^^` tegenover `^`. Getal in een matrixvergelijking wordt getal × I. Geen `solve` |
| 2 (28/09) | Voedingsoefening, determinant | Dimensies laten kloppen. Rare afrondingen (465,99999) mag je afronden. Determinant nul op zicht |
| 3 (28/09 en 5/10) | Inverse, matrixvergelijking, Hill | `rref` op `[A|I]`, links of rechts vermenigvuldigen, stijl van examenvraag 1 |
| 4 (12/10) | Stelsels | `columndiv(..,-1)` niet vergeten. Gehele oplossingen met `fourier_elim` en een lus |
| 5 (19/10) | Grafen, evolutie | Kolom = van. Ontbrekende getallen zelf aanvullen. Extra rij met enen voor stabiele toestand |
| 6 (26/10) | Eigenwaarden, diagonaliseren | Output van `eigenvectors` lezen. Minimale veelterm als kortere variant |
| 7 (9/11) | Macht van een matrix, SVD | Drie methodes. Rest × I voor de constante. Sorteren van groot naar klein |
| 8 (16/11) | Euclides, modulorekenen | De `g`-truc. Quotiënt krijgt geen g. Geen breuken |
| 9 (23/11) | Totiënt, RSA | Alleen d bepalen op het examen. Modulo φ(n). Euler enkel als controle |
| 10 (30/11) | RSA-oefening, homogene betrekkingen | Negatieve d: φ(n) optellen. D = 0: extra factor n |
| 11 | Niet-homogene betrekkingen, Hanoï | Vier stappen in de juiste volgorde, overlap vermijden, `remvalue(all)` |

💡 De koppeling van opnames aan datums is afgeleid uit de namen van de werkbladen en de inhoud.

**Laatste check voor het examen**

- [ ] Ik weet in welk voorbeeldbestand `rref` en `columndiv` staan.
- [ ] Ik kan oef 2.21, 3.6, 3.8, 4.10, 5.5, 5.6, 6.16, 7.7 en 7.22 zonder hulp.
- [ ] Ik heb het voorbeeldexamen één keer op tijd gemaakt.
