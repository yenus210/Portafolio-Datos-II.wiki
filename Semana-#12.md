# 8/10/2019 

En esta clase el profesor dividió el grupo en grupos más pequeños en los cuales se debía explicar un RAID el cual fue asignado uno diferente en cada uno de los 4 grupos, se explicaron el RAID 0 por parte del profesor y el resto por cada uno de los grupos

# 10/10/2019
Quiz #6 y una actividad de realizar una tabla comparativa entre RAIDs

**RAID**: arreglo redundante de discos independientes 

**RAID 0**: no tiene paridad, no tiene mirroring, no tiene redundancia (capacidad de un sistema de reponerse a errores), mejora en rendimiento (se puede accesar simultáneamente a ambos discos) además permite espacio adicional de almacenamiento, necesita mínimo 2 discos  

**RAID 1**: Mirroring, no paridad, no striping, al menos 2 discos 

**RAID 2**: No se usa normalmente, striping en bit, los discos rotan simultáneamente, incorpora bit de paridad en discos por aparte en al menos uno de paridad 

**RAID 3**: Striping a nivel de byte, tiene discos específicamente para paridad, todos deben rotar sincronizadamente, no se usa comúnmente 

**RAID 4**: Striping a nivel de bloque, discos de paridad dedicada, es equivalente al raid 5, todos los discos de manera independiente, I/O pueden ejecutarse de forma paralela 

**RAID 5**: Striping a nivel de bloque, paridad distribuida, provee redundancia, es decir, aunque un disco falle, lee rápido, escribe lento por calcula paridad, total espacio disponible, ((total disk –1) *disco duro más pequeño), entre más dispositivos es más eficiente, con la garantía de no perdida; provee redundancia pero afecta la velocidad ya que cada vez que se lee esa información se debe ir a reconstruirla, técnica XOR para reconstruir datos y crear parity

**RAID 6**: Striping bloque, doble paridad, tolerancia a fallos 

## Tabla de comparación entre RAIDs
![raid](https://github.com/yenus210/Portafolio-Datos-II/blob/master/ComparacionRAID.png)