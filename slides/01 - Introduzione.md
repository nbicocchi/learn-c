# Introduzione

## Cos’è un computer

* Un computer esegue istruzioni seguendo **sequenze precise**
* Tre componenti principali:

  1. **CPU (Central Processing Unit)** → esegue operazioni aritmetiche/logiche
  2. **Memoria** → contiene dati e programma
  3. **Periferiche** → tastiera, schermo, dischi…
* Il compilatore traduce il programma in istruzioni macchina. Una riga di C può corrispondere a più istruzioni, a una sola o a nessuna se l'operazione può essere eliminata.

---

## Registri CPU

* I registri sono **memoria velocissima dentro la CPU**, molto più rapida della RAM
* Funzioni principali:

  * Contengono dati temporanei per operazioni
  * Memorizzano risultati intermedi
* Tipi principali:

  * **Registri generali:** EAX, EBX, RAX, RBX… (usati per calcoli)
  * **Stack pointer (SP):** indica la cima dello stack
  * **Base pointer (BP / EBP / RBP):** punto di riferimento per variabili locali e parametri
  * **Instruction pointer (IP / RIP):** indica la prossima istruzione da eseguire

---

## Dal codice C all’istruzione macchina

```c
int a = 5;
int b = 10;
int c = a + b;
```

* Passaggio del compilatore:

  1. C → **Assembly** (istruzioni simboliche vicine al processore)
  2. Assembly → **istruzioni macchina** 

* Una possibile traduzione illustrativa su x86-64 (il compilatore potrebbe calcolare direttamente `15`):

```asm
mov eax, 5    ; metti 5 in registro EAX
mov ebx, 10   ; metti 10 in registro EBX
add eax, ebx  ; somma EAX + EBX → risultato in EAX
```

* Ogni istruzione sarà eseguita dal **ciclo fetch-decode-execute**

---

## Ciclo fetch-decode-execute

1. **Fetch:** CPU legge l’istruzione dalla memoria (RAM o cache L1)
2. **Decode:** l’unità di controllo interpreta cosa fare
3. **Execute:** ALU o unità di controllo esegue operazione (somma, confronto, spostamento)
4. **Write-back:** risultato scritto in registro o memoria

**Esempio concreto:**

* `c = a + b;`

  1. Fetch: prendi `add eax, ebx`
  2. Decode: istruzione di somma tra registri
  3. Execute: ALU calcola 5 + 10
  4. Write-back: risultato (15) in EAX

---

## Memoria

Schema semplificato di un processo su un sistema comune: il C non impone questa disposizione né che parametri e variabili locali siano sempre materializzati sullo stack; il compilatore può usare registri o eliminare oggetti non necessari.

```text
+---------------------------+  <- Indirizzi alti
| Stack                     |
|  - Record di attivazione  |
|  - Variabili locali       |
|  - Indirizzo di ritorno   |
+---------------------------+
| Heap                      |  
|  - Memoria dinamica       |
|  - malloc/free            |
+---------------------------+
| Dati statici / globali    |
|  - Variabili globali      |
|  - Variabili statiche     |
+---------------------------+
| Codice / text             |
|  - Istruzioni macchina    |
+---------------------------+  <- Indirizzi bassi

```


## Stack

* Memoria **automatica e temporanea**
* Contiene **stack** di record di attivazione

* Un record di attivazione può contenere:

  1. **Parametri della funzione**
  2. **Indirizzo di ritorno:** dove tornare al termine della funzione
  3. **Variabili locali**
  4. (Opzionale) salvataggio dei registri usati

```c
#include <stdio.h>

int multiply(int a, int b) {
    int result = a * b;
    return result;
}

int sumAndMultiply(int x, int y) {
    int s = x + y;
    int m = multiply(x, y);
    return s + m;
}

int main() {
    int a = 2;
    int b = 3;
    int c = sumAndMultiply(a, b);
    printf("%d\n", c);
    return 0;
}
```

```mermaid
graph TD
subgraph Stack [Stack LIFO - cima in alto]
frame3["Frame funzione multiply
  ------------------------
Return Address: sumAndMultiply
Parametri: a=2, b=3
Variabili locali: result=?
Salvataggio registri: EAX=?, EBX=?"]

frame2["Frame funzione sumAndMultiply
------------------------
Return Address: main
Parametri: x=2, y=3
Variabili locali: s=?, m=?
Salvataggio registri: EAX=?, EBX=?"]

frame1["Frame funzione main
------------------------
Return Address: ---
Parametri: ---
Variabili locali: a=2, b=3, c=?
Salvataggio registri: EAX=?, EBX=?"]
end

frame3 --> frame2
frame2 --> frame1
```

---

## Heap – Memoria dinamica

* L’heap è una zona dello **spazio di indirizzamento del processo** usata per allocare memoria **durante l’esecuzione del programma**.
* A differenza dello **stack**, la memoria allocata nell’heap **non viene rimossa automaticamente** quando una funzione termina.
* Viene utilizzata per:

  * Dati di **grande dimensione**
  * Strutture con **durata variabile**
  * Strutture che devono sopravvivere alla funzione che le ha create (es. array dinamici, liste collegate, oggetti complessi)

