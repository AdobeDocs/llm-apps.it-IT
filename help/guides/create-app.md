---
title: Creare l’app
description: Crea un’app Adobe LLM in Ambiente playground dal tuo sito web o con i tuoi archivi aggiunti a Cloud Manager.
source-git-commit: 62aaf04d1baea91a6df4cf052a05831007a739e0
workflow-type: tm+mt
source-wordcount: '2546'
ht-degree: 1%
---

# Creare l’app {#create-first-app}

>[!IMPORTANT]
>
>Le app LLM sono disponibili per tutti i clienti di AEM Sites Cloud Service che desiderano sviluppare e gestire le proprie app. Una volta avviato il conteggio, ogni chiamata all’app verrà conteggiata nelle richieste di contenuto AEM Sites del cliente. Adobe annuncerà il tasso di misurazione e la data di inizio prima che il conteggio abbia effetto.

Un’app LLM necessita di due archivi, uno per i suoi gestori di azioni e uno per i suoi widget, oltre ai servizi che li eseguono. Come spiegato nella [panoramica](/help/overview/overview.md#key-concepts), un gestore **azioni** esegue un&#39;attività, ad esempio la ricerca di prodotti, mentre un **widget** presenta il risultato come un&#39;esperienza interattiva nella conversazione. [!DNL Adobe I/O Runtime] esegue i gestori distribuiti e [!DNL Edge Delivery Services] fornisce i widget.

**In questa guida:** scopri come scegliere tra Playground e i tuoi archivi e come creare l&#39;app con ogni opzione. Prova l&#39;app Playground oppure continua con [Crea azioni](/help/guides/creating-actions.md) per un&#39;app con i tuoi archivi.

## Scegli come creare l’app {#choose-option}

Apri [App Adobe LLM](https://experience.adobe.com/llm-apps). La pagina di benvenuto offre due modi per creare un’app:

![Pagina di benvenuto — Crea un&#39;app LLM e prova in Playground; i contorni rossi indicano entrambe le opzioni](/help/assets/guide-infrastructure/create-options.png)

| | **[!UICONTROL Prova in Playground]** | **[!UICONTROL Crea app LLM]** |
|---|---|---|
| Utilizzala per | Esplora l’esperienza in pochi minuti con un’app pronta per il test creata dal tuo sito web. | Crea un’app negli archivi che possiedi. |
| Fornisci | Un nome di app, l’URL del tuo sito web, un programma e un ambiente AEM e un’area dati. | Due archivi aggiunti a [!DNL Cloud Manager], un nome app, un ambiente AEM e un&#39;area dati. Sono inoltre necessarie [autorizzazioni in tale ambiente](/help/guides/permissions.md#own-repositories). |
| Archivi | Adobe li crea e li ospita su [!DNL GitHub]. Puoi invitare i collaboratori a lavorare con loro. | Archivi, in data [!DNL GitHub], [!DNL GitHub Enterprise], [!DNL GitLab], [!DNL Bitbucket] o [!DNL Azure DevOps]. |
| Azioni | Adobe analizza il sito web, genera le azioni, le esamina e distribuisce automaticamente l’app in Stage, di solito in 30-40 minuti. | Puoi avviare la generazione dell’azione dalla pagina dell’app, oppure creare autonomamente le azioni, quindi rivederle e distribuirle. |

L’interfaccia utente descrive Playground come un ambiente sandbox: il sito web di produzione, le applicazioni e le configurazioni esistenti non vengono modificate. Lo spostamento di un’app Playground nei tuoi archivi non è ancora disponibile. Vedi [Sposta nei tuoi archivi](#move-to-your-own-repositories).

## Crea un’app playground {#playground}

1. Nella pagina di benvenuto, seleziona **[!UICONTROL Prova in Playground]**. Puoi anche selezionare **[!UICONTROL Crea un&#39;app Playground]** dal menu accanto a **La tua app** nella pagina di un&#39;app con i tuoi archivi.
1. Immettere il nome dell&#39;app **[!UICONTROL LLM]**. Utilizza un nome che identifichi il brand o l&#39;esperienza, ad esempio *Frescopa Coffee*.
1. Immetti l&#39;**[!UICONTROL URL sito Web]** di un sito Web pubblico che rappresenta i prodotti, i servizi o le attività dei clienti del tuo marchio, ad esempio `https://frescopa.coffee/`. La piattaforma analizza questo sito web per generare le azioni dell’app. Utilizza un sito web che sei autorizzato ad analizzare.
1. In **[!UICONTROL Chi può gestire questa app?]**, seleziona il **[!UICONTROL programma AEM]** e il **[!UICONTROL ambiente AEM]** a cui appartiene l&#39;app. Il programma e l’ambiente AEM non vengono modificati.
1. In **[!UICONTROL Area dati Approfondimenti applicazione]**, scegliere **[!UICONTROL Stati Uniti]** o **[!UICONTROL Europa (UE)]**.
1. Selezionare **[!UICONTROL Crea app]**.

![Creare l&#39;app LLM - Dettagli dell&#39;app Playground con il nome dell&#39;app, l&#39;URL del sito Web, un programma AEM selezionato, l&#39;ambiente AEM (nomi mascherati) e l&#39;area dati; i segni di struttura rossi Chi può gestire l&#39;app?](/help/assets/guide-infrastructure/playground-app-details.png)

>[!IMPORTANT]
>
>Una volta creata l’app, non è possibile modificare l’area dati Programma AEM, Ambiente AEM e Approfondimenti applicazione. L&#39;area determina dove vengono memorizzati i dati di Application Insights dell&#39;app.

Per uscire senza creare l&#39;app, selezionare **[!UICONTROL Annulla]**, quindi **[!UICONTROL Elimina]**.

### Attendi che Playground sia pronto {#playground-setup}

La pagina dell&#39;app mostra **[!UICONTROL Configurazione del parco giochi]** con la fase corrente, dalla configurazione dell&#39;area di lavoro alla creazione delle azioni fino alla creazione dell&#39;ambiente di test. La configurazione in genere richiede 30-40 minuti. È possibile lasciare la pagina; la configurazione continua in background.

Durante la configurazione, la piattaforma:

1. Crea gli archivi dell&#39;app e connette il sito widget.
1. Analizza il sito web e identifica le attività dei clienti per l’app.
1. Genera le azioni: metadati, gestori con test e widget.
1. Esamina le azioni generate e distribuisce l&#39;app in Stage.

Se l&#39;installazione non riesce, leggere il messaggio in **[!UICONTROL L&#39;installazione non è stata completata]** e selezionare **[!UICONTROL Riprova]**. Se la pagina non è in grado di controllare l&#39;avanzamento, l&#39;installazione continua in background. Selezionare **[!UICONTROL Controlla di nuovo]**. Se nella pagina è visualizzato **[!UICONTROL L&#39;app non è stata distribuita in Stage]**, [rivedere le azioni](/help/guides/creating-actions.md#review-generated-actions) e [distribuire l&#39;app](/help/guides/deploy-your-app.md).

>[!IMPORTANT]
>
>I gestori generati utilizzano dati di esempio rappresentativi provenienti dal tuo sito web. Playground non collega l’app alle API di produzione, all’inventario live, ai servizi di pagamento o ai sistemi di prenotazione.

### Utilizzare Playground {#use-the-playground}

Al termine dell&#39;installazione, nella pagina dell&#39;app viene visualizzato **Il percorso per l&#39;avvio** e **Come utilizzare l&#39;area di riproduzione**:

![Pagina dell&#39;app Playground: il percorso di avvio, il collegamento dell&#39;ambiente di test, le azioni generate con le anteprime dei widget e la distribuzione; i profili rossi contrassegnano l&#39;URL di copia, le azioni di gestione e la distribuzione](/help/assets/guide-infrastructure/playground-home.png)

1. **Verifica l&#39;app e condividi il collegamento con i tuoi colleghi.** Seleziona **[!UICONTROL Copia URL]** per copiare il collegamento **[!UICONTROL Ambiente di test]**, l&#39;URL del server MCP di staging dell&#39;app. Utilizzalo per testare l&#39;app in [ChatGPT](/help/guides/test-in-chatgpt.md) o [Claude](/help/guides/test-in-claude.md) e condividerla con il tuo team. Seleziona **[!UICONTROL Consulta le linee guida]** per informazioni sui test.
1. **Controlla le azioni e i widget creati per te.** Ogni scheda mostra un’azione e un’anteprima del relativo widget. Seleziona **[!UICONTROL Gestisci azioni]** per aprire le azioni, modificarle o aggiungerne di nuove. Vedi [Verifica le azioni generate](/help/guides/creating-actions.md#review-generated-actions).
1. **Personalizza l&#39;app e implementa le modifiche.** Modificare la regola business nell&#39;archivio del gestore o nell&#39;interfaccia utente nell&#39;archivio widget, quindi selezionare **[!UICONTROL Distribuisci]**. Guida alla personalizzazione di Select **&#x200B;**. Vedi [Personalizzare un gestore generato](/help/guides/customize-handler.md) e [Personalizzare un widget generato](/help/guides/widgets.md).

### Utilizzare gli archivi Playground {#playground-repository-access}

Adobe ospita gli archivi dell&#39;app Playground su [!DNL GitHub]. Per lavorare con loro, apri le **[!UICONTROL Impostazioni]** dell&#39;app, quindi **[!UICONTROL Generali]**. In **[!UICONTROL Accesso archivio]**:

1. Immetti un nome utente **[!UICONTROL GitHub]**. I collaboratori non devono appartenere alla tua organizzazione.
1. In **[!UICONTROL Accesso]**, selezionare **[!UICONTROL Può modificare]** o **[!UICONTROL Può visualizzare]**.
1. **[!UICONTROL Invita]** Select.

![Impostazioni app: sezione dell&#39;archivio con nomi di repository mascherati e accesso all&#39;archivio con i controlli GitHub username, Access e Invite descritti](/help/assets/guide-infrastructure/playground-repository-access.png)

Ogni invito consente di accedere a entrambi gli archivi. Un’app può avere fino a 10 collaboratori. Nella sezione **[!UICONTROL Archivio]** riportata sopra sono elencati gli archivi, che non possono essere modificati dopo la creazione dell&#39;app.

### Sposta nei tuoi archivi {#move-to-your-own-repositories}

**Il percorso per il lancio** continua con **Esegui migrazione**, **Invia alle piattaforme** e **Pubblica**. La migrazione di un’app Playground ai tuoi archivi non è ancora disponibile. Per passare agli archivi di tua proprietà, [crea un&#39;app con i tuoi archivi](#your-own-repositories); la piattaforma genera ancora le sue azioni dal tuo sito Web. Puoi anche contattare il supporto AEM per ricevere assistenza nello spostamento dell’app.

## Creare un’app con i propri archivi {#your-own-repositories}

Nella pagina iniziale, selezionare **[!UICONTROL Crea app LLM]**. Puoi anche selezionare **[!UICONTROL Crea una nuova app]** dal menu accanto a **La tua app** sulla pagina di un&#39;app con i tuoi archivi. La procedura guidata **[!UICONTROL Crea app LLM]** prevede tre passaggi:

**Impostazione dell&#39;infrastruttura di azioni → Impostazione dell&#39;infrastruttura Widget → Dettagli app.**

[!DNL LLM Apps] raggiunge gli archivi tramite [!DNL Cloud Manager], utilizzando il tuo account Adobe. Non installare un&#39;app [!DNL GitHub].

### Prima di iniziare {#own-repositories-prerequisites}

- Autorizzazioni per la gestione delle app nell&#39;ambiente AEM a cui l&#39;app apparterrà: accesso al programma [!DNL Cloud Manager], ruolo **Sviluppatore**, diritto [!DNL App Builder] e appartenenza **Amministratori AEM** all&#39;ambiente. Consulta [Autorizzazioni per creare e gestire le app](/help/guides/permissions.md).
- Due archivi nello stesso programma [!DNL Cloud Manager], uno per i gestori di azioni e uno per i widget. Gli archivi vuoti vanno bene, incluso un archivio che contiene solo il README il suo host Git creato.
- Entrambi gli archivi [aggiunti a Cloud Manager](https://experienceleague.adobe.com/it/docs/experience-manager-cloud-manager/content/managing-code/external-repositories) come archivi privati, con proprietà convalidata e stato **Pronto**. [!DNL Cloud Manager] deve essere in grado di scrivervi; un token di accesso di sola lettura non è sufficiente.

Vengono elencati solo gli archivi che ospiti personalmente. Gli archivi ospitati da Adobe in [!DNL Cloud Manager] non sono supportati.

#### L&#39;archivio dei widget è un sito Edge Delivery Services {#widget-repository-is-an-eds-site}

I widget vengono gestiti da un sito [!DNL Edge Delivery Services] (EDS) e l&#39;archivio dei widget contiene il codice di tale sito. Assicurati che l&#39;archivio dei widget appartenga a un sito EDS o farà. Esistono due modi per impostarne uno:

- **Qualsiasi provider Git, con Porta il tuo Git.** Crea il sito EDS in [!DNL Cloud Manager] e collegalo al tuo archivio con **Porta il tuo Git**. [!DNL Cloud Manager] sincronizza quindi il codice del repository con il sito. Eseguire questa operazione prima di avviare la procedura guidata. Vedi [Porta il tuo Git](https://www.aem.live/developer/byo-git).
- **Un archivio [!DNL GitHub], con AEM Code Sync.** Configurare autonomamente il sito EDS, come nell&#39;[esercitazione di Edge Delivery Services](https://www.aem.live/developer/tutorial). La procedura guidata ti guida attraverso l’installazione di AEM Code Sync e il controllo dell’accesso dopo la convalida dell’archivio.

Il passaggio del widget rileva quale caso si applica. Consulta [Configurare l&#39;infrastruttura del widget](#set-up-the-widget-infrastructure).

>[!TIP]
>
>Anche se la società dispone già di un sito EDS, creare un sito EDS separato per i widget [!DNL LLM Apps].

>[!NOTE]
>
>Per un archivio vuoto, la convalida scrive i file di progetto iniziali. Scegliere gli archivi destinati all&#39;app prima di selezionare **[!UICONTROL Convalida archivio]**.

### Configurare l’infrastruttura delle azioni

Il repository delle azioni contiene i gestori e i test lato server eseguiti quando una piattaforma LLM richiama un&#39;azione.

1. In **[!UICONTROL Programma Cloud Manager]**, selezionare il programma che contiene l&#39;archivio azioni.
2. In **[!UICONTROL repository Cloud Manager]**, selezionare il repository delle azioni. Se manca, aggiungerlo in [!DNL Cloud Manager] con **[!UICONTROL Vai a Cloud Manager]**, quindi aggiorna l&#39;elenco.
3. Selezionare **[!UICONTROL Convalida repository]**. La convalida inizializza un archivio vuoto con il modulo di avvio delle app Adobe LLM. Un archivio esistente deve contenere un progetto di azioni compatibile.
4. Quando viene visualizzato **[!UICONTROL Archivio convalidato]**, selezionare **[!UICONTROL Passaggio successivo]**.

![Configurazione dell&#39;infrastruttura di azioni: programma Cloud Manager e repository selezionati, con repository convalidato](/help/assets/guide-infrastructure/action-repository.png)

La piattaforma invia il codice dell’azione generata a un ramo di questo archivio. Selezionando **[!UICONTROL Contrassegna come revisionato]** il ramo viene unito. Consulta [Creare azioni](/help/guides/creating-actions.md).

### Configurare l’infrastruttura dei widget {#set-up-the-widget-infrastructure}

I widget sono risposte visive facoltative collegate alle azioni, ad esempio schede di prodotto o moduli di prenotazione. Edge Delivery Services (EDS) li fornisce da un sito che utilizza l’archivio dei widget.

1. In **[!UICONTROL Origine widget]**, selezionare **[!UICONTROL Seleziona manualmente l&#39;archivio widget]**.

   ![Configurazione infrastruttura widget - Origine widget con selezione manuale archivio widget](/help/assets/guide-infrastructure/widget-source.png)

2. Il **[!UICONTROL programma Cloud Manager]** è il programma dell&#39;archivio azioni e non può essere modificato.
3. In **[!UICONTROL Archivio Edge Delivery Services]**, selezionare l&#39;archivio widget. Non selezionare l’archivio delle azioni.
4. Selezionare **[!UICONTROL Convalida repository]**. La convalida inizializza un archivio vuoto con la boilerplate di AEM. Un repository esistente deve essere un progetto EDS compatibile.

Ciò che accade dopo dipende da dove è ospitato l’archivio dei widget.

#### Archivio widget su un altro provider (porta il tuo Git) {#widget-repository-byog}

Per un repository in [!DNL GitLab], [!DNL Bitbucket], [!DNL Azure DevOps] o [!DNL GitHub Enterprise], la convalida trova il sito EDS che [!DNL Cloud Manager] collega al repository. La procedura guidata mostra il sito in **[!UICONTROL sito Edge Delivery Services]**.

![Configurazione infrastruttura widget - Archivio widget convalidato e sito Edge Delivery Services in cui Cloud Manager lo sincronizza](/help/assets/guide-infrastructure/widget-repository.png)

[!DNL Cloud Manager] sincronizza il codice dell&#39;archivio in tale sito, quindi non è necessario AEM Code Sync. Select **[!UICONTROL Passaggio successivo]**.

Se viene segnalato che nessun sito è collegato, collegare l&#39;archivio a un sito EDS in [!DNL Cloud Manager] con **Porta il tuo Git**, quindi eseguire di nuovo la convalida. Vedi [Porta il tuo Git](https://www.aem.live/developer/byo-git).

#### Archivio widget su GitHub {#widget-repository-github}

Un archivio [!DNL GitHub] utilizza AEM Code Sync per pubblicare il proprio codice. Dopo la convalida, la procedura guidata mostra **[!UICONTROL Installa AEM Code Sync]**. Utilizzare lo stesso account Adobe per [!DNL LLM Apps], l&#39;accesso al sito AEM e l&#39;accesso in scrittura DA.

##### Configurare l’accesso al sito AEM {#aem-site-access}

**Nuova installazione:** Select **[!UICONTROL Installa AEM Code Sync]** e concedi l&#39;accesso all&#39;archivio widget. Completare la procedura guidata di configurazione nella pagina di conferma dell&#39;installazione per aggiungere se stessi come amministratore del sito.

**Sito EDS esistente:** Mantenere l&#39;installazione di AEM Code Sync e confermare che copre l&#39;archivio widget selezionato. Chiedere a un amministratore del sito esistente di aprire Amministratore utenti di AEM all&#39;indirizzo `https://tools.aem.live/tools/user-admin/index.html/?org=<org>&site=<site>` e aggiungere l&#39;account Adobe con il ruolo `admin`. Non è necessario reinstallare Sincronizzazione codice.

Sostituisci `<org>` e `<site>` con i tuoi nomi di organizzazione e sito AEM. L&#39;amministratore del sito può confermare questi valori.

##### Concedere l’accesso in scrittura a DA {#da-write-access}

Per i siti nuovi ed esistenti, chiedere a un amministratore dell&#39;organizzazione DA di:

1. Apri la configurazione DA in `https://da.live/config#/<org>/`, sostituendo `<org>` con l&#39;organizzazione DA che memorizza il contenuto del sito.
2. Apri il foglio **autorizzazioni**. Se non esiste, selezionare **[!UICONTROL Aggiungi foglio]**, denominarlo `permissions` e aggiungere le intestazioni di colonna **percorso**, **gruppi** e **azioni**. Puoi anche aggiungere una colonna **commenti** per descrivere ogni regola.
3. Aggiungi una riga per consentire al tuo account Adobe l&#39;accesso in scrittura a tutto il contenuto del sito: usa il percorso del contenuto del sito in **percorso**, l&#39;e-mail del tuo account Adobe in **gruppi** e `write` in **azioni**. Salva la configurazione.

   ![Foglio delle autorizzazioni DA che mostra gli account di esempio nella colonna dei gruppi e l&#39;accesso in scrittura nella colonna delle azioni](/help/assets/guide-infrastructure/da-write-permissions.png)

   La schermata utilizza account fittizi. Sostituisci `widget-author@example.com` con l&#39;e-mail del tuo account Adobe e utilizza il percorso del contenuto del tuo sito invece dell&#39;esempio `/ + **` a livello di organizzazione. La riga `CONFIG` è destinata agli amministratori di configurazione; non è necessario modificarla per concedere l&#39;accesso al contenuto.

I ruoli del sito AEM non concedono l’accesso in scrittura da. Non è necessario l’accesso in scrittura a livello di organizzazione.

Per informazioni dettagliate sulla configurazione delle autorizzazioni DA, vedere [Autorizzazioni e sicurezza](https://www.aem.live/docs/ew/administering/permissions).

##### Convalidare la configurazione di AEM {#validate-aem-setup}

1. Torna a [!DNL LLM Apps] e seleziona **[!UICONTROL Convalida installazione di AEM]**.
2. Quando viene visualizzata la **[!UICONTROL Configurazione di AEM verificata]**, selezionare **[!UICONTROL Passaggio successivo]**.

Se la convalida non riesce, segui il messaggio per controllare [l&#39;accesso al sito AEM](#aem-site-access) o [l&#39;accesso in scrittura DA](#da-write-access), quindi riconvalida.

>[!NOTE]
>
>La procedura guidata contrassegna **[!UICONTROL Utilizza Cloud Manager Edge Delivery Services]** come **[!UICONTROL Disponibile a breve]** e non consente la selezione. Utilizza l’opzione widget-repository manuale.

## Immetti i dettagli dell&#39;app {#app-details}

L&#39;ultimo passaggio della procedura guidata è **[!UICONTROL Dettagli app]**.

1. Immettere il nome dell&#39;app **[!UICONTROL LLM]**. Utilizza un nome che identifichi il brand o l&#39;esperienza, ad esempio *Frescopa Coffee*.
2. In **[!UICONTROL Chi può gestire questa app?]**, il **[!UICONTROL programma AEM]** è il programma del tuo archivio azioni. Non può essere modificato qui.
3. In **[!UICONTROL Ambiente AEM]**, seleziona l&#39;ambiente a cui appartiene l&#39;app. L&#39;app eredita le relative autorizzazioni da questo ambiente: gli utenti possono gestire l&#39;app se sono elencati in **[!UICONTROL Utenti]** nel profilo **Amministratori AEM** per l&#39;ambiente di creazione o pubblicazione, nonché avere il ruolo **Sviluppatore** e l&#39;accesso [!DNL App Builder] nell&#39;organizzazione. Vengono elencati solo gli ambienti in cui questi requisiti sono soddisfatti. Consulta [Autorizzazioni per creare e gestire le app](/help/guides/permissions.md).
4. In **[!UICONTROL Area dati Approfondimenti applicazione]**, scegliere **[!UICONTROL Stati Uniti]** o **[!UICONTROL Europa (UE)]**.
5. Selezionare **[!UICONTROL Crea app]**.

>[!IMPORTANT]
>
>Una volta creata l’app, non è possibile modificare l’area dati Programma AEM, Ambiente AEM e Approfondimenti applicazione. L&#39;area determina dove vengono memorizzati i dati di Application Insights dell&#39;app.

Il collegamento dell’app non modifica nulla nel programma o nell’ambiente AEM.

Se non è disponibile alcun programma AEM, chiedi all’amministratore di accedervi. Se il caricamento dei programmi non riesce, selezionare **[!UICONTROL Riprova a caricare i programmi]**. Se nessun ambiente è idoneo, richiedere agli amministratori l&#39;accesso mancante descritto in [Autorizzazioni per la creazione e la gestione delle app](/help/guides/permissions.md#own-repositories).

La procedura guidata apre la pagina dell’app dopo la creazione. La creazione dell&#39;app **not** avvia la generazione di azioni; la avvia dalla pagina dell&#39;app.

Per controllare gli archivi in un secondo momento, apri le **[!UICONTROL impostazioni]** dell&#39;app. La sezione **[!UICONTROL Archivio]** mostra il programma e il nome di ogni repository e, per un archivio widget che utilizza Bring Your Own Git, il relativo sito EDS e l&#39;origine. Gli archivi non possono essere modificati dopo la creazione dell’app.

![Impostazioni app - Sezione archivio con repository boilerplate e Edge Delivery Services, inclusi il sito e l&#39;origine collegati](/help/assets/guide-infrastructure/settings-repositories.png)

Le app create in precedenza con l&#39;app [!DNL GitHub] di Adobe LLM continuano a funzionare con gli archivi esistenti.

## Passaggi successivi

- **App Playground:** [testala](#use-the-playground) con il collegamento di prova, quindi [personalizza i gestori](/help/guides/customize-handler.md) e [widget](/help/guides/widgets.md).
- **App con archivi personali:** continua con [Crea azioni](/help/guides/creating-actions.md) per analizzare un sito Web o creare azioni.

Per informazioni sulla relazione tra i metadati delle azioni, i gestori, i widget e il server MCP distribuito, vedere [Connessione tra app](/help/guides/app-architecture.md).
