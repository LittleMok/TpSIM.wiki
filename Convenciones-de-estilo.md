# Convenciones de trabajo
## Inspiradas en la guia de estilos de Python - PEP 8

### Espacios
* Utilizar cuatro espacios para indentar cada bloque de codigo
* **No** utilizar Tabs (Se puede configurar en el editor de codigo que utilizen)

***

### Lineas en blanco
* Rodear definiciones de funciones con dos lineas
* Separar secciones logicas del codigo con una linea

***

### Nombres de variables
* Utilizar nombres en español para mantener la consistencia a lo largo del proyecto
* Deben ser descriptivas del dato que contienen
* Deben estar compuestas unicamente de letras minusculas o numeros
* No incluir tipo de datos en el nombre, si se lo puede aclarar con un comentario
* Si esta compuesta de mas de una palabra, se separaran mediante guiones bajos `_`
      Ejemplo: `nombre_de_variable`

***
### Nombres de funciones
* Deben ser lo mas descriptivas posibles de la funcion que cumplen, a fin de minimizar los comentarios requeridos
* Utilizar _CamelCase_ para el nombrado de las mismas  
    Ejemplo: `def CalcularNumeroAleatorio()`

***

### Comentarios
* Recuerden comentar brevemente el comportamiento de las funciones, describiendo parametros admitidos y valor de retorno  
~~~
    ''' La funcion se encarga de <_Comportamiento_>
        Parametros <param_1> : <tipo_parametro_1> <descripcion_parametro_1>
                          .
                          .
                   <param_n> : <tipo_parametro_n> <descripcion_parametro_n>
        Retorna <tipo_retorno> : <descripcion_retorno>
    '''
~~~
* Consideren escribir un breve comentario explicando alguna linea que pueda no quedar clara a simple vista

***

