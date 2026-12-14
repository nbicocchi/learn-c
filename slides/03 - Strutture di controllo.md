# Strutture di controllo
Il paradigma di programmazione strutturata consente di dirigere il flusso delle istruzioni a tempo di esecuzione, in base allo stato del programma.

Il programmatore può predisporre molteplici blocchi di istruzioni da eseguire alternativamente, o ripetutamente, in base al soddisfacimento di determinate condizioni.

A parte alcune minime differenze sintattiche, queste istruzioni sono simili a quelle che si possono trovare nella maggior parte dei linguaggi.

Costrutti **condizionali**:
  * **if** 
  * **switch-case**

Costrutti **iterativi**:
  * **while**
  * **do-while**
  * **for**


## Costrutto if

```c
if (espressione) {
    istruzione1;
}
```

```c
if (espressione) {
    istruzione1;
} else {
    istruzione2;
}
```

```c
if (espressione1) {
    istruzione1;
} else if (espressione2) {
    istruzione2;
} else {
    istruzione3;
}
```

* Operatori di confronto: < , > , == , != , >= , <=
* Operatori logici: AND (&&), OR (||), NOT (!)

Il costrutto *if* accetta espressioni di tipo scalare: zero significa falso, un valore diverso da zero significa vero. In C99, il tipo booleano è `_Bool`; includendo `<stdbool.h>` si può usare il nome `bool`.

Alcuni esempi di seguito:

```c
#include <stdio.h>
        
int main() {
    int a = 5;
    if (a < 0) {
        printf("a < 0\n");
    } else {
        printf("a >= 0\n");
    }
}
```

```c
#include <stdio.h>

int main() {
    int a = 5;
    if (a < 0) {
        printf("a < 0");
    } else if (a < 10) {
        printf("0 <= a < 10");
    } else if (a < 20) {
        printf("10 <= a < 20");
    } else {
        printf("a >= 20");
    }
}
```

```c
#include <stdio.h>

int main() {
    int a = 5, b = -2;
    if (a > 0) {
        if (b > 0) {
            printf("a>0, b>0\n");
        }
    }
}
```

```c
#include <stdio.h>

int main() {
    int a = 5, b = -2;
    if ((a > 0) && (b > 0)) {
        printf("a>0, b>0\n");
    }
}
```

## Operatore \?
L'operatore condizionale *?:* permette di scegliere fra due espressioni in forma compatta; non garantisce maggiore efficienza rispetto a un if equivalente.

```text
espressione1 ? espressione2 : espressione3
```

L'operatore valuta la condizione e poi una sola delle due alternative. Il valore dell'alternativa scelta, convertito al tipo dell'espressione, è il risultato. Un `if` può esprimere la stessa scelta quando l'obiettivo è eseguire un'istruzione:

```c
if (espressione1) {
  espressione2;
} else { 
  espressione3;
}
```

Ad esempio:

```c
int max = (a > b) ? a : b;
```

equivale alla scrittura (assai più prolissa!) seguente:

```c
int max;
if (a > b) {
    max = a;
} else {
    max = b;
}
```


## Costrutto switch-case
Lo switch consente di implementare decisioni multiple confrontando il risultato di un'espressione di tipo intero, incluse le enumerazioni, con valori costanti interi.

Il costrutto comprende un'espressione di controllo e diverse etichette *case*. L'istruzione *break*, se presente, termina lo switch; in sua assenza l'esecuzione prosegue nelle istruzioni successive (*fall-through*). L'etichetta *default* è facoltativa, gestisce i valori non elencati e non deve necessariamente essere l'ultima.

```text
switch (espressione) { 
    case costante1: istruzioni1; break;
    case costante2: istruzioni2; break;
    case costante3: istruzioni3; break;
    .... 
    default: istruzioni; break; 
}
```

Alcuni esempi di seguito:

```c
int a = 7;
switch(a) {
    case 0: printf("Eseguo il caso 0\n");
        break;
    case 3: printf("Eseguo il caso 3\n");
        break;
    case 7: printf("Eseguo il caso 7\n");
        break;
    default: printf("Caso default\n");
        break;
}
```

Eliminando le istruzioni *break* per separare i casi, cambia la semantica:
* se a == 0, vengono eseguiti i casi 0, 3, 7
* se a == 3, vengono eseguiti i casi 3, 7
* se a == 7, viene eseguito il caso 7

