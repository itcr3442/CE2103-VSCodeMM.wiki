## Historias de usuario
1. Yo, como desarrollador, quiero disponer de una biblioteca que provea una plantila VSPtr<T>, semejante a las referencias de Java, para facilitar el manejo de memoria en C++.

2. Yo, como desarrollador, quiero que la biblioteca disponga de un recolector de basura automático, para así evitar memory leaks y no tener que liberar memoria a mano.

3. Yo, como desarrollador, quiero tener un servidor que cuente con su propio recolector de basura, con el cual la biblioteca pueda interactuar para guardar objetos en éste en vez de localmente, para así utilizar desde mi equipo usual los recursos de sistemas con más memoria.

4. Yo, como desarrollador, quiero que el servidor soporte múltiples clientes, tal que varias instancias de la biblioteca en distintos proyectos puedan utilizarlo a la vez desde múltiples sistemas, para compartir los recursos del servidor.

5. Yo, como desarrollador, quiero poder establecer y definir un listado de servidores, para .. **(UNDER CONSTRUCTION)**
6. Yo, como desarrollador, quiero que al iniciar la extensión se cree una copia de la biblioteca dinámica en mi proyecto, para así poder importarla en mi main y hacer un mejor uso de la memoria.
7. Yo, como desarrollador, quiero contar con un heap visualizer del garbage collector, para poder visualizar el manejo de la memoria.
8. Yo, como desarrollador, quiero que el servidor autentique a sus clientes utilizando una contraseña verificada por hash, para que sólo aquellos con las credenciales apropiadas tengan acceso.
9. Yo, como desarrollador, quiero una extensión en VSCode que permita el manejo de memoria, para facilitar el manejo de la misma.
10. Yo, como desarrollador, quiero una biblioteca dinámica, que maneje la memoria y aplique algoritmos, para .. **(UNDER CONSTRUCTION)**
11. Yo, como desarrollador, quiero contar con sobrecarga, para .. **(UNDER CONSTRUCTION)**


## Features
### Uso de punteros y manejo de memoria
1, 2, 3, 7, 10

### Servidores y memoria remota
3, 4, 5, 8, 9

### Extensión
6, 9

### Muestra de datos
5, 7