

La clase PostHandler se encarga de añadir cadenas a un objeto de la clase ListadoPalabras y persistirlas en un fichero denominado "listado_palabras.dat".

Esta clase se encarga de manejar las peticiones realizadas al servidor mediante el verbo POST. La elección de este verbo obedece a que mediante esta clase se crean nuevos recursos en el servidor.

Previamente a la incorporación de las cadenas al objeto y realizar la persistencia, se eliminan todos los acentos de las palabras para su normalización.

La funcionalidad de esta clase se encuentra en el método [.addString(String s)](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-ListadoPalabras#m%C3%A9todo-addstringstring-s) de la clase ListadoPalabras.

```java
private static class PostHandler implements HttpHandler {

		ListadoPalabras lp;
		File fichero;

		public PostHandler(ListadoPalabras lp, File fichero) {
			this.lp = lp;
			this.fichero = fichero;
		}

		@Override
		public void handle(HttpExchange t) throws IOException {

			String requestMethod = t.getRequestMethod();

			if (requestMethod.equalsIgnoreCase("POST")) {

				// Eliminamos los posibles acentos de las cadenas antes de añadirlos al fichero
				String result = Normalizer.normalize(t.getRequestURI().getQuery(), Normalizer.Form.NFD);
				result = result.replaceAll("[\\p{InCombiningDiacriticalMarks}]", "");

				lp.addString(result);

				try (FileOutputStream fos = new FileOutputStream(fichero);
						ObjectOutputStream oos = new ObjectOutputStream(fos);) {

					oos.writeObject(lp);
					System.out.println("Cadena añadida y fichero guardado");

				} catch (Exception e) {
					e.printStackTrace();
				}

				String response = "Cadena agregada al fichero";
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
![POST/almacena](https://github.com/alfonsoroca/devops-actividad1/blob/185c73db1da621f089aee9654339198017f3ecfd/HttpServer/images/almacena-post.png)
