## Historias de usuario
1. Yo, como desarrollador, quiero disponer de una biblioteca que provea una plantila VSPtr<T>, semejante a las referencias de Java, para facilitar el manejo de memoria en C++.

2. Yo, como desarrollador, quiero que la biblioteca disponga de un recolector de basura automático, para así evitar memory leaks y no tener que liberar memoria a mano.

3. Yo, como desarrollador, quiero una extensión en VSCode que permita el manejo de memoria, para facilitar el manejo de la misma.

4. Yo, como desarrollador, quiero tener un servidor que cuente con su propio recolector de basura, con el cual la biblioteca pueda interactuar para guardar objetos en éste en vez de localmente, para así utilizar desde mi equipo usual los recursos de sistemas con más memoria.

5. Yo, como desarrollador, quiero que el servidor soporte múltiples clientes, tal que varias instancias de la biblioteca en distintos proyectos puedan utilizarlo a la vez desde múltiples sistemas, para compartir los recursos del servidor.

6. Yo, como desarrollador, quiero poder establecer y definir un listado persistente de servidores en la interfaz de la extensión, tal que al seleccionar uno se pueda utilizar éste con la biblioteca en u proyecto, para organizar múltiples entornos de desarrollo y sistemas remotos de prueba.

7. Yo, como desarrollador, quiero que al activar la extensión se cree una copia de la biblioteca dinámica en mi proyecto y se importe en el mismo, para facilitar la integración con proyectos nuevos y existentes.

8. Yo, como desarrollador, quiero contar con un heap visualizer del garbage collector, para poder visualizar el manejo de la memoria.

9. Yo, como desarrollador, quiero que el servidor autentique a sus clientes utilizando una contraseña verificada por hash, para que sólo aquellos con las credenciales apropiadas tengan acceso.

10. Yo, como desarrollador, quiero una biblioteca dinámica, que maneje la memoria y aplique algoritmos, para .. **(UNDER CONSTRUCTION)**

11. Yo, como desarrollador, quiero contar con sobrecarga, para .. **(UNDER CONSTRUCTION)**

12. Yo, como desarrollador, quiero que el servidor y el cliente se comuniquen con mensajes JSON, para utilizar un formato estandarizado y conocido.

## Features
### Biblioteca
1, 2, 10, 11, 12

### Manejo de memoria
2, 4

### Servidores y memoria remota
4, 5, 6, 9, 12

### Integración con VSCode
6, 7, 8

### Visualización y depuración
6, 8