La clase GetHandler se encarga de devolver el resultado de las coincidencias entre la cadena introducida en la query y las cadenas existentes en el objeto de la clase ListadoPalabras.

Esta clase se encarga de manejar las peticiones realizadas al servidor mediante el verbo GET. La elección de este verbo obedece a que mediante esta clase se accede a recursos en el servidor.

Previamente a la búsqueda de la cadena en el objeto de la clase ListadoPalabras se eliminan todos los acentos de la cadena a buscar para su normalización.

La funcionalidad de esta clase se encuentra en el método [.searchString(String s)](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-ListadoPalabras#m%C3%A9todo-searchstringstring-s) de la clase ListadoPalabras.
```java
private static class GetHandler implements HttpHandler {

		ListadoPalabras lp;

		public GetHandler(ListadoPalabras lp) {
			this.lp = lp;
		}

		@Override
		public void handle(HttpExchange t) throws IOException {

			String requestMethod = t.getRequestMethod();

			if (requestMethod.equalsIgnoreCase("GET")) {

				// Eliminamos los posibles acentos de las cadenas
				String result = Normalizer.normalize(t.getRequestURI().getQuery(), Normalizer.Form.NFD);
				result = result.replaceAll("[\\p{InCombiningDiacriticalMarks}]", "");
				
				String response = "Veces que la cadena se encuentra en el fichero: "
						+ String.valueOf(lp.searchString(result));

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
![GET/consulta](https://github.com/alfonsoroca/devops-actividad1/blob/185c73db1da621f089aee9654339198017f3ecfd/HttpServer/images/consulta-get.png)