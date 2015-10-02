En el ultimo paquete deb de Ubuntu 14.04, GDB viene integrado con Python 3.4, incompatible con el codigo Python 2.x.

Para compilar un GDB apropiado, se debe:
## Como compilar GDB

```
wget -c http://ftp.gnu.org/gnu/gdb/gdb-7.8.tar.xz
tar -xf gdb-7.8.tar.xz
cd gdb-7.8
./configure --with-python=python2 --disable-tui --without-guile
make
```

Lo anterior fue probado con la version 7.8 de GDB. Es posible --aunque no confirmado-- que funcione para las versiones 7.7 y 7.6 tambien.

En la configuracion se deshabilito la compilacion de la "interfaz grafica por texto" de GDB: gdbtui.

## Como ejecutar GDB compilado de los fuentes

La estructura de carpetas desempaquetada de GDB es:

```
gdb-7.8
 |-- etc
 |-- gdb
 |   |-- contrib
 |   |-- data-directory
 |   |   |-- python
 |   |   |-- syscalls
 |   |   \-- system-gdbinit
 |   |-- doc
 |   \-- (otros)
 |-- include
 |-- intl
 \-- (otros)
```

Dentro de ```gdb-7.8/gdb``` se encuentra el ejecutable.
Para poder correr GDB con los modulos de Python incluidos hay que settear la variable ```data-directory```
Siendo el current working directory el directorio ```gdb-7.8/gdb```, se debe correr GDB con:

```
./gdb --data-directory=./data-directory  (... otros argumentos ...)
```

Para verificar que se compilo y ejecuto correctamente, dentro de GDB hacer:

```
(gdb) python
> import sys
> print (sys.version)
> import gdb
> [CTRL-D]
```

La salida de ese comando deberia decir la version de Python usada la cual deberia ser 2.7.
Ningun error deberia producirse.
Si hay un error de que el modulo `gdb` no pudo ser importado, la ruta seteada por el flag `--data-directory` debe ser revisada.
