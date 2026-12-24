# Tabelas Hash em Disco e Indexacao em C

## 1. Teoria e Complexidade

Em tabelas hash em disco, a função hash mapeia uma chave para um deslocamento relativo (byte offset) dentro de um arquivo binário, em vez de um endereço de memória RAM. Como operações de entrada/saída (I/O) em disco são ordens de grandeza mais lentas que o acesso à RAM, o objetivo primário é minimizar chamadas de leitura/escrita. Cada posição da tabela (bucket) é dimensionada para armazenar um registro fixo ou um bloco de dados, permitindo acesso direto usando `fseek` sem percorrer o arquivo sequencialmente.

O encadeamento externo ou a sondagem linear (linear probing) em disco exige cálculo preciso do deslocamento (`offset = index * sizeof(Record)`). Para manter o desempenho $O(1)$ de I/O em discos, é crucial gerenciar adequadamente as colisões e marcar registros removidos com *tombstones* (lapides) para evitar que a busca termine prematuramente.

| Operação | Caso Médio (I/O) | Pior Caso (I/O) | Espaço em Disco |
| :--- | :--- | :--- | :--- |
| **Busca** | $O(1)$ | $O(N)$ | $O(TABLE\_SIZE \times sizeof(Record))$ |
| **Inserção** | $O(1)$ | $O(N)$ | $O(TABLE\_SIZE \times sizeof(Record))$ |
| **Remoção** | $O(1)$ | $O(N)$ | $O(TABLE\_SIZE \times sizeof(Record))$ |

---

## 2. Implementacao Completa em C

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define TABLE_SIZE 7
#define EMPTY_ID -1
#define DELETED_ID -2
#define FILE_NAME "hash_disk.bin"

typedef struct {
    int id;
    char name[30];
} Record;

int hash_function(int id) {
    return (id & 0x7FFFFFFF) % TABLE_SIZE;
}

void init_hash_file(const char *filename) {
    FILE *fp = fopen(filename, "wb");
    if (!fp) return;

    Record empty_rec;
    empty_rec.id = EMPTY_ID;
    memset(empty_rec.name, 0, sizeof(empty_rec.name));

    for (int i = 0; i < TABLE_SIZE; i++) {
        fwrite(&empty_rec, sizeof(Record), 1, fp);
    }
    fclose(fp);
}

int insert_record(const char *filename, Record rec) {
    FILE *fp = fopen(filename, "rb+");
    if (!fp) return 0;

    int index = hash_function(rec.id);
    int start_index = index;
    Record temp;

    do {
        fseek(fp, index * sizeof(Record), SEEK_SET);
        fread(&temp, sizeof(Record), 1, fp);

        if (temp.id == EMPTY_ID || temp.id == DELETED_ID) {
            fseek(fp, index * sizeof(Record), SEEK_SET);
            fwrite(&rec, sizeof(Record), 1, fp);
            fclose(fp);
            return 1;
        }

        if (temp.id == rec.id) {
            fclose(fp);
            return 0; // Chave duplicada
        }

        index = (index + 1) % TABLE_SIZE;
    } while (index != start_index);

    fclose(fp);
    return 0; // Tabela cheia
}

int search_record(const char *filename, int id, Record *out_rec) {
    FILE *fp = fopen(filename, "rb");
    if (!fp) return 0;

    int index = hash_function(id);
    int start_index = index;

    do {
        fseek(fp, index * sizeof(Record), SEEK_SET);
        if (fread(out_rec, sizeof(Record), 1, fp) != 1) break;

        if (out_rec->id == EMPTY_ID) break;

        if (out_rec->id == id) {
            fclose(fp);
            return 1;
        }

        index = (index + 1) % TABLE_SIZE;
    } while (index != start_index);

    fclose(fp);
    return 0;
}

int remove_record(const char *filename, int id) {
    FILE *fp = fopen(filename, "rb+");
    if (!fp) return 0;

    int index = hash_function(id);
    int start_index = index;
    Record temp;

    do {
        fseek(fp, index * sizeof(Record), SEEK_SET);
        if (fread(&temp, sizeof(Record), 1, fp) != 1) break;

        if (temp.id == EMPTY_ID) break;

        if (temp.id == id) {
            temp.id = DELETED_ID;
            fseek(fp, index * sizeof(Record), SEEK_SET);
            fwrite(&temp, sizeof(Record), 1, fp);
            fclose(fp);
            return 1;
        }

        index = (index + 1) % TABLE_SIZE;
    } while (index != start_index);

    fclose(fp);
    return 0;
}

