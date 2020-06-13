## Operacioens sobre grafos que involucran IDs ##

En general, la aplicación hace uso extensivo de identificadores únicos para
comunicar cliente con servidor. Así, grafos, aristas y nodos tienen sus propios
IDs en espacios de nombre distintos. Con tal de maximizar la eficiencia y evitar
redundancia en las operaciones, se utiliza la siguiente clase de algoritmos al
realizar operaciones sobre estos elementos de estructura. Así, simplifica
operaciones que de lo contrario involucrarían procedimientos con árboles de
menor rendimiento y mayor complejidad.

Este algoritmo toma como entrada un nodo o arista y como resultado produce el
ID del o los nodos en cuestión.

Procedimiento:

  - Se considera que cada nodo del grafo contiene un elemento de datos arbitrarios.
    Se aprovecha este hecho para almacenar aquí el verdadero elemento arbitrario y
    en su adición el índice del nodo. Además, cada arista tiene referencias a cada
    uno de los dos vértices que relaciona.

  - Si la entrada es una arista, se decide si se desea el ID del vértice inicial o
    del final. Se escoge este nodo como si fuese la entrada.

  - Para el nodo de entrada, se obtienen sus datos almacenados.

  - Se extrae el ID de los resultados del paso anterior.