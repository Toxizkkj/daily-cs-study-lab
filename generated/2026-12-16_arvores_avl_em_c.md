# Arvores AVL em C

## 1. Teoria e Complexidade

Uma Árvore AVL é uma árvore binária de busca autobalanceada onde a diferença entre as alturas das subárvores esquerda e direita de qualquer nó — chamada de **Fator de Balanceamento (FB)** — deve ser no máximo 1 em valor absoluto:

$$\text{FB(nó)} = \text{altura}(\text{esquerda}) - \text{altura}(\text{direita}) \in \{-1, 0, 1\}$$

Quando uma inserção ou remoção viola essa propriedade ($\text{FB} = 2$ ou $\text{FB} = -2$), a árvore executa **rotações** (Simples: LL, RR ou Duplas: LR, RL) para reestabelecer o equilíbrio local em tempo constante $O(1)$. Esse mecanismo garante que a altura da árvore permaneça estritamente restrita a $O(\log n)$, evitando a degradação para $O(n)$ comum em Árvores Binárias de Busca degeneradas.

| Operação | Caso Médio | Pior Caso | Espaço |
| :--- | :--- | :--- | :--- |
| **Busca** | $O(\log n)$ | $O(\log n)$ | $O(1)$ |
| **Inserção** | $O(\log n)$ | $O(\log n)$ | $O(\log n)^*$ |
| **Remoção** | $O(\log n)$ | $O(\log n)$ | $O(\log n)^*$ |

*\*Considerando a pilha de recursão.*

---

## 2. Implementacao Completa em C

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int key;
    int height;
    struct Node *left;
    struct Node *right;
} Node;

int height(Node *n) {
    return n ? n->height : 0;
}

int max(int a, int b) {
    return (a > b) ? a : b;
}

Node* createNode(int key) {
    Node* node = (Node*)malloc(sizeof(Node));
    node->key = key;
    node->left = NULL;
    node->right = NULL;
    node->height = 1;
    return node;
}

int getBalance(Node *n) {
    return n ? height(n->left) - height(n->right) : 0;
}

Node* rightRotate(Node *y) {
    Node *x = y->left;
    Node *T2 = x->right;

    x->right = y;
    y->left = T2;

    y->height = max(height(y->left), height(y->right)) + 1;
    x->height = max(height(x->left), height(x->right)) + 1;

    return x;
}

Node* leftRotate(Node *x) {
    Node *y = x->right;
    Node *T2 = y->left;

    y->left = x;
    x->right = T2;

    x->height = max(height(x->left), height(x->right)) + 1;
    y->height = max(height(y->left), height(y->right)) + 1;

    return y;
}

Node* insert(Node* node, int key) {
    if (!node) return createNode(key);

    if (key < node->key)
        node->left = insert(node->left, key);
    else if (key > node->key)
        node->right = insert(node->right, key);
    else
        return node;

    node->height = 1 + max(height(node->left), height(node->right));
    int balance = getBalance(node);

    // Caso LL
    if (balance > 1 && key < node->left->key)
        return rightRotate(node);

    // Caso RR
    if (balance < -1 && key > node->right->key)
        return leftRotate(node);

    // Caso LR
    if (balance > 1 && key > node->left->key) {
        node->left = leftRotate(node->left);
        return rightRotate(node);
    }

    // Caso RL
    if (balance < -1 && key < node->right->key) {
        node->right = rightRotate(node->right);
        return leftRotate(node);
    }

    return node;
}

Node* minValueNode(Node* node) {
    Node* current = node;
    while (current->left) current = current->left;
    return current;
}

Node* deleteNode(Node* root, int key) {
    if (!root) return root;

    if (key < root->key)
        root->left = deleteNode(root->left, key);
    else if (key > root->key)
        root->right = deleteNode(root->right, key);
    else {
        if (!root->left || !root->right) {
            Node *temp = root->left ? root->left : root->right;
            if (!temp) {
                temp = root;
                root = NULL;
            } else {
                *root = *temp;
            }
            free(temp);
        } else {
            Node* temp = minValueNode(root->right);
            root->key = temp->key;
            root->right = deleteNode(root->right, temp->key);
        }
    }

    if (!root) return root;

    root->height = 1 + max(height(root->left), height(root->right));
    int balance = getBalance(root);

    // Rebalanceamento na remocao
    if (balance > 1 && getBalance(root->left) >= 0)
        return rightRotate(root);

    if (balance > 1 && getBalance(root->left) < 0) {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }

    if (balance < -1 && getBalance(root->right) <= 0)
        return leftRotate(root);

    if (balance < -1 && getBalance(root->right) > 0) {
        root->right = rightRotate(root->right);
        return leftRotate(root);
    }

    return root;
}

