# 24/9/2019 

Se aplica el quiz #5

Diseño es un plan, algunas técnicas utilizadas en el diseño de algoritmos eficientes, son divide y vencerás, Back tracking, programación dinámica, algoritmos voraces, genéticos, probabilísticos 

**Divide y vencerás**: divide el problema en subproblemas, se crean soluciones para los mismos y luego se combinan, Cuando el subproblema es suficientemente grande, características: 

Recursividad, se solucionan en pequeñas partes y luego se aplica recursividad para solucionarlos 

Se necesita un caso base para poder encontrar la solución.  

**Back tracking**: probar varias secuencias de soluciones hasta encontrar una que funcione, cuando se usa back tracking se pueden encontrar todas las posibles soluciones, un nodo representa una posible solución. 

Se hizo una actividad de dramatización con las técnicas anteriormente vistas.  

# 26/9/2019

### Dynamic Programming

Es un método para resolver y optimizar muy similar a divide y vencerás  

Características para poder ser resuelto por programación dinámica. 

El mismo subproblema debe ser resuelto varias veces, por lo tanto, el espacio debe ser pequeño, esto se llama overlapping, además, que a partir de casos base se puedan resolver otros. A diferencia del divide y vencerás en el que los subproblemas no se repiten divide and conquer: top down, DP: bottom up, es decir la mayor diferencia es la memorización, es decir recordar soluciones anteriores para aplicarlas después, Algoritmo de la mochila 2000 calorías con maximizar llenura. 

### Algoritmos Voraces: 

Toma una decisión optima según la información local que tiene, además no siempre toma la mejor decisión, pero si va a dar una respuesta cercana, sacrifica precisión a cambio de rapidez 

Partes para tener un algoritmo voraz: 

Conjunto de candidatos, función de selección, determinar si el candidato si funciona para la solución, debe tener una solución objetiva, que asigna un valor a la solución o la solución parcial  

Algoritmo de cajero automático. 

**Algoritmos probabilísticos**: Toma una decisión con un factor de random, se usa cuando cuesta mucho conseguir una solución exacta y solo se quiere obtener una posible solución, además cuando se utilizan diferentes inputs se va a obtener diferentes outputs. 

No es determinístico, es decir podría fallar o nunca terminar de ejecutarse, además, significa que obtendrá diferentes posibles soluciones con un mismo input 

Algoritmos numéricos, Algoritmos La Vegas, Algoritmos Monte Carlo. 

**Una página web** es un documento que se puede acceder desde world wide web, están escritas en código como HTML, XML, JS; existen paginas estáticas que ya están en el servidor y que se deben cambiar desde un servidor, paginas dinámicas, que cambian según el usuario 

**Web Application** es código que se puede correr desde un browser, tiene varias capas: UI, capa lógica, Data Layer y para eso se necesita, un Browser, que se conecta con un web server y el mismo se conecta con una DB  

**Front End**: Browser, Web Server 

**Back End**: Web application Server, Data base Server 