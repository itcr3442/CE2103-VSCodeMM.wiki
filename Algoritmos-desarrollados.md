## Algoritmo de recolección de basura ##

El recolector de basura que se implementa en la biblioteca tiene como propósito
liberar memoria a la que se han perdido todas referencias, evitando así memory
leaks. Para ello, se utiliza el siguiente algoritmo. El mismo es ejecutado por
un hilo dedicado. El estado del recolector de basura se define como un mapa
llave-valor, de IDs autoasignados hacia parejas de cuenta de referencia y
reservación. Las reservaciones, además de los objetos de _payload_ que
contengan, son iniciadas con una cabecera (`ce2103::mm::allocation`). Esta
cabecera contiene suficiente información para determinar los tipos de datos
almacenados en la reservación, así como para determinar las acciones necesarias
para destruir de forma limpia y correcta los objetos.

Este algoritmo se ejecuta cada cinco segundos. Toma como entrada el estado del
recolector de basura, el cual es mutable. Presenta efectos secundarios sin
salida explícita.

Procedimiento:

  1. Adquirir el _mutex_ que protege la sincronización multhilada del estado del Gc.

  2. Declarar una bandera booleana de modificación.

  3. Establecer la bandera del paso (2) a falso.

  4. Por cada tripleta ID-refcount-reservación, ejecutar pasos (5) a (11) inclusive.

  5. Si la cuenta de referencias es mayor que cero, continuar el ciclo.

  6. Eliminar la tripleta del paso (4) del estado del GC.

  7. Liberar el _mutex_ del paso (1).

  8. Invocar explícitamente los destructores de todos los objetos en la reservación.

  9. Liberar la memoria utilizando `::operator delete`.

  10. Readquirir el _mutex_.

  11. Establecer la bandera del paso (2) a verdadero.

  12. Repetir pasos (3) y (4) mientras que la bandera del paso (2) sea verdadera.

## Algoritmo para garantía de IDs consecutivos ##

Debido a detalles internos de implementación, el soporte para memoria remota
depende en dividir objetos mayores al tamaño de una página del sistema (4KiB en
x86) en varias páginas que sean consecutivas en el espacio de direcciones
virtual del proceso. Asímismo, los IDs correspondientes a estos subobjetos
remotos deben de ser consecutivos debido a las asumpciones de este modelo.
Así, existe una operación especial que indica la necesidad de que una
cantidad dada de objetos a ser reservados en el futuro cercano tengan IDs
consecutivos y unitariamente crecientes.

Este algoritmo toma como entrada el estado del GC y la cantidad de
reservaciones que en el futuro cercano deberán tener IDs consecutivos. Como
efecto secundario, afecta el estado del GC para acomodar estas restricciones.

Procedimiento:

  1. Establecer un ID temporal de inicio al valor del siguiente ID que emitiría
     el GC antes de efectuarse esta operación.

  2. Establecer una bandera de 'encontrado', inicializada a falso,.

  3. Mientras que la bandera del paso (2) sea falsa, realizar pasos (4) y (5).

  4. Establecer la bandera del paso (2) a verdadero.

  5. Por cada ID en el rango que empieza en el ID inicial del paso (1) y se extiende
     por la cantidad de objetos indicados, realizar pasos (6) a (9) inclusive.

  6. Si al buscar este ID no se encuentra en el estado actual del GC, continuar
     el ciclo del paso (5).

  7. Establecer la bandera del paso (2) a falso.

  8. Asignar al ID inicial del paso (1) el sucesor del ID de la ronda actual del ciclo
     del paso (5).

  9. Romper el ciclo del paso (5).

  10. Establecer el siguiente ID que generará el GC al actual valor de (1).

## Funciones de hash ##

Se implementó MD5 y murmur3. Debido a su naturaleza, no resulta apropiado
enumerar los procedimientos de los mismos en esta sección; solamente se
mencionan. Estos algoritmos toman como entrada una secuencia de octetos de
longitud arbitraria y producen como resultado un entero de tamaño constante.
Este tamaño es de 16 bytes para MD5 y 4 bytes para murmur3.  Son funciones
puras que devuelven la misma salida dada una misma entrada.
