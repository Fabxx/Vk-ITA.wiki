# **Vettori**
## Struttura dei vettori

Un vettore possiede:

- Magnitudine (lunghezza)

- Direzione

Ciascun **componente** del vettore rappresenta una coordinata su un asse
(**x**, **y,** **z**, **w**).

Qui di seguito un immagine che mostra un esempio dei vettori **u**  e **v**

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/01 - Vettori/01.png?raw=true" alt="01" width="500" height="300"/><br>

Due vettori sono uguali solo se la dimensione, lunghezza e direzione di
entrambi coincidono.

I computer usano un sistema di coordinate per rappresentare i vettori,
poiché non possono rappresentarli geometricamente e hanno lo stesso
punto di origine.

Esempio di un vettore 2D:

v = ($v^{x},\ v^{y}$)

Considera la seguente figura che rappresenta **v**:

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/01 - Vettori/02.png?raw=true" alt="01" width="300" height="300"/><br>

Qui invece il vettore **v** è 3D.

v = ($v^{x},\ v^{y},\ v^{z}$)

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/01 - Vettori/03.png?raw=true" alt="01" width="300" height="300"/><br>

In base al numero di assi, il vettore può assumere più dimensioni.

Il sistema di coordinate prende come orientamento le tre dita
della mano sinistra dove:

- Il **pollice** è l'asse **Y**

- **L'indice** è l'asse **Z**

- Il **medio** è l'asse **X**

In **Direct3D** il sistema è left-handed, ma in altri sistemi è
possibile usare un sistema **Right-Handed** invertendo l'orientamento
delle assi.

NOTA: I singoli vettori possono avere una o più coordinate a seconda
della dimensione che li rappresenta. Ad esempio una sola freccia u in un
piano 3D può avere 3 coordinate, lunghezza, larghezza, altezza. Ogni
asse rappresenta una possibile coordinata per il vettore.

NON confondere il numero di dimensioni con il numero dei vettori! Se un
vettore è 3D non vuol dire che ci sono 3 frecce sul piano, ma una sola
freccia con 3 coordinate! Per renderelo più chiaro, le componenti
vengono scritte con il nome del vettore, e poi l'asse di riferimento.









## Operazioni sui vettori 

