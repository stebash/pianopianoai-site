---
layout: post
title: "L’intelligenza artificiale non sa solo scrivere"
subtitle: "Fotografie, voce, musica e video. Come fa un modello di intelligenza artificiale a elaborare informazioni così diverse tra loro? E che cosa cambia nel modo in cui possiamo utilizzarlo?"
date: 2026-12-02 08:30:00 +0100
image: /images/15-Robot tra pannelli creativi fluttuanti.png
substack: "https://pianopianoai.substack.com/p/lintelligenza-artificiale-non-sa"
---

🎧 **Prima di iniziare**  
Enrico Ruggeri — *Peter Pan*

Hai appena comprato una pianta da tenere in soggiorno. Dopo qualche settimana ti accorgi che alcune foglie stanno ingiallendo.

Potresti cercare su Google il nome della pianta e leggere qualche articolo, oppure descrivere a ChatGPT il problema, cercando di spiegare la forma delle foglie, il loro colore e il punto in cui sono comparse le macchie.

Oppure puoi fare una fotografia e chiedere:

> Perché le foglie della mia pianta stanno diventando gialle?

In pochi secondi potresti ricevere una descrizione del problema, alcune ipotesi sulle possibili cause e qualche suggerimento su come intervenire.

Se ci pensi, è successo qualcosa di piuttosto interessante. Hai formulato una domanda composta in parte da parole e in parte da un'immagine.

Per rispondere, il sistema ha dovuto mettere in relazione due tipi di informazioni molto diversi.

## Oltre le parole

Nell'articolo precedente, [Prompt, partenza… via! Che cosa succede quando premi Invio](https://pianopianoai.it/articoli/prompt-partenza-via/), abbiamo seguito il percorso di una domanda all'interno di un modello linguistico.

Abbiamo visto come il testo venga suddiviso in token, trasformato in rappresentazioni numeriche ed elaborato dal modello.

Ma che cosa succede quando, insieme al testo, inviamo una fotografia?

Una fotografia non è composta da parole. È costituita da pixel, piccoli elementi ai quali sono associati valori numerici che ne rappresentano il colore e la luminosità.

Anche una registrazione audio è qualcosa di diverso da un testo: contiene informazioni su come varia un suono nel tempo.

Un video aggiunge un ulteriore elemento, perché contiene una successione di immagini e, spesso, una traccia audio.

In informatica, questi diversi modi di rappresentare e trasmettere informazioni vengono chiamati **modalità**.

Un modello di intelligenza artificiale capace di elaborare informazioni appartenenti a più modalità viene definito **multimodale**.

## Come si legge una fotografia?

Immaginiamo di inviare al modello la fotografia della nostra pianta.

Uno degli approcci utilizzati dai modelli multimodali consiste nel suddividere l'immagine in piccole regioni, un po' come se venisse ricoperta da una griglia.

Ciascuna regione viene elaborata e trasformata in una rappresentazione numerica. A svolgere questo lavoro è spesso un componente del modello chiamato *vision encoder*.

Durante l'addestramento, questo componente ha imparato a riconoscere regolarità visive: forme, colori, contorni, superfici e relazioni spaziali.

Il modello può così elaborare rappresentazioni dell'immagine insieme a quelle delle parole contenute nella nostra domanda.

Il principio ricorda quello che abbiamo visto parlando dei token. Anche in questo caso, ciò che noi percepiamo come un'informazione significativa viene trasformato in qualcosa su cui il modello può eseguire calcoli.

La parte interessante è che la fotografia non deve necessariamente essere trasformata prima in una descrizione testuale.

Il modello può utilizzare le informazioni visive mentre elabora la domanda e genera la risposta.

Se gli chiediamo che cosa c'è sul tavolo accanto alla pianta, utilizzerà la stessa fotografia, ma dovrà mettere in relazione la nostra domanda con elementi diversi dell'immagine.

## Una cosa è trascrivere, un'altra è ascoltare

La differenza diventa forse ancora più evidente quando parliamo di audio.

Per diversi anni, per consentire a un modello linguistico di conversare a voce, è stato utilizzato un meccanismo composto da tre passaggi.

Un primo modello trasformava le nostre parole in testo. Il modello linguistico elaborava quel testo e produceva una risposta. Un terzo modello trasformava la risposta in voce.

Il sistema funzionava, ma durante il primo passaggio potevano andare perse alcune informazioni.

Prova a leggere questa frase:

> Ma che bella giornata!

Puoi pronunciarla con entusiasmo, mentre guardi fuori dalla finestra e vedi il sole, oppure con evidente sarcasmo, mentre osservi la pioggia.

La trascrizione delle due frasi sarebbe identica.

Eppure, il loro significato potrebbe essere molto diverso.

Un modello in grado di elaborare direttamente l'audio può utilizzare anche informazioni come il ritmo, le pause e l'intonazione della voce per formulare la risposta.

