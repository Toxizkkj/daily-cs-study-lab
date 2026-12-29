# Arvores Binarias de Busca (BST) em C

## 1. Teoria e Complexidade

Uma Árvore Binária de Busca (BST) é uma estrutura de dados hierárquica onde cada nó possui no máximo dois filhos (esquerdo e direito). A **propriedade de ordenação** estabelece que, para qualquer nó $N$:
- Todos os elementos na subárvore esquerda são **estritamente menores** que a chave de $N$.
- Todos os elementos na subárvore direita são **estritamente maiores** que a chave de $N$.

A eficiência das operações de busca, inserção e remoção depende diretamente da altura $h$ da árvore, resultando em complexidade $O(h)$. Em árvores balanceadas, a altura é $h = \log n$. No pior caso (árvore degenerada em lista encadeada), a altura torna-se $h = n$.

| Operação | Caso Médio | Pior Caso | Espaço (Auxiliar) |
| :--- | :--- | :--- | :--- |
| Busca | $O(\log n)$ | $O(n)$ | $O(h)$ |
| Inserção | $O(\log n)$ | $O(n)$ | $O(h)$ |
| Remoção | $O(\log n)$ | $O(n)$ | $O(h)$ |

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
    
    if (key < root->key) {
        root->left = insert(root->left, key);
    } else if (key > root->key) {
        root->right = insert(root->right, key);
    }
    return root;
}

Node* search(Node* root, int key) {
    if (root == NULL || root->key == key) return root;
    
    if (key < root->key) return search(root->left, key);
    return search(root->right, key);
}

Node* min_value_node(Node* node) {
    Node* current = node;
    while (current && current->left != NULL) {
        current = current->left;
    }
    return current;
}

Node* remove_node(Node* root, int key) {
    if (root == NULL) return root;

    if (key < root->key) {
        root->left = remove_node(root->left, key);
    } else if (key > root->key) {
        root->right = remove_node(root->right, key);
    } else {
        // Caso 1 (Sem filhos) e Caso 2 (1 filho)
        if (root->left == NULL) {
            Node* temp = root->right;
            free(root);
            return temp;
        } else if (root->right == NULL) {
            Node* temp = root->left;
            free(root);
            return temp;
        }

        // Caso 3: 2 filhos (obtem o sucessor em-ordem)
        Node* temp = min_value_node(root->right);
        root->key = temp->key;
        root->right = remove_node(root->right, temp->key);
    }
    return root;
}

void inorder(Node* root) {
    if (root != NULL) {
        inorder(root->left);
        printf("%d ", root->key);
        inorder(root->right);
    }
}

void free_tree(Node* root) {
    if (root != NULL) {
        free_tree(root->left);
        free_tree(root->right);
        free(root);
    }
}

int main() {
    Node* root = NULL;
    
    // Insercoes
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
    printf("Apos remover 20 (folha): ");
    inorder(root);
    printf("\n");

    // Remocao Caso 2: 1 filho (30 tem filho 40)
    root = remove_node(root, 30);
    printf("Apos remover 30 (1 filho): ");
    inorder(root);
    printf("\n");

    // Remocao Caso 3: 2 filhos (50)
    root = remove_node(root, 50);
    printf("Apos remover 50 (2 filhos): ");
    inorder(root);
    printf("\n");

    free_tree(root);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Perda do Ponteiro da Raiz Modificada:** Funções como `insert` e `remove_node` retornam o novo ponteiro do nó atualizado. Ignorar o retorno (ex: chamar apenas `insert(root, val)` sem atribuir `root = insert(...)`) faz com que a atribuição na subárvore principal não ocorra quando a raiz é alterada ou recriada.
2. **Dangling Pointer no Caso de 2 Filhos:** Liberar (`free`) o nó atual imediatamente ao tratar o caso de 2 filhos invalida os ponteiros antes da reestruturação. O correto é apenas **sobrescrever a chave** com a do sucessor em-ordem e remover recursivamente o sucessor da subárvore direita.
3. **Vazamento de Memória (Memory Leak) no Caso de 1 Filho:** Dar `free(root)` antes de salvar o ponteiro do filho único faz com que o filho se perca na memória. Deve-se salvar o ponteiro em uma variável temporária `temp`, aplicar o `free(root)` e então retornar `temp`.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função em C chamada `int contar_folhas(Node* root)` que recebe a raiz de uma BST e retorna a quantidade total de nós folhas (nós sem filhos).

**Gabarito:**

```c
int contar_folhas(Node* root) {
    if (root == NULL) {
        return 0;
    }
    // Um nó é folha se ambos os filhos forem NULL
    if (root->left == NULL && root->right == NULL) {
        return 1;
    }
    // Soma o total de folhas da subárvore esquerda e direita
    return contar_folhas(root->left) + contar_folhas(root->right);
}
```