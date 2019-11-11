# 13/8/19 

Hicimos el quiz de manejo de memoria 

### Luego continuamos con la materia de punteros 

Para que se necesita especificar el tipo al que apuntara un puntero, porque se necesita saber cuántos bytes se van a leer desde esa dirección de memoria además que se necesita para buscar errores en el código 

Por otra parte, para asignar un valor a una variable del puntero se usa el "*". 

Cuando se referencia un puntero a NULL es decir a 0, derreferenciar un puntero es ir a esa posición en memoria y traerse el valor de esa dirección. 

Se nos puso un ejemplo sobre que imprimían 3 líneas en un código y se obtuvo 6: 55 7: dirección de memoria 8: 55. 

**Sharing**: es cuando se tiene más de un puntero apuntando a solo un espacio en memoria 

Luego pasamos a la pizarra a escribir que sucedía con el sharing en unas líneas de código 

**Shallow copy**: copiar la referencia no la data 

**Deep copy**: copia la referencia y la data, es decir crea otra variable con otra referencia, pero con la misma data para deep copy se necesitan memcpy y strcpy 