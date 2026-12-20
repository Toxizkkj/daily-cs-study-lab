# Arvores AVL em C

## 1. Teoria e Complexidade

Uma Árvore AVL é uma árvore binária de busca (BST) auto-balanceada na qual a diferença de altura entre as subárvores esquerda e direita de qualquer nó (chamada de **Fator de Balanceamento - FB**) é no máximo 1. O FB é calculado como $FB = altura(esquerda) - altura(direita)$. Quando um nó atinge $FB = 2$ ou $FB = -2$, a árvore está desbalanceada e exige reestruturação via rotações.

As rotações mantêm a propriedade da BST e reestabelecem o equilíbrio em tempo $O(1)$. Existem quatro tipos: **Simples à Direita (LL)** para desbalanceamento à esquerda-esquerda, **Simples à Esquerda (RR)** para direita-direita, **Dupla Esquerda-Direita (LR)** e **Dupla Direita-Esquerda (RL)**. Devido ao balanceamento estrito, a altura da árvore é sempre garantida como $O(\log n)$, evitando a degradação para lista encadeada ($O(n)$).

| Operação | Melhor Caso | Caso Médio | Pior Caso | Espaço (Auxiliar) |
| :--- | :--- | :--- | :--- | :--- |
| **Busca** | $O(1)$ | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ (Pilha de recursão) |
| **Inserção** | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ |
| **Remoção** | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ |
| **Espaço Total** | $O(n)$ | $O(n)$ | $O(n)$ | $O(n)$ |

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
    return (n == NULL) ? 0 : n->height;
}

int max(int a, int b) {
    return (a > b) ? a : b;
}

Node* createNode(int key) {
    Node *node = (Node*)malloc(sizeof(Node));
    node->key = key;
    node->height = 1;
    node->left = NULL;
    node->right = NULL;
    return node;
}

int getBalance(Node *n) {
    return (n == NULL) ? 0 : height(n->left) - height(n->right);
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

Node* insert(Node *node, int key) {
    if (node == NULL) return createNode(key);

    if (key < node->key)
        node->left = insert(node->left, key);
    else if (key > node->key)
        node->right = insert(node->right, key);
    else
        return node;

    node->height = 1 + max(height(node->left), height(node->right));

    int fb = getBalance(node);

    // Caso LL (Rotação Simples à Direita)
    if (fb > 1 && key < node->left->key)
        return rotateRight(node);

    // Caso RR (Rotação Simples à Esquerda)
    if (fb < -1 && key > node->right->key)
        return rotateLeft(node);

    // Caso LR (Rotação Dupla Esquerda-Direita)
    if (fb > 1 && key > node->left->key) {
        node->left = rotateLeft(node->left);
        return rotateRight(node);
    }

    // Caso RL (Rotação Dupla Direita-Esquerda)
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

    root->height = 1 + max(height(root->left), height(root->right));

    int fb = getBalance(root);

    // Caso LL
    if (fb > 1 && getBalance(root->left) >= 0)
        return rotateRight(root);

    // Caso LR
    if (fb > 1 && getBalance(root->left) < 0) {
        root->left = rotateLeft(root->left);
        return rotateRight(root);
    }

    // Caso RR
    if (fb < -1 && getBalance(root->right) <= 0)
        return rotateLeft(root);

    // Caso RL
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

void inOrder(Node *root) {
    if (root != NULL) {
        inOrder(root->left);
        printf("%d (FB: %d) ", root->key, getBalance(root));
        inOrder(root->right);
    }
}

int main() {
    Node *root = NULL;

    // Teste de inserções que forçam rotações
    int keys[] = {10, 20, 30, 40, 50, 25};
    int n = sizeof(keys) / sizeof(keys[0]);

    for (int i = 0; i < n; i++)
        root = insert(root, keys[i]);

    printf("Em-Ordem com FB da AVL gerada:\n");
    inOrder(root);
    printf("\n");

    // Teste de Busca
    int target = 25;
    Node *found = search(root, target);
    if (found)
        printf("Chave %d encontrada!\n", target);
    else
        printf("Chave %d nao encontrada.\n", target);

    // Teste de Remoção
    root = deleteNode(root, 30);
    printf("Em-Ordem apos remover 30:\n");
    inOrder(root);
    printf("\n");

    freeTree(root);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Acessar ponteiros nulos ao calcular Altura/FB**: Tentativa de acessar diretamente `node->left->height` quando `node->left` é `NULL`. Causa *Segmentation Fault*. Sempre use uma função auxiliar (como `height(Node *n)`) que trata o caso base `NULL` retornando `0`.
2. **Ordem incorreta de atualização da altura durante rotações**: Atualizar a altura do nó pai antes do nó filho que subiu na árvore produz alturas incorretas, propagando erros de balanceamento. **Regra:** Atualize primeiro a altura do nó baixado (antiga raiz) e só depois a do novo nó raiz.
3. **Errar os casos das rotações duplas (LR e RL)**: Tratar um nó desbalanceado em forma de "joelho" (ex: nó desbalanceado à esquerda, mas com filho desbalanceado à direita) como rotação simples. Inserir em um cenário LR e aplicar apenas rotação à direita quebra a ordenação da BST ou mantém a árvore desbalanceada.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função em C `int checkAVL(Node *root)` que verifica se uma árvore binária qualquer atende aos requisitos de uma árvore AVL (retorna `1` se for AVL válida e `0` se não for). Suponha que a propriedade de BST já é válida.

**Gabarito:**

```c
// Função auxiliar que calcula a altura e detecta desbalanceamento simultaneamente
int checkAVLHelper(Node *root) {
    if (root == NULL) return 0;

    int leftHeight = checkAVLHelper(root->left);
    if (leftHeight == -1) return -1; // Subárvore esquerda inválida

    int rightHeight = checkAVLHelper(root->right);
    if (rightHeight == -1) return -1; // Subárvore direita inválida

    // Verifica o Fator de Balanceamento
    if (abs(leftHeight - rightHeight) > 1) return -1;

    // Retorna a altura atual caso esteja balanceado
    return 1 + (leftHeight > rightHeight ? leftHeight : rightHeight);
}

int checkAVL(Node *root) {
    return checkAVLHelper(root) != -1;
}
```
*Explicação:* A solução utiliza uma varredura pós-ordem. Se em qualquer nó a diferença entre a altura esquerda e direita for maior que 1, a função propaga `-1` indicando falha. O algoritmo roda em tempo $O(n)$ sem calcular a altura repetidamente.