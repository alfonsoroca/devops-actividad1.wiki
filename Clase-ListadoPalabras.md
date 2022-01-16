La clase ListadoPalabras es un ArrayList que contiene los métodos que dotan de la funcionalidad al servidor para realizar las diferentes operaciones con las cadenas.

Método addString(String s)
---
Método que añade la cadena que se le pasa como argumento a ListadoPalabras.
Recibe como párametro la cadena a añadir a ListadoPalabras.
```java
	public void addString(String s) {
		lp.add(s);
	}
```

Método searchString(String s)
---
Método que cuenta el número de veces que existe la cadena que se le pasa como argumento dentro de ListadoPalabras. Recibe como párametro la cadena a buscar dentro de ListadoPalabras y devuelve el número de veces que la cadena pasada como argumento se encuentra contenida en ListadoPalabras.
```java
	public int searchString(String s) {
		int numCoincidencias = 0;
		for (String p : lp) {			
			if (p.toLowerCase().contains(s.toLowerCase())) {
				numCoincidencias++;
			}
		}
		return numCoincidencias;
	}
```
Método clear()
---
Método que elimina todo el contenido de ListadoPalabras.
```java
	public void clear() {
		lp.clear();
	}
```

Método list()
---
Método que devuelve todo el contenido de ListadoPalabras.
```java
	public String list() {
		for (String p : lp) {
			System.out.println("->" + p);
		}
		return lp.toString();
	}
```