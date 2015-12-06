## Console ui

NW, al igual que cualquier otro browser, tiene un objeto global `console` para logguear strings en la consola del proceso NW asi como tambien en la consola del DevTools.

Usando la lib [notifyjs](https://notifyjs.com/) se sobrecargaron alguno de los metodos del objeto `console` para que ademas pudieran escribirse los mensajes en la misma pantalla de la ui sin la necesidad de abrir las DevTools.

Los metodos sobrecargados son:
 - `console.debug`: para mensajes de debuggeo y desarrollo. No deberian aparecer en la version final del proyecto.
 - `console.log`: un alias para `console.debug`.
 - `console.info`: para mensajes de notificacion.
 - `console.warn`: para warnings y errores en general.
 - `console.error`: para errores mas severos.

