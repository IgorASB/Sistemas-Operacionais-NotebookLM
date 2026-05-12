# 📝 Resumos — Sistemas Operacionais

> 🤖 Gerado com auxílio do [NotebookLM](https://notebooklm.google.com/notebook/25db019a-d0a7-401f-a190-b406610e0d80?authuser=1)

---

## 1. Fundamentos de Sistemas Operacionais

Um **Sistema Operacional (SO)** é o software que atua como intermediário entre o hardware da máquina e os programas do usuário. Sua principal função é gerenciar os recursos do sistema (CPU, memória, dispositivos de I/O) de forma eficiente e segura. O SO opera em dois modos distintos: o **modo kernel** (com acesso irrestrito ao hardware) e o **modo usuário** (restrito, onde as aplicações rodam). A transição entre esses modos ocorre por meio das **chamadas de sistema (syscalls)**, que são a interface oficial que os programas usam para solicitar serviços ao kernel.

Quanto à arquitetura, os kernels podem ser **monolíticos** (todo o SO roda em modo kernel, como o Linux), **microkernel** (apenas funções essenciais no kernel, o resto em espaço de usuário, como o Minix), ou **híbridos** (combinação dos dois, como o Windows NT e macOS).

---

## 2. Processos e Threads

Um **processo** é um programa em execução — não é apenas o código, mas também o estado atual de execução, incluindo os registradores, a pilha de chamadas, a memória alocada e os arquivos abertos. Cada processo é representado pelo SO por meio de uma estrutura chamada **PCB (Process Control Block)**, que armazena todas essas informações. Um processo pode estar em diferentes **estados**: *Novo*, *Pronto*, *Executando*, *Bloqueado* (aguardando I/O) ou *Encerrado*.

Uma **thread** é uma unidade de execução dentro de um processo. Múltiplas threads compartilham o mesmo espaço de memória do processo pai (código, heap, dados globais), mas possuem sua própria pilha e seus próprios registradores. Isso torna a criação de threads muito mais leve do que a criação de processos. O **paralelismo** ocorre quando múltiplas threads realmente executam ao mesmo tempo em núcleos distintos; a **concorrência** é quando o SO alterna rapidamente entre threads, dando a ilusão de execução simultânea.

---

## 3. Escalonamento de CPU

O **escalonador de CPU** é o componente do SO responsável por decidir qual processo/thread na fila de prontos receberá a CPU em seguida. Os principais algoritmos são:

- **FCFS (First-Come, First-Served):** O processo que chega primeiro é atendido primeiro. Simples, mas pode causar o "efeito comboio" (processos longos travam os curtos).
- **SJF (Shortest Job First):** Prioriza o processo com menor burst de CPU. Ótimo em teoria, mas difícil de implementar (precisa prever o futuro).
- **Round Robin (RR):** Cada processo recebe uma fatia de tempo (*quantum*) igual. Após o quantum, vai para o final da fila. Justo e amplamente usado em sistemas interativos.
- **Por Prioridade:** Cada processo tem uma prioridade; o de maior prioridade executa. Risco de **starvation** (processos de baixa prioridade nunca executam), resolvido com *aging*.
- **MLFQ (Multilevel Feedback Queue):** Combina múltiplas filas com prioridades diferentes e move processos entre elas com base no comportamento. É o mais sofisticado e realista.

---

## 4. Sincronização e Deadlocks

Quando múltiplas threads acessam um dado compartilhado simultaneamente, surge a **condição de corrida (race condition)**: o resultado depende da ordem de execução, gerando comportamento imprevisível. A solução é garantir **exclusão mútua** na **seção crítica** (o trecho de código que acessa o recurso compartilhado).

Os principais mecanismos de sincronização são o **mutex** (um "cadeado" binário — apenas a thread que o trancou pode destrancá-lo) e o **semáforo** (um contador; operações `wait()` e `signal()` controlam o acesso).

Um **deadlock** ocorre quando um conjunto de processos está bloqueado, cada um esperando por um recurso que outro processo no conjunto detém. As **4 condições de Coffman** devem ser simultaneamente verdadeiras para um deadlock ocorrer: exclusão mútua, posse e espera, não-preempção e espera circular. O **Algoritmo do Banqueiro** de Dijkstra é a técnica clássica de *evitamento* de deadlock, que verifica se conceder um recurso deixaria o sistema em estado seguro antes de liberá-lo.

---

## 5. Gerenciamento de Memória

A memória RAM é um recurso escasso que o SO precisa compartilhar entre todos os processos. A técnica de **paginação** divide a memória física em quadros (*frames*) de tamanho fixo e o espaço de endereçamento lógico de cada processo em páginas de mesmo tamanho. Uma **tabela de páginas** mapeia cada página lógica ao seu frame físico, e uma cache chamada **TLB (Translation Lookaside Buffer)** acelera esse mapeamento.

A **memória virtual** expande o conceito: o SO faz com que cada processo "acredite" ter mais memória do que a RAM disponível, usando o disco (swap) como extensão. Quando um processo acessa uma página que não está na RAM, ocorre um **page fault**, e o SO carrega a página do disco. Para escolher qual página expulsar da RAM, são usados algoritmos como **FIFO**, **LRU (Least Recently Used)** e o algoritmo do **Clock**.

---

## 6. Sistemas de Arquivos

Um **sistema de arquivos** define como os dados são armazenados, organizados e recuperados em um dispositivo de armazenamento. Do ponto de vista do usuário, os dados são organizados em **arquivos** e **diretórios** em uma hierarquia em árvore. Internamente, o SO mantém estruturas como a **FAT (File Allocation Table)** nos sistemas Windows legados, ou os **inodes** nos sistemas Unix/Linux, que armazenam os metadados de cada arquivo (permissões, dono, tamanho, localização dos blocos de dados no disco).

O **journaling** é uma técnica de resiliência em que o SO registra as operações que *serão* feitas antes de executá-las em um log (o *journal*). Se o sistema travar no meio de uma operação, o SO pode usar o journal para completar ou desfazer a operação na próxima inicialização, evitando corrupção de dados. Sistemas como **ext4** (Linux) e **NTFS** (Windows) utilizam journaling.

---

## 7. Entrada e Saída (I/O)

O gerenciamento de I/O é um dos papéis centrais do SO. Cada dispositivo possui um **controlador** de hardware e um **driver** de software (parte do kernel) que sabe como se comunicar com ele. As técnicas para realizar I/O são: **polling** (o processador fica em loop verificando se o dispositivo terminou — desperdiça CPU), **interrupções** (o dispositivo avisa a CPU quando termina, mais eficiente) e **DMA (Direct Memory Access)** (o controlador de DMA transfere dados entre dispositivo e memória RAM diretamente, sem ocupar a CPU durante a transferência).

Para o escalonamento de disco, o objetivo é minimizar o movimento do cabeçote de leitura/escrita. O algoritmo **SSTF (Shortest Seek Time First)** atende sempre a requisição mais próxima da posição atual. O algoritmo **SCAN** (elevador) move o cabeçote de uma extremidade à outra, atendendo requisições no caminho, como um elevador.
