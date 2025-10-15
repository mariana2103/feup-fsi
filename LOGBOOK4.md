# Logbook 4 - Environment Variable and `SetUID`

## Task 1 - Manipulating Environment Variables

```bash
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ export EXAMPLE="hello world"
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ printenv EXAMPLE
hello world
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ unset EXAMPLE
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ printenv EXAMPLE
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ cat /etc/passwd | grep bash
root:x:0:0:root:/root:/bin/bash
seed:x:1000:1000:SEED,,,:/home/seed:/bin/bash
```

With this, we have verified that the `bash` command `export` sets environment
variables and the command `unset` unsets environment variables.

## Task 2 - Passing Environment Variables from Parent Process to Child Process

```bash
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ gcc myprintenv_child.c -o myprintenv_child
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ gcc myprintenv_parent.c -o myprintenv_parent
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ ./myprintenv_child > child_env.txt 
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ ./myprintenv_parent > parent_env.txt 
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ diff child_env.txt parent_env.txt 
49c49
< _=./myprintenv_child
---
> _=./myprintenv_parent
```

Since the only difference between the 2 files generated is the name itself, we
can assert that child processes inherit environment variables from parent
processes.

## Task 3 - Environment Variables and `execve()`

Before adding the `environ` it does not print anything.

```bash
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ gcc myenv.c 
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ ./myenv
```

After changing the invocation of `execve()` to include `environ`:

```bash
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ gcc myenv.c -o myenv
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ ./myenv 
SHELL=/bin/bash
...
```

The command `execve()` executes a program by overwritten the current process
memory. This command never returns.

When running `execve()` with the `envp` argument as `NULL`, the current running
process is totally overwritten with the environmental variables being cleaned.
To ensure that the environment variables are passed to the process, we need to
pass the `environ` array as the `envp` parameter.

## Task 4 - Environment Variables and system()

```bash
[10/08/25]seed@VM:~/.../Environment_Variable_and_SetUID$ ./system_env 
GJS_DEBUG_TOPICS=JS ERROR;JS LOG
LESSOPEN=| /usr/bin/lesspipe %s
USER=seed
SSH_AGENT_PID=1899
XDG_SESSION_TYPE=x11
SHLVL=1
HOME=/home/seed
```

The environment variables are different from the ones when running
`/usr/bin/env`.

## Task 5 - Environment Variables and set-UID Programs
```bash 
[10/12/25]seed@VM:~/.../Labsetup$ touch foo.c
[10/12/25]seed@VM:~/.../Labsetup$ gcc -Wall foo.c -o foo
[10/12/25]seed@VM:~/.../Labsetup$ ./foo
[10/12/25]seed@VM:~/.../Labsetup$ sudo chown root foo
[10/12/25]seed@VM:~/.../Labsetup$ sudo chmod 4755 foo
[10/12/25]seed@VM:~/.../Labsetup$ export any_name="Butterfly"
[10/12/25]seed@VM:~/.../Labsetup$ export LD_LIBRARY_PATH="/usr/local/lib"
```

The environmental variables in the child process are the same as the fork function creates a exact copy of the parent process
