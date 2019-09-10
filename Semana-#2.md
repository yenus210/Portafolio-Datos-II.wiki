# 6/8/19 

Primero dos compañeros pasaron a la pizarra a escribir la bitácora de las dos clases pasadas, luego el profesor continúo explicando la materia. 

Programa en ejecución, es un proceso 

Como está cargado el programa en memoria es diferente dependiendo del lenguaje de programación  

En memoria solo se carga una copia del programa, aunque se ejecuten 3 procesos del mismo programa 

## Memmory Layout C

![Memmory Layout C](https://he-s3.s3.amazonaws.com/media/uploads/383f472.png)

Exclusivo para un proceso especifico 

Stack: LIFO (pila de platos) 

Compuesto de stack frames (bloques en el stack), cada frame corresponde a una llamada de una función, se crea uno cada vez que se llama una función y cuando se realiza un return (o cuando se termina una ejecución de una función) se libera el stack frame (que sucede sobre un stack si se realiza una llamada recursiva) 

Cada stack frame almacena un espacio de las variables automáticas de la función (variables que se necesitan crear dentro de la función), numero de línea donde se debe devolver cuando termine de ejecutar la función, argumentos o parámetros de la función. 

El stack gestiona la memoria automáticamente, además el almacenamiento se libera automáticamente, se tiene interacción indirecta al meter cosas en la función  

**Heap:** No se gestiona de forma automática, se tiene interacción directa con asignación de memoria, liberación de memoria y hacer más grande el espacio de memoria 

Como se habla con el heap: 

   *  Malloc: asignar memoria (buscar diferencia: malloc no inicializa calloc si, lo hace a 0) 

   *  Calloc: asignar memoria 

   *  Realloc: reasignar el tamaño en memoria 
   *  Free: liberar espacio en memoria 

Cuando se debe usar el heap o el stack: 

En el **stack** no se declaran punteros en el heap si, además cuando se necesitan arreglos largos lo mejor es crear un puntero en el heap, cuando se necesita por mucho tiempo es mejor en el heap, si son estructuras que van a crecer dinámicamente use el heap 

Que es un puntero: cuyo valor se refiere a (o "apunta a") otro valor almacenado en otra parte de la memoria del ordenador utilizando su dirección. Es decir, no almacena un valor, solo apunta hacia el valor, es decir almacena un valor de memoria  

Crear variables que están fuera del alcance de un método. Es decir, se comporta como una variable global. 

Un puntero en C es un tipo de dato especial, donde cada tipo de dato especial tiene su respectivo puntero  

Los punteros todos ocupan un mismo espacio un integer aunque apunten a diferentes datos y el espacio en bytes que necesitan depende del lenguaje de programación que se esté utilizando pueden ser 1 byte, 2 bytes o 4 bytes. 

13/8/19 

Hicimos el quiz de manejo de memoria 

Luego continuamos con la materia de punteros 

Para que se necesita especificar el tipo al que apuntara un puntero, porque se necesita saber cuántos bytes se van a leer desde esa dirección de memoria además que se necesita para buscar errores en el código 

Por otra parte, para asignar un valor a una variable del puntero se usa ela. 

Cuando se referencia un puntero a NULL es decir a 0, derreferenciar un puntero es ir a esa posición en memoria y traerse el valor de esa dirección. 

Se nos puso un ejemplo sobre que imprimian 3 lineas en un codigo y se obtuvo 6: 55 7: direccion de memoria 8: 55. 

Sharing: es cuando se tiene más de un puntero apuntando a solo un espacio en memoria 

Luego pasamos a la pizarra a escribir que sucedía con el sharing en unas líneas de código 

Shallow copy: copiar la referencia no la data 

Deep copy: copia la referencia y la data, es decir crea otra variable con otra referencia, pero con la misma data para deep copy se necesitan memcpy y strcpy 