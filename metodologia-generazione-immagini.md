**Modello studiato: Stable Diffusion**

Questa ricerca si concentra sull’analisi dei bias generati dalle diverse versioni di Stable Diffusion, uno dei modelli di generazione di immagini più influenti e utilizzati nella comunità open-source. La scelta di questo modello dipende da tre fattori principali: 
* accessibilità
* continuità storica
* rilevanza scientifica
Stable Diffusion è completamente open-source, facile da integrare in workflow sperimentali e supportato da un ampio insieme di strumenti, nodi e interfacce (come ComfyUI). Inoltre, a differenza di molti modelli proprietari, ha avuto una evoluzione pubblica e documentata nel tempo (serie 1.x → 2.x → SDXL), offrendo l’occasione di analizzare come i bias si trasformano attraverso aggiornamenti progressivi, dataset diversi e nuove pipeline di training.
**Contesto scientifico e controversie note**
Stable Diffusion è stato addestrato principalmente su LAION-5B, uno dei più grandi dataset multimodali disponibili. Questo dataset, pur essendo tecnicamente impressionante, è stato oggetto di numerose controversie e critiche accademiche, soprattutto riguardo alla qualità e alla natura dei dati al suo interno. 
LAION B 
https://knowingmachines.org/models-all-the-way


Le principali criticità documentate includono:
**1. Presenza di immagini inappropriate o illegali**
Secondo l'articolo Knowing Machine models-all-the.way LAION essendo un dataset creato tramite srcaping sul web contiene immagini illegali e controverse, in particolare:
pornografia esplicita, immagini sessualizzate di minori (identificate tramite classificatori o hashing, non tramite ispezione manuale),contenuti violenti e in generale materiale sensibile non adatto all’addestramento di modelli destinati all’uso pubblico.
Questi problemi derivano dal fatto che LAION è stato costruito tramite scraping massivo del web, basato solo sulla similarità testuale delle caption. Questo comporta una scarsa supervisione sul contenuto reale delle immagini.
2. Mancanza di consenso sulle immagini biometriche
LAION contiene milioni di fotografie di persone reali, spesso provenienti da social network o siti commerciali, senza consenso esplicito per l’uso in modelli di machine learning.
Ad esempio il sito Exposing AI (https://exposing.ai/) descrive proprio come vari dataset di addestramento sia per la generazione immagini text-to-image sia per il rilevamento facciale, hanno preso immagini senza consenso di milioni di persone. I dataset più conosciuti sono



3. Rappresentazioni squilibrate di etnie, corpi e generi
Studi indipendenti hanno mostrato che il dataset:
sovrarappresenta corpi magri, giovani e caucasici,
sottorappresenta popolazioni del Sud globale,
contiene associazioni stereotipate tra genere e professioni,
amplifica rappresentazioni sessualizzate delle donne.
Questi bias strutturali emergono poi chiaramente nelle immagini generate dai modelli addestrati su questi dati.
Perché è importante analizzare diverse versioni di Stable Diffusion
Una caratteristica cruciale di Stable Diffusion è che le sue versioni successive non usano sempre gli stessi dataset. Ad esempio:
SD 1.x → addestrato extensivamente su LAION-5B
SD 2.x → addestramento più filtrato, ma con regressioni sull’estetica dei volti
SDXL → dataset parzialmente rivisti, migliore capacità composizionale
Queste variazioni rendono possibile uno studio comparativo:
come cambiano i bias del modello quando cambiano i dati e l’architettura?
Questa ricerca intende analizzare:
se i modelli più recenti riducono o amplificano bias presenti nella serie 1.x,
come variano i bias in relazione a genere, etnia e classe sociale,
come parametri come il CFG influenzano la forza degli stereotipi generati.

# Processo
**inizio processo 2/11**
Il processo di generazione delle immagini è stato gestito tramite Comfy UI, un’interfaccia grafica che permette di controllare e autorizzare tutti i passaggi della pipeline di generazione.
Questo software permette inoltre di creare dei cicli automatizzati settando vari valori, così da velocizzare e rendere più flessibile tutto il processo.Inoltre Comfy UI permette di scaricare nodi extra per varie esigenze, come in questo caso per creare dei loop generativi con batch di oltre 50 immagini alla volta.

## Modello utilizzato
Il modello che si intende indagare è Stable Diffusion e in particolare tutte le versioni rilasciate negli anni.



