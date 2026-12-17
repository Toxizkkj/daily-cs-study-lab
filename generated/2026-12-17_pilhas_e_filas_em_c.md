# Pilhas e Filas em C

## 1. Teoria e Complexidade

Uma **Pilha (Stack)** é uma estrutura de dados linear baseada no princípio **LIFO** (*Last In, First Out*): o último elemento inserido é o primeiro a ser removido. Todas as operações de inserção (`push`) e remoção (`pop`) ocorrem estritamente no nó do topo.

Uma **Fila (Queue)** opera sob o princípio **FIFO** (*First In, First Out*): o primeiro elemento inserido é o primeiro a ser removido. As inserções (`enqueue`) ocorrem no final (cauda/rear) e as remoções (`dequeue`) ocorrem no início (cabeça/front). A alocação dinâmica com ponteiros permite que ambas cresçam sem limite fixo de memória, ajustando-se sob demanda.

| Operação | Pilha (LIFO) | Fila (FIFO) | Complexidade de Espaço |
| :--- | :--- | :--- | :--- |
| Inserção (`push` / `enqueue`) | O(1) | O(1) | O(N) |
| Remoção (`pop` / `dequeue`) | O(1) | O(1) | O(N) |
| Consulta ao topo/início | O(1) | O(1) | O(1) |
| Busca por elemento | O(N) | O(N) | O(N) |

---

## 2. Implementacao Completa em C

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next;
} Node;

typedef struct {
    Node *top;
} Stack;

typedef struct {
    Node *front;
    Node *rear;
} Queue;

// --- FUNÇÕES DA PILHA ---
Stack* create_stack() {
    Stack *s = (Stack*) malloc(sizeof(Stack));
    if (s) s->top = NULL;
    return s;
}

void push(Stack *s, int val) {
    Node *new_node = (Node*) malloc(sizeof(Node));
    if (!new_node) return;
    new_node->data = val;
    new_node->next = s->top;
    s->top = new_node;
}

int pop(Stack *s, int *out_val) {
    if (s->top == NULL) return 0; // Underflow
    Node *temp = s->top;
    *out_val = temp->data;
    s->top = s->top->next;
    free(temp);
    return 1;
}

void free_stack(Stack *s) {
    Node *curr = s->top;
    while (curr != NULL) {
        Node *temp = curr;
        curr = curr->next;
        free(temp);
    }
    free(s);
}

// --- FUNÇÕES DA FILA ---
Queue* create_queue() {
    Queue *q = (Queue*) malloc(sizeof(Queue));
    if (q) {
        q->front = NULL;
        q->rear = NULL;
    }
    return q;
}

void enqueue(Queue *q, int val) {
    Node *new_node = (Node*) malloc(sizeof(Node));
    if (!new_node) return;
    new_node->data = val;
    new_node->next = NULL;
    if (q->rear == NULL) {
        q->front = new_node;
        q->rear = new_node;
    } else {
        q->rear->next = new_node;
        q->rear = new_node;
    }
}

int dequeue(Queue *q, int *out_val) {
    if (q->front == NULL) return 0; // Underflow
    Node *temp = q->front;
    *out_val = temp->data;
    q->front = q->front->next;
    if (q->front == NULL) q->rear = NULL;
    free(temp);
    return 1;
}

void free_queue(Queue *q) {
    Node *curr = q->front;
    while (curr != NULL) {
        Node *temp = curr;
        curr = curr->next;
        free(temp);
    }
    free(q);
}

// --- MAIN COM TESTES ---
int main() {
    int val;

    // Teste Pilha
    Stack *s = create_stack();
    push(s, 10);
    push(s, 20);
    printf("Pilha Pop: ");
    while (pop(s, &val)) printf("%d ", val); // Deve imprimir: 20 10
    printf("\n");
    free_stack(s);

    // Teste Fila
    Queue *q = create_queue();
    enqueue(q, 100);
    enqueue(q, 200);
    printf("Fila Dequeue: ");
    while (dequeue(q, &val)) printf("%d ", val); // Deve imprimir: 100 200
    printf("\n");
    free_queue(q);

    return 0;
}
```

---

## 3. Pegadinhas de Prova

1. **Memory Leak no Dequeue/Pop:** Desconectar o nó da estrutura atualizando `top` ou `front` sem guardar o ponteiro em uma variável temporária para chamar o `free()`. A memória fica inacessível e não é liberada.
2. **Ponteiro Solto no Rear da Fila:** Ao remover o último elemento de uma Fila, atualizar apenas `q->front = NULL` e esquecer de fazer `q->rear = NULL`. O ponteiro `rear` continuará apontando para a memória liberada, causando *Segmentation Fault* no próximo `enqueue`.
3. **Acesso Prematuro a Ponteiros Nulos (Underflow):** Tentar ler `s->top->data` ou `q->front->data` sem verificar se `s->top` ou `q->front` são `NULL`. Deve-se sempre tratar a condição de fila/pilha vazia antes de desreferenciar.

---

## 4. Exercicio com Gabarito

**Enunciado:** Escreva uma função em C `void inverter_pilha(Stack *s, Queue *q)` que recebe uma pilha preenchida e utilize uma fila auxiliar para inverter completamente a ordem dos elementos da pilha.

**Gabarito:**

```c
void inverter_pilha(Stack *s, Queue *q) {
    int val;
    
    // Passo 1: Desempilha tudo e enfileira (LIFO -> Fila)
    while (pop(s, &val)) {
        enqueue(q, val);
    }
    
    // Passo 2: Desenfileira tudo e empilha novamente (FIFO -> Pilha Invertida)
    while (dequeue(q, &val)) {
        push(s, val);
    }
}
```
*Explicação:* Como a pilha desempilha na ordem inversa da inserção e a fila mantém a ordem exata de entrada, transferir os dados da Pilha para a Fila e depois de volta para a Pilha inverte a posição de todos os nós.