# 15/10/2019
Se realizó un juego de buscar diferencias 

**Raid 1+0**, mirroring y striping, stripes a través de todos los discos, los discos primarios tienen espejos en los secundarios, mínimo 4, redundancia excelente, excelente rendimiento, la mejor opción para información critica 

**File System**: 

El sistema operativo permite una abstracción de procesos, archivos... 

Que es: el sistema operativo permite una abstracción de la información almacenada en el disco duro conocidos como archivos, los archivos con unidades lógicas de información creadas por procesos, todos los archivos son independientes, el sistema de archivos y la información que contiene debe ser persistente, es decir no puede ser afectada por procesos que no están autorizados, el sistema de archivos es una parte del sistema operativo que permite interactuar con los archivos 

Hay varios tipos de sistemas de archivos: **Ext2, Ext3, NTFS, FAT FAT32, CDFS** 

Programas usan una API para interactuar con el sistema de archivos 

**Requerimientos**: Persistencia, Velocidad, Capacidad, Sharing (compartir información), proteger archivos, Protección, Facilidad de uso, Acceso aleatorio. 

**Terminología**: 

* Disco: almacenamiento permanente, bloque sector: la unidad de escritura más pequeña, Partición: subconjunto de bloques, volumen: nombre de una colección de bloques, Super bloque, donde se almacena información crítica. 

* Archivos: abstracción que provee una forma de almacenar información en un disco de manera que se pueda leer cuando sea necesario, oculta al usuario como los discos almacenan la información y donde. 

**Estructura de los archivos**: 

3 formas comunes:  

* byte de secunecia, record de tamaño fijo, árbol de record 

* Byte Sequence: unix y windows lo usaba, archivos planos, secuencia de bytes  

* Records de tamaño fijo: archivos formados por archivos de tamaño fijo, escribe o pega  

**Diferentes tipos de archivos**: archivos regulares, directorios: sistemas de archivos que mantiene la estructura, archivos especiales de caracteres: se usan para I/O para poder usar impresoras terminales y redes, archivos binarios: programas ejecutables 

**Formas de acceder archivos**: 

* Acceso secuencial: primeros SOs solo se leían archivos en orden, se empieza desde el principio  

* Acceso aleatorio: se introdujo con los HDD esencial para varias aplicaciones, permite leer y escribir archivos por partes  

**File Metadata**: información específica de un archivo 

**Layout de un file system**: 

Los sistemas de archivos se almacenan en un disco, sector 0 almacena el MBR, que se usa para arrancar la máquina.

Como se sabe cuáles bloques pertenece a otro archivo: 

**Colocación continua**, están uno al lado del otro, desfragmentación es muy cara, lista enlazada, mantener cada archivo como si fuera una lista de bloques enlazada, cada archivo es una lista enlazada. **Random access** ya no es posible ya que se debe empezar  

**I-nodes(index-nodes)**: asociar cada archivo a una estructura de datos que lista los atributos  

15 punteros: 

12 a data, 13 contiene punteros indirectos, 14 doble indirecto, 15 triple indirecto 

# 17/10/2019

**Inodo**: estructura indexada en la que normalmente no cabe el archivo, pero se resuelve apuntando a otros inodos, inodo no es suficiente para guardar toda la información, 

**Algoritmos de compresión**: 

**Sin perdida**, elimina datos redundantes, reducen bits; Con perdida: reducen bits y cuando se descomprime no se obtiene el original; La compresión es útil porque reduce el uso de almacenamiento y optimiza el tiempo de transferencia 

**Compresión con perdida**, Información original no se puede volver a generar en la descompresión, cuando se usan algoritmos con perdida se usan aproximaciones no exactas del contenido original, tecnologías bien diseñadas normalmente reduce el nivel de degradación del producto final, se usa normalmente en compresión de multimedia, como en streaming;  

**Algoritmos sin perdida**: 

Permite reconstruir la data perfectamente después de la descompresión, la idea del huffman code, asigna códigos binarios lo más corto posible a aquellos caracteres que se presentan más frecuentemente, obtener estadísticas de los símbolos y esos se organizan en una lista de acuerdo a la probabilidad que aparezcan en el documento, además construye un árbol, si la lista solo contiene un nodo, si no selecciona los primeros nodos con la menor probabilidad que aparezca, luego toma los primeros nodos y junta los dos primeros nodos que están de primeros y crea nuevos nodos  

En descompresión se recorre el código y se maneja con el árbol binario. 
