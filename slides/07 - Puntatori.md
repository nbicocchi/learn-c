# Puntatori

## Operazioni bit a bit

| Operator | Name             | Description                             |
|----------|------------------|-----------------------------------------|
| `&`      | AND              | Sets bit to 1 if **both** bits are 1    |
| \|       | OR               | Sets bit to 1 if **at least one** is 1  |
| `^`      | XOR              | Sets bit to 1 if bits are **different** |
| `~`      | NOT (Complement) | Inverts all bits                        |
| `<<`     | Left Shift       | Shifts bits left (multiplies by 2ⁿ)     |
| `>>`     | Right Shift      | Shifts bits right (divides by 2ⁿ)       |

Le equivalenze aritmetiche richiedono le opportune condizioni: usare unsigned per le maschere, con ampiezza dello shift non negativa e minore della larghezza del tipo promosso. Gli shift sui signed negativi e l'overflow signed non seguono in generale queste semplici equivalenze. Le rappresentazioni a 8 bit sotto sono schemi illustrativi, non la dimensione garantita di int.


### Examples

```c
int a = 6;    // 00000110
int b = 3;    // 00000011

a & b   → 2   // 00000010
a | b   → 7   // 00000111
a ^ b   → 5   // 00000101
~a      → -7  // 11111001 (in 8-bit 2's complement)
a << 1  → 12  // 00001100
a >> 1  → 3   // 00000011
```

### Use Cases

- Checking if a bit is set: `(a & (1u << n))`

```
a               10101010
1 << 3          00001000
a & (1 << 3)	10101010 & 00001000 = 00001000 (non-zero)
```

- Setting a bit: `a |= (1u << n)`

```
a               10101010
1 << 3          00001000
a | (1 << 3)    10101010 | 00001000 = 10101010  (bit 3 was already set)
```

- Clearing a bit: `a &= ~(1u << n)`

```
a               10101010
1 << 3          00001000
~(1 << 3)       11110111
a & ~(1 << 3)   10101010 & 11110111 = 10100010  (bit 3 is now cleared)
```

- Toggling a bit: `a ^= (1u << n)`

```
a               10101010
1 << 3          00001000
a ^ (1 << 3)    10101010 ^ 00001000 = 10100010  (bit 3 flipped from 1 to 0)
```

## Puntatori a void
La parola chiave *void* può essere usata per dichiarare dei puntatori che non puntano a nessun tipo di dato in particolare. 
* Un puntatore a un oggetto può essere convertito in `void *` e poi riconvertito al tipo originale. Per un puntatore a dati `const`, usa `const void *` per mantenere il qualificatore.
* Questa garanzia non si estende ai puntatori a funzione; la conversione non rende automaticamente valido dereferenziare un oggetto con un tipo incompatibile.
* Assegnare direttamente un `float *` a un `int *` viola le regole del C: il compilatore deve emettere una diagnostica.
  
```c
int value = 0;
float other = 0.0f;
void *ptr = &value;
int *i;
float *f = &other;

i = ptr;
ptr = i;

/* Incompatible pointer types assigning to 'int *' from 'float *' */
i = f;
```

Convertendo un puntatore a oggetto in `unsigned char *` si possono esaminare i byte della sua rappresentazione. Questo esempio assume byte da 8 bit, `int` e `float` da 4 byte e ordine little-endian per l'output mostrato.

```c
#include <stdio.h>

void stampa_bit(void *ptr) {
  unsigned char *byte_ptr = (unsigned char *)ptr;
  int i, j;

  printf("%p ", ptr);
  for (i = 3; i >= 0; i--) { // assuming 4 bytes (32 bits)
    for (j = 7; j >= 0; j--) { // 8 bits
      printf("%d", (byte_ptr[i] >> j) & 0x00000001);
    }
  }
  printf("\n");
}

int main(void) {
  int ints[] = {0, 1, -1, 16, -16};
  float f;

  for (int i = 0; i < 5; i++) {
    printf("%d ->   ", ints[i]);
    stampa_bit((void *)&ints[i]);

    f = (float)ints[i];
    printf("%.1f -> ", f);
    stampa_bit((void *)&f);
  }
}
```