Non significa che interpreterà sempre correttamente il nostro tono, ma dispone di informazioni che una semplice trascrizione potrebbe non conservare.

## Un modello o più modelli?

Quando utilizziamo un'applicazione come ChatGPT, dall'interfaccia non è sempre evidente che cosa stia succedendo.

Scriviamo una domanda, alleghiamo un'immagine, iniziamo una conversazione vocale oppure chiediamo di generare una fotografia.

Ci sembra di utilizzare sempre lo stesso interlocutore.

Dietro quella finestra, però, possono esserci architetture molto diverse.

Alcuni sistemi utilizzano più modelli specializzati che collaborano tra loro. Altri sono progettati e addestrati per elaborare diverse modalità in maniera integrata. In questo secondo caso si parla spesso di modelli **nativamente multimodali**.

Inoltre, un modello capace di analizzare una fotografia non è necessariamente in grado di generarne una. E un modello che sa elaborare un video potrebbe essere in grado di rispondere alle nostre domande senza poter creare nuovi filmati.

Per noi, che utilizziamo queste applicazioni, la distinzione può sembrare poco importante. Diventa però utile quando vogliamo capire perché strumenti apparentemente simili abbiano capacità e limiti differenti.

## Quando le parole non bastano

La multimodalità cambia soprattutto il modo in cui possiamo formulare una richiesta.

Se stai cercando di capire come utilizzare un programma sul computer, puoi inviare una schermata dell'interfaccia e chiedere dove trovare una determinata funzione.

Se hai davanti un grafico particolarmente complicato, puoi chiedere di aiutarti a interpretarlo.

Puoi fotografare una pagina di un libro, chiedere una spiegazione di uno schema disegnato a mano oppure utilizzare una registrazione audio per esercitarti nella pronuncia di una lingua straniera.

Un'applicazione particolarmente interessante riguarda l'accessibilità: la possibilità di descrivere immagini e ambienti attraverso una risposta vocale può aiutare una persona con disabilità visiva a ottenere informazioni che altrimenti sarebbero difficili da raggiungere.

In tutti questi casi cambia una parte del lavoro che facciamo prima di interrogare l'intelligenza artificiale.

Non dobbiamo più necessariamente tradurre in parole ciò che vogliamo mostrarle.

## Vedere non significa conoscere

Torniamo alla nostra pianta.

Il modello potrebbe riconoscerla, individuare le foglie ingiallite e suggerire che stiamo utilizzando troppa acqua.

Ma potrebbe anche sbagliare.

Dalla fotografia potrebbe non essere possibile capire quanto sia umido il terreno, quanta luce riceva la pianta durante la giornata o quando sia stata concimata l'ultima volta.

Un modello multimodale può interpretare le informazioni che gli forniamo, ma può anche formulare ipotesi sbagliate o descrivere dettagli che nell'immagine non sono presenti.

Le [allucinazioni](https://pianopianoai.it/articoli/Perche-ChatGPT-qualche-volta-inventa/), di cui abbiamo già parlato, non riguardano soltanto le parole.

C'è poi un altro aspetto da considerare. Una fotografia può contenere molte più informazioni di quelle che intendiamo condividere: il volto di una persona, un documento appoggiato sulla scrivania o alcuni dettagli dell'interno della nostra casa.

Prima di inviare un'immagine a un servizio online, vale quindi la pena osservare anche ciò che compare sullo sfondo.

## Prova a mostrarglielo

Se utilizzi abitualmente l'intelligenza artificiale scrivendo domande, ti suggerisco un piccolo esperimento.

La prossima volta che ti trovi a descrivere qualcosa che hai davanti agli occhi, prova a inviare direttamente una fotografia, accompagnandola con una domanda precisa.

Puoi anche chiedere al modello di distinguere ciò che riesce a osservare nell'immagine da ciò che sta soltanto ipotizzando.

Sarà interessante confrontare la risposta con quella che avresti ottenuto utilizzando esclusivamente le parole.

Per molto tempo abbiamo imparato a comunicare con i computer adattandoci ai loro strumenti: la tastiera, il mouse, i menu e i comandi.

Con i modelli multimodali possiamo utilizzare anche alcuni dei modi in cui comunichiamo abitualmente tra noi.

Quando qualcuno non capisce la nostra spiegazione, del resto, spesso facciamo una cosa molto semplice: smettiamo di spiegare e gli mostriamo ciò di cui stiamo parlando.

### Fonti e approfondimenti

- Hugging Face, [Vision Language Models Explained](https://huggingface.co/blog/vlms): un approfondimento sul funzionamento dei modelli che elaborano immagini e testo.
- OpenAI, [Hello GPT-4o](https://openai.com/it-IT/index/hello-gpt-4o/): la presentazione del 2024 che illustra anche la differenza tra la tradizionale elaborazione della voce e quella multimodale integrata.
