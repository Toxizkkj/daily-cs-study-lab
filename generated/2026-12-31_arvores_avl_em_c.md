# Arvores AVL em C

## 1. Teoria e Complexidade

Uma Árvore AVL é uma Árvore Binária de Busca (BST) autobalanceada. A propriedade fundamental é que a diferença entre as alturas das subárvores esquerda e direita de qualquer nó (chamada de **Fator de Balanceamento - FB**) deve ser no máximo 1 em valor absoluto: $FB = altura(esquerda) - altura(direita) \in \{-1, 0, 1\}$. Se $|FB| > 1$, a árvore está desbalanceada e requer rotações.

As rotações reestruturam os nós mantendo a propriedade de BST:
- **Rotação Simples à Direita (LL):** Desbalanceamento à esquerda ($FB > 1$) com filho esquerdo $FB \ge 0$.
- **Rotação Simples à Esquerda (RR):** Desbalanceamento à direita ($FB < -1$) com filho direito $FB \le 0$.
- **Rotação Dupla Esquerda-Direita (LR):** Desbalanceamento à esquerda ($FB > 1$) com filho esquerdo $FB < 0$ (Rotação à esquerda no filho, depois à direita no pai).
- **Rotação Dupla Direita-Esquerda (RL):** Desbalanceamento à direita ($FB < -1$) com filho direito $FB > 0$ (Rotação à direita no filho, depois à esquerda no pai).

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

Node* rightRotate(Node *y) {
    Node *x = y->left;
    Node *T2 = x->right;

    x->right = y;
    y->left = T2;

    y->height = max(getHeight(y->left), getHeight(y->right)) + 1;
    x->height = max(getHeight(x->left), getHeight(x->right)) + 1;

    return x;
}

Node* leftRotate(Node *x) {
    Node *y = x->right;
    Node *T2 = y->left;

    y->left = x;
    x->right = T2;

    x->height = max(getHeight(x->left), getHeight(x->right)) + 1;
    y->height = max(getHeight(y->left), getHeight(y->right)) + 1;

    return y;
}

Node* insert(Node *node, int key) {
    if (node == NULL) return createNode(key);

    if (key < node->key)
        node->left = insert(node->left, key);
    else if (key > node->key)
        node->right = insert(node->right, key);
    else
        return node;

    node->height = 1 + max(getHeight(node->left), getHeight(node->right));

    int fb = getBalance(node);

    // LL
    if (fb > 1 && key < node->left->key)
        return rightRotate(node);

    // RR
    if (fb < -1 && key > node->right->key)
        return leftRotate(node);

    // LR
    if (fb > 1 && key > node->left->key) {
        node->left = leftRotate(node->left);
        return rightRotate(node);
    }

    // RL
    if (fb < -1 && key < node->right->key) {
        node->right = rightRotate(node->right);
        return leftRotate(node);
    }

    return node;
}

Node* getMinValueNode(Node *node) {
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
            Node *temp = getMinValueNode(root->right);
            root->key = temp->key;
            root->right = deleteNode(root->right, temp->key);
        }
    }

    if (root == NULL) return root;

    root->height = 1 + max(getHeight(root->left), getHeight(root->right));

    int fb = getBalance(root);

    // LL
    if (fb > 1 && getBalance(root->left) >= 0)
        return rightRotate(root);

    // LR
    if (fb > 1 && getBalance(root->left) < 0) {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }

    // RR
    if (fb < -1 && getBalance(root->right) <= 0)
        return leftRotate(root);

    // RL
    if (fb < -1 && getBalance(root->right) > 0) {
        root->right = rightRotate(root->right);
        return leftRotate(root);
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

void inOrder(Node *root) {
    if (root != NULL) {
        inOrder(root->left);
        printf("%d (FB: %d) ", root->key, getBalance(root));
        inOrder(root->right);
    }
}

int main() {
    Node *root = NULL;

    // Insercoes provocando rotaçoes
    root = insert(root, 10);
    root = insert(root, 20);
    root = insert(root, 30); // Rotaçao RR esperada
    root = insert(root, 40);
    root = insert(root, 50); // Rotaçao RR esperada
    root = insert(root, 25); // Rotaçao RL esperada

    printf("Em-Ordem: ");
    inOrder(root);
    printf("\n");

    // Busca
    int target = 25;
    Node *found = search(root, target);
    printf("Busca %d: %s\n", target, found ? "Encontrado" : "Nao encontrado");

    // Remocao
    root = deleteNode(root, 30);
    printf("Em-Ordem apos remover 30: ");
    inOrder(root);
    printf("\n");

    freeTree(root);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Acesso Direto ao Campo `height` de um Ponteiro NULO:**
   - *Erro:* Fazer `node->left->height` quando `node->left == NULL` causa **Segmentation Fault**.
   - *Solução:* Sempre usar uma função auxiliar `getHeight(Node *n)` que verifica se `n == NULL` e retorna 0.

2. **Esquecer de Atualizar a Altura Após as Rotações:**
   - *Erro:* Realizar os ponteiros da rotação sem recalcular as alturas dos nós modificados. O FB futuro será calculado com valores defasados, quebrando o balanço AVL.

3. **Ignorar Retorno das Funções Modificadoras (Perda de Raiz):**
   - *Erro:* Fazer `insert(root, val);` ou `rightRotate(root);` sem reatribuir o retorno: `root = insert(root, val);`. Se a raiz mudar durante a rotação, o ponteiro principal fica solto (dangling pointer/vazamento).

---

## 4. Exercicio com Gabarito

**Exercício:** Implemente uma função recursiva `int isAVL(Node *root)` que retorna `1` se a árvore for uma AVL válida (está balanceada em todos os nós) e `0` caso contrário.

**Gabarito:**

```c
int isAVL(Node *root) {
    if (root == NULL) return 1;

    int fb = getBalance(root);
    if (fb < -1 || fb > 1) return 0;

    return isAVL(root->left) && isAVL(root->right);
}
```