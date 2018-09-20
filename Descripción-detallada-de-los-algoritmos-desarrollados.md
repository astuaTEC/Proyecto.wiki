# **Descripción detallada de los algoritmos desarrollados**
## Tablero, enlazar:
Este algoritmo permite enlazar dos puntos diferentes en el tablero, esto lo hace recibiendo un j (int) que representa un jugador, un a(int) que es la coordenada en “x” del punto donde parto, b(int) que es la coordenada “y” del punto de partida, c(int) que representa la coordenada en “x” al punto que se quiere llegar y un d(int) que representa la coordenada “y” del punto al cual se quiere llegar.
Con estas coordenadas se llama a otra función propia de la lista, que indica si esos puntos existen en la lista, si existen el algoritmo continua. Después se revisa si el punto hacia donde se quiere llegar está dentro del rango a la cual se le pueden enlazar puntos al punto de partida. Pasado eso verifica si la hacia dónde se quiere enlazar está disponible, es decir, que no haya ningún otro enlace anteriormente hecho.
Si el enlace se efectúa correctamente, el punto (c,d) pasa a ser vecino de (a,b) y viceversa, además de llamar a una función para verificar si se realizó una figura.

***


## Lista, buscar:
A este método le llega una coordenada en “x” y otra en “y”, entonces lo que hace es ir recorriendo la lista, verificando si algún elemento-Punto-(accediendo a su atributo “x” y “y”) coincide con las dos coordenadas indicadas, si es así, la función retorna True, en caso contrario un False.

***

## Tablero, buscar figuras:
Para este algoritmo se necesita una ArrayList vacía(en principio), el punto en donde se encuentra actualmente y el punto de donde se partió.
La función verifica si el punto de donde se partió es igual al punto donde se está actualmente, si no es así, la función revisa los vecinos que tiene el punto actual, y por cada vecino revisa si en la ArrayList(inicialmente vacía) está contenido, si no está contenido, la función agrega al vecino a la lista y se llama recursivamente, solo que en lugar que el nuevo punto actual va a ser el vecino, además de que justamente después de llamarse recursivamente, el vecino es borrado de la ArrayList (esto porque es una llamada recursiva y evita el acumulo de esa misma variable o dato). Lo que hace en sí es buscar el o los caminos posibles para llegar a donde se partió inicialmente.
Cuando el punto actual es igual al destino, este crea un polígono con los puntos almacenados en el ArrayList y empieza a ver si existen otras figuras ya hechas en un atributo ArrayList del tablero, que contiene todas las figuras hechas hasta el momento. Entonces si existen varias figuras manda a llamar a otra función que busca que la figura que se hizo no interseque con ninguna de las anteriores realizadas. Si no interseca con ninguna se guarda en la ArrayList de los polígonos y verifica quién fue el jugador que cerró la figura, y agregandola a el ArrayList específico de figuras para cada jugador e inmediatamente llamar a la función que calcula el puntaje que lleva cada jugador

***

## Tablero, revisar intersección de polígono:
El método recibe una figura la cual empieza a comparar con todas las figuras ya existentes en el ArrayList figuras (atributo del tablero), esto lo hace mediante la creación de un area para la figura que se le envía y otra para cada figura que existe en el ArrayList mencionado anteriormente. Luego se a un area “A” se le sustrae un area “B”, entonces si el area “A” queda igual que al principio( Sin sustraerle ningún otro área), entonces quiere decir que las figuras no se intersecan. Esto se hace con cada una de las figuras presentes en el ArrayList. Si no intersecó en ninguna, se retorna la figura y si no se retorna null.

***

## Tablero, puntaje:
El método lo que hace es recorrer todas las figuras pertenecientes al jugador 1 y al jugador 2, respectivamente. Dependiendo la cantidad de puntos(vértices) que tenga cada figura, estos se multiplican por dos y se guardan en una suma temporal iniciada en cero. Al finalizar los 2 recorridos, se le definen los puntos a cada jugador de acuerdo a la suma temporal para cada uno.

***
## Transformador, convertJavaToJason:
Este método recibe un objeto de tipo no definodo(puede ser cualquiera), y por medio del ObjectMapper se convierte un Objeto de tipo Java a tipo JSON y devuelve un String.

***

## Transformador, converJsonToJava:
Este método recibe un String JSON y el tipo de clase a convertir, luego con el ObjectMapper lo transforma a la clase deseada.
