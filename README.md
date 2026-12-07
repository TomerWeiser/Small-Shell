# smash – a small Linux shell in C++

A bash-like command-line shell written in C++11 for Linux. It runs external programs, manages background jobs, and supports pipes, output redirection, aliases and a set of built-in commands, all built directly on POSIX system calls (`fork`, `execvp`, `waitpid`, `pipe`, `dup2`, `kill`, `setpgrp`, `getdents64`).

Built as part of the Operating Systems course at the Technion by Tomer Weiser and Ofir Cohen.

## Features

**Process execution**
- Runs external programs with arguments via `fork` + `execvp`.
- Commands containing wildcards (`*`, `?`) are run through `/bin/bash -c`.
- Each child is placed in its own process group (`setpgrp`), so Ctrl-C reaches only the foreground process and not the shell itself.

**Background jobs**
- Run any command in the background with `&`.
- A jobs list tracks running background jobs; finished jobs are cleaned up automatically with non-blocking `waitpid(..., WNOHANG)`.

**Pipes and redirection**
- `cmd1 | cmd2` pipes stdout of the first command into the second.
- `cmd1 |& cmd2` pipes stderr instead.
- `cmd > file` overwrites a file, `cmd >> file` appends to it.

**Signals**
- Ctrl-C (`SIGINT`) kills the current foreground process and keeps the shell running.

**Built-in commands**

| Command | What it does |
| --- | --- |
| `chprompt [name]` | Change the prompt (no argument resets it to `smash`) |
| `showpid` | Print the shell's PID |
| `pwd` | Print the current directory |
| `cd <path>` / `cd -` | Change directory; `-` returns to the previous one |
| `jobs` | List background jobs |
| `fg [job-id]` | Bring a background job to the foreground |
| `kill -<signal> <job-id>` | Send a signal to a job |
| `quit [kill]` | Exit; with `kill`, terminate all background jobs first |
| `alias name='command'` / `unalias name` | Create or remove command aliases |
| `unsetenv <var>` | Remove environment variables (reads `/proc/<pid>/environ`) |
| `watchproc <pid>` | Show a process's CPU and memory usage from `/proc` |
| `du [path]` | Total disk usage of a directory, using the raw `getdents64` system call |
| `whoami` | Print the current user and home directory |

## Project structure

| File | Purpose |
| --- | --- |
| `smash.cpp` | Main loop: prints the prompt, reads a line, executes it |
| `Commands.h` / `Commands.cpp` | Command class hierarchy, parsing, built-ins, pipes, redirection, jobs list |
| `signals.h` / `signals.cpp` | Ctrl-C handler |

Design: every command is a subclass of an abstract `Command` with a virtual `execute()`. A singleton `SmallShell` parses each line, resolves aliases, and creates the matching command object (a simple factory).

## Build and run

Requirements: Linux, `g++` with C++11 support, `make`.

```bash
git clone https://github.com/TomerWeiser/Small-Shell.git
cd Small-Shell
make
./smash
```

## Example

```
smash> ls -la
smash> sleep 30 &
smash> jobs
[1] sleep 30 &
smash> fg 1
smash> ls | grep cpp
smash> ls > files.txt
smash> alias ll='ls -l'
smash> quit kill
```

## License

MIT – see [LICENSE](LICENSE).
