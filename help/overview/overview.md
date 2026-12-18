---
title: Panoramica delle app Adobe LLM
description: Scopri cos’è un’app Adobe LLM, come funziona e come iniziare a creare la tua app.
source-git-commit: fbc1bfee7703e26ab739e08d214846d562bee95d
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 1%
---

# App Adobe LLM: panoramica {#adobe-llm-apps-an-overview}

## Cos&#39;è [!DNL Adobe LLM Apps]?

>[!NOTE]
>
>Le app Adobe LLM sono disponibili per tutti i clienti AEM as a Cloud Service e AEM 6.5 AMS.

[!DNL Adobe LLM Apps] consente al tuo marchio di offrire azioni utili, come l&#39;individuazione dei prodotti, i controlli di disponibilità o le prenotazioni dei servizi, all&#39;interno degli assistenti AI supportati come [!DNL ChatGPT] e [!DNL Claude].

**In questa guida:** Scopri cosa fa [!DNL LLM Apps], i concetti chiave di un&#39;app e come iniziare a creare la tua prima app.

>[!VIDEO](https://video.tv.adobe.com/v/3504881/?captions=ita&learn=on&enablevpops)

Puoi aprire [!DNL LLM Apps] da [[!DNL AEM Experience Hub]](https://experience.adobe.com/experiencemanager/) o passare direttamente a [experience.adobe.com/llm-apps](https://experience.adobe.com/llm-apps).


## Operazioni possibili con [!DNL LLM Apps]

- **Creare azioni LLM di proprietà del brand** — Definire i flussi di business specifici che si desidera attivare negli assistenti AI (ad esempio, *Pianificare un&#39;unità di test*, *Confrontare i prodotti*, *Prenotare un servizio*).
- **Creare widget LLM interattivi**: creare componenti dell&#39;interfaccia utente visiva (schede prodotto, moduli di prenotazione, localizzatori di store) gestiti come componenti AEM nell&#39;archivio Git, su qualsiasi piattaforma Git supportata.
- **Gestione centralizzata della governance del brand**: autori e sviluppatori mantengono il controllo completo su tutti i contenuti, le copie e gli elementi visivi esposti all&#39;interno della piattaforma LLM, con approvazioni gestite tramite AEM.
- **Distribuzione a staging e produzione**: una pipeline di distribuzione controllata consente di testare l&#39;esperienza in un ambiente di staging prima di passare alla produzione.
- **Controlla la visibilità a livello di azione** — abilita o disabilita singole azioni, quindi distribuisci l&#39;app per applicare la modifica.
- **Misura le decisioni che determinano**: conteggi dei trigger delle azioni di superficie incorporati in Analytics (basati su Adobe Customer Journey Analytics), tassi di successo, tassi di abbandono, prompt degli utenti principali e punteggi di visibilità.

## Perché [!DNL LLM Apps] conta

Le interazioni LLM sono fondamentalmente diverse dalla ricerca tradizionale. La durata media della sessione LLM è quattro volte superiore a quella di una sessione di ricerca tradizionale. Oltre il 40% dei consumatori si affida agli strumenti di intelligenza artificiale per decisioni di acquisto complesse. Senza [!DNL LLM Apps], potresti vincere la menzione ma perdere il cliente. [!DNL LLM Apps] assicura che il tuo marchio non sia solo visibile ma utilizzabile nel momento esatto in cui un utente è pronto a decidere.

## Concetti fondamentali {#key-concepts}

### App LLM

Il tuo assistente personalizzato con cui gli utenti interagiscono all&#39;interno di [!DNL ChatGPT] o altre piattaforme LLM. Raggruppa tutte le azioni e le distribuisce come una singola unità.

### Azione {#actions}

Una funzionalità offerta dalla tua app, ad esempio *Trova un distributore* o *Sfoglia prodotti*. La piattaforma LLM richiama un’azione quando una richiesta corrisponde alla relativa descrizione. [!DNL LLM Apps] gestisce i metadati delle azioni e l&#39;archivio [!DNL GitHub] memorizza il codice del gestore.

### Gestore azioni

La funzione lato server che viene eseguita quando la piattaforma LLM richiama un&#39;azione. Utilizza il gestore per convalidare l’input, chiamare le API e restituire testo e dati strutturati.

### Widget {#widgets-eds}

La risposta visiva mostrata con la risposta di LLM, ad esempio una scheda, un carosello o una tabella. I widget generati sono blocchi in un archivio [!DNL Edge Delivery Services] (EDS). In un’app Playground, Adobe prepara e ospita l’archivio per te. In alternativa, puoi collegare il tuo archivio.

### Server MCP

Endpoint esposto dopo la distribuzione. Una piattaforma LLM supportata si connette a questo endpoint per individuare e richiamare le azioni.

## Come funziona

Puoi definire le funzionalità del tuo marchio in [!DNL LLM Apps]. La piattaforma rende tali funzionalità disponibili come azioni e un assistente AI utilizza le azioni per rispondere alle richieste dei clienti nella conversazione.

```
┌────────────────────┐          ┌────────────────────┐          ┌────────────────────┐
│     Your brand     │          │      LLM Apps      │          │    AI assistant    │
│                    │          │                    │          │                    │
│   What you offer   │   ───▶   │  Turns that into   │   ───▶   │ Answers with your  │
│  and how you help  │          │    something AI    │          │    brand, live     │
│  customers today   │          │     can act on     │          │  inside the chat   │
└────────────────────┘          └────────────────────┘          └────────────────────┘
```

Per informazioni tecniche su cosa generare e come funzionano i componenti insieme, vedi [Collegamento tra app](/help/guides/app-architecture.md).

## Introduzione {#choose-your-journey}

Crea la tua app in tre passaggi:

1. [Crea la tua app](/help/guides/create-app.md). Select **[!UICONTROL Prova in Playground]** per ottenere un&#39;app pronta per la prova creata dal tuo sito Web oppure **[!UICONTROL Crea un&#39;app LLM]** per utilizzare i tuoi archivi aggiunti a [!DNL Cloud Manager].
2. [Crea le tue azioni](/help/guides/creating-actions.md). Un’app Playground genera, rivede e distribuisce automaticamente le proprie azioni in Stage. Per un’app con i tuoi archivi, chiedi alla piattaforma di analizzare il tuo sito web e generare azioni, oppure creale tu stesso.
3. [Distribuisci e verifica l&#39;app](/help/guides/deploy-your-app.md). Rivedi il lavoro generato, distribuiscilo nell’ambiente di staging e testa in una piattaforma LLM supportata.

Per creare o modificare un&#39;app con i tuoi archivi, devi disporre di autorizzazioni specifiche per [!DNL Cloud Manager], Admin Console e AEM; vedi [Autorizzazioni per creare e gestire le app](/help/guides/permissions.md).

La generazione automatica offre un punto di partenza con un comportamento di esempio. Prima di rendere l&#39;app disponibile ai clienti, [connetti i gestori ai sistemi](/help/guides/customize-handler.md) e [personalizza i widget](/help/guides/widgets.md).

Per creare rapporti sull&#39;app nel tuo [!DNL Adobe Analytics] o [!DNL Customer Journey Analytics], vedi [Configurare Adobe Analytics e Customer Journey Analytics](/help/guides/analytics-setup.md).
