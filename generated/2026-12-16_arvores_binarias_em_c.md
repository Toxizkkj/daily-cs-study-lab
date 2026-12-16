# Arvores Binarias em C

## 1. Teoria e Complexidade

Uma árvore binária é uma estrutura de dados hierárquica na qual cada nó possui no máximo dois filhos, denominados esquerdo e direito. Em uma Árvore Binária de Busca (BST), a propriedade fundamental determina que todos os elementos à esquerda de um nó possuem chaves menores que a dele, e todos os elementos à direita possuem chaves maiores.

Os percursos determinam a ordem de visita aos nós: **Pré-ordem** (Raiz, Esquerda, Direita) é ideal para clonagem; **Em-ordem** (Esquerda, Raiz, Direita) visita os nós de forma ordenada; **Pós-ordem** (Esquerda, Direita, Raiz) é obrigatório para desalocação de memória, pois os filhos devem ser liberados antes do nó pai.

| Operação | Tempo (Médio) | Tempo (Pior Caso) | Espaço (Pior Caso) |
| :--- | :--- | :--- | :--- |
| Busca | $O(\log n)$ | $O(n)$ | $O(n)$ (pilha de execução) |
| Inserção | $O(\log n)$ | $O(n)$ | $O(n)$ (pilha de execução) |
| Percurso / Desalocação | $O(n)$ | $O(n)$ | $O(n)$ (pilha de execução) |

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
    No *novo = (No*) malloc(sizeof(No));
    novo->chave = chave;
    novo->esq = NULL;
    novo->dir = NULL;
    return novo;
}

No* inserir(No *raiz, int chave) {
    if (raiz == NULL) return criarNo(chave);
    if (chave < raiz->chave)
        raiz->esq = inserir(raiz->esq, chave);
    else if (chave > raiz->chave)
        raiz->dir = inserir(raiz->dir, chave);
    return raiz;
}

No* buscar(No *raiz, int chave) {
    if (raiz == NULL || raiz->chave == chave) return raiz;
    if (chave < raiz->chave) return buscar(raiz->esq, chave);
    return buscar(raiz->dir, chave);
}

void preOrdem(No *raiz) {
    if (raiz != NULL) {
        printf("%d ", raiz->chave);
        preOrdem(raiz->esq);
        preOrdem(raiz->dir);
    }
}

void emOrdem(No *raiz) {
    if (raiz != NULL) {
        emOrdem(raiz->esq);
        printf("%d ", raiz->chave);
        emOrdem(raiz->dir);
    }
}

void posOrdem(No *raiz) {
    if (raiz != NULL) {
        posOrdem(raiz->esq);
        posOrdem(raiz->dir);
        printf("%d ", raiz->chave);
    }
}

int altura(No *raiz) {
    if (raiz == NULL) return 0;
    int hEsq = altura(raiz->esq);
    int hDir = altura(raiz->dir);
    return 1 + (hEsq > hDir ? hEsq : hDir);
}

void destruirArvore(No *raiz) {
    if (raiz != NULL) {
        destruirArvore(raiz->esq);
        destruirArvore(raiz->dir);
        free(raiz);
    }
}

int main() {
    No *raiz = NULL;

    raiz = inserir(raiz, 50);
    inserir(raiz, 30);
    inserir(raiz, 70);
    inserir(raiz, 20);
    inserir(raiz, 40);

    printf("Pre-ordem: ");
    preOrdem(raiz);
    printf("\n");

    printf("Em-ordem: ");
    emOrdem(raiz);
    printf("\n");

    printf("Pos-ordem: ");
    posOrdem(raiz);
    printf("\n");

    printf("Altura da arvore: %d\n", altura(raiz));

    int alvo = 40;
    No *buscaResult = buscar(raiz, alvo);
    if (buscaResult != NULL)
        printf("Chave %d encontrada!\n", alvo);
    else
        printf("Chave %d nao encontrada.\n", alvo);

    destruirArvore(raiz);
    raiz = NULL;

    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Free em Pré-ordem/Em-ordem (Use-After-Free / Segfault):**
   Fazer `free(raiz)` antes de chamar a recursão para os filhos (`raiz->esq` ou `raiz->dir`) gera um comportamento indefinido. A liberação **deve** ser feita estritamente em **Pós-ordem**.

2. **Esquecer o tratamento de ponteiro nulo (Caso Base):**
   Tentar acessar `raiz->chave` ou `raiz->esq` sem verificar `if (raiz == NULL)` primeiro causará Falha de Segmentação (*Segmentation Fault*).

3. **Perda de ponteiro na Inserção (Passagem por Valor):**
   Em funções que alteram a raiz (como a inserção), se você não retornar o novo ponteiro ou não utilizar ponteiro duplo (`No**`), as modificações serão perdidas ao sair do escopo da função.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função recursiva em C chamada `contarFolhas` que receba o ponteiro para a raiz de uma árvore binária e retorne a quantidade total de nós folha (nós que não possuem filho esquerdo nem filho direito).

**Gabarito:**

```c
int contarFolhas(No *raiz) {
    if (raiz == NULL) 
        return 0;
    if (raiz->esq == NULL && raiz->dir == NULL) 
        return 1;
    return contarFolhas(raiz->esq) + contarFolhas(raiz->dir);
}
```