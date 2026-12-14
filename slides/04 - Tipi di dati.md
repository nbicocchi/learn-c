# Tipi di dati
In un linguaggio di programmazione un tipo di dato identifica l'insieme dei valori che possono essere assunti da una variabile e le operazioni che si possono svolgere su di essi. 

Sfruttando la *tipizzazione*, il compilatore può: *(a)* effettuare controlli sul tipo, e *(b)* gestire allocazione della memoria necessaria (diversa per ogni tipo)

Per gestire correttamente un qualunque dato in memoria sono necessarie due informazioni:
* l'indirizzo in cui il dato è memorizzato
* il tipo di dato rappresentato 
  * quantità di memoria occupata
  * modalità di rappresentazione


![Variabili memoria](./images/variabile_memoria.avif)


## Dichiarazione di variabili

Una dichiarazione introduce il nome e il tipo di una variabile. Una dichiarazione come `extern int totale;` può riferirsi a una variabile definita altrove senza riservare spazio per un nuovo oggetto.

Nel linguaggio C è obbligatorio dichiarare l’utilizzo di una variabile, ovvero dichiarare il *nome* e il *tipo* della variabile.

```text
<tipo variabile> <nome variabile> ;
```

Ad esempio, queste sono dichiarazioni alternative: le righe con lo stesso nome non vanno inserite nello stesso blocco.

```c
// numeri interi
char c;
short s;
int i;
long l; 
long long ll;

// numeri interi senza segno
unsigned char c;
unsigned short s;
unsigned int i;
unsigned long l; 
unsigned long long ll;

// numeri in virgola mobile
float f;
double d;
```

## Definizione di variabili
Una definizione riserva lo spazio per una variabile e può includere un'inizializzazione. Senza inizializzazione esplicita, le variabili automatiche hanno un valore indeterminato; quelle con durata statica ricevono il valore zero del loro tipo (un puntatore nullo nel caso dei puntatori).

```c
// numeri interi
char c = 64;
short s = (short)1024;
int i = 1024;
long l = 1024L;
long long ll = 1024LL;

// numeri in virgola mobile
float f = 3.1415F;
double d = 3.1415;
```

## Costanti intere
Le costanti intere nel sorgente, da non confondere con le variabili dichiarate `const`, possono essere:
  * decimali: cominciano con una cifra da 1 a 9 e proseguono con altre cifre da 0 a 9
  * ottali: cominciano con 0 e proseguono con altre cifre da 0 a 7
  * esadecimali: cominciano con *0x* o *0X* e proseguono con altre cifre da 0 a 9 o con lettere (maiuscole o minuscole) da *A* a *F*

```c
int n1 = 127;  // 1 * 10^2 + 2 * 10^1 + 7 * 10^0
int n2 = 0177; // 1 * 8^2  + 7 * 8^1  + 7 * 8^0
int n3 = 0x7f; // 7 * 16^1 + 15 * 16^0
```

I suffissi `U`, `L` e `LL` influenzano il tipo delle costanti intere. Il suffisso `F` si usa invece per le costanti in virgola mobile, per esempio `3.14F`.

![Letterali Numerici](./images/literals_interi.avif)


## Variabili costanti (di sola lettura)
È possibile specificare che la variabile in memoria potrà essere solo letta, ovvero che è una variabile *read-only*, tramite la parola riservata *const*. Questa variabile è identica alle altre (ha una locazione di memoria e un tipo), se non per il fatto che nessun comando successivo potrà modificarne il valore.

È buona pratica inizializzare gli oggetti const nella loro definizione: non possono essere assegnati successivamente. Una dichiarazione extern può invece riferirsi a un oggetto const definito altrove.

La forma generale è `const <tipo> <nome-variabile> = <espressione>;`.

```c
const double pi_greco = 3.1415926535897932384;
```

Ad esempio:

```c
#include <stdio.h>

/* compila */
int main() {
    const int a=2, b=3;
    printf("a=%d, b=%d\n", a, b);
    return 0;
}
```

```c
#include <stdio.h>

/* non compila */
int main(){
    const int a=2, b=3;
    a = 3; // errore! Stiamo modificando una costante!
    b = 2; // errore! Stiamo modificando una costante!
    printf("a=%d, b=%d\n", a, b);
    return 0;
}
```

## I tipi di dati interi
Su una piattaforma in complemento a due, con `bit` bit complessivi senza padding:
* **signed**: con segno (`int`, `short` e `long` hanno segno anche senza scrivere `signed`; `char` fa eccezione)
  * intervallo = [-2^(bit-1) : +2^(bit-1)-1] 
* **unsigned**: senza segno, ovvero numeri non negativi
  * intervallo = [0 : +2^(bit)-1]            
  
| **Nome**  | **Dimensione Tipica** | **Descrizione** |
| --------- | --------------------- | --------------- |
| [unsigned] char      | 1 byte | numero intero 8bit  |
| [unsigned] short     | 2 byte | numero intero 16bit |
| [unsigned] int       | 4 byte | numero intero 32bit |
| [unsigned] long      | 8 byte | numero intero 64bit |
| [unsigned] long long | 8 byte | numero intero 64bit |


