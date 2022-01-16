La clase DeleteHandler se encarga de vaciar el objeto de la clase ListadoPalabras y persistirlo en un fichero denominado listado_palabras.dat".

Esta clase se encarga de manejar las peticiones realizadas al servidor mediante el verbo DELETE. La elección de este verbo obedece a que mediante esta clase se eliminan recursos en el servidor.

La funcionalidad de esta clase se encuentra en el método [.clear()](https://github.com/alfonsoroca/devops-actividad1/wiki/Clase-ListadoPalabras#m%C3%A9todo-clear) de la clase ListadoPalabras.

```java
private static class DeleteHandler implements HttpHandler {

		ListadoPalabras lp;
		File fichero;

		public DeleteHandler(ListadoPalabras lp, File fichero) {
			this.lp = lp;
			this.fichero = fichero;
		}

		@Override
		public void handle(HttpExchange t) throws IOException {

			String requestMethod = t.getRequestMethod();

			if (requestMethod.equalsIgnoreCase("DELETE")) {

				lp.clear();

				try (FileOutputStream fos = new FileOutputStream(fichero);
						ObjectOutputStream oos = new ObjectOutputStream(fos);) {

					oos.writeObject(lp);
					System.out.println("Fichero vacidado y guardado");

				} catch (Exception e) {
					e.printStackTrace();
				}

				String response = "Contenido del fichero eliminado";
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
![DELETE/vaiar](https://github.com/alfonsoroca/devops-actividad1/blob/185c73db1da621f089aee9654339198017f3ecfd/HttpServer/images/vaciar-delete.png)
