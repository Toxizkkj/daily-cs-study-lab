# Introducao a Grafos em C

## 1. Teoria e Complexidade

Um grafo $G = (V, E)$ é uma estrutura de dados composta por um conjunto de vértices ($V$) e um conjunto de arestas ($E$) que conectam esses vértices. A representação por **Lista de Adjacência** utiliza um vetor de listas encadeadas, onde o índice $i$ do vetor representa o vértice $i$, e a lista encadeada armazena seus vizinhos diretos. Essa abordagem é eficiente em memória para grafos esparsos em comparação à Matriz de Adjacência.

Os percursos fundamentais são a **Busca em Largura (BFS)** e a **Busca em Profundidade (DFS)**. A BFS explora o grafo em "camadas" utilizando uma estrutura de Fila (FIFO), sendo ideal para encontrar o menor caminho em grafos sem peso. A DFS explora o grafo indo o mais fundo possível ao longo de cada ramo antes de retroceder (backtracking), implementada nativamente via recursão (Pilha de execução).

| Operação / Algoritmo | Complexidade de Tempo | Complexidade de Espaço |
| :--- | :--- | :--- |
| Espaço Total da Estrutura | — | $O(V + E)$ |
| Adicionar Aresta | $O(1)$ | $O(1)$ |
| Busca em Largura (BFS) | $O(V + E)$ | $O(V)$ |
| Busca em Profundidade (DFS) | $O(V + E)$ | $O(V)$ |

---

## 2. Implementacao Completa em C

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int dest;
    struct Node* next;
} Node;

typedef struct Graph {
    int numVertices;
    Node** adjLists;
    int* visited;
} Graph;

Node* criarNo(int dest) {
    Node* novo = (Node*)malloc(sizeof(Node));
    novo->dest = dest;
    novo->next = NULL;
    return novo;
}

Graph* criarGrafo(int vertices) {
    Graph* g = (Graph*)malloc(sizeof(Graph));
    g->numVertices = vertices;
    g->adjLists = (Node**)malloc(vertices * sizeof(Node*));
    g->visited = (int*)malloc(vertices * sizeof(int));
    for (int i = 0; i < vertices; i++) {
        g->adjLists[i] = NULL;
        g->visited[i] = 0;
    }
    return g;
}

void adicionarAresta(Graph* g, int src, int dest) {
    Node* novo = criarNo(dest);
    novo->next = g->adjLists[src];
    g->adjLists[src] = novo;

    novo = criarNo(src);
    novo->next = g->adjLists[dest];
    g->adjLists[dest] = novo;
}

void resetVisitados(Graph* g) {
    for (int i = 0; i < g->numVertices; i++) {
        g->visited[i] = 0;
    }
}

void dfs(Graph* g, int v) {
    g->visited[v] = 1;
    printf("%d ", v);

    Node* temp = g->adjLists[v];
    while (temp != NULL) {
        int adj = temp->dest;
        if (!g->visited[adj]) {
            dfs(g, adj);
        }
        temp = temp->next;
    }
}

void bfs(Graph* g, int start) {
    resetVisitados(g);
    int* queue = (int*)malloc(g->numVertices * sizeof(int));
    int front = 0, rear = 0;

    g->visited[start] = 1;
    queue[rear++] = start;

    while (front < rear) {
        int v = queue[front++];
        printf("%d ", v);

        Node* temp = g->adjLists[v];
        while (temp != NULL) {
            int adj = temp->dest;
            if (!g->visited[adj]) {
                g->visited[adj] = 1;
                queue[rear++] = adj;
            }
            temp = temp->next;
        }
    }
    free(queue);
}

void liberarGrafo(Graph* g) {
    for (int i = 0; i < g->numVertices; i++) {
        Node* temp = g->adjLists[i];
        while (temp != NULL) {
            Node* aux = temp;
            temp = temp->next;
            free(aux);
        }
    }
    free(g->adjLists);
    free(g->visited);
    free(g);
}

int main() {
    Graph* g = criarGrafo(5);

    adicionarAresta(g, 0, 1);
    adicionarAresta(g, 0, 2);
    adicionarAresta(g, 1, 3);
    adicionarAresta(g, 1, 4);

    printf("Percurso DFS (a partir do vertice 0): ");
    resetVisitados(g);
    dfs(g, 0);
    printf("\n");

    printf("Percurso BFS (a partir do vertice 0): ");
    bfs(g, 0);
    printf("\n");

    liberarGrafo(g);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Esquecer de Resetar o Vetor `visited`**: Executar um BFS após um DFS sem zerar o vetor `visited` faz com que a segunda busca termine instantaneamente sem percorrer nenhum nó.
2. **Memory Leak na Liberação**: Liberar a struct do grafo com `free(g)` sem percorrer e desalocar cada nó de cada lista de adjacência gera vazamento de memória grave.
3. **Grafos Não-Direcionados vs Direcionados**: Em grafos não-direcionados, a aresta deve ser inserida em **ambas** as listas (`src -> dest` e `dest -> src`). Esquecer um dos lados transforma o grafo acidentalmente em direcionado.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função em C chamada `int grauVertice(Graph* g, int v)` que recebe um ponteiro para o grafo e o índice de um vértice `v`, retornando o grau desse vértice (quantidade de arestas incidentes a ele).

**Gabarito:**

```c
int grauVertice(Graph* g, int v) {
    if (v < 0 || v >= g->numVertices) return -1; // Validacao de indice
    
    int grau = 0;
    Node* temp = g->adjLists[v];
    
    while (temp != NULL) {
        grau++;
        temp = temp->next;
    }
    
    return grau;
}
```
*Explicação:* Como a lista de adjacência armazena diretamente todos os vizinhos de `v`, basta percorrer o ponteiro da lista encadeada no índice `v` e incrementar um contador até atingir `NULL`.