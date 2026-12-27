<a id="es"></a>
**ES** | [EN](#en)

# Pipex

Un programa en C que reproduce la tubería (`|`) de la terminal. Ejecuta dos comandos a la vez y conecta la salida del primero con la entrada del segundo. Es un proyecto de 42.

Nota: 100/100

## Tecnologías

- C, compilado con GCC
- Llamadas al sistema de Unix: `pipe`, `fork`, `dup2` y `execve`
- libft, mi biblioteca de funciones de C
- Make

[Ejemplo](#es-example) · [Inicio rápido](#es-start) · [Cómo funciona](#es-how) · [Conceptos nuevos](#es-concepts) · [Estructura](#es-structure)

<a id="es-example"></a>
## Ejemplo

Con este archivo `in.txt`:

```
hola mundo
adios
hola otra vez
```

Contar las líneas que contienen «hola»:

```bash
./pipex in.txt "grep hola" "wc -l" salida.txt
```

```bash
cat salida.txt
```

```console
2
```

Es lo mismo que escribir esto en la terminal:

```bash
< in.txt grep hola | wc -l > salida.txt
```

<a id="es-start"></a>
## Inicio rápido

Hacen falta GCC y `make`.

```bash
git clone https://github.com/Kenobiiii/Pipex.git && cd Pipex
```

```bash
make
```

Los argumentos van siempre en este orden, con cada comando entre comillas:

```
./pipex archivo_entrada "comando1" "comando2" archivo_salida
```

El archivo de salida se crea si no existe y, si existe, se sobrescribe.

Borrar el ejecutable y los archivos compilados:

```bash
make fclean
```

### Límites

- Admite exactamente dos comandos.
- Los comandos se separan por espacios, así que no entiende comillas dentro de ellos, como `grep 'hola mundo'`.
- Los comandos se escriben por su nombre (`cat`), no por su ruta (`/bin/cat`).

<a id="es-how"></a>
## Cómo funciona

```mermaid
flowchart LR
    A[Archivo de entrada] --> B[Proceso hijo: comando 1]
    B --> C[Tubería]
    C --> D[Proceso padre: comando 2]
    D --> E[Archivo de salida]
```

El programa crea una tubería y después se divide en dos procesos.

El hijo cambia su entrada por el archivo de entrada y su salida por la tubería, y ejecuta el primer comando. El padre lee de la tubería, escribe en el archivo de salida y ejecuta el segundo. Los dos funcionan a la vez.

Los comandos no saben nada de esto: leen de su entrada y escriben en su salida como siempre.

<a id="es-concepts"></a>
### Conceptos nuevos

**Procesos y `fork`.** `fork` crea una copia del programa en marcha. A partir de ahí hay dos procesos que siguen por la misma línea, y el valor que devuelve indica a cada uno si es el hijo o el padre:

```c
pid = fork();
if (pid == 0)
    child_process(fd, ft_split(av[2], ' '), av[1]);
else
    parent_process(fd, ft_split(av[3], ' '), av[4]);
```

**Descriptores de archivo.** Son los números con los que un programa identifica lo que tiene abierto. El 0 es la entrada, el 1 es la salida y el 2 es la salida de errores.

**Tuberías.** `pipe` crea un canal entre procesos con dos extremos: por `fd[1]` se escribe y por `fd[0]` se lee. El lector sabe que no hay más datos cuando todos los extremos de escritura están cerrados. Si el padre no cerrase el suyo, el segundo comando esperaría para siempre.

**Redirección con `dup2`.** Hace que un descriptor apunte a otro sitio. Con esta línea, todo lo que el comando escriba en su salida va a la tubería:

```c
dup2(fd[1], 1)
```

**Ejecutar otro programa.** `execve` sustituye el proceso actual por otro programa y, si funciona, no vuelve. Necesita la ruta completa, así que antes hay que buscar el comando en cada carpeta de la variable `PATH`.

<a id="es-structure"></a>
## Estructura

```
Makefile
src/
  pipex.c     todo el programa
  pipex.h
libft/        biblioteca de funciones de C
```

<a id="en"></a>
[ES](#es) | **EN**

# Pipex

A C program that reproduces the terminal pipe (`|`). It runs two commands at the same time and connects the output of the first to the input of the second. It is a 42 project.

Grade: 100/100

## Technologies

- C, built with GCC
- Unix system calls: `pipe`, `fork`, `dup2` and `execve`
- libft, my own C function library
- Make

[Example](#en-example) · [Quick start](#en-start) · [How it works](#en-how) · [New concepts](#en-concepts) · [Structure](#en-structure)

<a id="en-example"></a>
## Example

With this `in.txt` file:

```
hola mundo
adios
hola otra vez
```

Count the lines that contain "hola":

```bash
./pipex in.txt "grep hola" "wc -l" output.txt
```

```bash
cat output.txt
```

```console
2
```

It is the same as typing this in the terminal:

```bash
< in.txt grep hola | wc -l > output.txt
```

<a id="en-start"></a>
## Quick start

You need GCC and `make`.

```bash
git clone https://github.com/Kenobiiii/Pipex.git && cd Pipex
```

```bash
make
```

The arguments always go in this order, with each command in quotes:

```
./pipex input_file "command1" "command2" output_file
```

The output file is created if it does not exist and overwritten if it does.

Delete the executable and the compiled files:

```bash
make fclean
```

### Limits

- It takes exactly two commands.
- Commands are split on spaces, so it does not understand quotes inside them, as in `grep 'hello world'`.
- Commands are given by name (`cat`), not by path (`/bin/cat`).

<a id="en-how"></a>
## How it works

```mermaid
flowchart LR
    A[Input file] --> B[Child process: command 1]
    B --> C[Pipe]
    C --> D[Parent process: command 2]
    D --> E[Output file]
```

The program creates a pipe and then splits into two processes.

The child replaces its input with the input file and its output with the pipe, and runs the first command. The parent reads from the pipe, writes to the output file and runs the second one. Both work at the same time.

The commands know nothing about this: they read from their input and write to their output as usual.

<a id="en-concepts"></a>
### New concepts

**Processes and `fork`.** `fork` creates a copy of the running program. From then on there are two processes that continue from the same line, and the value it returns tells each one whether it is the child or the parent:

```c
pid = fork();
if (pid == 0)
    child_process(fd, ft_split(av[2], ' '), av[1]);
else
    parent_process(fd, ft_split(av[3], ' '), av[4]);
```

**File descriptors.** The numbers a program uses to identify what it has open. 0 is the input, 1 is the output and 2 is the error output.

**Pipes.** `pipe` creates a channel between processes with two ends: `fd[1]` is for writing and `fd[0]` is for reading. The reader knows there is no more data when every writing end is closed. If the parent did not close its own, the second command would wait forever.

**Redirection with `dup2`.** It makes a descriptor point somewhere else. With this line, everything the command writes to its output goes to the pipe:

```c
dup2(fd[1], 1)
```

**Running another program.** `execve` replaces the current process with another program and, if it works, does not return. It needs the full path, so the command first has to be looked up in each folder of the `PATH` variable.

<a id="en-structure"></a>
## Structure

```
Makefile
src/
  pipex.c     the whole program
  pipex.h
libft/        C function library
```
