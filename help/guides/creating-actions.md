---
title: Creare azioni
description: Genera azioni di Adobe LLM App da un sito Web pubblico, segui l’avanzamento della generazione, rivedi il lavoro generato o scegli la creazione manuale delle azioni.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '1104'
ht-degree: 0%
---

# Creare azioni {#creating-actions}

>[!IMPORTANT]
>
>Le app LLM sono disponibili per tutti i clienti di AEM Sites Cloud Service che desiderano sviluppare e gestire le proprie app. Una volta avviato il conteggio, ogni chiamata all’app verrà conteggiata nelle richieste di contenuto AEM Sites del cliente. Adobe annuncerà il tasso di misurazione e la data di inizio prima che il conteggio abbia effetto.

Le azioni sono le funzionalità offerte dall’app all’interno di una conversazione LLM, ad esempio la ricerca di prodotti, il controllo della disponibilità o la prenotazione di un servizio. L&#39;handler di ogni azione esegue l&#39;operazione e un widget facoltativo presenta il risultato.

Il modo in cui ottieni le azioni dipende da come [hai creato l&#39;app](/help/guides/create-app.md):

- **App Playground:** la piattaforma genera le azioni dal sito Web immesso, le rivede e distribuisce automaticamente l&#39;app in Stage. Passa a [Rivedi le azioni generate](#review-generated-actions) per verificarle o modificarle.
- **App con archivi personalizzati:** scegli come creare azioni dalla pagina dell&#39;app, come descritto di seguito.

**In questa guida:** scopri come generare azioni dal tuo sito Web o crearle autonomamente e come rivedere le azioni generate prima di distribuire e testare l&#39;app.

## Scegli come creare le azioni

Questa scelta si applica alle app con archivi personalizzati. Apri la pagina dell’app.

Per generare o rivedere le azioni, devi disporre dell&#39;autorizzazione per modificare l&#39;app. Se nella pagina dell&#39;app è visualizzato **[!UICONTROL Sola lettura]**, questi controlli non sono disponibili. Vedere [Autorizzazioni per la creazione e la gestione delle app](/help/guides/permissions.md#own-repositories).

Nella sezione **[!UICONTROL Azioni]**, **[!UICONTROL Come desideri che vengano create le azioni?]** offre due opzioni:

| Scelta | Utilizzala quando |
|---|---|
| **[!UICONTROL Genera azioni automaticamente]** | Desideri che la piattaforma analizzi il tuo sito web e generi azioni suggerite, codice del gestore, test e widget. Questo è il punto di partenza consigliato. |
| **[!UICONTROL Io stesso creerò le azioni]** | Desideri definire ogni azione e fornirne l’implementazione autonomamente. |

La creazione dell’app non seleziona nessuna di queste opzioni.

## Generare azioni da un sito Web {#generate-from-website}

1. **[!UICONTROL Genera automaticamente azioni]** in Select.
2. In **[!UICONTROL Il tuo sito Web]**, immetti un sito Web HTTPS pubblico che rappresenti i prodotti, i servizi o le attività dei clienti del tuo marchio. Questo esempio utilizza `https://frescopa.coffee/`.
3. **[!UICONTROL Genera le mie azioni]** in Select.

![Azioni - generazione automatica selezionata con il sito Web pubblico immesso prima dell&#39;avvio](/help/assets/guide-creating-actions/build-choice.png)

Utilizza un sito web che sei autorizzato ad analizzare. Non fornire un sito che esponga informazioni confidenziali o soggette al controllo degli accessi.

Selezionando **[!UICONTROL Genera le mie azioni]** inizia la generazione; l&#39;immissione del solo URL non ne fa parte. Non è necessario ricreare l’app o riaprire la procedura guidata dell’infrastruttura.

### Progresso della generazione

Nella pagina dell&#39;app sono visualizzate **[!UICONTROL azioni generate]**. **[!UICONTROL Vai alle azioni]** o apri **[!UICONTROL Azioni]** dalla navigazione per seguire l&#39;avanzamento.

L’interfaccia utente stima fino a 30 minuti per la generazione. Lascia la pagina e torna in un secondo momento, se necessario.

![Azioni: la generazione è in esecuzione, con un collegamento per seguire l&#39;avanzamento nella pagina Azioni](/help/assets/guide-creating-actions/generating.png)

Durante la generazione, la piattaforma:

1. Analizza il sito web e identifica le attività dei clienti per l’app.
2. Crea i metadati delle azioni consigliati, incluse le descrizioni e i parametri di input.
3. Genera handler e test lato server nell&#39;archivio azioni.
4. Genera widget nell&#39;archivio EDS.
5. Prepara le azioni generate per la revisione.

Mentre la piattaforma analizza il sito Web, nella pagina Azioni vengono visualizzate **[!UICONTROL Informazioni sulle azioni per la conversazione]**. Le azioni suggerite vengono visualizzate quando la piattaforma le rileva; è possibile che il codice e le anteprime dei widget vengano ancora generati. Attendi il termine della generazione prima di rivedere ogni azione.

>[!IMPORTANT]
>
>I gestori generati utilizzano inizialmente dati di esempio rappresentativi. L’analisi del sito web non collega automaticamente l’app alle API di produzione, all’inventario live, ai servizi di pagamento o ai sistemi di prenotazione.

Se la generazione segnala un errore, leggere l&#39;errore visibile e consultare le [istruzioni per la risoluzione dei problemi](/help/reference/troubleshooting.md). Non approvare un&#39;azione semplicemente per ignorare un errore di generazione.

## Esamina le azioni generate {#review-generated-actions}

Esamina ogni azione suggerita prima della distribuzione. Conferma che rappresenta un’attività utile e che il comportamento generato corrisponde a quello che intendi fare con l’app.

![Azioni: le azioni Frescopa generate sono pronte per la revisione e non sono state distribuite](/help/assets/guide-creating-actions/actions-ready-for-review.png)

1. Nella pagina **[!UICONTROL Azioni]**, seleziona **[!UICONTROL Rivedi]** per un&#39;azione pronta.
2. Rivedi la descrizione dell’azione, i parametri di input, le annotazioni, la visibilità e il gestore generato.
3. Rivedi la configurazione del widget e l&#39;anteprima, se l&#39;azione ha un widget.
4. Esamina il codice e i test generati. In un’app Playground, la piattaforma apre le richieste pull; con i tuoi archivi, invia un ramo a ciascun archivio. Scopri cosa è il comportamento di esempio e cosa deve essere sostituito con integrazioni reali.
5. Quando l&#39;azione è pronta, selezionare **[!UICONTROL Contrassegna come revisionato]**.
6. Torna all’elenco delle azioni e ripeti per le azioni rimanenti.

L&#39;editor delle azioni salvate separa **[!UICONTROL Dettagli azione]**, **[!UICONTROL Dettagli widget LLM]**, **[!UICONTROL Informazioni applicazione]** e **[!UICONTROL Estensioni ChatGPT]**. Rivedi le modifiche al widget generato e al gestore nelle rispettive schede.

![Revisione azioni generata: il ramo inviato spiega come viene unito, con le schede dell&#39;editor e Contrassegna come revisionato](/help/assets/guide-creating-actions/generated-action-review.png)

Se selezioni **[!UICONTROL Contrassegna come revisionato]**, le modifiche generate verranno unite se non rimangono bloccanti di unione: le richieste di pull in un&#39;app Playground verranno unite ai tuoi archivi. Se una richiesta di pull aperta blocca la revisione, risolvi il blocco e riprova. Non approvare un’implementazione con errori di generazione del codice o di unione non risolti.

Con i tuoi archivi, il tuo team può anche unire il ramo con il proprio processo, ad esempio una richiesta di pull o unione, prima di selezionare **[!UICONTROL Contrassegna come revisionato]**. Se la piattaforma non è in grado di unire il ramo stesso, ad esempio perché il ramo di destinazione è protetto o il ramo presenta conflitti, la revisione mostra quale ramo unire in quale base. Uniscilo, quindi seleziona di nuovo **[!UICONTROL Contrassegna come revisionato]**.

Dopo aver esaminato tutte le azioni generate, nella pagina Azioni viene visualizzato **[!UICONTROL Tutte le azioni sono state riviste!]**. Per tornare all&#39;app, selezionare **[!UICONTROL Vai alla pagina dell&#39;app]**.

La revisione non è implementazione. Le azioni non sono disponibili tramite il server MCP dell’app finché non distribuisci l’app.

## Creare azioni autonomamente {#manual-actions}

Se preferisci non generare azioni da un sito web:

1. Nella scelta per la creazione di azioni della pagina dell&#39;app, seleziona **[!UICONTROL Le azioni verranno create io stesso]**.
2. Select **[!UICONTROL Creerò le mie azioni]**.
3. Nella pagina Azioni selezionare **[!UICONTROL Crea azione]**.
4. Segui [Crea un&#39;azione da zero](/help/guides/create-action.md) per definire i metadati, implementare un gestore e connettere un widget, se necessario.

L&#39;infrastruttura rimane la stessa. La scelta della creazione manuale non crea codice del gestore o non collega automaticamente i sistemi aziendali.

Aggiungi azioni manuali dopo aver esaminato le azioni generate automaticamente in base alle esigenze.

## Distribuzione e test

Dopo aver esaminato il lavoro generato:

1. [Distribuisci l&#39;app](/help/guides/deploy-your-app.md) in **[!UICONTROL Stage]**.
2. Testarlo in [ChatGPT](/help/guides/test-in-chatgpt.md) o [Claude](/help/guides/test-in-claude.md), utilizzando l&#39;URL del server MCP di staging.
3. I prompt di test che corrispondono a ogni azione e i prompt non correlati che non richiedono tale azione. Controlla sia la risposta testuale che le interazioni widget.

Prima di rendere l&#39;app disponibile ai clienti, [personalizza i gestori](/help/guides/customize-handler.md) per connettere le API e [personalizzare i widget](/help/guides/widgets.md). Esegui il test dell’app in Stage per verificare che funzioni come previsto. Distribuisci in produzione solo dopo il completamento del test.
