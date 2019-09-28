En esta sección de la wiki se describe **donde** fueron desarrolladas y utilizadas las estructuras y **para qué** fueron creadas en el presente proyecto. Se intentará de una descripción no muy extensa pero concreta y que defina apropiadamente cada uno de los criterios mencionados.


## Clase Node

### - Dónde:
Esta clase es una parte básica del proyecto, ya que es lo que permite posteriormente crear la clase **Linked Lists** (Listas), lo cual es un pilar de suma importancia en este proyecto

### - Para qué:
La clase Nodo es creada para dar pie a poder crear y manejar lista. A pesar de que ya el leguaje de **Java** ya trae clases para el manejo de nodos, es de suma importancia comprender exactamente lo que son y como se pueden utilizar para la creación de estructuras de datos.

## Clase LinkedLists

### - Dónde:
Esta también es otra clase básica ya que funciona a partir de los nodos creados por la clase **Node**. Y esta clase da pie a la creación de listas en el proyecto, lo que es un punto básico en el manejo de información.

### - Para qué:
A pesar de que el lenguaje de **Java** ya tiene una clase para el manejo de listas, el crear esta clase y sus métodos ayudan a reforzar la información a cerca de el funcionamiento de las lista. Crear los primeros métodos de esta clase puede ser un verdadero reto y una gran ayuda para la comprensión de la manera en la que trabajan este tipo de estructuras.

## Clase LogicGate

### - Dónde:
La clase LogicGate requiere de algunas listas para poder almacenar la información sobre conexiones y sobre los inputs que se conectan a las compuertas, por que que se requirió de la previa elaboración de la clase LinkedLists para poder crear esta clase.

### - Para qué:
LogicGate es la base para que las compuertas funcionen a un nivel lógico, el crear la compuerta, crear conexiones y transmitir valores internamente son algunas de las funcionalidades de esta clase por lo que se puede observar que es de suma importancia y es crucial para avanzar en el proyecto.

## Clase GraphicGate

### - Dónde:
Esta clase fue creada según el esquema de secuencia y criticalidad después de la clase LogicGate, y es que también esta clase necesitará manejar algunas variables del tipo LogicGate por lo que se necestia de su previa elaboración.

### - Para qué:
La clase GraphicGate es la que se encarga de graficar las compuertas en pantalla, y de llamar a los procesos necesarios para que la Lógica interna funcione de manera adecuada al momento de crear conexiones y de crear compuertas. También es  de suma importancia ya que es lo que el usuario logra ver.


