# Arvores Binarias em C

## 1. Teoria e Complexidade

Uma **Árvore Binária** é uma estrutura de dados hierárquica não linear composta por nós, onde cada nó contém um valor e no máximo dois ponteiros para seus filhos: esquerdo (`esq`) e direito (`dir`). A recursão é a forma primária de manipulação desta estrutura.

Os percursos definem a ordem de processamento dos nós:
* **Pré-ordem (V-E-D):** Processa a Raiz (Visita), depois subárvore Esquerda, depois Direita. Ideal para duplicar/copiar a árvore.
* **Em-ordem (E-V-D):** Processa Esquerda, Raiz, Direita. Em Árvores Binárias de Busca (BST), produz os elementos ordenados.
* **Pós-ordem (E-D-V):** Processa Esquerda, Direita e por último a Raiz. Obligatório para **desalocação de memória** (`free`), pois garante que os filhos sejam liberados antes do nó pai.

| Operação | Caso Médio | Pior Caso | Espaço (Auxiliar/Pilha) |
| :--- | :--- | :--- | :--- |
| Inserção / Busca | $O(\log n)$ | $O(n)$ | $O(h)$ |
| Percursos (Pré/Em/Pós) | $O(n)$ | $O(n)$ | $O(h)$ |
| Cálculo de Altura | $O(n)$ | $O(n)$ | $O(h)$ |

*(Onde $n$ é o número de nós e $h$ é a altura da árvore).*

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

No* criarNo(int valor) {
    No* novo = (No*)malloc(sizeof(No));
    novo->chave = valor;
    novo->esq = NULL;
    novo->dir = NULL;
    return novo;
}

No* inserir(No* raiz, int valor) {
    if (raiz == NULL) return criarNo(valor);
    if (valor < raiz->chave) 
        raiz->esq = inserir(raiz->esq, valor);
    else if (valor > raiz->chave) 
        raiz->dir = inserir(raiz->dir, valor);
    return raiz;
}

void preOrdem(No* raiz) {
    if (raiz != NULL) {
        printf("%d ", raiz->chave);
        preOrdem(raiz->esq);
        preOrdem(raiz->dir);
    }
}

void emOrdem(No* raiz) {
    if (raiz != NULL) {
        emOrdem(raiz->esq);
        printf("%d ", raiz->chave);
        emOrdem(raiz->dir);
    }
}

void posOrdem(No* raiz) {
    if (raiz != NULL) {
        posOrdem(raiz->esq);
        posOrdem(raiz->dir);
        printf("%d ", raiz->chave);
    }
}

int altura(No* raiz) {
    if (raiz == NULL) return -1;
    int altEsq = altura(raiz->esq);
    int altDir = altura(raiz->dir);
    return (altEsq > altDir ? altEsq : altDir) + 1;
}

void destruirArvore(No* raiz) {
    if (raiz != NULL) {
        destruirArvore(raiz->esq);
        destruirArvore(raiz->dir);
        free(raiz);
    }
}

int main() {
    No* raiz = NULL;

    raiz = inserir(raiz, 50);
    raiz = inserir(raiz, 30);
    raiz = inserir(raiz, 70);
    raiz = inserir(raiz, 20);
    raiz = inserir(raiz, 40);

    printf("Pre-ordem: ");
    preOrdem(raiz);
    printf("\nEm-ordem:  ");
    emOrdem(raiz);
    printf("\nPos-ordem: ");
    posOrdem(raiz);

    printf("\nAltura da arvore: %d\n", altura(raiz));

    destruirArvore(raiz);
    raiz = NULL;

    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Uso de Pré-ordem para Desalocação (`free` precoce):**
   Liberar o nó pai antes dos nós filhos (`free(raiz); destruir(raiz->esq);`) gera um erro de *Use-After-Free* ou *Segmentation Fault*, pois o ponteiro `raiz->esq` é lido de uma memória já desalocada. A desalocação **deve ser obrigatoriamente em Pós-ordem**.

2. **Esquecer o Caso Base da Recursão:**
   Acessar `raiz->esq` sem verificar se `raiz == NULL` causa *Segmentation Fault*. Toda função recursiva sobre árvores deve tratar o nó nulo primeiro.

3. **Perda de Referência na Atribuição de Inserção:**
   Fazer `inserir(raiz->esq, valor)` sem reatribuir o retorno (`raiz->esq = inserir(raiz->esq, valor)`) impede que a subárvore seja ligada corretamente ao nó pai ao alocar o primeiro ponteiro `NULL`.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função recursiva em C com a assinatura `int contarFolhas(No* raiz)` que retorne o número total de nós folha (nós que não possuem filho esquerdo nem filho direito) de uma árvore binária.

### Gabarito Explicado

```c
int contarFolhas(No* raiz) {
    // Caso 1: Arvore vazia ou fim da ramificacao
    if (raiz == NULL) {
        return 0;
    }
    // Caso 2: O no atual e uma folha (ambos os filhos sao NULL)
    if (raiz->esq == NULL && raiz->dir == NULL) {
        return 1;
    }
    // Caso 3: Soma folhas da esquerda com folhas da direita
    return contarFolhas(raiz->esq) + contarFolhas(raiz->dir);
}
```