# 01 - Vettori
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






[Vai alla sezione "01 - Vettori"](#Struttura-dei-vettori)


## Operazioni sui vettori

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

**u** = ($u^{x},\ u^{y},\ u^{z}$) applichiamo il **Teorema di Pitagora**

**\|\|u\|\|** = ![](media/image1.png){width="0.9957622484689413in"
height="0.39166666666666666in"}

Nota che qualsiasi risultato proveniente dal teorema è sempre sotto
radice quadrata. Quindi il valore di \|\|u\|\| è **√x** dove x è il
risultato.

- **NORMALIZZAZIONE VETTORE SINGOLO**

un vettore **u** è normalizzato solo se la sua magnitudine è **1**

dato un vettore **u** = {$u^{x},\ u^{y},\ u^{z}$} e averne ricavato la
magnitudine, la normalizzazione di esso è:

**\|\|û\|\|** = $\frac{\left| |u| \right|}{\left| |u| \right|}$

Dividiamo la lunghezza del vettore per sé stesso, ritornando un vettore
normalizzato.

- **PRODOTTO SCALARE (dot product)**

Dati due vettori **u** = {$u^{x},\ u^{y},\ u^{z}$} e **v** =
{$v^{x},\ v^{y},\ v^{z}$}

**u • v** = $(u^{x}\ v^{x})\  + \ (u^{y}\ v^{y})\  + \ (u^{z}\ v^{z})$

E la **somma delle moltiplicazioni** tra i componenti. Genera un solo
numero.

- **PRODOTTO VETTORIALE (cross product)**

Solo per vettori 3D, dati due vettori u = ($u^{x},\ u^{y},\ u^{z}$) e v
= ($v^{x},\ v^{y},\ v^{z}$)

**u x v** =
(${(u}^{x}v^{y} - u^{y}v^{x}),\ \ {(u}^{y}v^{z} - u^{z}v^{y}),\ \ (u^{x}v^{z} - u^{z}v^{x}))$

Spiegazione:

Moltiplichiamo i componenti dei due vettori su due assi diversi, il
risultato viene sottratto alla stessa moltiplicazione ma invertita sugli
assi.

Questo genera un nuovo vettore 3D **w** ortogonale sia su V che su U.

![](media/image2.png){width="1.8705971128608925in"
height="2.1265452755905514in"}

Utile per avere un terzo asse con tre coordinate.

NOTA: L'operazione NON è **commutativa.**

**u x v** è diverso da **v x u**

Per controllare se il nuovo vettore è ortogonale, effettuiamo il
prodotto scalare tra w e u e w con v, se il risultato con entrambi è 0
allora è ortogonale.

- **PSEUDO PRODOTTO VETTORIALE 2D (cross product)**

Dato un vettore 2D u = ($u^{x},\ u^{y})$


[Vai alla sezione "01 - Vettori"](#Struttura-dei-vettori)

[Vai alla sezione "Operazioni sui vettori"](#Operazioni-sui-vettori)

