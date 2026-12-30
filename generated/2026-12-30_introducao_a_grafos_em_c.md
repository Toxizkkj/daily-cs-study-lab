# Introducao a Grafos em C

## 1. Teoria e Complexidade

Um grafo $G = (V, E)$ é uma estrutura composta por um conjunto de vértices ($V$) e um conjunto de arestas ($E$) que conectam esses vértices. Na representação por **Lista de Adjacência com ponteiros**, utilizamos um array de ponteiros onde cada índice representa um vértice e aponta para uma lista encadeada contendo seus vizinhos diretos. Essa abordagem é ideal para grafos esparsos ($|E| \ll |V|^2$), pois otimiza o uso de memória.

Os percursos fundamentais em grafos são:
- **BFS (Breadth-First Search / Busca em Largura):** Explora o grafo por níveis a partir de um vértice de origem, utilizando uma **Fila (FIFO)**. É ideal para encontrar o caminho mais curto em grafos não ponderados.
- **DFS (Depth-First Search / Busca em Profundidade):** Explora o grafo o mais fundo possível ao longo de cada ramo antes de fazer o *backtracking*, implementado via **Recursão (Pilha do sistema)**.

### Tabela de Complexidade

| Operação / Algoritmo | Complexidade de Tempo | Complexidade de Espaço |
| :--- | :--- | :--- |
| **Espaço Total (Lista de Adjacência)** | - | $O(V + E)$ |
| **Inserção de Aresta** | $O(1)$ | $O(1)$ |
| **Busca em Largura (BFS)** | $O(V + E)$ | $O(V)$ |
| **Busca em Profundidade (DFS)** | $O(V + E)$ | $O(V)$ |

---

## 2. Implementacao Completa em C

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>

typedef struct No {
    int vertice;
    struct No* proximo;
} No;

typedef struct Grafo {
    int numVertices;
    No** listasAdj;
} Grafo;

typedef struct Fila {
    int itens[100];
    int frente;
    int tras;
} Fila;

No* criarNo(int v) {
    No* novoNo = (No*)malloc(sizeof(No));
    novoNo->vertice = v;
    novoNo->proximo = NULL;
    return novoNo;
}

Grafo* criarGrafo(int vertices) {
    Grafo* grafo = (Grafo*)malloc(sizeof(Grafo));
    grafo->numVertices = vertices;
    grafo->listasAdj = (No**)malloc(vertices * sizeof(No*));

    for (int i = 0; i < vertices; i++) {
        grafo->listasAdj[i] = NULL;
    }
    return grafo;
}

void adicionarAresta(Grafo* g, int src, int dest) {
    No* novoNo = criarNo(dest);
    novoNo->proximo = g->listasAdj[src];
    g->listasAdj[src] = novoNo;

    novoNo = criarNo(src);
    novoNo->proximo = g->listasAdj[dest];
    g->listasAdj[dest] = novoNo;
}

Fila* criarFila() {
    Fila* q = (Fila*)malloc(sizeof(Fila));
    q->frente = -1;
    q->tras = -1;
    return q;
}

bool filaVazia(Fila* q) {
    return q->tras == -1;
}

void enfileirar(Fila* q, int valor) {
    if (q->frente == -1) q->frente = 0;
    q->tras++;
    q->itens[q->tras] = valor;
}

int desenfileirar(Fila* q) {
    int item = q->itens[q->frente];
    q->frente++;
    if (q->frente > q->tras) {
        q->frente = q->tras = -1;
    }
    return item;
}

void bfs(Grafo* g, int verticeInicial) {
    Fila* q = criarFila();
    bool* visitado = (bool*)calloc(g->numVertices, sizeof(bool));

    visitado[verticeInicial] = true;
    enfileirar(q, verticeInicial);

    printf("BFS a partir do vertice %d: ", verticeInicial);

    while (!filaVazia(q)) {
        int verticeAtual = desenfileirar(q);
        printf("%d ", verticeAtual);

        No* temp = g->listasAdj[verticeAtual];
        while (temp) {
            int vizinho = temp->vertice;
            if (!visitado[vizinho]) {
                visitado[vizinho] = true;
                enfileirar(q, vizinho);
            }
            temp = temp->proximo;
        }
    }
    printf("\n");
    free(visitado);
    free(q);
}

void dfsRec(Grafo* g, int v, bool* visitado) {
    visitado[v] = true;
    printf("%d ", v);

    No* temp = g->listasAdj[v];
    while (temp) {
        int vizinho = temp->vertice;
        if (!visitado[vizinho]) {
            dfsRec(g, vizinho, visitado);
        }
        temp = temp->proximo;
    }
}

void dfs(Grafo* g, int verticeInicial) {
    bool* visitado = (bool*)calloc(g->numVertices, sizeof(bool));
    printf("DFS a partir do vertice %d: ", verticeInicial);
    dfsRec(g, verticeInicial, visitado);
    printf("\n");
    free(visitado);
}

void destruirGrafo(Grafo* g) {
    if (!g) return;
    for (int i = 0; i < g->numVertices; i++) {
        No* atual = g->listasAdj[i];
        while (atual) {
            No* temp = atual;
            atual = atual->proximo;
            free(temp);
        }
    }
    free(g->listasAdj);
    free(g);
}

int main() {
    Grafo* g = criarGrafo(5);

    adicionarAresta(g, 0, 1);
    adicionarAresta(g, 0, 4);
    adicionarAresta(g, 1, 2);
    adicionarAresta(g, 1, 3);
    adicionarAresta(g, 1, 4);
    adicionarAresta(g, 2, 3);
    adicionarAresta(g, 3, 4);

    bfs(g, 0);
    dfs(g, 0);

    destruirGrafo(g);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Memory Leak no Descarte do Grafo:** Fazer apenas `free(g)` ou `free(g->listasAdj)` sem percorrer cada lista encadeada liberando nó por nó. Isso deixa todos os nós alocados dinamicamente perdidos na memória RAM.
2. **Ciclo Infinito / Stack Overflow (Ausência do Array de Visitados):** Tentar fazer DFS ou BFS em um grafo com ciclos sem manter um vetor `visitado[]` atualizado. Na DFS recursiva, isso resulta em estouro de pilha (*Stack Overflow*).
3. **Não inicializar o Array de Listas com NULL:** Ao alocar `grafo->listasAdj` com `malloc`, os ponteiros contêm lixo de memória. É obrigatório inicializar cada índice com `NULL` (usando um loop ou `calloc`) para evitar acessar endereços inválidos ao percorrer vizinhos (*Segmentation Fault*).

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função em C chamada `int grauVertice(Grafo* g, int v)` que receba um ponteiro para o grafo e o índice de um vértice `v`, retornando o número de vizinhos diretos (grau) desse vértice.

### Gabarito:

```c
int grauVertice(Grafo* g, int v) {
    if (v < 0 || v >= g->numVertices) return -1; // Validacao
    
    int grau = 0;
    No* atual = g->listasAdj[v];
    
    while (atual != NULL) {
        grau++;
        atual = atual->proximo;
    }
    
    return grau;
}
```

*Explicação:* A função navega pela lista encadeada correspondente ao índice `v` dentro do vetor `listasAdj`. Cada nó encontrado representa um vértice adjacente, incrementando o contador até que o ponteiro `proximo` seja `NULL`.