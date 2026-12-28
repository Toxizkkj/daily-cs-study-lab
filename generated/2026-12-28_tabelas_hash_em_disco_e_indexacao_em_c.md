# Tabelas Hash em Disco e Indexacao em C

## 1. Teoria e Complexidade

Indexação baseada em Hash em Disco mapeia chaves diretamente para posições físicas em arquivos binários. Em vez de percorrer sequencialmente um arquivo de dados ($O(N)$ I/O), a função de espalhamento calcula o índice do balde (*bucket*), permitindo posicionar o ponteiro de leitura/escrita via `fseek` diretamente no offset calculado (`offset = índice * sizeof(Registro)`). Isso reduz o tempo de acesso a disco de linear para constante.

Trabalhar com armazenamento secundário exige gerenciar colisões (via sondagem linear ou áreas de *overflow*) mantendo os registros organizados em slots fixos. Como a leitura/escrita em disco opera em blocos, o objetivo principal é minimizar as chamadas de E/S (*Input/Output*), priorizando acessos diretos.

| Operação | Tempo Médio (I/O) | Pior Caso (I/O) | Espaço em Disco |
| :--- | :--- | :--- | :--- |
| Busca | $O(1)$ | $O(N)$ | $O(N)$ |
| Inserção | $O(1)$ | $O(N)$ | $O(N)$ |
| Remoção | $O(1)$ | $O(N)$ | $O(N)$ |

---

## 2. Implementacao Completa em C

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define TABLE_SIZE 7

typedef struct {
    int id;
    char name[30];
    int status; // 0: Vazio, 1: Ocupado, -1: Removido (Lápide)
} Record;

int hash_func(int id) {
    return id % TABLE_SIZE;
}

void init_hash_file(const char *filename) {
    FILE *f = fopen(filename, "wb");
    if (!f) return;
    Record empty = {0, "", 0};
    for (int i = 0; i < TABLE_SIZE; i++) {
        fwrite(&empty, sizeof(Record), 1, f);
    }
    fclose(f);
}

int insert_record(const char *filename, Record r) {
    FILE *f = fopen(filename, "r+b");
    if (!f) return 0;
    int idx = hash_func(r.id);
    Record temp;

    for (int i = 0; i < TABLE_SIZE; i++) {
        int pos = (idx + i) % TABLE_SIZE;
        fseek(f, pos * sizeof(Record), SEEK_SET);
        fread(&temp, sizeof(Record), 1, f);

        if (temp.status == 0 || temp.status == -1) {
            r.status = 1;
            fseek(f, pos * sizeof(Record), SEEK_SET);
            fwrite(&r, sizeof(Record), 1, f);
            fclose(f);
            return 1;
        }
    }
    fclose(f);
    return 0; // Tabela cheia
}

int search_record(const char *filename, int id, Record *out) {
    FILE *f = fopen(filename, "rb");
    if (!f) return 0;
    int idx = hash_func(id);
    Record temp;

    for (int i = 0; i < TABLE_SIZE; i++) {
        int pos = (idx + i) % TABLE_SIZE;
        fseek(f, pos * sizeof(Record), SEEK_SET);
        fread(&temp, sizeof(Record), 1, f);

        if (temp.status == 0) break; // Slot vazio encerra busca
        if (temp.status == 1 && temp.id == id) {
            *out = temp;
            fclose(f);
            return 1;
        }
    }
    fclose(f);
    return 0;
}

int remove_record(const char *filename, int id) {
    FILE *f = fopen(filename, "r+b");
    if (!f) return 0;
    int idx = hash_func(id);
    Record temp;

    for (int i = 0; i < TABLE_SIZE; i++) {
        int pos = (idx + i) % TABLE_SIZE;
        fseek(f, pos * sizeof(Record), SEEK_SET);
        fread(&temp, sizeof(Record), 1, f);

        if (temp.status == 0) break;
        if (temp.status == 1 && temp.id == id) {
            temp.status = -1; // Marca como removido (lápide)
            fseek(f, pos * sizeof(Record), SEEK_SET);
            fwrite(&temp, sizeof(Record), 1, f);
            fclose(f);
            return 1;
        }
    }
    fclose(f);
    return 0;
}

int main() {
    const char *db = "hash_data.bin";
    init_hash_file(db);

    Record r1 = {10, "Alice", 1};
    Record r2 = {17, "Bob", 1}; // Colisão tratada via sondagem (17 % 7 = 3)
    
    insert_record(db, r1);
    insert_record(db, r2);

    Record res;
    if (search_record(db, 17, &res)) {
        printf("Encontrado: ID=%d, Nome=%s\n", res.id, res.name);
    }

    if (remove_record(db, 10)) {
        printf("ID 10 removido.\n");
    }

    if (!search_record(db, 10, &res)) {
        printf("ID 10 nao encontrado (removido com sucesso).\n");
    }

    remove(db); // Limpa arquivo de teste
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Avanço Automático do Ponteiro de Arquivo (`fread`/`fwrite`)**:
   Após executar `fread(&temp, ...)`, o ponteiro interno do arquivo avança `sizeof(Record)` bytes. Tentar fazer `fwrite` imediatamente após a leitura escreverá na posição seguinte, corrompendo o registro adjacente. Deve-se reexecutar o `fseek` para reposicionar o cursor antes do `fwrite`.

2. **Serialização de Ponteiros e Tipos Dinâmicos**:
   Gravar structs contendo ponteiros (ex: `char *name`) com `fwrite` grava apenas o endereço de memória RAM virtual atual. Ao reabrir o arquivo, esse ponteiro causará **Segmentation Fault** ou apontará para dados corrompidos. Em arquivos binários, use arrays estáticos de tamanho fixo (`char name[30]`).

3. **Interrupção de Cadeia por Remoção Simples**:
   Limpar um registro removido alterando seu estado diretamente para "Vazio" (`status = 0`) quebra a sondagem linear de elementos inseridos após colisão. É obrigatório utilizar a técnica de "Lápide" (*Tombstone*, ex: `status = -1`), permitindo que as buscas continuem ao longo da cadeia.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função em C chamada `rehash_disco` que leia um arquivo hash corrompido ou cheio de lápides (`src_filename`) e transfira todos os registros ativos (`status == 1`) para um novo arquivo hash (`dst_filename`) zerado, eliminando os espaços fragmentados.

**Gabarito:**

```c
void rehash_disco(const char *src_filename, const char *dst_filename) {
    FILE *src = fopen(src_filename, "rb");
    if (!src) return;

    // Cria e inicializa o novo arquivo
    init_hash_file(dst_filename);

    Record r;
    // Leitura sequencial de todo o arquivo de origem
    while (fread(&r, sizeof(Record), 1, src) == 1) {
        if (r.status == 1) { // Apenas registros ativos sao migrados
            insert_record(dst_filename, r);
        }
    }

    fclose(src);
}
```