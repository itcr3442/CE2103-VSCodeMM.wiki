## Grafos ##

Se utilizan grafos basados en listas enlazadas (descritas abajo) como principal
elemento de la implementación de la solución.

  - **Dónde**: Toda la solución.

  - **Cómo, para qué**: La justificación es que la especificación del trabajo solicita explícitamente
    el uso de grafos. Además, son la estructura más naturalmente adaptada al problema en cuestión.
    Los grafos implementados constan de un conjunto de vértices y aristas. Los vértices pueden
    contener datos arbitrarios elegidos por el usuario. Las aristas relacionan vértices, y no pueden
    duplicarse. Las aristas tienen un peso que es un número entero no negativo.


## Árboles AVL

Se implementan árboles AVL como mapas llave-valor.

  - **Dónde**: Los mapas de IDs (clase IDMap en la solución) es la principal
    aplicación de árboles AVL, donde se utilizan para implementar estos mismos.

  - **Cómo, para qué**: Se implementan como una modificación de árboles binarios
    de búsqueda, agregando condición de balanceo y respectivas operaciones tras
    añadir y eliminar. La razón por la que se utilizan es maximizar la eficiencia
    en operaciones relacionadas a la manipulación de identificadores numéricos.


## Lista enlazada simple, doblemente terminada

Se implementaron listas enlazadas simples con doble terminación (tanto al
principio como al final de la lista). Se hace uso de estas listas en varios
contextos dentro de la implementación:

  - **Dónde**: Las listas de adyacencia con que se implementan los grafos
    nacen a partir de listas enlazadas.

    **Cómo, para qué**: La definición de una lista de adyacencia requiere
    de listas enlazadas. Así, un grafo se presenta como una lista enlazada
    de vértices, cada uno de los cuales tiene una lista enlazada de aristas,
    que en este caso se entienden como referencias a otros vértices.

  - **Dónde**: Algoritmo de Dijkstra.

    **Cómo, para qué**: El algoritmo de Dijkstra requiere mantener cuenta
    de cuáles nodos han sido visitados y cuáles no. Se utiliza una lista
    enlazada para esto. Al mismo tiempo, cumple el propósito de hallar en
    cada iteración el nodo con la menor distancia mínima actual.