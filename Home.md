## Compiling and Running

Until a build system is available:
1. Use the MPI C++ compiler. It is a lightweight wrapper to the mpic compiler: `mpic++ main.cpp ...`
2. Instruct MPI to allow additional tasks per hyperthread: `mpirun --use-hwthread-cpus -np num_procs ...`. Alternatively, run `mpirun --oversubscribe -np num_procs ...`