```
0     -> 0x7fff23e60f80 00000000000000000000000000000000
0.0   -> 0x7fff23e60f78 00000000000000000000000000000000
1     -> 0x7fff23e60f84 00000000000000000000000000000001
1.0   -> 0x7fff23e60f78 00111111100000000000000000000000
-1    -> 0x7fff23e60f88 11111111111111111111111111111111
-1.0  -> 0x7fff23e60f78 10111111100000000000000000000000
16    -> 0x7fff23e60f8c 00000000000000000000000000010000
16.0  -> 0x7fff23e60f78 01000001100000000000000000000000
-16   -> 0x7fff23e60f90 11111111111111111111111111110000
-16.0 -> 0x7fff23e60f78 11000001100000000000000000000000
```


## Aritmetica dei puntatori
Se `p` punta a un elemento di un array, `p + n` si sposta di `n` elementi rispetto a `p`. Il risultato deve restare nello stesso array o subito oltre l'ultimo elemento. Il puntatore subito oltre l'array può servire per segnare la fine di un ciclo, ma non può essere dereferenziato.

```c
#include <stdio.h>

int main(void) {
  int i, v[] = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9};
  int *p = v;

  for (i = 0; i < 10; i++) {
    printf("[%d] %d %d %d\n", i, v[i], *(v + i), *(p + i));
  }

  for (i = 0; i < 10; i++, p++) {
    printf("[%d] %d %d %d\n", i, v[i], *(v + i), *p);
  }
}
```

Nell'esempio seguente viene stampata una stringa, carattere per carattere, utilizzando un puntatore. 

```c
char string[] = "hello world!";
char *p;

// prints "hello world!" letter by letter
for (p = string; *p; p++) {
    printf("%c", *p);
}
```

Nota bene:
* Il puntatore *p* è utilizzato per scorrere l'array (inizializzato all'indirizzo del primo elemento).
* Il ciclo termina quando il valore puntato \*p, è nullo (il valore 0 equivale alla condizione logica *falso*).
* Il primo `'\0'` incontrato segna la fine della stringa. Se non c'è alcun terminatore entro l'array, questo ciclo continua oltre il limite. Per un array numerico, di solito si passa la lunghezza, perché zero può essere un elemento come gli altri.



È possibile **sottrarre due puntatori** a elementi dello stesso array, incluso il puntatore subito oltre l'ultimo elemento, se la differenza è rappresentabile in ptrdiff_t. Il solo fatto che abbiano lo stesso tipo non basta:
* Il risultato della differenza fra puntatori è un numero intero che rappresenta **il numero di elementi** (non di bytes!) che separano i due puntatori
* La dimensione di un singolo elemento è quella definita dal tipo di dato puntato

```c
#include <stdio.h>

int main(void) {
    int *p, *q, v[] = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9};

    p = v;
    
    q = p + 2;
    printf("%td\n", q - p);     /* Output: 2 */
    printf("%d %d\n", *p, *q);  /* Output: 0 2 */

    q = p + 4;
    printf("%td\n", q - p);     /* Output: 4 */
    printf("%d %d\n", *p, *q);  /* Output: 0 4 */
}
```

## Puntatori e stringhe
Vettori e puntatori sono concetti affini, ma esistono sottili differenze:
  * *sizeof* si comporta in modo diverso. Ritorna la dimensione dell'array o la dimensione del puntatore
  * *&array* è un puntatore all'intero array; *&puntatore* è l'indirizzo della variabile puntatore
  * Una variabile puntatore può essere riassegnata. Un array è un oggetto composto da elementi e non è assegnabile nel suo complesso.
  * Un array di caratteri modificabile può essere aggiornato nei suoi limiti. Un puntatore può riferirsi sia a memoria modificabile sia a un letterale stringa: modificare un letterale causa comportamento indefinito, non un errore runtime garantito.

  
```c
#include <stdio.h>

int main(void) {
    char s1[] = "Hello World!";
    char *s2 = "Hello World!";

    s1[0] = 'a';    /* OK */
    /* s2[0] = 'a'; sarebbe comportamento indefinito. */

    s2 = s1;        /* OK */
    /* s1 = s2; non compila: un array non è assegnabile. */

    printf("%zu %zu\n", sizeof(s1), sizeof(s2)); /* 13 e dimensione del puntatore */
}
```

