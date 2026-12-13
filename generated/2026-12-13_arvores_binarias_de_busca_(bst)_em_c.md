# Arvores Binarias de Busca (BST) em C

## 1. Teoria e Complexidade

Uma Árvore Binária de Busca (BST) é uma estrutura de dados ligada onde cada nó possui no máximo dois filhos. Sua propriedade fundamental de ordenação estabelece que, para qualquer nó $N$: todas as chaves em sua subárvore esquerda são estritamente menores que a chave de $N$ ($E < N$), e todas as chaves em sua subárvore direita são estritamente maiores ($D > N$).

O desempenho das operações fundamentais (busca, inserção e remoção) depende diretamente da altura $h$ da árvore, resultando em complexidade $O(h)$. Em uma árvore balanceada, $h = \lfloor \log_2 n \rfloor$. Em um cenário degenerado (onde os elementos são inseridos ordenados), a árvore se comporta como uma lista encadeada, resultando em $h = n$.

| Operação | Caso Médio | Pior Caso | Espaço Auxiliar (Recursão) |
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
    if (key < root->key) root->left = insert(root->left, key);
    else if (key > root->key) root->right = insert(root->right, key);
    return root;
}

Node* search(Node* root, int key) {
    if (root == NULL || root->key == key) return root;
    if (key < root->key) return search(root->left, key);
    return search(root->right, key);
}

Node* min_value_node(Node* node) {
    Node* current = node;
    while (current && current->left != NULL) current = current->left;
    return current;
}

Node* remove_node(Node* root, int key) {
    if (root == NULL) return NULL;

    if (key < root->key) {
        root->left = remove_node(root->left, key);
    } else if (key > root->key) {
        root->right = remove_node(root->right, key);
    } else {
        // Casos 1 e 2: Sem filhos ou apenas 1 filho
        if (root->left == NULL) {
            Node* temp = root->right;
            free(root);
            return temp;
        } else if (root->right == NULL) {
            Node* temp = root->left;
            free(root);
            return temp;
        }
        // Caso 3: 2 filhos -> Obter sucessor em-ordem (menor da subarvore direita)
        Node* temp = min_value_node(root->right);
        root->key = temp->key;
        root->right = remove_node(root->right, temp->key);
    }
    return root;
}

void free_tree(Node* root) {
    if (root != NULL) {
        free_tree(root->left);
        free_tree(root->right);
        free(root);
    }
}

void inorder(Node* root) {
    if (root != NULL) {
        inorder(root->left);
        printf("%d ", root->key);
        inorder(root->right);
    }
}

int main() {
    Node* root = NULL;
    
    // Insercoes
    root = insert(root, 50);
    insert(root, 30); insert(root, 20); insert(root, 40);
    insert(root, 70); insert(root, 60); insert(root, 80);

    printf("Em-ordem inicial: ");
    inorder(root);
    printf("\n");

    // Busca
    Node* found = search(root, 40);
    printf("Busca (40): %s\n", found ? "Encontrado" : "Nao encontrado");

    // Remocao Caso 1: Folha (20)
    root = remove_node(root, 20);
    
    // Remocao Caso 2: 1 filho (30)
    root = remove_node(root, 30);

    // Remocao Caso 3: 2 filhos (50 - Raiz)
    root = remove_node(root, 50);

    printf("Em-ordem apos remocoes: ");
    inorder(root);
    printf("\n");

    free_tree(root);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Perda da Raiz ao Atualizar Ponteiros**: Esquecer de reatribuir o retorno das funções de inserção/remoção (ex: `root = remove_node(root, val)`). Como o C passa argumentos por valor, se a raiz mudar (como ao deletar o nó raiz), o ponteiro original na `main` torna-se inválido (dangling pointer).
2. **Memory Leak no Caso 3 de Remoção**: Subsitutir apenas a chave do nó a ser removido pelo valor do sucessor, mas esquecer de chamar a remoção recursiva para liberar a memória física da alocação original do sucessor.
3. **Segfault em Nós Nulos**: Tentar acessar `root->left` ou `root->right` sem verificar previamente se `root == NULL`. A checagem de nó nulo deve ser a primeira instrução das funções recursivas.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função em C chamada `count_leaves(Node* root)` que receba o ponteiro para a raiz de uma BST e retorne a quantidade total de nós folha (nós que não possuem filho esquerdo e nem filho direito).

**Gabarito:**

```c
int count_leaves(Node* root) {
    if (root == NULL) {
        return 0;
    }
    if (root->left == NULL && root->right == NULL) {
        return 1;
    }
    return count_leaves(root->left) + count_leaves(root->right);
}
```

*Explicação:* Se o nó atual for `NULL`, ele contribui com `0`. Se ambos os ponteiros (`left` e `right`) forem `NULL`, o nó atual é uma folha e retorna `1`. Caso contrário, a função soma recursivamente as folhas encontradas nas subárvores esquerda e direita.