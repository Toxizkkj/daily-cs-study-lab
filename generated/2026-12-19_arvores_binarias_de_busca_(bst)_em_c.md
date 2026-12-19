# Arvores Binarias de Busca (BST) em C

## 1. Teoria e Complexidade

Uma Árvore Binária de Busca (BST) é uma estrutura de dados hierárquica baseada em nós. A propriedade fundamental da BST dita que: para qualquer nó $N$, todos os elementos na sua subárvore esquerda possuem chaves **menores** que a chave de $N$, e todos os elementos na subárvore direita possuem chaves **maiores**. Essa regra garante ordenação implícita e permite o uso de busca binária diretamente na estrutura.

Todas as operações principais (inserção, busca e remoção) dependem diretamente da altura $h$ da árvore, resultando em complexidade $O(h)$. Em uma árvore balanceada, $h = \log_2 n$. Caso os dados sejam inseridos em ordem já ordenada, a árvore se degrada em uma lista encadeada, levando a altura a $h = n$.

| Operação | Caso Médio (Balanceada) | Pior Caso (Degenerada) | Espaço (Auxiliar) |
| :--- | :--- | :--- | :--- |
| **Busca** | $O(\log n)$ | $O(n)$ | $O(h)$ (pilha de recursão) |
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

Node* createNode(int key) {
    Node* newNode = (Node*)malloc(sizeof(Node));
    newNode->key = key;
    newNode->left = NULL;
    newNode->right = NULL;
    return newNode;
}

Node* insert(Node* root, int key) {
    if (root == NULL) return createNode(key);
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

Node* findMin(Node* root) {
    while (root && root->left != NULL)
        root = root->left;
    return root;
}

Node* deleteNode(Node* root, int key) {
    if (root == NULL) return root;

    if (key < root->key) {
        root->left = deleteNode(root->left, key);
    } else if (key > root->key) {
        root->right = deleteNode(root->right, key);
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
        // Caso 3: 2 filhos - Substitui pelo sucessor em-ordem (menor da subarvore direita)
        Node* temp = findMin(root->right);
        root->key = temp->key;
        root->right = deleteNode(root->right, temp->key);
    }
    return root;
}

void freeTree(Node* root) {
    if (root == NULL) return;
    freeTree(root->left);
    freeTree(root->right);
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

    root = insert(root, 50);
    root = insert(root, 30);
    root = insert(root, 70);
    root = insert(root, 20);
    root = insert(root, 40);
    root = insert(root, 60);
    root = insert(root, 80);

    printf("Em-ordem original: ");
    inorder(root);
    printf("\n");

    Node* found = search(root, 40);
    printf("Busca por 40: %s\n", found ? "Encontrado" : "Nao Encontrado");

    // Remocao Caso 1: Folha (20)
    root = deleteNode(root, 20);
    // Remocao Caso 2: 1 filho (30, agora so tem 40)
    root = deleteNode(root, 30);
    // Remocao Caso 3: 2 filhos (50)
    root = deleteNode(root, 50);

    printf("Em-ordem apos remocoes (20, 30, 50): ");
    inorder(root);
    printf("\n");

    freeTree(root);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Perda de ponteiro no retorno das funções**: Não reatribuir o retorno de `insert` ou `deleteNode` (ex: chamar `insert(root->left, val);` sem fazer `root->left = insert(...)`) faz com que as alterações nos subníveis não sejam encadeadas ao nó pai, gerando desordem ou perda de referências.
2. **Memory Leak na Remoção do Caso 3**: Copiar o valor do sucessor (`root->key = temp->key`) sem chamar recursivamente a remoção na subárvore direita causa duplicidade de nós na memória se o ponteiro não for liberado corretamente via `free()`.
3. **Confusão de Sucessor com Antecessor**: O sucessor em-ordem é o nó mais à esquerda da subárvore **direita** (`findMin(root->right)`). Trocar pela subárvore esquerda sem ajustar a busca por `findMax` quebra a propriedade de ordenação.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função recursiva em C `int countNodes(Node* root)` que calcule e retorne a quantidade total de nós presentes em uma BST.

**Gabarito:**

```c
int countNodes(Node* root) {
    if (root == NULL) {
        return 0;
    }
    return 1 + countNodes(root->left) + countNodes(root->right);
}
```
*Explicação:* O caso base retorna 0 para subárvores nulas. Para cada nó válido, a função conta 1 (o próprio nó) e soma recursivamente o total de nós da subárvore esquerda e da subárvore direita.