I numeri positivi sono rappresentati alla stesso modo sia nei tipi signed che unsigned. I numeri negativi utilizzano la notazione in complemento a 2 (-N viene rappresentato come 2^bit – N)

La tabella e gli esempi binari assumono byte di 8 bit e rappresentazione in complemento a due, tipici delle piattaforme considerate. In C99 la signedness di char e la rappresentazione dei signed dipendono dall'implementazione; anche long può avere dimensione diversa da quella indicata.

![Complemento a 2](./images/rappresentazione_int.avif)

---

## Endianness (ordine dei byte)

Quando un numero occupa **più di 1 byte**, i suoi byte devono essere disposti in memoria.
Esistono due convenzioni principali:

* **Big-endian**: il byte più significativo (MSB) viene memorizzato all’indirizzo più basso
* **Little-endian**: il byte meno significativo (LSB) viene memorizzato all’indirizzo più basso

> x86 e molte altre architetture diffuse sono **little-endian**, ma non è una proprietà universale delle architetture moderne.
>
> In rete (protocolli TCP/IP) si usa **big-endian** (detto anche *network byte order*)


Consideriamo il numero esadecimale:

```
0x12345678
```

**Big-endian (ordine “naturale”)**

```
Indirizzo →   +0     +1     +2     +3
              0x12   0x34   0x56   0x78
```

**Little-endian (ordine invertito)**

```
Indirizzo →   +0     +1     +2     +3
              0x78   0x56   0x34   0x12
```

---

## Esempi

### `char` (1 byte)

**Positivo**

```c
char x = 5;
```

```
Binario:
00000101

Big-endian:
+0
00000101

Little-endian:
+0
00000101
```

---

**Negativo**

```c
signed char x = -5; // nell'esempio: byte di 8 bit e complemento a due
```

```
+5  = 00000101
-5  = 11111011

Big-endian:
+0
11111011

Little-endian:
+0
11111011
```

---

### `int` (4 byte)

**Positivo**

```c
int x = 1027;
```

```
Binario:
00000000 00000000 00000100 00000011

Big-endian:
+0      +1      +2      +3
00000000 00000000 00000100 00000011

Little-endian:
+0      +1      +2      +3
00000011 00000100 00000000 00000000
```


---

**Negativo**

```c
int x = -42;
```

```
+42 = 00000000 00000000 00000000 00101010
-42 = 11111111 11111111 11111111 11010110

Big-endian:
+0      +1      +2      +3
11111111 11111111 11111111 11010110

Little-endian:
+0      +1      +2      +3
11010110 11111111 11111111 11111111
```

## Errori comuni

### Overflow

```c
// Overflow signed: comportamento indefinito, non wrap-around garantito.
#include <limits.h>
int main() {
  int a = INT_MAX;
  a = a + 1; // nessun risultato numerico è garantito
  return 0;
}
```

### Underflow
```c
// Aritmetica unsigned: sottrarre 1 a zero produce UINT_MAX.
#include <stdio.h>
int main() {
    unsigned int a = 0;
    a = a - 1;
    printf("%u\n", a);
    return 0;
}
```

---

## Limiti

I limiti degli intervalli delle variabili intere sono disponibili nella forma di macro (*limits.h*)

  * CHAR_MIN, CHAR_MAX
  * SHRT_MIN, SHRT_MAX
  * INT_MIN, INT_MAX
  * LONG_MIN, LONG_MAX
  * LLONG_MIN, LLONG_MAX

