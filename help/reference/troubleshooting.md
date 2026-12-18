---
title: Risoluzione dei problemi relativi alle app Adobe LLM
description: Risolvere i problemi comuni relativi a infrastruttura, generazione di azioni, gestore, widget, distribuzione, autenticazione e connessione alla piattaforma LLM.
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '1847'
ht-degree: 0%
---

# Risoluzione di problemi {#troubleshooting}

>[!IMPORTANT]
>
>Le app LLM sono disponibili per tutti i clienti di AEM Sites Cloud Service che desiderano sviluppare e gestire le proprie app. Una volta avviato il conteggio, ogni chiamata all’app verrà conteggiata nelle richieste di contenuto AEM Sites del cliente. Adobe annuncerà il tasso di misurazione e la data di inizio prima che il conteggio abbia effetto.

Inizia con il sintomo osservabile. Durante la risoluzione dei problemi, non condividere credenziali, token, URL MCP privati o risultati sensibili del gestore.

## Creazione di app e generazione di azioni

| Sintomo | Cosa provare |
|---------|-------------|
| Configurazione dell’app Playground non riuscita | Leggi l&#39;errore in **[!UICONTROL L&#39;installazione non è stata completata]**, quindi seleziona **[!UICONTROL Riprova]**. Se la pagina non riesce a controllare l&#39;avanzamento, selezionare **[!UICONTROL Controlla di nuovo]**; l&#39;installazione continua in background. Se **[!UICONTROL L&#39;app non è stata distribuita nello stage]** viene visualizzata, esaminare le azioni e distribuire l&#39;app manualmente. Vedi [Creare un&#39;app Playground](/help/guides/create-app.md#playground-setup) |
| Nessun programma AEM disponibile | Chiedi all’amministratore l’accesso al programma. Se il caricamento non è riuscito, selezionare **Riprova a caricare i programmi** |
| Nessun ambiente AEM è idoneo o non è possibile crearlo nell’ambiente selezionato | Per l&#39;ambiente di authoring o pubblicazione è necessario disporre del ruolo Sviluppatore, dell&#39;accesso App Builder attivo e dell&#39;appartenenza in **Utenti** nel profilo Amministratori AEM. Vedi [Autorizzazioni per creare e gestire le app](/help/guides/permissions.md#own-repositories) |
| L&#39;app mostra **[!UICONTROL Sola lettura]** oppure i pulsanti non sono disponibili | Select **[!UICONTROL Sola lettura]** per visualizzare l&#39;accesso mancante, quindi richiederlo all&#39;amministratore. Se **[!UICONTROL non è stato possibile controllare l&#39;accesso.]** viene invece visualizzato aggiorna la pagina. Vedi [App di sola lettura](/help/guides/permissions.md#read-only) |
| Una modifica o una distribuzione non riesce e genera un errore di autorizzazione | Ogni modifica apportata a un’app con i tuoi archivi richiede lo stesso accesso. Ricarica la pagina. Se nell&#39;app è visualizzato **[!UICONTROL Sola lettura]**, selezionala per visualizzare l&#39;accesso mancante, quindi chiedilo all&#39;amministratore. Vedi [Autorizzazioni per creare e gestire le app](/help/guides/permissions.md#own-repositories) |
| **[!UICONTROL Viene visualizzato il collegamento dell&#39;app a un ambiente AEM]** | L&#39;app è stata creata prima che le app fossero collegate a un ambiente, in modo che nessuno possa modificarla. Select, l&#39;ambiente e il programma, se l&#39;app non contiene alcun elemento, quindi selezionare **[!UICONTROL Collega app]**. Vedi [Collega un&#39;app esistente](/help/guides/permissions.md#link-existing-app) |
| La convalida dell’archivio richiede l’accesso al ruolo Sviluppatore o Amministratori AEM | Chiedi all&#39;amministratore l&#39;accesso elencato, quindi seleziona di nuovo **Convalida archivio**. Vedi [Autorizzazioni per creare e gestire le app](/help/guides/permissions.md#own-repositories) |
| I nuovi archivi non vengono visualizzati | Aggiungere il repository al programma Cloud Manager come repository privato e attendere che il relativo stato sia **Pronto**, quindi riaprire l&#39;elenco dei repository. Gli archivi in hosting da Adobe in Cloud Manager non sono supportati |
| Nessun sito Edge Delivery Services collegato | Un archivio di widget che non si trova su GitHub deve essere collegato a un sito EDS in Cloud Manager con Bring Your Own Git. Collegalo, quindi seleziona di nuovo **Convalida archivio**. Vedi [Porta il tuo Git](https://www.aem.live/developer/byo-git) |
| Convalida dell&#39;archivio azioni o widget non riuscita | Utilizza un progetto esistente compatibile o un archivio vuoto. Usa archivi separati per azioni e widget, quindi seleziona di nuovo **Convalida archivio** |
| Configurazione del sito AEM o convalida dell’accesso non riuscita (archivio widget GitHub) | Segui [Configurare l&#39;accesso al sito AEM](/help/guides/create-app.md#aem-site-access). Per una nuova installazione di Sincronizzazione codice, completa la procedura guidata della pagina di conferma. Mantenere l&#39;installazione per un sito esistente e richiedere all&#39;amministratore del sito di concedere l&#39;accesso all&#39;account Adobe `admin` tramite l&#39;amministratore utenti di AEM. Verificare che la sincronizzazione codice copra l&#39;archivio widget, quindi selezionare **Convalida installazione AEM** |
| È richiesto l&#39;accesso in scrittura DA | Chiedi a un amministratore dell’organizzazione DA di concedere all’account Adobe utilizzato nelle app LLM l’accesso in scrittura a tutto il contenuto del sito. Segui [Concedi l&#39;accesso in scrittura ad DA](/help/guides/create-app.md#da-write-access), accedi con tale account, quindi seleziona **Convalida installazione di AEM**. I ruoli del sito AEM non concedono autorizzazioni DA |
| Impossibile verificare l’accesso ad AEM o DA | Riprovare a **convalidare l&#39;installazione di AEM** per verificare un errore temporaneo. Se invece il messaggio segnala un rifiuto di accesso, correggi le autorizzazioni di AEM o DA seguendo le istruzioni precedenti prima di riprovare |
| La creazione di un’app con i tuoi archivi non ha generato azioni | La creazione dell’app comporta solo la configurazione degli archivi. Nella pagina dell&#39;app, seleziona **[!UICONTROL Genera automaticamente azioni]**, immetti **[!UICONTROL Il tuo sito Web]** e seleziona **[!UICONTROL Genera le mie azioni]**. Consulta [Creare azioni](/help/guides/creating-actions.md). Le app Playground generano azioni automaticamente |
| Le azioni sono ancora in fase di generazione | L’interfaccia utente stima fino a 30 minuti per la generazione. Seguire l&#39;avanzamento nella pagina Azioni oppure uscire dalla pagina e tornare in un secondo momento |
| Generazione delle azioni segnala un errore | Verifica che il sito web sia pubblico tramite HTTPS e che l’accesso all’archivio sia ancora valido per i tuoi archivi. Se il problema persiste, contatta il team delle app LLM con il messaggio di errore visibile |

## Azioni e gestori

| Sintomo | Cosa provare |
|---------|-------------|
| Azione non richiamata | Abilita il plug-in o il connettore dell’app nella conversazione. Conferma **Esposizione al modello di intelligenza artificiale** nelle impostazioni delle azioni e l&#39;opzione **Visibilità** dell&#39;azione nella pagina dell&#39;app è attivata. Migliorare la descrizione e ridistribuire le modifiche ai metadati |
| Risposta vuota o di errore | Esegui `npm test`, quindi chiama il gestore con MCP Inspector o `curl`. Vedi [Sviluppo e test del gestore locale](/help/reference/development.md) |
| Il gestore funziona localmente, ma non dopo la distribuzione | Controllare l&#39;ultimo commit inviato, confermare la configurazione di runtime e verificare che l&#39;identificatore del codice azione corrisponda a `actions/<code-identifier>/index.js` |
| L&#39;azione generata non può essere contrassegnata come rivista | Generazione del gestore e del widget di conferma completata. Controlla le richieste pull o i rami generati per i conflitti di unione, ricarica l&#39;azione e seleziona **Contrassegna come revisionato** di nuovo. Con i tuoi archivi, se la revisione ti chiede di unire un ramo autonomamente, uniscilo prima con il processo usuale |

## Widget

| Sintomo | Cosa provare |
|---------|-------------|
| Widget non eseguito rendering | Verifica l’URL dello script, l’URL del widget, HTTPS, la pubblicazione EDS, i domini CSP e le intestazioni CORS |
| Il widget esegue il rendering ma non mostra dati | Chiamare il gestore con MCP Inspector e confrontare la relativa forma `structuredContent` con i campi letti da `bridge.toolResult` |
| Il widget funziona in anteprima diretta ma non nella piattaforma LLM | L’anteprima diretta potrebbe utilizzare dati di esempio. Verifica il risultato del gestore distribuito e verifica che l’origine EDS sia consentita da CORS e CSP |
| La richiesta del browser è bloccata | Aggiungi solo l’origine richiesta al campo CSP corretto e ridistribuisci |
| L’editor intestazioni HTTP non può salvare la configurazione | Utilizza il [Servizio di configurazione AEM](https://aem.live/docs/config-service-setup) o chiedi all&#39;amministratore EDS di inizializzare la configurazione delle intestazioni del sito |

Non registrare valori `bridge.toolResult` completi quando possono contenere dati personali o sensibili.

## Estensioni ChatGPT

Per informazioni sugli errori mancanti relativi a punti di ingresso, visualizzatori di file, URL di icone non validi, impostazioni di visualizzazione o menzioni del compositore, vedere [Risoluzione dei problemi relativi alle estensioni ChatGPT](/help/guides/chatgpt-extensions.md#troubleshooting). Controlla il supporto client prima di modificare l’app: una connessione funzionante non significa che ogni estensione sia supportata in quel client.

## Distribuzione

| Sintomo | Cosa provare |
|---------|-------------|
| Distribuzione non riuscita durante **la preparazione** | Verifica che l’archivio del gestore sia collegato e che l’accesso a Adobe Developer Console sia ancora valido |
| Distribuzione non riuscita durante **Build app** | Eseguire `npm install`, `npm test` e `npm run build` localmente. Correggi gli errori di dipendenza, sintassi o test e invia le modifiche |
| La distribuzione riesce ma mancano le modifiche | Conferma che il commit previsto è stato inviato e ridistribuito nello stesso ambiente |
| L&#39;azione rimane **Non distribuita** | Ripeti la distribuzione dopo aver esaminato l’azione o averne modificato i metadati |

## Autenticazione {#authentication}

Applicabile quando **[!UICONTROL Abilita autenticazione]** è attivo. Consulta [Autenticazione degli utenti finali con il tuo provider di identità](/help/guides/authentication.md).

| Sintomo | Cosa provare |
|---------|-------------|
| Le azioni rimangono pubbliche dopo il salvataggio delle impostazioni | Distribuisci nuovamente l’app in tale ambiente. Le modifiche di autenticazione hanno effetto alla prossima distribuzione |
| Le impostazioni non vengono visualizzate correttamente dopo il passaggio a un altro ambiente | Conferma che il selettore **[!UICONTROL Workspace]** mostri l&#39;ambiente desiderato. **[!UICONTROL Stage]** e **[!UICONTROL Produzione]** sono configurati in modo indipendente |
| L’accesso non si avvia | Conferma di aver distribuito l&#39;app dopo l&#39;abilitazione dell&#39;autenticazione e che l&#39;azione utilizzi **[!UICONTROL Obbligatorio]**. Un&#39;azione **[!UICONTROL Facoltativa]** richiede l&#39;accesso solo quando il relativo gestore richiede l&#39;accesso |
| La piattaforma invia l’utente alla pagina di accesso errata | Verifica che **[!UICONTROL Emittente]** corrisponda esattamente all&#39;URL dell&#39;emittente del provider di identità e che sia raggiungibile tramite HTTPS pubblico |
| L’accesso ha esito positivo ma ogni chiamata viene ancora rifiutata | Conferma che il provider di identità emetta token il cui pubblico è l’URL del server MCP dell’app per tale ambiente e che il token è un JWT firmato con un algoritmo asimmetrico. Vedi [Requisiti del token](/help/reference/authentication-reference.md#token-requirements) |
| Il provider di identità non riceve mai traffico | Gli endpoint di individuazione, autorizzazione e token del provider devono essere raggiungibili tramite HTTPS pubblico. Verifica la presenza di un firewall, un WAF o un elenco Consentiti IP di fronte a esso: l’app può essere raggiungibile mentre il provider non lo è |
| Il provider di identità rifiuta di emettere un token per il pubblico richiesto | Alcuni provider rilasciano solo token per una risorsa registrata con loro. Conferma che l’URL del server MCP dell’app sia registrato come identificatore di risorsa nel provider di identità. |
| All&#39;accesso non è richiesto un ambito appena aggiunto | Le piattaforme LLM memorizzano nella cache i metadati pubblicati dell’app per alcuni minuti. Attendi, quindi riprova l’accesso |
| All&#39;utente viene richiesto di accedere nuovamente per un ambito | L’azione richiede un ambito che il token non contiene. Aggiungi l’ambito alla sovvenzione del client nel provider di identità o rimuovilo dall’azione |
| L&#39;utente riceve ripetute richieste di accesso | Un gestore che restituisce `extra.challengeAuth()` per ogni chiamata senza controllare nuovamente le richieste di identità del chiamante dopo l&#39;autenticazione. Richiedi autenticazione solo quando manca l’identità necessaria per l’azione |
| L&#39;accesso viene rifiutato prima che l&#39;utente raggiunga il provider di identità | L’URI di reindirizzamento inviato dalla piattaforma LLM non è registrato nel server di autorizzazione. Alcune piattaforme ne rilasciano una diversa per ciascun connettore, pertanto registra il valore mostrato nella schermata di configurazione del connettore |
| Il salvataggio è bloccato con un messaggio di ambito non supportato | Aggiungi l&#39;ambito a **[!UICONTROL Ambiti supportati]** o rimuovilo dall&#39;azione che lo richiede |
| Un&#39;azione pubblica richiede ancora l&#39;accesso in [!DNL Claude] | Verifica che il connettore utilizzi **[!UICONTROL Accedi quando necessario]**, non **[!UICONTROL Accedi ora]**. Per un’app implementata meno recente, aggiorna il runtime e ridistribuiscila. Un’app mista nel runtime corrente lascia le azioni pubbliche richiamabili in modo anonimo |
| Un&#39;azione **[!UICONTROL Facoltativa]** restituisce il testo di accesso ma non la richiesta di accesso Claude | `extra.challengeAuth()` è una richiesta di verifica del risultato dello strumento ChatGPT. Per un gate di accesso portatile, utilizza un&#39;azione **[!UICONTROL Obbligatorio]** in modo che il runtime restituisca la sfida HTTP prevista da Claude |
| L&#39;app richiede l&#39;accesso anche se ogni azione è **[!UICONTROL Nessuna]** | Disattivare **[!UICONTROL Abilita autenticazione]** e distribuire. Quando è attiva, l’app annuncia un server di autorizzazione anche quando non viene inviata alcuna azione |

Non incollare token di accesso, set di attestazioni o segreti client del provider di identità in una richiesta di supporto.

## Plug-in ChatGPT

| Sintomo | Cosa provare |
|---------|-------------|
| Il plug-in non viene visualizzato | Apri [chatgpt.com/plugins](https://chatgpt.com/plugins), verifica che l&#39;account o l&#39;area di lavoro consenta i server MCP personalizzati e installa o connetti il plug-in risultante |
| Creazione del plug-in non riuscita | Copia nuovamente l&#39;URL completo del server MCP HTTPS da **Verifica l&#39;app** e scegli il metodo di autenticazione corrispondente all&#39;app. Usa **Nessuna autenticazione** solo per un&#39;app pubblica, non come soluzione alternativa per OAuth non riuscito |
| Il plug-in si connette ma non può richiamare azioni | Conferma che il plug-in sia allegato alla chat, che le azioni siano esposte al modello e che sia distribuita la versione più recente |
| Il plug-in utilizza l’ambiente errato | Modifica o ricrea il plug-in con l’URL del server MCP di stage o produzione previsto |
| Il plug-in mostra ancora i metadati dell’azione obsoleti | Distribuisci le modifiche, seleziona **Aggiorna** nella connessione ChatGPT, quindi avvia una nuova conversazione |

Se il problema persiste, registra il nome dell’app, l’ambiente, il passaggio non riuscito, l’ora e il messaggio di errore visibile prima di contattare il team delle app LLM. Non includere segreti o dati sensibili dei clienti.
