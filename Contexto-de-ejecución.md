Una aplicación puede generar múltiples excepciones pero, muchas veces, no tienen la información suficiente para comprender por qué sucedieron. 

Un enfoque es sumar información de contexto que nos permita entender bajo que circunstancias sucedió dicha excepción como puede ser, por ejemplo, los parámetros que fueron recibidos en el método al momento de ejecutarse su algoritmo.

En en ejemplo, se crea una clase de excepción personalizada donde se agregar la información de contexto de una forma simple. De esta forma, al almacenar la excepción generada, existirá información adicional que nos permita entender que sucedió y solucionar el problema de raíz.


Pueden encontrar el ejemplo en el siguiente [link](https://github.com/matiaspw/exceptions/blob/master/exception-context/ExceptionContextExample.cs).

