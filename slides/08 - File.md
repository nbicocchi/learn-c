# File in C

## File binari e file di testo

Uno stesso dato può sempre essere memorizzato sia in file di testo che in file binari utilizzando un'opportuna rappresentazione. La scelta del tipo di rappresentazione dipende da considerazioni legate al tipo di utilizzo che viene fatto dei dati.

In un file di testo il contenuto si presenta come una stringa di caratteri mentre in un file binario si usa la codifica binaria. Ad esempio, per memorizzare un intero a 32 bit in un file binario sono sempre necessari 4 byte indipendentemente dal valore memorizzato. Al contrario, la memorizzazione in un file di testo richiede un numero di byte che dipende dal valore da memorizzare.

```text
Esempio: memorizzazione del numero decimale 214439

File di testo:
'2' '1' '4' '4' '3' '9'                         (6 byte)

File binario (dipende dalla endianness):
0x00 0x03 0x45 0xa7                             (4 byte)
```

```text
Esempio: memorizzazione del numero decimale 6

File di testo:
'6'                                             (1 byte)

File binario:
0x00 0x00 0x00 0x06                             (4 byte)
```

Un file di testo memorizza caratteri secondo una codifica, per esempio UTF-8. `\n` e `\t` sono esempi di caratteri di controllo usati nel testo.

```c
/* Prints the ASCII codes from 0 to 127 */
#include <stdio.h>

int main(void) {
    int i;

    for (i = 0; i < 128; i++) {
        printf("[%3d] -> %c\n", i, i);
    }

    return 0;
}
```

Un file di testo può essere manipolato anche usando funzioni orientate ai file binari, poiché un file è sempre una sequenza di byte. Operare su file binari con funzioni orientate al testo è invece più difficile.

```bash
$ xxd /etc/passwd
$ xxd /bin/ls
```

## Differenze tra file di testo e file binari

### File di testo

* Contengono testo in una codifica di caratteri, per esempio UTF-8
* Sono letti e scritti per caratteri o linee
* Le linee terminano normalmente con `\n`
* Sono facilmente visualizzabili con editor di testo
* Sono generalmente più portabili tra sistemi diversi
* Esempi:

  * sorgenti C
  * file JSON
  * file CSV
  * file di configurazione

### File binari

* Possono contenere qualsiasi valore di byte
* Vengono letti e scritti a blocchi
* Non sono leggibili direttamente con editor di testo
* Sono spesso più compatti ed efficienti
* Possono dipendere dall'architettura del sistema
* Esempi:

  * file eseguibili
  * immagini
  * audio/video
  * archivi compressi

## Portabilità dei file binari

I file binari possono dipendere da:

* endianness
* dimensione dei tipi primitivi
* padding delle struct
* architettura CPU
* compilatore

Per questo motivo i file di testo sono generalmente più interoperabili tra sistemi diversi.

---

# La libreria stdio e il tipo FILE

Le funzioni per la gestione dei file sono dichiarate nel file di intestazione:

```c
#include <stdio.h>
```

La libreria standard usa il tipo:

```c
FILE *
```

che rappresenta uno stream associato a un file.

Il programmatore normalmente non conosce il contenuto interno della struttura `FILE`, ma utilizza le funzioni della libreria standard.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *fp;

    return EXIT_SUCCESS;
}
```

---

# FILE (user-space) e struct file (kernel-space)

È importante distinguere:

* `FILE *` → puntatore a un oggetto `FILE` gestito dalla libreria C (user-space)
* `struct file` → struttura interna del kernel Linux (kernel-space)

```text
Applicazione C
    ↓
stdio (FILE *)
    ↓
system call
    ↓
kernel (struct file)
    ↓
