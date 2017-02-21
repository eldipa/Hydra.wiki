# Dependencias
1. NW (Node-Webkit) 0.12.3 (http://nwjs.io/downloads/)
1. Python 2.7
1. GDB 7.11 (las versiones 7.8 al 7.10 deberia funcionar tambien) con soporte para Python 2.x
1. signalfd: pip install signalfd 
1. psutil: pip install psutil
1. python-ptrace >= 0.8.1: pip install python-ptrace

# Configuracion
Hay dos archivos de configuracion, uno global que no deberia ser cambiado (config/global.cfg) y el otro tiene precedencia sobre el anterior y puede ser modificado por el usuario (config/user.cfg)

Para comenzar la configuracion se puede crear un archivo config/user.cfg a partir del template config/user.cfg.dst.
Los parametros mas importantes son
* node-webkit-executable-path: el path a donde esta el ejecutable de NW
* udev-lib-path: el path a la lib libudev.so.0. En un Ubuntu 16.04 con NW 0.12.3 no fue necesario setear esta variable. 
* use-gdb-system: determina si se usa el GDB instalado en el sistema u otro
* gdb-executable-path: si el GDB a usar no esta en una ruta estandar, aqui se define la ruta a él
* gdb-data-directory:  si el GDB a usar no esta en una ruta estandar, aqui se define la ruta al directorio data de él.
