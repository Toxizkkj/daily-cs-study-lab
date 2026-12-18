# Tabelas Hash em Memoria em C

## 1. Teoria e Complexidade

Uma Tabela Hash (ou Mapa de Dispersão) é uma estrutura de dados que mapeia chaves a valores permitindo acesso rápido aos dados. Ela utiliza uma **função de dispersão (hash)**, comumente baseada na operação modular ($h(k) = k \bmod M$, onde $M$ é o tamanho da tabela), para transformar uma chave em um índice válido do vetor.

Quando duas chaves geram o mesmo índice, ocorre uma **colisão**. As duas formas principais de resolução são:
1. **Encadeamento Separado:** Cada posição do vetor aponta para uma lista encadeada dinâmica de nós que compartilham o mesmo índice.
2. **Endereçamento Aberto:** Todos os elementos residem no próprio vetor. Em caso de colisão, busca-se a próxima posição livre (ex: Sondagem Linear: $h(k, i) = (h'(k) + i) \bmod M$).

| Operação | Caso Médio | Pior Caso | Espaço |
| :--- | :--- | :--- | :--- |
| Busca | $O(1)$ | $O(N)$ | $O(N + M)$ |
| Inserção | $O(1)$ | $O(N)$ | $O(N + M)$ |
| Remoção | $O(1)$ | $O(N)$ | $O(N + M)$ |

*Nota: O pior caso $O(N)$ ocorre quando todas as chaves colidem no mesmo índice.*

## 2. Implementacao Completa em C

Abaixo está a implementação funcional de uma Tabela Hash usando **Encadeamento Separado**.

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int key;
    int value;
    struct Node* next;
} Node;

typedef struct {
    Node** buckets;
    int size;
} HashTable;

int hash_function(int key, int size) {
    int idx = key % size;
    return idx < 0 ? idx + size : idx; // Trata chaves negativas
}

HashTable* create_table(int size) {
    HashTable* table = (HashTable*)malloc(sizeof(HashTable));
    table->size = size;
    table->buckets = (Node**)calloc(size, sizeof(Node*));
    return table;
}

void insert(HashTable* table, int key, int value) {
    int idx = hash_function(key, table->size);
    Node* current = table->buckets[idx];

    while (current != NULL) {
        if (current->key == key) {
            current->value = value; // Atualiza se a chave ja existe
            return;
        }
        current = current->next;
    }

    Node* new_node = (Node*)malloc(sizeof(Node));
    new_node->key = key;
    new_node->value = value;
    new_node->next = table->buckets[idx];
    table->buckets[idx] = new_node;
}

int search(HashTable* table, int key, int* out_value) {
    int idx = hash_function(key, table->size);
    Node* current = table->buckets[idx];

    while (current != NULL) {
        if (current->key == key) {
            *out_value = current->value;
            return 1; // Encontrado
        }
        current = current->next;
    }
    return 0; // Nao encontrado
}

int remove_key(HashTable* table, int key) {
    int idx = hash_function(key, table->size);
    Node* current = table->buckets[idx];
    Node* prev = NULL;

    while (current != NULL) {
        if (current->key == key) {
            if (prev == NULL) {
                table->buckets[idx] = current->next;
            } else {
                prev->next = current->next;
            }
            free(current);
            return 1; // Removido
        }
        prev = current;
        current = current->next;
    }
    return 0; // Nao encontrado
}

void free_table(HashTable* table) {
    for (int i = 0; i < table->size; i++) {
        Node* current = table->buckets[i];
        while (current != NULL) {
            Node* temp = current;
            current = current->next;
            free(temp);
        }
    }
    free(table->buckets);
    free(table);
}

int main() {
    HashTable* ht = create_table(5);

    insert(ht, 10, 100);
    insert(ht, 15, 200); // Colisao com 10 se size=5 (10%5 == 0, 15%5 == 0)
    insert(ht, 7, 300);

    int val;
    if (search(ht, 15, &val)) {
        printf("Chave 15 encontrada! Valor: %d\n", val);
    }

    remove_key(ht, 15);

    if (!search(ht, 15, &val)) {
        printf("Chave 15 removida com sucesso.\n");
    }

    free_table(ht);
    return 0;
}
```

## 3. Pegadinhas de Prova

1. **Índices Negativos no Resto da Divisão:** Em C, o operador `%` com um dividendo negativo gera um resultado negativo (ex: `-7 % 5 = -2`). Acessar `vetor[-2]` causa **Segmentation Fault**. Solução: Ajustar o resultado somando o tamanho da tabela.
2. **Memory Leaks no Encadeamento Separado:** Liberar apenas o ponteiro da tabela (`free(table)`) ou apenas o vetor (`free(table->buckets)`) sem percorrer e desalocar cada nó da lista encadeada resulta em graves vazamentos de memória.
3. **Remoção Ingenuamente Feita em Endereçamento Aberto:** No Endereçamento Aberto com sondagem linear, ao remover um elemento, **não** se deve simplesmente definir a célula como vazia (`NULL`/`0`). Isso quebra a cadeia de busca para elementos inseridos após colisões. Deve-se usar um marcador especial chamado *Tombstone* (ou "Deletado").

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função em C chamada `calcular_fator_carga` que receba o ponteiro para a estrutura `HashTable` e o total de elementos inseridos na tabela, retornando o Fator de Carga ($\alpha = \frac{N}{M}$) como um `float`. Escreva também uma verificação se a tabela precisa passar por um *rehash* (se $\alpha > 0.75$).

**Gabarito:**

```c
#include <stdio.h>

float calcular_fator_carga(HashTable* table, int total_elementos) {
    if (table == NULL || table->size == 0) return 0.0f;
    return (float)total_elementos / table->size;
}

// Exemplo de uso da funcao:
void verificar_rehash(HashTable* table, int total_elementos) {
    float alpha = calcular_fator_carga(table, total_elementos);
    printf("Fator de Carga atual: %.2f\n", alpha);
    
    if (alpha > 0.75f) {
        printf("Alerta: Fator de carga > 0.75. Rehash necessario!\n");
    } else {
        printf("Tabela dentro dos limites operacionais.\n");
    }
}
```