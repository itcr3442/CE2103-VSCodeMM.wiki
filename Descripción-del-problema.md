# Breve descripción del problema

VSCode Memory Manager se trata de un proyecto para el curso CE2103 Algoritmos y
Estructuras de Datos II. Se busca el diseño e implementación de una biblioteca
en C++, junto a una extensión complementaria para el editor Visual Studio Code,
que está dirigida a facilitarle a los programadores usuarios el manejo de la
memoria. Esta biblioteca expone punteros inteligentes, modelados de manera
semejante a las referencias de lenguajes _managed_ como Java y C#, con lo cual
se provee también un respectivo recolector de basura.

Además de lo anterior, la herramienta ofrece varias comodidades para augmentar
su conveniencia y utilidad: memoria remota almacenada en otro host, inspección
en vivo del estado y contenidos de los objetos controlados por el GC, entre
otras. Lo anterior está pensado en ser utilizado a través de la extensión, la
cual funciona como el punto de interacción principal con el proyecto.