```c
int a = 7;
switch (a) {
    case 0: printf("Eseguo il caso 0\n");
    case 3: printf("Eseguo il caso 3\n");
    case 7: printf("Eseguo il caso 7\n");
        break;
    default: printf("Caso default\n");
        break;
}
```

## Costrutto while
`while` è un ciclo che verifica la condizione prima di ogni iterazione. Se è falsa già al primo controllo, il corpo non viene mai eseguito.

*Ogni esecuzione del blocco di istruzioni è detta ciclo o iterazione*. In ogni ciclo sono eseguite le stesse istruzioni del blocco:

```text
while ( espressione di controllo ) { 
    // blocco di istruzioni 
} 
```

Ad esempio:

```c
int i = 0;
while (i < 10) {
    printf("Il valore di i è %d\n", i);
    i = i + 1;
}
```

## Costrutto do-while
Il costrutto *do-while* è post-condizionale: prima esegue il blocco dell'iterazione e successivamente verifica la condizione. Se è vera ripete il ciclo, altrimenti passa all'istruzione successiva.

Il costrutto *do-while* può servire in tutti i casi in cui la prima iterazione deve essere eseguita a prescindere dal successo dell’istruzione di controllo.

```text
do {
    // blocco di istruzioni
} while ( espressione di controllo );
```

Ad esempio:

```c
int i = 0;
do {
    printf("Il valore di i è %d\n", i);
    i = i + 1;
} while (i < 10);
```

## Costrutto for
Il costrutto `for` riunisce in un'unica intestazione le operazioni che regolano il ciclo. Il numero di iterazioni non deve essere noto in anticipo.
* (1) inizializzazione (per esempio una dichiarazione o un assegnamento)
* (2) controllo
* (3) modifica post-ciclo

```text
for ([<espressione assegnazione>]; [<espressione controllo>];[<espressione post-ciclo>]) {
    // blocco di istruzioni
}
```

Ad esempio:

```c
for (int i = 0; i < 10; i++) {
    printf("Il valore di i è %d\n", i);
}
```

* **int i = 0**: dichiarazione con inizializzazione (eseguita una sola volta)
* **i < 10**: condizione di controllo (verificata prima di ogni ciclo)
* **i++**: modifica post-ciclo (eseguita al termine di ogni ciclo)

## Istruzione break
L'istruzione *break* interrompe le iterazioni di costrutto iterativo (*for, while, do-while*). In genere è associata a una struttura condizionale *if* per associarla al verificarsi di un evento.

Ad esempio:

```c
for (int i = 0; i < 5; i++) {
    if (i == 2) {
        break;
    }
    printf("%d ", i);
}

//Output: 0 1
```

## Istruzione continue
L'istruzione *continue* interrompe l'**iterazione corrente**, non il ciclo. Nei cicli while e do-while passa alla condizione; nel for esegue prima l'espressione di aggiornamento e poi verifica la condizione.

Ad esempio:

```c
#include <stdio.h>

int main(void) {
    for (int i = 0; i < 5; i++) {
        if (i == 2) {
            continue;
        }
        printf("%d ", i);
    }
    putchar('\n');
}

//Output: 0 1 3 4
```

## Cicli infiniti
I costrutti iterativi possono essere utilizzati anche per creare *cicli infiniti*. Spesso i cicli infiniti sono interrotti attraverso un'istruzione dedicata (*break*) posizionata all'interno del blocco di istruzioni

```c
for (;;) {
  /* istruzioni */
}
```

```c
#define TRUE 1
while (TRUE) {
    /* istruzioni */
}
```

```c
#define TRUE 1
do {
    /* istruzioni */
} while (TRUE);
```

## Istruzione goto
`goto` trasferisce il controllo a un'etichetta nella stessa funzione. Un uso possibile è raggiungere il codice comune che rilascia risorse dopo un errore.

*Edsger W. Dijkstra - Go To statement considered harmful*

```c
#include <stdio.h>

int main(void) {
    goto end;
    printf("Non eseguito\n");

end:
    printf("Fine\n");

    return 0;
}
```

## Esercizio di fine sessione (5–10 minuti)

1. Prevedi che cosa stampa l'esempio del `for` con `continue`, poi verifica.
2. Cambia la condizione perché il ciclo stampi soltanto i valori pari da `0` a `4`.
3. Scrivi un `for` che sommi i numeri da `1` a `10`. Stampa il totale dopo il ciclo e controlla che sia `55`.


