**Introducción**

En el presente capitulo se tiene por objetivo dar a conocer cómo se implementaron los frameworks de medición de consumo energético, para ello se expondrán las tecnologías utilizadas por cada uno de los frameworks así como también la estrategia de combinación de los frameworks en un solo programa. Otro punto importantes la visualización de cómo se realizaron los experimentos, dado que se contó con varias aplicaciones desarrolladas en el lenguaje Java, el cual es utilizado en el 100% de las aplicaciones medidas, toda esta documentación se presenta a continuación.

**Implementación**

Para la fase de implementación se utilizó como lenguaje de desarrollo Java, esto debido a que es un lenguaje muy completo el cual, con la ayuda de algunas librerías, como lo es JNI, se puede ejecutar código nativo, además dentro del desarrollo de la aplicación se hace uso de comandos bash los cuales sirven como complemento de la solución desarrollada, dado que si bien los frameworks utilizados son desarrollados en su mayoría en Java y C, para la unión de todos estos frameworks se da gracias a bash, dado que es un procesador de comandos bastante potente, pero también es bastante liviano a la hora de ejecutar su operaciones, por lo que es de vital importancia dado que se desea tener poco 'ruido' en los datos, ya que este 'ruido' es ocasionado por cualquier otro software o servicio que se ejecuta al momento de las mediciones.
Dentro del desarrollo de la solución que integra los frameworks de medición tambien se utiliza SwingWorkers, los que ayudan a la ejecución de varios frameworks de manera paralela, estos swing workers actúan creando un nuevo hilo de ejecución, para evitar que se paralice la aplicación hasta que la medición termine, la forma en cómo trabaja SwingWorker se lo puede apreciar en la siguiente figura 1

![](https://github.com/Practicum42-MP-20201/actividad5-apartadodesarrollo-retorres9/blob/master/worker1.gif)

Figura 1: Comparación entre ejecución normal y ejecución con SwingWorker
Como se puede apreciar en la Figura 1, una ejecución normal llega a congelar la interfaz hasta que el método que se haya ejecutado termine de procesar, pero con swingworker se crea una especie de hilo que permite ejecutar cualquier método evitando que se congele la interfaz.
Anteriormente se habló de SwingWorker, que basicamente sirve para evitar el congelamiento de la interfaz mientras se ejecuta una operación, este congelamiento es de importancia dado que dentro de la solución desarrollada se tuvo como objetivo permitir ver cómo se da el consumo energético en tiempo real, además se da un control al usuario para que este pueda detener o reiniciar los servicios de los frameworks sin que este tenga que esperar a que se termine de ejecutar la medición para poder hacer una nueva.

**Estrategia de Combinación de Frameworks**

En este apartado se pretende dar a conocer cómo fue que se integraron los frameworks en una sola aplicación, para ello a continuación se muestra cómo es que se llegó a una solución para dicho problema.
Para la integración de los frameworks se utilizó bash, que es un procesador de comandos para el Sistema Operativo Linux, bash es altamente utilizado por las personas que utilizan linux debido a su potencia y facilidad con la que se pueden realizar distintas acciones con un simple comando, es por ello que dentro de la solución desarrollada en Java, se ejecutan scripts bastante sencillos hechos en bash, ya que estos pueden ejecutar todo tipo de aplicaciones, en este caso aplicaciones Java y C, esta facilidad de ejecutar varios programas desarrollados en distintos lenguajes hizo que se eligiera a bash para ejecutar los frameworks de medición
