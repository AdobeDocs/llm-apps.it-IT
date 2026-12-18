---
source-git-commit: 7f5f2947430cd0ae50fe18d827b1fbd7a0efaa84
workflow-type: tm+mt
source-wordcount: '2517'
ht-degree: 2%
---
# Manifesto della schermata

Acquisire questi stati con l&#39;automazione del browser utilizzando
[screenshot.md](screenshots.md). Select i punti di controllo relativi all’articolo;
questo manifesto non autorizza la creazione, la generazione, l&#39;approvazione o
distribuzione.

Le clip non elaborate rimangono in `docs-captures/<run-id>/`. Pubblica solo visivamente recensito,
PNG bonificati in `help/assets/`. Mantenere stabili i nomi dei file sottostanti quando
aggiornamento delle immagini.

## Creare l’app

Articolo: `/help/guides/create-app.md`

Directory di output: `help/assets/guide-infrastructure/`

| Nome file | Stato e contesto utile | Testo alternativo suggerito |
|---|---|---|
| `create-options.png` | Intestazione pagina di benvenuto con **Crea app LLM** e **Prova in Playground** e relative didascalie; messaggio di saluto mascherato; callout su entrambi i pulsanti | Pagina di benvenuto - Crea un’app LLM e prova in Playground |
| `playground-app-details.png` | Finestra di dialogo **Dettagli app**: nome dello staffaggio, sito Web pubblico, programma AEM e ambiente AEM selezionati (valori mascherati) e nota del manager; callout su **Chi può gestire l&#39;app?**. Elimina in seguito | Creare l’app LLM - Dettagli dell’app Playground con il programma e l’ambiente AEM |
| `playground-home.png` | Pagina dell’app Playground dopo la configurazione: il percorso per il lancio, l’ambiente di test, le schede delle azioni generate, la distribuzione. URL dell’ambiente di test mascherato; callout su Copia URL, azioni di gestione, distribuzione | Pagina dell’app Playground: collegamento di test, azioni generate e Implementa |
| `playground-repository-access.png` | Impostazioni > Generale: Accesso all’archivio (nomi mascherati) e all’archivio con la riga di invito delineata; nessun invito inviato | Impostazioni app - Accesso all’archivio |
| `action-repository.png` | Programma e repository di Cloud Manager selezionati, **Archivio convalidato** (intestazione della procedura guidata ritagliata) | Configurazione dell’infrastruttura di azione: programma Cloud Manager e archivio selezionati |
| `widget-source.png` | Origine widget con **archivio widget Select manualmente** (EDS Cloud Manager contrassegnato come In arrivo; intestazione della procedura guidata ritagliata) | Configurazione infrastruttura widget - Origine widget |
| `widget-repository.png` | Archivio widget non GitHub convalidato, **sito Edge Delivery Services** nota | Configurazione infrastruttura widget - Archivio widget convalidato e relativo sito EDS collegato |
| `settings-repositories.png` | Impostazioni > Archivio con le schede dell’archivio Cloud Manager e il sito collegato | Impostazioni app - Sezione archivio |

Ultima acquisizione di `playground-app-details.png`: 2026-12-18, interfaccia utente locale (`main` a 9c1ccb1) all&#39;interno di Stage Unified
Conchiglia, valori di staffaggio di Affrespa in una procedura guidata non salvata che è stata eliminata. Utilizzato anche da
`/help/guides/permissions.md`. Non ancora verificato in produzione. Il controllo **Controlla sito Web** è stato rimosso
dall’interfaccia utente (b3c3251) e non è più documentato.

