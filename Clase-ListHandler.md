La clase ListHandler se encarga de devolver el contenido del objeto de la clase ListadoPalabras.

Esta clase se encarga de manejar las peticiones realizadas al servidor mediante el verbo GET. La elección de este verbo obedece a que mediante esta clase se accede a recursos en el servidor.

La funcionalidad de esta clase se encuentra en el método [.list()](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-ListadoPalabras#m%C3%A9todo-list) de la clase ListadoPalabras.
```java
private static class ListHandler implements HttpHandler {

		ListadoPalabras lp;

		public ListHandler(ListadoPalabras lp) {
			this.lp = lp;
		}

		@Override
		public void handle(HttpExchange t) throws IOException {

			String requestMethod = t.getRequestMethod();

			if (requestMethod.equalsIgnoreCase("GET")) {

				String response = "Contenido del fichero: " + lp.list();
				t.sendResponseHeaders(200, response.length());
				OutputStream os = t.getResponseBody();
				os.write(response.getBytes());
				os.close();

			} else {

				String response = "<h1>501 Not Implemented</h1>Method not implemented";
				t.sendResponseHeaders(501, response.length());
				OutputStream os = t.getResponseBody();
				os.write(response.getBytes());
				os.close();
			}
		}
	}
```
Ejemplo:
![GET/listado](https://github.com/alfonsoroca/devops-actividad1/blob/185c73db1da621f089aee9654339198017f3ecfd/HttpServer/images/listado-get.png)