# 23/7/19 

Se hizo una actividad para conocer el nombre de los estudiantes, además se habló de que se hace en el tiempo libre 

Luego se habló por encima de la dificultad del curso y las expectativas del mismo 

Luego se habló del cronograma del curso junto a los detalles del mismo incluyendo evaluaciones 

Luego se hizo una actividad de los conceptos que deberíamos saber de Datos I, en el que se organizó como un tipo actividad de competencia por unos chocolates al final todos ganamos.

# 30/7/19 

Actividad de resúmenes, se dividió en pequeños grupos  

### 3.1 

Las primeras computadoras no tenían memoria virtual solo física, no se podían ejecutar varios programas al mismo tiempo, problemas con la memoria, paralelismo con hilos, pero es de uso limitado, reubicación estática, se le sumaba una constante 

### 3.2 

Espacio de direcciones  

Noción de espacio de memoria para que se puedan ejecutar varios programas al mismo tiempo se encarga de ubicar varios programas en los hilos que no se están ocupando, intercambio, lo que no se está usando se mueve al disco duro, administración de memoria libre, llama al proceso que está ligado al otro 

### 3.3 

Resumen Memoria virtual 

El método memoria virtual fue ideado en 1961, el cual se divide en trozos llamados páginas, cada página es un rango continuo de direcciones estas páginas se asocian a memoria física pero no necesariamente todas ellas están en memoria para poder ejecutar el programa, Los programas hacen referencia a un conjunto de direcciones de memoria estas direcciones generadas por el programa se conocen como direcciones virtuales y forman el espacio de direcciones virtuales cuando no hay memoria virtual, esa información se envía a una MMU o memory management unit, unidad de administración de memoria. El espacio de direcciones virtuales se divide en unidades de tamaño fijo llamadas páginas, las unidades correspondientes en el espacio fijo se llaman marcos de páginas, las transferencias entre la RAM y el disco siempre son en páginas completas, un bit de presente ausente lleva el registro de cuales paginas están físicamente presentes en la memoria, cuando el programa hace referencia a una dirección que no está presente en la memoria física el CPU hace un fallo de página, El sistema operativo selecciona un marco de página que se utilice poco y lo escribe de vuelta al disco, en el funcionamiento de la MMU, el número de página se utiliza como índice en la tabla de páginas , se realiza un procedimiento y luego el registro de salida se coloca en el bus de memoria como la dirección de memoria física 

## Explicación del profesor  

## Sistema Operativo:  

es software, se sitúa justamente por encima del hardware, nos provee dos funciones principales, procesa información, nos provee un API (librería para poder interactuar con un hardware, gracias a funciones previamente hechas) para abstraer (representación no exacta de la realidad) recursos, por ejemplo, utilizar un parlante encenderlo y subirle el volumen que el sistema operativo nos permite hacerlo por medio de drivers,  

Funciones principales: procesar información, almacenarla en memoria. Gestionar almacenamiento, gestión I/O 

Gestión de memoria, gestionar mi espacio de memoria RAM (mencionados de 3.1 a 3.3) 

Hay diferentes formas de gestionar la memoria, se desarrollaron gracias a la necesidad de multiprogramación que era ejecutar varios procesos al mismo tiempo 

El gestor de memoria se encarga de gestionar la memoria 

* Gestión de memoria sin separación de la memoria física  

Solo se guarda directamente en la memoria física, el problema era la multiprogramación ya que la RAM se manejaba en un único bloque, una de las soluciones era intercambiar entre la RAM y la ROM el programa, también si el programa cabía en la RAM, entonces se ponían uno a la par del otro y cuando se necesitaba moverse una dirección especifica de memoria solo se sumaba la constante donde terminaba el programa anterior (reubicación estática). 

Hilos: no todas las computadoras estaban preparadas para el manejo de hilos, intercambio y reubicación estática 

* Espacio / Bloque de direcciones 

Reubicación dinámica: Cuando se necesita la instrucción se recalcula la dirección, es decir se recalcula bajo demanda, cambio hacia multiprogramación, problema se mantenía que todavía se necesita todo el programa cargado en memoria 

* Memoria Virtual  

Cada programa se almacena en espacios de tamaño fijo llamado páginas, MMU: convierte direcciones virtuales en direcciones físicas (nada más), sino está en memoria física se llama page fault y se busca en memoria ROM  