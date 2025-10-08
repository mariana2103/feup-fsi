# Logbook 4 - Environment Variable and SetUID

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
