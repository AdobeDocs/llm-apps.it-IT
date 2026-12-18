---
title: Autorizzazioni per creare e gestire le app
description: Scopri quali autorizzazioni Cloud Manager, Admin Console e AEM sono necessarie per creare e modificare un’app Adobe LLM e come un’app le eredita dal proprio ambiente AEM.
source-git-commit: 8c5a0bafe724eba654d9104877c949ad9263904e
workflow-type: tm+mt
source-wordcount: '875'
ht-degree: 0%
---

# Autorizzazioni per creare e gestire le app {#permissions}

>[!IMPORTANT]
>
>Le app LLM sono disponibili per tutti i clienti di AEM Sites Cloud Service che desiderano sviluppare e gestire le proprie app. Una volta avviato il conteggio, ogni chiamata all’app verrà conteggiata nelle richieste di contenuto AEM Sites del cliente. Adobe annuncerà il tasso di misurazione e la data di inizio prima che il conteggio abbia effetto.

**In questa guida:** Scopri quali autorizzazioni sono necessarie per creare e modificare un&#39;app, come ottenerle e come collegare un&#39;app meno recente a un ambiente AEM.

Ogni app con i tuoi archivi è collegata a un programma AEM e a un ambiente AEM. [!DNL LLM Apps] non ha i propri ruoli utente: eredita chi può gestire l&#39;app da quel programma e ambiente e dalla tua organizzazione Adobe in Admin Console.

È possibile scegliere il programma e l&#39;ambiente nell&#39;ultimo passaggio della procedura guidata Crea-app, in **[!UICONTROL Chi può gestire l&#39;app?]**. Consulta [Immettere i dettagli dell&#39;app](/help/guides/create-app.md#app-details). Il collegamento dell’app non modifica nulla nel programma o nell’ambiente AEM. [!DNL LLM Apps] utilizza il collegamento solo per decidere chi può gestire l&#39;app.

![Creare l&#39;app LLM - Dettagli dell&#39;app con un programma AEM e un ambiente AEM selezionati (nomi mascherati) in Chi può gestire l&#39;app?, in rosso](/help/assets/guide-infrastructure/playground-app-details.png)

Una volta creata l’app, non è possibile modificare il programma e l’ambiente.

## App Playground {#playground-apps}

Le app Playground, che Adobe ospita, non hanno bisogno dei requisiti riportati di seguito. Puoi comunque selezionare un programma e un ambiente di AEM al momento della creazione, e puoi selezionare qualsiasi ambiente a cui puoi accedere. Consulta [Creare un&#39;app Playground](/help/guides/create-app.md#playground).

## App con archivi personalizzati {#own-repositories}

Per creare un&#39;app o apportare **qualsiasi** modifica a un&#39;app esistente, è necessario effettuare tutte e tre le seguenti operazioni nell&#39;organizzazione Adobe a cui hai effettuato l&#39;accesso. Le modifiche includono la modifica, la distribuzione e l’eliminazione dell’app e la modifica delle relative azioni, variabili, collaboratori, invio o codice. Gli amministratori di Admin Console dell’organizzazione concedono questo accesso.

1. **Amministratori AEM nell&#39;ambiente dell&#39;app.** Devi essere elencato in **Utenti** nel profilo di prodotto Amministratori AEM per il livello di authoring o pubblicazione dell&#39;ambiente selezionato per l&#39;app ed essere in grado di accedere al relativo programma in [!DNL Cloud Manager]. Il programma deve includere AEM Sites o [!DNL Edge Delivery Services]. L&#39;inserimento nell&#39;elenco degli **amministratori** del profilo non conta, così come l&#39;appartenenza a un altro ambiente dello stesso programma.
1. **Ruolo Sviluppatore** in qualsiasi profilo di prodotto della tua organizzazione. Non deve essere un profilo [!DNL App Builder]. Il fatto di essere un utente o un amministratore di un profilo di prodotto, senza il ruolo Sviluppatore, non conta.
1. **Un diritto [!DNL App Builder] attivo** nella tua organizzazione. Gli amministratori in genere concedono questo tipo di autorizzazioni aggiungendo l&#39;utente a un profilo di prodotto [!DNL Adobe Developer App Builder].

### Ottieni accesso {#grant-access}

Chiedere all&#39;amministratore i requisiti mancanti.

Dopo aver aggiornato l&#39;accesso, ricaricare [!DNL LLM Apps]. Le modifiche alle autorizzazioni di AEM potrebbero non essere applicate immediatamente; se l’app è ancora di sola lettura, attendi alcuni minuti e ricarica.

## Scegli un ambiente quando crei un’app {#choose-environment}

Nell&#39;elenco **[!UICONTROL Ambiente AEM]** della procedura guidata per la creazione di app vengono visualizzati solo gli ambienti in cui sono soddisfatti tutti e tre i requisiti. Se non è elencato alcun ambiente, la procedura guidata segnala che nessun ambiente è idoneo. Richiedi agli amministratori l’accesso mancante, quindi riprova.

Per un’app con archivi personalizzati, il programma AEM è il programma dell’archivio delle azioni. Non può essere modificato nell’ultimo passaggio.

## App di sola lettura {#read-only}

Se è possibile aprire un&#39;app ma manca un requisito, l&#39;app è di sola lettura. La pagina dell&#39;app mostra un tag **[!UICONTROL Sola lettura]** e i pulsanti che modificano l&#39;app non sono disponibili. Passa il puntatore del mouse su un pulsante per vedere il motivo.

Select il tag **[!UICONTROL Sola lettura]** per aprire **[!UICONTROL Dettagli di accesso]**. Elenca i requisiti mancanti. Invia l’elenco all’amministratore, quindi ricarica la pagina dopo l’aggiornamento dell’accesso.

Se **[!UICONTROL non è stato possibile controllare l&#39;accesso.]** viene invece visualizzato il messaggio access check failed, not your permissions (verifica dell’accesso non riuscita, non le autorizzazioni dell’utente). Aggiorna la pagina per riprovare.

## Collegare un’app esistente a un ambiente AEM {#link-existing-app}

Le app con archivi personalizzati creati prima di questo requisito potrebbero non essere collegate a un ambiente AEM e alcune non sono neanche collegate a un programma. Nessuno può modificare un’app di questo tipo finché non viene collegata. Nell&#39;elenco delle app, queste app mostrano **[!UICONTROL Ambiente richiesto]** o **[!UICONTROL Programma e ambiente richiesti]**. Quando ne apri una, nella pagina dell&#39;app viene visualizzato **[!UICONTROL Collega l&#39;app a un ambiente AEM]**.

Ciò che selezioni dipende da cosa dispone già l’app:

- **L&#39;app dispone già di un programma:** il **[!UICONTROL programma AEM]** è visualizzato e non può essere modificato. Select l&#39;ambiente **[!UICONTROL AEM]**, quindi seleziona **[!UICONTROL Collega app]**.
- **L&#39;app non dispone di:** selezionare il **[!UICONTROL programma AEM]**, quindi l&#39;**[!UICONTROL ambiente AEM]**, quindi selezionare **[!UICONTROL Collega app]**.

Sono elencati solo gli ambienti in cui puoi collegare l’app. Per collegare un’app, sono necessari i requisiti 1 e 2 per l’ambiente selezionato. Non è necessario l&#39;accesso [!DNL App Builder]. Se non hai il ruolo **Sviluppatore**, il banner lo dice invece di mostrare i selettori.

Il collegamento non modifica nulla nel programma o nell’ambiente AEM. Una volta salvato, il collegamento non può essere modificato e tutti e tre i requisiti si applicano a ogni modifica apportata all’app.
