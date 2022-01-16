Esta aplicación levanta un servidor que escucha a través del puerto 12345 realizando las funciones requeridas en la actividad a través de diferentes endpoints.

El servidor se levanta a través de la clase Server que crea los distintos endpoints que configuran la funcionalidad de la aplicación a través de los métodos de la clase ListadoPalabras que se encarga de la realizar todas las operaciones relacionadas con las cadenas.

Cada uno de los distintos endpoints se encuentran configurados en una clase diferente.

Clase Server
---
Las características e inicialización del servidor se realiza a través de la clase [Server](https://github.com/alfonsoroca/devops-actividad1/wiki/Server)

Clase PostHandler
---
El almacenamiento y persistencia en fichero se realiza a través de la clase [PostHandler](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-PostHandler)

Clase GetHandler
---
La búsqueda de cadenas se realiza a través de la clase [GetHandler](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-GetHandler)

Clase ListHandler
---
Si se quiere obtener todo el contenido del fichero se utiliza la clase [ListHandler](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-ListHandler)

Clase DeleteHandler
---
El vaciado del contenido del fichero se realiza mediante la clase [DeleteHandler](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-DeleteHandler)

Clase ListadoPalabras
---
La operativa relacionada con las cadenas se encuentra codificada en [ListadoPalabras](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-ListadoPalabras)