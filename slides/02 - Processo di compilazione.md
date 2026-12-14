# Processo di compilazione

## Compilazione
![Processo di compilazione](./images/compilazione.avif)

Parole chiave:
* **Codice sorgente**: file di testo che contiene il software scritto dallo sviluppatore
* **File oggetto**: file binario che contiene codice macchina corrispondente al programma C originale più informazioni simboliche
* **File eseguibile**: file binario che contiene il codice macchina pronto per l'esecuzione su una specifica architettura
* **Linker**: programma per unire più file oggetto con eventuali librerie esterne per ottenere il file eseguibile


Direttiva per eseguire solamente il preprocessore
```shell
$ gcc -E helloworld.c
```

Direttiva per disabilitare la fase di linking e produrre file oggetto (.o)
```shell
$ gcc -c helloworld.c
$ file helloworld.o
helloworld.o: Mach-O 64-bit object x86_64
```

Direttiva per compilazione completa
```shell
$ gcc helloworld.c -o helloworld
$ file helloworld
helloworld: Mach-O 64-bit executable x86_64
```

## Messaggi di errore
Gli *errori* causano il fallimento della compilazione del programma

I *warning* segnalano possibili problemi. Di norma non bloccano la compilazione; un'opzione come `-Werror` li tratta come errori. Il testo dei messaggi dipende dal compilatore.

```c
#include <stdio.h>

int main() {
  printf("Hello, World!\n");
  return 0
}
```

```shell
error: expected ';' after return statement
```

## makefile
Per gestire la compilazione di un progetto C complesso si fa uso di strumenti ausiliari (ad es. make). GNU make cerca nella directory corrente *GNUmakefile*, *makefile* o *Makefile*, in quest'ordine.

Per una regola di compilazione, `make` ricostruisce il target se manca o se una delle dipendenze dichiarate è più recente del target.

```make
helloworld: helloworld.c
	gcc -Wall -o helloworld helloworld.c
```

*make* supporta l'utilizzo di variabili e simboli speciali:
* $(CC) : variabile che contiene il comando di compilazione (default: cc)
* $(CFLAGS): variabile che contiene le opzioni di invocazione del compilatore
* $@ : metacarattere che viene sostituito con il target (helloworld)
* $^ : metacarattere che viene sostituito con le dipendenze (helloworld.c)

```make
CC=gcc
CFLAGS=-Wall -g

helloworld: helloworld.c
	$(CC) $(CFLAGS) -o $@ $^

.PHONY: clean
clean:
	rm -f helloworld
```

## CMake
CMake genera i file per lo strumento di build scelto, per esempio un Makefile per Make o un file `build.ninja` per Ninja.

