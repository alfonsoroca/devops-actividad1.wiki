La clase GetHandler se encarga de de devolver el resultado de las coincidencias entre la cadena introducida en la query y las cadenas existentes en el objeto de la clase ListadoPalabras.

Esta clase se encarga de manejar las peticiones realizadas al servidor mediante el verbo GET. La elección de este verbo obedece a que mediante esta clase se accede a recursos en el servidor.

Previamente a la búsqueda de la cadena en el objeto de la clase ListadoPalabras se eliminan todos los acentos de las palabras para su normalización.
