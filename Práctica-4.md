# Enunciado

En la actividad 3 se implementó la siguiente operación:
* boolean estanRelacionadas(p1, p2)

El resultado será true si hay una cadena de relaciones que une a p1 y p2

Además de esto, se quieren implementar dos nuevas funcionalidades:

### double gradoRelaciones()

El resultado es un valor que dará el número medio correspondiente a la distancia del camino que une a cualquier par de actores, según una serie de relaciones (ver <http://en.wikipedia.org/wiki/Six_degrees_of_separation>)

### double  centralidad(Actor a)

// Post: El resultado es una medida de la centralidad de un actor, entendiéndola como intermediación o betweenness (<http://es.wikipedia.org/wiki/Centralidad#Intermediacion>, o <http://en.wikipedia.org/wiki/Centrality#Betweenness_centrality>).  
Esta medida se calcula como: 

	The betweenness of a vertex v in a graph G := (V, E) with V vertices is computed as follows:
	For each pair of vertices (s,t), compute the shortest paths between them.
	For each pair of vertices (s,t), determine the fraction of shortest paths that pass through the vertex in question (here, vertex v).
	Sum this fraction over all pairs of vertices (s,t).

El cálculo de esta medida es inviable si se quieren calcular todos los pares (s, t) en un grafo con cientos de miles de vértices (nodos) y, por ello, se deberá realizar una estimación con un número suficientemente grande de pares. De igual manera, si queremos calcular la medida para todos los vértices del grafo, tenemos dos posibilidades: 

* Coger un número grande de vértices y, para cada uno, calcular la medida de centralidad.
* Coger un número grande de pares de vértices (s, t) y, para cada camino entre s y t, calcular las apariciones de todos los vértices del camino s..t. De esta manera, el cálculo de cada camino (s, t) aportará información sobre varios vértices y permitirá probablemente disminuir el tiempo de cálculo respecto a la opción anterior.

### (Opcional) ArrayList<Actor> losDeMasCentralidad(int n)

// en la clase ListaActores Calcular los n actores/actrices con mayor centralidad del grafo de relaciones entre actores. Al mostrar los resultados se deberá indicar:

* Tamaño de los datos de entrada utilizados (en principio se usará el fichero con todos loa actores)
* Número de cálculos realizados (cuántos caminos o tests de centralidad para vértices).
* Tiempo de ejecución para las distintas pruebas.

## Pseudocodigo de clase

### Método gradoRelaciones()
    npruebas = 100;
    g0=40 //grado prueba anterior
    g1=100 //grado prueba actual
    
    while |g1-g0| > epsilon
    {
      g0=1
      g1=calcGrado(n Pruebas)
      npruebas = npruebas*2
    }

### Obtener n mejores
## Opción a. O(n.m)
    for i 1..n
        buscar el mejor
        borrarlo
## Opción b. O(n.m)
    Actor[] res -> n elementos
    para cada actor de la lista 
        insertar en "res" ordenadamente
## Opción c. O(n.log m+n)
    Ordenar la lista
    Coger los n primeros
## Opción d. O(m.log n)
    res = ArbolBinarioBusqueda(treeMap)
    Para cada actor
        Si ranking(actor)>min(res) //logarítmico
            borrarMin() //logarítmico
            añadir(actor) //logarítmico
Donde m = nº de actores. n = mejores.
         
[practica 4](https://egela1516.ehu.eus/pluginfile.php/167406/mod_resource/content/4/enunciado-fase4.pdf)