filesystem/dispositivo
```

La libreria `stdio` introduce:

* buffering
* lettura/scrittura formattata
* funzioni ad alto livello

mentre il kernel espone primitive più semplici basate su file descriptor.

---

# FILE * vs file descriptor

## FILE *

Interfaccia ad alto livello della libreria standard:

```c
FILE *fp;
```

Funzioni tipiche:

```c
fopen()
fread()
fwrite()
fclose()
```

## File descriptor

Interfaccia a basso livello del kernel:

```c
int fd;
```

Funzioni POSIX:

```c
open()
read()
write()
close()
```

## Confronto

| FILE *         | File descriptor  |
| -------------- | ---------------- |
| Libreria stdio | Kernel           |
| Buffering stdio configurabile | Nessun buffer stdio; può esserci caching nel kernel |
| Alto livello   | Basso livello    |
| fopen()        | open()           |
| fread()        | read()           |
| fwrite()       | write()          |
| fclose()       | close()          |

---

# Apertura e chiusura di file

Per utilizzare un file è necessario:

1. aprirlo
2. utilizzarlo
3. chiuderlo

```c
FILE *fopen(const char *path, const char *mode);
int fclose(FILE *fp);
```

---

# fopen()

```c
FILE *fopen(const char *path, const char *mode);
```

## Modalità di apertura

| Mode | Significato                              |
| ---- | ---------------------------------------- |
| r    | sola lettura                             |
| r+   | lettura e scrittura (file deve esistere) |
| w    | scrittura, crea/tronca                   |
| w+   | lettura e scrittura, crea/tronca         |
| a    | append, crea se non esiste               |
| a+   | lettura e append, crea se non esiste     |

È possibile aggiungere `b` per indicare modalità binaria:

```text
rb
wb
ab+
```

Su Linux/Unix spesso non cambia nulla, mentre su Windows può essere importante.

## Modalità testo vs modalità binaria

Su Windows:

```text
'\n'  ↔  "\r\n"
```

In modalità testo il sistema può tradurre automaticamente i caratteri newline.

Per questo motivo:

* il numero di byte fisici può differire
* `ftell()` può non coincidere col numero reale di byte
* per file binari è corretto usare `"rb"` e `"wb"`

## Valore restituito

`fopen()` restituisce:

* puntatore valido a `FILE`
* `NULL` in caso di errore

Errori tipici:

* file inesistente
* permessi insufficienti
* percorso errato

---

# perror() ed errno

```c
#include <stdio.h>
#include <errno.h>

FILE *fp;

fp = fopen("missing.txt", "r");

if (fp == NULL) {
    perror("fopen");
}
```

Possibile output:

```text
fopen: No such file or directory
```

`perror()` stampa:

* stringa passata come parametro
* descrizione dell'errore associato a `errno`

---

# fclose()

```c
int fclose(FILE *fp);
```

Chiude il file e libera le risorse associate.

Restituisce:

* `0` → successo
* `EOF` → errore

---

# fflush()

```c
int fflush(FILE *fp);
```

Trasferisce i dati nel buffer di output della libreria all'ambiente di esecuzione, tipicamente al kernel. Non garantisce la persistenza sul dispositivo fisico.

```c
printf("Hello");
fflush(stdout);
```

`fclose()` scarica l'eventuale buffer di output prima della chiusura. Controllane il valore restituito: un errore di scrittura può emergere solo in quel momento.

---

# Buffering

La libreria `stdio` usa buffering per ridurre il numero di system call.

## stdout

Normalmente:

* line-buffered su terminale
* fully-buffered su file

```c
printf("Hello");
sleep(5);
```

Potrebbe non apparire nulla fino al newline:

```c
printf("Hello\n");
```

oppure:

```c
fflush(stdout);
```

## stderr

Normalmente non bufferizzato.

---

# Esempio: apertura file

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *fin;
    FILE *fout;

    fin = fopen("song.mp3", "rb");

    if (fin == NULL) {
        perror("song.mp3");
        exit(EXIT_FAILURE);
    }

    fout = fopen("copy.mp3", "wb");

    if (fout == NULL) {
        perror("copy.mp3");
        fclose(fin);
        exit(EXIT_FAILURE);
    }
    
    // do stuff here

    fclose(fin);
    fclose(fout);

    exit(EXIT_SUCCESS);
}
```

---

# Lettura e scrittura binaria

```c
size_t fread(void *ptr, size_t size, size_t nmemb, FILE *fp);

size_t fwrite(const void *ptr,
              size_t size,
              size_t nmemb,
              FILE *fp);
```

## Parametri

* `ptr` → buffer
* `size` → dimensione singolo elemento
* `nmemb` → numero elementi
* `fp` → file

## Valore restituito

Numero di elementi effettivamente letti/scritti.

---

# Copia di un file binario

```c
#include <stdio.h>

#define BUFFER_SIZE 4096

int copy_file(FILE *src, FILE *dst) {
    unsigned char buffer[BUFFER_SIZE];

    size_t nread;
    size_t nwrite;

    do {
        nread = fread(buffer, 1, BUFFER_SIZE, src);

        if (nread > 0) {
            nwrite = fwrite(buffer, 1, nread, dst);

            if (nwrite != nread) {
                return 0;
            }
        }

    } while (nread > 0);

    return !ferror(src);
}
```

---

# Lettura e scrittura di struct

L'esempio scrive la rappresentazione in memoria di una `struct`. Per scambiare dati tra programmi o piattaforme, definisci un formato per i singoli campi invece di salvare direttamente quella rappresentazione.