```c
/* Minimum and maximum values a `signed short int' can hold.  */
#  define SHRT_MIN        (-32768)
#  define SHRT_MAX        32767
/* Maximum value an `unsigned short int' can hold.  (Minimum is 0.)  */
#  define USHRT_MAX        65535
/* Minimum and maximum values a `signed int' can hold.  */
#  define INT_MIN        (-INT_MAX - 1)
#  define INT_MAX        2147483647
/* Maximum value an `unsigned int' can hold.  (Minimum is 0.)  */
#  define UINT_MAX        4294967295U
/* Minimum and maximum values a `signed long int' can hold.  */
#  if __WORDSIZE == 64
#   define LONG_MAX        9223372036854775807L
#  else
#   define LONG_MAX        2147483647L
#  endif
#  define LONG_MIN        (-LONG_MAX - 1L)
```

In alcuni casi è preferibile usare tipi standard a dimensione fissa invece dei tipi nativi del C, perché questi ultimi non garantiscono la stessa dimensione su architetture diverse.

Per questo si usa la libreria `stdint.h` (C99 e successivi, disponibile anche nella GNU C Library):

```c id="std0"
#include <stdint.h>
```

**Tipi signed**: `int8_t`, `int16_t`, `int32_t`, `int64_t`

**Tipi unsigned**: `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`

I tipi a larghezza esatta sono disponibili solo se l'implementazione dispone di un tipo adatto. Per esempio, `uint32_t`, quando esiste, ha esattamente 32 bit.

---

## I tipi di dati in virgola mobile (IEEE 754)

I tipi `float` e `double` sono tipi a **virgola mobile** e servono a rappresentare numeri reali, cioè valori positivi e negativi con parte decimale, anche molto grandi o molto piccoli.

Nelle implementazioni comuni, double offre un intervallo più ampio e maggiore precisione di float. La precisione riguarda il numero complessivo di cifre significative, non un numero fisso di cifre dopo la virgola.


| **Nome** | **Dimensione Tipica** | **Descrizione** |
| -------- | -------------- | --------------- |
| float | 4 byte | numero in virgola mobile 32 bit |
| double | 8 byte | numero in virgola mobile 64 bit |
| long double | dipende dall'implementazione | può usare precisione estesa o coincidere con double; 16 byte di memoria non implicano IEEE binary128 |

Lo standard **IEEE 754** è il formato più utilizzato per la rappresentazione dei numeri in virgola mobile nei computer.
Nei formati binari IEEE 754, il valore di un numero **normale** è dato da:

$$V = (-1)^S \times (1 + M) \times 2^{E}$$

Dove:
- **S** è il bit di **segno** (0 per positivo, 1 per negativo).
- **M** è la **mantissa** (o significando), che rappresenta la parte frazionaria del numero.
- **E** è l'**esponente**, che determina la scala del numero attraverso la base 2.

Lo standard prevede alcuni casi particolari:
- **Zero**: tutti i bit dell'esponente e della mantissa sono 0.
- **Numeri denormalizzati**: esponente a 0, ma la mantissa non è 0.
- **Infinito**: esponente tutto a 1 e mantissa a 0.
- **NaN (Not a Number)**: esponente tutto a 1 e mantissa diversa da 0.

![double](./images/rappresentazione_double_float.avif)


### Esempio

Numero decimale: 55.327

- Parte intera: 55 → in binario: 110111
- Parte frazionaria: 0.327

---

**Determinare l’esponente e normalizzazione**

Per IEEE 754 dobbiamo avere un numero normalizzato nella forma:  
`1.xxx * 2^E`

- In binario, 55 = 110111 → spostiamo il punto binario 5 posizioni a sinistra:  
  `55.327 = 1.10111… * 2^5`

- Esponente effettivo: E = 5. Campo esponente memorizzato: E + bias = 5 + 127 = 132 → binario: 10000100

> Ora dobbiamo ottenere i restanti 23 bit della mantissa dalla frazione.

---

**Parte frazionaria normalizzata**

Calcolo della frazione normalizzata:

`55.327 / 2^5 = 1.72896875`
`1.72896875 - 1 = 0.72896875`

> Questa è la frazione che diventerà la mantissa.

---

**Calcolo della mantissa con una sola moltiplicazione**

`mantissa_intera = round(0.72896875 * 2^23) = 6115033` (arrotondamento al più vicino)

Convertito in binario a 23 bit:

`mantissa = 10111010100111011011001`

> Questi sono i 23 bit della mantissa da memorizzare.

---

**Assemblare il float (32 bit)**

| Segno | Esponente | Mantissa               |
| ----- | --------- | ---------------------- |
| 0     | 10000100  | 10111010100111011011001 |

---

Per altri esempi, vedi: https://www.h-schmidt.net/FloatConverter/IEEE754.html

| **Numero**    | **Esponente** | **Mantissa**       | **Errore**          |
|---------------|---------------|--------------------|---------------------|
| 1.0           | 0             | 1.0                | 0.0                 |
| 3.14159265359 | 1             | 1.5707963705062866 | 8.74225732421875E-8 |
| 4.0           | 2             | 1.0                | 0.0                 |
| 57.347        | 5             | 1.7920937538146973 | 1.220703125E-7      |
| 1000000       | 19            | 1.9073486328125    | 0.0                 |
| 1000000.1     | 19            | 1.907348871231079  | 0.025               |
| 123456789     | 26            | 1.8396495580673218 | 3.0                 |

I limiti dei tipi in virgola mobile sono disponibili come macro in *float.h*. I valori MIN elencati sono i minimi positivi normalizzati, non i valori negativi di modulo massimo.
  * FLT_MIN, FLT_MAX 
  * DBL_MIN, DBL_MAX
  * LDBL_MIN, LDBL_MAX
  
In ambito virgola mobile, non esistono tipi dalle dimensioni standard come nel caso dei numeri interi (e.g., int8_t, int16_t, int64_t)
  
## Operatore sizeof
L'operatore *sizeof* si applica a un tipo o a un'espressione e restituisce la dimensione in byte. Il risultato è normalmente determinato in compilazione; per i tipi array a lunghezza variabile può richiedere una valutazione a runtime.

*sizeof* restituisce un valore di tipo *size_t*, da stampare con `%zu`.

```c
printf("char=%zu\n", sizeof(char));
printf("short=%zu\n", sizeof(short));
printf("int=%zu\n", sizeof(int));
printf("long=%zu\n", sizeof(long));
printf("longlong=%zu\n", sizeof(long long));
printf("float=%zu\n", sizeof(float));
printf("double=%zu\n", sizeof(double));
```

## Casting implicito

Le conversioni implicite avvengono secondo le regole delle espressioni, degli assegnamenti e delle chiamate. Possono anche ridurre l'intervallo o la precisione rappresentabile; le promozioni intere sono soltanto un caso particolare di conversione.

```c
#include <stdio.h>