CLion supporta CMake (https://cmake.org/). Il file che descrive il progetto e i target di compilazione è chiamato *CMakeLists.txt*.

Esempio di *CMakeLists.txt*:

```cmake
cmake_minimum_required(VERSION 3.15)
project(hello C)
set(CMAKE_C_FLAGS "-Wall -Wconversion -Wformat")
set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

add_executable(hello main.c)
target_link_libraries(hello m)
```

* **project(hello C)**: nome del progetto, linguaggio
* **set(CMAKE_C_FLAGS "-Wall -Wconversion -Wformat")**: opzioni di compilazione
* **set(CMAKE_C_STANDARD 99)**: standard C99
* **target_link_libraries(hello m)**: configura il linker per collegare libreria matematica (m)




## Preprocessore
Il preprocessore svolge una fase del processo di compilazione e può anche essere invocato separatamente. Lo si può immaginare come una procedura di manipolazione di testo: l'input è codice sorgente e l'output è codice sorgente preprocessato.

Le direttive vengono elaborate prima della compilazione vera e propria e non diventano istruzioni del programma eseguibile.

Per mostrare/salvare solo l’output del preprocessore si può usare:

```shell
$ gcc -E helloworld.c
```

Il simbolo *#* (diesis, cancelletto, o hash) precede tutte le operazioni che vengono gestite dal *preprocessore*:

```c
#include <stdio.h>

int main(){
    printf("Hello, World!\n");
    return 0;
}
```

## Direttiva #include
Aggiunge codice sorgente presente in file esterni. Utilizzata di solito con file header con estensione .h

```c
#include <stdio.h>
#include "mymath.h"
```

Il preprocessore genera un file sorgente in cui la direttiva *#include <stdio.h>* è sostituita dal contenuto dell'intero file indicato (/usr/include, /usr/local/include)

```shell
$ cat /usr/include/stdio.h
```

Un utilizzo tipico della direttiva include consiste nell'utilizzare funzioni definite in file esterni. Ad esempio, all'interno del file mymath.h posizioniamo i prototipi delle funzioni:

```c
unsigned mypow(unsigned int base, unsigned int exp);
```

All'interno del file mymath.c posizioniamo le implementazioni delle funzioni e includiamo mymath.h in cui potremmo aver definito costanti utili:

```c
#include "mymath.h"

unsigned mypow(unsigned int base, unsigned int exp) {
    unsigned int result;
    for (result = 1; exp > 0; exp--) {
        result *= base;
    }
    return result;
}
```

All'interno del file main.c includiamo mymath.h ed utilizziamo le funzioni definite al suo interno:

```c
#include <stdio.h>
#include "mymath.h"

int main(){
    unsigned int base=3,exp=5;
    printf("%u^%u=%u\n", base, exp, mypow(base, exp));
    return 0;
}
```

Configuriamo CMake per costruire un unico file eseguibile (i.e., main) a partire da due file sorgenti (i.e., main.c mymath.c)

```cmake
cmake_minimum_required(VERSION 3.17)
project(mymath C)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
set(CMAKE_C_FLAGS "-Wall -Wconversion -Wformat")

add_executable(main main.c mymath.c)
```

## Direttiva #define
La direttiva `#define INPUT OUTPUT` definisce una macro: il preprocessore espande il token `INPUT` in `OUTPUT` dove la definizione è attiva. Non sostituisce parti di identificatori né testo tra virgolette.

*Attenzione: #define non definisce variabili e/o funzioni globali!*

```c
#define INPUT OUTPUT
```

```c
#include <stdio.h>
#define MAX 10

int main() {
    printf("Il valore massimo è %d\n", MAX);
    return 0;
}
```

Il valore di sostituzione può anche essere parametrico. 

*Attenzione: N non è una funzione!*


```c
#define N(x) (10 * (x))
int main(){
    int a = N(5);
    return 0;
}
```

E' importante utilizzare in modo opportuno le parentesi per evitare problemi di priorità! Una definizione robusta si ottiene mettendo tra parentesi sia gli argomenti da sostituire che la macro stessa.

Definizione debole:

```c
#define SQUARE(a) a*a

SQUARE(3);  // Sostituito in 3*3 -> 9
SQUARE(1+2) // Sostituito in 1+2*1+2 -> Output:5
```

Definizione con precedenza protetta:

```c
#define SQUARE(a) ((a)*(a))

SQUARE(3);  // Sostituito in (3)*(3) -> 9
SQUARE(1+2) // Sostituito in (1+2)*(1+2) -> 9
```

`SQUARE` usa il suo argomento due volte. Passa espressioni senza effetti collaterali; se vuoi che l'argomento venga valutato una sola volta, usa una funzione.

## Direttiva #undef
La direttiva #define non ha scope: legge i sorgenti e opera in modo sequenziale dall’inizio alla fine del file sorgente.

Per eliminare una definizione è necessario utilizzare la direttiva #undef in modo esplicito.

```c
#include <stdio.h>

int main(void) {
#define MAX 128
    printf("%d\n", MAX);
#undef MAX
    printf("%d\n", MAX);    /* Errore! MAX non è più definita */
}
```

## Direttiva #if
Il preprocessore non può valutare il contenuto di variabili o di codice a runtime. Le uniche *variabili* nel preprocessore sono quelle definite attraverso la direttiva #define. E' possibile abilitare o disabilitare porzioni di codice attraverso le direttive #if, #ifdef, #ifndef.

Esempio: utilizzando define possiamo definire l'architettura di riferimento.

```c
#include <stdio.h>

#define AMD64 1
#define I386 2
#define ARCH AMD64

int main(void) {
#if (ARCH == AMD64)
    printf("amd64\n");
#else
    printf("i386\n");
#endif
}
```

Esempio: message(S) stampa il messaggio solo se la MACRO DEBUG è definita.

```c
#include <stdio.h>

#define DEBUG

#ifdef DEBUG
#define message(S) printf(S)
#else
#define message(S)
#endif

int main(void) {
    message("Hello world!");
}
```

Esempio: per evitare errori dovuti ad inclusioni multiple dello stesso file header (.h) vengono utilizzate le *include guards*. Il file viene incluso solo se la direttiva *MYMATH_H* non è definita.

```c
/* mymath.h with include guards */
#ifndef MYMATH_H
#define MYMATH_H

unsigned mypow(unsigned, unsigned);

#endif // MYMATH_H
```


## Compilazione Multi-File

Nei progetti reali, il codice viene suddiviso in più file per:

* **Organizzazione**: separare la logica in moduli (es. matematica, I/O, grafica)
* **Riutilizzo**: un modulo può essere usato in più programmi
* **Compilazione più veloce**: se modifichi solo un file, puoi ricompilarlo senza rifare tutto

```
progetto/
│
├─ main.c       # contiene la funzione main()
├─ mymath.c     # implementazione delle funzioni matematiche
├─ mymath.h     # prototipi delle funzioni e costanti
```

---

### File Header `mymath.h`

I file `.h` contengono **dichiarazioni** e prototipi di funzioni.

```c
#ifndef MYMATH_H
#define MYMATH_H

unsigned int mypow(unsigned int base, unsigned int exp);

#endif // MYMATH_H
```

**Spiegazione:**

* `#ifndef / #define / #endif` → **include guard**, evita inclusioni multiple
* Solo dichiarazione della funzione, **nessuna implementazione**


### File sorgente `mymath.c`

```c
#include "mymath.h"

unsigned int mypow(unsigned int base, unsigned int exp) {
    unsigned int result = 1;
    for (unsigned int i = 0; i < exp; i++) {
        result *= base;
    }
    return result;
}
```

**Spiegazione:**

* Include il file header con `#include "mymath.h"`
* Contiene l’**implementazione** della funzione `mypow`
* Questo file verrà compilato in un file oggetto `.o`

---

### `main.c`

```c
#include <stdio.h>
#include "mymath.h"

int main() {
    unsigned int base = 3, exp = 5;
    unsigned int result = mypow(base, exp);
    printf("%u^%u = %u\n", base, exp, result);
    return 0;
}
```

**Spiegazione:**

* Include il file header per conoscere i prototipi delle funzioni
* Contiene la funzione `main()`
* Chiama `mypow` definita in `mymath.c`

---

### Compilazione multi-file con GCC

```shell
# Compilazione separata in file oggetto (.o)
$ gcc -c main.c      # genera main.o
$ gcc -c mymath.c    # genera mymath.o

# Linking dei file oggetto in un eseguibile
$ gcc main.o mymath.o -o main

# Esecuzione
$ ./main
3^5 = 243
```

```mermaid
flowchart TD
    A[main.c] --> B[main.o]
    C[mymath.c] --> D[mymath.o]
    B --> E[Linker]
    D --> E
    E --> F[main]
```

**Spiegazione:**

1. `-c` → produce **file oggetto** senza linking
2. `main.o` e `mymath.o` → contengono codice macchina parziale
3. `gcc main.o mymath.o -o main` → **linking**: unisce i file oggetto in un eseguibile
4. Se modifichi solo `mymath.c`, puoi ricompilarlo senza ricompilare `main.c`

---

### Compilazione multi-file con make

```make
CC=gcc
CFLAGS=-Wall -g

all: main

main: main.o mymath.o
	$(CC) $(CFLAGS) -o $@ $^

main.o: main.c mymath.h
	$(CC) $(CFLAGS) -c main.c

mymath.o: mymath.c mymath.h
	$(CC) $(CFLAGS) -c mymath.c

clean:
	rm -f *.o main
```

**Spiegazione:**

* `all: main` → target predefinito
* Le **dipendenze** indicano quando ricompilare i file
* `$@` → target (main), `$^` → dipendenze (main.o mymath.o)
* `clean` → elimina file oggetto ed eseguibile

---

### Compilazione multi-file con CMake

```cmake
cmake_minimum_required(VERSION 3.15)
project(mymath C)
set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
set(CMAKE_C_FLAGS "-Wall -Wconversion -Wformat")

add_executable(main main.c mymath.c)
```

**Spiegazione:**

* CMake gestisce automaticamente le dipendenze e il linking
* Basta specificare tutti i file sorgente con `add_executable`

## Esercizio di fine sessione (5–10 minuti)

1. Salva l'esempio `Hello, World!` senza il punto e virgola dopo `return 0` in `helloworld.c`. Compilalo con `gcc -std=c99 -Wall -Wextra helloworld.c -o helloworld` e individua l'errore nel sorgente.
2. Correggilo e usa `gcc -std=c99 -c helloworld.c` per produrre `helloworld.o`. Quale fase hai saltato?
3. Crea l'eseguibile con `gcc helloworld.o -o helloworld` ed eseguilo con `./helloworld`.
