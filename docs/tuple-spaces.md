# Tuple Spaces

`linda-space` is built on the **Tuple Space** coordination model, originally invented by David Gelernter and Nicholas Carriero at Yale University in the mid-1980s as the core of the **Linda** coordination language.

The defining characteristic of `linda-space`—and its primary departure from traditional message brokers or databases—is its **extreme simplicity and SQLite-like semantics**: **it requires no running process, no background daemon, and no network configuration.**

## Core Philosophy & Semantics

- **File-Backed State:** All tuples are stored in a single, human-readable JSON file.
- **Process-less Operation:** There is no server to start or manage. The binary is invoked instantly, reads or mutates the local JSON file under an atomic OS-level file lock (`flock`), and exits immediately.
- **Decoupled Coordination:** Writers (`out`) and readers/takers (`in`, `rd`) are completely decoupled in space and time. You can drop a task into the space and exit; another process can pick it up hours later.

---

## Historical & Theoretical Background

Tuple spaces and the Linda model have a rich history in parallel and distributed computing. For those interested in the underlying theory, history, and academic literature, the resources below provide a comprehensive overview:

### Gelernter's Original Work
- **"Generative Communication in Linda"** — David Gelernter’s foundational paper introducing generative communication and tuple spaces (ACM TOPLAS 7(1): 80–112, 1985).
- **Carriero and Gelernter, "Coordination Languages and Their Significance" (1992)** — The paper that formally coined the term "coordination language".
- [Linda Tuple Spaces (C2 wiki)](https://wiki.c2.com/?LindaTupleSpaces) — Overview of the Yale Linda group and early implementations.

### History & Evolution
- [Coordination Languages: Back to the Future with Linda (Wells, 2005)](https://www.cs.unc.edu/~stotts/COMP590-059-f21/slides/Wells-2005.pdf) — Outlines Linda's history, simplicity, orthogonality, and spatial/temporal decoupling.
- [Linda (Programmiersprache) - German Wikipedia](https://de.wikipedia.org/wiki/Linda_(Programmiersprache)) — Covers early implementations by Nicholas Carriero starting in 1984.
- [The Linda Parallel Processing Paradigm (Matloff)](https://heather.cs.ucdavis.edu/matloff/public_html/LLinda/NotesLinda.NM.html) — Explores Linda and its descendants like Jini and JavaSpaces.

### Theory & Semantics
- [Tuple spaces implementations and their efficiency (Buravlev, De Nicola, Mezzina, arXiv)](https://arxiv.org/pdf/1612.02979.pdf) — Explores atomic `out`, `in`, `rd`, and pattern matching models across modern systems.
- [Using tuple space communication in distributed object-oriented languages (ACM)](https://dl.acm.org/doi/pdf/10.1145/62084.62108) — Discusses matching rules and formalizing tuple behavior.
- [Optimising the Linda primitive (Microsoft Research)](https://www.microsoft.com/en-us/research/publication/optimising-linda-primitive-understanding-tuple-space-run-times/) — A distributed-runtime perspective on tuple removal and efficiency.

### Practical Introductions
- [The dRuby Book, Linda and Rinda](https://www.druby.org/sidruby/6-1-introducing-linda-and-rinda.html) — Covers Ruby's native Rinda tuple space implementation.
- [Distributed Computing with Linda](https://www.rangakrish.com/index.php/2019/12/22/distributed-computing-with-linda/) — Practical walkthrough of client/server tuple space operations.