int main(void) {
    int  i = 17;
    /* ascii value is 99 */
    char c = 'c';
    float f = 3.14F;

    // Warning: Implicit conversion turns floating-point number into integer: 'float' to 'int'
    i = f + c;
    
    // Warning: Implicit conversion from 'int' to 'float' may lose precision
    f = (i + c);

    printf("i=%d\n", i); /* i=102 */
    printf("f=%f\n", f); /* f=201.000000 */
}
```

## Casting esplicito

Un cast richiede esplicitamente una conversione con la sintassi (<tipo>) <espressione>. Non garantisce l'assenza di perdita di precisione, overflow o comportamento indefinito: il valore deve essere rappresentabile secondo le regole della conversione.

```c
#include <stdio.h>

int main(void) {
    int  i = 17;
    /* ascii value is 99 */
    char c = 'c';
    float f = 3.14F;

    i = (int)(f + c);
    f = (float)(i + c);

    printf("i=%d\n", i); /* i=102 */
    printf("f=%f\n", f); /* f=201.000000 */
}
```

I risultati numerici qui sotto assumono `unsigned int` a 32 bit e `float` e `double` nei formati IEEE 754 binary32 e binary64, con arrotondamento al più vicino.

```c
#include <limits.h>
#include <stdio.h>

int main(void) {
    unsigned int u = UINT_MAX;
    float f = (float)u;
    double d = (double)u;

    printf("u=%u\n", u);  /* u=4294967295 */
    printf("f=%f\n", f);  /* f=4294967296.000000 */
    printf("d=%lf\n", d); /* d=4294967295.000000 */

    /* Su questa piattaforma, convertire DBL_MAX in unsigned int
       sarebbe comportamento indefinito: il valore è fuori intervallo. */
}
```

## Puntatori
Un puntatore è un valore di un tipo distinto dai tipi interi; può riferirsi a un oggetto o a una funzione, oppure essere nullo. La sua rappresentazione dipende dall'implementazione: non va identificato con un intero senza segno.

Un puntatore non contiene il valore di una variabile tradizionale, ma l'indirizzo di una locazione di memoria in cui sono immagazzinati un numero congruo di bit per essere interpretati come il tipo indicato. 
* L'operatore *&* (si legge *l'indirizzo di*) e consente di conoscere l'indirizzo di una variabile
* L'operatore * (si legge *il valore di*) permette di accedere e/o modificare il valore contenuto all'indirizzo di memoria specificato da un puntatore

```c
int *p;
int num = 42;

/* p memorizza indirizzo di num */
p = &num;
        
/* p viene utilizzato per modificare il valore di num */
*p = 3;

/* stampa il contenuto di p (indirizzo di num) */
printf("p (indirizzo di num) = %p\n", (void *)p);
```

![Puntatore](./images/puntatore.avif)

Un assegnamento come il seguente:

```c
int num2 = *p;
```

Accede in lettura al valore memorizzato all'indirizzo puntato da *p* e lo assegna alla variabile *num2*. In pratica, dopo l'assegnamento effettuato precedentemente, alla variabile *num2* viene assegnato il valore 3.

Un puntatore locale automatico non inizializzato ha un valore indeterminato. Dereferenziarlo è comportamento indefinito, sia in lettura sia in scrittura.

```c
int *p;
/* *p = 5; sarebbe comportamento indefinito. */
int n = 0;
p = &n;
*p = 5; /* ora p punta a n */
```

## Puntatore nullo
Un puntatore nullo non punta a un oggetto o a una funzione. Una funzione che restituisce un puntatore può usare `NULL` per segnalare un errore. In un contesto che richiede un puntatore, la costante intera `0` può produrre un puntatore nullo; la sua rappresentazione non deve essere composta da bit tutti a zero.

```c
char *p = NULL;
if (p != NULL) {
  /* istruzioni */
}
```

```c
char *p = NULL;
if (p) {
  /* istruzioni */
}
```

## Array
Gli array permettono di memorizzare *in aree contigue di memoria* un numero fissato di elementi di tipo omogeneo.

E' possibile identificare univocamente tutti gli oggetti dell’array in modo sistematico tramite l’uso di indici numerici che, in un array di lunghezza N, vanno da 0 ad N-1.

A seconda del numero di dimensioni *(d)* dell'array, essi vengono chiamati vettori *(d=1)*, matrici *(d=2)*, o array multidimensionali *(d>2)*.

## Dichiarazione di un array

La sintassi per la dichiarazione di un array monodimensionale è la seguente:

```text
nome-tipo identificatore [ cardinalità ] ;
```

* *nome-tipo* è un tipo di dato, sia semplice che derivato
* *identificatore* è il nome che identifica l'array
* *cardinalità* indica il numero di elementi e deve essere positiva. Negli esempi usiamo una costante intera; C99 consente anche array locali a lunghezza variabile.

Ad esempio:

```c
double numbers[50];
unsigned long primes[1000];
```

## Inizializzazione di un array
L'inizializzazione di un array può essere effettuata senza specificarne la dimensione, ma semplicemente elencandone gli elementi. Non viene specificata la cardinalità dell'array, ma si racchiude tra parentesi graffe una lista di elementi separati da virgola. Il compilatore dimensiona l'array sulla base del numero di valori utilizzati per l'inizializzazione.

```c
int dxm[] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
```

È possibile dichiarare un array di una determinata dimensione e inizializzarne esplicitamente solo i primi elementi, mentre i rimanenti elementi verranno inizializzati a 0
```c
int n[10] = {1, 5, 3};
```

Un modo semplice per inizializzare a 0 tutti gli elementi di un array è:

```c
int n[10] = {0};
```


## Array in memoria
Un array non è un puntatore. Nella maggior parte delle espressioni il suo nome viene convertito in un puntatore al primo elemento; sizeof e l'operatore & sono importanti eccezioni.

```c
num == &num[0]
```

```c
*num == num[0]
```

```c
#include <stdio.h>

