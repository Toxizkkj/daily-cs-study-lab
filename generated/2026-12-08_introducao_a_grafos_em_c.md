# Introducao a Grafos em C

## 1. Teoria e Complexidade

Um grafo $G = (V, E)$ e uma estrutura composta por um conjunto de vertices ($V$) e arestas ($E$). A representacao por **Lista de Adjacencia** utiliza um vetor de ponteiros de tamanho $|V|$, onde cada posicao $i$ aponta para uma lista encadeada contendo os vertices vizinhos de $i$. Essa abordagem e otimizada para grafos esparsos, economizando memoria em relacao a matriz de adjacencia.

Os percursos fundamentais sao: **Busca em Largura (BFS)**, que explora os vertices por niveis de distancia utilizando uma fila FIFO (First-In, First-Out); e a **Busca em Profundidade (DFS)**, que explora cada ramo ate o limite antes de fazer *backtracking*, implementada nativamente via recursao (utilizando a pilha de execucao do sistema).

| Operacao / Representacao | Complexidade de Tempo | Complexidade de Espaco |
| :--- | :--- | :--- |
| Espaco Total (Lista Adjacencia) | - | $O(V + E)$ |
| Adicionar Aresta | $O(1)$ | - |
| Percurso BFS | $O(V + E)$ | $O(V)$ |
| Percurso DFS | $O(V + E)$ | $O(V)$ |

---

## 2. Implementacao Completa em C

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdbool.h>

typedef struct No {
    int dest;
    struct No* prox;
} No;

typedef struct Grafo {
    int num_vertices;
    No** adj;
} Grafo;

typedef struct Fila {
    int itens[100];
    int frente;
    int tras;
} Fila;

No* criar_no(int dest) {
    No* novo = (No*)malloc(sizeof(No));
    novo->dest = dest;
    novo->prox = NULL;
    return novo;
}

Grafo* criar_grafo(int vertices) {
    Grafo* g = (Grafo*)malloc(sizeof(Grafo));
    g->num_vertices = vertices;
    g->adj = (No**)malloc(vertices * sizeof(No*));
    for (int i = 0; i < vertices; i++) {
        g->adj[i] = NULL;
    }
    return g;
}

void adicionar_aresta(Grafo* g, int src, int dest) {
    No* novo = criar_no(dest);
    novo->prox = g->adj[src];
    g->adj[src] = novo;

    novo = criar_no(src);
    novo->prox = g->adj[dest];
    g->adj[dest] = novo;
}

Fila* criar_fila() {
    Fila* q = (Fila*)malloc(sizeof(Fila));
    q->frente = -1;
    q->tras = -1;
    return q;
}

bool fila_vazia(Fila* q) {
    return q->tras == -1;
}

void enfileirar(Fila* q, int valor) {
    if (q->tras == 99) return;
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

void bfs(Grafo* g, int inicio) {
    bool* visitado = (bool*)calloc(g->num_vertices, sizeof(bool));
    Fila* q = criar_fila();

    visitado[inicio] = true;
    enfileirar(q, inicio);

    printf("BFS a partir do vertice %d: ", inicio);
    while (!fila_vazia(q)) {
        int atual = desenfileirar(q);
        printf("%d ", atual);

        No* temp = g->adj[atual];
        while (temp) {
            int vizinho = temp->dest;
            if (!visitado[vizinho]) {
                visitado[vizinho] = true;
                enfileirar(q, vizinho);
            }
            temp = temp->prox;
        }
    }
    printf("\n");
    free(visitado);
    free(q);
}

void dfs_rec(Grafo* g, int v, bool* visitado) {
    visitado[v] = true;
    printf("%d ", v);

    No* temp = g->adj[v];
    while (temp) {
        int vizinho = temp->dest;
        if (!visitado[vizinho]) {
            dfs_rec(g, vizinho, visitado);
        }
        temp = temp->prox;
    }
}

void dfs(Grafo* g, int inicio) {
    bool* visitado = (bool*)calloc(g->num_vertices, sizeof(bool));
    printf("DFS a partir do vertice %d: ", inicio);
    dfs_rec(g, inicio, visitado);
    printf("\n");
    free(visitado);
}

void liberar_grafo(Grafo* g) {
    for (int i = 0; i < g->num_vertices; i++) {
        No* atual = g->adj[i];
        while (atual) {
            No* temp = atual;
            atual = atual->prox;
            free(temp);
        }
    }
    free(g->adj);
    free(g);
}

int main() {
    Grafo* g = criar_grafo(5);
    adicionar_aresta(g, 0, 1);
    adicionar_aresta(g, 0, 4);
    adicionar_aresta(g, 1, 2);
    adicionar_aresta(g, 1, 3);
    adicionar_aresta(g, 1, 4);
    adicionar_aresta(g, 2, 3);
    adicionar_aresta(g, 3, 4);

    bfs(g, 0);
    dfs(g, 0);

    liberar_grafo(g);
    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Nao marcar o vertice como visitado na insercao da fila (BFS):** Marcar o vertice como visitado apenas ao desenfileirar permite que o mesmo vertice seja enfileirado multiplas vezes por vizinhos diferentes, causando estouro de memoria na fila ou redundancia processual. O correto e marcar como visitado **imediatamente antes** de enfileirar.
2. **Memory Leak na desalocacao da Lista de Adjacencia:** Liberar apenas o ponteiro principal (`free(g->adj)`) ou o grafo (`free(g)`) sem percorrer cada lista encadeada desalocando os nos (`free(temp)`) gera vazamento severo de memoria.
3. **Estouro de Pilha de Execucao (Stack Overflow em DFS):** Em grafos muito grandes e densos, a recursao profunda pode ultrapassar o limite da pilha de chamadas (*call stack*). Nesses cenarios, deve-se substituir a recursao por uma DFS iterativa com pilha explicita alocada na *heap*.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma funcao em C `int contar_componentes(Grafo* g)` que receba um grafo nao-direcionado e retorne o numero total de componentes conexos presentes nele.

### Gabarito Explicado

Um componente conexo e um subgrafo onde existe um caminho entre qualquer par de vertices. O algoritmo deve iterar por todos os vertices de $0$ a $V-1$. Se o vertice nao foi visitado, incrementa-se o contador de componentes e executa-se uma DFS a partir dele para marcar todos os vertices alcancaveis.

```c
void dfs_auxiliar(Grafo* g, int v, bool* visitado) {
    visitado[v] = true;
    No* temp = g->adj[v];
    while (temp) {
        if (!visitado[temp->dest]) {
            dfs_auxiliar(g, temp->dest, visitado);
        }
        temp = temp->prox;
    }
}

int contar_componentes(Grafo* g) {
    bool* visitado = (bool*)calloc(g->num_vertices, sizeof(bool));
    int componentes = 0;

    for (int i = 0; i < g->num_vertices; i++) {
        if (!visitado[i]) {
            componentes++;
            dfs_auxiliar(g, i, visitado);
        }
    }

    free(visitado);
    return componentes;
}
```