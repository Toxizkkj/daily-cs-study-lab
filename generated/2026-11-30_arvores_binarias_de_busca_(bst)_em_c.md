# Arvores Binarias de Busca (BST) em C

## 1. Teoria e Complexidade

Uma **Árvore Binária de Busca (BST)** é uma estrutura de dados encadeada e hierárquica onde cada nó possui no máximo dois filhos. A **propriedade de ordenação** estabelece que, para qualquer nó $N$:
- Todos os elementos na subárvore à **esquerda** possuem chaves **estritamente menores** que a chave de $N$.
- Todos os elementos na subárvore à **direita** possuem chaves **estritamente maiores** que a chave de $N$.

O desempenho das operações depende diretamente da altura $h$ da árvore. No melhor caso (árvore perfeitamente balanceada), $h = \lfloor \log_2 n \rfloor$. No pior caso (elementos inseridos de forma ordenada, gerando uma estrutura similar a uma lista encadeada), $h = n - 1$.

| Operação | Caso Médio | Pior Caso | Espaço (Auxiliar) |
| :--- | :--- | :--- | :--- |
| **Busca** | $O(\log n)$ | $O(n)$ | $O(h)$ |
| **Inserção** | $O(\log n)$ | $O(n)$ | $O(h)$ |
| **Remoção** | $O(\log n)$ | $O(n)$ | $O(h)$ |

---

## 2. Implementacao Completa em C

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int key;
    struct Node *left;
    struct Node *right;
} Node;

Node* create_node(int key) {
    Node* new_node = (Node*)malloc(sizeof(Node));
    new_node->key = key;
    new_node->left = NULL;
    new_node->right = NULL;
    return new_node;
}

Node* insert(Node* root, int key) {
    if (root == NULL) return create_node(key);
    
    if (key < root->key)
        root->left = insert(root->left, key);
    else if (key > root->key)
        root->right = insert(root->right, key);
        
    return root;
}

Node* search(Node* root, int key) {
    if (root == NULL || root->key == key) return root;
    if (key < root->key) return search(root->left, key);
    return search(root->right, key);
}

Node* find_min(Node* root) {
    Node* current = root;
    while (current && current->left != NULL)
        current = current->left;
    return current;
}

Node* remove_node(Node* root, int key) {
    if (root == NULL) return root;

    if (key < root->key) {
        root->left = remove_node(root->left, key);
    } else if (key > root->key) {
        root->right = remove_node(root->right, key);
    } else {
        // Caso 1: Folha (0 filhos) ou Caso 2: 1 filho
        if (root->left == NULL) {
            Node* temp = root->right;
            free(root);
            return temp;
        } else if (root->right == NULL) {
            Node* temp = root->left;
            free(root);
            return temp;
        }

        // Caso 3: 2 filhos -> Substituir pelo menor da subárvore direita (sucessor)
        Node* temp = find_min(root->right);
        root->key = temp->key;
        root->right = remove_node(root->right, temp->key);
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
    if (root == NULL) return;
    inorder(root->left);
    printf("%d ", root->key);
    inorder(root->right);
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

    printf("Impressao Em-Ordem: ");
    inorder(root);
    printf("\n");

    // Busca
    Node* found = search(root, 60);
    printf("Busca 60: %s\n", found ? "Encontrado" : "Nao Encontrado");

    // Remocao - Caso 1: Sem filhos (Folha)
    root = remove_node(root, 20);
    
    // Remocao - Caso 2: 1 filho
    root = remove_node(root, 30);

    // Remocao - Caso 3: 2 filhos
    root = remove_node(root, 50);

    printf("Em-Ordem apos remocoes: ");
    inorder(root);
    printf("\n");

    free_tree(root);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Esquecer de reatribuir os retornos das funções**: Funções como `insert` e `remove_node` retornam a nova raiz da subárvore alterada. Fazer `remove_node(root, x);` sem reatribuir (`root = remove_node(root, x);`) resulta em vazamento de memória e ponteiros soltos (*dangling pointers*).
2. **Ordem incorreta na liberação da memória (`free`)**: A desalocação da árvore **deve** ser feita em pós-ordem. Se você der `free(root)` antes de liberar `root->left` e `root->right`, causará *Segmentation Fault* por tentar acessar ponteiros de memória já liberada.
3. **Erros no Caso 3 da remoção**: Ao substituir a chave pelo sucessor em ordem (menor nó da subárvore direita), deve-se remover o nó sucessor chamando `remove_node(root->right, temp->key)` e **não** simplesmente dar `free(temp)`, o que quebraria os ponteiros da subárvore.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função em C que calcule a altura de uma BST. Considere que uma árvore vazia possui altura `-1` e uma árvore com apenas a raiz possui altura `0`.

**Gabarito:**

```c
int height(Node* root) {
    if (root == NULL) {
        return -1; // Árvore vazia
    }
    
    int left_h = height(root->left);
    int right_h = height(root->right);
    
    int max_h = (left_h > right_h) ? left_h : right_h;
    
    return max_h + 1;
}
```
*Explicação:* A função percorre recursivamente as subárvores esquerda e direita, calcula a altura máxima entre elas e adiciona 1 (referente à aresta de conexão com o nó pai atual).