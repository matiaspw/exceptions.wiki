Existen muchas formas de clasificar los errores. Sea por tipo, componente, origen, etc. Pelo lo importante no es la clasificación sino en como ellas deberían ser manejadas dentro del código.

Podemos detectar que muchas veces, atrapamos excepciones para, luego, terminar realizando el mismo manejo. Aquí es donde podemos aplicar técnicas como wrappers para simplificar como debemos manejar esta excepciones generando un tipo común de excepción.

Una de las ventajas de este enfoque es simplificar tu código y bajar el acoplamiento, sobre todo cuando te encuentras trabajando con frameworks terceros. Permite tener control de la situación y disminuir el costo de realizar cambios a futuro. Y por otro lado diseñar tu api en base a tus necesidad sin tener que forzar una situación de adaptación con componentes externos.

En el siguiente link podrán encontrar un ejemplo [link](https://github.com/matiaspw/exceptions/tree/master/exception-wrapper).