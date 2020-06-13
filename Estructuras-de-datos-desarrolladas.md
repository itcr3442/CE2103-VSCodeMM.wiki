## Hash tables ##

Se utilizan tablas hash como mapas llave-valor. La función de hash elegida es
[murmur3](https://www.sderosiaux.com/articles/2017/08/26/the-murmur3-hash-function--hashtables-bloom-filters-hyperloglog/),
por sus ampliamente reconocidas características, aptas a la búsqueda indexada.

  - **Dónde**: Se les da varios usos a lo largo del proyecto. Se utilizan en el
	recolector de basura para relacionar rápidamente IDs con cuentas de
	referencias y sus reservaciones de memoria. El servidor los utiliza para
	mantener una relación entre _file descriptors_ abiertos y objetos de
	sesión, lo cual se utiliza para soportar múltiples clientes simultáneos.
	También se utilizan para mantener cuenta de la longitud y dirección base de
	cada ID asignado a un cliente, así como, por lo mismo, impedir que un
	cliente accede a IDs que no le han sido asignados.

  - **Cómo, para qué**: Se utiliza un cálculo de relación entre cantidad de
	_buckets_ y cantidad de elementos almacenados en la tabla como una
	estimación de la frecuencia de colisiones, para así incrementar el tamaño
	de la tabla y realizar rehashing al traspasar cierto límite. El tamaño de
	la tabla se incrementa en potencias de dos. El uso de hash tables otorga
	fácil escalabilidad sin pérdida de rendimiento a operaciones críticas y
	frecuentes dentro de la biblioteca, la mayoría de las cuales consideran el
	conjunto de objetos administrados por el recolector de basura.


## Árboles AVL

Se involucran árboles AVL, tratados como mapas llave-valor.

  - **Dónde**: Plantilla `ce2103::avl_tree<K, V>`. Se aplican como _buckets_ en
    las hash tables mencionadas anteriormente.

  - **Cómo, para qué**: Se implementan como una modificación de árboles binarios
    de búsqueda, agregando condición de balanceo y respectivas operaciones tras
    añadir y eliminar. La razón por la que se utilizan como _buckets_ en vez de
	listas enlazadas es la de amortiguar la penalización en los peores casos con
	muchas colisiones.


## Lista enlazada simple, doblemente terminada

Se implementaron listas enlazadas simples con doble terminación (tanto al
principio como al final de la lista).

  - **Dónde**: Se les otorga un uso menor durante la búsqueda de leaks al
	terminar una sesión del lado del servidor.

	**Cómo, para qué**: Se tratan como secuencias sin mayor apreciación por
	características y desventajas. Se utilizan para no recurrir a
	`std::vector`.
