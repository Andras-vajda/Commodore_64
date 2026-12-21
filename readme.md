# Retroprogramming: Commodore 64 — Archivio sorgenti

Archivio completo dei codici sorgente, dei listati, dei binari pronti all'uso e dei progetti **CBM prg Studio** che accompagnano il volume:

> **M.A.W. 1968**, *Retroprogramming: Commodore 64 — Architettura, linguaggi, combinatoria e Assembly 6502/6510* (`Retroprogramming_C64.pdf`).

Il volume costituisce il terzo pilastro della trilogia aperta dai *Prolegomeni* (Rev. 0.91) e dall'opera madre *A Titolo Provvisorio* (`ATP.pdf`). Tutti i testi in PDF sono disponibili nella cartella pubblica su Google Drive.

* **Volumi e articoli (Google Drive):** <https://tinyurl.com/33kysmuc>

* **Repository generale (GitHub):** <https://tinyurl.com/22d3n6nt>

## Nota filologica sui sorgenti

I listati Assembly, COMAL 80 e BASIC V2 dell'Autore risalenti agli anni Ottanta qui presentati sono filologicamente fedeli agli originali. Essi sono stati recuperati direttamente dai floppy disk dell'epoca (1984–1989 circa) letti su drive 1541 mediante cavo `X1541` autocostruito e *Star Commander* in ambiente DOS, quindi importati in *CBM prg Studio* con gli stretti adattamenti sintattici indispensabili (conversione delle direttive da *Turbo Assembler*, codici di controllo schermo di *CBM prg Studio* e poco altro). Lungi dal costituire uno sterile esercizio a ritroso condotto con le competenze del terzo millennio, questi sorgenti offrono una fedele stratigrafia della *forma mentis* e dell'apprendimento dell'arte della programmazione nel momento culminante dell'home computing: una lezione concreta da trasmettere ai lettori, assieme a una genuina passione rimasta, questa sì, inalterata nei decenni.

**Postilla sul nucleo concettuale.** Le idee di base, le trasformazioni, gli invarianti, gli algoritmi e le procedure risalgono direttamente agli anni Ottanta. La presentazione matematica nel volume è naturalmente più elegante, estesa, arricchita, accorpata, resa omogenea e sviluppata in profondità grazie ai nuovi strumenti, laddove all'epoca si disponeva soltanto di *ASCII-math* (o *mAtSCII*, che dir si voglia) e di molta immaginazione. Tuttavia, la parte *core* — quella fondante — era già estremamente chiara fin dai primi *thread* su FIDOnet.

## Contenuto dell'archivio (`Retroprogramming_C64.zip`)

L'archivio raccoglie **11 cartelle** ordinate per capitolo (il Capitolo 1 è la bibliografia ragionata per il Commodore 64 e non contiene listati):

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

## Prerequisiti e indicazioni operative

I sorgenti sono pensati per l'esecuzione su **Commodore 64 reale** o tramite l'emulatore **VICE** (`x64sc`), con il supporto dei seguenti strumenti:

1. **BASIC V2 (`.bas`):**
   * Caricabili direttamente come testo in **CBM prg Studio** (oppure tokenizzabili tramite `petcat` della suite VICE) per generare i rispettivi file `.prg` eseguibili con `LOAD "...",8` e `RUN`.

2. **COMAL 80 v2.01 (`.lst`):**
   * Richiedono la cartuccia **COMAL 80 v2.01** (immagine `.crt` montabile in VICE).
   * I listati testuali `.lst` possono essere importati nell'ambiente COMAL tramite `ENTER` da file sequenziale su disco virtuale `.d64` oppure incollati/convertiti nell'emulatore.

3. **Assembly 6502/6510 (`.asm`, `.inc`, `.cbmprj`, `.lst`, `.prg`, `.d64`):**
   * I progetti di `C02_Mastercode/` e `C11_Sequenze/` sono pronti per l'apertura e la compilazione diretta in **CBM prg Studio**.
   * In `C11_Sequenze/` lo script `maked64.bat` automatizza la creazione dell'immagine disco `.d64` con i driver BASIC e i moduli binari `USR()` compilati a `$C000`.
   * In `C12_BCD/` (*Arazi–Naccache*) sono inclusi i sorgenti completi (`AN_BCD.asm`, `AN_DATA.asm`), il listato assemblato integrale con i cicli di clock (`an_bcd.lst`), l'eseguibile pronto all'uso (`AraziNaccache.prg`), l'immagine disco (`AraziNaccache.d64`, avvio con `LOAD "ANBCD",8,1` e `SYS 49152`), il binario di confronto con Horner in modo BCD (`CompareBCD.prg`), lo storico sorgente per microcontrollore ST6 (`AN_ST6225.asm`) e un `README.md` dedicato.

4. **C99 (`C10_Hanoi/hanoi.c`):**
   * Compilabile con qualsiasi compilatore conforme ISO C99, ad esempio:

     ```sh
     cc -std=c99 -O2 -Wall -Wextra -Wpedantic hanoi.c -o hanoi
     ```

   * Per abilitare la stampa passo-passo dello stato dei pioli in `HanoiByRules()`, aggiungere `-DVERBOSE`.

## Licenza

* **Codice sorgente:** distribuito sotto **MIT License** (`Copyright (c) 1990-2026 M.A.W. 1968`).
* **Testo e apparato editoriale del volume:** distribuiti sotto licenza **Creative Commons Attribuzione – NonCommerciale – CondividiAlloStessoModo 4.0 Internazionale (CC BY-NC-SA 4.0)**.