# Arvores AVL em C

## 1. Teoria e Complexidade
Uma Árvore AVL é uma árvore binária de busca (BST) auto-balanceada onde a diferença de altura entre as subárvores esquerda e direita de qualquer nó (Fator de Balanceamento: $FB = h_{esq} - h_{dir}$) deve ser estritamente $-1$, $0$ ou $+1$. Se $|FB| > 1$, a árvore é considerada desbalanceada e necessita de reajuste estrutural imediato.

A recuperação do balanceamento é feita através de quatro tipos de rotações: **Simples à Direita (LL)** (quando o nó tem $FB > 1$ e seu filho esquerdo tem $FB \ge 0$), **Simples à Esquerda (RR)** ($FB < -1$ e filho direito com $FB \le 0$), **Dupla à Direita (LR)** ($FB > 1$ e filho esquerdo com $FB < 0$) e **Dupla à Esquerda (RL)** ($FB < -1$ e filho direito com $FB > 0$). Esse mecanismo garante a altura limite $O(\log n)$.

| Operação | Tempo (Médio) | Tempo (Pior Caso) | Espaço (Pior Caso) |
| :--- | :--- | :--- | :--- |
| Busca | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ (Pilha) |
| Inserção | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ (Pilha) |
| Remoção | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ (Pilha) |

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
    node->height = 1;
    node->left = NULL;
    node->right = NULL;
    return node;
}

int getBalance(Node *n) {
    return n ? height(n->left) - height(n->right) : 0;
}

Node* rotateRight(Node *y) {
    Node *x = y->left;
    Node *T2 = x->right;

    x->right = y;
    y->left = T2;

    y->height = max(height(y->left), height(y->right)) + 1;
    x->height = max(height(x->left), height(x->right)) + 1;

    return x;
}

Node* rotateLeft(Node *x) {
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
        return rotateRight(node);

    // Caso RR
    if (balance < -1 && key > node->right->key)
        return rotateLeft(node);

    // Caso LR
    if (balance > 1 && key > node->left->key) {
        node->left = rotateLeft(node->left);
        return rotateRight(node);
    }

    // Caso RL
    if (balance < -1 && key < node->right->key) {
        node->right = rotateRight(node->right);
        return rotateLeft(node);
    }

    return node;
}

Node* minValueNode(Node* node) {
    Node* current = node;
    while (current->left != NULL)
        current = current->left;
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
            } else
                *root = *temp;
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

    // Rebalanceamento apos remocao
    if (balance > 1 && getBalance(root->left) >= 0)
        return rotateRight(root);

    if (balance > 1 && getBalance(root->left) < 0) {
        root->left = rotateLeft(root->left);
        return rotateRight(root);
    }

    if (balance < -1 && getBalance(root->right) <= 0)
        return rotateLeft(root);

    if (balance < -1 && getBalance(root->right) > 0) {
        root->right = rotateRight(root->right);
        return rotateLeft(root);
    }

    return root;
}

Node* search(Node* root, int key) {
    if (!root || root->key == key)
        return root;
    if (key < root->key)
        return search(root->left, key);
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
        printf("%d (h:%d, FB:%d) ", root->key, root->height, getBalance(root));
        printPreOrder(root->left);
        printPreOrder(root->right);
    }
}

int main() {
    Node *root = NULL;

    // Teste de insercoes que forcam rotacoes
    root = insert(root, 10);
    root = insert(root, 20);
    root = insert(root, 30); // Rotação RR
    root = insert(root, 40);
    root = insert(root, 50); // Rotação RR
    root = insert(root, 25); // Rotação RL

    printf("Pre-Ordem apos insercoes:\n");
    printPreOrder(root);
    printf("\n\n");

    // Teste de busca
    int target = 25;
    Node *found = search(root, target);
    printf("Busca por %d: %s\n", target, found ? "Encontrado" : "Nao Encontrado");

    // Teste de remocao
    root = deleteNode(root, 30);
    printf("Pre-Ordem apos remover 30:\n");
    printPreOrder(root);
    printf("\n");

    freeTree(root);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Acesso Direto à Altura de Ponteiro Nulo (`Segfault`)**: Tentar ler `node->left->height` diretamente sem verificar se `node->left` é `NULL`. **Solução**: Use sempre a função auxiliar `height(node)` que trata ponteiros nulos retornando `0`.
2. **Atualizar a Altura na Ordem Incorreta na Rotação**: Na rotação à direita (`rotateRight`), atualizar primeiro a altura da nova raiz `x` antes da altura da antiga raiz `y`. Como `x` passa a depender da altura atualizada de `y`, a altura de `y` deve ser recalculada estritamente **antes** da de `x`.
3. **Identificar Incorretamente Rotações Duplas (LR/RL)**: Assumir que se $FB_{pai} = 2$, uma rotação simples resolve. Se o filho esquerdo tiver $FB = -1$, aplicar apenas rotação simples à direita quebrará a ordenação da BST. É obrigatório fazer a rotação à esquerda no filho primeiro (LR).

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função recursiva `int isAVL(Node* root)` em C que retorna `1` se a árvore fornecida for uma AVL válida (respeitando a propriedade BST e $|FB| \le 1$) e `0` caso contrário.

**Gabarito:**

```c
int checkAVL(Node* root, int* height) {
    if (!root) {
        *height = 0;
        return 1;
    }

    int leftHeight = 0, rightHeight = 0;

    int leftValid = checkAVL(root->left, &leftHeight);
    int rightValid = checkAVL(root->right, &rightHeight);

    *height = max(leftHeight, rightHeight) + 1;

    int balance = leftHeight - rightHeight;

    // Checa limites de balanceamento
    if (balance < -1 || balance > 1) return 0;

    // Checa propriedade da BST
    if (root->left && root->left->key >= root->key) return 0;
    if (root->right && root->right->key <= root->key) return 0;

    return leftValid && rightValid;
}

int isAVL(Node* root) {
    int h = 0;
    return checkAVL(root, &h);
}
```