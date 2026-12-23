# Skyline Showdown

[English](README.md) | **Italiano**

Un duello d'artiglieria sui tetti, nel browser, ispirato al classico gioco DOS Gorillas. Due personaggi stanno sui tetti di una città e a turno si lanciano colpi, leggendo il vento e aprendo buchi nei palazzi. Ci sono quattro mondi, ognuno con i suoi personaggi, le sue armi e la sua musica.

**[Gioca ora](https://chircoff.github.io/skyline-showdown/?lang=it)** dal computer o dal telefono, senza installare nulla.

![Due pupazzi di neve sui tetti di una città natalizia, con i bonus che volano nel cielo](immagini/natale.jpg)

## Indice

- [Come si gioca](#come-si-gioca)
- [Flusso del gioco](#flusso-del-gioco)
- [Dentro un turno](#dentro-un-turno)
- [I bonus](#i-bonus)
- [I quattro mondi](#i-quattro-mondi)
- [L'avversario CPU](#lavversario-cpu)
- [Come funziona](#come-funziona)
- [Schermi e telefoni](#schermi-e-telefoni)
- [Provarlo in locale](#provarlo-in-locale)

## Come si gioca

Ogni personaggio inizia il round con 100 HP. Chi porta l'altro a zero vince il round, e chi vince il numero di round scelto (2, 3 o 5) vince il match.

| Azione | Mouse o tocco | Tastiera |
| --- | --- | --- |
| Mirare | Trascina all'indietro sul campo, come una fionda | `↑` `↓` angolo, `←` `→` potenza |
| Passi più grandi | | Tieni premuto `Maiusc` per passi da 5 |
| Lanciare | Rilascia | `Spazio` o `Invio` |
| Musica sì e no | Pulsante nell'angolo | `M` |
| Cambiare arena nel menu | Tocca una miniatura | `←` `→` |

Mentre miri, una linea tratteggiata mostra l'inizio della traiettoria e un pannello in basso mostra angolo e potenza. Il vento cambia a ogni turno: direzione e forza sono in alto, al centro.

I palazzi sono distruttibili. Ogni esplosione apre un buco, e se il tetto sotto i tuoi piedi sparisce cadi e prendi danno dalla caduta.

## Flusso del gioco

```mermaid
flowchart TD
    L[Caricamento] -->|Inizia| M[Menu]
    M -->|Gioca| R[Inizio round]
    R --> T[Turno]
    T --> T
    T -->|K.O.| K{Qualcuno ha vinto il match?}
    K -->|No| R
    K -->|Sì| V[Vittoria]
    V -->|Rivincita| R
    V -->|Menu| M
```

**Caricamento.** La barra segue il lavoro vero: prima i font, poi le anteprime dei quattro mondi. Intanto i quattro personaggi saltellano. Il pulsante IT/EN nell'angolo in alto cambia già la lingua.

![La schermata di caricamento con i quattro personaggi](immagini/caricamento.jpg)

**Menu.** Il nome del gioco sta al centro, con il pulsante Gioca subito sotto. La striscia dell'arena mostra il mondo scelto, i suoi personaggi, la sua arma e la sua musica, accanto a quattro miniature. Sotto ci sono le opzioni: modalità (contro la CPU o in due sullo stesso dispositivo), difficoltà della CPU, vittorie per il match e lingua. "Come si gioca e bonus" apre una breve guida.

![Il menu con il titolo, la striscia dell'arena e le opzioni](immagini/home.jpg)

**Transizioni.** Tra menu, round e rivincita passa sullo schermo una tendina diagonale nei colori del mondo, con il nome di quello che arriva dopo.

**Vittoria.** Il vincitore saltella su un pannello di vetro, il suo nome si compone lettera per lettera e piovono coriandoli.

![La schermata di vittoria con il punteggio finale e i coriandoli](immagini/vittoria.jpg)

## Dentro un turno

Un round è una piccola macchina a stati. Lo stato decide cosa viene aggiornato a ogni fotogramma.

```mermaid
stateDiagram-v2
    [*] --> Intro
    Intro --> Mira: la camera si assesta
    Mira --> Volo: lancio
    Volo --> Assestamento: tutti i colpi sono atterrati
    Assestamento --> Mira: entrambi in piedi, tocca all'altro
    Assestamento --> KO: qualcuno è a terra
    KO --> [*]
```

Durante un volo, ogni fotogramma segue lo stesso ordine:

1. **Vento e gravità:** cambiano la velocità di ogni colpo in aria.
2. **Bonus:** un colpo che tocca un oggetto volante ne prende l'effetto.
3. **Personaggi:** un colpo che raggiunge un personaggio gli esplode addosso, e conta come colpo diretto.
4. **Palazzi:** un colpo che tocca un palazzo esplode e apre un buco.
5. **Cadute:** i personaggi rimasti senza tetto cadono e atterrano più in basso.
6. **Effetti:** particelle, scossoni della camera, rallentatore, scritte fumetto e pannello in alto.

### Danni

| Evento | Danno |
| --- | --- |
| Colpo diretto | Circa 95 |
| Esplosione vicina | Fino a 40, meno quanto più sei lontano |
| Mega colpo | Tutto × 1,5, con un'esplosione molto più grande |
| Caduta | Fino a 30, a seconda dell'altezza |

Un colpo diretto mostra anche una scritta fumetto che cambia con il mondo, come SPLAT!, ZAP!, BOO! o KABOOM!

![Un colpo diretto nella città stregata: scritta fumetto, danno e pannello che trema](immagini/stregata.jpg)

## I bonus

Ogni tanto un oggetto attraversa il cielo: un palloncino con un regalo, un drone, un fantasma o una mongolfiera, a seconda del mondo. Colpiscilo con il tuo lancio e il colpo cambia al volo.

| Bonus | Effetto | Frequenza |
| --- | --- | --- |
| Colpo doppio | Il colpo si sdoppia | 30% |
| Mega colpo | Esplosione più grande, danno × 1,5 | 17% |
| Scudo | Blocca il prossimo colpo che ricevi | 14% |
| Colpo triplo | Tre colpi a ventaglio | 13% |
| Colpo guidato | Insegue il nemico | 13% |
| Cura +30 | Ti restituisce 30 HP | 13% |

Nuovi oggetti compaiono ogni 4-9 secondi, al massimo due alla volta, e spesso all'inizio di un round o di un turno. Quando ne prendi uno, il suo nome appare in alto e il tempo rallenta per un attimo.

![Un colpo triplo nel Regno di Pietra](immagini/castello.jpg)

## I quattro mondi

| Mondo | Personaggi | Arma | Musica |
| --- | --- | --- | --- |
| Notte di Natale | Frosty e Blizzard, pupazzi di neve | Palle di neve | Carillon e sonagli, 128 BPM |
| Neon 2099 | Volt e Glitch, robot | Sfere al plasma | Synthwave, 112 BPM |
| Notte Stregata | Jack e Morty, teste di zucca | Zucche esplosive | Organo e theremin, 94 BPM |
| Regno di Pietra | Ser Rubino e Ser Zaffiro, cavalieri | Palle di fuoco | Flauto e liuto, 108 BPM |

Ogni mondo ha la sua tavolozza, la sua luce, il suo carattere tipografico e le sue cose in movimento sullo sfondo:

- **Notte di Natale:** neve, aurora, la slitta di Babbo Natale, stelle cadenti e un grande albero illuminato.
- **Neon 2099:** pioggia, auto volanti, un dirigibile pubblicitario, fari e insegne al neon riflesse a terra.
- **Notte Stregata:** nebbia, pipistrelli, fulmini e una strega che attraversa la luna.
- **Regno di Pietra:** nuvole, uccelli, foglie che cadono e ogni tanto un drago di passaggio.

![Un colpo doppio sopra Neon 2099](immagini/neon.jpg)

## L'avversario CPU

La CPU simula più di mille lanci, con angoli da 12° a 86° e potenza da 22 a 100, e tiene quello che cade più vicino a te. Poi aggiunge un errore che dipende dalla difficoltà:

| Difficoltà | Errore sull'angolo | Errore sulla potenza |
| --- | --- | --- |
| Facile | fino a ±10° | fino a ±13 |
| Normale | fino a ±5° | fino a ±6,5 |
| Difficile | fino a ±1,8° | fino a ±2,2 |

L'errore si riduce a ogni lancio, fino a circa un quarto, così la CPU si avvicina sempre di più, proprio come farebbe una persona. Prima di lanciare, porta piano il braccio verso l'angolo scelto.

## Come funziona

Tutto il gioco è un solo file, `index.html`: pagina, stile e codice. Non ci sono immagini o file audio da scaricare, perché città, personaggi, effetti e musica sono generati dal codice. Solo i font arrivano da Google Fonts.

| File | A cosa serve |
| --- | --- |
| `index.html` | Il gioco completo |
| `README.md`, `README.it.md` | Questa pagina, in inglese e in italiano |
| `images/`, `immagini/` | Gli screenshot in inglese e in italiano |

### La città

Il mondo di gioco misura 1600 × 900 punti e viene scalato per stare nello schermo. Ogni round costruisce una città nuova: palazzi di larghezza e altezza casuali, con i due personaggi su tetti vicino ai bordi e almeno un palazzo alto in mezzo. Ogni palazzo è disegnato con i suoi dettagli: finestre accese a caso, scale antincendio, insegne, merli, edera, neve.

I palazzi vivono in un canvas fuori schermo, insieme a una maschera che registra quali pixel sono pieni. Un'esplosione cancella un cerchio da entrambi, così il buco che vedi è anche il buco che sente la fisica.

### La grafica

Tutto è disegnato con le Canvas 2D API, a strati:

1. Cielo e sfondo lontano, con una città a media distanza.
2. Elementi in movimento sullo sfondo: aurora, dirigibile, strega, drago.
3. I palazzi distruttibili, con uno strato additivo a parte per la luce delle finestre.
4. Personaggi, bonus, colpi e particelle.
5. Nebbia, luci sfocate, correzione colore e vignettatura.

La camera segue l'azione: a inizio round parte zoomata, dà un colpo a ogni esplosione e si avvicina piano a chi va al tappeto.

### I suoni

Musica ed effetti sono sintetizzati con la Web Audio API. Ogni mondo ha un piccolo sequencer con i suoi accordi, la sua melodia, il suo tempo e i suoi strumenti, più un riverbero condiviso. Lanci, esplosioni, bonus, scudi, atterraggi e transizioni hanno ognuno il suo suono.

### Le lingue

Il gioco è in italiano e in inglese. La lingua si sceglie in quest'ordine: il parametro `?lang=it` o `?lang=en` nell'indirizzo, la scelta salvata, la lingua del browser. Se il browser non è in italiano, il gioco parte in inglese.

Nel codice i testi sono scritti in italiano, e il dizionario `EN` all'inizio dello script contiene le traduzioni. La funzione `_T()` restituisce la versione giusta. Il cambio avviene al volo, dalla schermata di caricamento o dal menu, senza ricaricare la pagina: nomi dei mondi, personaggi, bonus e tutti i messaggi cambiano insieme.

### Effetti e accessibilità

Menu, pulsanti e schermate sono animati con il CSS: card che si inclinano in 3D sotto il mouse, selettori con un indicatore che scivola, onde al tocco, annunci che si compongono lettera per lettera. Se il dispositivo chiede di ridurre il movimento, quasi tutte le animazioni si spengono, e con loro i movimenti della camera e le transizioni.

### Dati salvati

Viene salvata solo la lingua scelta, nella memoria del browser, sul tuo dispositivo. Il gioco non ha un server e non manda nulla a nessuno. Per scaricare i font, il browser contatta Google Fonts.

## Schermi e telefoni

Il menu cambia forma con lo schermo: su un telefono in verticale le opzioni si impilano, in orizzontale il titolo si rimpicciolisce così tutto sta in una schermata. Durante la partita il pannello in alto diventa più compatto.

<img src="immagini/telefono-verticale.jpg" alt="Il menu su un telefono in verticale" width="300">

Il campo di battaglia è molto più grande in orizzontale, quindi su un telefono in verticale il gioco suggerisce di ruotarlo. Si può comunque giocare lo stesso.

![Una partita su un telefono in orizzontale](immagini/telefono-orizzontale.jpg)

## Provarlo in locale

Basta un piccolo server web:

```bash
git clone https://github.com/Chircoff/skyline-showdown.git
cd skyline-showdown
python3 -m http.server 8000
```

Poi apri `http://localhost:8000`. Senza connessione a internet il gioco funziona lo stesso, con i font di sistema.

Il sito è servito da GitHub Pages: ogni modifica al ramo `main` va online da sola poco dopo.

---

Un progetto per hobby. Ispirato a Gorillas, il gioco d'artiglieria che usciva con MS-DOS; tutta la grafica, i personaggi e la musica qui sono originali.
