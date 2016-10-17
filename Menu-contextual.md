# Intro

Un menu contextual permite manipular al objeto sobre el cual se le esta haciendo click.
Hay varias libs que se usan en el proyecto y muchas de ellas ofrecen algun grado de "menu contextual" pero el problema radica justamente en la diversidad de menues ofrecidos por las libs.
Por ello se opto por usar una lib especifica, simple, que le de soporte al resto de la UI.

Los detalles pueden verse en el codigo `external/ctxmenu.js`

# Captura del evento

En nuestra implementacion, ante un click
 1. se busca el objeto clickeado "que este mas al frente" en el DOM. Esto es realizado por webkit directamente.
 2. al objeto del DOM se le pide el atributo `do_observation` si es que lo tiene.
 3. luego se busca al objeto DOM padre del primero objeto y se repite el paso anterior. Se continua hasta haber recorrido todos los objetos del DOM desde el objeto clickeado hasta el body de la ui.

De esta manera se construye una lista ordenada de objetos que soportan el atributo `do_observation`. Para cada uno de ellos se llama a su respectivo `do_observation` para transformar esta lista de elementos del DOM en una lista de `Observation`s. Luego se crea a partir de cada `Observation` una descripcion parcial del menu `subctxmenu`.

Es esta lista de objetos `subctxmenu``s que describen al menu contextual final 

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
Conceptualmente el objeto de la UI CodeView deberia decir que puede hacer describiendose a si mismo en funcion de la linea del codigo fuente deseada:
```js
CodeView.prototype.get_display_controller = function (line_number) {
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

Ahora supongamos que tenemos una referencia jquery al objeto DOM de nuestro visor de codigo al cual le queremos agreagar esta descripcion.
Lo que resta entonces es:

```js
var code_view_ui = /*...*/
var $code_view_el = $(/* .... */);
$code_view_el.data('do_objservation', function (ev, el) { 
        return {
              target: code_view_ui, 
              context: extract_line_number_from(ev)
              }; 
});
```

Hecho!
Ahora supongamos que el usuario hace click en una linea de codigo (un `div`) que esta dentro de otro `div` que representa al `code_view_el`:
 1. El elemento clickeado, el `div` de la linea de codigo, tiene un `do_observation`? -> No
 2. Su container, el `div` del `code_view_el`, tiene un `do_observation`? -> Si
    1. Efectuar la observacion ejecutando `do_observation(ev, el)` donde `ev` es el evento "click" y `el` es el `div` `code_view_el`.
    2. De la observacion se extrae el `target` (`code_view_ui`) y el `context` (`extract_line_number_from(ev)`) y se invoca a `get_display_controller` para construir el `subctxmenu`.
 3. El container del anterior `div`, tiene un `do_observation`? -> No
 4. [...] se continua asi hasta haber alcanzado el top de la pagina web.

Luego, con todos los `subctxmenu` creados se arma el menu contextual.