--- 

```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *array = malloc(5 * sizeof *array);  // allocazione di 5 interi
    if (array == NULL) {
        printf("Errore allocazione memoria\n");
        return 1;
    }

    for(int i=0; i<5; i++) {
        array[i] = i * 2;  // scrive direttamente in heap
    }

    free(array);  // libera la memoria
    return 0;
}
```

* `malloc` richiede all'allocatore uno spazio sufficiente per 5 interi
* L'indirizzo iniziale del **blocco allocato** viene salvato nel puntatore `array`
* Accesso: `array[i]` → viene calcolato l'indirizzo relativo all'inizio del blocco, non all'inizio dell'intero heap
* `free(array)` libera la memoria per riutilizzo futuro

---

```
Stack:
+-----------------+
| Record main()   |
| array (puntatore) --> indirizzo heap
+-----------------+

Heap:
+-------------------------+
| array[0]                |
| array[1]                |
| array[2]                |
| array[3]                |
| array[4]                |
+-------------------------+
```

* Nel modello illustrato, lo **stack** contiene il puntatore `array` (indirizzo iniziale del blocco allocato)
* Lo **heap** contiene i dati reali (array di 5 interi)
* La CPU accede ai dati usando l'indirizzo contenuto nel puntatore, che può anche essere conservato in un registro.

---

## Puntatori e indirizzi

* Una variabile puntatore può contenere l'indirizzo di un oggetto, per esempio di un'altra variabile.
* Attraverso un puntatore valido possiamo accedere all'oggetto a cui si riferisce.

```c
int a = 5;      // variabile normale
int* p = &a;    // p contiene l'indirizzo di a
*p = 10;        // scrive direttamente a quell'indirizzo
```

1. `a` viene inizializzata a `5`.
2. `&a` produce l'indirizzo di `a`, con cui viene inizializzato `p`.
3. `*p = 10;` scrive `10` nell'oggetto a cui punta `p`, cioè `a`.

Lo schema mostra una possibile disposizione sullo stack. Il compilatore può ottenere lo stesso risultato usando registri o eliminando le operazioni intermedie.

Dopo questa operazione, la variabile `a` vale `10`.

```
Stack:
+-------+
| a = 10|  <- indirizzo: 0x7ffee...
+-------+
| p     |  <- contiene: 0x7ffee... (indirizzo di a)
+-------+

Operazione *p = 10:
1. CPU legge p → ottiene 0x7ffee...
2. Scrive 10 nell'indirizzo 0x7ffee...
3. a vale ora 10
```

---

## Il linguaggio C
È un linguaggio di programmazione general-purpose progettato inizialmente da Dennis Ritchie dei Bell Laboratories e implementato nel 1972. Inventato per sopperire ai limiti del linguaggio B e BCPL.

Viene considerato un linguaggio di **basso livello**:
* Linguaggi di **alto livello**: gestione automatica della memoria, oggetti, stream, stringhe, collections...). Esempi: Python, Java, Javascript, C#, Dart, Kotlin
* Linguaggi di **basso livello**: gestione manuale della memoria e astrazioni semplici (tipi di dati, funzioni,
  strutture dati), parziale visibilità architetturale. Esempi: C, Rust
* Linguaggi vicini all'hardware: assembly per descrivere istruzioni di una specifica architettura; VHDL è invece un linguaggio di descrizione dell'hardware, non un linguaggio per programmare la CPU.

