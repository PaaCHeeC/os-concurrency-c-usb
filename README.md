# Concurrent Banking Simulation (`PROY02-SO`)

Operating Systems coursework project developed in **C (POSIX)** at **Universidad Simón Bolívar (USB)**, focused on concurrent transaction processing and synchronization.

## Tech Stack
- **Language:** C (POSIX)
- **Build System:** GNU Make (`Makefile`)

## Repository Structure
- `banco.c` — Main C source implementing the concurrent banking simulation
- `banco.txt` — Input transaction/configuration dataset
- `Makefile` — Build and cleanup automation
- `banco` — Compiled executable artifact

## Build & Run
```bash
make
./banco banco.txt
```

*(Adjust arguments if inspecting `banco.c` for a different input invocation.)*

## Academic Context
- **Course:** Operating Systems (`PROY02-SO`) — Universidad Simón Bolívar (USB)
