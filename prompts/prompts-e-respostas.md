# 📋 Prompts Testados — Sistemas Operacionais

Coleção de prompts testados com suas respectivas respostas, organizados para referência e estudo.

> 🤖 **Notebook:** https://notebooklm.google.com/notebook/25db019a-d0a7-401f-a190-b406610e0d80?authuser=1

---

## Prompt 1 — Processos vs Threads

### 🔹 Pergunta

> Qual a diferença entre processo e thread? Me dê uma tabela comparativa e uma analogia do mundo real.

### 🔹 Resposta

Um **processo** é um programa em execução com seu próprio espaço de memória isolado, enquanto uma **thread** é uma unidade de execução dentro de um processo que compartilha a memória com as demais threads do mesmo processo.

**Analogia:** Pense em um processo como uma empresa com seu próprio escritório, conta bancária e CNPJ. Cada thread é um funcionário dessa empresa: compartilham o mesmo escritório e recursos, mas cada um executa sua tarefa de forma independente. Abrir uma nova empresa (processo) é muito mais custoso do que contratar um novo funcionário (thread).

| Característica | Processo | Thread |
|---|---|---|
| Espaço de memória | Próprio e isolado | Compartilhado com o processo |
| Custo de criação | Alto (`fork()`) | Baixo (`pthread_create()`) |
| Comunicação | Via IPC (pipes, sockets, shm) | Direta (memória compartilhada) |
| Isolamento de falha | Falha é isolada | Falha pode derrubar todo o processo |
| Troca de contexto | Pesada (troca tabela de páginas) | Leve (apenas registradores/pilha) |
| Identidade | PID único | TID único dentro do processo |

---

## Prompt 2 — Algoritmos de Escalonamento de CPU

### 🔹 Pergunta

> Compare FCFS, SJF, Round Robin, Por Prioridade e MLFQ em uma tabela. Quais são as vantagens e desvantagens de cada um?

### 🔹 Resposta

Os algoritmos de escalonamento definem a política que o SO usa para distribuir o tempo de CPU entre os processos prontos. A escolha impacta diretamente tempo de resposta, throughput e justiça.

| Algoritmo | Critério | Preemptivo? | Vantagem | Desvantagem |
|---|---|---|---|---|
| **FCFS** | Ordem de chegada | Não | Simples de implementar | Efeito comboio; alto tempo de espera |
| **SJF** | Menor burst de CPU | Não (SRTF = sim) | Minimiza tempo médio de espera | Requer predição do burst; starvation |
| **Round Robin** | Rodízio com quantum fixo | Sim | Justo; ótimo para sistemas interativos | Overhead de context switch se quantum pequeno |
| **Por Prioridade** | Maior prioridade primeiro | Sim ou Não | Flexível e configurável | Starvation — resolvido com aging |
| **MLFQ** | Múltiplas filas com feedback | Sim | Adapta-se ao comportamento do processo | Complexo de configurar e ajustar |

---

## Prompt 3 — Deadlock e Condições de Coffman

### 🔹 Pergunta

> O que é deadlock? Explique as 4 condições de Coffman e como o Algoritmo do Banqueiro evita o problema.

### 🔹 Resposta

Um **deadlock** é um estado em que um conjunto de processos está permanentemente bloqueado porque cada processo espera por um recurso retido por outro processo do mesmo conjunto. É o equivalente a um engarrafamento circular: nenhum carro avança porque todos bloqueiam o próximo.

As **4 condições de Coffman** devem ocorrer *simultaneamente*:

1. **Exclusão Mútua:** Pelo menos um recurso é não-compartilhável (um processo por vez).
2. **Posse e Espera:** Um processo retém pelo menos um recurso enquanto espera adquirir outros.
3. **Não-Preempção:** Recursos não podem ser tomados à força; o processo deve liberá-los voluntariamente.
4. **Espera Circular:** Existe um ciclo P0 → P1 → ... → Pn → P0 de dependência de recursos.

