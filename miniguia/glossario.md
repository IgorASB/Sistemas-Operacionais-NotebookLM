# 📖 Glossário — Sistemas Operacionais

> 🤖 Gerado com auxílio do [NotebookLM](https://notebooklm.google.com/notebook/25db019a-d0a7-401f-a190-b406610e0d80?authuser=1)

---

1 - **Sistema Operacional (SO):** Software que atua como intermediário entre o hardware e os programas do usuário, gerenciando recursos como CPU, memória e dispositivos de I/O.

2 - **Kernel:** O núcleo do sistema operacional; a parte que roda em modo privilegiado (modo kernel) com acesso direto ao hardware. Responsável pelas funções mais essenciais do SO.

3 - **Syscall (Chamada de Sistema):** Interface que permite a um programa em modo usuário solicitar um serviço ao kernel (ex: abrir um arquivo, alocar memória, criar um processo).

4 - **Processo:** Um programa em execução. Inclui o código, os dados, a pilha, os registradores e todos os recursos alocados durante a execução.

5 - **PCB (Process Control Block):** Estrutura de dados mantida pelo SO para armazenar todas as informações sobre um processo (estado, registradores, PID, prioridade, etc.).

6 - **Thread:** Unidade de execução dentro de um processo. Múltiplas threads compartilham o mesmo espaço de memória do processo, mas possuem pilha e registradores próprios.

7 - **Escalonador (Scheduler):** Componente do SO que decide qual processo/thread receberá a CPU em seguida, com base em um algoritmo de escalonamento.

8 - **Quantum (Time Slice):** Fatia de tempo máxima que um processo pode usar a CPU consecutivamente no algoritmo Round Robin antes de ser preemptado.

9 - **Deadlock:** Situação em que dois ou mais processos ficam bloqueados indefinidamente, cada um esperando por um recurso que outro processo no conjunto detém.

10 - **Race Condition (Condição de Corrida):** Erro que ocorre quando o resultado de um programa depende da ordem de execução de múltiplas threads acessando um dado compartilhado sem sincronização.

11 - **Mutex (Mutual Exclusion):** Mecanismo de sincronização que garante que apenas uma thread por vez acesse a seção crítica. Funciona como um cadeado binário (travado/destravado).

12 - **Semáforo:** Variável inteira usada para sincronização. As operações `wait()` (P) e `signal()` (V) controlam o acesso a recursos compartilhados por múltiplas threads.

13 - **Paginação:** Técnica de gerenciamento de memória que divide a memória física em frames e o espaço lógico do processo em páginas de mesmo tamanho, eliminando a fragmentação externa.

14 - **TLB (Translation Lookaside Buffer):** Cache de hardware que armazena mapeamentos recentes de páginas lógicas para frames físicos, acelerando a tradução de endereços.

15 - **Page Fault:** Interrupção gerada quando um processo tenta acessar uma página que não está carregada na RAM, forçando o SO a buscá-la no disco (swap).

16 - **Inode:** Estrutura de dados em sistemas Unix/Linux que armazena os metadados de um arquivo (permissões, dono, tamanho, localização dos blocos) — não inclui o nome do arquivo.

17 - **Journaling:** Técnica de resiliência em sistemas de arquivos que registra operações pendentes em um log antes de executá-las, permitindo recuperação em caso de falha.

18 - **DMA (Direct Memory Access):** Recurso que permite a dispositivos de I/O transferirem dados diretamente para/da RAM sem ocupar a CPU durante a transferência, aumentando o desempenho.

19 - **Starvation (Inanição):** Situação em que um processo nunca recebe a CPU porque outros processos de maior prioridade sempre o precedem. Resolvido com a técnica de *aging*.

20 - **Memória Virtual:** Abstração que permite a cada processo enxergar um espaço de endereçamento maior do que a RAM física, usando o disco como extensão da memória.
