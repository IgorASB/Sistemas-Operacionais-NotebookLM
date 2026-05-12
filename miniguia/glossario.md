# 📖 Glossário — Sistemas Operacionais

> 🤖 Gerado com auxílio do [NotebookLM](https://notebooklm.google.com/notebook/25db019a-d0a7-401f-a190-b406610e0d80?authuser=1)

---

1 - **Sistema Operacional (SO):** Software que atua como intermediário entre o hardware e os programas do usuário, gerenciando recursos como CPU, memória e dispositivos de I/O, além de prover uma interface padronizada para as aplicações.

2 - **Kernel:** O núcleo do sistema operacional; a camada que roda em modo privilegiado com acesso direto ao hardware. Responsável por gerenciar processos, memória, I/O e sistemas de arquivos.

3 - **Syscall (Chamada de Sistema):** Interface controlada que permite a um programa em modo usuário solicitar serviços ao kernel (ex: `open()`, `fork()`, `malloc()`, `read()`, `write()`).

4 - **Modo Usuário / Modo Kernel:** Os dois modos de operação da CPU. Em modo usuário, instruções privilegiadas são bloqueadas; em modo kernel, o SO tem acesso irrestrito ao hardware.

5 - **Processo:** Um programa em execução. Inclui o código, dados, pilha, heap, registradores e todos os recursos alocados durante a execução. Cada processo tem um espaço de memória isolado.

6 - **PCB (Process Control Block):** Estrutura de dados mantida pelo SO para armazenar todas as informações sobre um processo: estado, PID, contador de programa (PC), registradores, tabela de páginas, prioridade e arquivos abertos.

7 - **Thread:** Unidade de execução dentro de um processo. Múltiplas threads compartilham memória do processo pai, mas têm pilha e registradores próprios. Mais leve que um processo.

8 - **Context Switch (Troca de Contexto):** Operação em que o SO salva o estado do processo atual no seu PCB e restaura o estado do próximo processo a executar. Tem custo de desempenho (overhead).

9 - **Escalonador (Scheduler):** Componente do SO que seleciona qual processo/thread da fila de prontos receberá a CPU. Pode ser de longo prazo (admissão), médio prazo (swap) ou curto prazo (CPU).

10 - **Quantum (Time Slice):** Fatia máxima de tempo de CPU que um processo recebe consecutivamente no Round Robin antes de ser preemptado e retornar ao final da fila.

11 - **Starvation (Inação):** Situação em que um processo nunca recebe CPU porque processos de maior prioridade sempre chegam antes. Resolvido com **aging** (envelhecimento de prioridade).

12 - **Deadlock:** Estado em que dois ou mais processos ficam permanentemente bloqueados, cada um retendo um recurso que o outro necessita. Requer as 4 condições de Coffman simultaneamente.

13 - **Race Condition (Condição de Corrida):** Erro em que o resultado do programa depende da ordem de execução de threads concorrentes acessando dados compartilhados sem sincronização adequada.

14 - **Seção Crítica:** Trecho de código que acessa um recurso compartilhado. Deve ser executado com exclusão mútua para evitar race conditions.

15 - **Mutex (Mutual Exclusion):** Primitiva de sincronização binária. Apenas a thread que adquiriu o mutex pode liberá-lo. Garante exclusão mútua na seção crítica.

16 - **Semáforo:** Variável inteira controlada pelas operações `wait()` (P) e `signal()` (V). Semáforos binários funcionam como mutex; semáforos de contagem controlam acesso a N instâncias de um recurso.

17 - **IPC (Inter-Process Communication):** Mecanismos para troca de dados entre processos: pipes, sockets, memória compartilhada, filas de mensagens e sináis.

18 - **Paginação:** Técnica de gerenciamento de memória que divide a memória física em frames e o espaço lógico do processo em páginas de mesmo tamanho, eliminando fragmentação externa.

19 - **Segmentação:** Técnica que divide o espaço de endereçamento lógico em segmentos de tamanho variável com significado lógico (código, pilha, heap). Pode ser combinada com paginação.

20 - **Fragmentação Interna:** Desperdício de memória *dentro* de um bloco alocado (ex: processo usa menos que o frame inteiro). Ocorre na paginação.

21 - **Fragmentação Externa:** Memória livre suficiente no total, mas espalhada em blocos pequenos não contíguos que não atendem uma requisição grande. Ocorre no particionamento dinâmico.

22 - **TLB (Translation Lookaside Buffer):** Cache de hardware que armazena traduções recentes de endereços lógicos para físicos, evitando acessos repetidos à tabela de páginas na memória.

23 - **Page Fault:** Interrupção gerada quando um processo acessa uma página que não está carregada na RAM, forçando o SO a buscá-la no disco (swap).

24 - **Memória Virtual:** Abstração que dá a cada processo a ilusão de ter mais memória do que a RAM física, usando o disco como extensão por meio de demanda de paginação.

25 - **Inode:** Estrutura de dados em sistemas Unix/Linux que armazena os metadados de um arquivo (permissões, dono, tamanho, ponteiros para blocos de dados) — o nome do arquivo fica no diretório.

26 - **Journaling:** Técnica de resiliência que registra operações do sistema de arquivos em um log antes de executá-las, permitindo recuperação consistente após falhas.

27 - **DMA (Direct Memory Access):** Recurso que permite ao controlador de I/O transferir dados entre dispositivos e a RAM sem envolver a CPU byte a byte, liberando-a para outras tarefas.

28 - **Spooling:** Técnica onde dados destinados a um dispositivo lento (ex: impressora) são gravados em disco primeiro e enviados ao dispositivo gradualmente, evitando que os processos fiquem bloqueados esperando.

29 - **Thrashing:** Degradação grave de desempenho em que o SO passa mais tempo realizando swapping de páginas do que executando processos, devido à memória insuficiente.

30 - **Algoritmo do Banqueiro (Dijkstra):** Algoritmo de evitamento de deadlock que simula a alocação de recursos e só a concede se o sistema permanecer em **estado seguro** (existência de uma sequência que permita todos os processos terminarem).
