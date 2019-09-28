En esta sección de la wiki describiremos un poco más a fondo los métodos más importantes de las clases del proyecto mencionando sus **entradas**, **salidas** y una breve descripción a cerca de su **funcionamiento** dentro del programa.

## Class LinkedLists

### insert
- Entradas: 

  Object o: Objeto que se desea agregar a la lista

- Salidas: No genera salidas.

- Funcionamiento: 

  Añade un nuevo elemento al **inicio** de la lista.

### lastInsert
- Entradas: 

  Object object: Objeto que se desea agregar a la lista

- Salidas: No genera salidas.

- Funcionamiento:
  
  Añade un nuevo elemento al **final** de la lista.
 

## Class LogicGate

### connection
- Entradas: 

  LogicGate recieverGate: Compuerta a la que se está 
conectando

- Salidas: No genera salidas.

- Funcionamiento:

  Crea una conexión lógica interna entre compuertas. Cada compuerta internamente posee una lista llamada **conexiones**, la compuerta que **transmite** se añadirá a la lista de conexiones de la compuerta que **recibe**.

## Class GraphicGate

### CreateGate
- Entradas: 

  No requiere valores de entrada

- Salidas: 

  Group: retorna un **pane** de tipo **Group** el cual contiene la imagen de la compuerta y botones para outputs e inputs

- Funcionamiento: 

  Crea un nuevo grupo con todos los elementos de necesarios para el funcionamiento de una compuerta, coloca la imagen de la compuerta correspondiente y sobre ella coloca botones para los inputs y para los outputs.

### ConnectionManager
- Entradas: 

  String ID: ID para identificar el tipo de compuerta que debe crear. 

- Salidas: No genera salidas.

- Funcionamiento: 

  Se encarga de verificar si se hace una conexión presionando los botones de las compuertas, verifica que no se conecten entradas con entradas o salidas con salidas, además, se encarga de determinar cuál es la compuerta que transmite y cuál es la que recibe. Una ves que posee esta información llama al método creador de lineas.

### LineCreator
- Entradas:

  Pane window: Panel en el que se debe graficar la linea
  
  double X1: Coordenada **X** en la que inicia la linea
  
  double Y1: Coordenada **Y** en la que inicia la linea
 
  double X2: Coordenada **X** en la que finaliza la linea

  double Y2: Coordenada **Y** en la que finaliza la linea
 
- Salidas: 
  No genera salidas.

- Funcionamiento: 

  Su funcionalidad es la de graficar una línea que represente la conexión entre compuertas con las coordenadas X, Y que recibe como entradas.