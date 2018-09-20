# Descripción de las estructuras de datos desarrolladas

## **Lista simple:**
Esta estructura cuenta con dos atributos, la cabeza y el tamaño. 
Posee métodos como agregar al inicio de la lista, buscar un punto contenido en la lista mediante coordenadas en “x” y “y”, además del método para obtener el tamaño de la lista.

***

## **Nodo:**
Posee dos atributos, el dato (que puede ser cualquier tipo) y el Nodo al que apunta (al siguiente nodo de la lista). Tiene los métodos para retornar el dato que se encuentra dentro del nodo, el de asignar el nodo siguiente a un nodo específico, y el de retornar el nodo que se encuantra siguiente a otro.

***

## **Punto:**
Tiene dos atributos principales, los cuales son su coordenada en “x” y coordenada en “y”. El resto de atributos que tiene son los 8 posibles vecinos que pueda tener el punto (izquierda, derecha, arriba, abajo y todas las diagonales) y una lista que almacena todos estos vecinos que posee (ArrayList).
Los métodos que tiene son geters y seters, para acceder a sus atributos y modificarlos.

***

## **Tablero:**
Esta estructura tiene seis atributos los cuales son la representación lógica del tablero (lista simple), un ArrayList con los polígonos totales que se han hecho, otro ArrayList con los polígonos que le pertenecen al jugador 1 y otro ArrayList para los polígonos del jugador 2, también tiene los puntos pertenecientes al jugador 1 y al jugador 2.
Los métodos que posee son los de enlazar dos puntos, otro para buscar si hay figuras dentro del tablero (si se forman), uno para revisar si hay intersección entre polígonos y por último un método para revisar el puntaje que llevan los jugadores.

***

## **Cola:**
Tiene atributos como el nodo de inicio, nodo del final y el tamaño. Tiene métodos para ver si está vacía, para agregar un elemento al final de la cola (encolar), para sacar el primer elemento de a cola (desencolar), para acceder al primer nodo de la cola (Peek) y otro para saber el tamaño de la cola.

