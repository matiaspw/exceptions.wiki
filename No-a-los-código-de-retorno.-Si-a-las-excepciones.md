Muchas veces cuando desarrollamos un método de una clase, tomamos la decisión de retornar un estado como resultado. Este resultado debe ser evaluado por la clase que invoca teniendo que tomar la decisión de un comportamiento alternativo al flujo principal de ejecución.

Una práctica, es manejar estos estados como excepciones generadas a partir de una condición que, luego, deberá ser atrapada por la clase ejecutora para tomar la decisión de como continuar.

La ventaja de esta práctica es que la excepción genera un cambio en el flujo de ejecución y, si se desea ejecutar un comportamiento particular, debemos atraparla y decidir que hacer. En cambio, al retornar un estado dentro de la respuesta, la clase ejecutora debe saber que debe analizar el resultado para tomar una decisión. Hecho que puede ser "olvidado". De esta forma, el manejo de los escenarios alternativos son explícitos y forzados desde la clase que genera la excepción.

El ejemplo de esta práctica pueden encontrarlo [aquí](https://github.com/matiaspw/exceptions/tree/master/no-return-codes).