**Algoritmo do Banqueiro (Dijkstra):** Antes de alocar qualquer recurso, o SO simula a alocação e verifica se o sistema fica em **estado seguro** — se existe ao menos uma sequência de execução que permita todos os processos terminarem. Se a alocação deixaria o sistema em estado inseguro, o pedido é negado. É como um banqueiro que só empresta se tiver certeza de receber de volta.

---

## Prompt 4 — Memória Virtual e Algoritmos de Substituição de Páginas

### 🔹 Pergunta

> O que é memória virtual? Compare os algoritmos FIFO, LRU e Clock para substituição de páginas.

### 🔹 Resposta

**Memória virtual** é uma abstração do SO que dá a cada processo a ilusão de ter um espaço de endereçamento maior do que a RAM física. O SO usa o disco (**swap**) como extensão da RAM: páginas não usadas recentemente são movidas ao disco; quando acessadas novamente, geram um **page fault** e são trazidas de volta. Isso permite executar mais processos do que a RAM suportaria, ao custo de desempenho (I/O de disco é lento).

A grande questão é: **qual página remover (substituir) quando a RAM está cheia?**

| Algoritmo | Estratégia | Vantagem | Desvantagem |
|---|---|---|---|
| **Ótimo (OPT)** | Remove a página usada mais longe no futuro | Menor número de page faults possível | Impossivel de implementar (requer conhecimento do futuro) — apenas referência teórica |
| **FIFO** | Remove a página mais antiga na memória | Simples de implementar | Pode remover páginas muito usadas; sofre da Anomalia de Belády |
| **LRU** | Remove a página não usada há mais tempo | Boa aproximação do OPT | Cara de implementar (requer timestamps ou contadores) |
| **Clock** | Aproximação do LRU com bit de referência | Eficiente e fácil de implementar | Não é tão preciso quanto o LRU puro |

> ⚠️ **Anomalia de Belády (FIFO):** Aumentar o número de frames na memória pode, paradoxalmente, *aumentar* o número de page faults no FIFO. LRU e OPT não sofrem dessa anomalia.

---

## Prompt 5 — Sistemas de Arquivos: FAT vs inode

### 🔹 Pergunta

> Qual a diferença entre FAT e inode? Como cada um organiza os arquivos internamente?

### 🔹 Resposta

FAT e inode são duas abordagens diferentes para o mesmo problema: **como o SO sabe onde estão os blocos de dados de um arquivo no disco?**

**FAT (File Allocation Table):** Usada em sistemas Windows legados e mídias removais (FAT32, exFAT). Existe uma única tabela global onde cada entrada corresponde a um cluster (bloco) do disco e aponta para o próximo cluster do mesmo arquivo, ou indica que é o último (EOF) ou que está livre. O diretório armazena o nome do arquivo e o número do primeiro cluster; a FAT é percorrida encadeadamente para encontrar todos os blocos.

**Inode (Unix/Linux):** Cada arquivo possui um **inode** — uma estrutura dedicada que armazena todos os metadados (permissões, dono, tamanho, timestamps, ponteiros para blocos de dados). Os ponteiros podem ser diretos, indiretos, duplamente indiretos e triplamente indiretos, permitindo arquivos muito grandes. O nome do arquivo **não fica no inode**: fica na entrada do diretório, que mapeia `nome → número de inode`. Isso permite **hard links** — múltiplos nomes apontando para o mesmo inode.

| Aspecto | FAT | inode (Unix/Linux) |
|---|---|---|
| Onde ficam os metadados | Na entrada do diretório | No inode (estrutura dedicada) |
| Onde fica o nome | Na entrada do diretório | Na entrada do diretório |
| Localização dos blocos | Tabela FAT encadeada | Ponteiros diretos/indiretos no inode |
| Suporte a hard links | Não | Sim |
| Sistemas que usam | Windows (FAT32, exFAT), pen drives | Linux (ext4), macOS (APFS/HFS+) |
