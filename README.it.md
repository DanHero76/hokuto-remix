# Hokuto Remix

**by Dan Hero · Sega Mega Drive · Patch amatoriale**

[English](README.md)

![Schermata del titolo](images/title.png)

Un remix di **Hokuto no Ken – Shin Seikimatsu Kyuuseishu Densetsu** (1989), il gioco giapponese da cui deriva *Last Battle*.

I quattro labirinti diventano percorsi di combattimento a scorrimento, con fondali originali e nemici dei rispettivi capitoli. Restano i nodi della mappa, gli eventi narrativi, i boss e le condizioni di progressione.

## Download — versioni beta

| Edizione | Patch | CRC32 risultante |
| --- | --- | --- |
| Remix e traduzione italiana · v0.11 | [Scarica BPS](patches/Hokuto-II-v11-Italiano.bps) | `5DD1D3C1` |
| Remix con testi giapponesi originali · v0.11.1 | [Scarica BPS](patches/Hokuto-Remix-v11-1-JP.bps) | `EE123EAF` |

La versione giapponese non è una traduzione inglese. Entrambe richiedono la ROM giapponese originale, non quella di *Last Battle*. La JP v0.11.1 corregge l'ingresso nella prima prigione e sostituisce la JP v0.11; la versione italiana non presenta quella regressione.

## Miglioramenti

- Quattro corridoi con nemici dei rispettivi capitoli.
- Conservati gli incontri con i Falchi Gemelli, l'Imperatrice, Ronn nella sua arena e il sigillo del Santuario.
- Camera migliorata, pavimenti corretti e maggiore spazio durante gli eventi.
- Tratto di avvicinamento all'arena di Ronn.
- Energia infinita attivabile con un codice, spenta normalmente.
- Edizione italiana: dialoghi, prologo, titoli dei capitoli, stato ed epilogo tradotti; nomi adattati al doppiaggio italiano.
- Edizione giapponese: testi originali; credito e conferma cheat aggiunti in inglese.
- Musica originale conservata.

![Combattimento nella prigione](images/corridor.png)

## Come applicare la patch

1. Parti da una copia pulita della ROM giapponese: **524.288 byte, CRC32 `1B6585E7`**.
2. Scegli una sola delle due BPS e applicala con un programma compatibile con il formato BPS.
3. Il risultato deve essere di **1.048.576 byte**, con il CRC32 indicato in tabella.
4. Avvia una nuova partita; non usare save state di versioni precedenti.

Le patch sono cumulative e alternative: non sovrapporle tra loro o a vecchie versioni. La ROM del gioco non è inclusa.

## Cheat facoltativo

Sul titolo premi e rilascia separatamente: **↑ ↓ ← → A B C**.

Un lampeggio e **GOD MODE ON** confermano l'attivazione. Ripeti per disattivare; il reset lo spegne. Rimane attivo nei cambi di capitolo. Le reazioni ai colpi e le condizioni di progressione restano presenti.

## Collaudo

La v0.10 è stata completata su un vero Mega Drive da Dan Hero. L'italiana v0.11 e la giapponese v0.11.1 hanno superato prove mirate in Genesis Plus GX. Per queste esatte build manca ancora la conferma del collaudo su hardware reale.

Nella JP v0.11.1 sono stati verificati ingresso dalla mappa, nemici, scorrimento e conclusione dei quattro corridoi, fino all'arena per Ronn. Le prove in emulazione impiegano fixture RAM per raggiungere le scene; non equivalgono a una partita completa.

## Segnalazioni e crediti

Apri una issue indicando edizione, versione, CRC32, macchina o emulatore, punto del gioco e passaggi per riprodurre il problema. Sono utili foto e brevi video; non allegare ROM.

Progetto: **Dan Hero**. Sviluppo assistito da ChatGPT/Codex; scelte di adattamento e collaudo su hardware reale a cura di Dan Hero.

Progetto amatoriale non ufficiale. Gioco, personaggi, grafica e audio originali appartengono ai rispettivi titolari. Conservati i crediti originali del gioco.
