# Intro

Un menu contextual permite manipular al objeto sobre el cual se le esta haciendo click.

En nuestra implementacion, ante un click
 1. se busca el objeto clickeado "que este mas al frente" en el DOM.
 2. al objeto del DOM se le pide el atributo `ctxmenu_controller` que contendra la descripcion del menu para ese objeto (en caso de no tener el atributo se ignora este paso).
 3. luego se busca al objeto DOM padre del primero objeto y se repite el paso anterior. Se continua hasta haber recorrido todos los objetos del DOM desde el objeto clickeado hasta el body de la ui.

La coleccion de todos los atributos `ctxmenu_controller` forman una lista ordenada. Con ella se construye el menu contextual de forma automatica.

# El atributo ctxmenu_controller

El atributo `ctxmenu_controller` consta de un **array** de objetos (dicts). Cada uno de estos dicts tendra la descripcion de un unico item en el menu contextual.
El formato completo de cada objeto puede encontrarse en la seccion Menu Objects en http://lab.jakiestfu.com/contextjs/

# Ejemplo

Digamos que queremos tener un menu simple para controlar las acciones que se pueden hacer sobre un thread usando el visor de codigo.
Supongamos que queremos ofrecer algunas opciones como poner un breakpoint en la linea clickeada o hacer que el thread corra hasta que alcanze la linea que fue clickeada.
Para ello construimos la descripcion del menu:

```js
var menu_description = [
   {
	header: 'In this line...'
   },
   {
    text: 'add breakpoint',
    action: function(e){
    	e.preventDefault();
        // ...
    }
   },
   {
    text: 'run until reach here',
    action: function(e){
    	e.preventDefault();
        // ...
    }
   }
];
```

Ahora supongamoes que tenemos una referencia jquery al objeto DOM de nuestro visor de codigo al cual le queremos agreagar esta descripcion.
Lo que resta entonces es agregarle al atributo

```js
var $code_editor = $(/* .... */);
$code_editor.data('ctxmenu_controller', menu_description);
```

Hecho, ahora cuando se haga click derecho sobre el objeto DOM que referenciado por `$code_editor` el engine de menu contextual tomara la descripcion del menu de su atributo `ctxmenu_controller` y creara el menu on the fly.