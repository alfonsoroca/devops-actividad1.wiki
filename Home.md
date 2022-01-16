Esta aplicación levanta un servidor que realiza las funciones requeridas en la actividad a través de diferentes endpoints.

Cada uno de los distintos endpoints se encuentran configurados en una clase diferente.

### Clase Posthandler
----
El almacenamiento y persistencia en fichero se realiza a través de la clase [PostHandler](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-PostHandler)
- Búsqueda de cadenas.- Para ello utiliza la clase [GetHandler](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-GetHandler)
- Listado de cadenas almacenadas.- Para ello utiliza la clase [ListHandler](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-ListHandler)
- Vaciado del objeto ListadoPalabras.- Para ello utiliza la clase [DeleteHandler](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-DeleteHandler)

