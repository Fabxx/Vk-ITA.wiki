# Codice setup

Il codice è disponibile [qui](https://github.com/Fabxx/Vk-ITA/tree/main/Vulkan/01%20-%20Setup%20iniziale)

Puoi clonare la repository con `git clone https://github.com/Fabxx/Vk-ITA` sul tuo desktop per poi importare il progetto in visual studio.

Una volta aperto in visual studio, fare tasto destro su `CMakeLists.txt` e cliccare su `Configura App`. Questo scaricherà le dipendenze necessarie
per compilare il progetto.

## Struttura dei file

- `vk_engine.hpp/cpp` :    Classe principale dell'engine. Conterrà le funzioni di rendering.

- `main.cpp` :             Chiama le funzioni vk_engine per iniziare a renderizzare.

- `vk_init.hpp/cpp` :      Funzioni di aiuto per creare le strutture vulkan.

- `vk_images.h/cpp` :      Funzioni di aiuto per le immagini Vulkan.

- `vk_pipelines.h/cpp` :   Contiene astrazioni per le pipeline

- `vk_descriptors.h/cpp` : Contiene astrazioni per i descrittori.

- `vk_loader.h/cpp` :      Contiene la logica per caricare modelli 3D con GLTF.

- `vk_types.h` :           L'intera codebase include questo file, distribuendo tipi usati molto frequentemente come strutture e inclusioni.


NOTA: 

Non è necessario focalizzarsi troppo sul setup iniziale, in quanto questo codice viene usato una sola volta nel progetto, per poi essere riciclato
in altri progetti futuri. Tuttavia, questo capitolo spiegherà come funziona il setup e le parti importanti di codice di esso, spiegando anche il 
comportamento dell'API.


# Oggetti API

[Vai alla sezione Iniziale](#Codice-setup)

Vulkan a differenza di OpenGL non ha uno stato globale, ciò significa che il dispositivo e l'istanza della GPU devono essere inoltrate ad ogni chiamata
dell'API.

NOTA:

Di default nel tutorial non vengono usate le estensioni, ma la libreria `Volk` può aiutare in caso serva in futuro.

## VkInstance

Rappresenta il contesto dell'API Vulkan, puoi scegliere se attivare i validation layers, quale tipo di debugger e  quali estensioni usare.

L'applicazione necessita di una sola Instance, essendo un contesto globale per l'intero progetto.

## VkPhysicalDevice

Dopo aver creato l'istanza, possiamo recuperare le GPU fisiche disponibili nel PC, recuperandone anche le caratteristiche hardware supportate.

Rappresenta un riferimento alla GPU.

## VkDevice

Una volta ottenuta la GPU da usare, possiamo creare il driver che comunica con la GPU, che è rappresentato dal VkDevice.

Il device viene creato con una lista di estensioni che puoi attivare, ma non è consigliato attivarle a meno che non servano, poiché più estensioni 
si attivano più cose deve controllare il driver, rendendolo più lento.

Se hai bisogno di gestire più GPU, puoi utilizzare più VkDevice in una volta. Utile ad esempio per utilizzare delle compute shaders in parallelo.


## Swapchain

E' una catena di immagini da renderizzare e mostrare sullo schermo. Se non hai bisogno di mostrare nulla, puoi effettuare il rendering offline senza
una swapchain.

Una chain è creata in base alla dimensione della finestra, quindi se essa viene ridimensionata, devi ricreare la chain in modo da poter renderizzare
su una risoluzione differente. Ci sono diverse modalità di swapchain tra cui:

- `VK_PRESENT_MODE_IMMEDIATE_KHR`: 

  - la swapchain non è sincronizzata a nulla e accetta l'invio di immagini diretto. Non è consigliato poiché potrebbe causare screen tearing.


- `VK_PRESENT_MODE_FIFO_KHR`: 

  - La chain avrà una coda di immagini da presentare ad ogni intervallo di refresh del monitor. Quando la coda è piena l'applicazione deve attendere
    che essa si svuoti man mano che presenta altre immagini. Questo porta a un `Vsync Forzato`, bloccando gli FPS al refresh rate del monitor.

    Esempio, se hai un monitor a 144Hz, il Vsync genera 144FPS.

- `VK_PRESENT_MODE_FIFO_RELAXED_KHR`:

  - VSync adattivo, se gli FPS dell'app sono più bassi del refresh rate, la chain spinge direttamente le immagini sulla finestra, causando tearing.

- `VK_PRESENT_MODE_MAILBOX_KHR`

  - E' una lista di immagini, mentre un'immagine viene mostrata sullo schermo renderizzi costantemente le altre in lista. 
    Quando è il momento di mostrare l'immagine selezionerà la più recente. E' una tecnica da usare se si vuole applicare il 
    triple-buffering senza VSync forzato.

In applicazioni di rendering intensivo la configurazione MAILBOX è la più efficiente poiché non impone un limite sul frame rate. 
Tuttavia, per applicazioni meno intensive è consigliato usare una delle due modalità FIFO per impostare un limite. Poiché senza 
limite genererebbero troppi FPS, causando un surriscaldamento dei componenti.


Un esempio visivo di come viene costruita e presentata la Swapchain, gentilmente offerta da Élie Michel, il manutentore di WebGPU C++

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/swapchain.gif?raw=true" alt="Swapchain" width="800" height="500"/>





# Esecuzione dei Comandi in Vulkan

[Vai alla sezione Iniziale](#Codice-setup)

<img src="https://github.com/Fabxx/Vulkan-ITA/blob/main/assets/vk Cmds.png?raw=true" alt="Vk CMDs" width="600" height="500"/>


Spiegazione:

- `VkCommandPool` crea uno spazio di memoria vuoto da associare ad un `VkCommandBuffer`

- I comandi Vulkan da eseguire sulla GPU vengono codificati e inseriti nel `VkCommandBuffer`

- Infine, i comandi vengono inoltrati in una coda per poter eseguire i comandi sulla GPU


E' possibile inoltrare lo stesso command buffer più volte, ma solo una volta per thread. Quindi per sfruttare il multithreading, ogni thread
dovrebbe avere almeno un command pool e un command buffer associato.


## VkQueue

Una Queue è una coda d'esecuzione per i comandi sulla GPU. Ogni GPU supporta molteplici Queue che possono essere usate in parallelo per effettuare
comandi in background che non riguardano il rendering principale.

Ci sono diverse `Famiglie` di Queue che indica il tipo di coda e quali comandi supporta.

Esempio con una [GTX 750 Ti](https://vulkan.gpuinfo.org/displayreport.php?id=8859#queuefamilies)

Supporta 2 famiglie di code di cui:

- la prima supporta 16 code in totale, e tutte le operazioni generiche.

- la seconda supporta solo 1 coda e solo per operazioni di trasferimento


Una volta preparato il buffer questo può essere inoltrato alla GPU, questo NON DEVE essere distrutto durante l'esecuzione, `VkFence` ci aiuta in questo
sincronizzando lo stato dei buffer nella GPU con la CPU.






# Sincronizzazione

[Vai alla sezione Iniziale](#Codice-setup)

## VkFence

Usata per la comunicazione tra CPU -> GPU, la funzione `VkQueueSubmit()` accetta un parametro di tipo `VkFence`, se usato possiamo sapere dalla CPU se l'esecuzione dei buffer è in corso o terminata. Nel codice la fence è impostata per ogni struttura che contiene i command buffer.

## VkSemaphore

Usato per sincronizzazioni GPU -> GPU, nello specifico per definire l'ordine di esecuzione delle operazioni sulla GPU. 

Un semaforo si comporta come un collegamento tra le operazioni nelle code. Una operazione deve inviare un segnale al semaforo, l'altra operazione deve attendere su di esso. E' possibile avere più operazioni che attendono sullo stesso semaforo, ma puoi inviare solo un segnale su una operazione.

Se un operazione è in attesa di un semaforo, significa che questa non verrà eseguita fin quando il segnale non cambia.



# Render Loop

[Vai alla sezione Iniziale](#Codice-setup)

Le nostre strutture per il rendering saranno di tipo `double-buffered`, cosi mentre la GPU renderizza il primo frame con i comandi, la CPU può lavorare sul frame successivo. Tuttavia, se la CPU ha terminato l'elaborazione dell'ultimo frame dobbiamo metterla in pausa, fin quando il primo frame non viene eseguito.

Il nostro rendering è sincronizzato con la swapchain e con la richiesta da parte del sistema operativo di disegnare un frame, perché vogliamo disegnare e mostrare su una finestra. Tuttavia, se vogliamo fare rendering per salvarlo in un file per testing o debug senza mostrare nulla, in quel caso potremmo
anche rimuovere o disattivare la swapchain.


## Layout delle Immagini

Le GPU immagazzinano le immagini in diversi formati, a seconda delle necessità all'interno della loro memoria.
Una `Disposizione dell'immagine` è un'astrazione di Vulkan su questi formati. 

Un'immagine che è in sola lettura avrà una disposizione diversa rispetto ad una in scrittura.
Per cambiare la disposizione, vulkan applica delle `barriere di pipeline`, che è sia un modo per sincronizzare i command buffer, 
ma anche effettuare delle `transizioni` sulle disposizioni delle immagini. 

I tipi di transizioni posso cambiare in base all'hardware, ed è necessario usare i validation layers per verificare che le transizioni siano corrette, altrimenti ci ritroveremo con codice che ad esempio funziona su GPU NVIDIA, ma non su AMD, o viceversa.

L'immagine che otteniamo dalla swapchain è in uno `stato invalido`, e per poter effettuare operazioni di scrittura su di essa dobbiamo
modificarne il layout in scrittura, per poi rimetterla in lettura e passarla alla swapchain.

In Vulkan 1.3 utilizziamo il `rendering dinamico`, dove effettuiamo le transizioni manualmente, ma ci risparmia molto lavoro lato pipeline.

Nella versione legacy, dovremmo gestire manualmente il `FrameBuffer` e i `RenderPass`, ma non è questo il caso