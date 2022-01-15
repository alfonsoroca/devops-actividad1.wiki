

La clase PostHandler se encarga de añadir cadenas a un objeto de la clase ListadoPalabras y persistirlas en un fichero denominado "listado_palabras.dat".

Esta clase se encarga de manejar las peticiones realizadas al servidor mediante el verbo POST. La elección de este verbo obedece a que mediante esta clase se crean nuevos recursos en el servidor.

Previamente a la incorporación de las cadenas al objeto y realizar la persistencia, se eliminan todos los acentos de las palabras para su normalización.