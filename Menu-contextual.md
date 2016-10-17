# Intro

Un menu contextual permite manipular al objeto sobre el cual se le esta haciendo click.
Hay varias libs que se usan en el proyecto y muchas de ellas ofrecen algun grado de "menu contextual" pero el problema radica justamente en la diversidad de menues ofrecidos por las libs.
Por ello se opto por usar una lib especifica, simple, que le de soporte al resto de la UI.

# Captura del evento

En nuestra implementacion, ante un click
 1. se busca el objeto clickeado "que este mas al frente" en el DOM. Esto es realizado por webkit directamente.
 2. al objeto del DOM se le pide el atributo `do_observation` si es que lo tiene.
 3. luego se busca al objeto DOM padre del primero objeto y se repite el paso anterior. Se continua hasta haber recorrido todos los objetos del DOM desde el objeto clickeado hasta el body de la ui.

De esta manera se construye una lista ordenada de objetos que soportan el atributo `do_observation`. Para cada uno de ellos se llama a su respectivo `do_observation` para transformar esta lista de elementos del DOM en una lista de `Observation`s. Luego se crea a partir de cada `Observation` una descripcion parcial del menu `subctxmenu`.

Es esta lista de objetos `subctxmenu`s que describen al menu contextual final 

## El objeto `do_observation`

Cada objeto del DOM que tenga el atributo `do_observation` no vacio debe contener una funcion que reciba 2 paramentros: el evento click y el objeto del DOM en cuestion. 
Este ultimo argumento es util cuando una misma funcion quiere ser usada como valor del atributo `do_observation` en varios objetos del DOM distintos: en ciertos casos la funcion puede querer actuar de forma distinta segun el objeto DOM clickeado.

La funcion `do_observation` debe retornar un objeto `Observation`

## El objeto `Observation`

Cada objeto `Observation` debe tener 2 atributos: `target` (tambien conocido como observable) y `context`.
El objeto `target` debe tener un metodo `get_display_controller` que recibira como parametro el `context`
y debera retornar la descripcion parcial de las acciones que el elemento clickeado puede realizar: `subctxmenu` 

## El objeto `subctxmenu`

El objeto `subctxmenu` consta de un **array** de objetos (dicts). Cada uno de estos dicts tendra la descripcion de un unico item en el menu contextual.
El formato completo de cada objeto puede encontrarse en la seccion Menu Objects en http://lab.jakiestfu.com/contextjs/

# Ejemplo

Digamos que queremos tener un menu simple para controlar las acciones que se pueden hacer sobre un thread usando el visor de codigo.
Supongamos que queremos ofrecer algunas opciones como poner un breakpoint en la linea clickeada o hacer que el thread corra hasta que alcanze la linea que fue clickeada.
Conceptualmente el objeto de la UI CodeView deberia decir que puede hacer describiendose a si misma:
```js
CodeView.prototype.get_display_controller = function () {
 return [{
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
   }];
};
```

Ahora supongamoes que tenemos una referencia jquery al objeto DOM de nuestro visor de codigo al cual le queremos agreagar esta descripcion.
Lo que resta entonces es agregarle al atributo

```js
var $code_editor = $(/* .... */);
$code_editor.data('do_objservation', function () { return {target: line_object, context: null }; });
```

Hecho! Ahora cuando se haga click derecho sobre el objeto DOM referenciado por `$code_editor` el engine de menu contextual tomara la descripcion del menu de su atributo `ctxmenu_controller` y creara el menu on the fly.