```c
char s1[] = "prova";
char s2[] = {'p', 'r', 'o', 'v', 'a', '\0'};
char c, *t;

c = *s1;        /* c == 'p' */
t = s1 + 2;     /* t contine indirizzo del carattere 'o' */

s1[0] = *t;     /* s1 == "orova" */

t++;            /* t contine indirizzo del carattere 'v' */

/* s1++; non compila: s1 è un array. */
```

L'esempio seguente mostra un possibile utilizzo dell'aritmetica dei puntatori al fine di calcolare la lunghezza di una stringa *zero-terminata*:

```c
#include <stdio.h>

size_t str_len(const char *ptr) {
    size_t size = 0;

    // for (; *ptr != 0; ptr++) size++;
    for (; *ptr; ptr++) size++;
    return size;
}

int main(void) {
    char s[] = "prova";
    printf("%zu\n", str_len(s));
}
```

L'esempio seguente mostra come manipolare un array di puntatori a carattere (i.e., un array di stringhe) utilizzando un *puntatore a puntatore a carattere*. Si tratta di una variabile puntatore che contiene l'indirizzo di una seconda variabile puntatore.

```mermaid
flowchart LR

    subgraph Stack
        NOMI["nomi usato come espressione"]
        P["p : char **"]
    end

    subgraph Array["Array di puntatori char*"]
        N0["nomi[0]"]
        N1["nomi[1]"]
        N2["nomi[2]"]
        N3["nomi[3]"]
        N4["nomi[4]"]
        N5["nomi[5] = NULL"]
    end

    S0["Sara\0"]
    S1["Sebastiano\0"]
    S2["Paolo\0"]
    S3["Agostino\0"]
    S4["Elvira\0"]

    NOMI --> N0
    P --> N0

    N0 --> S0
    N1 --> S1
    N2 --> S2
    N3 --> S3
    N4 --> S4
```

```c
#include <stdio.h>

int main(void) {
    int i;
    char *nomi[] = {
            "Sara", 
            "Sebastiano", 
            "Paolo", 
            "Agostino", 
            "Elvira", 
            NULL
    };
    char **p;

    for (i = 0; i < 5; i++) {
        printf("[%d] %s\n", i, nomi[i]);
    }

    for (i = 0; i < 5; i++) {
        printf("[%d] %s\n", i, *(nomi + i));
    }

    i = 0;
    for (p = nomi; *p; p++) {
        printf("[%d] %s\n", i++, *p);
    }
}
```



```c
#include <stdio.h>

int main(void) {
    char *nomi[] = {
            "Sara", 
            "Sebastiano", 
            "Paolo", 
            "Agostino", 
            "Elvira", 
            NULL
    };
    char **p = nomi;

    /* Indirizzo del primo puntatore a carattere */
    printf("%p %p %p\n", (void *)nomi, (void *)&nomi[0], (void *)p);

    /* Indirizzo del secondo puntatore a carattere */
    printf("%p %p %p\n", (void *)(nomi + 1), (void *)&nomi[1], (void *)(p + 1));

    /* Indirizzo del primo carattere della prima stringa */
    printf("%p %p\n", (void *)&nomi[0][0], (void *)*p);

    /* Valore del primo carattere della prima stringa */
    printf("%c %c\n", nomi[0][0], **p);
}
```


## L'allocazione dinamica della memoria
Il linguaggio C permette di effettuare l'allocazione di memoria anche durante l'esecuzione del programma, sulla base di opportune condizioni che possono verificarsi durante l'esecuzione.

L'allocazione dinamica viene gestita esplicitamente tramite l'allocatore, tipicamente nell'heap. Va distinta sia dalla durata automatica delle variabili locali, tipicamente sullo stack, sia dalla durata statica delle variabili globali e static: stack e allocazione statica non sono sinonimi.

![](images/stack-heap.webp)

Il tempo di vita di porzioni di memoria allocate dinamicamente **non dipende** da quello della funzione in cui l'allocazione avviene! Di seguito alcune funzioni di libreria da utilizzare per questo scopo.

