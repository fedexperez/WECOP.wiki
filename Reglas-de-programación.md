# Reglas de programación de WECOP

 Dentro de este proyecto en Laravel se consideran las siguientes reglas esenciales:


## Reglas para modelos
 - Todos los modelos deben de tener sets y gets para sus atributos.
 - No deje declarado cosas que no se están usando en los modelos.
 - Cada modelo creado o modificado debe de tener documentado su autor.
 - Las validaciones son hechas solamente en los modelos.

## Reglas para controladores
 - Nunca deje un echo en un controlador.
 - Si se quiere mandar datos a la vista, estos datos se deben de mandar dentro de un arreglo.
 - No deje declarado cosas que no se están usando en los controladores.
 - Cada controlador creado o modificado debe de tener documentado su autor.


## Reglas para vistas
 - Todas las vistas deben ser Blade.
 - Nunca abra y cierre php dentro de las vistas.

## Reglas para rutas
 - Toda ruta debe estar asociada a un controlador.
 - Las rutas asociadas a un solo controlador deben de estar agrupadas.