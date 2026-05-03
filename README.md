# xv6 OS — Shared Memory & Multi-process Logging

Extensions to the **xv6** teaching operating system (RISC-V) adding shared memory between processes, and a multi-process logging system built on top of it. Built as a partner project for the *Operating Systems* course at Ben-Gurion University.

**Authors:** Ahd Agbaria & Hadeel Ganem

---

## ✨ Features
- **Shared Memory (Kernel)**
  - Map/unmap shared pages between processes
  - Custom system calls for memory sharing
  - Safe memory management using page tables

- **Multi-Process Logging (Userspace)**
  - Shared buffer accessible by multiple processes
  - Lock-free logging using atomic operations (`CAS`)
  - Prevents message corruption and overlap

---

## How to run it

```bash
make qemu
```

In the xv6 shell:
```
$ shmem_test    # parent/child share a page
$ log_test      # 4 children log to a shared buffer
```

---
