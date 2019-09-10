# 27/8/2019 

Se habla del primer proyecto 

Se dijo que hay que generar el archivo .csv cada uno, debe funcionar con archivo infinito 

* Modelo de dominio: solo clases que describan el problema 

## Luego se hace un repaso de la clase  

Velocidad del reloj de un cpu: frecuencia a la que trabaja un cpu, se mide em hertz y en gigahertz 

Medir el rendimiento de un cpu 

Ipc: ciclos por instrucción 

Instrucciones por ciclo, instrucciones por segundo, instrucciones elementales vs instrucciones compuestas. 

Instrucciones elementales: instrucciones que siempre toman la misma cantidad de tiempo independientemente del input 

No se cuentan las ipc sino que se cuentan la cantidad de instrucciones elementales en el código, por otra parte se le asigna un valor de T el cual es un valor fijo en un mismo equipo y variable dependiendo del harware y representa el tiempo de las elementales  

Algunos de ellos son: operaciones aritméticas básicas, bitwise operations, operadores logiocs, jumps (returns), asignación de variables y su declaración 
Tarea: Porque i++ y i=i+1 tienen diferente T: porque uno busca la variable y la suma ademas de asignarla ,en cambio el otro solo la suma.

Se realizo una actividad de calcular los T de una serie de código  

     Boolean search (int arr[], int n, int num) { 4T 

     Boolean flag = false; 2T 

     For (int i = 0; i<n; i++) { 4T 

     If( arr[i]==num){ 2T 

     Flag = true; 1T 

     Break; 

     } 

     } 
 
     Return flag; 1T 

     } 

     Total Time FOR: 2T+N(statement T +T) + (N+1)T  

# 27/8/2019 #2 

# 29/8/2019 

Primero se realiza un resumen de la clase, luego se comentan las tareas morales 

Pathfinding 

Busca la ruta más corta entre dos puntos, usado para resolver laberintos, basado en dijkstra, se puede abstraer que encuentra la ruta más corta analizando los nodos más cercanos  

* Random Bouncing: es estúpido, ya que busca de manera al azar 

* Object Tracing: se bordean los obstaculos  

* Breath-First Search: se pociciona en una celda y calcula cual le sirve, lo hace hasta encontrar el objetivo, es ineficiente, pero siempre encontrara el camino al objetivo. Diagonal vale mas 

* Distance-First Search: asume que hay una misma distancia entre horizontal, vertical y diagonal 

* Pathfinding Heuristico: no siempre con la misma entrada retorna la misma salida, basado en la distancia más corta al objetivo, este algoritmo va a buscar una mejor decisión, tarda mucho menos tiempo y se encontrara una ruta más inteligente, talvez no encontrara el camino optimo,  

* A*: Preciso, rápido, uno de los más comunes en juegos, bastante configurable dependiendo el contexto, añade el punto inical a un alista abierta de elementos, checkea las celdas adyacentes que ya están en el open list, remueve el punto analizado a un close list, se escoge uno de la open list para repetir 

Pathfinding se calcula un costo por movimiento 

F=G+H 

G: cuánto cuesta moverse de la inicial a otro, cuánto cuesta moverse, H: costo total de una posición cualquiera al objetivo solo un nodo, se calcula para todos 

Al final se escoge el que tenga el menor valor de F 

Close list: significa que ya se analizó, no que de fijo va a funcionar para la ruta final, se debe asignar un costo por moverse horizontal, diagonal y vertical 

Como calcular H: con euclidean distance: dx: targetx – currentx; dy=targety-currenty; h=sqrt((dx*dx)+(dy*dy)) 

O con manhattan: dx = abd(targetx-currentx); dy = abs(targety- currenty); h=dx+dy 

H manual es contar las celdas para llegar al objetivo, y se calcula para todos los nodos 10: horizontal y vertical 14: diagonal  