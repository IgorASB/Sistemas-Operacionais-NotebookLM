# 📘 Sistemas Operacionais — NotebookLM

Material de estudo sobre **Sistemas Operacionais** gerado e organizado com auxílio do [Google NotebookLM](https://notebooklm.google.com/). O repositório reúne resumos, glossário, prompts reutilizáveis e fontes de referência para apoiar o aprendizado de SO do zero ao avançado.

> 🤖 **Acesse o NotebookLM deste repositório:** [Abrir no NotebookLM](https://notebooklm.google.com/notebook/25db019a-d0a7-401f-a190-b406610e0d80?authuser=1)

---

## 📁 Estrutura do Repositório

```
Sistemas-Operacionais-NotebookLM/
├── fontes/
│   └── fontes-utilizadas.md       # Livros, sites e vídeos de referência
├── miniguia/
│   ├── resumos.md                 # Resumos dos principais tópicos de SO
│   ├── glossario.md               # Glossário de termos e conceitos
│   └── prompts-reutilizaveis.md   # Prompts prontos para usar no NotebookLM
└── prompts/
    └── prompts-e-respostas.md     # Histórico de perguntas e respostas geradas
```

---

## 📚 Tópicos Abordados

### 1. Fundamentos de Sistemas Operacionais
- Conceito e papel do SO como intermediário entre hardware e software
- Tipos de kernel: monolítico, microkernel, híbrido e exokernel
- Chamadas de sistema (syscalls) e modos de operação (usuário e kernel)
- Histórico e evolução: batch, multiprogramação, tempo compartilhado

### 2. Processos e Threads
- Conceito de processo, PCB (Process Control Block) e ciclo de vida
- Estados do processo: novo, pronto, executando, bloqueado, encerrado
- Threads: conceito, vantagens, modelos M:1, 1:1 e M:N
- Concorrência vs. paralelismo; processos vs. threads

### 3. Escalonamento de CPU
- Critérios de escalonamento: tempo de CPU, tempo de espera, throughput
- Algoritmos: FCFS, SJF, Round Robin, por Prioridade, MLFQ
- Escalonamento preemptivo vs. não-preemptivo
- Escalonamento em sistemas multiprocessados

### 4. Sincronização e Deadlocks
- Condição de corrida (race condition) e seção crítica
- Mecanismos: mutex, semáforos (contagem e binário), monitores
- Deadlock: definição, condições de Coffman
- Estratégias: prevenção, evitamento (Algoritmo do Banqueiro), detecção e recuperação

### 5. Gerenciamento de Memória
- Particionamento fixo e dinâmico; fragmentação interna e externa
- Paginação e segmentação; tabela de páginas e TLB
- Memória virtual: demanda de paginação, page fault, swap
- Algoritmos de substituição de páginas: FIFO, LRU, Clock

### 6. Sistemas de Arquivos
- Conceito de arquivo, atributos, operações e tipos
- Estrutura de diretórios: simples, hierárquica, grafo acíclico
- Implementação: FAT, inode (Unix/Linux), alocação contígua, encadeada e indexada
- Permissões, journaling e sistemas de arquivos modernos (ext4, NTFS)

### 7. Entrada e Saída (I/O)
- Hardware de I/O: controladores, barramentos e registradores
- Técnicas: polling, interrupções e DMA (Direct Memory Access)
- Software de I/O: drivers, spooling e buffer
- Discos: estrutura, escalonamento (FCFS, SSTF, SCAN, C-SCAN)

---

## 🔗 Fontes de Referência

| Tipo | Título | Link |
|------|--------|------|
| 📄 Livro | Operating System Concepts — Silberschatz, Galvin & Gagne | [Acessar](https://www.os-book.com/OS10/) |
| 📄 Livro | Modern Operating Systems — Andrew S. Tanenbaum | [Acessar](https://www.pearson.com/en-us/subject-catalog/p/modern-operating-systems/P200000003268) |
| 🌐 Site | OSDev Wiki — Referência técnica sobre desenvolvimento de SO | [Acessar](https://wiki.osdev.org/) |
| 🎥 YouTube | Operating Systems: Crash Course Computer Science | [Assistir](https://www.youtube.com/watch?v=26QPDBe-NB8) |

---

## 🤖 Sobre o NotebookLM

Este projeto utiliza o **Google NotebookLM** como ferramenta de estudo inteligente. Os prompts e respostas foram gerados a partir das fontes carregadas na plataforma, permitindo explorar conteúdos de forma interativa e aprofundar o entendimento dos conceitos de Sistemas Operacionais.

🔗 **Link direto para o notebook:** https://notebooklm.google.com/notebook/25db019a-d0a7-401f-a190-b406610e0d80?authuser=1

---

## 👤 Autor

**Igor Amaral** — Estudante de Ciência da Computação

[![GitHub](https://img.shields.io/badge/GitHub-IgorASB-181717?style=flat&logo=github)](https://github.com/IgorASB)
