# Arvores AVL em C

## 1. Teoria e Complexidade

A Árvore AVL é uma Árvore Binária de Busca (BST) auto-balanceada. Para cada nó, a diferença entre as alturas de suas subárvores esquerda e direita — chamada de **Fator de Balanceamento (FB)** — deve ser estritamente $-1$, $0$ ou $1$ ($FB = \text{altura(esquerda)} - \text{altura(direita)}$). Se $|FB| > 1$, a árvore está desbalanceada e requer reorganização via rotações.

Desbalanceamentos à esquerda ($FB > 1$) utilizam rotação à direita (caso LL) ou rotação dupla esquerda-direita (caso LR). Desbalanceamentos à direita ($FB < -1$) utilizam rotação à esquerda (caso RR) ou rotação dupla direita-esquerda (caso RL). Essas operações garantem que a altura da árvore permaneça em $O(\log n)$, mantendo a eficiência máxima das operações.

| Operação | Caso Médio | Pior Caso | Espaço |
| :--- | :--- | :--- | :--- |
| Busca | $O(\log n)$ | $O(\log n)$ | $O(n)$ |
| Inserção | $O(\log n)$ | $O(\log n)$ | $O(n)$ |
| Remoção | $O(\log n)$ | $O(\log n)$ | $O(n)$ |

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

int getHeight(Node *n) {
    return (n == NULL) ? 0 : n->height;
}

int max(int a, int b) {
    return (a > b) ? a : b;
}

int getBalance(Node *n) {
    return (n == NULL) ? 0 : getHeight(n->left) - getHeight(n->right);
}

Node* createNode(int key) {
    Node *node = (Node*)malloc(sizeof(Node));
    node->key = key;
    node->height = 1;
    node->left = NULL;
    node->right = NULL;
    return node;
}

Node* rotateRight(Node *y) {
    Node *x = y->left;
    Node *T2 = x->right;

    x->right = y;
    y->left = T2;

    y->height = max(getHeight(y->left), getHeight(y->right)) + 1;
    x->height = max(getHeight(x->left), getHeight(x->right)) + 1;

    return x;
}

Node* rotateLeft(Node *x) {
    Node *y = x->right;
    Node *T2 = y->left;

    y->left = x;
    x->right = T2;

    x->height = max(getHeight(x->left), getHeight(x->right)) + 1;
    y->height = max(getHeight(y->left), getHeight(y->right)) + 1;

    return y;
}

Node* insertNode(Node *node, int key) {
    if (node == NULL) return createNode(key);

    if (key < node->key)
        node->left = insertNode(node->left, key);
    else if (key > node->key)
        node->right = insertNode(node->right, key);
    else
        return node;

    node->height = 1 + max(getHeight(node->left), getHeight(node->right));
    int fb = getBalance(node);

    // LL
    if (fb > 1 && key < node->left->key)
        return rotateRight(node);
    // RR
    if (fb < -1 && key > node->right->key)
        return rotateLeft(node);
    // LR
    if (fb > 1 && key > node->left->key) {
        node->left = rotateLeft(node->left);
        return rotateRight(node);
    }
    // RL
    if (fb < -1 && key < node->right->key) {
        node->right = rotateRight(node->right);
        return rotateLeft(node);
    }

    return node;
}

Node* minValueNode(Node *node) {
    Node *current = node;
    while (current->left != NULL)
        current = current->left;
    return current;
}

