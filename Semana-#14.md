# 24/10/2019
Esta clase tardó una hora

## LZ77
LZ77, también conocido como LZ1, es un algoritmo
sin pérdida, el cual se utiliza cuando la información a comprimir es crítica y no se
puede perder información

Compuesta por dos partes para comprimir :
1. Buffer de anticipación
2. Buffer de búsqueda
Resultado es un diccionario de caracteres
[offset, longitud, carácter siguiente]

## LZ78
Es un diccionario explícito
* Los algoritmos LZ78 logran la compresión al reemplazar las ocurrencias repetidas de
datos con referencias a un diccionario que se basa en el flujo de datos de entrada.
* Algoritmos basados en LZ78:
1. LZW
2. BTLZ
* Las cadenas se almacenan en el diccionario en orden inverso.

Cada entrada de diccionario tiene la forma dictionary[...] = {index, character}.
Index es el índice de una entrada de diccionario anterior.
El carácter se agrega a la cadena representada por dictionary[index].
El algoritmo inicializa el último índice de coincidencia = 0 y el siguiente índice disponible = 1.
Una vez que el diccionario está lleno, no se agregan más entradas. Cuando se alcanza el final de
la secuencia de entrada, el algoritmo genera el último índice coincidente.

## LZW
A cada carácter individual del texto a codificar, se le asigna una equivalencia 
del 0- 255 con esto se forma la tabla de entrada
* Esto permite representar cada elemento de una forma más simple
* Sobre la marcha él va identificando secuencias repetidas  en los datos 
y los agrega a la tabla de códigos 
* Finalmente la decodificación se obtiene tomando cada código del archivo y 
traduciéndolo del archivo comprimido con respecto a la tabla
