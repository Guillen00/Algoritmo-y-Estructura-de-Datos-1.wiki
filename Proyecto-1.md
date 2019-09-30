A continuación se explicará el problema, se debe crear una aplicación ,que su función principal sea la creación de circuitos lógicos construidos con compuertas lógicas , estas deben conectarse con entradas de ceros y unos para obtener un valor en la salida,estas se pueden mover en cualquier posición del panel , conectarse dibujando una linea,las entradas se identificaran con una i más el número de la entrada ,igualmente las salidas con una o más el número de salida ,además deberá mostrar una tabla de la verdad con las diferentes combinaciones que se puedan obtener en este circuito, dicho programa deberá ser realizado en Java ,y con un repertorio de compuertas lógica que están fijas y luego se le puede añadir un nuevo circuito creado por el usuario que pueda tener a mano y usar cuando este disponga.

➔Lista de features e historias de usuario identificados de la especificación 
 
* Tener una ventana principal en donde se desarrolle la aplicación 
* Tener botones de la interfase para la interacción con el usuario
* Visualizar una ventana secundaria donde se muestre la Tabla de la verdad
* Dibujar en la pantalla para unir los circuitos
* Elemento seleccionado en la lista al apretar botón ingrese imagen de la compuerta deseada 
* Conectar Compuertas lógicas con lineas
* Lógica de la tabla de la verdad tenga sentido con el circuito hecho 
* Guardar nuevo circuito creado por el usuario para usarlo en futuras situaciones  
* Mover imagen en el panel para poner donde se quiera

➔ Distribución de historias de usuario por criticalidad 

1. * Tener una ventana principal en donde se desarrolle la aplicación 
2. * Tener botones de la interfase para la interacción con el usuario
3. *  Elemento seleccionado en la lista al apretar botón ingrese imagen de la compuerta deseada
4. * Dibujar en la pantalla para unir los circuitos
5. * Mover imagen en el panel para poner donde se quiera
6. * Conectar Compuertas lógicas con lineas
7. * Visualizar una ventana secundaria donde se muestre la Tabla de la verdad
8. * Lógica de la tabla de la verdad tenga sentido con el circuito hecho 
9. * Guardar nuevo circuito creado por el usuario para usarlo en futuras situaciones

➔ Plan de iteraciones que agrupen cada bloquede historias de usuario de forma que se vea un desarrollo incremental  

Principal | Secundarias |Terciarias 
                              
1. * Tener una ventana principal en donde se desarrolle la aplicación 
2. * Tener botones de la interfase para la interacción con el usuario
3.        * Elemento seleccionado en la lista al apretar botón ingrese imagen de la compuerta deseada
4.        * Dibujar en la pantalla para unir los circuitos
5.        * Mover imagen en el panel para poner donde se quiera
6.        * Conectar Compuertas lógicas con lineas
7.                      * Visualizar una ventana secundaria donde se muestre la Tabla de la verdad
8.                      * Lógica de la tabla de la verdad tenga sentido con el circuito hecho 
9.                      * Guardar nuevo circuito creado por el usuario para usarlo en futuras situaciones


➔ Descomposición de cada user story en tareas.  

1. * Tener una ventana principal en donde se desarrolle la aplicación 
^ Diseñar una interfase agradable para el usuario
^ Insertar todos los elementos necesarios para cada característica y función que tendrá el programa,como botones, lista,panel ,radiobotton e imagenes
 
2. * Tener botones de la interfase para la interacción con el usuario
^ Lista que selecciona la compuerta 
^ Un botón que muestre la ventana secundaria (Tabla de la verdad)
^ Un botón que guarde el circuito que se diseño y lo agregue a la lista de elementos 
^ Radiobotton que al seleccionar se dibuje o se seleccione lo que el usuario quiera

3. *  Elemento seleccionado en la lista al apretar botón ingrese imagen de la compuerta deseada
^ Tener una lista con elementos principales (compuertas lógicas)
^ Crear un método que agarre el valor seleccionado y muestre la compuerta de lo seleccionado 
^ Crear un Drag and Drop para manejar la inserción de la imagen