I linguaggi sono creature vive e vengono migliorati periodicamente. La possibilità di utilizzare certe funzionalità del C dipende strettamente dal supporto del compilatore:

  * 1972: sviluppo del linguaggio C da parte di Dennis Ritchie
  * 1983: l'American National Standards Institute (ANSI) avvia la standardizzazione del C
  * 1989: definizione dello standard [C89](https://en.wikipedia.org/wiki/ANSI_C#C89) 
  * 1999: definizione dello standard [C99](https://en.wikipedia.org/wiki/C99) 
  * 2011: definizione dello standard [C11](https://en.wikipedia.org/wiki/C11_(C_standard_revision))
  * 2018: definizione dello standard [C17](https://en.wikipedia.org/wiki/C17_(C_standard_revision))



## Caratteristiche del C

E' la lingua franca per gli sviluppatori. Implementazioni di nuovi algoritmi, ad esempio, sono spesso divulgate inizialmente solo in C. E' anche il linguaggio in cui si descrive spesso il comportamento della macchina. **Evita superstizione!**

Il linguaggio è pensato per essere **efficiente**: lo sviluppatore ha il controllo completo su quello che succede. Tuttavia: commettere errori è facile e subdolo: il compilatore non rileva gli errori con la completezza delle alternative più recenti (e.g., Java). Inoltre, gli errori possono produrre conseguenze gravi in termini di sicurezza e integrità del sistema non esistendo una virtual machine (*sandbox*).

* **Procedurale**: il programma è un insieme di *procedure* (funzioni). Non esiste supporto a strutture modulari più complesse come classi ed oggetti.
* **Compilato**: il codice sorgente deve essere trasformato in linguaggio macchina da un compilatore (e.g., gcc) *prima di essere eseguito*.
* **Tipizzato**: ogni variabile ha un tipo dichiarato. Il C consente conversioni implicite ed esplicite tra alcuni tipi, secondo regole definite dal linguaggio.




## Ambito di utilizzo del C

* Sistemi operativi (ad es. componenti dei kernel di Windows, Linux, macOS, iOS e Android)
* Sistemi embedded (e.g., Arduino)
* Database (e.g., MySQL, MS SQL Server, and PostgreSQL)
* Linguaggi di programmazione (e.g., Python)
* Librerie e routine ad alte prestazioni (ad es. componenti di NumPy e codice compilabile in WebAssembly)
* Componenti di motori grafici 3D; Unreal Engine usa principalmente C++, linguaggio distinto dal C
* Software per telecomunicazioni (e.g., openWrt)
* Software di controllo per processi industriali (e.g., PLC)


## Ambienti di sviluppo
*Gli ambienti di sviluppo integrato – o IDE, Integrated Development Environment – sono strumenti fondamentali per il lavoro di un programmatore. Esistono una varietà di ambienti di sviluppo, dai più complessi ed articolati, fino a semplici editor di testo affiancati ad un compilatore.*

* CLion
* Visual Studio
* Eclipse
* Sublime text
* Vim


## Funzione *main()*
In un normale programma C eseguito da un sistema operativo, l'ambiente di esecuzione chiama `main` dopo l'inizializzazione. Qui usiamo `int main(void)`, senza parametri. Restituire `0` da `main` indica che il programma è terminato con successo.

```c
#include <stdio.h>

int main(void) {
  printf("Hello, World!\n");
  return 0;
}
```

## Commenti

I commenti sono porzioni di testo che non vengono considerate dal compilatore (i.e., vengono eliminati dal preprocessore). Sono utili per rendere leggibile il codice e promuovere la collaborazione fra più sviluppatori.

Come regola generale, è preferibile un commento descrittivo all'inizio di ogni funzione piuttosto che commenti brevi e sparsi.

```c
/*
 * Questo è un commento multi-linea
 * che descrive la funzione sottostante
 */
int sum(int a, int b) {
    // Questo è un commento singola-linea
    return a + b;
}
```

## Parole chiave

| **Parole chiave**                                                                  | **Utilizzo**                                                      |
| ---------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| break, case, continue, default, do, else, for, goto, if, return, switch, while     | costrutti di controllo                                            |
| char, double, enum, float, int, long, short, signed, struct, union, unsigned, void | tipi di dato semplici / strutturati                               |
| auto, const, extern, register, static, volatile                                    | modificatori di storage e qualificatori                           |
| sizeof                                                                             | operatore che ritorna la dimensione di un tipo o di una variabile |
| typedef                                                                            | definizione di tipi definiti dall'utente                          |

## Identificatori
In C un identificatore è un nome che si riferisce a funzioni, variabili, etc. definiti nel codice. 

* Non può essere una parola chiave del linguaggio
* Non può cominciare con un numero
* Può contenere qualsiasi combinazione di:
  * lettere maiuscole e minuscole
  * numeri
  * il carattere underscore (_)

Esempi **validi**: prova1, prova_1, media_pesata, totale. Evita nomi che iniziano con `_`: in alcuni contesti sono riservati all'implementazione.

Esempi **invalidi**: 1_prova, totale_%, typedef


## Variabili
Una variabile è una porzione di memoria che contiene dei dati che possono essere modificati durante l'esecuzione. Ogni variabile deve essere **dichiarata**, ovvero:
* associata a un identificatore;
* associata a un tipo.

```c
#include <stdio.h>

int main() {
    int a, b, somma;
    
    a = 10;
    b = 12;
    somma = a + b;
    printf("somma=%d\n", somma);
    return 0;
}
```

![Variabili](images/variabili.avif)

Utilizzare [PythonTutor](https://pythontutor.com/) oppure il debugger integrato per visualizzare lo stato delle variabili.

## Espressioni
Un programma C contiene dichiarazioni e istruzioni. Le istruzioni possono usare espressioni, cioè combinazioni di variabili, costanti, chiamate a funzione e operatori. Ad esempio:

```text
45 * (a + b)
delta * sqrt(abs(x1 * x2))
sqrt(a * b - c) <= 10
(c1 || c2) && c3
max = a > b ? a : b
a % b
```
Nelle condizioni, un valore scalare uguale a zero è interpretato come *falso*, un valore diverso da zero come *vero*. Gli operatori logici e di confronto producono un risultato intero pari a 0 oppure 1.

## Esercizio di fine sessione (5–10 minuti)

1. Prima di eseguire l'esempio con `a = 10` e `b = 12`, scrivi che cosa dovrebbe stampare.
2. Eseguilo, poi cambia `b` a `7` e controlla la nuova previsione.
3. Aggiungi una variabile `prodotto`, calcola `a * b` e stampa il risultato su un'altra riga.
