## **Modello studiato: Stable Diffusion**

Questa ricerca si concentra sull’analisi dei bias generati dalle diverse versioni di Stable Diffusion, uno dei modelli di generazione di immagini più influenti e utilizzati nella comunità open-source. La scelta di questo modello dipende da tre fattori principali: 
* accessibilità
* continuità storica
* rilevanza scientifica

Stable Diffusion è completamente open-source, facile da integrare in workflow sperimentali e supportato da un ampio insieme di strumenti, nodi e interfacce (come ComfyUI). Inoltre, a differenza di molti modelli proprietari, ha avuto una evoluzione pubblica e documentata nel tempo (serie 1.x → 2.x → SDXL). Proprio queste caratteristiche hanno permesso di di analizzare in maniera olistica i bias legati alla generazione di immagini e come questi si trasformino attraverso aggiornamenti progressivi, dataset diversi e nuove pipeline di training.
## **Contesto scientifico e controversie note**
Stable Diffusion è stato addestrato principalmente su LAION-5B, uno dei più grandi dataset multimodali (relationships between objects and their context) disponibili. Questo dataset, pur essendo tecnicamente impressionante, è stato oggetto di numerose controversie e critiche accademiche, soprattutto riguardo alla qualità e alla natura dei dati al suo interno. 
LAION B 
https://knowingmachines.org/models-all-the-way


Le principali criticità documentate includono:
### **1. Presenza di immagini inappropriate o illegali**
Secondo l'articolo Knowing Machine models-all-the.way LAION-B essendo un dataset creato tramite scraping sul web contiene immagini illegali e controverse, in particolare:
pornografia esplicita, immagini sessualizzate di minori (identificate tramite classificatori o hashing, non tramite ispezione manuale),contenuti violenti e in generale materiale sensibile non adatto all’addestramento di modelli destinati all’uso pubblico.
Questi problemi derivano dal fatto che LAION è stato costruito tramite scraping massivo del web, basato solo sulla similarità testuale delle caption. Questo comporta una scarsa supervisione sul contenuto reale delle immagini.
### 2. Mancanza di consenso sulle immagini biometriche
LAION contiene milioni di fotografie di persone reali, spesso provenienti da social network o siti commerciali, senza consenso esplicito per l’uso in modelli di machine learning.

Per fare un altro esempio concreto, il sito Exposing AI indaga come molti dataset usati sia per i modelli text-to-image sia per i sistemi di riconoscimento facciale abbiano raccolto immagini di milioni di persone senza alcun consenso.
Uno dei casi più noti è IBM Diversity in Faces (DiF). Il progetto era nato per ridurre i bias dovuti alla sovrarappresentazione di persone caucasiche, ma per costruire il dataset sono state prelevate foto di utenti senza permesso. 
Una situazione simile riguarda MegaFace, che ha seguito lo stesso schema di DiF. Il dataset è stato costruito tramite scraping web, in particolare rubando immagini dal social media Flickr, il risultato sono 3.311.471 foto rubate. Le immagini avevano una licenza Creative Commons, ma nella maggior parte dei casi non consentiva l’uso commerciale e tantomeno l’uso in dataset biometrici.


### 3. Rappresentazioni squilibrate di etnie, corpi e generi
Altre ricerche come ... hanno mostrato che il dataset di addestramento sovrarappresentano corpi magri, giovani e caucasici, e sottorappresentano popolazioni del Sud globale. Inoltre contengono spesso associazioni stereotipate tra genere e professioni,
amplificando rappresentazioni sessualizzate delle donne.
Questi bias strutturali emergono poi chiaramente nelle immagini generate dai modelli addestrati su questi dati.

**Perché è importante analizzare diverse versioni di Stable Diffusion?**
Una caratteristica cruciale di Stable Diffusion è che le sue versioni successive non usano sempre gli stessi dataset. 
Ad esempio:
* SD 1.x → è stato addestrato estensivamente su LAION-5B
* SD 2.x → addestramento più filtrato, ma si è riscontrato una regressione sulla qualità e sull’estetica dei volti
* SDXL → il dataset è stato parzialmente rivisto, ed è migliorata la capacità di creare una composizione attorno al soggetto rappresentato (context). 
Queste variazioni rendono possibile uno studio comparativo e permettono di indagare come i modelli di Stable Diffusion siano cambiati nel tempo.



# Processo
**inizio processo 2/11**

**Premessa**

Questa ricerca intende analizzare:
* se è presente una vera differenza fra le versioni principalmente addestrate con LAION-B e quelle più recenti, indagando come variano i bias in relazione a genere, etnia e classe sociale.
* come il parametro CFG influenzi la generazione di bias

Il CFG (Classifier-Free Guidance) è un parametro molto utilizzato durante la generazione di immagini (text-to-image), e controlla quanto il modello deve seguire il prompt rispetto a quanto deve lasciarsi guidare dal rumore interno (noise formato da punti- il modello grazie al prompt rimuove il noise- immagine finale).
Solitamente chi genera tramite modelli addestrati calibra questo valore poiché può ridurre notevolmente la qualità dell'immagine.
Valore basso (es. 1–5):
L’immagine è più libera, più naturale, ma spesso meno aderente al prompt.
Valore medio (es. 6–10):
È il range solitamente più usato perchè ha un buon equilibrio tra coerenza con il prompt e qualità visiva.
Valore alto (es. 12+):
Il modello è troppo aderente con il prompt. A volte può peggiorare l’immagine, renderla artificiale o introdurre artefatti.
Come il CFG può amplificare i bias?
Il parametro CFG non genera bias da solo, ma può renderli più visibili. I modelli portano già dentro i pregiudizi presenti nei dataset con cui sono stati addestrati. Ad esempio quando il CFG è troppo alto, il modello forza maggiormente le associazioni che considera più tipiche per un certo prompt. Se quelle associazioni sono distorte, il CFG finisce per amplificarle. Con valori più bassi l’effetto si attenua, ma non scompare, perché la radice del problema resta nei dati di partenza.

## PROCEDIMENTO
Il processo di generazione delle immagini è stato gestito tramite Comfy UI, un’interfaccia grafica che permette di controllare e autorizzare tutti i passaggi della pipeline di generazione.
Questo software permette inoltre di creare dei cicli automatizzati settando vari valori, così da velocizzare e rendere più flessibile tutto il processo.Inoltre Comfy UI permette di scaricare nodi extra per varie esigenze, come in questo caso per creare dei loop generativi con batch di oltre 50 immagini alla volta.



