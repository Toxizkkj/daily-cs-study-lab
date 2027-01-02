# Arvores Binarias de Busca (BST) em C

## 1. Teoria e Complexidade

Uma Árvore Binária de Busca (BST) é uma estrutura de dados hierárquica baseada em nós, onde cada nó possui no máximo dois filhos (esquerdo e direito). A **propriedade de ordenação** estabelece que, para qualquer nó $N$: todos os elementos na subárvore esquerda de $N$ possuem chaves **menores** que a chave de $N$, e todos os elementos na subárvore direita possuem chaves **maiores** que a chave de $N$.

A eficiência das operações de busca, inserção e remoção depende diretamente da altura $h$ da árvore. Em uma árvore balanceada, a altura é $O(\log n)$. No pior caso, quando os elementos são inseridos em ordem já ordenada, a árvore se degrada em uma lista encadeada, resultando em altura $h = O(n)$.

| Operação | Caso Médio (Balanceada) | Pior Caso (Degenerada) | Complexidade de Espaço |
| :--- | :--- | :--- | :--- |
| **Busca** | $O(\log n)$ | $O(n)$ | $O(h)$ * (pilha de recursão) |
| **Inserção** | $O(\log n)$ | $O(n)$ | $O(h)$ |
| **Remoção** | $O(\log n)$ | $O(n)$ | $O(h)$ |

---

## 2. Implementacao Completa em C

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int val;
    struct Node *left;
    struct Node *right;
} Node;

Node* create_node(int val) {
    Node* new_node = (Node*)malloc(sizeof(Node));
    new_node->val = val;
    new_node->left = NULL;
    new_node->right = NULL;
    return new_node;
}

Node* insert(Node* root, int val) {
    if (root == NULL) return create_node(val);
    
    if (val < root->val)
        root->left = insert(root->left, val);
    else if (val > root->val)
        root->right = insert(root->right, val);
        
    return root;
}

Node* search(Node* root, int val) {
    if (root == NULL || root->val == val) return root;
    
    if (val < root->val)
        return search(root->left, val);
    return search(root->right, val);
}

Node* find_min(Node* root) {
    while (root->left != NULL)
        root = root->left;
    return root;
}

Node* remove_node(Node* root, int val) {
    if (root == NULL) return NULL;

    if (val < root->val) {
        root->left = remove_node(root->left, val);
    } else if (val > root->val) {
        root->right = remove_node(root->right, val);
    } else {
        // Caso 1: Folha (0 filhos) ou Caso 2: Apenas 1 filho
        if (root->left == NULL) {
            Node* temp = root->right;
            free(root);
            return temp;
        } else if (root->right == NULL) {
            Node* temp = root->left;
            free(root);
            return temp;
        }
        
        // Caso 3: 2 filhos (Substitui pelo sucessor em-ordem)
        Node* temp = find_min(root->right);
        root->val = temp->val;
        root->right = remove_node(root->right, temp->val);
    }
    return root;
}

void free_tree(Node* root) {
    if (root == NULL) return;
    free_tree(root->left);
    free_tree(root->right);
    free(root);
}

void inorder(Node* root) {
    if (root != NULL) {
        inorder(root->left);
        printf("%d ", root->val);
        inorder(root->right);
    }
}

int main() {
    Node* root = NULL;

    // Inserção
    root = insert(root, 50);
    root = insert(root, 30);
    root = insert(root, 20);
    root = insert(root, 40);
    root = insert(root, 70);
    root = insert(root, 60);
    root = insert(root, 80);

    printf("Em-ordem original: ");
    inorder(root);
    printf("\n");

    // Busca
    int target = 40;
    Node* found = search(root, target);
    printf("Busca (%d): %s\n", target, found ? "Encontrado" : "Nao encontrado");

    // Remocao Caso 1: Folha (20)
    root = remove_node(root, 20);
    // Remocao Caso 2: 1 filho (se ajustado) ou Caso 3: 2 filhos (50 - raiz)
    root = remove_node(root, 50);

    printf("Em-ordem apos remocoes (20 e 50): ");
    inorder(root);
    printf("\n");

    free_tree(root);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Perda de ponteiro de retorno na remoção/inserção:**
   Esquecer de reatribuir o retorno das funções recursivas (`root->left = insert(root->left, val);`). Se fizer apenas `insert(root->left, val);`, a subárvore alterada ou criada não é conectada ao nó pai, gerando desfragmentação da árvore e vazamento de memória.

2. **Dangling Pointer na remoção com 2 filhos:**
   Copiar o ponteiro do nó sucessor em vez de apenas copiar seu **valor** (`root->val = temp->val`). Se você tentar mudar os ponteiros físicos do nó sem reajustar corretamente o pai do sucessor, criará ciclos ou referências para memória liberada (`Segmentation Fault`).

3. **Não tratar o ponteiro NULL no retorno de busca:**
   Acessar `search(root, val)->val` diretamente sem validar se a busca retornou `NULL` gera *Segmentation Fault* quando o valor não existe na árvore.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função recursiva `int count_leaves(Node* root)` que receba o ponteiro para a raiz de uma BST e retorne a quantidade total de nós folha (nós que não possuem filho esquerdo nem direito).

**Gabarito:**

```c
int count_leaves(Node* root) {
    if (root == NULL) 
        return 0;
    
    // Um nó é folha se ambos os filhos forem NULL
    if (root->left == NULL && root->right == NULL) 
        return 1;
    
    // Soma as folhas das subárvores esquerda e direita
    return count_leaves(root->left) + count_leaves(root->right);
}
```