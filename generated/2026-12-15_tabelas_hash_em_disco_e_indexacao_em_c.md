# Tabelas Hash em Disco e Indexacao em C

## 1. Teoria e Complexidade

Tabelas Hash em Disco mapeiam chaves diretamente para posicoes especificas em arquivos binarios, minimizando o custo de I/O (Input/Output). Em vez de carregar toda a estrutura na RAM, a funcao hash calcula o deslocamento em bytes (*offset*) no arquivo. Isso permite acessar registros diretamente via `fseek`, reduzindo leituras de disco a poucas operacoes em comparacao com buscas lineares $O(N)$.

No hashing estatico em disco, o arquivo contem um numero fixo de posicoes (*buckets*). Colisoes sao tratadas via enderecamento aberto (ex: sondagem linear com registros de remocao *tombstone*) ou paginas de overflow. O objetivo principal e manter a busca em $O(1)$ acessos ao disco no caso medio.

| Operacao | Complexidade Tempo (Medio) | Complexidade Tempo (Pior Caso) | Espaco em Disco |
| :--- | :--- | :--- | :--- |
| **Busca** | $O(1)$ I/O | $O(N)$ I/O | $O(N)$ |
| **Insercao** | $O(1)$ I/O | $O(N)$ I/O | $O(N)$ |
| **Remocao** | $O(1)$ I/O | $O(N)$ I/O | $O(N)$ |

---

## 2. Implementacao Completa em C

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define TABLE_SIZE 7
#define FILE_NAME "hash_table.dat"

typedef struct {
    int id;
    char name[30];
    int status; // 0: Livre, 1: Ocupado, 2: Removido (Tombstone)
} Record;

int hash_func(int id) {
    return id % TABLE_SIZE;
}

void init_file() {
    FILE *f = fopen(FILE_NAME, "wb");
    if (!f) return;
    Record empty = {0, "", 0};
    for (int i = 0; i < TABLE_SIZE; i++) {
        fwrite(&empty, sizeof(Record), 1, f);
    }
    fclose(f);
}

int insert_record(Record rec) {
    FILE *f = fopen(FILE_NAME, "rb+");
    if (!f) return 0;
    
    int idx = hash_func(rec.id);
    Record r;

    for (int i = 0; i < TABLE_SIZE; i++) {
        int pos = (idx + i) % TABLE_SIZE;
        fseek(f, pos * sizeof(Record), SEEK_SET);
        fread(&r, sizeof(Record), 1, f);

        if (r.status == 0 || r.status == 2) {
            rec.status = 1;
            fseek(f, pos * sizeof(Record), SEEK_SET);
            fwrite(&rec, sizeof(Record), 1, f);
            fclose(f);
            return 1;
        }
    }
    fclose(f);
    return 0; // Tabela cheia
}

int search_record(int id, Record *out) {
    FILE *f = fopen(FILE_NAME, "rb");
    if (!f) return 0;

    int idx = hash_func(id);
    Record r;

    for (int i = 0; i < TABLE_SIZE; i++) {
        int pos = (idx + i) % TABLE_SIZE;
        fseek(f, pos * sizeof(Record), SEEK_SET);
        fread(&r, sizeof(Record), 1, f);

        if (r.status == 0) break; // Slot nunca usado
        if (r.status == 1 && r.id == id) {
            *out = r;
            fclose(f);
            return 1;
        }
    }
    fclose(f);
    return 0; // Nao encontrado
}

int remove_record(int id) {
    FILE *f = fopen(FILE_NAME, "rb+");
    if (!f) return 0;

    int idx = hash_func(id);
    Record r;

    for (int i = 0; i < TABLE_SIZE; i++) {
        int pos = (idx + i) % TABLE_SIZE;
        fseek(f, pos * sizeof(Record), SEEK_SET);
        fread(&r, sizeof(Record), 1, f);

        if (r.status == 0) break;
        if (r.status == 1 && r.id == id) {
            r.status = 2; // Tombstone
            fseek(f, pos * sizeof(Record), SEEK_SET);
            fwrite(&r, sizeof(Record), 1, f);
            fclose(f);
            return 1;
        }
    }
    fclose(f);
    return 0;
}

int main() {
    init_file();

    Record r1 = {10, "Servidor A", 1};
    Record r2 = {17, "Servidor B", 1}; // Colisao com id 10 (10 % 7 == 3, 17 % 7 == 3)
    Record r3 = {24, "Servidor C", 1};

    insert_record(r1);
    insert_record(r2);
    insert_record(r3);

    Record result;
    if (search_record(17, &result)) {
        printf("Encontrado: ID=%d, Nome=%s\n", result.id, result.name);
    } else {
        printf("Registro 17 nao encontrado.\n");
    }

    remove_record(17);

    if (search_record(17, &result)) {
        printf("Encontrado: ID=%d, Nome=%s\n", result.id, result.name);
    } else {
        printf("Registro 17 removido com sucesso.\n");
    }

    // Busca elemento apos a tombstone para garantir integridade do encadeamento
    if (search_record(24, &result)) {
        printf("Encontrado apos tombstone: ID=%d, Nome=%s\n", result.id, result.name);
    }

    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Uso de `wb+` em vez de `rb+` para atualizacoes:** O modo `"wb+"` limpa (*trunca*) todo o conteudo do arquivo ao ser aberto. Para ler e atualizar registros existentes sem apagar o arquivo, deve-se usar `"rb+"`.
2. **Escrever Ponteiros em Arquivos Binarios:** Gravar uma `struct` que contem um ponteiro (`char *nome`) em disco salva apenas o endereco de memoria da RAM. Ao reabrir o programa, esse endereco sera invalido, gerando *Segmentation Fault*. Sempre use arrays estaticos de tamanho fixo em structs salvas em disco.
3. **Esquecer de Reposicionar o Ponteiro do Arquivo:** Apos executar um `fread`, o cursor do arquivo avanca automaticamente. Se voce quiser sobrescrever o elemento lido com `fwrite`, deve obrigatoriamente executar um `fseek` para voltar o cursor para o inicio do registro.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma funcao em C chamada `rehash_file` que leia o arquivo binario da hash estatica, crie um novo arquivo de tamanho duplo (`TABLE_SIZE * 2`), re-insira apenas os registros ativos (`status == 1`) recalculando a nova posicao hash, e substitua o arquivo antigo.

**Gabarito:**

```c
void rehash_file(const char *old_filename, const char *new_filename, int old_size, int new_size) {
    FILE *f_old = fopen(old_filename, "rb");
    FILE *f_new = fopen(new_filename, "wb+");
    if (!f_old || !f_new) return;

    // Inicializa novo arquivo maior
    Record empty = {0, "", 0};
    for (int i = 0; i < new_size; i++) {
        fwrite(&empty, sizeof(Record), 1, f_new);
    }

    // Re-hashing dos elementos ativos
    Record r;
    for (int i = 0; i < old_size; i++) {
        fread(&r, sizeof(Record), 1, f_old);
        if (r.status == 1) {
            int new_idx = r.id % new_size;
            Record temp;
            
            for (int j = 0; j < new_size; j++) {
                int pos = (new_idx + j) % new_size;
                fseek(f_new, pos * sizeof(Record), SEEK_SET);
                fread(&temp, sizeof(Record), 1, f_new);
                
                if (temp.status == 0) {
                    fseek(f_new, pos * sizeof(Record), SEEK_SET);
                    fwrite(&r, sizeof(Record), 1, f_new);
                    break;
                }
            }
        }
    }

    fclose(f_old);
    fclose(f_new);
    remove(old_filename);
    rename(new_filename, old_filename);
}
```