4. * Dibujar en la pantalla para unir los circuitos
^ Manejar la creación de lineas para lograr unir los nodos que conforman las compuertas
^ Solo dibuja sobre las entradas y salidas ,fuera de eso no queremos que funcione

5. * Mover imagen en el panel para poner donde se quiera
^ Usar el MouseListener para controlar los elementos en el panel y así moverlos ,pero con la excepción de que solo se moverá cuando se inserte cuando se dibuja no se podrá mover 

6. * Conectar Compuertas lógicas con lineas
^ La entradas y salidas son nodos a los cuales se puede acceder para conectar 

7. * Visualizar una ventana secundaria donde se muestre la Tabla de la verdad
^ Gracias a un botón accedemos a ella 
^ Crear una matriz en la que se guarden los datos y así dibujar la tabla conforme a la cantidad de datos

8. * Lógica de la tabla de la verdad tenga sentido con el circuito hecho 
^ Debe reconocer las compuertas utilizadas y el orden conectado ,para crear correctamente la tabla de la verdad 

9. * Guardar nuevo circuito creado por el usuario para usarlo en futuras situaciones
^ Controlada por un botón se logra guardar las compuertas ,los nodos conectados para el momento de llamarlo de nuevo muestre todo el circuito previamente guardado


# Diagrama de Clases
![diagrama 2](https://user-images.githubusercontent.com/47611671/65847188-b99a2100-e2fd-11e9-805b-88889b5c3103.png)


# Descripción de las estructuras de datos desarrolladas.  

Para la aplicación utilizamos varias estructuras de Datos para su desarrollo,una de ellas es las listas ,las cuales en el código utilizamos arraylist para varias funciones como almacenar entradas ,salidas ,manejo de nodos ,enlaces y trafico de datos.
Estructura de árbol también se implementa , en el momento de crear la tabla debemos valorar el orden de las compuertas para obtener la combinación correcta ,a su misma forma manejamos coordenadas ,y datos en variables.
Utilizamos una matriz para poder añadir los datos a la tabla de la verdad ,a su vez el uso de nodos para la conexión de las compuertas y pasar el 1 o 0 que contiene el nodo,el guardar puntos sobres los cuales trabaja el mouse es otra forma de manejar las coordenadas.
Ademas se implementa el Patrón de Diseño de Fachada ,el cual oculta el código sin dejarlo ver para el usuario.

# Descripción detallada de los algoritmos desarrollados.

Utilizamos logaritmos en la creación de la tabla,para esta necesitamos los datos que son ingresados en las entradas de las compuertas ,dependiendo del tipo de compuerta se realiza la operación lógica detallada al final con una imagen ,luego de hacer esto ,se obtienen las salidas las cuales se almacenan en una lista ,y estas son las entradas de las próximas compuertas conectadas a ella ,el algoritmo se repite hasta el punto donde la salida no es una entrada o donde se pone el lector de datos,para la tabla se ignora el valor de la entrada y salida pero si se consideran la cantidad de entradas para sacar las posibles combinaciones que puede tener ese circuito y sus respectivos resultados.

*And: 
Se crean las compuertas AND con dos valores de medidas y como n ,numero de entradas ,envía a una lista donde se envía a otra funcion que dibuja la compuerta con sus respectivas entradas y salidas.
 
*AndShape: 
Se crean áreas para las AND a utilizar ,en la que se dibujará la compuerta
 
*CircuitSimulator: 
Se ejecuta en el main la clase Window para que inicie creando la ventana ,y se obtiene el valor seleccionado en una Jlist creada en otra clase y dependiendo de la selección se llama a crear la compuerta seleccionada
 
*CirElement: 
Mueve las coordenadas del mouse y lee estas en la pantalla
 
*Component: 
Dibuja conectores ,entradas y salidas ,contienen las listas donde se almacenan los datos de las compuertas
 
*ComponentsViewer: 
Se añaden los nombres de las compuertas a la listas ,agrega la Jlist a un panel junto a botones y etiquetas informativas.
 
*Connector: 
Crea el conector ya sea entrada o salida depende de esta entra a un método diferente mantiene el estado de la compuerta según el usuario haya puesto y se actualiza constantemente
 
*Input: 
Se crean las entradas que dan la información a las compuertas ,cambian datos de 1 a 0 y cambian de color Se configura la acción del objeto cuando se presiona con el mouse
 
*Lógica: 
Contiene toda la información de la lógica de las compuertas deprendiendo de sus entradas Los métodos son se los principales y luego se combinan para dar origen a las compuertas que son las compuertas combinadas de entre las principales
 
*Mouse; 
Contiene en su mayoría las acciones que adquiere el mouse desde lo seleccionado ,localización y en donde realizo un clic
 
*Nand: 
Se crean las compuertas NAND con dos valores de medidas y como n ,numero de entradas Se crean métodos que mandan la lógica de las compuertas y dibujan la compuerta .
 
*Node: 
Se crean los nodos ,se dibujan se añaden a lista de nodos,se utilizan para las conexiones y uniones de compuertas
 
*Nor: 
Se crean las compuertas NOR con dos valores de medidas y como n ,numero de entradas ,envía a una lista donde se envía a otra función que dibuja la compuerta con sus respectivas entradas y salidas.
 
*Not: 
Se crean las compuertas NOT con dos valores de medidas Se crean métodos que mandan la lógica de las compuertas y dibujan la compuerta .
 
*NotShape: 
Se crean áreas para las NOT a utilizar ,en la que se dibujará la compuerta
 
*Or: 
e crean las compuertas OR con dos valores de medidas y como n ,numero de entradas Se crean métodos que mandan la lógica de las compuertas y dibujan la compuerta .
 
*OrShape: 
Se crean áreas para las OR a útilizar ,en la que se dibujará la compuerta
 
*Output: 
Se crean las output ,dibuja la terminal de los circuitos ,dependiendo de como transformen las compuertas los datos ,los que llegan a la terminal será el mostrado
 
*Sheet: 
Da movimiento en el panel , tiene 2 Jradiobutton que dependiendo del seleccionado así será la acción a realizar como dibujar o agregar componentes Da un panel con lineas dibujadas de forma cuadricular
 
*TablaLógica: 
Crea una nueva ventana al accionar un botón y esta ventana contiene una tabla de la verdad , contiene todas las combinaciones posibles para el número de compuertas puestas en el panel
 
*Table: 
Tiene métodos que su funciones son, uno recibe un número decimal el cual es la cantidad de posibles combinaciones y escribe todos los números binarios hasta llegar a las n posibilidades ,otra agarra ese string y lo compara con el número de posibles combinaciones para que todos tengan la misma cantidad de dígitos y los añade a una matriz
 
*TableModel1: 
Contiene información de la tabla ,como columnas y filas ,lee la matriz en la que anteriormente se guardaron los datos y da tamaños de filas y columnas para acomodar la tabla
 
*Types: 
Es una clase especifica para la posición de lineas y conectores ,ademas da de que tipo es el conector a crear
 
*Verticalbar: 
Nos da una barra de herramientas que tiene 2 botones los cuales se pueden seleccionar y tomar así una función especifica mientras están marcados
 
*Window: 
Es la principal para la interfase utilizando en patrón de fachada ,mostrando solo una parte del código ocultando lo principal,esta clase conecta todas las clases que tienen elementos para mostrar en pantalla
 
*Wire: 
Esta clase lo que realiza es el dibujar la linea de conexión entre compuertas ,para esto conecta nodos y varia los puntos de una linea con forme se mueve el mouse.
 
*Xnor: 
Se crean las compuertas XNOR con dos valores de medidas y como n ,numero de entradas Se crean métodos que mandan la lógica de las compuertas y dibujan la compuerta .
 
*Xor: 
Se crean las compuertas XOR con dos valores de medidas y como n ,numero de entradas Se crean métodos que mandan la lógica de las compuertas y dibujan la compuerta . 
 



# Problemas encontrados en forma de bugs de ​github​: 
* No se puede encontrar la forma en la que se ingresen todas las combinaciones para dar una salida para la tabla de la verdad 