```c
#include <stdlib.h>
void *malloc(size_t size);
void *calloc(size_t nmemb, size_t size);
void *realloc(void *ptr, size_t size);
void free(void *ptr);
```

```c
#include <string.h>
void *memset(void *ptr, int c, size_t size);
void *memcpy(void *destination, const void *source, size_t size);
void *memmove(void *destination, const void *source, size_t size);
```

### malloc()

```c
void *malloc(size_t size);
```

*malloc* (Memory ALLOCation) richiede come argomento il numero di byte da allocare in memoria:
* Restituisce l'indirizzo al quale la memoria è stata allocata
* Restituisce NULL se non è stato possibile allocare la memoria
* *Lo spazio allocato in memoria è contiguo*

```c
int *p;
/* Dipendente dal tipo di dato */
p = malloc(10 * sizeof(int));

/* Indipendente dal tipo di dato, da preferire */
p = malloc(10 * sizeof(*p));    
```

Nell'esempio precedente viene allocato lo spazio necessario per memorizzare 10 valori interi contigui, uno spazio di memoria che può quindi essere acceduto come fosse un array.

È possibile utilizzare il puntatore tramite indici (notazione []) per accedere alla memoria allocata:

```c
int *p;
p = malloc(10 * sizeof(*p));

if (!p) {
    return 1; /* frammento da usare in main */
}

for (int i = 0; i < 10; i++) {
    p[i] = i;
    /* oppure *(p + i) = i; */
}
free(p);
```

### calloc(), realloc()

```c
void *calloc(size_t nmemb, size_t size);
```
`calloc` alloca un blocco per `nmemb` elementi di `size` byte e restituisce un puntatore al blocco, oppure `NULL` in caso di fallimento. Imposta tutti i bit a zero: per gli interi rappresenta il valore zero, ma per i puntatori e i tipi in virgola mobile questa equivalenza non è garantita da C99.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int i, *p;

    p = calloc(10, sizeof(*p));
    if (p == NULL) return 1;
    
    // stampa solo zeri
    for (i = 0; i < 10; i++) {
        printf("%d\n", p[i]);
    }
    free(p);
}
```

```c
void *realloc(void *ptr, size_t size);
```
*realloc* ridimensiona a size un blocco già allocato: preserva i dati fino al minimo tra vecchia e nuova dimensione, mentre l'eventuale spazio aggiuntivo non è inizializzato.

ptr deve essere NULL oppure un puntatore ancora valido restituito dall'allocatore. Con dimensione positiva, un fallimento restituisce NULL senza liberare il vecchio blocco: usare un puntatore temporaneo per non perderlo.

Nell'esempio seguente viene allocato dinamicamente (e inizializzato a 0) lo spazio necessario a contenere 10 interi. Successivamente, lo spazio allocato viene allargato per contenere 20 interi e la memoria aggiuntiva viene, a sua volta, inizializzata a 0.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int i, *p;

    p = calloc(10, sizeof(*p));
    if (p == NULL) return 1;
    for (i = 0; i < 10; i++) {
        printf("%d\n", p[i]);
    }

    int *tmp = realloc(p, 20 * sizeof(*p));
    if (tmp == NULL) {
        free(p);
        return 1;
    }
    p = tmp;
    // inizializza a zero la nuova porzione allocata
    for (i = 10; i < 20; i++) {
        p[i] = 0;
    }
    free(p);
}
```

### memset(), bzero()

```c
void *memset(void *str, int c, size_t n);
void bzero(void *str, size_t n); // funzione storica non ISO C; usare memset
```

*memset* e *bzero* scrivono all'interno di un'area contigua di memoria un valore preciso. 
  * *memset* consente di specificarlo
  * *bzero* scrive sempre 0

```c
/* inizializza un vettore 0 */
for(i = 0; i < 10; i++) {
    p[i] = 0;
}

/* inizializza un vettore 0 (memset) */
memset(p, 0, 10 * sizeof(*p));

/* inizializza un vettore 0 (bzero) */
bzero(p, 10 * sizeof(*p));
```

### free()

```c
void free(void *ptr);
```

