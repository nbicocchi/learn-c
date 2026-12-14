# Le funzioni
Una funzione è una sequenza di istruzioni che vengono attivate a seguito di una apposita chiamata.

Vantaggi: 
  * favoriscono modularizzazione del codice
  * favoriscono il riuso del codice (librerie) 
  * favoriscono lo sviluppo incrementale (creazione di interfacce che disaccoppiano parti di software)
  * favoriscono la leggibilità del codice
    
Svantaggi:
  * Determinazione dell’indirizzo di rientro al codice chiamante 
  * Scambio di informazioni fra funzioni e codice chiamante (passaggio di parametri)

## Dichiarazione di funzioni
Serve per segnalare al compilatore l'esistenza di una determinata funzione (e come invocarla) ma non specifica le istruzioni che compongono la funzione. La dichiarazione specifica il *prototipo* della funzione:
* il tipo ritornato
* il nome della funzione
* l'elenco dei parametri (argomenti)

La *dichiarazione* di una funzione deve sempre precedere nel sorgente la prima invocazione della stessa. La *definizione*, invece, può essere presente in un qualunque punto del sorgente o in una libreria esterna.



```c
int secondi(int h, int m, int s);
/* in fase di dichiarazione è possibile omettere il nome dei parametri */
int secondi(int, int, int);
```

## Definizione di funzioni
Una definizione è costituita da due parti:
  
* la *dichiarazione della funzione*
* il *corpo della funzione*, racchiuso tra parentesi graffe e comprendente zero o più di queste componenti:
  * dichiarazioni e definizioni di variabili
  * istruzioni
  * istruzione return

```c
/* esempio di definizione */
int secondi(int h, int m, int s) {
    return (3600 * h + 60 * m + s);
}
```

## Invocazione di funzioni
L'*invocazione* di una funzione è l'operazione con la quale si richiama l'esecuzione della funzione. Per richiamare una funzione si deve utilizzare il nome della funzione seguita dagli argomenti racchiusi da parentesi tonde e separati da virgole. Un'invocazione di funzione trasferisce il controllo alla prima istruzione della funzione stessa.

Una funzione ritorna al chiamante quando esegue `return` o raggiunge la fine del corpo. In una funzione che restituisce un valore, restituiscilo esplicitamente con `return espressione;`: se il chiamante usa un valore mai restituito, il comportamento è indefinito. In C99 `main` fa eccezione: raggiungerne la fine equivale a `return 0;`.

```c
#include <stdio.h>

int secondi(int h, int m, int s) {
    return (3600 * h + 60 * m + s);
}

int main() {
    int h=1, m=1, s=1, totale_secondi;
    totale_secondi = secondi(h, m, s);
    printf("Totale secondi: %d\n", totale_secondi);
}
```

## Tipo void
`void` indica l'assenza di un valore o di parametri:
* come tipo di ritorno, indica che la funzione non restituisce un valore;
* da solo nella lista dei parametri, indica che la funzione non accetta argomenti.

```c
#include <stdio.h>

void say_hi(void) {
    printf("Hi!\n");
}

int main() {
    say_hi();
    return 0;
}
```

## Tempo di vita delle variabili locali
Le variabili locali sono visibili nel blocco in cui sono dichiarate e nei suoi blocchi interni, salvo eventuali omonimie.

Le variabili locali ordinarie hanno durata *automatica*: ogni esecuzione del blocco ha le proprie istanze e la loro durata termina quando si esce dal blocco. Una variabile locale dichiarata `static` resta visibile solo nel suo blocco, ma vive per tutta l'esecuzione del programma.


## Variabili globali
Il C supporta anche variabili dichiarate a livello di file, comunemente dette *globali*. La loro visibilità dipende dalle dichiarazioni e dal linkage. È preferibile limitarne l'uso e le modifiche condivise.

