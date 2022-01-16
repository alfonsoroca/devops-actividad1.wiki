Esta aplicación levanta un servidor que realiza las funciones requeridas en la actividad a través de diferentes endpoints.

Además de los enpoints, existe un objeto ListadoPalabras que se encarga del almacenamiento y funcionalidad de todas las operaciones relacionadas con las cadenas.

Cada uno de los distintos endpoints se encuentran configurados en una clase diferente.

[Clase PostHandler] (https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-PostHandler)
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
La operativa relacionada con las cadenas se encuentra codificada en [ListadoPalabras](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-ListadoPalabra)