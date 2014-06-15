 - Permite cambiar el look and feel. Tiene implementado 2 themes y soporta crear otros. **Como?**
   - https://github.com/vitmalina/w2ui/blob/master/dist/w2ui-dark.css
 - Hay un comentario sobre que solo se soporta layout anidados hasta 2 niveles. Mas niveles trae bugs. **Verificar.**
 - Hacer click en el borde que separa 2 layouts *no* ofrece la posibilidad minimizar/maximizar uno de los layout. Sin embargo: 

   > Right now, there is only way to do this is to attach to onRefresh event listener and add necessary onClick event with jQuery. I do have plans to add onClick for resizer in future.

 - El metodo `content` permite cargar un contenido arbitrario en uno de los paneles. 
   - Si el contenido es un objeto, se invoca su metodo `render`. La documentacion dice que la firma es `render(box)` pero se invoca sin el argumento (de hecho se asigna al objeto la property *box* (que es un *div*) y luego se le invoca *render*). Al parecer, si no habia un contenido anterior, ni siquiera se invoca ese metodo.
   - Si es otra cosa, su contenido se asigna a la property *html* de un *div*.
 - Al finalizar `content`, se invoca `refresh`. Si el objeto usado en `content` es un *objeto*, el metodo `refresh` invoca `render` por segunda vez. Por alguna razon se ejecuta esto luego de 1 segundo. **Verificar esto**
 - `refresh` llama dibuja las tabs. **Como interactuan con el contenido del panel?**