```c
#include <stdio.h>

typedef struct {
    int id;
    char name[32];
} Student;

int main(void) {
    FILE *fp;
    Student s = {1, "Alice"};

    fp = fopen("students.bin", "wb");
    if (fp == NULL) return 1;

    size_t written = fwrite(&s, sizeof(Student), 1, fp);
    int closed = fclose(fp);
    if (written != 1 || closed == EOF) return 1;

    return 0;
}
```

Vantaggi:

* compatto
* veloce

Svantaggi:

* poca portabilità
* dipendenza da padding e endianness

---

# Lettura e scrittura di testo

```c
int fgetc(FILE *stream);
int fputc(int c, FILE *stream);

char *fgets(char *str, int n, FILE *stream);
int fputs(const char *str, FILE *stream);
```

---

# Copia di un file di testo

## Per caratteri

```c
int copy_by_char(FILE *src, FILE *dst) {
    int ch;

    while ((ch = fgetc(src)) != EOF) {
        if (fputc(ch, dst) == EOF) return 0;
    }
    return !ferror(src);
}
```

## Per linee

```c
#include <stdio.h>

#define BUFFER_SIZE 1024

int copy_by_line(FILE *src, FILE *dst) {
    char buffer[BUFFER_SIZE];

    while (fgets(buffer, sizeof buffer, src) != NULL) {
        if (fputs(buffer, dst) == EOF) return 0;
    }
    return !ferror(src);
}
```

Se una riga supera la capacità del buffer, `fgets` la restituisce in più chiamate. Questo esempio presuppone che il testo non contenga byte nulli; per copiarli senza perderli usa l'esempio con `fread` e `fwrite`. Controlla anche `fclose` sullo stream di destinazione.

---

# feof()

```c
int feof(FILE *stream);
```

Restituisce valore diverso da zero se è stato raggiunto EOF.

## Attenzione

`feof()` verifica l'indicatore di fine file, impostato quando una lettura incontra la fine del file. Non predice la lettura successiva e non distingue da solo tutti gli errori: per quelli si usa ferror().

## Pattern scorretto

```c
while (!feof(fp)) {
    ch = fgetc(fp);
}
```

## Pattern corretto

```c
while ((ch = fgetc(fp)) != EOF) {
    ...
}
```

---

# Posizione corrente nel file

Ogni stream mantiene una posizione corrente.

Un file aperto più volte può avere più offset indipendenti.

```c
int fseek(FILE *stream, long offset, int whence);

long ftell(FILE *stream);

void rewind(FILE *stream);
```

---

# fseek()

```c
fseek(fp, 0L, SEEK_SET);
```

## whence

| Costante | Significato        |
| -------- | ------------------ |
| SEEK_SET | inizio file        |
| SEEK_CUR | posizione corrente |
| SEEK_END | fine file          |

---

# ftell()

```c
long pos = ftell(fp);
```

Restituisce la posizione corrente oppure `-1L` in caso di errore. Per uno stream di testo, la posizione è un valore riutilizzabile con `fseek` e non è necessariamente un conteggio di byte.

---

# rewind()

```c
rewind(fp);
```

Equivalente a:

```c
fseek(fp, 0L, SEEK_SET);
```

Quanto al posizionamento; rewind azzera anche l'indicatore di errore dello stream, mentre fseek non lo fa.

---

# Esempio: dimensione file

Su un sistema come Linux, per un file regolare aperto in modalità binaria si può usare `ftell` dopo un `fseek` alla fine. ISO C non garantisce che `SEEK_END` sia supportato per tutti gli stream binari.

```c
#include <stdio.h>

int main(void) {
    FILE *fp = fopen("test.txt", "rb");
    if (fp == NULL) return 1;
    if (fseek(fp, 0L, SEEK_END) != 0) {
        fclose(fp);
        return 1;
    }
    long size = ftell(fp);
    int closed = fclose(fp);
    if (size == -1L || closed == EOF) return 1;
    printf("%ld byte\n", size);
    return 0;
}
```

---

# Esempio: lettura al contrario

Il seguente esempio legge i byte in ordine inverso, non i caratteri Unicode. Richiede un file regolare posizionabile, aperto in modalità binaria, e il supporto di `SEEK_END`.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *fp;

    long size;

    fp = fopen("test.txt", "rb");

    if (fp == NULL) {
        perror("fopen");
        exit(EXIT_FAILURE);
    }

    if (fseek(fp, 0L, SEEK_END) != 0) {
        fclose(fp);
        return EXIT_FAILURE;
    }

    size = ftell(fp);
    if (size == -1L) {
        fclose(fp);
        return EXIT_FAILURE;
    }

    for (long pos = size; pos > 0; pos--) {
        if (fseek(fp, pos - 1, SEEK_SET) != 0) {
            fclose(fp);
            return EXIT_FAILURE;
        }
        int ch = fgetc(fp);
        if (ch == EOF || putchar(ch) == EOF) {
            fclose(fp);
            return EXIT_FAILURE;
        }
    }

    return fclose(fp) == EOF ? EXIT_FAILURE : EXIT_SUCCESS;
}
```

---

# Flussi standard

La libreria standard definisce:

| Stream | Significato     |
| ------ | --------------- |
| stdin  | input standard  |
| stdout | output standard |
| stderr | output errori   |

Sono aperti automaticamente dal sistema.

---

# Redirezione shell

```bash
./program < input.txt
./program > output.txt
./program >> output.txt
./program 2> errors.txt
```

---

# Lettura e scrittura formattata

```c
int printf(const char *format, ...);
int fprintf(FILE *stream, const char *format, ...);

