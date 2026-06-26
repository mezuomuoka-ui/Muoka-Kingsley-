# CSC 308 — Operating Systems | Week 6 Practical Sessions

C implementations of four OS practical sessions covering thread synchronization
and inter-process communication on Linux/POSIX systems.

## Contents

| Folder | Topic | Concepts |
|---|---|---|
| [`session1_mutex/`](session1_mutex) | Mutex Lock Demonstration | `pthread_mutex_*`, race conditions |
| [`session2_producer_consumer/`](session2_producer_consumer) | Producer-Consumer Simulation | POSIX semaphores, circular buffer |
| [`session3_semaphore/`](session3_semaphore) | Semaphore Implementation | binary vs. counting semaphores |
| [`session4_shared_memory/`](session4_shared_memory) | Shared Memory Programming | `shmget`/`shmat`/`shmdt`, IPC |

Each folder has its own `README.md` with build/run instructions and expected output.

## Requirements
- Linux or WSL (uses POSIX threads, semaphores, and System V shared memory — these APIs are not natively available on Windows/macOS without adjustment)
- `gcc` and `make` (or just `gcc` directly, as shown below)

## Quick Build (all sessions)
```bash
for dir in session1_mutex session2_producer_consumer session3_semaphore session4_shared_memory; do
  (cd "$dir" && gcc -pthread *.c -o "${dir##*_}_bin")
done
```
Or build each one individually — see the per-folder README for the exact command and expected output.

## Author
Coursework for CSC 308 — Operating Systems, Week 6.
