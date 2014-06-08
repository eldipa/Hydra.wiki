## Flags

 - **-n** y **-P** evitan realizar un name-lookup (de una direccion de red y puerto) que podria realentizar el procesamiento de **lsof**.
 - **-l** evita hacer un name-lookup del UID al nombre del usuario logueado.
 - **-d** y **-D** son opciones que realentizan a **lsof**

(FAQ 3.4, 3.21.5)

## lsof y netstat

Dado que **netstat** y **lsof** acceden a distintas tablas en el kernel, el output de cada comando puede ser distinto. En particular, **lsof** solo ve aquellas acciones de red asociadas con algun file descriptor.
Asi, si un socket fue cerrado y su estado es _FIN_WAIT_, el socket no aparecera en **lsof** ya que su file descriptor fue cerrado y eliminado y solo sera visible en **netstat**.

(FAQ 3.10)

## lsof y ps

En ocaciones, **lsof** falla en encontrar algun proceso, particularmente cuando el proceso es *zombie*, a diferencia de **ps**

(FAQ 3.16)

## lsof y shared memory

Como es usual, si la memoria compartida esta asociada a algun file descriptor, **lsof** la mostrara

(FAQ 3.38)

## lsof en linux

Vease (FAQ 10.0)

## Referencias

FAQ: ftp://lsof.itap.purdue.edu/pub/tools/unix/lsof/FAQ