# 42 School: C projects

C projects from the [42 Network](https://www.42network.org/) curriculum (2021–2022), written to the school's strict rules: no standard library beyond `malloc`, `free`, `write` and a few syscalls, plus the "Norm" style guide.

Each folder was its own repository. They were combined here with their full commit history.

| Project | What it is | Skills shown |
| --- | --- | --- |
| [libft](libft) | My own C standard library: strings, memory, linked lists | Pointers, memory management, API design |
| [get_next_line](get_next_line) | Read a file descriptor line by line, with a static buffer | Buffered I/O, multiple file descriptors (bonus) |
| [ft_printf](ft_printf) | Reimplementation of `printf` | Variadic functions, formatting |
| [minitalk](minitalk) | Client/server that sends text using only UNIX signals (`SIGUSR1`/`SIGUSR2`) | Bit-level encoding, signal handling, IPC |
| [push_swap](push_swap) | Sort integers with two stacks and a minimal set of operations | Algorithms, complexity |
| [so_long](so_long) | Start of a small 2D game on MiniLibX (unfinished) | Graphics event loop |

## Build

```sh
make -C libft          # libft.a
make -C ft_printf      # libftprintf.a
make -C minitalk       # ./server, then ./client <pid> "message"
make -C push_swap      # ./push_swap 3 1 2
```

The code targets the 2021 school setup (clang on macOS). Newer GCC versions flag a few unused variables under `-Werror`. so_long needs MiniLibX for macOS, which is not included.