int main(void) {
    int n[16] = {0};

    printf("%p\n", (void *)n);
    printf("%p\n", (void *)&n[0]);
    
    printf("%d\n", *n);
    printf("%d\n", n[0]);
}
```

Gli elementi sono contigui: l'elemento `i` si trova a `i * sizeof n[0]` byte dall'inizio. In C il suo indirizzo si scrive `&n[i]` oppure `n + i`: l'aritmetica dei puntatori considera già la dimensione dell'elemento.

![Array](./images/puntatore_vettore.avif)
  


Nel caso si tenti di accedere ad un elemento di un array utilizzando un indice con valore al di fuori dell'intervallo
  ammesso, nel migliore dei casi il programma termina con un errore di *segmentation fault* (violazione di memoria),
  ovvero di accesso ad una area di memoria alla quale non è permesso accedere.

In altri casi l'accesso errato va a leggere/scrivere una porzione di memoria che appartiene al programma corrente,
  allocata nella memoria presente oltre la dimensione dell'array. Questa situazione è molto pericolosa per il funzionamento del programma, in quanto possono verificarsi comportamenti indesiderati, imprevedibili, e spesso difficili da diagnosticare.

## Array bidimensionali

Un array bidimensionale può essere visto come un *array di array*, cioè una struttura dati organizzata in righe e colonne (una matrice).

```c
int m[3][4];
```

In questo caso:

* 3 = numero di righe
* 4 = numero di colonne

È possibile inizializzarlo direttamente:

```c
int m[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};
```

Oppure parzialmente:

```c
int m[2][3] = {
    {1, 2},
    {4}
};
```

In questo caso i valori mancanti vengono inizializzati a 0.

## Accesso agli elementi

Si accede agli elementi tramite due indici:

```c
m[i][j]
```

dove:

* *i* = riga
* *j* = colonna

Esempio:

```c
int x = m[1][2];  // elemento riga 1, colonna 2
```

## Array bidimensionali in memoria

Anche gli array bidimensionali sono memorizzati in modo **contiguo** in memoria, in ordine per righe (row-major order):

```text
m[0][0] m[0][1] m[0][2] ...
m[1][0] m[1][1] m[1][2] ...
```

L'elemento `m[i][j]` si trova a `(i * COL + j) * sizeof m[0][0]` byte dall'inizio della matrice, dove `COL` è il numero di colonne. In C, per ottenere il suo indirizzo si usa `&m[i][j]`.

## Esempio completo

```c
#include <stdio.h>

int main() {
    int m[2][3] = {
        {1, 2, 3},
        {4, 5, 6}
    };

    printf("%d\n", m[1][2]);  // stampa 6
}
```

**Nota:** Come per gli array monodimensionali, anche qui l’accesso fuori dai limiti (indice errato di riga o colonna) può causare **comportamenti indefiniti** o *segmentation fault*.


## Uso di macro con array e cicli
In ogni punto del programma viene usata la macro MAX per fare riferimento alla dimensione dell'array. Il valore della macro MAX è definito in un unico punto e quindi esiste un unico punto di aggiornamento. Dopo la ricompilazione, il valore corretto viene utilizzato sia per dimensionare l'array e che per controllare il ciclo.

```c
#define MAX 10
int vet[MAX];
for (i = 0; i < MAX; i++) {
    /* ... */
}
```

Una macro utile per essere utilizzata con gli array e che restituisce il numero di elementi:

```c
#define ARRAY_SIZE(x) (sizeof(x) / sizeof((x)[0]))
```
Ad esempio:

```c
int v[10];
int dim = ARRAY_SIZE(v);
```

A *dim* viene  assegnato il valore 10. Si noti che il risultato non dipende dal tipo di dato.

La macro va usata su un vero array, non su un puntatore o su un parametro di funzione dichiarato con notazione array.

## Array e puntatori
Il nome di un array spesso si converte in un puntatore al primo elemento. Gli operatori `sizeof` e `&` mostrano bene la differenza tra un array e un puntatore:

Operatore *sizeof*
  * *sizeof(array)* ritorna la quantità di memoria usata dall'array nel suo complesso
  * *sizeof(puntatore)* restituisce la dimensione del puntatore, dipendente dall'implementazione

Operatore *&*
  * *&array* è un puntatore all'intero array: ha un tipo diverso da &array[0], pur riferendosi allo stesso indirizzo iniziale
  * *&pointer* ritorna l'indirizzo del puntatore stesso

```c
#include <stdio.h>

void stampa_array(const int *v, unsigned size) {
    unsigned i;

    for (i = 0; i < size; i++) {
        printf("%d\n", v[i]);
    }
}

