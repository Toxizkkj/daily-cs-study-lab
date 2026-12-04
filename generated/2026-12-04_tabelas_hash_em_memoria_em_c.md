# Tabelas Hash em Memoria em C

## 1. Teoria e Complexidade

Uma Tabela Hash (ou Tabela de Dispersão) é uma estrutura de dados eficiente que mapeia chaves a valores. Ela utiliza uma **função de dispersão** (ex: `h(k) = k % TAM`) para converter uma chave em um índice válido do vetor, permitindo acesso direto aos dados. 

Quando chaves diferentes geram o mesmo índice, ocorre uma **colisão**. As duas principais estratégias de tratamento são:
1. **Encadeamento Separado:** Cada posição do vetor armazena o ponteiro para uma lista encadeada. As colisões são adicionadas à lista correspondente.
2. **Endereçamento Aberto:** Todos os elementos são salvos no próprio vetor. Em caso de colisão, busca-se a próxima posição livre através de técnicas como Sondagem Linear ($h(k, i) = (h'(k) + i) \% TAM$).

| Operação | Caso Médio | Pior Caso | Espaço |
| :--- | :--- | :--- | :--- |
| **Inserção** | $O(1)$ | $O(n)$ | $O(n + m)$ |
| **Busca** | $O(1)$ | $O(n)$ | $O(n + m)$ |
| **Remoção** | $O(1)$ | $O(n)$ | $O(n + m)$ |

*(Nota: $n$ é o número de elementos e $m$ é o tamanho do vetor da hash. O pior caso ocorre quando todas as chaves colidem no mesmo índice).*

---

## 2. Implementacao Completa em C

Código em C utilizando **Encadeamento Separado**, compilável e com gerenciamento completo de memória:

```c
#include <stdio.h>
#include <stdlib.h>

#define TAM 7 // Tamanho primo para melhorar a distribuicao

typedef struct Node {
    int chave;
    struct Node* prox;
} Node;

typedef struct {
    Node* baldes[TAM];
} TabelaHash;

int funcao_hash(int chave) {
    return abs(chave) % TAM;
}

void inicializar(TabelaHash* h) {
    for (int i = 0; i < TAM; i++) {
        h->baldes[i] = NULL;
    }
}

void inserir(TabelaHash* h, int chave) {
    int idx = funcao_hash(chave);
    Node* novo = (Node*) malloc(sizeof(Node));
    novo->chave = chave;
    novo->prox = h->baldes[idx];
    h->baldes[idx] = novo;
}

Node* buscar(TabelaHash* h, int chave) {
    int idx = funcao_hash(chave);
    Node* atual = h->baldes[idx];
    while (atual != NULL) {
        if (atual->chave == chave) return atual;
        atual = atual->prox;
    }
    return NULL;
}

int remover(TabelaHash* h, int chave) {
    int idx = funcao_hash(chave);
    Node* atual = h->baldes[idx];
    Node* ant = NULL;

    while (atual != NULL) {
        if (atual->chave == chave) {
            if (ant == NULL) {
                h->baldes[idx] = atual->prox;
            } else {
                ant->prox = atual->prox;
            }
            free(atual);
            return 1;
        }
        ant = atual;
        atual = atual->prox;
    }
    return 0;
}

void liberar(TabelaHash* h) {
    for (int i = 0; i < TAM; i++) {
        Node* atual = h->baldes[i];
        while (atual != NULL) {
            Node* temp = atual;
            atual = atual->prox;
            free(temp);
        }
        h->baldes[i] = NULL;
    }
}

int main() {
    TabelaHash h;
    inicializar(&h);

    inserir(&h, 10);
    inserir(&h, 17); // Colisao com 10 se TAM = 7 (10%7=3, 17%7=3)
    inserir(&h, 25);

    printf("Busca 17: %s\n", buscar(&h, 17) ? "Encontrado" : "Nao Encontrado");
    printf("Busca 99: %s\n", buscar(&h, 99) ? "Encontrado" : "Nao Encontrado");

    remover(&h, 17);
    printf("Busca 17 apos remocao: %s\n", buscar(&h, 17) ? "Encontrado" : "Nao Encontrado");

    liberar(&h);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Índice Negativo em Chaves Negativas:** Em C, o operador `%` com um dividendo negativo gera um resultado negativo (ex: `-10 % 7 = -3`). Acessar `tabela[-3]` causará um **Segmentation Fault**. Solução: use `abs(chave) % TAM`.
2. **Memory Leak na Liberação:** Liberar o vetor principal ou reatribuir a cabeça da lista sem dar `free()` em cada nó encadeado individualmente deixa nós "órfãos" na memória Heap.
3. **Ponteiro Solto (Dangling Pointer) na Remoção:** Ao remover um nó do meio ou do início da lista encadeada, esquecer de atualizar o ponteiro `prox` do elemento anterior faz com que a lista seja quebrada permanentemente.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função em C `double calcular_fator_carga(TabelaHash* h)` que conte o número total de elementos inseridos na tabela hash e retorne o **Fator de Carga** ($\alpha = \frac{\text{total de elementos}}{\text{TAM}}$).

### Gabarito:

```c
double calcular_fator_carga(TabelaHash* h) {
    int total_elementos = 0;
    
    for (int i = 0; i < TAM; i++) {
        Node* atual = h->baldes[i];
        while (atual != NULL) {
            total_elementos++;
            atual = atual->prox;
        }
    }
    
    // Casting explicitado para garantir divisao em float/double
    return (double) total_elementos / TAM; 
}
```
**Explicação:** A função percorre todas as listas da tabela, incrementando o contador para cada nó existente. Por fim, realiza um cast para `double` evitando que a divisão inteira em C meça incorretamente o resultado (ex: truncar `5 / 7` para `0`).