[Vai alla sezione Iniziale](#Struttura-dei-vettori)

- **ADDIZIONE:**

Dati due vettori 

**u** = ($u^{x},\ u^{y},\ u^{z}$)

**v** = ($v^{x},\ v^{y},\ v^{z}$)

**u + v** = ($u^{x}\  + \ v^{x}),\ (u^{y}\  + \ v^{y}),\ (u^{z}\  + \ v^{z}$)

In breve, si sommano i componenti sullo **stesso asse.**

- **SOTTRAZIONE**

Dati due vettori 

**u** = ($u^{x},\ u^{y},\ u^{z}$)

**v** = ($v^{x},\ v^{y},\ v^{z}$)

**u + (-v)** = $(u^{x}\  + \  - v^{x}),\ (u^{y}\  + \  - v^{y}),\ (u^{z}\  + \  - v^{z})$

effettuiamo la somma con un vettore negato. Negare un vettore vuol dire
invertirne la direzione, e sommando una direzione positiva con una
negativa si ottiene un **accorciamento.**

NOTA: E' l'equivalente del sottrarre direttamente i componenti tra loro.

- **MOLTIPLICAZIONE**

Dato un vettore 

**u** = ($u^{x},\ u^{y},\ u^{z}$) e un **numero reale** **K**

**uK** = $(u^{x}\ K)\ (u^{y}\ K)\ (u^{z}\ K)$

ogni componente viene moltiplicato con un numero. Genera un nuovo
vettore.

- **CALCOLO MAGNITUDINE**

Dato un vettore 

**u** = ($u^{x},\ u^{y},\ u^{z}$) applichiamo il **Teorema di Pitagora** sotto radice quadrata.

$||u|| = \sqrt{(u^x)^2 + (u^y)^2 + (u^z)^2}$

Nota che qualsiasi risultato proveniente dal teorema è sempre sotto
radice quadrata. Quindi il valore di \|\|u\|\| è **√x** dove x è il
risultato.

- **NORMALIZZAZIONE VETTORE SINGOLO**

un vettore **u** è normalizzato solo se la sua magnitudine è **1**

dato un vettore 

**u** = ($u^{x},\ u^{y},\ u^{z}$) 

e averne ricavato la magnitudine, la normalizzazione di esso è:

**\|\|û\|\|** = $\frac{\left| |u| \right|}{\left| |u| \right|}$

Dividiamo la lunghezza del vettore per sé stesso, ritornando un vettore
normalizzato.

- **PRODOTTO SCALARE (dot product)**

Dati due vettori 

**u** = ($u^{x},\ u^{y},\ u^{z}$) 

**v** = ($v^{x},\ v^{y},\ v^{z}$)

**u • v** = $(u^{x}\ v^{x})\  + \ (u^{y}\ v^{y})\  + \ (u^{z}\ v^{z})$

E la **somma delle moltiplicazioni** tra i componenti. Genera un solo numero.

- **PRODOTTO VETTORIALE (cross product)**

Solo per vettori 3D, dati due vettori 

u = ($u^{x},\ u^{y},\ u^{z}$)

v = ($v^{x},\ v^{y},\ v^{z}$)

**u x v** = (${(u}^{x}v^{y} - u^{y}v^{x}),\ \ {(u}^{y}v^{z} - u^{z}v^{y}),\ \ (u^{x}v^{z} - u^{z}v^{x}))$

Spiegazione:

Moltiplichiamo i componenti dei due vettori su due assi diversi, il
risultato viene sottratto alla stessa moltiplicazione ma invertita sugli
assi.

Questo genera un nuovo vettore 3D **w** ortogonale sia su V che su U.

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/01 - Vettori/05.png?raw=true" alt="01" width="300" height="300"/><br>

Utile per avere un set di vettori 3D ortonormale (il capitolo "Angoli e Proiezioni Ortogonali" spiega questo termine)

NOTA: L'operazione NON è **commutativa.**

**u x v** è diverso da **v x u**

Per controllare se il nuovo vettore è ortogonale, effettuiamo il
prodotto scalare tra w e u e w con v, se il risultato con entrambi è 0
allora è ortogonale.

- **PSEUDO PRODOTTO VETTORIALE 2D (cross product)**

Dato un vettore 2D u = ($u^{x},\ u^{y})$

DA TERMINARE.






## Angoli e Proiezioni Ortogonali 

[Vai alla sezione Iniziale](#Struttura-dei-vettori)

- **ANGOLO THETA**

Dati due vettori **u** e **v** l'angolo **theta** tra i due può essere calcolato con:

$$\Theta = {\arccos\left( \frac{u \cdot v}{\left| |u| \right|\ \left| |v| \right|} \right) \approx x{^\circ}}{}$$

NOTA: $\cos^{- 1}{}\$ è la **funzione inversa del coseno**, che si traduce in arcoseno.

Il risultato del **prodotto scalare** viene diviso per la
moltiplicazione tra le magnitudini dei due vettori. L'Arcoseno viene
applicato al risultato finale, producendo un valore in gradi **quasi
uguale** a **x.**

Per **theta** prendiamo in considerazione l'angolo compreso tra 0 e **π** (pigreco)

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/01 - Vettori/06.png?raw=true" alt="01" width="300" height="100"/><br>

Per le **proprietà del prodotto scalare**:

- Se $u \cdot v$ = 0 allora $u\  \perp \ v$ i vettori sono
  **perpendicolari/ortogonali** (angolo a **90°**)

- Se $u \cdot v$ \> 0 allora theta è minore di **90°** (angolo acuto)

- Se $u \cdot v$ \< 0 allora theta è maggiore di **90°** (angolo ottuso)



- **PROIEZIONE ORTOGONALE**

Dati due vettori (n, v) dove n è normalizzato:

$$proj^{n(v)} = \left( \frac{v \cdot n}{\left| |n| \right|^{2}} \right)\ n$$

Il prodotto scalare viene diviso per la magnitudine del vettore
normalizzato. Il risultato viene moltiplicato per **ciascun componente
del vettore normalizzato.**

Il risultato è la porzione da sottrarre al vettore per renderlo
**ortogonale** rispetto al vettore normalizzato. L'algoritmo di
**Gram-Schmidt** integra questo sistema.

NOTA: il vettore normalizzato nell'immagine è **w**, i vettori normalizzati corrispondono alle origini delle assi.

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/01 - Vettori/07.png?raw=true" alt="01" width="600" height="300"/><br>







## Ortogonalizzazione con prodotto scalare (Algoritmo di Gram-Schmidt) 

[Vai alla sezione Iniziale](#Struttura-dei-vettori)

Dato un set di vettori 

v = (v0 ... vn-1) 

dove v0 è normalizzato vogliamo renderlo **ortonormale** con 

w = (w0 ... wn-1) 

ovvero tutti i vettori ortogonali e normalizzati.


Applichiamo la formula di **Gram-Schmidt:**

w0 = v0 // il primo vettore copia è quello normalizzato.

$$For\ 1 < i < n - 1\ \ \ Set\ wi = vi - \sum_{j = 0}^{i - 1}{proj^{wj}(vi)}$$

$$Set\ wi = \frac{\left| |wi| \right|}{\left| |wi| \right|}$$

Spiegazione:

Per un indice compreso tra 1 e n-1, sottraiamo il vettore attuale con la
somma di tutte le proiezioni ortogonali tra i vettori normalizzati **j**
e il vettore attuale **i**. 

Poi normalizza il nuovo vettore. Infine, passa al vettore successivo da rendere ortogonale e normalizzato.

Esempio con 3 vettori:

dato un set di 3 vettori v = ($x,\ y,\ z)$ con x già normalizzato, i = 1 e j = 0 in **v**

vogliamo un set ortonormale w = ($x^{1},\ y^{1},\ z^{1}$), 

Prima creiamo e normalizziamo $y^{1}$

$x^{1} = x$

$$For\ 1 < i < n - 1\ \ \ \ Set\ y^{1} = y - \sum_{j = 0}^{i - 1}{proj^{x^{1}}(y)}$$

$$Set\ y^{1} = \frac{\left| \left| y^{1} \right| \right|}{\left| \left| y^{1} \right| \right|}$$

Ora creiamo e normalizziamo $z^{1}$:

$$Set\ z^{1} = z - \sum_{j = 0}^{i - 1}{proj^{x^{1}}(z) + proj^{y^{1}}(z)\ }$$

$$Set\ z^{1} = \frac{\left| \left| z^{1} \right| \right|}{\left| \left| z^{1} \right| \right|}$$

Ora tutti i vettori sono ortogonali e normalizzati, coincidono con gli assi. 

NOTA: x y e z sarebbero w0, w1 e w2 nell'immagine.

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/01 - Vettori/08.png?raw=true" alt="01" width="300" height="300"/><br>

In breve l'ortogonalizzazione è l'operazione che sottrae le porzioni
ricavate dalle proiezioni ortogonali per rendere i vettori ortogonali.







## Ortogonalizzazione con prodotto vettoriale

[Vai alla sezione Iniziale](#Struttura-dei-vettori)

Solo con vettori 3D, dato un set di vettori

v = ($v^{0},\ v^{1},\ v^{2}$)

dove $v^{0}$ è normalizzato, vogliamo un set di vettori **ortonormale**

**w =** $\mathbf{(}w^{0},\ w^{1},\ w^{2})$

$w^{0} = \frac{v^{0}}{\left| \left| w^{0} \right| \right|}$ // cambia la
lunghezza, ma non la direzione.

$$Set\ w^{2} = \frac{w^{0} \times v^{1}}{\left| \left| w^{0} \times v^{1} \right| \right|}$$

$$Set\ w^{1} = w^{2} \times w^{0}$$

Il vettore w2 è creato con il prodotto vettoriale tra w0 e v1, diviso
con la magnitudine del vettore creato. Infine, w1 è dato dal prodotto
vettoriale tra w2 e w0. 

Nota che i vettori sono già normalizzati, poiché hanno la stessa magnitudine di w0.

Differenze da Gram-Schmidt:

- Questo è possibile solo con vettori 3D

- Questo ritorna un vettore, non un valore scalare

- Non viene calcolata la proiezione ortogonale

 In breve, usa Gram-Schmidt quando lavori con più dimensioni, e usa
 questo quando lavori solo con 3D e ti serve un vettore ortogonale.


<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/01 - Vettori/08.png?raw=true" alt="01" width="300" height="300"/><br>










## Punti

[Vai alla sezione Iniziale](#Struttura-dei-vettori)

A differenza dei vettori classici che rappresentano magnitudine e direzione, 

un **vettore di posizione** detto anche **punto** rappresenta una locazione nello spazio.

Utili per dare coordinate inerenti ai vettori presenti nello spazio, punto di inizio, di fine ecc.

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/01 - Vettori/09.png?raw=true" alt="01" width="500" height="300"/><br>

In figura **a** si mostra la distanza ricavata tra un punto **p** e **q**.

In figura **b** si dimostra che **q** e dato dal punto **p** + il vettore sull'ipotenusa **v**.






# Matrici (Da Terminare)

[Vai alla sezione Iniziale](#Struttura-dei-vettori)

## Struttura matrici

Una matrice $m \times n$ è un array rettangolare di numeri di 
$m$ **righe** e $n$ **colonne.** Il prodotto tra il numero di righe e colonne ritorna la dimensione della matrice

(una matrice 3x3 = 9 di dimensione).

L'elemento della matrice è indicato con $M^{ij}$ dove **i** è la riga,
**j** è la colonna.

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/02 - Matrici/01.png?raw=true" alt="01" width="700" height="200"/><br>

La matrice **A** è una matrice 4x4, B è una matrice 3x2, u e v sono
**vettori** rappresentati a matrice. E' possibile fare riferimento alla
singola riga o colonna scrivendola a mo di vettore

Vettori di riga:

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/02 - Matrici/02.png?raw=true" alt="02" width="500" height="200"/><br>


Vettori di colonna:

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/02 - Matrici/03.png?raw=true" alt="03" width="500" height="200"/><br>


Ogni colonna è un asse diverso, e il valore sulla riga appartiene ad un asse specifico.

A11, A21 E A31 sono su x, gli altri sono su Y e Z


## Operazioni su matrici

[Vai alla sezione Iniziale](#Struttura-dei-vettori)

- **SOMMA**

Date due matrici 2x2

$$
A = \begin{bmatrix}
1 & 5 \\
2 & 3
\end{bmatrix} \quad
B = \begin{bmatrix}
6 & 2 \\
5 & -8
\end{bmatrix}
$$

$$
A + B = \begin{bmatrix}
1 + 6 & 5 + 2 \\
2 + 5 & 3 + (-8)
\end{bmatrix}
$$

Si sommano i numeri degli assi corrispondenti.

- **SOTTRAZIONE**

$$
A = \begin{bmatrix}
1 & 5 \\
2 & 3
\end{bmatrix} \quad
B = \begin{bmatrix}
6 & 2 \\
5 & -8
\end{bmatrix}
$$

$$
A - B = \begin{bmatrix}
1 - 6 & 5 - 2 \\
2 - 5 & 3 - (-8)
\end{bmatrix}
$$

NOTA: i segni uguali ritornano sempre un segno positivo, meno per meno è più, quindi 3 - (-8) = 11.

- **MOLTIPLICAZIONE**

Data una matrice e un numero k

$$
A = \begin{bmatrix}
1 & 5 \\
2 & 3
\end{bmatrix} \quad
$$

$$
Ak = \begin{bmatrix}
1k & 5k \\
2k & 3k
\end{bmatrix} \quad
$$

- **PRODOTTO MATRICIALE (Matrice x Matrice)**

Date due matrici A e B, per poter effettuare il prodotto matriciale tra le due:

- Il numero delle colonne di A deve essere uguale al numero di righe di B.

- Le dimensioni delle righe e delle colonne devono combaciare (stesso numero di elementi)

- La moltiplicazione è **riga x colonna**. $A^{i}$ viene moltiplicato per $B^{j}$. Il prodotto scalare viene sommato.
  
  Ciascuna riga di **A** viene moltiplicata per tutte le colonne di **B**.

  Solo dopo aver terminato le colonne di **B** si passa alla riga successiva di **A**

$$
A = \begin{bmatrix}
1 & 5 \\
2 & 3
\end{bmatrix} \quad
B = \begin{bmatrix}
6 & 2 \\
5 & -8
\end{bmatrix}
$$


$$
AB = \begin{bmatrix}
1 • 6 + 5 • 5 & 1 • 2 + 5 • (-8)  \\
2 • 6 + 3 • 5 & 2 • 2 + 3 • (-8) 
\end{bmatrix}
$$


NOTA: Non confonderlo con il prodotto scalare tra matrici!


- **PRODOTTO Vettore x Matrice**

E' la somma delle moltiplicazioni vettore x colonna, ogni elemento del vettore viene moltiplicato per l'elemento in colonna corrispondente.

(il primo elemento nel vettore con il primo elemento della colonna, il secondo elemento del vettore con il secondo elemento della colonna e cosi via.)

$$u = (x,\ y,\ z)$$

$$M = \begin{bmatrix}
a^{1} & b^{1} & c^{1} \\
a^{2} & b^{2} & c^{2} \\
a^{3} & b^{3} & c^{3}
\end{bmatrix}$$

$$uM = \lbrack\left( xa^{1} + ya^{2} + za^{3} \right),\ \left( xb^{1} + yb^{2} + zb^{3} \right),\ (xc^{1} + yc^{2} + zc^{3})\rbrack$$

Genera un nuovo vettore, creando una **combinazione lineare** di
elementi.

- **TRASPOSTA DI UNA MATRICE**

Si invertono le righe con le colonne

$$A = \begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}$$

$$A^{T} = \begin{bmatrix}
1 & 3 \\
2 & 4
\end{bmatrix}$$

Le righe diventano colonne






## Trasformazioni (TODO)
