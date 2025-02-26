# Amdahl's Law

**Amdahl's Law**: The maximum speedup of a program is limited by the serial
fraction of the program.

**Practical Implications:**

1. Overhead—such as thread creation, synchronization, and combining
   results—contribute to the serial portion of a program.
2. Said overhead reduces the effective speedup achievable through parallelism.
3. The expense of coordinating and joining parallel tasks can easily be greater
   than the clock time saved by parallelism.

Multithreading is not a silver bullet, use it with caution.
