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
