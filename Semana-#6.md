# 27/8/2019 

Se habla del primer proyecto 

Se dijo que hay que generar el archivo .csv cada uno, debe funcionar con archivo infinito 

* Modelo de dominio: solo clases que describan el problema 

## Luego se hace un repaso de la clase  

Velocidad del reloj de un cpu: frecuencia a la que trabaja un cpu, se mide en hertz y en gigahertz 

Medir el rendimiento de un cpu 

Ipc: ciclos por instrucción 

Instrucciones por ciclo, instrucciones por segundo, instrucciones elementales vs instrucciones compuestas. 

Instrucciones elementales: instrucciones que siempre toman la misma cantidad de tiempo independientemente del input 

No se cuentan las ipc sino que se cuentan la cantidad de instrucciones elementales en el código, por otra parte se le asigna un valor de T el cual es un valor fijo en un mismo equipo y variable dependiendo del hardware y representa el tiempo de las elementales  

Algunos de ellos son: operaciones aritméticas básicas, bitwise operations, operadores logicos, jumps (returns), asignación de variables y su declaración 
Tarea: Porque i++ y i=i+1 tienen diferente T: porque uno busca la variable y la suma además de asignarla, en cambio el otro solo la suma.

Se realizó una actividad de calcular los T de el siguiente código  

     Boolean search (int arr[], int n, int num) { 

     Boolean flag = false;

     For (int i = 0; i<n; i++) {

     If( arr[i]==num){

     Flag = true; 

     Break; 

     } 

     } 
 
     Return flag;

     } 

### Total Time FOR: 2T+N(statement T +T) + (N+1)T  

# 27/8/2019 #2 
Algoritmos de búsqueda
* Búsqueda Secuencial:
Se busca uno a uno secuencialmente el dato
* Búsqueda Binaria:
Se busca a partir de la mitad del vector y se va comparando por mitades, asi reduce el tiempo de ejecución considerablemente, necesita la lista ordenada
* Búsqueda por Interpolación:
Utiliza el siguiente método para ir dividiendo la lista en partes, además también necesita la lista ordenada
    middle = low + ((number-array[low])*(high-low))/(array[high]-array[low]);

### Hashing

Mapear un conjunto grande de datos en uno más pequeño. Llave - índice Algunos métodos:

* Restas sucesivas:
Resta un numero especifico para encontrar la llave
* Aritmética Modular:
Usa los números primos, utiliza el residuo % para ello
* Mid-Square:
Eleva la llave a la 2 y toma los números del centro para usarlo de llave
* Método truncado:
Ignora algunas partes de la llave
* Folding:
Separa partes de la llave y luego le aplica operaciones aritméticas básicas.

¿Cuál es el principal problema de los hash?

### Colisiones:

Dos o más llaves con el mismo índice son prácticamente inevitables hay que escoger la función donde menos se den son recurso-demandantes 

### Tarea: "Cómo lidiar con colisiones"
Se le aplican operaciones aritméticas básicas para aumentar su valor y así cuando se busquen y no se encuentre se continúe su  búsqueda un poco más abajo

# 29/8/2019 

Primero se realiza un resumen de la clase, luego se comentan las tareas morales 

### Pathfinding 

Busca la ruta más corta entre dos puntos, usado para resolver laberintos, basado en dijkstra, se puede abstraer que encuentra la ruta más corta analizando los nodos más cercanos  

* Random Bouncing: es estúpido, ya que busca de manera al azar 

* Object Tracing: se bordean los obstáculos  

* Breath-First Search: se posiciona en una celda y calcula cual le sirve, lo hace hasta encontrar el objetivo, es ineficiente, pero siempre encontrara el camino al objetivo. Diagonal vale más 

* Distance-First Search: asume que hay una misma distancia entre horizontal, vertical y diagonal 

* Pathfinding Heuristico: no siempre con la misma entrada retorna la misma salida, basado en la distancia más corta al objetivo, este algoritmo va a buscar una mejor decisión, tarda mucho menos tiempo y se encontrara una ruta más inteligente, tal vez no encontrara el camino optimo,  

* A*: Preciso, rápido, uno de los más comunes en juegos, bastante configurable dependiendo el contexto, añade el punto inicial a un alista abierta de elementos, chequea las celdas adyacentes que ya están en el open list, remueve el punto analizado a un close list, se escoge uno de la open list para repetir 

Pathfinding se calcula un costo por movimiento 

F=G+H 

G: cuánto cuesta moverse de la inicial a otro, cuánto cuesta moverse, H: costo total de una posición cualquiera al objetivo solo un nodo, se calcula para todos 

Al final se escoge el que tenga el menor valor de F 

Close list: significa que ya se analizó, no que de fijo va a funcionar para la ruta final, se debe asignar un costo por moverse horizontal, diagonal y vertical 

Como calcular H: con euclidean distance: dx: targetx – currentx; dy=targety-currenty; h=sqrt((dx*dx)+(dy*dy)) 

O con manhattan: dx = abd(targetx-currentx); dy = abs(targety- currenty); h=dx+dy 

H manual es contar las celdas para llegar al objetivo, y se calcula para todos los nodos 10: horizontal y vertical 14: diagonal  