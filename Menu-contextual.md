Un menu contextual permite manipular al objeto sobre el cual se le esta haciendo click.

En nuestra implementacion, ante un click
 1. se busca el objeto clickeado "que este mas al frente" en el DOM.
 2. al objeto del DOM se le pide el atributo "ctxmenu_controller" que contendra la descripcion del menu para ese objeto (en caso de no tener el atributo se ignora este paso).
 3. luego se busca al objeto DOM padre del primero objeto y se repite el paso anterior. Se continua hasta haber recorrido todos los objetos del DOM desde el objeto clickeado hasta el body de la ui.

La coleccion de todos los atributos "ctxmenu_controller" forman una lista ordenada. Con ella se construye el menu contextual de forma automatica.

Formato del "ctxmenu_controller"

