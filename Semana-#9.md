# 17/9/2019
**Observer**: define una dependencia de uno a muchos, todos los objetos que apuntan a ese objeto solicita más información, aplica cuando una abstracción tiene dos aspectos: un objeto depende del otro y o importa cuantos sean, cuando hay objetos que dependan unos de otros, de uno a muchos y el uno no sabe cuántos lo apuntan y los que apuntan tampoco sabe cuántos otros son. Consecuencias desacopla el sujeto del objeto y permite comunicación masiva. 

**Cadena de responsabilidad**: evitar el acoplamiento entre el que envía y el que recibe esa solicitud, cuando un cliente envía esa solicitud, esa solicitud se propaga por la cadena, uno a muchos donde cualquiera puede atender esa solicitud, se aplica cuando más de un objeto puede atender una solicitud, consecuencias: elimina el acoplamiento, distribuir responsabilidades entre los objetos, existe la posibilidad que un objeto no sea entregado. 

Como seleccionar un patrón de diseño, no forzar las cosas, preguntarse qué queremos resolver, que cosas podrían cambiar después de manera que no tenga que cambiar el diseño  

**Calidad en Software ** 

QA, QC, Testing  

**Calidad en el proceso**: QA: aseguramiento de la calidad: asegurar el proceso de desarrollo es adecuado y que tiene como objetivo garantizar que se cumplan los objetivos del sistema/producto. 

**Calidad en el producto**: QC: control de calidad, diseñadas para evaluar el producto que se está diseñando 

**Testing**: una de las actividades para control de calidad, se incluye en QC. 

**QA**: proceso, auditoria 

**QC**: productos, testing 

**ISO**: define calidad conforme a la cantidad de requerimientos que cumple. Requerimientos funcionales:(que debe hacer) algo que deba poder realizar el producto realizado, no funcional: atributos de calidad, como deben funcionar los requerimientos funcionales (como debe hacerlo). 

ISO/IEC 9126-1 (QC) 

**Divide en 4 partes**: calidad, métricas internas, externas, calidad usando métricas, enfocado en el producto no en el proceso. define atributos internos y externos de calidad, internos: atributos estáticos: dentro del software, atributos externos: como el software se comporta frente a distintas circunstancias  

**calidad externa e interna**: Funcionalidad: que funcione; confiabilidad: sistema opere en forma normal, aunque las condiciones nos sean las adecuadas; usabilidad: que tan entendible es el sistema; eficiencia: cuantos recursos utiliza; mantenibilidad: capacidad de mantenimiento; portabilidad: como pueda ser trasladado de un ambiente a otro Windows**->**Linux. 

Pensar en mantenibilidad, permite que el software no se vuelva un monstruo 

Testing busca identificar errores, y se deja para el final, si no prueba su código se expone a errores,  

Cuando da pereza hacer pruebas lo mejor es realizar el código de las pruebas antes del código real, black box **testing**: encontrar circunstancias donde el programa no da los resultados necesarios, y normal mente se realizan por fuera del software sin ver su código, aunque no se sabe cómo esta implementado, se realizan pruebas en los que se evalúa su entrada y su salida nada más; maximizar la cantidad de errores posibles conforme a la mayor cantidad de casos de prueba 

**White box testing**: se intenta probar la mayoría del código y se busca probar todos los posibles flujos del programa 

**Testing**: pruebas unitarias, pruebas de integración, pruebas de componentes, pruebas del sistema 

**Unit Testing**: pruebas de White box, permite mejorar la calidad del código por medio de pruebas de caja blanca, es una pieza de código que invoca otras piezas para saber si funciona o no (método), deben ser: 

automatizadas y repetibles, fáciles de implementar, cualquier persona puede ejecutarlas, deben ser tan fáciles como un click, y ejecutarse rápidamente 

(Cpp unit) c++ unit testing 

Cuando se ve rigidez: dificultad un software a cambios, fragilidad: tendencia de un software a dañarse con un simple cambio, inmovilidad: parte de un sistema podría ser utilizada, pero soltarla de donde esta es complicado y riesgoso, viscosidad: es más fácil hacer las cosas mal que hacerlas bien, complejidad innecesaria: contiene elementos que son inútiles, repetición innecesaria: código que repito en varios lugares que podría implementar en un solo lugar, opacidad: difícil de entender y no expresa su intención real.  

# 19/9/2019

### Técnicas de diseño de algoritmos 

**Algoritmos geneticos**: Jhon Henry Holland, están inspirados en los procesos bilógicos de evolución, GAs son heurísticos y adaptativos, puede tener resultados diferentes según la entrada, utiliza el factor de las búsquedas random para optimizar problemas, no es completamente random, mezcla un factor de random con información histórica, simular el proceso de selección natural, encontrar una representación genética, escoger o elaborar una función de fitness para buscar el dominio de la solución, algunos conceptos importantes: células con cadenas de ADN, que contiene cromosomas que son conjuntos de  genes, genotipos conjunto de genes que dan una característica en especial,  reproducción, combinación de genes de los padres, mutación: errores durante la reproducción, Fitness: que tanto puede reproducirse antes de morir, sobrevive el que tenga un mejor fitness 

**Como funciona**:  

Con una población random, y s elama primera generación, además se calcula el fitness a cada individuo (fitness: aptitud), de cada generación se selecciona los mejores individuos basado en el fitness, esos mejores se combinan entre ellos y se obtienen nuevos individuos, otros con menos fitness se descartan 

* Cuando se detiene: 

Se alcanza la mayor cantidad de generaciones, no hay cambio en el material genético de la población, hasta que se encuentre la solución, podría pasar que nunca se encuentre una generación  

* Que es un individuo: Una posible solución  

* Población: grupo de individuos  

* Espacio de búsqueda: todas las posibles soluciones que se pueden evaluar. 

* Cromosoma: identificador de un individuo 

* Rasgo: aspecto asociado a un individuo 

* Genoma: colección de cromosomas en un individuo 

* Representación de los individuos: Representación de la solución son cadenas de bits 

Intente usar representaciones de tamaño fijo, se puede facilitar la reproducción 

**Vector de bits:  **

Arreglos que guardan bits, no desperdicia espacio, el tipo bit no existe en algunos lenguajes de programación, se trabaja con mayores datos 

**Fitness Function **

Se define sobre la representación genética, mide la calidad de una solución dada, define cual solución tiene más probabilidades de sobrevivir y reproducir. 

Primero se crea una población inicial, proceso de selección (mejor fitness), reproducción en pares (crear nuevos individuos), mutación o inversión a los ya cruzados, introducirlos a la población como nueva generación.  

Población inicial se genera completamente random, el tamaño depende del problema, usualmente cientos y miles. 

**Selección**: a partir de fitness 

**Reproducción**: cruce, mutación e inversión  

**Mutación e inversión**: deben ser de probabilidad baja y la inversión debe ser de probabilidad aún más baja  

**Mutación**: selecciona un bit random y le pone un 1 

En la inversión se le cambian los 0 por 1 y 1 por 0 en una parte especifica de la cadena. 