Ultima acquisizione di `create-options.png`, `playground-home.png` e
`playground-repository-access.png`: 2026-11-26, interfaccia utente locale (`main` in cd2e7ba) all&#39;interno di Stage Unified
Shell (`experience-stage.adobe.com`), app di fissaggio Frescopa Playground. Non ancora verificato in produzione.
Non acquisito: la pagina di avanzamento della configurazione di Playground (richiede la creazione di un’app) e il repository personalizzato
**Dettagli app** passaggio (richiede la convalida dell&#39;archivio).

Acquisizioni precedenti, con la vecchia intestazione della procedura guidata in quattro passaggi ritagliata da `action-repository.png` e
`widget-source.png` il 26 novembre 2026:
13/11/2026, Stage
(`experience-stage.adobe.com/llm-apps`), azioni GitLab e archivi di widget con Porta il tuo
Proprio Git. I valori di programma, archivio, sito e origine sono nascosti; i contorni rossi sono callout.
Non acquisito: il percorso del widget GitHub (Installa sincronizzazione codice AEM, Convalida configurazione AEM). Non ancora
verificato in Produzione.

Escludi dettagli account, ID organizzazione, nomi di programmi reali, archivio
identificatori e ID delle app. Utilizzare campi vuoti o un nome di staffaggio neutro dove
possibile. La convalida dell’archivio può inizializzare il codice, quindi ottieni l’approvazione prima
acquisizione di un risultato di convalida.

## Creare azioni e rivedere il lavoro generato

Articolo: `/help/guides/creating-actions.md`

Directory di output: `help/assets/guide-creating-actions/`

| Nome file | Stato e contesto utile | Testo alternativo suggerito |
|---|---|---|
| `build-choice.png` | Azioni di compilazione selezionate automaticamente, è stato inserito un sito Web pubblico e un controllo di avvio stabile, se incluso | Azioni: scegli la generazione automatica e immetti un sito web pubblico |
| `generating.png` | Esecuzione della generazione, stima del tempo e azioni Vai a | Azioni: la generazione è in esecuzione |
| `actions-ready-for-review.png` | Fissare i nomi delle azioni, i badge di revisione e i controlli di revisione | Azioni: le azioni generate sono pronte per la revisione e non distribuite |
| `generated-action-review.png` | Dettagli azione, Dettagli widget LLM, Approfondimenti applicazione, Estensioni ChatGPT, l&#39;avviso **Branch inviato** (archivi propri) e Contrassegna come revisionato. Ultima acquisizione: 2026-11-13, Stage, app GitLab; nome app mascherato | Revisione azioni generata: ramo inviato e contrassegna come revisionato |

Mascherare l’archivio privato e richiamare i collegamenti delle richieste. Ritaglia i dati personali generati o
i dettagli di contatto quando l’articolo necessita solo dello stato di revisione. Non selezionare
**Contrassegna come revisionato** senza approvazione.

Acquisisci lo stato revisionato di tutte le azioni solo quando l’approvazione è nell’ambito e il
lo stato esiste veramente. Non approvare il lavoro generato per soddisfare uno screenshot
elenco di controllo.

## Creare un’azione da zero

Articolo: `/help/guides/create-action.md`

Directory di output: `help/assets/guide-create-action/`

| Nome file | Stato e contesto utile | Testo alternativo suggerito |
|---|---|---|
| `action-basic-info.png` | Dettagli azione: Cerca prodotti, il relativo identificatore di codice, la descrizione e i parametri `category` e `query` | Creare una nuova azione - Dettagli dell’azione con informazioni sull’azione e parametri di input |
| `action-llm-settings.png` | Impostazioni LLM espanse: sola lettura, idempotente, annotazioni open-world, testi di stato, visibilità | Crea nuova azione - Impostazioni LLM |
| `action-analytics-user-intent.png` | Application Insights: raccogli le intenzioni dell’utente e le istruzioni predefinite | Crea nuova azione - Approfondimenti applicazione |
| `widget-metadata.png` | Dettagli del widget LLM: blocco Edge Delivery Services, dominio del widget di esempio, descrizione del widget e URL del modello | Crea nuova azione - Dettagli widget LLM |
| `widget-csp.png` | Gli URL dei modelli e gli elenchi dei domini di configurazione CSP | Crea nuova azione - Configurazione CSP |

Ultima acquisizione: 2026-11-13, Stage, dopo il refactoring della finestra di dialogo (stesse schede dell’editor azioni:
Dettagli azione, Dettagli widget LLM, Approfondimenti applicazione, Estensioni ChatGPT; Autorizzazioni,
Preferisce il bordo e la sezione Parametri file viene rimossa). Solo valori di esempio; la finestra di dialogo
è stato annullato senza salvare. I contorni rossi sono callout.

## Autenticazione

Articolo: `/help/guides/authentication.md`

Directory di output: `help/assets/guide-authentication/`

| Nome file | Stato e contesto utile | Testo alternativo suggerito |
|---|---|---|
| `auth-core-settings.png` | Fase, autenticazione abilitata, `https://auth.example.com`, `catalog:read`, `profile:read` e impostazioni avanzate | Autenticazione: abilita l’autenticazione e completa le impostazioni principali |
| `auth-per-action.png` | Azioni di staffaggio che mostrano Nessuno, Obbligatorio, Facoltativo e un ambito assegnato | Autenticazione: scegli una modalità di autenticazione e gli ambiti per ogni azione |

Usa le impostazioni non salvate e poi eliminale. Verificare che l&#39;autenticazione salvata
rimane invariato. Il passaggio dell’identificatore di risorsa riutilizza
`help/assets/guide-onboarding-agent/app-mcp-url.png`.

Se l’interfaccia utente mostra un avviso in conflitto con il runtime o il
comportamento della piattaforma, documenta la discrepanza. È appropriato un ritaglio di sola tabella
quando si insegnano le modalità, ma non nascondere un avviso rilevante senza spiegarlo.

## Variabili app

Articolo: `/help/guides/app-variables.md`

Directory di output: `help/assets/guide-app-variables/`

Utilizza `GREETING_PREFIX` con `Good day` come valore di esempio e `Howdy` come
valore di sostituzione. Non acquisire mai un valore di configurazione reale.

| Nome file | Stato e contesto utile | Testo alternativo suggerito |
|---|---|---|
| `variables-empty.png` | Area di lavoro di staging vuota, selettore Workspace e Aggiungi | Variabili e segreti - Area di lavoro di staging vuota |
| `add-variable-dialog.png` | Variabile GREETING_PREFIX non salvata e avviso di supporto segreto corrente | Aggiungi variabile o segreto - immetti GREETING_PREFIX e Good day |
| `variable-added.png` | Variabile di staffaggio approvata con controlli di nome, tipo, valore, marca temporale e riga | Variabili e segreti - GREETING_PREFIX nell’area di lavoro dello stage |
| `update-variable-dialog.png` | Valore corrente Giorno buono e nuovo valore non salvato | Aggiornamento di GREETING_PREFIX - cambia il giorno lavorativo in Howdy |
| `delete-variable-dialog.png` | Finestra di dialogo di conferma senza conferma dell’eliminazione | Elimina GREETING_PREFIX: controlla la conferma dell’eliminazione |

L’apertura di una finestra di dialogo non autorizza il salvataggio o l’eliminazione. Riutilizzare un elemento esistente sicuro
variabile di staffaggio o richiesta prima di crearne una. Mantieni un&#39;immagine precedente solo dopo
verifica che i campi e i controlli corrispondano ancora all’interfaccia utente corrente.

## Estensioni ChatGPT

Articolo: `/help/guides/chatgpt-extensions.md`

Directory di output: `help/assets/guide-chatgpt-extensions/`

Schermate di entrypoint globali e di thread, impostazioni di visualizzazione e menzione del compositore
le schermate di configurazione sono state fornite il 10/11/2026 e sono pubblicate come
registrati di seguito. Altri punti di controllo rimangono pianificati, non risorse esistenti. Do not
aggiungi i collegamenti alle immagini dell&#39;articolo fino a quando le clip reali non sono state bonificate e visualizzate
rivisto.

| Nome file | Stato e contesto utile | Testo alternativo suggerito |
|---|---|---|
| `extensions-tab.png` | Azione salvata e supportata da widget con le estensioni ChatGPT selezionate | Estensioni ChatGPT: punti di ingresso, modalità di visualizzazione e menzioni del compositore |
| `global-thread-entrypoints.png` | Globale e Thread selezionati insieme per il widget Home, con File deselezionato | Estensioni ChatGPT: globali e thread selezionati per l’azione Home |
| `global-entrypoint-menu.png` | Punto di ingresso principale nel menu di navigazione del client | Menu di navigazione di ChatGPT che mostra il punto di ingresso globale della Home |
| `global-entrypoint-open.png` | Finestra client completa con la pagina Home a schermo intero aperta e barra di navigazione visibile | Dashboard principale aperto dal punto di ingresso globale |
| `thread-entrypoint-menu.png` | Menu Conversazione con plug-in espanso | Menu Conversazione: scegli il punto di ingresso del thread predefinito |
| `thread-entrypoint-open.png` | Dashboard principale accanto a una conversazione | Dashboard principale aperta accanto a una conversazione ChatGPT |
| `file-entrypoint.png` | Punto di ingresso file non salvato con estensione csv | File entrypoint - Offri un visualizzatore personalizzato per i file CSV |
| `entrypoint-icon.png` | URL icona opzionale non salvato condiviso dai punti di ingresso selezionati dell’azione | Icona Entrypoint: imposta un&#39;icona di azione condivisa opzionale |
| `display-settings.png` | Modalità di visualizzazione delle risorse supportate (in linea, a schermo intero) e **Visualizzazione iniziale** secondo i valori predefiniti dell&#39;host; callout su entrambi. Ultima acquisizione 2026-12-18 da una finestra di dialogo **Crea nuova azione** non salvata (interfaccia utente locale `main` in 9c1ccb1, Stage Unified Shell), annullata in seguito | Modalità di visualizzazione: modalità supportate e visualizzazione iniziale per impostazione predefinita |
| `composer-mentions.png` | Ricerca Indica un&#39;azione di solo testo con l&#39;opzione di menzione attivata | Riferimenti di ricerca - Riferimenti compositore abilitati |
| `composer-mentions-query.png` | Dettagli dell’azione Cerca menzioni con un input di query String facoltativo | Riferimenti ricerca - Input stringa opzionale denominato query |
| `composer-mentions-conflict.png` | Attivazione/disattivazione della menzione e dell’avvertenza per la denominazione del provider esistente | Il Compositore fa riferimento a menzioni non disponibili perché Search Mentions è già il provider |

Utilizzare uno staffaggio di catalogo approvato e non sensibile. Conferma il salvataggio automatico dei moduli
prima di immettere i valori di esempio, ignorare le modifiche non salvate in seguito. Non salvare,
approva le azioni generate o distribuiscili solo per completare questo elenco di controllo.
I risultati di terze parti richiedono l’accesso autenticato a un client compatibile. File
entrypoints richiedono desktop; il browser Lavoro non è classico ChatGPT.

### Aggiornamento della documentazione di Entrypoint, 2026-11-05

- Source: `llm-apps-ui` componenti locali correnti e convalida dell&#39;input, non una
Procedura dettagliata dell’interfaccia utente di produzione.
- I controlli ad azione rapida sono stati rimossi. Utilizzo di file, thread e globali
caselle di controllo che supportano più selezioni per un widget. L’URL dell’icona è un
impostazione facoltativa a livello di azione condivisa da entrypoints.
- Se si seleziona File, viene aggiunto un input Oggetto facoltativo denominato `file` quando assente.
Se si combina File con Global o Thread, l&#39;input deve rimanere facoltativo.
- L’ispezione del browser è stata bloccata perché entrambi i profili del browser di automazione erano
già in uso. Non sono state acquisite nuove schermate.

### Testo bozza di provenienza, 2026-11-03

- Ambiente Source: implementazione locale UI/API/runtime/SDK, non completata
Procedura dettagliata sull’editor delle azioni di produzione.
- API di estensione confermate con verifica del pacchetto pubblicato in fase di esecuzione 1.3.0 e
SDK 0.2.1. Si tratta delle versioni di base documentate, non di un&#39;attestazione che ogni
Questa funzione è stata introdotta esattamente in queste versioni.
- La specifica dell’estensione pubblica di OpenAI è stata verificata per verificare la presenza di restrizioni della piattaforma.
- L&#39;accesso di produzione è riuscito in un browser separato controllato dall&#39;agente. Nessuna app
Le impostazioni sono state salvate, non è stato selezionato alcuno staffaggio né è stata avviata alcuna distribuzione.
- L’utente ha rinviato le schermate. Non sono state acquisite o sostituite nuove immagini.
Etichette di controllo di produzione esatte e comportamento dell’host end-to-end richiedono ancora un
procedura dettagliata live prima della pubblicazione.

## Distribuzione e test

Articolo: `/help/guides/deploy-your-app.md`

| Directory di output | Nome file | Stato e contesto utile |
|---|---|---|
| `help/assets/guide-onboarding-agent/` | `deploy-stage.png` | Fase dell’ambiente di destinazione e controllo Distribuzione, prima dell’avvio |
| `help/assets/guide-onboarding-agent/` | `app-mcp-url.png` | Test corrente: verifica della scheda dell’app, delle etichette dell’ambiente e copia URL; maschera ogni URL di runtime |
| `help/assets/guide-deploy/` | `deployment-history.png` | Colonne di ambiente, stato e data di distribuzione senza identificatori di app |

Se consentito, utilizza una distribuzione esistente di sola lettura per la scheda di test e la cronologia.
Non avviare una distribuzione per ottenere tali stati, a meno che l&#39;utente non lo approvi.
Acquisire le finestre di dialogo di distribuzione in esecuzione o riuscite solo quando lo stato è entrambi
pertinente e autorizzato.

Per `/help/guides/test-in-chatgpt.md`, il conservato
`help/assets/guide-onboarding-agent/chatgpt-generated-app.png` illustra un prodotto
risposta. Non verifica l’interfaccia utente di configurazione corrente. Nuova configurazione di ChatGPT o Claude
le schermate richiedono l&#39;accesso autenticato corrente; in caso contrario, utilizza il fornitore ufficiale
e omettere le immagini non verificate.

## Configurazione di Analytics

Articolo: `/help/guides/analytics-setup.md`

Directory di output: `help/assets/guide-analytics/`

| Nome file | Stato e contesto utile | Testo alternativo suggerito |
|---|---|---|
| `analytics-settings.png` | Impostazioni app, scheda Analytics, Abilita Analytics su, ID Datastream vuoto, Requisiti espansi, Salvataggio delle modifiche disabilitato | Impostazioni app, scheda Analytics: abilitazione di Analytics attivata, campo ID stream di dati vuoto ed elenco esteso dei requisiti |
| `datastream-analytics-service.png` | Raccolta dati, Aggiungi servizio, Adobe Analytics abilitato con un ID suite di rapporti fittizio | Aggiungi servizio: Adobe Analytics abilitato con un ID suite di rapporti di esempio |
| `datastream-platform-service.png` | Raccolta dati, servizio Adobe Experience Platform con solo il set di dati evento selezionato | Servizio Adobe Experience Platform: il set di dati dell’evento selezionato e le altre opzioni cancellate |
| `datastream-services.png` | Dettagli dello stream di dati con entrambi i servizi abilitati, un ID dello stream di dati fittizio e lo schema di mappatura | Dettagli dello stream di dati: entrambi i servizi sono abilitati, con l’ID dello stream di dati di esempio e lo schema di mappatura |

Non acquisire mai un ID dello stream di dati reale. Non selezionare **Salva modifiche**: dopo un salvataggio,
solo un amministratore può modificare lo stream di dati. Mostra Experience Platform, Adobe Analytics,
e Customer Journey Analytics solo dove viene visualizzata un&#39;impostazione specifica per
App LLM; collegamento ad Experience League per tutto il resto. Sostituisci organizzazione
nomi, ID suite di rapporti, ID stream di dati, ID set di dati, e-mail e nomi personali
con i seguenti valori fittizi: `example-org`, `demo.<suffix>` suite di rapporti,
`00000000-0000-0000-0000-000000000000`, `0000…0001`, `user@example.com` e
`Example User`.

## Preparazione per l’invio

Articolo: `/help/guides/prepare-submission.md`

Directory di output: `help/assets/guide-submission/`

| Nome file | Stato e contesto utile | Testo alternativo suggerito |
|---|---|---|
| `submission-card.png` | Pagina app dopo un’implementazione di produzione, Prepara per la scheda di invio con Configura | Preparazione per l’invio: lo stato di preparazione della produzione e la configurazione |
| `submission-setup.png` | Finestra di dialogo Prepara per l’invio, Configurazione e preparazione, dettagli dell’editore di esempio ed entrambe le icone salvate | Configurazione e preparazione - Editore e dettagli legali, icone Approvate e Salva modifiche |
| `submission-prepare.png` | È stata aperta la stessa finestra di dialogo per preparare il pacchetto. Pronto per l’uso: mostra Pronto per la preparazione, casella di controllo deselezionata | Prepara il pacchetto: pronto per la preparazione, la casella di controllo di conferma e Prepara il pacchetto |
| `submission-progress.png` | Stessa finestra di dialogo in corso | Preparazione in corso - barra di avanzamento e ora di inizio |
| `submission-results.png` | Risultati al termine dell’esecuzione con i collegamenti legali dei segnaposto: la preparazione richiede attenzione, il pacchetto di download è disabilitato | Risultati: riepilogo della preparazione, rapporto sui download, pacchetto di download e registrazione dei download |
| `submission-test-cases.png` | Risultati, casi di prova, primo caso descritto | Casi di test: un caso di revisione con la relativa richiesta, il comportamento previsto e lo stato Registrato |
| `submission-before-submit.png` | Risultati, prima di inviare l&#39;elenco e i controlli PASS/WARN/FAIL; ID esecuzione sotto il ritaglio | Prima dell’invio: dettagli rimanenti, Dettagli aggiornamento e controlli del pacchetto |

Acquisito sul palco, 2026-11-13, da un’app implementata in Produzione. Solo uso
valori di esempio dell&#39;editore (`Frescopa Coffee (example)`, `https://www.example.com/...`)
icone segnaposto e. Ogni esecuzione di preparazione chiama l’app implementata e richiede circa
20 minuti; avviane uno solo quando è necessario aggiornare le schermate dei risultati. Mascherare gli URL MCP,
eseguire ID e nomi di app nelle acquisizioni dei risultati.

## Provenienza della cattura esistente

L’esecuzione dell’acquisizione 2026-10-19 ha utilizzato l’interfaccia utente locale richiesta dall’utente, con interfaccia/API corrispondente
controlli di origine. Non stabilisce la parità di produzione.

- Acquisizioni non elaborate: `docs-captures/2026-10-19/` e la relativa sottodirectory `full-review/`.
- Le immagini pubbliche precedenti o sostituite rimangono nelle sottodirectory `retired/` locali.
- Lo staffaggio della documentazione ha raggiunto la fase di revisione delle azioni generate. Nessuna azione
approvazioni, unioni di richieste pull, distribuzioni o autenticazione/variabile salvata
le modifiche facevano parte dell’esecuzione dell’acquisizione.
- La riga delle variabili, l’aggiornamento e l’eliminazione delle immagini da un’esecuzione precedente sono stati mantenuti dopo
il controllo dei controlli rispetto all’implementazione corrente.
- Le schermate di configurazione di terze parti non sono state acquisite nuovamente. Le schermate della configurazione obsolete sono state
è stato rimosso invece di essere presentato come corrente.

Per ogni nuovo aggiornamento, aggiorna la data, l’ambiente di origine e gli stati verificati,
bonifica ed eventuali limiti di verifica rimanenti. Non copiare la vecchia provenienza
come prova di una nuova cattura.

### Rimozione dello switch dell’editor delle azioni, 2026-10-19

Ha aggiornato `guide-creating-actions/generated-action-review.png` dall&#39;esecuzione
nell’interfaccia utente locale dopo aver rimosso l’opzione Abilitato dell’editor. Visibilità della pagina dell’app
l&#39;interruttore rimane il comando di attivazione/disattivazione dell&#39;azione; le impostazioni di esposizione del modello e del widget
rimani nell’editor. Il collegamento dell’archivio è mascherato e la navigazione dell’account è
esclusi. Nessuna azione è stata salvata, approvata, attivata o distribuita durante l&#39;aggiornamento.
Acquisizione raw: `docs-captures/2026-10-19/remove-enabled/`.

### Impostazioni di Analytics, 2026-10-21

Aggiornato `guide-analytics/analytics-settings.png` dal file fornito dall&#39;utente
`Screenshot 2026-10-21 at 11.48.36.png`, non è un&#39;esecuzione basata su agenti. Origine
ambiente: non registrato e non visibile sull&#39;immagine; la parità di produzione non è
verificato. Revisione visiva confermata Abilitazione di Analytics attivata, campo ID dello stream di dati
è vuoto, l&#39;opzione Requisiti è espansa e l&#39;opzione Salva modifiche è disabilitata. L’immagine era
copiato senza modifiche; non sono visibili identificatori o dettagli dell’account.

### Schermate dello stream di dati, 2026-10-19

Aggiunto `guide-analytics/datastream-analytics-service.png`,
`datastream-platform-service.png` e `datastream-services.png` da esistenti
acquisizioni interne di Data Collection (29/07/2026 e 10/19/2026). ID suite di rapporti
e l&#39;ID dello stream di dati sono stati sostituiti con sovrapposizioni di testo fittizie (`demo.aem.llm` e
`00000000-0000-0000-0000-000000000000`); il font di sovrapposizione è San Francisco, quindi
differisce leggermente dal font del prodotto. L’immagine del servizio piattaforma non era necessaria
modifiche. L’immagine del servizio Analytics mostra ancora il puntatore del mouse dalla
acquisizione originale. Un passaggio OCR sulle immagini finali non ha trovato identificatori originali.
Sostituiscili con nuove acquisizioni che utilizzano valori fittizi digitati nell’interfaccia utente quando
l’articolo viene quindi aggiornato.
