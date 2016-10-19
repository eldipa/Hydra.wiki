## Ejemplos

Para ver los ejemplos de los distintos objetos que hay en la UI hay que modificar al main.js descomentando la linea layout_examples.init_short_examples() y comentando el resto del codigo.
Es grotesco pero es una manera simple de ver los ejemplos en la practica.

Al cargar la ui se mostrara un ejemplo a la vez. Haciendo click derecho se puede elegir de ver el ejemplo siguiente o el anterior.

## Panel, render y unlink

Para poder dibujar algo en la pantalla hay que modificar el DOM. Si bien es facil hacer algo, se vuelve bastante complejo a medida que hay mas cosas por dibujar.

Para simplificar se implemento la abstraccion de _Panel_.
Hay dos caminos igualmente validos: instanciar un objeto _Panel_ y modificarlo o heredar de _Panel_ e instanciar los objetos custom.
De cualquiera de las dos maneras hay que implementar dos metodos: _render_ y _unlink_.

El metodo _render_ tiene por objetivo dibujar algo en la pantalla. Va a ser llamado **multiples** veces por lo que hay que codearlo acorde.

Un buen pattern es crear un objeto HTML **fuera** del DOM y dibujar alli todo lo necesario. En el metodo _render_ se toma este objeto y se  lo attacha al DOM solo si no esta ya attachado. 

```javascript
var un_panel = new Panel();

un_panel.$container = $('<div></div>'); // el objeto 'fuera' del DOM
un_panel.$out_of_dom = un_panel.$container; 

un_panel.render = function () {
  if (this.$out_of_dom) {
     this.$out_of_dom.appendTo(this.box);
     this.$out_of_dom = null;
  }
};
```
En todo momento, _$container_ tiene una referencia al objeto HTML. _$out_of_dom_ mantiene una referencia solo si esta "fuera del dom". Mantener una referencia intacta (_$container_) servira en el _unlink_.

Este pattern tiene la  ventaja de que al DOM se lo modifica solo una vez, via un attach. Si por ejemplo, el dibujado requiriera varias modificaciones a los objetos HTML, hacerlos sobre objetos fuera del DOM lo hace mas eficiente (el browser no tiene que hacer un update).
El otro detalle es el uso de _appendTo_. El atributo _box_ es un objeto HTML que esta en el DOM,  hacerle un _appendTo_ hace que todo lo que esta "fuera del dom" deje de estarlo.

Finalmente una nota: cualquier modificacion realizada al atributo _box_ debe ser revertida en el metodo _unlink_. El objeto HTML guardado en el _box_ NO le pertenece al panel sino al padre de este. Dado que los paneles pueden moverse de un padre a otro, dejar "sucio" el _box_ puede traer varios bugs.

Veamos el metodo _unlink_
```javascript
un_panel.unlink = function () {
  if (!this.$out_of_dom) {
     this.$out_of_dom = this.$container.detach();
  }
};
```
Dado que en el _render_ "ensuciamos" el _box_ al attacharle cosas, en el _unlink_ tenemos que limpiarlo.
Aqui es donde se hace util la referencia _$container_.

El uso de _appendTo_ y _detach_ no es casual. Lo objetos HTML creados (_$container_) pueden tener data  asociada o eventos. Hacer un _remove_ destruiria todo y habria que reconstruirlo. Un _detach_ solo lo saca del DOM sin borrar nada, lo que lo hace mas rapido.
Otras optimizaciones aplican, si el objeto a ser attachado en el DOM no lo esta, el _appendTo_ es lo attacha simplemente linkeandolo. Pero si ya estaba, _jquery_ tal vez hace copias del objeto! 

Como se puede ver, _unlink_ debe estar pensado para se llamado **multiples** veces tambien.