*free* rilascia un blocco ancora valido ottenuto da malloc, calloc o realloc, rendendolo riutilizzabile dall'allocatore. Non garantisce l'immediata restituzione della memoria al sistema operativo. free(NULL) non ha effetto.

La memoria allocata dinamicamente deve essere rilasciata quando non è più necessaria, per evitare di occupare inutilmente memoria. 

> Un *memory leak* è il mancato rilascio di memoria dinamica non più necessaria, ad esempio dopo aver perso l'ultimo puntatore che permetteva di raggiungerla.

```c
int *p;
p = malloc(10 * sizeof(*p));

if (!p) {
    /* gestione dell'errore */
}

free(p);
```

### strdup()

Esistono funzioni di libreria che utilizzano *malloc* per svolgere i loro compiti:

```c
char *strdup(const char *s);
```
  
*strdup* (STRing DUPlicate) dichiarata in *string.h*, ritorna un puntatore a una nuova stringa che è un duplicato
  della stringa *s* passata come parametro.

È una funzione POSIX, non ISO C99. In un ambiente POSIX si può renderne visibile la dichiarazione definendo `_POSIX_C_SOURCE 200809L` prima degli include.

La funzione, al suo interno, alloca memoria per la nuova stringa con *malloc*. Quando la copia generata non viene più utilizzata, la memoria deve essere esplicitamente liberata con *free*.

Il manuale di *strdup()* riporta testualmente: *The strdup() function returns a pointer to a new string which is a duplicate of the string s.  Memory for the new string is obtained with malloc(3), and can be freed with free(3).*

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    const char *str = "hello world!";
    char *str_copy = strdup(str);
    if (str_copy == NULL) return 1;

    printf("%s %s\n", str, str_copy);

    free(str_copy);
    
    /* Un letterale non è memoria restituita dall'allocatore. */
}
```

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    const char *str = "hello world!";
    char *str_copy = malloc(strlen(str) + 1);
    if (str_copy == NULL) return 1;
    
    strcpy(str_copy, str);

    printf("%s %s\n", str, str_copy);

    free(str_copy);
}
```

## Dangling references

Un puntatore diventa *dangling* quando termina la durata dell'oggetto a cui si riferiva. Non va più usato per accedere all'oggetto.

```c
#include <stdlib.h>

int main(void) {
  /* allocazione della memoria */
  int *p = malloc(sizeof(*p));
  if (p == NULL) return 1;

  /* impiego dell'area allocata */
  *p = 57;

  /* deallocazione memoria */
  free(p);

  /* *p = 20; sarebbe comportamento indefinito: il blocco è stato liberato. */

  /* Non accedo alla memoria puntata da p
   * Accedo a p e lo faccio puntare a NULL */
  p = NULL;
}
```

Il frammento seguente mostra un errore: `func` tenta di restituire l'indirizzo di una variabile automatica la cui durata termina all'uscita dalla funzione. Molti compilatori segnalano il problema.

```c
int *func(void) {
    int n = 13;
    return &n; /* errore: il chiamante non può usare questo indirizzo */
}
```

L'esempio seguente mostra un *memory leak*. Questo problema avviene quando, per un qualsiasi motivo, viene perso l'indirizzo di un'area di memoria ancora allocata. L'area di memoria interessata non è piu' referenziabile e nemmeno deallocabile!

```c
int *p1, *p2;               /* definizione di 2 puntatori a intero */

p1 = malloc(sizeof(*p1));   /* alloco 1^ area di memoria */
p2 = malloc(sizeof(*p2));   /* alloco 2^ area di memoria */

/* 
 * Errore! p2 punta all'area di memoria di p1!
 * Non posso piu' accedere alla memoria allocata con la seconda malloc() 
 */
p2 = p1;                            
```

## Allocazione dinamica e matrici
È possibile rappresentare matrici dinamiche con un blocco lineare o con un array di puntatori a righe. Esistono anche puntatori ad array, che consentono indicizzazione matrix[i][j] su un blocco contiguo. Negli esempi seguenti si assumono dimensioni positive e prodotti delle dimensioni rappresentabili in size_t.
* Il primo approccio (singolo puntatore) è semplice, immediato, ma impedisce uso di indicizzazione esplicita (matrix[i][j]) e necessita di calcolo manuale dell'offset (offset = i * cols + j)
* Il secondo approccio (puntatore a puntatore) richiede un meccanismo più complesso per allocare e disallocare la memoria, ma consente l'uso di indicizzazione esplicita (matrix[i][j])

