## VirtualEnv

Las libs externas de python pueden instalarse, como cualquier otra dependencia, en los directorios estandar del sistema. 
Sin embargo esto hace que varias versiones de una misma lib no puedan convivir y peor aun, las libs que fueron necesitadas para el desarrollo de un proyecto siguen instaladas a pesar de que el proyecto haya terminado (nadie se toma el trabajo de desinstalarlas)

Ambos problemas se solucionan con VirtualEnv. Esta tool permite generar un entorno de libs, tanto externas como estandar, de forma separada de los directorios del sistema.

Por ejemplo:
```shell
    martin@netbook:~/proyecto/$ ls
    src/ doc/
    
    martin@netbook:~/proyecto/$ virtualenv env
    New python executable in env/bin/python
    Installing distribute...........................................................................................................................................................................................................................done.
    Installing pip................done.
    
    martin@netbook:~/proyecto/$ ls
    src/ doc/ env/
```

Vemos que virtualenv crea una carpeta llamada "env" que contiene un ejecutable de python y todas las libs estandar. Esto permite poder instalar dependencias en dicho entorno local sin ensuciar el del sistema.

Para ello debemos hacer que el shell "entre" en este entorno para asi, cuando instalemos nuevas libs, estas se instalen localmente. Lo mismo es requerido para poder correr python, de otro modo python usara las libs del sistema y no las locales.

## Activando y desactivando el entorno local

```shell
    martin@netbook:~/proyecto/$ ls
    src/ doc/ env/
    
    martin@netbook:~/proyecto/$ source env/bin/activate
    src/ doc/ env/
    
    (env)martin@netbook:~/proyecto/$
    
    (env)martin@netbook:~/proyecto/$ deactivate
    
    martin@netbook:~/proyecto/$
``` 

### Instalamos una lib con pip localmente

```shell
    martin@netbook:~/proyecto/$ source env/bin/activate
    
    (env)martin@netbook:~/proyecto/$
    
    (env)martin@netbook:~/proyecto/$ pip install bottle
    Downloading/unpacking bottle
      Downloading bottle-0.11.6.tar.gz (60kB): 60kB downloaded
      Running setup.py egg_info for package bottle
        
    Installing collected packages: bottle
      Running setup.py install for bottle
        changing mode of build/scripts-2.7/bottle.py from 664 to 775
        
        changing mode of /home/martin/Facultad/concu/env/bin/bottle.py to 775
    Successfully installed bottle
    Cleaning up...
    
    (env)martin@netbook:~/proyecto/$
```

### Usando la lib local

```shell
    martin@netbook:~/proyecto/$ python
    >>> import bottle
    Traceback (most recent call last):
      File "<stdin>", line 1, in <module>
    ImportError: No module named bottle
    >>>
    >>> exit()
    
    martin@netbook:~/proyecto/$
    
    martin@netbook:~/proyecto/$ source env/bin/activate
    
    (env)martin@netbook:~/proyecto/$
    
    (env)martin@netbook:~/proyecto/$ python
    >>> import bottle
    >>>
```    