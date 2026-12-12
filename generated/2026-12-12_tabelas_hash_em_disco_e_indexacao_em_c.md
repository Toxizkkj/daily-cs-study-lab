# Tabelas Hash em Disco e Indexacao em C

## 1. Teoria e Complexidade

Indexação por Hash em disco permite acessar registros em arquivos binários sem a necessidade de percorrer o arquivo sequencialmente. Em vez de ponteiros de memória, utiliza-se o deslocamento em bytes (*offset*) calculado por `posicao * sizeof(Registro)`. A função de hash mapeia a chave diretamente para um índice de bloco/registro, onde a instrução `fseek` posiciona o cursor do arquivo instantaneamente, minimizando operações custosas de E/S (I/O) em disco.

Tratar colisões em disco exige estratégias como *sondagem linear* (procurar o próximo slot livre no arquivo) ou *bucket hashing* (páginas de disco contendo múltiplos registros). O uso de marcas de remoção (*tombstones* ou lápides) é indispensável para evitar a quebra da cadeia de busca após remoções.

| Operação | Tempo (Médio) | Tempo (Pior Caso) | Espaço (Disco) | I/O Disco (Médio) |
| :--- | :--- | :--- | :--- | :--- |
| Busca | $O(1)$ | $O(N)$ | $O(N)$ | $O(1)$ acessos |
| Inserção | $O(1)$ | $O(N)$ | $O(N)$ | $O(1)$ acessos |
| Remoção | $O(1)$ | $O(N)$ | $O(N)$ | $O(1)$ acessos |

---

## 2. Implementacao Completa em C

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define TABLE_SIZE 7
#define FILENAME "hash_table.bin"

typedef struct {
    int id;
    char name[30];
    int status; // 0: Livre, 1: Ocupado, -1: Removido (Lápide)
} Record;

int hash_function(int id) {
    return id % TABLE_SIZE;
}

void init_hash_file() {
    FILE *fp = fopen(FILENAME, "wb");
    if (!fp) exit(1);
    Record empty = {0, "", 0};
    for (int i = 0; i < TABLE_SIZE; i++) {
        fwrite(&empty, sizeof(Record), 1, fp);
    }
    fclose(fp);
}

int insert_record(int id, const char *name) {
    FILE *fp = fopen(FILENAME, "rb+");
    if (!fp) return 0;

    int idx = hash_function(id);
    Record r;

    for (int i = 0; i < TABLE_SIZE; i++) {
        int pos = (idx + i) % TABLE_SIZE;
        fseek(fp, pos * sizeof(Record), SEEK_SET);
        fread(&r, sizeof(Record), 1, fp);

        if (r.status <= 0) { // Livre (0) ou Removido (-1)
            r.id = id;
            strncpy(r.name, name, sizeof(r.name) - 1);
            r.name[sizeof(r.name) - 1] = '\0';
            r.status = 1;

            fseek(fp, pos * sizeof(Record), SEEK_SET);
            fwrite(&r, sizeof(Record), 1, fp);
            fclose(fp);
            return 1;
        }
    }
    fclose(fp);
    return 0; // Tabela cheia
}

int search_record(int id, Record *out) {
    FILE *fp = fopen(FILENAME, "rb");
    if (!fp) return 0;

    int idx = hash_function(id);
    Record r;

    for (int i = 0; i < TABLE_SIZE; i++) {
        int pos = (idx + i) % TABLE_SIZE;
        fseek(fp, pos * sizeof(Record), SEEK_SET);
        fread(&r, sizeof(Record), 1, fp);

        if (r.status == 0) break; // Slot nunca usado: interrompe a busca
        if (r.status == 1 && r.id == id) {
            *out = r;
            fclose(fp);
            return 1;
        }
    }
    fclose(fp);
    return 0;
}

int remove_record(int id) {
    FILE *fp = fopen(FILENAME, "rb+");
    if (!fp) return 0;

    int idx = hash_function(id);
    Record r;

    for (int i = 0; i < TABLE_SIZE; i++) {
        int pos = (idx + i) % TABLE_SIZE;
        fseek(fp, pos * sizeof(Record), SEEK_SET);
        fread(&r, sizeof(Record), 1, fp);

        if (r.status == 0) break;
        if (r.status == 1 && r.id == id) {
            r.status = -1; // Aplica Lápide
            fseek(fp, pos * sizeof(Record), SEEK_SET);
            fwrite(&r, sizeof(Record), 1, fp);
            fclose(fp);
            return 1;
        }
    }
    fclose(fp);
    return 0;
}

int main() {
    init_hash_file();

    insert_record(10, "Alice"); // Hash: 10 % 7 = 3
    insert_record(17, "Bob");   // Hash: 17 % 7 = 3 (Colisão, vai para pos 4)

    Record r;
    if (search_record(17, &r)) {
        printf("Encontrado: ID=%d, Nome=%s\n", r.id, r.name);
    }

    remove_record(10); // Pos 3 vira Lápide (-1)

    if (search_record(17, &r)) {
        printf("Busca apos remocao bem-sucedida: Nome=%s\n", r.name);
    }

    remove(FILENAME); // Limpeza do arquivo de teste
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Esquecer o `fseek` antes de escrever:** Após fazer `fread()`, o ponteiro interno do arquivo avança automaticamente `sizeof(Record)` bytes. Executar um `fwrite()` imediatamente sem recuar com `fseek()` sobrescreverá o registro **seguinte**, corrompendo a estrutura de dados.
2. **Abrir com modo `"w+"` em vez de `"rb+"`:** O modo `"w+"` ou `"w"` trunca (apaga) o conteúdo do arquivo binário existente no momento da abertura. Para atualizar registros em disco, utilize sempre `"rb+"`.
3. **Parar a busca em registros removidos:** Encerrar a sondagem linear ao encontrar um registro deletado quebra a busca de elementos que colidiram e foram inseridos *depois* dele. A busca só deve parar ao encontrar um slot genuinamente **vazio** (`status == 0`).

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função em C chamada `contar_ocupados` que receba o nome do arquivo da tabela hash e retorne a quantidade total de registros com status ativo (`status == 1`), lendo o arquivo sequencialmente bloco a bloco sem carregar a tabela inteira na memória RAM.

**Gabarito:**

```c
int contar_ocupados(const char *filename) {
    FILE *fp = fopen(filename, "rb");
    if (!fp) return -1;

    Record r;
    int ocupados = 0;

    // Le registro por registro ate o fim do arquivo (EOF)
    while (fread(&r, sizeof(Record), 1, fp) == 1) {
        if (r.status == 1) {
            ocupados++;
        }
    }

    fclose(fp);
    return ocupados;
}
```