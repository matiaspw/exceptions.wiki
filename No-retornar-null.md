Muchas veces somos generadores de excepciones por el código que realizamos. Retornar null como respuesta es uno de estos casos. 

Cuando retornamos null como respuesta de un método, estamos viéndonos obligados a manejar la situación ya que nuestro código es propenso a una referencia nula. En consecuencia, nuestro código empieza a verse con líneas que validan si el objeto es nulo o no. Algo como, if(objeto != null). 

Una opción es modelar el resultado vacío (conocido como el patrón null object). Este patrón tiene como fin darle una identidad a los casos donde podemos retonar un objeto null. Para citar un ejemplo, cuando vamos a obtener un producto, modelamos un producto inexistente, en vez, de retornar un null.

Les dejo el ejemplo en el repositorio. [link](https://github.com/matiaspw/exceptions/tree/master/null-return)