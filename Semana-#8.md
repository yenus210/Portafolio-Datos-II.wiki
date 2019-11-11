# 10/9/2019

Se hace un pequeño resumen de las clases anteriores y se continua con patrones de diseño 

## UML 
Estrecha relación con POO, que es un objeto, empaquetar datos de la clase, métodos procedimiento sobre la data, esa data se llama atributos, y se comunica con ellos por medio de mensajes 

Que es la interfaz de un objeto: 

**Encapsular**: ocultar los detalles de la implementación, el nombre de un método su entrada y su retorno es la firma del mismo 

El conjunto de firmas es la interfaz del objeto 

Un objeto tiene una clase y la clase define la implementación del objeto 

Los objetos se crean por instanciar una clase 

Cuando se crea una instancia se reserva memoria para el objeto 

**Herencia**: crear clases a partir de una que ya existe extendiendo la que ya existe, por otra parte, la clase hija solo toma los datos públicos 

**Clase abstracta**: lo que hace es crear una interfaz común para todas sus subclases, en la cual se ponen los métodos sin implementar. 

**Override / sobreescribir**: asociado a Herencia: cuando se cambia en la clase hija el método del padre 

**Overloading / sobrecarga**: cuando un método tiene diferentes datos de entrada y cantidad de parámetros diferentes y tiene el mismo nombre. 

**Polimorfismo**: Herencia + sobre escritura: dynamic binding: cuando se ejecuta una calculadora con dos instancias, las cuales tienen diferentes variables. Es decir, tratar diferentes objetos como si fueras iguales, normalmente cuando los dos son hijos de una misma clase padre 

Usted puede re usar un objeto con herencia y composición, en herencia se puede definir un objeto en términos de otro 

**Acoplamiento**: cuando una clase depende mucho de los métodos de otra clase. 

**Cohesión**: que los elementos tengan una alta relación entre ellos. 

Que es UML 

Notación formal para ingenieros en desarrollo de software, sirve para modelar el software  

Se fusionó Booch, MOO, OMT 

# 12/9/2019

Primero se realiza el quiz #4 

**Porque se modela**: porqué es una técnica de ingeniería bien aceptada, también porque ayuda a mitigar errores  

Un modelo es una simplificación de la realidad es decir una abstracción 

**UML**: funcional, objeto, dinámico cada modelo está compuesto por diagramas 

**Funcional**: casos de uso: comportamiento del sistema, subsistema, clase o componente, el intercambio de mensajes entre usuarios y las diferentes funcionalidades del sistema, descripción lógica de una parte de las funcionalidades. Include: depende de otro, cuando uno se ejecuta el otro se debe ejecutar, extend: se podría ejecutar 

**Modelado de objetos**: Diagrama de clases, también conocida como vista estática porque no contiene información del tiempo de ejecución, este diagrama captura objetos que forman parte del problema y la solución necesaria la multiplicidad. 

**Modelo de dominio**: objetos que forman parte del problema 

**Composición**: hay dependencia fuerte 

**Agregación**: Hay dependencia débil, es decir si se elimina el padre, no necesariamente se eliminan los hijos. 

**Diagrama de componentes**: diagrama de módulos del sistema, módulos de agrupamiento lógico de clases 

**Diagrama de despliegue**: los paquetes que se deben instalar para poder ejecutar 

**Dinámico**: Diagrama de secuencia: formalizar el funcionamiento dinámico del sistema. Flujo de la comunicación entre los objetos. 

The unified modelling language user guide Libro 

**Patrón de diseño**: patrón: regularidad que se puede discernir, expertos programadores reutilizan soluciones que sirvieron en el pasado, el patrón no da la solución inmediata, sino que da solo una parte de la solución, patrón de diseño: solución reutilizable general para un problema común en un contexto especifico, descripción de las comunicaciones entre objetos y clases para solucionar un problema en específico, un patrón en una buena práctica ya probada conocidos mundialmente Cada patrón tiene un nombre, problema, solución y consecuencias. 

Patrones se clasifican en dos categorías: propósito, scope: si aplica para clases u objetos 

**Creacionales**: como se crea un objeto, abstrae el proceso de instanciación, ayuda que el sistema sea independiente, oculta como se crean las instancias 

**estructural**: composición entre clases u objetos, Comportamiento: como las clases u objetos se comportan  

**Builder**: separa la construcción de un objeto complejo y hacerla por separado 

Patrones estructurales, relacionados con composición entre objetos y clases  

**Fachada**: definir una interfaz de alto nivel que unificar todos los subsistemas, por lo tanto, ya no se puede entrar directamente a los subsistemas 

**Adapter**: lograr que dos clases u objetos incompatibles trabajen en conjunto por un resultado, se aplica cunado de otra manera dos clases no pueden trabajar junta. 
