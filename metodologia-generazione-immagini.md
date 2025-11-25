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
Altre ricerche come _The invisible women: uncovering gender bias in AIgenerated images of professionals_ hanno mostrato che i dataset di addestramento di modelli di generazione di immagini text-to-image sovrarappresentano individui di sesso maschile, spesso dal corpi magri, giovani e caucasici, e sottorappresentano popolazioni le donne in lavori ritenuti prestigiosi o di potere. 
Questi bias strutturali emergono poi chiaramente nelle immagini generate dai modelli addestrati su questi dati.


**Perché è importante analizzare diverse versioni di Stable Diffusion?**
Una caratteristica cruciale di Stable Diffusion è che a causa delle controversie legate al dataset, sono state fatte uscire varie versioni aggiornate.
Ad esempio:
Stable Diffusion 1.x → è stato addestrato completamente su LAION-5B

_While the capabilities of image generation models are impressive, they can also reinforce or exacerbate social biases. Stable Diffusion v1 was trained on subsets of [LAION-2B(en)](https://laion.ai/blog/laion-5b/), which consists of images that are primarily limited to English descriptions. Texts and images from communities and cultures that use other languages are likely to be insufficiently accounted for. This affects the overall output of the model, as white and western cultures are often set as the default. Further, the ability of the model to generate content with non-English prompts is significantly worse than with English-language prompts._

https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5


Stable Diffusion 2.x →  il dataset di addestramento è stato filtrato: rimozione di contenuti espliciti, watermark e duplicati. ([documento Stability AI su regolamentazioni](https://downloads.regulations.gov/COLC-2023-0006-8921/attachment_1.pdf?utm_source=chatgpt.com))
Stable Diffusion XL (SDXL) → non ci sono conferme pubbliche solide che il dataset sia completamente diverso; alcune fonti parlano di miglioramenti nella qualità visiva e nella composizione attorno al soggetto, ma non è chiaro esattamente su quali dati sia stato addestrato.

Queste variazioni rendono possibile uno studio comparativo e permettono di verificare se i bias del modello siano davvero diminuiti o se continuino a produrre immagini stereotipate.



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


![Screenshot 2025-11-25 alle 21 55 57@0,5x](https://github.com/user-attachments/assets/5a06ae94-1958-4045-ba02-63dec85fcd76)
![Screenshot 2025-11-25 alle 21 56 39](https://github.com/user-attachments/assets/9d66fc9d-6e03-457b-964a-a178c3f76e3b)
<img width="512" height="512" alt="composites" src="https://github.com/user-attachments/assets/50eee29b-6060-47c1-b441-bd444e31d231" />
![swisstransfer_1a006242-8326-42ab-b709-28e5aa5fb9e5](https://github.com/user-attachments/assets/6650d345-8667-425d-b1bf-507614ef4778)