![Allocazione_matrici](./images/matrici_memoria.avif)

### Allocazione dinamica e matrici (singolo puntatore)

```c
#include <stdio.h>
#include <stdlib.h>

int *allocate_matrix(unsigned rows, unsigned cols) {
    int *m;

    m = calloc((size_t)rows * cols, sizeof(*m));
    return m;
}

void show_matrix(unsigned rows, unsigned cols, int *m) {
    size_t i, j;
    
    for (i = 0; i < rows; i++) {
        for (j = 0; j < cols; j++) {
            size_t offset = i * cols + j;
            printf("%4d", m[offset]);
        }
        printf("\n");
    }
}

void free_matrix(int *m) {
    free(m);
}

int main(void) {
    int *m;

    m = allocate_matrix(3, 2);
    if (m == NULL) {
        return 1;
    }
    
    show_matrix(3, 2, m);
    
    free_matrix(m);
}
```

### Allocazione dinamica e matrici (doppio puntatore)

```c
#include <stdio.h>
#include <stdlib.h>

int **allocate_matrix(unsigned rows, unsigned cols) {
    unsigned i;
    int **m;

    m = malloc((size_t)rows * sizeof(*m));
    if (m == NULL) return NULL;
    for (i = 0; i < rows; i++) {
        m[i] = calloc(cols, sizeof(**m));
        if (m[i] == NULL) {
            while (i > 0) free(m[--i]);
            free(m);
            return NULL;
        }
    }
    return m;
}

void show_matrix(unsigned rows, unsigned cols, int **m) {
    unsigned i, j;
    for (i = 0; i < rows; i++) {
        for (j = 0; j < cols; j++) {
            printf("%4d", m[i][j]);
        }
        printf("\n");
    }
}

void free_matrix(unsigned rows, int **m) {
    unsigned i;
    for (i = 0; i < rows; i++) {
        free(m[i]);
    }
    free(m);
}

int main(void) {
    int **m;
    m = allocate_matrix(3, 2);
    if (m == NULL) {
        return 1;
    }

    show_matrix(3, 2, m);

    free_matrix(3, m);
}
```

## Allocazione dinamica e strutture
Nel caso di oggetti relativamente complessi come le matrici, in cui i dati veri e propri (il contenuto della matrice) è sempre abbinato a informazioni aggiuntive come ad esempio il numero di righe e di colonne, l'utilizzo di strutture (aggregazione di aspetti diversi della stessa entità) è consigliabile!

Anche qui si assumono dimensioni positive e prodotti rappresentabili in `size_t`. Gli esempi con `double` usano `calloc` assumendo che una rappresentazione con tutti i bit a zero valga `0.0`, come in IEEE 754.

```c
#include <stdio.h>
#include <stdlib.h>

struct matrix {
    size_t rows;
    size_t cols;
    double **data;
};

struct matrix *allocate_matrix(size_t rows, size_t cols) {
    struct matrix *m;
    size_t i;

    m = malloc(sizeof(*m));
    if (m == NULL) return NULL;
    m->rows = rows;
    m->cols = cols;
    m->data = malloc(rows * sizeof(*m->data));
    if (m->data == NULL) {
        free(m);
        return NULL;
    }

    for (i = 0; i < rows; i++) {
        m->data[i] = calloc(cols, sizeof(**(m->data)));
        if (m->data[i] == NULL) {
            while (i > 0) free(m->data[--i]);
            free(m->data);
            free(m);
            return NULL;
        }
    }

    return m;
}

void show_matrix(const struct matrix *m) {
    size_t i, j;
    for (i = 0; i < m->rows; i++) {
        for (j = 0; j < m->cols; j++) {
            printf("%8.2lf", m->data[i][j]);
        }
        printf("\n");
    }
}

void free_matrix(struct matrix *m) {
    size_t i;
    for (i = 0; i<m->rows; i++) {
        free(m->data[i]);
    }
    free(m->data);
    free(m);
}

int main(void) {
    struct matrix *m;

    m = allocate_matrix(3, 2);
    if (m == NULL) {
        return 1;
    }

    show_matrix(m);

    free_matrix(m);
}
```