int scanf(const char *format, ...);
int fscanf(FILE *stream, const char *format, ...);
```

---

# sprintf() e snprintf()

```c
char buffer[10];

sprintf(buffer, "Hello World!");
```

Pericoloso: possibile overflow.

Con `snprintf` la scrittura resta nei limiti del buffer. Il valore restituito permette di rilevare un errore o un troncamento:

```c
int n = snprintf(buffer, sizeof buffer, "%s", "Hello World!");
if (n < 0 || (size_t)n >= sizeof buffer) {
    fputs("Il testo non è stato scritto per intero.\n", stderr);
}
```

In codice moderno `snprintf()` è generalmente preferibile.

---

# scanf() vs fgets()

## scanf("%s")

```c
char str[32];

scanf("%s", str);
```

Problemi:

* interrompe sugli spazi
* possibile overflow

## fgets()

```c
char str[32];

fgets(str, sizeof(str), stdin);
```

Più sicura.

---

# Argomenti a linea di comando

```c
int main(int argc, char *argv[])
```

## Parametri

* `argc` → numero argomenti
* `argv` → array di stringhe

---

# Esempio

```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    int i;

    printf("argc=%d\n", argc);

    for (i = 0; i < argc; i++) {
        printf("argv[%d] = %s\n", i, argv[i]);
    }

    return 0;
}
```

Esecuzione:

```bash
./example a b c
```

Output:

```text
argc=4
argv[0] = ./example
argv[1] = a
argv[2] = b
argv[3] = c
```

---

# Esempio realistico: copia file (POSIX)

La destinazione viene creata con `O_EXCL`: se esiste già, l'apertura fallisce. In questo modo il programma non può troncare il sorgente, nemmeno se la destinazione è un altro nome dello stesso file.

```c
#define _POSIX_C_SOURCE 200809L
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main(int argc, char *argv[]) {

    FILE *src;
    FILE *dst;

    int ch;

    if (argc != 3) {
        fprintf(stderr,
                "Usage: %s source target\n",
                argv[0]);

        exit(EXIT_FAILURE);
    }

    src = fopen(argv[1], "rb");

    if (src == NULL) {
        perror(argv[1]);
        exit(EXIT_FAILURE);
    }

    int fd = open(argv[2], O_WRONLY | O_CREAT | O_EXCL, 0666);
    if (fd == -1) {
        perror(argv[2]);
        fclose(src);
        return EXIT_FAILURE;
    }
    dst = fdopen(fd, "wb");

    if (dst == NULL) {
        perror("fdopen");
        close(fd);
        fclose(src);
        exit(EXIT_FAILURE);
    }

    while ((ch = fgetc(src)) != EOF) {
        if (fputc(ch, dst) == EOF) {
            fclose(src);
            fclose(dst);
            return EXIT_FAILURE;
        }
    }

    int failed = ferror(src);
    int src_close = fclose(src);
    int dst_close = fclose(dst);
    if (failed || src_close == EOF || dst_close == EOF) return EXIT_FAILURE;

    return EXIT_SUCCESS;
}
```

---

# Condivisione offset dopo fork()

Nei sistemi Unix:

```c
fork();
```

Padre e figlio hanno tabelle dei descrittori distinte, ma i descrittori ereditati fanno riferimento alla stessa open file description nel kernel e ne condividono l'offset. Gli eventuali buffer stdio, invece, vengono copiati nello spazio utente.

Questo comportamento è molto importante nella programmazione concorrente e nei sistemi operativi.

## Esercizio di fine sessione (5–10 minuti)

1. Crea `input.txt` con tre righe, una delle quali vuota. Quante righe non vuote ti aspetti?
2. Apri il file con `fopen("input.txt", "r")`, controlla il risultato e usa `fgets` per contare le righe non vuote. Per questo esercizio scrivi righe più corte del buffer; una riga vuota inizia con `'\n'`.
3. Dopo il ciclo, controlla `ferror`, chiudi il file e stampa il conteggio. Riprova con un nome di file inesistente e verifica che il programma segnali l'errore.