int main(void) {
    init_hash_file(FILE_NAME);

    Record r1 = {10, "Alice"};
    Record r2 = {17, "Bob"}; // Colisao com r1 se TABLE_SIZE=7 (10%7=3, 17%7=3)
    Record r3 = {24, "Charlie"};

    insert_record(FILE_NAME, r1);
    insert_record(FILE_NAME, r2);
    insert_record(FILE_NAME, r3);

    Record found;
    if (search_record(FILE_NAME, 17, &found)) {
        printf("Encontrado: ID=%d, Nome=%s\n", found.id, found.name);
    } else {
        printf("Registro 17 nao encontrado.\n");
    }

    remove_record(FILE_NAME, 17);

    if (search_record(FILE_NAME, 24, &found)) {
        printf("Encontrado apos remocao: ID=%d, Nome=%s\n", found.id, found.name);
    }

    if (!search_record(FILE_NAME, 17, &found)) {
        printf("Registro 17 removido com sucesso.\n");
    }

    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Gravação de Ponteiros em Disco:** Persistir uma `struct` que contém ponteiros (`char *str`) salva apenas o endereço da memória RAM. Ao reabrir o arquivo, o ponteiro aponta para um endereço inválido (causando *Segmentation Fault*). **Solução:** Use arranjos de tamanho fixo dentro da `struct` para serialização direta.
2. **Uso Incorreto dos Modos de Arquivo:** Abrir o arquivo com `"wb"` durante atualizações apaga todo o conteúdo existente. Para atualizar registros *in-place*, deve-se utilizar `"rb+"`. Se o arquivo não existir, `"rb+"` falha, sendo necessária a inicialização prévia.
3. **Deslocamento de Ponteiro de Arquivo após Leitura:** A função `fread` avança o ponteiro interno do arquivo (`file position indicator`) pelo tamanho lido. Tentar fazer um `fwrite` imediatamente após um `fread` sem recalcular o deslocamento via `fseek` gravará o dado no slot seguinte ao desejado.

---

## 4. Exercicio com Gabarito

**Enunciado:** Implemente uma função em C chamada `rehash_disk` que recebe o nome de um arquivo hash antigo (`TABLE_SIZE` original = 7) e cria um novo arquivo hash com o dobro do tamanho (`NEW_TABLE_SIZE` = 14), re-mapeando todos os registros válidos. Registros marcados como `EMPTY_ID` ou `DELETED_ID` não devem ser copiados.

**Gabarito:**

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define OLD_SIZE 7
#define NEW_SIZE 14
#define EMPTY_ID -1
#define DELETED_ID -2

typedef struct {
    int id;
    char name[30];
} Record;

void rehash_disk(const char *old_file, const char *new_file) {
    FILE *f_old = fopen(old_file, "rb");
    FILE *f_new = fopen(new_file, "wb+");
    if (!f_old || !f_new) return;

    // 1. Inicializa o novo arquivo com slots vazios
    Record empty_rec = {EMPTY_ID, ""};
    for (int i = 0; i < NEW_SIZE; i++) {
        fwrite(&empty_rec, sizeof(Record), 1, f_new);
    }

    // 2. Re-mapeia os registros do arquivo antigo
    Record rec;
    for (int i = 0; i < OLD_SIZE; i++) {
        fseek(f_old, i * sizeof(Record), SEEK_SET);
        if (fread(&rec, sizeof(Record), 1, f_old) == 1) {
            if (rec.id != EMPTY_ID && rec.id != DELETED_ID) {
                int new_idx = (rec.id & 0x7FFFFFFF) % NEW_SIZE;
                Record temp;
                
                // Trata colisao por sondagem linear no novo arquivo
                while (1) {
                    fseek(f_new, new_idx * sizeof(Record), SEEK_SET);
                    fread(&temp, sizeof(Record), 1, f_new);
                    if (temp.id == EMPTY_ID) {
                        fseek(f_new, new_idx * sizeof(Record), SEEK_SET);
                        fwrite(&rec, sizeof(Record), 1, f_new);
                        break;
                    }
                    new_idx = (new_idx + 1) % NEW_SIZE;
                }
            }
        }
    }

    fclose(f_old);
    fclose(f_new);
}
```