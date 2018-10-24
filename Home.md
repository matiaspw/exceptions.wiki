## ¿Qué es una excepción?

Googleando un poco y leyendo bibliografía sobre programación orientada a objetos, podemos encontrar múltiples definiciones de lo que es una excepción. Desde mi opinión, la podemos definir como: 


_“Evento que ocurre durante la ejecución de un programa y que interrumpe el flujo normal de ejecución.”_


De esta definición rescatamos algunos conceptos importantes:

**evento**. 
Son un suceso imprevisto por fuera de lo que debía suceder.

**ejecución**.
Las excepciones se generan en tiempo de ejecución. Por ende, manejarlas es importante para evitar la caída del software.

**interrupción**.
"Impedir que continúe lo que estaba sucediendo". O sea, el código en ejecución no continua como nuestro algoritmo lo define.

**flujo normal**.
Las excepciones interrumpen el flujo normal. No son parte de la funcionalidad normal.



## Manejo de Excepciones (Exception Handling)
Ahora bien, que hacemos con la excepciones? Aquí es donde empezamos a escuchar el término "manejo de excepciones".

El manejo de excepciones es una técnica para controlar los errores ocasionados durante la ejecución. Esta capacidad de control, nos permite tomar decisiones. Y cuando hablamos de "tomar decisiones", nos referimos a ejecutar código particular ante la aparición de una excepción.

## Buenas Prácticas
Existe varias prácticas que debemos tener presentes cuando utilizamos o generamos excepciones con el fin de escribir un código simple, fácil y entendible. 

A continuación les comparto algunas que considero las más importantes. Junto a cada una de ellas, en el repositorio, tienen un ejemplo de código para comprender el concepto.

### No a los código de retorno. Si a las excepciones
Muchas veces cuando desarrollamos un método de una clase, tomamos la decisión de retornar un estado como resultado. Este resultado debe ser evaluado por la clase que invoca teniendo que tomar la decisión de un comportamiento alternativo al flujo principal de ejecución.

Una práctica, es manejar estos estados como excepciones generadas a partir de una condición que, luego, deberá ser atrapada por la clase ejecutora para tomar la decisión de como continuar.

La ventaja de esta práctica es que la excepción genera un cambio en el flujo de ejecución y, si se desea ejecutar un comportamiento particular, debemos atraparla y decidir que hacer. En cambio, al retornar un estado dentro de la respuesta, la clase ejecutora debe saber que debe analizar el resultado para tomar una decisión. Hecho que puede ser "olvidado". De esta forma, el manejo de los escenarios alternativos son explícitos y forzados desde la clase que genera la excepción.

El ejemplo de esta práctica pueden encontrarlo [aquí](https://github.com/matiaspw/exceptions/tree/master/no-return-codes).

### Contexto de Ejecución
Una aplicación puede generar múltiples excepciones pero, muchas veces, no tienen la información suficiente para comprender por qué sucedieron. 

Un enfoque es sumar información de contexto que nos permita entender bajo que circunstancias sucedió dicha excepción como puede ser, por ejemplo, los parámetros que fueron recibidos en el método al momento de ejecutarse su algoritmo.

En en ejemplo, se crea una clase de excepción personalizada donde se agregar la información de contexto de una forma simple. De esta forma, al almacenar la excepción generada, existirá información adicional que nos permita entender que sucedió y solucionar el problema de raíz.

Pueden encontrar el ejemplo en el siguiente [link](https://github.com/matiaspw/exceptions/blob/master/exception-context/ExceptionContextExample.cs).

### Excepciones en términos de ejecutor
Existen muchas formas de clasificar los errores. Sea por tipo, componente, origen, etc. Pelo lo importante no es la clasificación sino en como ellas deberían ser manejadas dentro del código.

Podemos detectar que muchas veces, atrapamos excepciones para, luego, terminar realizando el mismo manejo. Aquí es donde podemos aplicar técnicas como wrappers para simplificar como debemos manejar esta excepciones generando un tipo común de excepción.

Una de las ventajas de este enfoque es simplificar tu código y bajar el acoplamiento, sobre todo cuando te encuentras trabajando con frameworks terceros. Permite tener control de la situación y disminuir el costo de realizar cambios a futuro. Y por otro lado diseñar tu api en base a tus necesidad sin tener que forzar una situación de adaptación con componentes externos.

En el siguiente link podrán encontrar un ejemplo [link](https://github.com/matiaspw/exceptions/tree/master/exception-wrapper).

### No retornar null
Muchas veces somos generadores de excepciones por el código que realizamos. Retornar null como respuesta es uno de estos casos. 

Cuando retornamos null como respuesta de un método, estamos viéndonos obligados a manejar la situación ya que nuestro código es propenso a una referencia nula. En consecuencia, nuestro código empieza a verse con líneas que validan si el objeto es nulo o no. Algo como, if(objeto != null). 

Una opción es modelar el resultado vacío (conocido como el patrón null object). Este patrón tiene como fin darle una identidad a los casos donde podemos retonar un objeto null. Para citar un ejemplo, cuando vamos a obtener un producto, modelamos un producto inexistente, en vez, de retornar un null.

Les dejo el ejemplo en el repositorio. [link](https://github.com/matiaspw/exceptions/tree/master/null-return)


### Las excepciones se diseñan
Cuando hablamos de programación orientada a objetos, también, hablamos del diseño de los objetos que componente nuestro problema de dominio. Pensamos en las clases que representan una venta en un sistema de ventas o un producto en un sistema de stock. Pero, olvidamos pensar y diseñar las excepciones que son parte de este dominio.

Cuando diseñamos excepciones, deben ser pensadas desde el enfoque del domino del cual son parte y así como las clases, ellas también son objetos sobre los cuales pueden aplicarse principios de POO y SOLID.

Les dejo el [link](https://github.com/matiaspw/exceptions/tree/master/custom-exceptions) del repositorio con un ejemplo de diseño de excepciones. 


### Atrapalas sólo si es necesario
Cuando vamos escribiendo código y lo debugueamos, suelen aparecer excepciones. Entonces, decimos agreguemos un try catch y manejemos el error. Caemos en esta situación en reiteradas ocasiones y, rara vez, nos detenemos a pensar si realmente debemos agregar ese try catch.

Debemos capturar excepciones si vamos a realizar la ejecución de un algoritmo particular ante su aparición. Caso contrario, debemos dejar que la excepción "suba" hasta que sea manejada por un objeto determinado que vaya a procesar la excepción. 

Si tienes dudas en que hacer con la excepción, lo mejor que podes hacer es dejar que siga su camino en el código. Alguien, realmente, sabré qué hacer con ella.





