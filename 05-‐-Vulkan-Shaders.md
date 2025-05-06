# Esecuzione su GPU

Dopo aver discusso del funzionamento del setup, ora possiamo sfruttare esso per disegnare qualcosa sullo schermo.
Per ora non disegneremo della geometria, ma sfrutteremo le `Compute Shaders` per:

- Scrivere dati su un immagine.

- Mostrare l'immagine a schermo.

Questo tipo di shader sono molto comuni quando bisogna calcolare immagini, effettuare catene di post-processing, ray tracing o qualsiasi cosa correlata
a calcoli computazionali.


## VkPipeline

Per eseguire codice sulla GPU, dobbiamo impostare una pipeline. Ci sono due tipi di pipeline:

- Graphics

- Compute

Le compute sono più semplici poiché richiedono solo dati per il codice delle shader e la disposizione per i descrittori usati per gli agganci ai dati.

Le graphics invece, richiedono di impostare diversi stati per tutte le funzioni fisse dell'hardware della GPU definite dal costruttore, come ad esempio:

- la miscelazione dei colori (color blending)

- test di profondità (depth testing)

- formati geometrici.

Useremo questo tipi di pipeline nel prossimo capitolo. Entrambi i tipi di pipeline condividono gli stessi moduli di shader e stesse disposizioni.


## VkShaderModule

un `VkShaderModule` è un file di shader processato. Lo creiamo da un file `SPIR-V` precompilato. Vulkan di base non supporta GLSL, perciò il linguaggio
di shading va compilato in SPIR-V. All'interno dell'SDK Vulkan c'è il `glslangValidator` che effettua questa compilazione.

All'interno del file `CmakeLists.txt` infatti, il programma prende tutti i file delle shader e li compila con flag specifici.

Se devi compilare delle shader devi prima creare uno `Shader target` che compilerà tutti i tuoi file di shading. E' possibile usare anche HLSL, il linguaggio di shading di Microsoft, maggior informazioni [qui](https://docs.vulkan.org/guide/latest/hlsl.html)



## Descriptor Sets

Per passare i dati ad una shader, dobbiamo creare degli agganci (bindings). In vulkan gli oggetti bindings come immagini o buffer richiedono i `Descriptor Sets`, che si comporta come un gestore o un puntatore ad una risorsa come un buffer o un'immagine, mantenendo anche le informazioni come:

- Dimensione del buffer

- tipo del campione del pixel se è per un'immagine.


Un `VkDescriptorSets` è una collezione di questi puntatori che sono legati fra loro. Vulkan NON PERMETTE l'aggancio di singole risorse verso le shader.


Un set è allocato tramite una `VkDescriptorPool`, usando un `VkDescriptorLayout` che descrive la disposizione e il contenuto del set di puntatori (ad esempio 2 immagini)
Una volta creato il set questo può essere aggiornato con `VkUpdateDescriptorSets`, che prende un array di `VkWriteDescriptorSet`. Dopo aver configurato il set, puoi agganciarlo alla pipeline usando `VkBindDescriptorSets` e i suoi dati saranno disponibili nella shader.

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/descriptorSets.png?raw=true" alt="shaders" width="1000" height="500"/>




## Push Constants
[Vai alla sezione Iniziale](#Esecuzione-su-GPU)

Tecnia usata solo in Vulkan, riserva una piccola porzione di memoria che permette l'invio diretto di dati alle shaders. E' veloce ma molto limitato, i vendor delle GPU consigliano di usare questa tecnica per inviare indici di locazioni di memoria alle shader, per permettere ad esse di accedere più in fretta a buffer più grandi.

Le push constants vanno create nel momento in cui si sta registrando il command buffer.


## La compute pipeline

Per costruire una compute pipeline, dobbiamo prima definirne la disposizione per poi agganciarci un modulo shader per il suo codice. Una volta costruita,
possiamo eseguirla chiamando `VkCmdBindPipeline` e poi `VkCmdDispatch`. Quando chiamiamo questa funzione, diamo a Vulkan un numero di gruppi di lavoro per lanciare 3 dimensioni X Y e Z. Nel nostro caso disegneremo un'immagine quindi sfrutteremo 2 dimensioni, eseguendo un solo gruppo di lavoro per pixel nell'immagine.


In questo caso, nella shader abbiamo `layout (local_size_x = 16, local_size_y = 16) in;`, stiamo impostando la dimensione di un gruppo di lavoro.
Per ogni unità di lavoro proveniente dal `VkCmdDispatch` abbiamo 16x16 corsie di esecuzione che scrivono in un pixel di 16x16. Nel codice della shader
possiamo accedere all'indice della corsia attuale con una variaible di tipo:

- `gl_LocalInvocationID`

- `gl_GlobalInvocationID`

- `gl_WorkGroupID`

