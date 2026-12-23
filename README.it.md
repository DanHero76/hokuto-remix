# Hokuto Remix

**by Dan Hero · Sega Mega Drive · Patch amatoriale**

[English](README.md)

![Schermata del titolo](images/title.png)

Un remix di **Hokuto no Ken – Shin Seikimatsu Kyuuseishu Densetsu** (1989), il gioco giapponese da cui deriva *Last Battle*.

L’idea nasce dalla voglia di rendere più piacevole un gioco a cui sono affezionato, intervenendo soprattutto sui suoi lunghi labirinti. In questa versione diventano percorsi di combattimento a scorrimento orizzontale, costruiti con i fondali originali e popolati dai nemici dei rispettivi capitoli.

La struttura dell’avventura rimane intatta: stessi nodi sulla mappa, stessi incontri, stessi boss. Per chi vuole giocarlo in italiano, il remix è disponibile anche con una traduzione che riprende nomi ed espressioni del nostro doppiaggio dell’anime.

## Download - versioni beta

| Edizione | Patch | CRC32 risultante |
| --- | --- | --- |
| **Remix e traduzione italiana · v20** | [Scarica BPS](patches/Hokuto-Remix-v20-IT.bps) | `674BD8D2` |
| **Remix con testi giapponesi originali · v20** | [Scarica BPS](patches/Hokuto-Remix-v20-JP.bps) | `97BD1AC8` |
| Remix e traduzione italiana · v0.11 | [Scarica BPS](patches/Hokuto-II-v11-Italiano.bps) | `5DD1D3C1` |
| Remix con testi giapponesi originali · v0.11.1 | [Scarica BPS](patches/Hokuto-Remix-v11-1-JP.bps) | `EE123EAF` |

Tutte le patch si applicano alla **ROM giapponese originale**, non a quella di *Last Battle*. L’edizione giapponese mantiene i testi originali: non contiene una traduzione inglese.

La v20 è la versione più recente di entrambe le edizioni. Le beta precedenti rimangono disponibili per riferimento. La v0.11.1 giapponese correggeva l’ingresso nella prima prigione della v0.11.

## Cosa cambia

Le modifiche elencate qui si riferiscono alla versione più recente.

- **Quattro labirinti ripensati:** percorsi di combattimento con nemici provenienti dai rispettivi capitoli.
- **Tutti gli eventi conclusivi conservati:** i Falchi Gemelli di Nanto, l’Imperatrice, lo scontro con Ronn nella sua arena e il sigillo del Santuario di Hokuto.
- **Inquadratura più comoda:** durante lo scorrimento Ken rimane al centro dello schermo, lasciando più spazio per vedere arrivare i nemici e reagire.
- **Fondali ed eventi rifiniti:** corretti i difetti del pavimento e migliorata la distanza tra i personaggi durante gli incontri.
- **Un avvicinamento più graduale a Ronn:** un breve tratto senza nemici precede il passaggio alla sua arena.
- **Energia infinita facoltativa:** si attiva con un codice nella schermata del titolo ed è disattivata normalmente.
- **Traduzione italiana:** dialoghi, prologo, titoli dei capitoli, finestra di stato ed epilogo, con nomi adattati al doppiaggio italiano.
- **Edizione giapponese:** stessi interventi sul gioco, con i testi originali. Solo il credito aggiunto e la conferma del cheat sono in inglese.
- **Nuova colonna sonora:** musiche a cura di Luke McQueen.
- **Presentazione dei boss (Boss Battle Intro):** il nome e, dove previsto, l’appellativo dell’avversario compaiono prima del combattimento.
- **Font migliorati:** caratteri rifiniti nelle schermate di intermezzo tra i livelli.
- **Bugfix:** diverse correzioni e ulteriori rifiniture.

![Combattimento nella prigione](images/corridor.png)

| Edizione italiana | Edizione giapponese |
| :---: | :---: |
| ![Presentazione del boss in italiano](images/falcoit.png) | ![Presentazione del boss in giapponese](images/falcojp.png) |

## Colonna sonora

Grazie a **Luke McQueen** per la colonna sonora del Remix.

| Brano | Dove si sente |
| --- | --- |
| Tough Boy Full | Prologo |
| Tough Boy Loop | Stage |
| Ai Wo Torimodose | Scontri con i boss |
| Heart of Madness | Mappa e intermezzi |

## Come applicare la patch

1. Parti da una copia pulita della ROM giapponese: **524.288 byte, CRC32 `1B6585E7`**.
2. Scegli l’edizione e la versione desiderata e applica la relativa patch con un programma compatibile con il formato BPS.
3. La ROM risultante deve essere di **4.194.304 byte (4 MB)** per la v20, oppure **1.048.576 byte (1 MB)** per le beta precedenti, con il CRC32 indicato nella tabella dei download.
4. Avvia una nuova partita, senza usare save state di versioni precedenti.

Ogni patch comprende tutte le modifiche della propria edizione: applicala sempre alla ROM originale, senza sovrapporla ad altre patch o a versioni precedenti del remix.

La ROM del gioco non è inclusa.

## Cheat facoltativo

Nella schermata del titolo, premi e rilascia un pulsante alla volta:

**↑ ↓ ← → A B C**

È un po’ la mia versione della costellazione dell’Orsa Maggiore, ma con il pad del Mega Drive. Abbiate pazienza, lavoro con i mezzi che ho!

Un breve lampeggio e la scritta **GOD MODE ON** confermano l’attivazione dell’energia infinita. Ripeti la sequenza sul titolo per disattivarla, oppure premi il reset della console. Il cheat rimane attivo passando da un capitolo all’altro.

Ken continua a reagire ai colpi ricevuti e, per avanzare, bisogna comunque completare gli incontri e gli eventi previsti dal gioco.

## Collaudo

**Tutte le versioni pubblicate di Hokuto Remix, sia italiane sia giapponesi, sono state personalmente collaudate e giocate fino alla fine da Dan Hero su un vero Sega Mega Drive.**

Alle prove su hardware si affiancano i controlli in Genesis Plus GX su ingressi e scorrimento dei corridoi, nemici, dialoghi, passaggi agli eventi conclusivi, finale e funzionamento del cheat.

Questo non esclude che possa essere sfuggito qualcosa: se incontrate un problema, le vostre segnalazioni saranno preziose per migliorare la patch.

## Segnalazioni e crediti

Ogni segnalazione è benvenuta, anzi incoraggiata! Aprite una **issue** indicando quale edizione e versione state usando, la console o l’emulatore e il punto del gioco in cui si presenta il problema. Se riuscite, aggiungete i passaggi per riprodurlo e il CRC32 della ROM modificata.

Foto e brevi video sono molto utili; non allegate ROM.

Progetto a cura di **Dan Hero (Danilo Dellafrana)**, con sviluppo assistito da ChatGPT/Codex. Scelte di adattamento e collaudo su hardware reale a cura di Dan Hero.

- **Luke McQueen** - Colonna sonora.
- **Bisboch** - Saggezza e preziosi consigli.

Hokuto Remix è un progetto amatoriale non ufficiale. Il gioco, i personaggi, la grafica e l’audio originali appartengono ai rispettivi titolari. I crediti originali del gioco sono stati conservati.