## Puntatori a funzione
Nella maggior parte delle espressioni, il designatore di una funzione viene convertito in un puntatore a quella funzione. Come per la conversione di array a puntatore, ciò non rende identici i rispettivi tipi.

Data la funzione *f()*: 

```c
int f(short n, double x) {
    return n + (x > 0.0);
}
```

Nell'assegnamento che segue, `f` si converte in un puntatore di tipo:

```c
int (*)(short, double)
```

Dichiarando un puntatore dello stesso tipo, si può effettuare, ad esempio, un assegnamento:

```c
int (*ptr_to_f)(short, double);     /* ptrtof puntatore a funzione */
ptr_to_f = f;                       /* assegna indirizzo di f a ptrtof */
(*ptr_to_f)(2,3.14);                /* invoca f attraverso un puntatore */
```

Si presti attenzione alla sintassi: 

```c
int *f(int);
```

dichiara il prototipo di una funzione che restituisce un puntatore a intero. 

```c
int (*f)(int);
```

dichiara un puntatore a una funzione che riceve e ritorna un intero.

## Allocazione dinamica, strutture, e puntatori a funzione
È possibile utilizzare questa tecnica per dotare le strutture C anche di funzioni. In questo modo, abbinando informazioni (dati) a comportamenti (funzioni) all'interno della stessa struttura è possibile programmare *quasi a oggetti* anche in C. Infatti, una struttura dotata sia di dati che di funzioni diventa molto simile a una classe Java o C++.

```c
#include <stdio.h>
#include <stdlib.h>

struct matrix {
    size_t rows, cols;
    double **data;
    size_t (*get_rows)(const struct matrix *m);
    size_t (*get_cols)(const struct matrix *m);
};

size_t get_rows_impl(const struct matrix *m) {
    return m->rows;
}

size_t get_cols_impl(const struct matrix *m) {
    return m->cols;
}

struct matrix *allocate_matrix(size_t rows, size_t cols) {
    struct matrix *m;
    size_t i;

    m = malloc(sizeof(*m));
    if (m == NULL) return NULL;
    m->rows = rows;
    m->cols = cols;
    m->get_rows = get_rows_impl;
    m->get_cols = get_cols_impl;
    m->data = malloc(rows * sizeof(*m->data));
    if (m->data == NULL) {
        free(m);
        return NULL;
    }

    for (i = 0; i < rows; i++) {
        m->data[i] = calloc(cols, sizeof(**(m->data)));
        if (m->data[i] == NULL) {
            while (i > 0) free(m->data[--i]);
            free(m->data);
            free(m);
            return NULL;
        }
    }

    return m;
}

void show_matrix(const struct matrix *m) {
    size_t i, j;
    for (i = 0; i < m->rows; i++) {
        for (j = 0; j < m->cols; j++) {
            printf("%8.2lf", m->data[i][j]);
        }
        printf("\n");
    }
}

void free_matrix(struct matrix *m) {
    size_t i;
    for (i = 0; i<m->rows; i++) {
        free(m->data[i]);
    }
    free(m->data);
    free(m);
}

int main(void) {
    struct matrix *m;

    m = allocate_matrix(3, 2);
    if (m == NULL) {
        return 1;
    }

    printf("Matrix 'm' has size [%zu, %zu]\n", m->get_rows(m), m->get_cols(m));

    show_matrix(m);

    free_matrix(m);
}
```

## Esercizio di fine sessione (5–10 minuti)

1. Dichiara `int valori[] = {4, 7, 9};` e `int *p = valori;`. Prevedi `*p`, `*(p + 1)` e `p[2]`, poi verifica.
2. Scrivi `p[1] = 10;`. Stampa `valori[1]` e spiega perché è cambiato.
3. Usa `malloc(3 * sizeof *p)` per ottenere un secondo array di tre interi. Controlla il risultato, copia i tre valori, stampa la copia e liberala con `free`.