int main(void) {
    int v[16];
    int *v2 = v;

    printf("%zu\n", sizeof(v));     /* 64 se sizeof(int) == 4 */
    printf("%zu\n", sizeof(v2));    /* 8 su molte piattaforme a 64 bit */
    
    printf("%p\n", (void *)v);
    printf("%p\n", (void *)&v);
    printf("%p\n", (void *)&v[0]);
    
    printf("%p\n", (void *)&v2);
}
```

## Array di caratteri

Esempi di dichiarazione:
* *vet* è un vettore di 4 caratteri non inizializzato
* *vet1* è un vettore di 4 caratteri inizializzato
* *vet2* è un vettore di 4 caratteri inizializzato (il primo è 'a', poi riempito di zeri)
* *vet3* è un vettore di 2 caratteri inizializzato (il primo è il valore numerico del carattere 0, il secondo è il valore numerico 0)

```c
char vet[4];
char vet1[] = { 'a', 'b', 'c', '\n' };
char vet2[4] = { 'a' };
char vet3[] = { '0', 0 };
```

![](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1b/ASCII-Table-wide.svg/1600px-ASCII-Table-wide.svg.png?20221024154539)

## Tabella ASCII

La **tabella ASCII** (ASCII) è uno standard che associa a ogni carattere (lettere, numeri, simboli e codici di controllo) un numero intero.

In pratica:

* Ogni carattere è rappresentato da un codice numerico (da 0 a 127 nella versione originale).
* Ad esempio:

  * `'A'` → 65
  * `'a'` → 97
  * `'0'` → 48

Include:

* caratteri stampabili (lettere, cifre, simboli)
* caratteri di controllo (es. newline, tab)

Il seguente programma mostra i valori da `0` a `127` e li stampa anche come caratteri. Su sistemi compatibili con ASCII, i valori stampabili corrispondono alla tabella; i codici di controllo possono non avere un simbolo visibile.

```c
#include <stdio.h>

int main(void) {
  for (unsigned char c = 0; c < 128; c++) {
    printf("[%d] [%x] %c\n", c, (unsigned int)c, c);
  }
}
```

## Le stringhe
Una stringa C è una sequenza di caratteri terminata da `'\0'`. Nel sorgente, un *letterale stringa* si scrive tra doppi apici, per esempio:

```c
char str[] = "Hello World!\n";
```

La memorizzazione di una stringa comprende i caratteri che effettivamente la compongono, più un carattere di terminazione che delimita l'ultimo carattere della stringa (delimitatore). Il carattere di terminazione è il byte di valore numerico 0 (zero). Esso non corrisponde ad un carattere ASCII stampabile.

La dimensione di una variabile stringa deve prevedere lo spazio sufficiente per includere anche il carattere zero di terminazione, oltre ai caratteri "effettivi" che compongono la stringa. La stringa vuota è rappresentata da "" (due doppi apici consecutivi), occupa 1 byte, che memorizza il carattere di terminazione.

```c
#include <stdio.h>

int main() {
    char str1[] = "str1";
    char str2[128] = "str2";
    char str3[] = {'s', 't', 'r', '3'};

    // output: 5 128 4
    printf("%zu %zu %zu\n", sizeof(str1), sizeof(str2), sizeof(str3));
    
    /* Non stampare ancora str3 con %s: manca il terminatore nullo. */

    /* replaces char '3' with standard termination (0) */
    str3[3] = 0;

    // output: str1 str2 str
    printf("%s %s %s\n", str1, str2, str3);
}
```

```c
char c = 'a';  // carattere
const char *s = "a"; // puntatore a un letterale, da non modificare
char v[] = "a"; // array di 2 caratteri inizializzato a {'a', '\0'}

// Output: 1 8 2
printf("%zu %zu %zu\n", sizeof(c), sizeof(s), sizeof(v));
```

Caratteri e stringhe sono diversi e non vanno confusi:
* un carattere è in realtà un numero intero (usato per rappresentare un carattere secondo il codice ASCII)
* una stringa C è una sequenza di caratteri terminata da un byte di valore 0, distinto da '0' (48 in ASCII). Un array può contenerla e un puntatore può riferirsi al suo primo carattere, ma array e puntatore restano tipi diversi.

```c
#include <stdio.h>

// stampa carattere per carattere la stringa "Hello world"
// mostrando sia la rappresentazione del carattere che il valore numerico
int main(void) {
  char str[] = "Hello World";
  for (size_t i = 0; i < sizeof str; i++) {
    printf("%c %d\n", str[i], str[i]);
  }
}
```

### printf()
In un programma C, *printf()* è una delle funzioni centrali per gestire l'output su console. *printf()* accetta una stringa che specifica il formato delle variabili e le variabili stesse (il numero degli specificatori deve corrispondere al numero delle variabili).

*printf()* con tipi interi con segno:

```c
#include <stdio.h>

int main() {
    /* interi con segno */
    char c = 'a';
    int d = 1;
    long ld = 1;
    long long lld = 1;
    
    printf("%c\n", c);
    printf("%d\n", d);
    printf("%ld\n", ld);
    printf("%lld\n", lld);
}
```

*printf()* con tipi interi senza segno:

```c
#include <stdio.h>

