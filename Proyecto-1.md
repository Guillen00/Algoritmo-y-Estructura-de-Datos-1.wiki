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
^ Un botón que inserte la imagen
^ Un botón que muestre la ventana secundaria (Tabla de la verdad)
^ Un botón que guarde el circuito que se diseño y lo agregue a la lista de elementos 
^ Radiobotton que al seleccionar se dibuje o se borre lo que el usuario quiera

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
![Diagrama de clases proyecto 1](https://user-images.githubusercontent.com/47611671/65306360-67f5d780-db42-11e9-99dc-3c56db5fff49.png)


# Descripción de las estructuras de datos desarrolladas.  

Para la aplicación utilizamos varias estructuras de Datos para su desarrollo,una de ellas es las listas ,las cuales en el código utilizamos arraylist para varias funciones como almacenar entradas ,salidas ,manejo de nodos ,enlaces y trafico de datos.
Estructura de árbol también se implementa , en el momento de crear la tabla debemos valorar el orden de las compuertas para obtener la combinación correcta ,a su misma forma manejamos coordenadas ,y datos en variables.
El vector es similar a un array, la diferencia estriba en que un vector crece automáticamente cuando alcanza la dimensión inicial máxima. Además, proporciona métodos adicionales para añadir, eliminar elementos, e insertar elementos entre otros dos existentes, se implementa en el manejo de nodos y enlaces.

# Descripción detallada de los algoritmos desarrollados.

Utilizamos logaritmos en la creación de la tabla,para esta necesitamos los datos que son ingresados en las entradas de las compuertas ,dependiendo del tipo de compuerta se realiza la operación lógica detallada al final con una imagen ,luego de hacer esto ,se obtienen las salidas las cuales se almacenan en una lista ,y estas son las entradas de las próximas compuertas conectadas a ella ,el algoritmo se repite hasta el punto donde la salida no es una entrada o donde se pone el lector de datos,para la tabla se ignora el valor de la entrada y salida pero si se consideran la cantidad de entradas para sacar las posibles combinaciones que puede tener ese circuito y sus respectivos resultados.

![1_Compuertas_logicas_digitales](https://user-images.githubusercontent.com/47611671/65310425-844a4200-db4b-11e9-949a-02cc2b330dd6.jpg)

# Problemas encontrados en forma de bugs de ​github​: 
* Inserta imagen ,y la siguiente cambia la anterior teniendo dos imágenes iguales 