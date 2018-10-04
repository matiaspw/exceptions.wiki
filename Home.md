## ¿Qué es una excepción?

Googleando un poco y leyendo bibliografía vinculada a la programación orientada a objetos, podemos encontrar múltiples definiciones de lo que es una excepción. Desde mi opinión, podemos definir una excepción a través de la siguiente frase:


_“Evento que ocurre durante la ejecución de un programa y que interrumpe el flujo normal de ejecución.”_


De esta definición rescatamos algunos conceptos importantes:

**evento**. 
Son un suceso imprevisto por fuera de lo que pensamos que debía suceder

**ejecución**.
Las excepciones se generar en tiempo de ejecución. Por ende, manejarlas es importante para brindar una experiencia de usuario adecuada.

**interrupción**.
"Impedir que continúe lo que estaba sucediendo". O sea, el código en ejecución no continua como nuestro algoritmo lo define.

**flujo normal**.
Las excepciones interrumpen el flujo normal. No son parte de la funcionalidad principal.



## Manejo de Excepciones (Exception Handling)
Ahora bien, que hacemos con la excepciones? Aquí es donde empezamos a escuchar el término "manejo de excepciones".

El manejo de excepciones es una técnica para controlar los errores ocasionados durante la ejecución. Esta capacidad de control, nos permite tomar decisiones. Y cuando hablamos de "tomar decisiones", nos referimos a ejecutar código particular ante la aparición de una excepción.

## Buenas Prácticas
Existe varias prácticas que debemos tener presentes cuando utilizamos o generamos excepciones con el fin de escribir un código simple, fácil y entendible. 

A continuación les comparto algunas que considero las más importantes. Junto a cada una de ellas, en el repositorio, tienen un ejemplo para comprender el concepto con un poco de código.

[No a los código de retorno. Si a las excepciones](https://github.com/matiaspw/exceptions/wiki/No-a-los-c%C3%B3digo-de-retorno.-Si-a-las-excepciones)

[Contexto de Ejecución](https://github.com/matiaspw/exceptions/wiki/Contexto-de-ejecuci%C3%B3n)

[Excepciones en términos de ejecutor](https://github.com/matiaspw/exceptions/wiki/Excepciones-en-t%C3%A9rminos-del-ejecutor)

[No retornar null](https://github.com/matiaspw/exceptions/wiki/No-retornar-null)

[Las excepciones se diseñan](https://github.com/matiaspw/exceptions/wiki/Las-excepciones-se-dise%C3%B1an)

[Atrapalas sólo si es necesario](https://github.com/matiaspw/exceptions/wiki/Atrapalas-s%C3%B3lo-si-es-necesario)




