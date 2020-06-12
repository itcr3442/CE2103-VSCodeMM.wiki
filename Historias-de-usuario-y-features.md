## Historias de usuario
1. Yo, como desarrollador, quiero disponer de una biblioteca que provea una plantila VSPtr<T>, semejante a las referencias de Java, para facilitar el manejo de memoria en C++.

2. Yo, como desarrollador, quiero que la biblioteca disponga de un recolector de basura automático, para así evitar memory leaks y no tener que liberar memoria a mano.

3. Yo, como desarrollador, quiero una extensión de VSCode que sirva de interfaz para la biblioteca, para depurar las aplicaciones que la usan e integrarla con herramientas existentes.

4. Yo, como desarrollador, quiero tener un servidor que cuente con su propio recolector de basura, tal que la biblioteca pueda interactuar con el servidor para guardar objetos en éste, para así utilizar desde mi equipo usual los recursos de sistemas con más memoria.

5. Yo, como desarrollador, quiero que el servidor soporte múltiples clientes, tal que varias instancias de la biblioteca en distintos proyectos puedan utilizarlo a la vez desde múltiples sistemas, para compartir los recursos del servidor.

6. Yo, como desarrollador, quiero poder establecer y definir un listado persistente de servidores en la interfaz de la extensión, tal que al seleccionar uno se pueda utilizar éste con la biblioteca en u proyecto, para organizar múltiples entornos de desarrollo y sistemas remotos de prueba.

7. Yo, como desarrollador, quiero que la biblioteca sea dinámica, para poder actualizarla y cambiarla hasta cierto grado sin recompilar mis proyectos.

8. Yo, como desarrollador, quiero que la extensión presente un visualizador de heap a partir de los objetos manejados por la biblioteca en tiempo real, para depurar mis proyectos y observar su comportamiento en términos de memoria.

9. Yo, como desarrollador, quiero que el servidor autorice a sus clientes utilizando una contraseña verificada por hash, para que sólo aquellos con las credenciales apropiadas tengan acceso.

10. Yo, como desarrollador, quiero que al activar la extensión se cree una copia de la biblioteca dinámica en mi proyecto y se importe en el mismo, para facilitar la incorporación en proyectos nuevos y existentes.

11. Yo, como desarrollador, quiero que VSPtr<T> haga uso de sobrecarga de operadores, para aparentar el modo de uso de punteros llanos.

12. Yo, como desarrollador, quiero que el servidor y el cliente se comuniquen con mensajes JSON, para utilizar un formato estandarizado y conocido.

## Features
### Biblioteca
1, 2, 7, 11, 12

### Manejo de memoria
2, 4

### Servidores y memoria remota
4, 5, 6, 9, 12

### Integración con VSCode
6, 8, 10

### Visualización y depuración
6, 8