Node* search(Node* root, int key) {
    if (!root || root->key == key) return root;
    if (key < root->key) return search(root->left, key);
    return search(root->right, key);
}

void freeTree(Node* root) {
    if (root) {
        freeTree(root->left);
        freeTree(root->right);
        free(root);
    }
}

void printPreOrder(Node *root) {
    if (root) {
        printf("%d(h=%d) ", root->key, root->height);
        printPreOrder(root->left);
        printPreOrder(root->right);
    }
}

int main() {
    Node *root = NULL;

    // Teste de insercoes desencadeando rotacoes
    int keys[] = {10, 20, 30, 40, 50, 25};
    for (int i = 0; i < 6; i++) {
        root = insert(root, keys[i]);
    }

    printf("Pre-Ordem apos insercoes: ");
    printPreOrder(root);
    printf("\n");

    // Teste de busca
    Node *found = search(root, 25);
    printf("Busca por 25: %s\n", found ? "Encontrado" : "Nao encontrado");

    // Teste de remocao
    root = deleteNode(root, 30);
    printf("Pre-Ordem apos remover 30: ");
    printPreOrder(root);
    printf("\n");

    freeTree(root);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Acesso Direto ao Ponteiro `NULL` ao Calcular Altura/FB:**
   * **Erro:** Escrever `node->left->height` sem verificar se `node->left` é `NULL`.
   * **Consequência:** *Segmentation Fault*.
   * **Solução:** Usar sempre uma função utilitária como `height(Node *n)` que trata ponteiros nulos retornando `0`.

2. **Inversão da Ordem nas Rotações Duplas (LR e RL):**
   * **Erro:** Na rotação LR, tentar aplicar a rotação à direita no nó pai antes de aplicar a rotação à esquerda no filho esquerdo.
   * **Consequência:** A árvore continua desbalanceada ou perde a propriedade de Busca Binária (BST).
   * **Solução:** No caso LR: Primeiro `leftRotate(node->left)`, depois `rightRotate(node)`.

3. **Esquecer de Atualizar as Alturas Pós-Rotação:**
   * **Erro:** Realizar a troca de ponteiros nas rotações simples sem recalcular a altura dos nós envolvidos (`x` e `y`).
   * **Consequência:** Fatores de balanceamento futuros serão calculados com alturas incorretas, propagando erros por toda a árvore.

---

## 4. Exercicio com Gabarito

**Enunciado:**
Dada uma Árvore AVL inicialmente vazia, insira sequencialmente as chaves: `30, 20, 10`. Identifique qual nó ficou desbalanceado, qual o valor do seu Fator de Balanceamento (considere $FB = h_{esq} - h_{dir}$), o tipo de rotação necessária e a estrutura final da árvore em Pré-Ordem.

---

**Gabarito Explicado:**

1. **Inserção do 30:** Raiz da árvore (Altura = 1).
2. **Inserção do 20:** Filho esquerdo de 30 (FB do 30 = 1).
3. **Inserção do 10:** Filho esquerdo de 20.
   * **Alturas:** `10` tem $h=1$, `20` tem $h=2$, `30` tem $h=3$.
   * **Cálculo dos Fatores de Balanceamento:**
     * Nó `10`: $FB = 0 - 0 = 0$
     * Nó `20`: $FB = 1 - 0 = 1$
     * Nó `30`: $FB = 2 - 0 = 2$ **(Desbalanceado)**
   * **Diagnóstico:** Nó desbalanceado = `30`, $FB = +2$. Como o elemento foi inserido na subárvore *esquerda* do filho *esquerdo* (`10 < 20`), trata-se de um caso **LL (Left-Left)**.
   * **Ação:** Rotação Simples à Direita (`rightRotate`) no nó `30`.

**Resultado em Pré-Ordem após rotação:** `20(h=2) 10(h=1) 30(h=1)`
*(O nó 20 torna-se a nova raiz, com 10 à esquerda e 30 à direita).*