# Retroprogramming · Commodore 64 e Assembly a 8 bit

**M.A.W. 1968**, aka András Vajda (Daniele Lanzillo)

Questo repository raccoglie i materiali che accompagnano il volume
*Retroprogramming: Commodore 64* e i tre manuali di *Introduzione alla
(retro)programmazione Assembly 8 bit*.

| Archivio | Contenuto |
| :--- | :--- |
| [`Retroprogramming_C64.zip`](#commodore-64) | Undici cartelle ordinate per capitolo, con sorgenti, listati, progetti **CBM prg Studio**, programmi e immagini disco. |
| [`ASM8bit_src.zip`](#assembly-a-8-bit) | Sorgenti e listati per MOS 6502/6510, Motorola MC6800 e MC6805, Zilog Z80. Esempi di programmazione embedded sulla scheda **grifo GPC 80F**. |

[Volumi e articoli in PDF su Google Drive](https://tinyurl.com/33kysmuc)
· [Repository generale su GitHub](https://tinyurl.com/22d3n6nt)
· [Licenza](#licenza)

## Assembly a 8 bit

I tre volumi di *Introduzione alla (retro)programmazione Assembly 8 bit*
si possono leggere indipendentemente. Chi abbia spazio sufficiente sul
tavolo provi però ad aprirli tutti e tre al capitolo 5. Ritroverà spesso
gli stessi problemi, gli stessi dati di prova e perfino gli stessi titoli
cinematografici. Cambiano i registri a disposizione, i modi di
indirizzamento e, qualche volta, l'algoritmo che conviene adottare.

| Volume | Titolo | PDF | Cartella nello ZIP |
| :--- | :--- | :--- | :--- |
| I | *La famiglia MOS / Rockwell MCS 65xx* | `ASM8_01_65xx.pdf` | `Src/65xx/` |
| II | *Le famiglie Motorola MC6800 e MC6805* | `ASM8_02_68xx.pdf` | `Src/68xx/` |
| III | *Il microprocessore Zilog Z80* | `ASM8_03_Z80.pdf` | `Src/Z80/` |

### Contenuto di `ASM8bit_src.zip`

| Cartella | Sorgenti `.asm` | Listati `.lst` | Totale |
| :--- | ---: | ---: | ---: |
| `Src/65xx/` | 28 | 29 | 57 |
| `Src/68xx/` | 25 | 28 | 53 |
| `Src/Z80/` | 45 | 45 | 90 |
| **Totale** | **98** | **102** | **200** |

Il file `.asm` contiene il sorgente. Il corrispondente `.lst` affianca
alle istruzioni gli indirizzi, i byte di codice macchina e i tempi di
esecuzione. L'archivio contiene esclusivamente file di questi due tipi.
Per seguire un esempio sulla carta basta aprire il listato con un editor
di testo e scegliere un carattere a spaziatura fissa.

Quattro esempi sono distribuiti **nel solo formato `.lst`**. La colonna
`Source` riporta anche il testo Assembly.

| File | Argomento |
| :--- | :--- |
| `Src/65xx/Ex_029.lst` | Gestione degli interrupt sul Commodore 64 |
| `Src/68xx/Ex_006_6805.lst` | Somma di due byte con risultato a 16 bit mediante `CLRA` e `ROLA` |
| `Src/68xx/Ex_013_6805.lst` | Somma packed BCD con correzione software in assenza di `DAA` |
| `Src/68xx/Ex_020_6805.lst` | Inizializzazione di `DDRA` e operazioni sui singoli bit di `PORTA` |

### Come leggere i tre manuali in parallelo

Il numero in `Ex_NNN` identifica l'esempio nell'archivio. La numerazione
dei listati a stampa segue invece l'ordine di esposizione di ciascun volume.
Per esempio, alla divisione a 16 bit corrispondono `Ex_019.asm`,
`Ex_019_6800.asm` ed `Ex_019_Z80.asm`. Nei tre libri la si trova
rispettivamente ai listati **5.19, 5.21 e 5.17**.

| Esempi | Argomento |
| :--- | :--- |
| `001–002` | Costrutti condizionali e salvataggio dei registri sul 65xx |
| `003–005` | Salvataggio del contesto, ricerca del massimo e fusione di due array ordinati |
| `006–011` | Somme a 8 e 16 bit, sommatoria di un array e sottrazione multiprecisione |
| `012–014` | Conversioni fra BCD, binario e codici di carattere, aritmetica decimale |
| `015–019` | Moltiplicazione per una costante, prodotti e divisioni con resto |
| `020` | Operazioni logiche sul 65xx, I/O sul 6805, valutazione parallela di una forma normale algebrica sullo Z80 |
| `021–025` | Visualizzazione binaria ed esadecimale, parità, CRC16-XMODEM e codice Gray |
| `026–028` | Stampa, concatenazione e copia di stringhe a lunghezza prefissa, anche con sovrapposizione nella copia |

**Una prima prova.** Si aprano i tre listati dell'esempio `010`.
La somma dei medesimi dodici byte è sempre `$04E8`. Si esaminino ora
le due locazioni consecutive a partire da `SUM`, in ordine crescente
di indirizzo.

| Processore | File | Primo byte | Secondo byte |
| :--- | :--- | :---: | :---: |
| MOS 6502/6510 | `Src/65xx/Ex_010.lst` | `E8` | `04` |
| Motorola MC6800 | `Src/68xx/Ex_010_6800.lst` | `04` | `E8` |
| Zilog Z80 | `Src/Z80/Ex_010_Z80.lst` | `E8` | `04` |

Per vedere *little endian* e *big endian* al lavoro bastano, dopo tutto,
due byte. Per confrontare anche il costo delle soluzioni si vedano le
tabelle 5.2 e 5.3 del Volume III, dedicate ai tempi di esecuzione e alla
concordanza fra i listati del trittico.

### Z80, periferiche ed esperimenti sul silicio

Nella cartella `Src/Z80/` agli esempi comuni seguono diciannove ulteriori
coppie di sorgenti e listati.

| Esempi | Contenuto |
| :--- | :--- |
| `029–034` | grifo GPC 80F, DIP-switch, LED, watchdog, paginazione della memoria, seriale, RTC, tastiera, LCD e interrupt CTC in modo 2 |
| `035` | Prefissi e cicli macchina M1 |
| `036–038` | Terminale QTP 4x6, comunicazione seriale e interrupt annidati in modo 2 |
| `039–044` | Appendice A. Rotazioni, interruzione di `LDIR`, spiazzamenti limite con IX/IY, prefissi, particolarità del silicio e registro R |
| `045` | Appendice B. Carosello a quattro stazioni su GPC 80F con QTP 4x6 |
| `046–047` | Verifica dei flag e conteggio dei byte di parità pari in un blocco di 256 byte |

Nell'ultimo esempio, `Ex_047_Z80_ParityBlock.asm`, la direttiva
`BLOCK: DS 256` riserva lo spazio per il vettore di prova. Prima
dell'esecuzione occorre scrivervi, nell'ordine, i byte da `00h` a
`FFh`. Al ritorno si dovrà leggere `80h` in `COUNT`. Dei 256 byte
possibili, esattamente 128 contengono un numero pari di bit a uno.

### Assemblaggio e collaudo

- **6502/6510.** Per gli esempi destinati al Commodore 64 si possono usare
  CBM prg Studio e VICE (`x64sc`). Controllare l'origine indicata da `*=`
  e le locazioni di pagina zero utilizzate. Le routine che invocano
  `CHROUT` a `$FFD2` si appoggiano al KERNAL del C64.
- **MC6800 e MC6805.** Scegliere l'assemblatore per la CPU indicata nel
  nome del file. I tre laboratori 6805 adottano `ORG $0400`. La colonna
  `H/C` distingue i tempi HMOS e CMOS. Per riassemblare un esempio
  presente soltanto in formato `.lst`, estrarre la colonna sorgente e
  adattare le direttive al dialetto dell'assemblatore.
- **Z80.** Distinguere le routine generali dagli esempi che accedono alle
  porte della GPC 80F. Per questi ultimi verificare la configurazione
  della scheda e delle periferiche descritta nel Volume III. Per
  `Ex_043_Z80_AppA5.asm` conta anche la variante del processore.
- **Stampa su terminale.** Negli esempi MC6800 e Z80 che definiscono
  `CHROUT` a `$FF00` o `0FF00h`, raccordare l'indirizzo e la convenzione
  di chiamata al monitor o al driver del proprio sistema. L'esempio
  `028` è un buon punto di partenza per confrontare le tre versioni.

## Commodore 64

L'archivio `Retroprogramming_C64.zip` accompagna il volume di **M.A.W. 1968**,
*Retroprogramming: Commodore 64 — Architettura, linguaggi, combinatoria e
Assembly 6502/6510* (`Retroprogramming_C64.pdf`).

Il volume costituisce il terzo pilastro della trilogia aperta dai
*Prolegomeni* (Rev. 0.91) e dall'opera madre *A Titolo Provvisorio*
(`ATP.pdf`).

### Nota filologica sui sorgenti

I listati Assembly, COMAL 80 e BASIC V2 dell'Autore risalenti agli anni
Ottanta qui presentati sono filologicamente fedeli agli originali. Essi
sono stati recuperati direttamente dai floppy disk dell'epoca (1984–1989
circa) letti su drive 1541 mediante cavo `X1541` autocostruito e
*Star Commander* in ambiente DOS, quindi importati in *CBM prg Studio*
con gli stretti adattamenti sintattici indispensabili (conversione delle
direttive da *Turbo Assembler*, codici di controllo schermo di *CBM prg
Studio* e poco altro). Lungi dal costituire uno sterile esercizio a ritroso
condotto con le competenze del terzo millennio, questi sorgenti offrono una
fedele stratigrafia della *forma mentis* e dell'apprendimento dell'arte
della programmazione nel momento culminante dell'home computing. Una
lezione concreta da trasmettere ai lettori, assieme a una genuina passione
rimasta, questa sì, inalterata nei decenni.

**Postilla sul nucleo concettuale.** Le idee di base, le trasformazioni,
gli invarianti, gli algoritmi e le procedure risalgono direttamente agli
anni Ottanta. La presentazione matematica nel volume è naturalmente più
elegante, estesa, arricchita, accorpata, resa omogenea e sviluppata in
profondità grazie ai nuovi strumenti, laddove all'epoca si disponeva
soltanto di *ASCII-math* (o *mAthSCII*, che dir si voglia) e di molta
immaginazione. Tuttavia, la parte *core* — quella fondante — era già
estremamente chiara fin dai primi *thread* su FIDOnet.

### Contenuto di `Retroprogramming_C64.zip`

Le **11 cartelle** seguono l'ordine dei capitoli. Il Capitolo 1 è la
bibliografia ragionata per il Commodore 64 e non contiene listati.

| Cartella | Capitolo del volume | Linguaggi / Strumenti | File principali |
| :--- | :--- | :--- | :--- |
| `C02_Mastercode/` | Cap. 2 — *Mastercode BASIC Extender* | Assembly 6510 (CBM prg Studio) | `BasicExt.cbmprj`, `be20.asm`, `bas_hdr.inc`, `basic.inc`, `be20.inc`, `kernal.inc`, `be20_loader_excerpt.asm`, `be20_bugfix_excerpt.asm`, `leggimi.txt` |
| `C03_COMAL/` | Cap. 3 — *COMAL: la strana storia di un linguaggio dimenticato* | COMAL 80 v2.01, BNF | `permute.lst`, `quicksort.lst`, `queens.lst`, `bnf_meta.bnf` |
| `C04_Knight/` | Cap. 4 — *Il giro del cavallo* | CBM BASIC V2 | `knight.bas` |
| `C05_Hymns/` | Cap. 5 — *«1: I numeri dei salmi»* | CBM BASIC V2, COMAL 80 v2.01 | `hymns_orig.bas`, `hymns_alt.bas`, `hymns.lst` |
| `C06_Sarah/` | Cap. 6 — *«11: Il numero di Sarah»* | CBM BASIC V2, COMAL 80 v2.01 | `sarah_orig.bas`, `sarah_alt.bas`, `sarah.lst` |
| `C07_Computer/` | Cap. 7 — *«46: COMPUTER»* | CBM BASIC V2, COMAL 80 v2.01 | `computer_orig.bas`, `computer_alt.bas`, `computer3.lst` |
| `C08_Marriage/` | Cap. 8 — *«Cielo... mio marito!»* | COMAL 80 v2.01 | `marriage.lst` |
| `C09_Scooter/` | Cap. 9 — *«A scuola in scooter»... con COMAL* | COMAL 80 v2.01 | `scooter.lst` |
| `C10_Hanoi/` | Cap. 10 — *Le torri di... «ahinoi!»* | COMAL 80 v2.01, ISO C99 | `hanoi.lst`, `hanoi.c`, `hanoi_fixedpeg_patch.c` |
| `C11_Sequenze/` | Cap. 11 — *Binario... triste e solitario* | CBM BASIC V2 + `USR()` / Assembly 6510 | Progetti `ThueMorse/`, `BaumSweet/`, `RudinShapiro/`, `Kolakoski/`, listati `.lst` / `.bas`, `maked64.bat`, `Sequenze.zip` |
| `C12_BCD/` | Cap. 12 — *Arazi–Naccache sul Commodore 64* | Assembly 6502/6510 (NMOS), Assembly ST6 | `AN_BCD.asm`, `AN_DATA.asm`, `an_bcd.lst`, `AraziNaccache.prg`, `AraziNaccache.d64`, `CompareBCD.prg`, `AN_ST6225.asm`, `README.md` |

### Prerequisiti e indicazioni operative per il Commodore 64

I programmi per Commodore 64 si possono eseguire sulla macchina reale
oppure tramite l'emulatore **VICE** (`x64sc`).

**BASIC V2.** I file `.bas` possono essere caricati come testo in
**CBM prg Studio** oppure tokenizzati con `petcat` della suite VICE per
generare i rispettivi file `.prg`, eseguibili con `LOAD "...",8` e `RUN`.

**COMAL 80 v2.01.** Occorre la cartuccia **COMAL 80 v2.01** (immagine
`.crt` montabile in VICE). I listati testuali `.lst` possono essere
importati nell'ambiente COMAL tramite `ENTER` da file sequenziale su
disco virtuale `.d64` oppure incollati o convertiti nell'emulatore.

**Assembly 6502/6510.** I progetti di `C02_Mastercode/` e
`C11_Sequenze/` sono pronti per l'apertura e la compilazione diretta in
**CBM prg Studio**. In `C11_Sequenze/` lo script `maked64.bat` automatizza
la creazione dell'immagine disco `.d64` con i driver BASIC e i moduli
binari `USR()` compilati a `$C000`.

In `C12_BCD/` (*Arazi–Naccache*) sono inclusi i sorgenti completi
(`AN_BCD.asm`, `AN_DATA.asm`), il listato assemblato integrale con i cicli
di clock (`an_bcd.lst`), l'eseguibile `AraziNaccache.prg`, l'immagine disco
`AraziNaccache.d64`, il binario di confronto con Horner in modo BCD
(`CompareBCD.prg`), lo storico sorgente per microcontrollore ST6
(`AN_ST6225.asm`) e un `README.md` dedicato. Una volta montata l'immagine
disco sull'unità 8, si avvia il programma con i comandi

```basic
LOAD "ANBCD",8,1
SYS 49152
```

**ISO C99.** Dalla cartella `C10_Hanoi/` si può compilare `hanoi.c` con
un compilatore conforme allo standard ISO C99, ad esempio

```sh
cc -std=c99 -O2 -Wall -Wextra -Wpedantic hanoi.c -o hanoi
```

Per abilitare la stampa passo-passo dello stato dei pioli in
`HanoiByRules()`, aggiungere `-DVERBOSE`.

## Licenza

- **Codice sorgente** — MIT License. Copyright (c) 1990-2026 M.A.W. 1968.
- **Testo e apparato editoriale dei volumi** — Creative Commons
  Attribuzione – NonCommerciale – CondividiAlloStessoModo 4.0
  Internazionale ([CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)).
