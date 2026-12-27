# Arvores Binarias de Busca (BST) em C

## 1. Teoria e Complexidade

Uma Árvore Binária de Busca (BST) é uma estrutura de dados hierárquica baseada em nós, definida pela **propriedade de ordenação**: para qualquer nó $V$, todos os elementos na sua subárvore esquerda possuem chaves estritamente menores que a chave de $V$, e todos os elementos na subárvore direita possuem chaves maiores. Essa propriedade possibilita a realização de buscas binárias sobre uma estrutura dinâmica.

A eficiência das operações em uma BST depende diretamente da altura $h$ da árvore. No melhor caso (árvore perfeitamente balanceada), a altura é $h = \lfloor \log_2 n \rfloor$. No pior caso (inserção de elementos já ordenados), a árvore se degrada em uma lista encadeada simples com altura $h = n - 1$. Portanto, o custo temporal de todas as operações fundamentais é $O(h)$.

| Operação | Caso Médio (Balanceada) | Pior Caso (Degenerada) | Complexidade de Espaço |
| :--- | :--- | :--- | :--- |
| **Busca** | $O(\log n)$ | $O(n)$ | $O(h)$ (Pilha de chamada) |
| **Inserção** | $O(\log n)$ | $O(n)$ | $O(h)$ (Pilha de chamada) |
| **Remoção** | $O(\log n)$ | $O(n)$ | $O(h)$ (Pilha de chamada) |

---

## 2. Implementacao Completa em C

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct No {
    int chave;
    struct No *esq;
    struct No *dir;
} No;

No* criarNo(int chave) {
    No* novo = (No*) malloc(sizeof(No));
    novo->chave = chave;
    novo->esq = NULL;
    novo->dir = NULL;
    return novo;
}

No* inserir(No* raiz, int chave) {
    if (raiz == NULL) return criarNo(chave);
    if (chave < raiz->chave)
        raiz->esq = inserir(raiz->esq, chave);
    else if (chave > raiz->chave)
        raiz->dir = inserir(raiz->dir, chave);
    return raiz;
}

No* buscar(No* raiz, int chave) {
    if (raiz == NULL || raiz->chave == chave)
        return raiz;
    if (chave < raiz->chave)
        return buscar(raiz->esq, chave);
    return buscar(raiz->dir, chave);
}

No* menorValorNo(No* no) {
    No* atual = no;
    while (atual && atual->esq != NULL)
        atual = atual->esq;
    return atual;
}

No* remover(No* raiz, int chave) {
    if (raiz == NULL) return raiz;

    if (chave < raiz->chave) {
        raiz->esq = remover(raiz->esq, chave);
    } else if (chave > raiz->chave) {
        raiz->dir = remover(raiz->dir, chave);
    } else {
        // Caso 1: Folha (0 filhos) ou Caso 2: 1 Filho (Direita)
        if (raiz->esq == NULL) {
            No* temp = raiz->dir;
            free(raiz);
            return temp;
        }
        // Caso 2: 1 Filho (Esquerda)
        else if (raiz->dir == NULL) {
            No* temp = raiz->esq;
            free(raiz);
            return temp;
        }

        // Caso 3: 2 Filhos -> Obter o sucessor em-ordem (menor da subárvore direita)
        No* temp = menorValorNo(raiz->dir);
        raiz->chave = temp->chave;
        raiz->dir = remover(raiz->dir, temp->chave);
    }
    return raiz;
}

void emOrdem(No* raiz) {
    if (raiz != NULL) {
        emOrdem(raiz->esq);
        printf("%d ", raiz->chave);
        emOrdem(raiz->dir);
    }
}

void liberarArvore(No* raiz) {
    if (raiz != NULL) {
        liberarArvore(raiz->esq);
        liberarArvore(raiz->dir);
        free(raiz);
    }
}

int main() {
    No* raiz = NULL;

    // Insercoes
    raiz = inserir(raiz, 50);
    raiz = inserir(raiz, 30);
    raiz = inserir(raiz, 20);
    raiz = inserir(raiz, 40);
    raiz = inserir(raiz, 70);
    raiz = inserir(raiz, 60);
    raiz = inserir(raiz, 80);

    printf("Em-ordem original: ");
    emOrdem(raiz);
    printf("\n");

    // Busca
    int alvo = 40;
    No* encontrado = buscar(raiz, alvo);
    printf("Busca por %d: %s\n", alvo, encontrado ? "Encontrado" : "Nao encontrado");

    // Remocao Caso 1: Folha (20)
    raiz = remover(raiz, 20);
    printf("Apos remover 20 (folha): ");
    emOrdem(raiz);
    printf("\n");

    // Remocao Caso 2: 1 Filho (30 -> possui filho 40)
    raiz = remover(raiz, 30);
    printf("Apos remover 30 (1 filho): ");
    emOrdem(raiz);
    printf("\n");

    // Remocao Caso 3: 2 Filhos (50 -> raiz principal)
    raiz = remover(raiz, 50);
    printf("Apos remover 50 (2 filhos): ");
    emOrdem(raiz);
    printf("\n");

    liberarArvore(raiz);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Vazamento de Memória (Memory Leak) na Remoção**: Retornar o ponteiro do filho sem chamar `free(raiz)` nos casos de 0 ou 1 filho. O nó desconectado permanece alocado na Heap.
2. **Perda de Atualização dos Ponteiros Pai**: Esquecer de reatribuir os retornos das chamadas recursivas (`raiz->esq = remover(...)`). Se não atribuir o retorno, a subárvore alterada é perdida e o pai continuará apontando para a memória desalocada (*dangling pointer*).
3. **Substituição Incorreta no Caso 2 Filhos**: Tentar desalocar diretamente o nó que possui 2 filhos sem reorganizar. O correto é copiar o valor do **sucessor em-ordem** (menor nó da subárvore direita) ou **antecessor em-ordem** (maior nó da subárvore esquerda) para o nó atual e depois remover recursivamente essa duplicata.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função iterativa `int buscarMaximo(No* raiz)` em C que retorne o maior valor presente em uma BST. Caso a árvore esteja vazia, a função deve retornar `-1`.

**Gabarito:**

```c
int buscarMaximo(No* raiz) {
    if (raiz == NULL) {
        return -1; // Arvore vazia
    }
    
    No* atual = raiz;
    // Em uma BST, o maior valor sempre esta no no mais a direita
    while (atual->dir != NULL) {
        atual = atual->dir;
    }
    
    return atual->chave;
}
```