# 📋 Prompts Testados — Sistemas Operacionais

Coleção de prompts testados com suas respectivas respostas geradas pelo NotebookLM, organizados para referência e estudo.

> 🤖 **Notebook:** https://notebooklm.google.com/notebook/25db019a-d0a7-401f-a190-b406610e0d80?authuser=1

---

## Prompt 1 — Processos vs Threads

### 🔹 Pergunta

> Qual a diferença entre processo e thread? Me dê uma tabela comparativa e uma analogia do mundo real.

### 🔹 Resposta

Um **processo** é um programa em execução com seu próprio espaço de memória isolado, enquanto uma **thread** é uma unidade de execução dentro de um processo que compartilha a memória com as demais threads do mesmo processo. Criar um processo é "pesado" (o SO precisa alocar um novo espaço de endereçamento, copiar tabelas, etc.), enquanto criar uma thread é muito mais leve, pois a memória já existe.

**Analogia:** Pense em um processo como uma empresa com seu próprio escritório, contas bancárias e funcionários. Cada thread é um funcionário dessa empresa: eles compartilham o mesmo escritório e os mesmos recursos, mas cada um executa sua tarefa independentemente. Abrir uma nova empresa (processo) é muito mais custoso do que contratar um novo funcionário (thread).

| Característica | Processo | Thread |
|---|---|---|
| Espaço de memória | Próprio e isolado | Compartilhado com o processo pai |
| Custo de criação | Alto | Baixo |
| Comunicação | Via IPC (pipes, sockets, etc.) | Direta (memória compartilhada) |
| Falha | Isolada (não afeta outros processos) | Pode derrubar todas as threads do processo |
| Contexto | PCB completo | Pilha + registradores próprios |

---

## Prompt 2 — Algoritmos de Escalonamento

### 🔹 Pergunta

> Compare os algoritmos FCFS, Round Robin e SJF em uma tabela. Quais são as vantagens e desvantagens de cada um?

### 🔹 Resposta

Os algoritmos de escalonamento definem a política que o SO usa para distribuir o tempo de CPU entre os processos prontos. A escolha do algoritmo impacta diretamente o desempenho percebido pelo usuário e a eficiência do sistema.

| Algoritmo | Critério de Decisão | Preemptivo? | Vantagem | Desvantagem |
|---|---|---|---|---|
| **FCFS** | Ordem de chegada | Não | Simples de implementar | Efeito comboio; tempo de espera alto |
| **SJF** | Menor burst de CPU | Não (ou Sim no SRTF) | Minimiza o tempo médio de espera | Requer previsão do burst; starvation |
| **Round Robin** | Rodízio com quantum fixo | Sim | Justo; bom para sistemas interativos | Muitas trocas de contexto se quantum pequeno |
| **Por Prioridade** | Maior prioridade primeiro | Sim ou Não | Flexível e configurável | Starvation de baixa prioridade |
| **MLFQ** | Múltiplas filas com feedback | Sim | Adapta-se ao comportamento do processo | Complexo de implementar e configurar |

---

## Prompt 3 — Deadlock e Condições de Coffman

### 🔹 Pergunta

> O que é deadlock? Explique as 4 condições de Coffman e como o Algoritmo do Banqueiro resolve o problema.

### 🔹 Resposta

Um **deadlock** é um estado em que um conjunto de processos está permanentemente bloqueado porque cada processo espera por um recurso que está sendo retido por outro processo do conjunto. É o equivalente computacional de um engarrafamento circular — nenhum carro consegue avançar porque todos bloqueiam o próximo.

Para que um deadlock ocorra, as **4 condições de Coffman** devem ser satisfeitas *simultaneamente*:

1. **Exclusão Mútua:** Pelo menos um recurso deve ser não-compartilhável (apenas um processo pode usá-lo por vez).
2. **Posse e Espera (Hold and Wait):** Um processo retém pelo menos um recurso enquanto espera adquirir outros.
3. **Não-Preempção:** Os recursos não podem ser forçosamente retirados de um processo; ele deve liberá-los voluntariamente.
4. **Espera Circular:** Existe um conjunto {P0, P1, ..., Pn} onde P0 espera por um recurso de P1, P1 espera de P2, ..., e Pn espera de P0.

**Algoritmo do Banqueiro (Dijkstra):** Antes de alocar qualquer recurso, o SO simula a alocação e verifica se o sistema ainda fica em **estado seguro** — ou seja, se existe ao menos uma sequência de execução que permita todos os processos terminarem. Se a alocação deixaria o sistema em estado inseguro, o pedido é negado. O algoritmo funciona como um banqueiro que só empresta dinheiro se tiver certeza de que poderá recuperá-lo e atender todos os clientes.
