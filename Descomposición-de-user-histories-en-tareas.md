# **Descomposición de user histories en tareas.**
# ***

Yo como usuario quiero un juego que tenga una malla, la cual me permita formar figuras para divertirme.
* Crear el tablero logicamente
* Unir puntos dentro del tablero

***

Como usuario necesito que por cada figura se de un puntaje según la figura hecha, para tener más posibilidades de ganar puntos.
* Revisar la cantidad de vértices de la figura para ver cuál figura es

***


Yo como usuario quiero que dependiendo de la complejidad de la figura, varíe el puntaje.
* Según la cantidad de vértices, si la figura tiene demasiados vértices es más compleja que una con menor cantidad de vértices, darle más valor a las figuras complejas.

***

Yo como usuario quiero que el juego sea para varias personas, para hacer más interactivo el juego.
* Realizar la cola de jugadores para iniciar el juego
* Hacer un servidor y un cliente (para crear instancias)
* Crear los sockets para la conexión servidor-cliente

***


Como usuario quiero que el juego se inicie apenas hayan dos jugadores esperando, para agilizarlo.
* Ver la cola de jugadores, cuando tiene dos, se inicia el juego.

***

Yo como usuario quiero que cuando el juego termine, se reinicie con los jugadores que se encuentran esperando, esto para que no haya egoísmo.
* Crear una nueva instancia del tablero, y conectar a otros jugadores que están esperando conectarse para jugar.

***

Yo como usuario quiero que cuando se cierre una figura, se indique mediante un color a qué jugador pertenece, esto para evitar confusiones.
* Dibujar las figuras, y a la hora de crearlas revisar de quién es para colorearla del color que le corresponda.

***

Como usuario necesito que no se pueda dibujar una figura sobre otra que ya esté hecha, para que no se malentiendan los resultados.
* Validar que la nueva figura nueva no interseque con otra hecha anteriormente.

***

Yo como cliente necesito ver el puntaje en el juego para saber quién va ganando.
* Guardar el puntaje de cada jugador por las figuras que lleva hechas.
* Mostrar el puntaje que cada jugador lleva