int main() {
    /* interi senza segno */
    unsigned char cu = 'a';
    unsigned int u = 1;
    unsigned long lu = 1;
    unsigned long long llu = 1;
    
    printf("%c\n", cu);
    printf("%u\n", u);
    printf("%lu\n", lu);
    printf("%llu\n", llu);
}
```

*printf()* con tipi in virgola mobile:

```c
#include <stdio.h>

int main() {
    /* virgola mobile */
    float f = 1.0;
    double lf = 1.0;
    long double llf = 1.0;
    
    printf("%f\n", f);
    printf("%lf\n", lf);
    printf("%Lf\n", llf);
}
```

### scanf()
In un programma C, *scanf()* è una delle funzioni centrali per gestire l'input da console. *scanf()* legge input formattato da tastiera.

```c
#include <stdio.h>
int main() {
    char c;
    int d;
    float f;
    double lf;
    
    /* ogni variabile richiede uno specificatore di tipo */
    if (scanf("%c%d%f%lf", &c, &d, &f, &lf) != 4) {
        return 1;
    }
}
```

`scanf` restituisce il numero di assegnazioni riuscite. L'esempio presuppone che i numeri inseriti rientrino nei tipi di destinazione.

## Array di puntatori (a carattere)
Gli elementi di un array possono essere di qualunque tipo, ad esempio char *\*settimana[]* è un array che memorizza 7 puntatori a carattere. Si tratta di un tipo in genere utilizzato per gestire gruppi di stringhe di caratteri.

```c
char *settimana[] = {
    "lunedì", 
    "martedì", 
    "mercoledì",
    "giovedì", 
    "venerdì",
    "sabato", 
    "domenica" 
};

printf("%s\n", settimana[0]); /* Output: lunedi */
```

![Puntatore a puntatore a carattere](./images/puntatore_puntatore_char.avif)

Nell'esempio seguente un array di puntatori a carattere è utilizzato per costruire un indice per un gruppo di stringhe memorizzate in un array di caratteri separato.

```c
#include <stdio.h>
#include <string.h>

int main() {
  int n;
  printf("How many strings ? ");
  if (scanf("%d", &n) != 1 || n <= 0 || n > 100) return 1;

  char *strings[n];
  char content[n][128];

  // fill char array with actual strings
  for (int i = 0; i < n; i++) {
    printf("Enter string %d: ", i + 1);
    if (scanf("%127s", content[i]) != 1) return 1;
  }

  // build index with pointers
  for (int i = 0; i < n; i++) {
    strings[i] = content[i];
  }

  // print content
  for (int i = 0; i < n; i++) {
    printf("%s\n", content[i]);
  }

  // print content using the index
  for (int i = 0; i < n; i++) {
    printf("%s\n", strings[i]);
  }
}
```

## Funzioni di libreria

La [libreria standard del C](https://www.gnu.org/software/libc/) contiene un'ampia varietà di funzioni per manipolare tutti gli aspetti di un sistema operativo.

### Caratteri

Per le funzioni di `<ctype.h>`, l'argomento deve essere `EOF` oppure un valore rappresentabile come `unsigned char`. Quando il valore proviene da una variabile `char` generica, usa per esempio `isalpha((unsigned char)ch)`.

```c
#include <stdio.h>
#include <ctype.h>

int toupper(int ch);
int tolower(int ch);
int isupper(int ch);
int islower(int ch);
int isalpha(int ch);
int isdigit(int ch);
int isspace(int ch);
```

**toupper (Converte un carattere in maiuscolo, se possibile)**
```c
#include <stdio.h>
#include <ctype.h>

int main() {
    char ch = 'a';
    char upper = toupper(ch);
    printf("toupper: %c -> %c\n", ch, upper);
    return 0;
}
```

**tolower (Converte un carattere in minuscolo, se possibile)**
```c
#include <stdio.h>
#include <ctype.h>

int main() {
    char ch = 'A';
    char lower = tolower(ch);
    printf("tolower: %c -> %c\n", ch, lower);
    return 0;
}
```

**isupper (Verifica se un carattere è una lettera maiuscola)**
```c
#include <stdio.h>
#include <ctype.h>

int main() {
    char ch = 'G';
    if (isupper(ch)) {
        printf("isupper: %c è una lettera maiuscola\n", ch);
    } else {
        printf("isupper: %c non è una lettera maiuscola\n", ch);
    }
    return 0;
}
```

**islower (Verifica se un carattere è una lettera minuscola)**
```c
#include <stdio.h>
#include <ctype.h>

int main() {
    char ch = 'g';
    if (islower(ch)) {
        printf("islower: %c è una lettera minuscola\n", ch);
    } else {
        printf("islower: %c non è una lettera minuscola\n", ch);
    }
    return 0;
}
```

**isalpha (Verifica se un carattere è una lettera dell'alfabeto)**
```c
#include <stdio.h>
#include <ctype.h>

int main() {
    char ch = 'X';
    if (isalpha(ch)) {
        printf("isalpha: %c è una lettera dell'alfabeto\n", ch);
    } else {
        printf("isalpha: %c non è una lettera dell'alfabeto\n", ch);
    }
    return 0;
}
```

**isdigit (Verifica se un carattere è una cifra numerica)**
```c
#include <stdio.h>
#include <ctype.h>

