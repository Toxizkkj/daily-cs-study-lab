# Árvores B em C

## 1. Teoria e Complexidade

Uma **Árvore B** é uma estrutura de dados de busca multi-caminho auto-balanceada, projetada para otimizar operações de leitura e escrita em blocos de memória secundária (como discos e bancos de dados). Diferente das árvores binárias, cada nó de uma Árvore B de grau mínimo $T$ ($T \ge 2$) pode conter múltiplas chaves e múltiplos filhos:
* **Chaves por nó:** Todo nó (exceto a raiz) deve conter pelo menos $T-1$ chaves e no máximo $2T-1$ chaves. A raiz deve conter pelo menos 1 chave.
* **Filhos por nó:** Um nó com $n$ chaves possui exatamente $n+1$ ponteiros para filhos.
* **Propriedade de altura:** Todas as folhas estão estritamente no mesmo nível (mesma profundidade).

A inserção ocorre sempre nas folhas. Quando um nó atinge o limite máximo de $2T-1$ chaves, ocorre a operação de **Split (Divisão)**: a chave mediana sobe para o nó pai e o nó cheio é dividido em dois nós com $T-1$ chaves cada. Se a raiz estiver cheia, uma nova raiz é criada, aumentando a altura da árvore em 1.

### Complexidade

| Operação | Caso Médio | Pior Caso | Espaço |
| :--- | :--- | :--- | :--- |
| **Busca** | $O(\log n)$ | $O(\log n)$ | $O(n)$ |
| **Inserção** | $O(\log n)$ | $O(\log n)$ | $O(n)$ |
| **Remoção** | $O(\log n)$ | $O(\log n)$ | $O(n)$ |

---

## 2. Implementação Completa em C

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>

#define T 2 // Grau minimo (Max chaves = 2T-1 = 3, Max filhos = 2T = 4)

typedef struct NoB {
    int chaves[2 * T - 1];
    struct NoB *filhos[2 * T];
    int n;
    bool folha;
} NoB;

NoB* criar_no(bool folha) {
    NoB *novo = (NoB*) malloc(sizeof(NoB));
    novo->n = 0;
    novo->folha = folha;
    for (int i = 0; i < 2 * T; i++) {
        novo->filhos[i] = NULL;
    }
    return novo;
}

NoB* buscar(NoB *raiz, int k) {
    if (raiz == NULL) return NULL;
    int i = 0;
    while (i < raiz->n && k > raiz->chaves[i]) {
        i++;
    }
    if (i < raiz->n && k == raiz->chaves[i]) {
        return raiz;
    }
    if (raiz->folha) {
        return NULL;
    }
    return buscar(raiz->filhos[i], k);
}

void dividir_filho(NoB *x, int i, NoB *y) {
    NoB *z = criar_no(y->folha);
    z->n = T - 1;

    for (int j = 0; j < T - 1; j++) {
        z->chaves[j] = y->chaves[j + T];
    }

    if (!y->folha) {
        for (int j = 0; j < T; j++) {
            z->filhos[j] = y->filhos[j + T];
        }
    }

    y->n = T - 1;

    for (int j = x->n; j >= i + 1; j--) {
        x->filhos[j + 1] = x->filhos[j];
    }
    x->filhos[i + 1] = z;

    for (int j = x->n - 1; j >= i; j--) {
        x->chaves[j + 1] = x->chaves[j];
    }
    x->chaves[i] = y->chaves[T - 1];
    x->n += 1;
}

void inserir_nao_cheio(NoB *x, int k) {
    int i = x->n - 1;
    if (x->folha) {
        while (i >= 0 && x->chaves[i] > k) {
            x->chaves[i + 1] = x->chaves[i];
            i--;
        }
        x->chaves[i + 1] = k;
        x->n += 1;
    } else {
        while (i >= 0 && x->chaves[i] > k) {
            i--;
        }
        i++;
        if (x->filhos[i]->n == 2 * T - 1) {
            dividir_filho(x, i, x->filhos[i]);
            if (x->chaves[i] < k) {
                i++;
            }
        }
        inserir_nao_cheio(x->filhos[i], k);
    }
}