```c
#include <stdio.h>

int a;
/* const int a; sarebbe valido, ma impedirebbe le assegnazioni successive. */

void try_modification(void){
    a = 10;
}

int main(){
    a = 5;
    try_modification(); /* a = 10 */
    printf("a=%d\n", a);
}
```

## Variabili locali static
Una variabile locale dichiarata *static* ha durata pari all'intera esecuzione del programma. Permette di mantenere uno stato fra diverse invocazioni della funzione.

```c
#include <stdio.h>

void counter(void) {
    static int count=0;
    
    count++;
    printf("count=%d\n", count);
}

int main(){
    counter(); /* count=1 */
    counter(); /* count=2 */
    
    return 0;
}
```

## Passaggio per valore (copia del valore)
Secondo la modalità del passaggio per valore *ogni funzione ha una propria zona di memoria per memorizzare i dati* (messa a disposizione solo al momento dell’effettivo utilizzo e rilasciata quando non è più necessaria).

Al momento dell’uso della funzione *i parametri sono copiati*, quindi non vi è un accesso diretto ai valori del chiamante.

```c
#include <stdio.h>

void scambia(int a, int b) {
    int tmp = a;
    a = b;
    b = tmp;
}

int main() {
    int a = 2, b = 3;
    scambia(b, a);
    printf("a=%d b=%d\n", a, b);
}
```

![Passaggio di parametri per valore](./images/passaggio_valore.avif)


## Passaggio tramite puntatori (copia dell'indirizzo)
In C i parametri sono sempre passati per valore. Passare una copia dell'indirizzo di una variabile permette alla funzione di modificarne il contenuto tramite dereferenziazione.


```c
#include <stdio.h>

void scambia(int *a, int *b) {
    int tmp = *a;
    *a = *b;
    *b = tmp;
}

int main() {
    int a = 2, b = 3;
    scambia(&b, &a);
    printf("a=%d b=%d\n", a, b);
}
```

![Passaggio per valore di due indirizzi](./images/passaggio_riferimento.avif)


## Passaggio di puntatori const
Talvolta è necessario passare alla funzione variabili di grandi dimensioni (array, matrici). Per evitare la copia della variabile si usa un puntatore alla variabile. Tuttavia, questa possibilità si scontra con il fatto che, tramite il puntatore, la funzione può modificare i dati del chiamante. Questo può determinare che un errore di implementazione nella funzione propaghi esiti non voluti. 

Si possono impedire modifiche attraverso questi parametri usando *puntatori a dati const*, distinti dai puntatori costanti.

Il seguente esempio è volutamente rifiutato dal compilatore:

```c
#include <stdio.h>

void scambia(const int *a, const int *b) {
    int tmp = *a;
    *a = *b;        /* errore di compilazione */
    *b = tmp;       /* errore di compilazione */
}

int main() {
    int a = 2, b = 3;
    scambia(&b, &a);
    printf("a=%d b=%d\n", a, b);
}
```

## Passaggio di parametri al programma principale
E' possibile passare parametri *dalla shell* ad *un programma C* utilizzando parametri opzionali della funzione main():
* `argc` è il numero di stringhe disponibili in `argv`;
* `argv` punta al primo elemento di un array di puntatori a stringhe. Se `argc > 0`, `argv[0]` normalmente identifica il programma; gli argomenti dell'utente partono da `argv[1]`. `argv[argc]` è un puntatore nullo.

```c
int main(void) {
    
}
```

```c
int main(int argc, char *argv[]) {
    
}
```

Ad esempio:

```c
#include <stdlib.h>
#include <string.h>
#include <stdio.h>

int main(int argc, char *argv[]) {
    int a;
    double b;
    char c[128];

    if (argc != 4) {
        printf("usage: %s int double char[]\n", argv[0]);
        exit(1);
    }
    
    a = atoi(argv[1]);
    b = atof(argv[2]);
    strncpy(c, argv[3], sizeof(c));
    /* secure code, guarantees that the string is null-terminated */
    c[sizeof(c) - 1] = '\0';
    printf("%d %f %s\n", a, b, c);
}
```