int main() {
    char ch = '5';
    if (isdigit(ch)) {
        printf("isdigit: %c è una cifra numerica\n", ch);
    } else {
        printf("isdigit: %c non è una cifra numerica\n", ch);
    }
    return 0;
}
```

**isspace (Verifica se un carattere è uno spazio o un carattere di spaziatura)**
```c
#include <stdio.h>
#include <ctype.h>

int main() {
    char ch = ' ';
    if (isspace(ch)) {
        printf("isspace: Il carattere è uno spazio o un carattere di spaziatura\n");
    } else {
        printf("isspace: Il carattere non è uno spazio o un carattere di spaziatura\n");
    }
    return 0;
}
```

### Stringhe

```c
#include <stdlib.h>
#include <string.h>

int atoi(const char *str);
long atol(const char *str);
double atof(const char *str);

int strcmp(const char *s1, const char *s2);
char *strcpy(char *dest, const char *src);
char *strcat(char *dest, const char *src);
size_t strlen(const char *str);
```
`strcasecmp` e `strdup` sono funzioni POSIX; gli esempi qui sotto mostrano come dichiararle tramite i rispettivi header.

`atoi`, `atol` e `atof` sono adatte qui a stringhe note. Per validare testo inserito dall'utente, usa `strtol` o `strtod` e controlla fine della conversione e intervallo. Con `strcpy` e `strcat`, la destinazione deve avere spazio anche per il terminatore nullo.

**atoi (Converte una stringa in un intero)**
```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    char str[] = "123";
    int num = atoi(str);
    printf("atoi: %d\n", num);
    return 0;
}
```

**atol (Converte una stringa in un long)**
```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    char str[] = "123456789";
    long num = atol(str);
    printf("atol: %ld\n", num);
    return 0;
}
```

**atof (Converte una stringa in un double)**
```c
#include <stdio.h>
#include <stdlib.h>

int main() {
    char str[] = "3.14159";
    double num = atof(str);
    printf("atof: %f\n", num);
    return 0;
}
```

**strcmp (Confronta due stringhe, case-sensitive)**
```c
#include <stdio.h>
#include <string.h>

int main() {
    char str1[] = "apple";
    char str2[] = "banana";
    int result = strcmp(str1, str2);
    printf("strcmp: %d\n", result);
    return 0;
}
```

**strcasecmp (Confronta due stringhe, case-insensitive)**
```c
#include <stdio.h>
#include <strings.h> // POSIX, non ISO C

int main() {
    char str1[] = "Hello";
    char str2[] = "hello";
    int result = strcasecmp(str1, str2);
    printf("strcasecmp: %d\n", result);
    return 0;
}
```

**strcpy (Copia una stringa in un'altra)**
```c
#include <stdio.h>
#include <string.h>

int main() {
    char src[] = "Hello, world!";
    char dest[50];  
    strcpy(dest, src);
    printf("strcpy: %s\n", dest);
    return 0;
}
```

**strcat (Concatena due stringhe)**
```c
#include <stdio.h>
#include <string.h>

int main() {
    char str1[50] = "Hello, ";
    char str2[] = "world!";
    strcat(str1, str2);
    printf("strcat: %s\n", str1);
    return 0;
}
```

**strdup (Duplica una stringa, allocando memoria dinamicamente)**

Questa funzione è POSIX e non fa parte della libreria ISO C99 usata dal corso. Nell'esempio si richiede un ambiente POSIX; la macro di funzionalità precede tutti gli include.

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int main() {
    char str[] = "Memory duplication";
    char *copy = strdup(str);
    if (copy == NULL) return 1;
    printf("strdup: %s\n", copy);
    free(copy);  // Importante liberare la memoria allocata
    return 0;
}
```

**strlen (Restituisce la lunghezza di una stringa)**
```c
#include <stdio.h>
#include <string.h>

int main() {
    char str[] = "Measure this!";
    size_t length = strlen(str);
    printf("strlen: %zu\n", length);
    return 0;
}
```

### Matematica

```c
#include <math.h>

/* funzioni trigonometriche */
double sin(double x);
double cos(double x);
double tan(double x);

/* funzioni esponenziali */
double log(double x);
double sqrt(double x);
double pow(double base, double power);

/* funzioni arrotondamento */
double trunc(double x);
double ceil(double x);
double floor(double x);
double round(double x);
```

### Numeri casuali
* *srand()* inizializza il seme (seed) per la generazione
* *rand()* ritorna un numero intero pseudo casuale compreso fra 0 e RAND_MAX

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main () {
   int i;
   
   srand((unsigned) time(NULL));
   for(i = 0; i < 5; i++) {
      printf("%d\n", rand() % 50);              /* int numbers [0, 49] */
       printf("%lf\n", rand()/(double)RAND_MAX); /* double numbers [0, 1] */
   }
}
```

## Esercizio di fine sessione (5–10 minuti)

1. Dichiara `char parola[] = "ciao";`. Prevedi il risultato di `sizeof parola` e `strlen(parola)` prima di stamparli con `%zu`.
2. Scrivi un ciclo che stampi un carattere per riga fino a `'\0'`.
3. Sostituisci `parola[2]` con `'\0'`. Quale dei due valori del punto 1 cambia? Verifica.
