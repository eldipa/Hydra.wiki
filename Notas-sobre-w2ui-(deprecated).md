## Layout

 - Permite cambiar el look and feel. Tiene implementado 2 themes y soporta crear otros. **Como?**
   - https://github.com/vitmalina/w2ui/blob/master/dist/w2ui-dark.css
   - ver  file w2ui.less 
 - Hay un comentario sobre que solo se soporta layout anidados hasta 2 niveles. Mas niveles trae bugs. **Verificar.**
 - Hacer click en el borde que separa 2 layouts *no* ofrece la posibilidad minimizar/maximizar uno de los layout. Sin embargo: 

   > Right now, there is only way to do this is to attach to onRefresh event listener and add necessary onClick event with jQuery. I do have plans to add onClick for resizer in future.

 - El metodo `content` permite cargar un contenido arbitrario en uno de los paneles. 
   - Si el contenido es un objeto, se invoca su metodo `render`. La documentacion dice que la firma es `render(box)` pero se invoca sin el argumento (de hecho se asigna al objeto la property *box* (que es un *div*) y luego se le invoca *render*). Al parecer, si no habia un contenido anterior, ni siquiera se invoca ese metodo.
   - Si es otra cosa, su contenido se asigna a la property *html* de un *div*.
 - Al finalizar `content`, se invoca `refresh`. Si el objeto usado en `content` es un *objeto*, el metodo `refresh` invoca `render` por segunda vez. Por alguna razon se ejecuta esto luego de 1 milisegundo. **Verificar esto**
 - `refresh` llama dibuja las tabs. **Como interactuan con el contenido del panel?**
 - Puede que con los metodos `get` y `set` se pueda implementar un *swap* sin la necesidad de llamar a `content` (aunque igualmente `set` llama a `render` asi que deberia actualizarse todo correctamente)
 - el panel *main* esta siempre visible.
 - parece que hay un bug, al cambiar de tabs el contenido de una de ellas desaparece: http://w2ui.com/web/demos/#!layout/layout-8 **Verificar esto viendo mas sobre tabs**
 - parece ser que el metodo `render` del objeto *layout* hace un unlock de los paneles forzadamente sin restaurar su estado (locked/unlocked). **Verificar**


## Tabs

 - Segun la documentacion, no soporta overflow de tabs. Eso significa que si hay demasiadas pestañas, las ultimas no van a entrar cuando el ancho del container es fijo.
 - Parece que el contenido de cada tab hay que manejarlo a mano:

   > There is no content with the tab. So, in general, you need 2 divs, one for the tab strip and another one for content. You render w2tabs into first div and catch events that will render content into second div when tab is changed.
   >> Si es asi, los tabs pueden ser implementados con bootstrap directamente. La logica de mantener el contenido de cada tab habria que hacerlo en ambos.

