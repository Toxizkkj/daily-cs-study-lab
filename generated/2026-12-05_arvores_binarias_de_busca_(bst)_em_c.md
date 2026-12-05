# Arvores Binarias de Busca (BST) em C

## 1. Teoria e Complexidade

Uma Árvore Binária de Busca (BST - *Binary Search Tree*) é uma estrutura de dados hierárquica baseada em nós. A **propriedade de ordenação** estabelece que, para qualquer nó $N$:
* Todos os elementos na subárvore **esquerda** possuem chaves estritamente **menores** que a chave de $N$.
* Todos os elementos na subárvore **direita** possuem chaves estritamente **maiores** que a chave de $N$.

O desempenho das operações busca, inserção e remoção é proporcional à altura $h$ da árvore. Em uma árvore balanceada, $h = \lfloor \log_2 n \rfloor$. No pior caso, a árvore se degenera em uma lista encadeada, resultando em $h = n - 1$.

### Complexidade Assintótica

| Operação | Caso Médio | Pior Caso | Espaço (Auxiliar) |
| :--- | :--- | :--- | :--- |
| **Busca** | $O(\log n)$ | $O(n)$ | $O(h)$ |
| **Inserção** | $O(\log n)$ | $O(n)$ | $O(h)$ |
| **Remoção** | $O(\log n)$ | $O(n)$ | $O(h)$ |

---

## 2. Implementacao Completa em C

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct No {
    int chave;
    struct No* esquerda;
    struct No* direita;
} No;

No* criar_no(int chave) {
    No* novo = (No*) malloc(sizeof(No));
    novo->chave = chave;
    novo->esquerda = NULL;
    novo->direita = NULL;
    return novo;
}

No* inserir(No* raiz, int chave) {
    if (raiz == NULL) return criar_no(chave);
    if (chave < raiz->chave)
        raiz->esquerda = inserir(raiz->esquerda, chave);
    else if (chave > raiz->chave)
        raiz->direita = inserir(raiz->direita, chave);
    return raiz;
}

No* buscar(No* raiz, int chave) {
    if (raiz == NULL || raiz->chave == chave) return raiz;
    if (chave < raiz->chave) return buscar(raiz->esquerda, chave);
    return buscar(raiz->direita, chave);
}

No* menor_no(No* no) {
    No* atual = no;
    while (atual && atual->esquerda != NULL)
        atual = atual->esquerda;
    return atual;
}

No* remover(No* raiz, int chave) {
    if (raiz == NULL) return NULL;

    if (chave < raiz->chave) {
        raiz->esquerda = remover(raiz->esquerda, chave);
    } else if (chave > raiz->chave) {
        raiz->direita = remover(raiz->direita, chave);
    } else {
        // Caso 1: Sem filhos | Caso 2: 1 filho
        if (raiz->esquerda == NULL) {
            No* temp = raiz->direita;
            free(raiz);
            return temp;
        } else if (raiz->direita == NULL) {
            No* temp = raiz->esquerda;
            free(raiz);
            return temp;
        }
        // Caso 3: 2 filhos (obtem o sucessor em-ordem)
        No* temp = menor_no(raiz->direita);
        raiz->chave = temp->chave;
        raiz->direita = remover(raiz->direita, temp->chave);
    }
    return raiz;
}

void liberar(No* raiz) {
    if (raiz != NULL) {
        liberar(raiz->esquerda);
        liberar(raiz->direita);
        free(raiz);
    }
}

void em_ordem(No* raiz) {
    if (raiz != NULL) {
        em_ordem(raiz->esquerda);
        printf("%d ", raiz->chave);
        em_ordem(raiz->direita);
    }
}

int main() {
    No* raiz = NULL;

    // Insercao
    raiz = inserir(raiz, 50);
    raiz = inserir(raiz, 30);
    raiz = inserir(raiz, 70);
    raiz = inserir(raiz, 20);
    raiz = inserir(raiz, 40);
    raiz = inserir(raiz, 60);
    raiz = inserir(raiz, 80);

    printf("Em-ordem original: ");
    em_ordem(raiz);
    printf("\n");

    // Busca
    No* b = buscar(raiz, 40);
    printf("Busca (40): %s\n", b ? "Encontrado" : "Nao encontrado");

    // Remocao Caso 1 (folha): 20
    raiz = remover(raiz, 20);
    // Remocao Caso 2 (1 filho): Suponha remocao de um nó ajustado
    // Remocao Caso 3 (2 filhos): 50 (substitui pelo sucessor 60)
    raiz = remover(raiz, 50);

    printf("Em-ordem apos remocoes (20 e 50): ");
    em_ordem(raiz);
    printf("\n");

    liberar(raiz);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Esquecer de atualizar o ponteiro pai na inserção/remoção:**
   * *Erro:* Chamar `inserir(raiz, x);` sem reatribuir `raiz = inserir(raiz, x);`. Se a árvore estiver vazia (`raiz == NULL`), o ponteiro da `main` permanecerá `NULL`, gerando vazamento de memória e perda da raiz.

2. **Ordem de liberação de memória na desalocação pós-remoção (Caso 3):**
   * *Erro:* Dar `free(raiz)` direto no nó com 2 filhos em vez de trocar o valor da chave com o sucessor/antecessor e chamar a remoção recursiva. Isso quebra os ponteiros dos filhos e gera *dangling pointers*.

3. **Inversão da busca do sucessor vs. antecessor:**
   * *Regra:* Sucessor em-ordem é o **menor nó da subárvore direita** (`menor_no(raiz->direita)`). Antecessor em-ordem é o **maior nó da subárvore esquerda**. Usar o lado errado quebra a propriedade da BST.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função em C `int contar_folhas(No* raiz)` que retorne o número total de nós folha (nós que não possuem filho esquerdo e nem filho direito) de uma BST.

### Gabarito

```c
int contar_folhas(No* raiz) {
    if (raiz == NULL) 
        return 0;
    if (raiz->esquerda == NULL && raiz->direita == NULL) 
        return 1;
    return contar_folhas(raiz->esquerda) + contar_folhas(raiz->direita);
}
```

**Explicação:** Se a árvore for vazia, retorna 0 (caso base 1). Se o nó corrente não possui subárvores à esquerda nem à direita, ele é uma folha e retorna 1 (caso base 2). Caso contrário, soma recursivamente os nós folha encontrados no lado esquerdo e no lado direito.