NoB* inserir(NoB *raiz, int k) {
    if (raiz == NULL) {
        raiz = criar_no(true);
        raiz->chaves[0] = k;
        raiz->n = 1;
        return raiz;
    }
    if (raiz->n == 2 * T - 1) {
        NoB *s = criar_no(false);
        s->filhos[0] = raiz;
        dividir_filho(s, 0, raiz);
        int i = 0;
        if (s->chaves[0] < k) i++;
        inserir_nao_cheio(s->filhos[i], k);
        return s;
    } else {
        inserir_nao_cheio(raiz, k);
        return raiz;
    }
}

void remover_chave_folha(NoB *no, int idx) {
    for (int i = idx + 1; i < no->n; ++i) {
        no->chaves[i - 1] = no->chaves[i];
    }
    no->n--;
}

void em_ordem(NoB *raiz) {
    if (raiz != NULL) {
        int i;
        for (i = 0; i < raiz->n; i++) {
            if (!raiz->folha) em_ordem(raiz->filhos[i]);
            printf("%d ", raiz->chaves[i]);
        }
        if (!raiz->folha) em_ordem(raiz->filhos[i]);
    }
}

void liberar_arvore(NoB *raiz) {
    if (raiz != NULL) {
        if (!raiz->folha) {
            for (int i = 0; i <= raiz->n; i++) {
                liberar_arvore(raiz->filhos[i]);
            }
        }
        free(raiz);
    }
}

int main() {
    NoB *raiz = NULL;
    int chaves[] = {10, 20, 5, 6, 12, 30, 7, 17};
    int num_chaves = sizeof(chaves) / sizeof(chaves[0]);

    for (int i = 0; i < num_chaves; i++) {
        raiz = inserir(raiz, chaves[i]);
    }

    printf("Impressao Em-Ordem: ");
    em_ordem(raiz);
    printf("\n");

    int busca_val = 12;
    NoB *res = buscar(raiz, busca_val);
    printf("Busca por %d: %s\n", busca_val, res ? "Encontrado" : "Nao encontrado");

    if (raiz->folha && raiz->n > T - 1) {
        remover_chave_folha(raiz, 0);
        printf("Apos remover primeiro elemento da folha: ");
        em_ordem(raiz);
        printf("\n");
    }

    liberar_arvore(raiz);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Acessar `filhos[n]` Incorretamente:**
   Lembre-se de que um nó com $n$ chaves possui exatamente $n+1$ filhos (índices `0` até `n`). Percorrer ponteiros de filhos até `n-1` deixa de visitar o último subárvore, gerando perda de dados na busca ou vazamento de memória no descarte.

2. **Esquecer de Atualizar a Raiz no Split:**
   Quando a raiz fica cheia ($2T-1$ chaves), uma nova raiz precisa ser criada e o ponteiro principal atualizado. Ignorar o retorno da função `inserir` fará o programa manter a raiz antiga ou causar `Segmentation Fault`.

3. **Remoção sem Redimensionamento:**
   Remover uma chave de um nó que já possui o número mínimo de chaves ($T-1$) sem fazer *empréstimo* (redistribuição com o irmão) ou *fusão* (*merge*) viola a propriedade fundamental da Árvore B, desbalanceando a estrutura.

---

## 4. Exercício com Gabarito

**Enunciado:** Escreva uma função recursiva em C `int contar_chaves(NoB *raiz)` que receba o ponteiro para a raiz de uma Árvore B e retorne a quantidade total de chaves armazenadas em toda a estrutura.

**Gabarito:**

```c
int contar_chaves(NoB *raiz) {
    if (raiz == NULL) return 0;

    int total = raiz->n; // Soma as chaves do no atual

    // Se nao for folha, recursivamente soma as chaves de todos os n+1 filhos
    if (!raiz->folha) {
        for (int i = 0; i <= raiz->n; i++) {
            total += contar_chaves(raiz->filhos[i]);
        }
    }

    return total;
}
```