# Syscall trace - strace

## Introduction

**strace** ejecuta un comando registrando cada syscall llamada por este y las signals recibidas.

Soporta tanto traceo de un proceso nuevo (ejecutado por el mismo proceso **strace**), como el trace de un proceso que esta corriendo previamente.
Permite tracear no solo al proceso principal sino tambien a sus hijos (opcion **-f**).

## Traceado

Por cada syscal llamada imprime:
 - el nombre de la syscall
 - sus argumentos
 - el valor de retorno

Cuando una syscall es *suspendida* por el **scheduler** y otra syscall es ejecutada por otro hilo del proceso (u otro proceso tambien traceado), se imprime la primer syscall con su nombre y sus argumentos y el tag **unfinished**. 
Luego, la segunda syscall que se metio en el medio (*interleaving*) es loggueada. La syscall original, cuando termina, completa su log adicionando el tag **resumed**. 
El comportamiento es similar cuando la interrupcion es debido a una señal.

----
**Pregunta:** si una syscall es bloqueante pero no es ni interrupida por una señal ni el log es interrupido por otra syscall de algun otro hilo/proceso traceado, se loguea sus nombre y argumento (y posiblemente algun tag adicional)? o solo se logguea cuando la syscall bloqueante termine?

**Respuesta:** cuando una syscall es bloqueante, todo lo que se pueda loguear es logueado, posiblemente incompletando la linea de log. Cuando la syscall es desbloqueada por que su condicion fue satisfecha, la linea de log es completada.

------

Por ejemplo, si se tracea un server netcat **strace nc -l 1234**, su log es:
```c
    ....
    listen(3, 1)
    accept(3, 
```
Notese como la ultima linea es incompleta. Si luego se conecta alguien a ese socket (digamos **nc 127.0.0.1 1234**), el log resulta en
```c
    ....
    listen(3, 1)
    accept(3, {sa_family=AF_INET, sin_port=htons(56241), sin_addr=inet_addr("127.0.0.1")}, [16]) = 4
    poll([{fd=4, events=POLLIN}, {fd=0, events=POLLIN}], 2, -1
```

Notese como la linea del *accept* fue completada. Vease ademas como la ultima linea tambien es incompleta. Se puede ver como el **nc** esta esperando algun evento en el file descriptor 0 *stdin* o en el 4, el socket recien creado por el *accept*

Si el otro peer cierra la coneccion, el netcat traceado finalmente termina.
```c
    ....
    listen(3, 1)
    accept(3, {sa_family=AF_INET, sin_port=htons(56241), sin_addr=inet_addr("127.0.0.1")}, [16]) = 4
    poll([{fd=4, events=POLLIN}, {fd=0, events=POLLIN}], 2, -1) = 1 ([{fd=4, revents=POLLIN}])
    ....
```
----

## Seleccion de syscalls

**strace** permite definir que syscalls en particular se desean tracear con el flag **-e**, ya sea especificando:
 - el nombre de cada syscall por linea de comando
 - un archivo con el nombre de cada syscall
 - o el nombre de un grupo predefinido, a saber, *file*, *process*, *network*, *signal*, *ipc*, y *desc*.

## Vease ademas

**ptrace** la syscall que permite implementar a **strace** como a **gdb**. No solo permite tracear a un proceso, sino que ademas permite modificar su memoria.

## Referencias

 - strace(1)
 - ptrace(2)