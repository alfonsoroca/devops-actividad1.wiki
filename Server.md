La clase Server recoge las características del servidor así como los diferentes endpoints que implementan las funcionalidades requeridas para la actividad a través de los distintos métodos de la clase ListadoPalabras.

Cuando el servidor se inicializa se crea un objeto ListadoPalabras al que se le vuelca el contenido del fichero "listado_palabras.dat" en el caso de que este fichero exista.

```java
public class Server {
	public static void main(String[] args) throws IOException {

		// Persistencia y carga de datos
		ListadoPalabras lp = new ListadoPalabras();
		File fichero = new File("listado_palabras.dat");

		if (fichero.exists()) {

			try (FileInputStream fis = new FileInputStream(fichero);
					ObjectInputStream ois = new ObjectInputStream(fis)) {

				lp = (ListadoPalabras) ois.readObject();

				System.out.println("Importación correcta de datos.....");

			} catch (Exception e) {
				e.printStackTrace();
			}
		}

		int port = 12345;
		HttpServer server = HttpServer.create(new InetSocketAddress(port), 0);
		System.out.println("Server started at " + port);

		server.createContext("/almacena", new PostHandler(lp, fichero));
		server.createContext("/consulta", new GetHandler(lp));
		server.createContext("/vaciar", new DeleteHandler(lp, fichero));
		server.createContext("/listado", new ListHandler(lp));
		server.setExecutor(null);
		server.start();
	}
```