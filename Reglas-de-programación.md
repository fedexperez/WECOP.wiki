# Reglas de programación de WECOP

 Dentro de este proyecto en Laravel se consideran las siguientes reglas esenciales:


## Reglas para modelos
 - Todos los modelos deben de tener sets y gets para sus atributos.
 - No deje declarado cosas que no se están usando en los modelos.
 - Cada modelo creado o modificado debe de tener documentado su autor.
 - Las validaciones son hechas solamente en los modelos.

## Reglas para controladores
 - La clasificación y división de funciones u objetos es necesaria. Por ejemplo: **un controlador para una reseña (ReviewController), para una dirección (AddressController), etc...**
 - Nunca deje un echo en un controlador.
 - Si se quiere mandar datos a la vista, estos datos se deben de mandar dentro de un arreglo.
 - No deje declarado cosas que no se están usando en los controladores.
 - Cada controlador creado o modificado debe de tener documentado su autor.
 - Se necesita especificar su dominio, para esto se debe de poner: namespace **App\Http\Controllers**
 - En cada método **save** debe haber una sección para validar los campos que invoca dicha función.


## Reglas para vistas
 - Todas las vistas deben ser Blade.
 - Nunca abra y cierre php dentro de las vistas.

## Reglas para rutas
 - Toda ruta debe estar asociada a un controlador.
 - Las rutas asociadas a un solo controlador deben de estar agrupadas.
 - Cada ruta debe de tener un nombre asociado para escalabilidad.

## Base de datos
 - Para cada base de datos se deben de crear las migraciones correspondientees al igual que la semilla de datos para realizar las pruebas.
 - La migraciones de laravel se deberían de usar para tener registro de los cambios en la base de datos.