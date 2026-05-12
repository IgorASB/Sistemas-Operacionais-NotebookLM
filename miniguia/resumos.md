# 📝 Resumos — Sistemas Operacionais

> 🤖 Gerado com auxílio do [NotebookLM](https://notebooklm.google.com/notebook/25db019a-d0a7-401f-a190-b406610e0d80?authuser=1)

---

## 1. Fundamentos de Sistemas Operacionais

Um **Sistema Operacional (SO)** é o software que atua como intermediário entre o hardware da máquina e os programas do usuário. Sua principal função é gerenciar os recursos do sistema (CPU, memória, dispositivos de I/O) de forma eficiente e segura, além de fornecer uma interface abstrata para que os programas não precisem lidar diretamente com o hardware. O SO opera em dois modos distintos: o **modo kernel** (com acesso irrestrito ao hardware) e o **modo usuário** (restrito, onde as aplicações rodam). A transição entre esses modos ocorre por meio das **chamadas de sistema (syscalls)**, que são a interface oficial que os programas usam para solicitar serviços ao kernel.

Quanto à arquitetura interna, os kernels podem ser:
- **Monolítico:** Todo o SO roda em modo kernel em um único bloco (ex: Linux, Unix clássico). Alto desempenho, mas menos modular.
- **Microkernel:** Apenas funções mínimas no kernel (gerenciamento de memória, IPC, escalonamento básico); o restante roda em espaço de usuário (ex: Minix, QNX). Mais seguro e modular.
- **Híbrido:** Combina os dois, mantendo parte dos serviços no kernel por desempenho (ex: Windows NT, macOS/XNU).
- **Exokernel:** Abordagem experimental que expõe o hardware diretamente às aplicações, com mínima abstração.

---

## 2. Processos e Threads

Um **processo** é um programa em execução — não é apenas o código estático em disco, mas também todo o estado dinâmico: registradores, pilha de chamadas, memória alocada (heap) e arquivos abertos. Cada processo é representado pelo SO por meio de uma estrutura chamada **PCB (Process Control Block)**, que o escalonador usa para salvar e restaurar o estado do processo. Um processo pode estar em diferentes **estados**: *Novo → Pronto → Executando → Bloqueado → Encerrado*.

Quando o SO alterna entre dois processos, ocorre a **troca de contexto (context switch)**: o estado atual (registradores, PC, etc.) do processo em execução é salvo no seu PCB, e o estado do próximo processo é restaurado. Esse mecanismo tem um custo de desempenho (overhead), pois o processador não faz trabalho útil durante a troca.

Uma **thread** é uma unidade de execução dentro de um processo. Múltiplas threads compartilham o mesmo espaço de memória do processo pai (código, heap, dados globais), mas possuem sua própria pilha e seus próprios registradores. Isso torna a criação de threads muito mais leve do que a criação de processos. O **paralelismo** ocorre quando múltiplas threads executam simultaneamente em núcleos distintos; a **concorrência** é quando o SO alterna rapidamente entre threads em um único núcleo, dando a ilusão de execução simultânea.

| Característica | Processo | Thread |
|---|---|---|
| Espaço de memória | Próprio e isolado | Compartilhado com o processo |
| Custo de criação | Alto | Baixo |
| Comunicação | Via IPC (pipes, sockets) | Direta (memória compartilhada) |
| Falha | Isolada | Pode derrubar todo o processo |
| Troca de contexto | Pesada | Leve |

---

## 3. Escalonamento de CPU

O **escalonador de CPU** é o componente do SO responsável por decidir qual processo/thread na fila de prontos receberá a CPU em seguida. Os critérios de avaliação incluem: **utilização de CPU** (manter a CPU ocupada), **throughput** (processos concluídos por unidade de tempo), **tempo de turnaround** (tempo total desde a submissão até a conclusão), **tempo de espera** e **tempo de resposta** (para sistemas interativos).

Os principais algoritmos são:

- **FCFS (First-Come, First-Served):** Ordem de chegada. Simples, mas causa o **efeito comboio**: um processo longo bloqueia todos os curtos que chegaram depois.
- **SJF (Shortest Job First):** Prioriza o menor burst de CPU. Minimiza o tempo médio de espera, mas requer predição do burst e pode causar **starvation** de processos longos.
- **SRTF (Shortest Remaining Time First):** Versão preemptiva do SJF. Se um processo novo chega com burst menor que o restante do atual, há preempção.
- **Round Robin (RR):** Cada processo recebe um *quantum* de tempo igual. Após o quantum, vai ao final da fila. Justo e amplamente usado em sistemas interativos. A escolha do quantum é crítica: muito pequeno gera overhead de context switch; muito grande vira FCFS.
- **Por Prioridade:** O processo de maior prioridade executa. Risco de **starvation**, resolvido com **aging** (aumentar a prioridade de processos que esperam muito).
- **MLFQ (Multilevel Feedback Queue):** Múltiplas filas com prioridades diferentes; processos migram entre filas conforme seu comportamento (CPU-bound vs I/O-bound). O algoritmo mais realista, usado em SOs modernos.

---

## 4. Sincronização e Deadlocks

Quando múltiplas threads acessam um dado compartilhado simultaneamente sem coordenação, surge a **condição de corrida (race condition)**: o resultado final depende da ordem de execução, que é imprevisível. Para evitá-la, é necessário garantir **exclusão mútua** na **seção crítica** — o trecho de código que acessa o recurso compartilhado. Uma boa solução de seção crítica deve satisfazer três requisitos: **exclusão mútua**, **progresso** (se nenhuma thread está na seção crítica, alguma deve poder entrar) e **espera limitada** (nenhuma thread espera indefinidamente).

Os principais mecanismos de sincronização são:
- **Mutex:** "Cadeado" binário — apenas a thread que travou pode destravar. Garante exclusão mútua estrita.
- **Semáforo:** Contador inteiro controlado por `wait()` (decrementa; bloqueia se zero) e `signal()` (incrementa). Semáforos binários se comportam como mutex; semáforos de contagem controlam acesso a um número limitado de recursos.
- **Monitor:** Estrutura de alto nível que encapsula dados compartilhados e os procedimentos que os acessam, garantindo exclusão mútua automaticamente.

Um **deadlock** ocorre quando um conjunto de processos está bloqueado, cada um esperando por um recurso que outro processo no conjunto detém. As **4 condições de Coffman** devem ocorrer *simultaneamente* para um deadlock existir: (1) exclusão mútua, (2) posse e espera, (3) não-preempção e (4) espera circular. As estratégias para lidar com deadlocks são:
- **Prevenção:** Eliminar ao menos uma das 4 condições de Coffman no design do sistema.
- **Evitamento:** Antes de alocar, verificar se o sistema continua em **estado seguro** (Algoritmo do Banqueiro de Dijkstra).
- **Detecção e Recuperação:** Permitir deadlocks, detectá-los periodicamente via grafo de alocação de recursos e se recuperar matándo processos ou revertendo alocações.
- **Ignoração (Algoritmo do Avestruz):** Ignorar o problema — adotado pelo Unix/Linux para casos raros.

---

## 5. Gerenciamento de Memória

O SO precisa compartilhar a RAM entre todos os processos ativos. As abordagens evoluíram do **particionamento fixo** (RAM dividida em blocos estáticos — gera fragmentação interna) e **particionamento dinâmico** (blocos alocados sob demanda — gera fragmentação externa) até a técnica moderna de **paginação**.

Na **paginação**, a memória física é dividida em **frames** de tamanho fixo, e o espaço de endereçamento lógico de cada processo em **páginas** do mesmo tamanho. Uma **tabela de páginas** por processo mapeia cada página lógica ao seu frame físico correspondente, e a **TLB (Translation Lookaside Buffer)** é uma cache de hardware que acelera essa tradução evitando dois acessos à memória a cada instrução. A paginação elimina a fragmentação externa, mas pode gerar fragmentação interna (a última página raramente está completamente cheia).

A **memória virtual** expande o conceito: o SO faz cada processo acreditar que possui um espaço de endereçamento muito maior do que a RAM física, usando o disco (**área de swap**) como extensão. Quando um processo acessa uma página não presente na RAM, ocorre um **page fault**: o SO suspende o processo, carrega a página do disco para um frame livre, atualiza a tabela de páginas e retoma o processo. Para escolher qual página remover da RAM (**substituir**), os algoritmos disponíveis são:
- **FIFO:** Remove a página mais antiga na memória. Simples, mas pode remover páginas frequentemente usadas. Sofre da **Anomalia de Belády** (mais frames pode gerar mais page faults).
- **LRU (Least Recently Used):** Remove a página usada há mais tempo. Ótima aproximação do comportamento ótimo, mas cara de implementar.
- **Algoritmo do Clock (Segunda Chance):** Aproximação eficiente do LRU. Usa um bit de referência para dar uma "segunda chance" às páginas antes de substituí-las.
- **Ótimo (OPT):** Remove a página que será usada mais longe no futuro. Apenas teórico — serve como benchmark de comparação.

---

## 6. Sistemas de Arquivos

Um **sistema de arquivos** define como os dados são armazenados, organizados e recuperados em um dispositivo de armazenamento. Do ponto de vista do usuário, os dados são organizados em **arquivos** (nomeados, com atributos como tamanho, dono e permissões) e **diretórios** em uma hierarquia em árvore. As principais operações sobre arquivos são: criar, abrir, ler, escrever, reposicionar (seek), fechar e deletar.

Internamente, a alocação de blocos no disco pode ser:
- **Contígua:** Arquivo ocupa blocos consecutivos. Rápido para leitura sequencial, mas gera fragmentação e dificulta crescimento do arquivo.
- **Encadeada (Ligada):** Cada bloco aponta para o próximo. Sem fragmentação externa, mas acesso aleatório lento e vulnerável a corrupção.
- **Indexada:** Um bloco índice concentra todos os ponteiros para os blocos do arquivo. Equilíbrio entre acesso aleatório e sequencial. Base do sistema de **inodes** do Unix/Linux.

O **inode** (index node) é a estrutura que armazena os metadados de um arquivo no Unix/Linux: permissões, dono, grupo, tamanho, timestamps e ponteiros para os blocos de dados — mas *não* o nome do arquivo (que fica no diretório). A **FAT (File Allocation Table)**, usada em sistemas Windows legados e pen drives, armazena uma tabela global que mapeia cada cluster do disco ao próximo cluster do mesmo arquivo ou à marca de fim.

O **journaling** é uma técnica de resiliência: o SO registra as operações pendentes em um log (o *journal*) **antes** de executá-las. Se o sistema travar (queda de energia, pânico), o SO usa o journal para completar ou reverter operações incompletas na próxima inicialização, garantindo consistência. Sistemas como **ext4**, **XFS** (Linux) e **NTFS** (Windows) utilizam journaling.

---

## 7. Entrada e Saída (I/O)

O gerenciamento de I/O é um dos papéis centrais do SO. Cada dispositivo físico possui um **controlador** de hardware e um **driver** de software (parte do kernel) que sabe como se comunicar com aquele controlador específico. O SO abstrai toda essa diversidade de hardware em uma interface uniforme para as aplicações.

As técnicas de transferência de I/O são:
- **Polling (Espera Ocupada):** A CPU verifica repetidamente o status do dispositivo em um loop. Simples, mas desperdiça 100% da CPU enquanto espera.
- **Interrupções:** O dispositivo envia um sinal de interrupção à CPU quando termina. A CPU é liberada para fazer outro trabalho enquanto aguarda. Muito mais eficiente.
- **DMA (Direct Memory Access):** O controlador de DMA transfere dados entre o dispositivo e a RAM *diretamente*, sem envolver a CPU byte a byte. A CPU é interrompida apenas ao final de toda a transferência. Ideal para grandes volumes de dados (discos, placas de rede).

Para o escalonamento de disco (HDDs), o objetivo é minimizar o **tempo de seek** (movimento do cabeçote):
- **FCFS:** Atende requisições na ordem de chegada. Justo, mas ineficiente.
- **SSTF (Shortest Seek Time First):** Atende a requisição mais próxima do cabeçote atual. Reduz o seek, mas pode causar starvation de requisições distantes.
- **SCAN (Elevador):** O cabeçote percorre o disco de ponta a ponta, atendendo requisições no caminho, como um elevador.
- **C-SCAN (Circular SCAN):** Igual ao SCAN, mas ao atingir a última trilha, retorna imediatamente ao início sem atender nenhuma requisição no retorno. Distribui a espera de forma mais uniforme.

> ⚠️ **Nota:** Algoritmos de escalonamento de disco são menos relevantes para SSDs, pois não há partes móveis e o tempo de acesso aleatório é uniforme.
