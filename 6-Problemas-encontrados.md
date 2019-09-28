### Problema con las conexiones entre compuertas

Las conexiones entre las compuertas fue el mayor problema que se presentó durante la elaboración del proyecto, ya que a pesar de intentar crear las conexiones de diversas maneras, nunca se logró dar con una solución correcta o que al menos lograra que las compuertas pudieran verificar cuantos inputs tenían conectados y de esta manera calcular su salida.

### Soluciones que se intentaron implementar

- **Pasar un Id a los botones que general las compuertas**

  En un principio se intentó crear un identificador para cada compuerta, este se trae desde el momento en el que el usuario clickea el botón de la compuerta que desea seleccionar y al momento de generar la compuerta y determinar cual sería la lógica que tendría internamente para determinar la salida, se determinaría por medio del ID.
Esta opción se terminó no funcionó ya que al momento de determinar la clase de la lógica interna, no era posible determinar exactmente el tipo de lógica ya que podía variar entre todos los tipos de compuerta.

- **Generar un identificador dentro de la clase GraphicGate**

  Posteriormente se intetó crear el identificador directamente en la clase que grafica y que se encarga de crear y graficar conexiones, pero realmente se tuvo el mismo resultado que el priemr punto, pueto que no era posible determinar el tipo de clase al que pertenecería la lógica interna (o al menos no descbrí la lógica necesaria para ello)

- **Crear un Abstract Factory para las compuertas**

  Se intentó también implementar un abstract factory, pero esto complicó aun más la situación ya que la implementación de este patrón es un poco complicada en un principio, y si aun se tenía el problema de las clases de fondo, lo hacía aun más complejo.

### Conclusión
El problema tal vez se pudo haber solucionado de otras maneras, como la no implementación de clases y en su lugar haber determinado la lógica interna directamente en la clase de GraphicGate, pero hubiera sido un exceso de código que se hubiera visto mal y no es una manera óptima de solucionar el problema. Realmente siento que este porblema se presentó por la falta de visión de mi parte y tal vez se creó la clase LogicGate mal desde un inicio y esto dificultó el resto del proceso.