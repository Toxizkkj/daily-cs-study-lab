# Introducao a Grafos em C

## 1. Teoria e Complexidade

Um grafo $G = (V, E)$ é composto por um conjunto de vértices ($V$) e arestas ($E$). A representação por **Lista de Adjacência** utiliza um vetor de listas encadeadas, onde o índice do vetor representa o vértice de origem e a lista encadeada armazena seus vizinhos diretos. É a estrutura ideal para grafos esparsos, pois otimiza o uso de memória.

A **Busca em Largura (BFS)** explora o grafo nível por nível a partir de um vértice inicial, utilizando uma **Fila (FIFO)**. É perfeita para encontrar o caminho mínimo em grafos não ponderados. A **Busca em Profundidade (DFS)** explora cada ramo o mais fundo possível antes de retroceder (backtracking), utilizando **Recursão** (ou uma Pilha explicita).

| Operação / Espaço | Complexidade de Tempo | Complexidade de Espaço |
| :--- | :--- | :--- |
| **Espaço Total** | - | $O(V + E)$ |
| **Inserção de Aresta** | $O(1)$ | $O(1)$ |
| **Busca em Largura (BFS)** | $O(V + E)$ | $O(V)$ |
| **Busca em Profundidade (DFS)** | $O(V + E)$ | $O(V)$ |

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

typedef struct Queue {
    int items[100];
    int front;
    int rear;
} Queue;

Node* createNode(int dest) {
    Node* newNode = (Node*)malloc(sizeof(Node));
    newNode->dest = dest;
    newNode->next = NULL;
    return newNode;
}

Graph* createGraph(int vertices) {
    Graph* graph = (Graph*)malloc(sizeof(Graph));
    graph->numVertices = vertices;
    graph->adjLists = (Node**)malloc(vertices * sizeof(Node*));
    graph->visited = (int*)malloc(vertices * sizeof(int));

    for (int i = 0; i < vertices; i++) {
        graph->adjLists[i] = NULL;
        graph->visited[i] = 0;
    }
    return graph;
}

void addEdge(Graph* graph, int src, int dest) {
    Node* newNode = createNode(dest);
    newNode->next = graph->adjLists[src];
    graph->adjLists[src] = newNode;

    newNode = createNode(src);
    newNode->next = graph->adjLists[dest];
    graph->adjLists[dest] = newNode;
}

void resetVisited(Graph* graph) {
    for (int i = 0; i < graph->numVertices; i++) {
        graph->visited[i] = 0;
    }
}

Queue* createQueue() {
    Queue* q = (Queue*)malloc(sizeof(Queue));
    q->front = -1;
    q->rear = -1;
    return q;
}

int isEmpty(Queue* q) {
    return q->rear == -1;
}

void enqueue(Queue* q, int value) {
    if (q->rear == 99) return;
    if (q->front == -1) q->front = 0;
    q->rear++;
    q->items[q->rear] = value;
}

int dequeue(Queue* q) {
    int item;
    if (isEmpty(q)) return -1;
    item = q->items[q->front];
    q->front++;
    if (q->front > q->rear) {
        q->front = q->rear = -1;
    }
    return item;
}

void bfs(Graph* graph, int startVertex) {
    Queue* q = createQueue();
    resetVisited(graph);

    graph->visited[startVertex] = 1;
    enqueue(q, startVertex);

    printf("BFS (%d): ", startVertex);
    while (!isEmpty(q)) {
        int currentVertex = dequeue(q);
        printf("%d ", currentVertex);

        Node* temp = graph->adjLists[currentVertex];
        while (temp) {
            int adjVertex = temp->dest;
            if (graph->visited[adjVertex] == 0) {
                graph->visited[adjVertex] = 1;
                enqueue(q, adjVertex);
            }
            temp = temp->next;
        }
    }
    printf("\n");
    free(q);
}

void dfs(Graph* graph, int vertex) {
    Node* adjList = graph->adjLists[vertex];
    Node* temp = adjList;

    graph->visited[vertex] = 1;
    printf("%d ", vertex);

    while (temp != NULL) {
        int connectedVertex = temp->dest;
        if (graph->visited[connectedVertex] == 0) {
            dfs(graph, connectedVertex);
        }
        temp = temp->next;
    }
}

void freeGraph(Graph* graph) {
    for (int i = 0; i < graph->numVertices; i++) {
        Node* temp = graph->adjLists[i];
        while (temp) {
            Node* toFree = temp;
            temp = temp->next;
            free(toFree);
        }
    }
    free(graph->adjLists);
    free(graph->visited);
    free(graph);
}

int main() {
    Graph* graph = createGraph(5);
    addEdge(graph, 0, 1);
    addEdge(graph, 0, 2);
    addEdge(graph, 1, 3);
    addEdge(graph, 1, 4);
    addEdge(graph, 2, 4);

    bfs(graph, 0);

    resetVisited(graph);
    printf("DFS (0): ");
    dfs(graph, 0);
    printf("\n");

    freeGraph(graph);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Memory Leak ao Liberar o Grafo:** Dar `free(graph->adjLists)` sem antes percorrer cada uma das listas encadeadas desalocando nó por nó (`toFree`). O ponteiro do vetor é liberado, mas os nós encadeados ficam perdidos na memória.
2. **Loop Infinito no DFS/BFS:** Esquecer de marcar o vértice como visitado (`visited[v] = 1`) **antes** de realizar as chamadas recursivas ou enfileirar os vizinhos. Em grafos com ciclos, isso gera estouro de pilha (*stack overflow*) ou loop infinito.
3. **Não Resetar o Vetor `visited`:** Executar uma BFS e logo em seguida uma DFS sem zerar o vetor `visited`. A segunda busca encerrará imediatamente pois todos os nós continuarão marcados como visitados.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função em C `int hasPath(Graph* graph, int src, int dest)` que utiliza DFS para verificar se existe um caminho entre o vértice `src` e o vértice `dest`. A função deve retornar `1` se houver caminho e `0` caso contrário.

**Gabarito:**

```c
int hasPathDFS(Graph* graph, int src, int dest) {
    if (src == dest) return 1;
    
    graph->visited[src] = 1;
    Node* temp = graph->adjLists[src];
    
    while (temp != NULL) {
        int neighbor = temp->dest;
        if (!graph->visited[neighbor]) {
            if (hasPathDFS(graph, neighbor, dest)) {
                return 1;
            }
        }
        temp = temp->next;
    }
    return 0;
}

int hasPath(Graph* graph, int src, int dest) {
    resetVisited(graph);
    return hasPathDFS(graph, src, dest);
}
```