## Ricorsione
Una funzione è definita in modo ricorsivo se è definita in termini di se stessa. Nella definizione ricorsiva di una funzione è possibile identificare *casi base* e *casi ricorsivi*:
* I *casi base* permettono di calcolare il valore della funzione, anche se solo nei casi più semplici
* I *casi ricorsivi* permettono di calcolare la funzione mediante altre valutazioni della funzione

```c
// caso base e casi ricorsivi per il calcolo del fattoriale

n! = 1 x 2 x ... x (n-2) x (n-1) x n

n! = 1            (if n == 0) // caso base
n! = n x (n-1)!   (if n > 0)  // caso ricorsivo
```

**Tuttavia, la ricorsione ha alcuni svantaggi:**

1. **Consumo di memoria** – Di solito le chiamate ricorsive ancora attive occupano spazio sullo stack. Una ricorsione molto profonda può esaurire lo spazio disponibile.
2. **Prestazioni inferiori rispetto agli approcci iterativi** – Le chiamate di funzione hanno un overhead non trascurabile, e il costo di mantenere lo stack delle chiamate può rendere la ricorsione più lenta rispetto a un approccio iterativo equivalente.
3. **Rischio di ridondanza nei calcoli** – Il Fibonacci ricorsivo ingenuo ricalcola molte volte gli stessi valori. Memorizzare i risultati già calcolati evita queste ripetizioni. Un'eventuale ottimizzazione delle chiamate in coda riguarda invece l'uso dello stack e non è garantita dal C.

In molti casi, un approccio iterativo può essere più efficiente, evitando il rischio di stack overflow e riducendo l'overhead delle chiamate di funzione. 


### Ricorsione (fattoriale)

Gli esempi assumono n non negativo e un fattoriale rappresentabile come int: l'overflow signed non ha un risultato garantito.

```c
// implementazione fattoriale iterativa
int fatt(int n) {
    int fatt, i;
    for (i = 1, fatt = 1; i <= n; i++) {
        fatt = fatt * i;
    }
    return fatt;
}
```

```c
// implementazione fattoriale ricorsiva
int fattr(int n) {
    if (n == 0) {
        return 1;
    }
    return n * fattr(n - 1);
}
```

### Ricorsione (fibonacci)

```c
#include <stdio.h>
#include <time.h>

// implementazione fibonacci iterativa
unsigned int fibonacci(unsigned int n) {
  unsigned int x = 0, y = 1;
  for (unsigned int i = 0; i < n; i++) {
    unsigned int z = x + y;
    x = y;
    y = z;
  }
  return x;
}

// implementazione fibonacci ricorsiva
unsigned int fibonaccir(unsigned int n) {
  if (n == 0) return 0;
  if (n == 1) return 1;
  return (fibonaccir(n-1) + fibonaccir(n-2));
}

int main() {
  unsigned int n = 40;
  clock_t start;
  clock_t end;
  double duration;

  // iterative benchmark
  start = clock();
   printf("iterative benchmark: %u\n", fibonacci(n));
  end = clock();

  duration = (double) (end - start) / CLOCKS_PER_SEC;
  printf("%.5lf seconds\n", duration);

  // recursive benchmark
  start = clock();
   printf("recursive benchmark: %u\n", fibonaccir(n));
  end = clock();

  duration = (double) (end - start) / CLOCKS_PER_SEC;
   printf("%.3lf seconds\n", duration);
}
```

## Esercizio di fine sessione (5–10 minuti)

1. Prevedi che cosa stampano le due versioni di `scambia`, poi compila ciascun esempio separatamente e verifica.
2. Sostituisci i valori iniziali con `10` e `20`. In quale versione cambiano le variabili di `main`?
3. Scrivi `void raddoppia(int *n)` e chiamala due volte sulla stessa variabile, inizializzata a `3`. Il risultato deve essere `12`.
