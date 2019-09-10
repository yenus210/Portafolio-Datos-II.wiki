# 20/8/19 

Paso un compañero a resumir la materia de la clase pasada. 

### Se continua con la materia

Si se usa int vec[5] se almacenan de manera continua en un bloque continuo  

Se realizan un par de actividades en parejas, la primer sobre recorrer un vector y luego sobre hacer un swap de punteros 

    Int *pointer1 = 30; 

    Int *pointer2 = 45; 

    Int *temp = pointer1; 

    Pointer1 = pointer2; 

    Pointer2= temp; 

**Referencia**: Lo mismo que un puntero, solo que cambia según el lenguaje de programación y se utiliza de manera parecida a los punteros, de manera más implícita además se usan punteros en C y referencias en C++. 

Pasando parámetros por valor, es cuando en un método se recibe una variable y solo se hace una copia de ella, es decir no se modifica la misma. 

Pasando parámetros por referencia, en este caso si se modifica la variable ya que al método se le está pasando el ´puntero, su dirección de memoria. 

En C se usa el malloc y el free 

En C++ se usa el new y el delete 

Averiguar para que se usa -> 

**Garbage colector**: Lo usan lenguajes de programación como Java que no utiliza los punteros de manera explícita. 

# 22/8/19 

Se hizo el quiz de punteros básico #2 y se entregó el quiz #1 

Luego se hizo una actividad sobre algoritmos 

Serie de pasos para resolver un problema 

Debe ser preciso sobre el problema, tiene que ser claro 

Debe ser ordenado para ser replicable y entendible 

Debe contar con un inicio y un fin 

Debe tener entradas y salidas 

Que es un algoritmo 

Son instrucciones finitas y precisas para resolver un problema, debe ser efectivo y determinístico, es decir si se le da una especifica entrada y da un resultado debe hacerlo todas las veces que se le dé la misma entrada, efectivo que lo haga, eficiente que lo haga de la mejor manera.  

Como se representa un algoritmo:  

**Pseudocodigo**, lenguaje natural, lenguaje formal, diagrama de flujo 

**Análisis de algoritmos** 

Metodología para estimar el consumo de recursos en un algoritmo 

Porque analizamos algoritmos, para saber si se puede aplicar en otro contexto además del que ya se usa, sirve para analizar problemas y asignarles una dificultad, predecir el rendimiento y mejorarlo, tener un mejor entendimiento de los algoritmos  

Factores que afectan un algoritmo mientras se está ejecutando: sistema de la computadora hardware, compilador, lenguaje de la programación, OS, programador, cantidad del input, cantidad de aplicaciones que están corriendo 

Como determinar qué tan bueno es un programa: El tiempo (CPU) cuanto tiempo dura, y el espacio (Disco/memoria) cuanto espacio requiere. 

Mediciones 

* Empíricos: Benchmark 

* Simulacional: información simulada, casos de prueba 

* Analítico: modelos matemáticos 

Complejidad computacional, clasifica problemas según su dificultad 

* Complejidad en tiempo: calcular el tiempo que toma el programa, se va a enfocar en operaciones básicas, es decir primitivas 

* Analizar la tasa de crecimiento de una función y contar instrucciones elementales. 