Node* deleteNode(Node *root, int key) {
    if (root == NULL) return root;

    if (key < root->key)
        root->left = deleteNode(root->left, key);
    else if (key > root->key)
        root->right = deleteNode(root->right, key);
    else {
        if ((root->left == NULL) || (root->right == NULL)) {
            Node *temp = root->left ? root->left : root->right;
            if (temp == NULL) {
                temp = root;
                root = NULL;
            } else {
                *root = *temp;
            }
            free(temp);
        } else {
            Node *temp = minValueNode(root->right);
            root->key = temp->key;
            root->right = deleteNode(root->right, temp->key);
        }
    }

    if (root == NULL) return root;

    root->height = 1 + max(getHeight(root->left), getHeight(root->right));
    int fb = getBalance(root);

    // LL
    if (fb > 1 && getBalance(root->left) >= 0)
        return rotateRight(root);
    // LR
    if (fb > 1 && getBalance(root->left) < 0) {
        root->left = rotateLeft(root->left);
        return rotateRight(root);
    }
    // RR
    if (fb < -1 && getBalance(root->right) <= 0)
        return rotateLeft(root);
    // RL
    if (fb < -1 && getBalance(root->right) > 0) {
        root->right = rotateRight(root->right);
        return rotateLeft(root);
    }

    return root;
}

Node* search(Node *root, int key) {
    if (root == NULL || root->key == key)
        return root;
    if (key < root->key)
        return search(root->left, key);
    return search(root->right, key);
}

void freeTree(Node *root) {
    if (root != NULL) {
        freeTree(root->left);
        freeTree(root->right);
        free(root);
    }
}

void printPreOrder(Node *root) {
    if (root != NULL) {
        printf("%d ", root->key);
        printPreOrder(root->left);
        printPreOrder(root->right);
    }
}

int main() {
    Node *root = NULL;

    int values[] = {10, 20, 30, 40, 50, 25};
    for (int i = 0; i < 6; i++) {
        root = insertNode(root, values[i]);
    }

    printf("Pre-Ordem apos insercoes: ");
    printPreOrder(root);
    printf("\n");

    root = deleteNode(root, 30);
    printf("Pre-Ordem apos remover 30: ");
    printPreOrder(root);
    printf("\n");

    Node *found = search(root, 25);
    if (found) printf("Chave 25 encontrada na AVL.\n");

    freeTree(root);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Calculo de Altura com Ponteiro `NULL` (Segmentation Fault):** Tentar acessar `node->height` diretamente em um ponteiro nulo gera falha de segmentação. Sempre use uma função utilitária (ex: `getHeight(Node* n)`) que valida `n == NULL` e retorna 0.
2. **Atualização Incorreta da Altura Pós-Rotação:** Não recalcular as alturas dos nós modificados (tanto do nó que desceu quanto do nó que subiu) na ordem correta (primeiro o nó de baixo, depois a nova raiz) quebra os cálculos de FB nas chamadas recursivas superiores.
3. **Determinação Errada do Tipo de Rotação Dupla:** Confundir a condição do filho para rotação dupla. No desbalanceamento à esquerda ($FB > 1$), se a inserção ocorreu na subárvore **direita** do filho esquerdo (ou se $FB(\text{filho esquerdo}) < 0$), o caso é LR e exige Rotação à Esquerda no filho antes da Rotação à Direita no pai.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função recursiva `int isAVL(Node *root)` que retorne `1` se a árvore dada for uma AVL válida e `0` caso contrário. A função deve verificar se a propriedade de BST é respeitada e se o fator de balanceamento de todos os nós está no intervalo $[-1, 1]$.

**Gabarito:**

```c
int checkAVL(Node *root, int *height) {
    if (root == NULL) {
        *height = 0;
        return 1;
    }

    int leftHeight = 0, rightHeight = 0;
    
    if (!checkAVL(root->left, &leftHeight) || !checkAVL(root->right, &rightHeight))
        return 0;

    // Verifica ordenacao de BST simples com filhos diretos
    if (root->left && root->left->key >= root->key) return 0;
    if (root->right && root->right->key <= root->key) return 0;

    // Valida Fator de Balanceamento
    int fb = leftHeight - rightHeight;
    if (fb < -1 || fb > 1) return 0;

    *height = max(leftHeight, rightHeight) + 1;
    return 1;
}

int isAVL(Node *root) {
    int height = 0;
    return checkAVL(root, &height);
}
```