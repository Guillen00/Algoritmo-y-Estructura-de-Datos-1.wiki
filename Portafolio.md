
***
                                          Algoritmo y Estructura de Datos
   Orientación de Objetos 
Definiciones:

Objetos: Existen simples y compuestos, los simples no se pueden dividir más, y los complejos están formados por objetos simples y varios compuestos menores.

Clase: Se hace referencia a un molde, una base estructurada la cual define características y métodos para este.

Métodos: Son las acciones o a lo que llamamos funciones, los métodos son lo que se va a realizar y como se va a realizar una determinada función. 

Atributos: Estos son las características, de cierta forma, físicas que le dan valor o desempeño a un objeto, como el color, tamaño, etc.

Paradigma Funcional: Es un modelo matemático que se basa en realizar la lógica matemática y sus diferentes funciones. Eje: F#

Paradigma Imperativo: consiste en determinar qué datos son requeridos para el cálculo, asociar a estas direcciones de memoria y efectuar, paso a paso, una secuencia de transformaciones en los datos almacenados de forma tal que el estado final represente el resultado correcto. Eje: C, C++

Paradigma Lógico:  Son un conjunto de hechos y reglas, unifica términos, utiliza las reglas de la lógica para inferir conclusiones a partir de datos. Eje: Prolog, ALF, CLP

Paradigma Orientado a Objetos:  Los objetos manipulan los datos de entrada para obtener datos de salida más precisos, puede hacer uso de librerías o incluso de crearlas. Eje: Java, C++, C#

A estos objetos se le dan atributos y comportamientos como los siguientes:

Abstracción:  Denota características básicas, dando al observador una estructura definida, pero sin dejarlo ver las funciones principales y detalladas del objeto, también métodos o funciones pueden ser abstraídos.

Encapsulamiento: Significa reunir todos los elementos que pueden considerarse pertenecientes a una misma entidad, al mismo nivel de abstracción, o sea ocultar ciertas cosas.

Polimorfismo: Son comportamientos diferentes, asociados a objetos distintos, pueden compartir el mismo nombre y al llamarlos por ese nombre se utilizará el comportamiento correspondiente al objeto que se esté usando.

Herencia:  Los objetos heredan las propiedades y el comportamiento de todas las clases a las que pertenecen, estos pueden compartir su comportamiento con otras clases.

Modularidad:  Es dividir una aplicación en partes más pequeñas (llamadas módulos) y cada una debe ser tan independientemente posible.

Instance: Comando para especificar el tipo al que se relaciona el objeto, verifica si son del mismo tipo con true o false.
Java 

Es un lenguaje de programación orientado a objetos, crea programa con la cualidad de ejecutarse en cualquier contexto, este contiene varias facilidades como Java (lenguaje de programación), JVM (Máquina Virtual), byte Code, Java API (Clasificador de clases), JDK, IDE, entre otros.
Herramientas de Desarrollo de Java

•	SDK
•	SES
•	NEATBEANS 
•	ECLIPSE
•	JBUILDER
•	VISUAL AGE
•	VISUAL CAFÉ


                                         OPERADORES JAVA
ARITMÉTICOS /RELACIONALES /LÓGICOS /UNITARIOS /A NIVEL DE BITS /ASIGNACIÓN /CONDICIONAL
_____+____________<__________&&_________+__________&________________= ___________? :
_____-____________<=_________||_________-__________|________________+=	                    
_____*____________>__________!__________++_________^________________-=	
_____/____________>=____________________--_________<<_______________*=	
_____%____________!=____________________~__________>>_______________/=	
__________________==____________________!__________>>>______________%=	
____________________________________________________________________<<=	
____________________________________________________________________>>=	
____________________________________________________________________>>>=	
_____________________________> _____________________________________&=	
____________________________________________________________________|=	
____________________________________________________________________^=	

Modificadores de acceso

    La misma clase/Otra clase del mismo paquete/Subclase de otro paquete/Otra clase de otro paquete

public	    X	        X	                      X	                   X
protected   X	        X	                      X	         
default	    X	        X		
private	    X			


Lista de tipos de datos primitivos del lenguaje Java

Tipo	|Tamaño	Valor mínimo	         |Valor máximo

*byte	|8 bits	        |-128	                 |127
*short	|16 bits	|-32768	                 |32767
*int	|32 bits	|-2147483648	         |2147483647
*long	|64 bits	|-9223372036854775808	 |9223372036854775807
*float	|32 bits	|-3.402823e38	         |3.402823e38
*double	|64 bits	|-1.79769313486232e308	 |1.79769313486232e308
*char	|16 bits	|'\u0000'	         |'\uffff'

Algunos comandos de Java

•	if
•	if-else
•	nested-if
•	if-else-if
•	switch-case
•	jump – break, continue, return
•	Array
•	Vector

El labor de programador es muy amplio ,tienen mil características ,pero se resumen en dos tipos , programadores profesionales y empíricos, una comparación común , el profesional hace las cosas de una forma profesional ,más detallada ý siguiendo estándares para hacer el código más efectivo y luego esta el empírico el cual hace un código o un trabajo donde sirve pero no de una manera completa o no cuenta con los conocimientos necesarios ,el punto es uno es un trabajo que detalla hasta lo más profundo y el otro solo muestra lo básico .
UML Lenguaje de Modelar  
Un lenguaje que se centra en el sistema gráfico, ayuda a comunicar el sistema con la interfase, a visualizar y controlar todo lo relacionado con la interacción de va a tener el usuario con el sistema.
 

Patrones de Diseño

Los patrones de diseño son unas técnicas para resolver problemas comunes en el desarrollo de software y otros ámbitos referentes al diseño de interacción o interfaces, cada problema es único pero se puede encontrar un patrón común ,además es una solución reutilizable.
  
Patrón de diseño:

El proceso de creación, es un patrón para crear objetos e instancias.
Singleton es un patrón de diseño de creación que le permite asegurarse de que una clase tenga solo una instancia, al tiempo que proporciona un punto de acceso global a esta instancia, hace referencia al mismo objeto.
 
Método de fabrica es un patrón de diseño de creación que proporciona una interfaz para crear objetos en una superclase, pero permite que las subclases alteren el tipo de objetos que se crearán esa super clase seria como la fabrica central la cual hace uso de sus subclases.
  









Patrones estructurales

Estos patrones explican cómo ensamblar objetos y clases en estructuras más grandes mientras mantienen estas estructuras flexibles y eficientes.

Facade unifica la interfase del sistema y oculta cosas importantes, dejando que la fachada ejecute una función, los clientes que usan la fachada no tienen acceso al subsistema.
 

Adapter es un patrón de diseño estructural que permite la colaboración de objetos con interfaces incompatibles, convierte la interfase de una clase a otra interfase de clientes, transforma o pasa de una clase a otra adaptando el código.
    



Patrones de comportamiento
Estos patrones se refieren a algoritmos y a la asignación de responsabilidades entre objetos.

Observador es un patrón de diseño de comportamiento que le permite definir un mecanismo de suscripción para notificar a varios objetos sobre cualquier evento que le suceda al objeto que está observando.
 

Arquitectura de Patrones 
Modelo-vista-controlador (MVC) es un patrón de arquitectura de software, que separa los datos y la lógica de negocio de una aplicación de su representación y el módulo encargado de gestionar los eventos y las comunicaciones. Para ello MVC propone la construcción de tres componentes distintos que son el modelo, la vista y el controlador.
 


Tipo de Datos Abstractos 
Objeto con el cual se trabaja, se edita y se lee y es de abstracción matemática, también es un conjunto de datos u objetos al cual se le asocian operaciones. El ADT provee de una interfaz con la cual es posible realizar las operaciones permitidas, abstrayéndose de la manera en cómo estén implementadas dichas operaciones. Esto quiere decir que un mismo ADT puede ser implementado utilizando distintas estructuras de datos y proveer la misma funcionalidad.
Tipo de datos:
•	Entero
•	Reales
•	Booleanos 
Algunas tienen operaciones asociadas:
•	Add
•	Remove
•	Contains 

¿Como se implementa en java?
En clases implementando ADT para seguir implementando detalles, también haciendo operaciones de ADT solo llamando a los métodos de clases.
*ADT no es un concepto de orientación de objetos 
¿Qué operaciones deberían ser ADT?
Eso depende del programador, se implementa para ser cuidadoso de no exponer los detalles.

1.	Array
Es un elemento (lista), la cual su extensión tiene límite, crea una conexión perro Array no es una clase, no se puede extender su límite, pero se puede crear una nueva con un limite más alto y transferir sus datos a la nueva.

*char arrayCaracteres [];
*arrayCaracteres = new char [10];

2.	Lista enlazada 
Cada elemento es un nodo, son objetos por separados no necesitan guardan en memoria, tiene estructura dinámica el número de nodos no es reparable, los nodos tienen referencias a otros nodos, estos son puntos en una lista, tienen dirección unidireccional en este caso, pero se puede modificar a su conveniencia.
 
![image](https://user-images.githubusercontent.com/47611671/66211961-41738880-e67a-11e9-83a0-bc9ef56442de.png)

3.	Lista doblemente enlazada 
Es bidireccional cada nodo hace referencia a dos o más nodos laterales como una simple lista, pero también están conectados de vuelta, se puede devolver desde cualquier punto.

![image](https://user-images.githubusercontent.com/47611671/66211991-55b78580-e67a-11e9-9518-1d848e742ccb.png)

4.	Lista Circular 
Es la misma idea de las interiores, pero va en solo una dirección, pero con la particularidad de que el último nodo esta conectado a la cabeza, en caso de querer sustituir, agregar o eliminar solo se cambian los límites.

![image](https://user-images.githubusercontent.com/47611671/66212096-8bf50500-e67a-11e9-8263-c6fd0fa8ad75.png)

5.	Pilas (Stacks)
Son listas que solo dan acceso al último dato insertado, para acceder al siguiente se debe retirar el dato que esta sobre él, LIFO (LAST IN - FIRST OUT: el último que entra es el primero que sale) Puede servir para una búsqueda de profundidad llegar al más bajo e ir subiendo conforme analiza cada dato, tiene un rol vital en muchas situaciones, además muchos algoritmos necesitan de estas pilas.
 
![image](https://user-images.githubusercontent.com/47611671/66212168-a5964c80-e67a-11e9-9407-86aa1dc0a825.png)


6.	Cola
Similar al stack pero sigue un FIFO, utilizado en muchas situaciones de la vida abstracta ,la ideología de esta es el que esta de primero es el que recibe la acción ,como una fila para ser atendido el que esta al frente es al que se atiende y luego al siguiente ,si llega alguien nuevo se pone en l cola de la fila ,igualmente en el código ,se añaden elementos al final ,consta de 3 métodos principales, Enqueue, Dequeue, Peek.

7.	Cola de Prioridad
Es una estructura de datos especializada, muy útil y se caracteriza por darle prioridad a elementos indicados, creando una lista variable que cambia dependiendo del nuevo elemento añadido y su prioridad, para añadir o retirar se agarra el valor más prioritario. 

Algoritmos 
Un algoritmo es una secuencia de paso infinito para llegar a algo, puede resolver un problema, un poco más explicado se diría que es una relación de operaciones que se pueden realizar en un tiempo finito (realiza pasos y luego termina) y electivo.
Como su forma básica tiene una entrada y una salida, ingresa datos por la entrada y en la salida obtiene el resultado cambiado por el algoritmo.

Método de Análisis de Algoritmos 
Se determinan por el tiempo y recursos consumidos, se analiza un algoritmo con el fin de ver su funcionalidad con varias aplicaciones, también se compara con otros algoritmos para elegir al más efectivo.
Se pueden clasificar y ver su dificultad, ver cuáles son sus parámetros y hasta que punto es efectivo luego de entender el algoritmo y lograr implementarlo, se puede predecir su desempeño, hay ciertos factores que afectan a un algoritmo como los siguientes:
•	Sistema Operativo 
•	Compilador
•	Lenguaje de Programación
•	Sistema del Computador (CPU, Memoria, Disco Duro)
•	  Desarrollador 
•	Tamaño de Entrada 
•	Aplicaciones corriendo en el computador 
Características de interés para comparar algoritmos 
•	Tiempo (Implementado)
•	Espacio (Disco, memoria)
•	Banda Ancha de Conexión 
•	Espacio en Disco
•	Dispositivos Periféricos
•	Cualquier recurso del computador 
Complejidades se clasifican en problemas computacionales acorde a su dificultad y Tiempo y Espacio (Almacenamiento)
Complejidad de Tiempo
•	Clasifica con forme al tiempo de un algoritmo 
•	Representa el algoritmo como un tamaño de entrada 
•	Enfocado en dominar operaciones, primitivas o muy complejas 
•	Es estimado por el conteo de instrucciones elementales 
•	Analiza el crecimiento de rango de una función 
¿Que es tiempo?
-Real, reloj, CPU Time Numero de instrucciones ejecutadas.
Velocidad de reloj 
-Frecuencia en la cual el CPU corre
-Se mide en Hertz o GigaHertz
-Tiene ciclos de tiempo 
Comportamiento de CPU
-Ciclos por instrucciones 
-Instrucciones por ciclos 
-Instrucciones por segundo 
-Instrucciones elementales vrs Instrucciones Compuestas 
Las instrucciones elementales siempre toman el mismo tiempo y este tiempo es independiente al tamaño de entrada.
Las Instrucciones compuestas, como su nombre lo dice están compuestas de instrucciones elementales.
Instrucciones de tiempo constante 
•	Operadores de Aritmética Básica (+ , - , / , % , ^ )
•	Operadores bitwise( <<, >> )
•	Operadores Logicos ( == , != , and , or , ~ , … )
•	Jumps (returns values , method calls , ….)
•	Asignaciones (acceso a la estructura)
Best, worst and average 
Se puede manejar el mejor escenario el peor y el escenario medio, es más eficiente pensar en el peor escenario para no confiarse de que todo funciona correctamente siempre pensar en que pasa en tal situación para hacerlo más efectivo.
Tiempo constante para operaciones constantes, se asigna valores a alguna variable, inserta el elemento en un array, revierte le valor para una tabla hash con una llave, Determina si el numero binario es siempre impar.

#Función logarítmica 
Incrementa el tiempo en n veces 
Ejemplos comunes son:
Búsqueda binaria e insertar o eliminar un elemento en un grupo 

#Lineal
El tiempo será igual con cualquier valor 
Ejemplo Encontrando in elemento en una colección o en un árbol desbalanceado
For sencillo incrementa en 1

#Tiempo logarítmico
Buen comportamiento para largos datos 
Ejemplos Heapsort, Merge sort, Quick sort 
For incrementa *2

#Tiempo Cuadratico
Búsqueda lineal en una matriz 
Tiempo de complejibilidad de Quicksort puede ser alto

#Insertion sort
2 For sencillos incrementando en 1

#Métodos de Ordenamiento


#Notación Big- O

-El trabajo puede ser calculado como función de tamaño de entrada del algoritmo.
-Es posible expresar una aproximación de esta función usando notación matemática llamada Orden de Magnitud o Big-O

#Insertion Sort

Este es uno de los métodos más sencillos. Consta de tomar uno por uno los elementos de un arreglo y recorrerlo hacia su posición con respecto a los anteriormente ordenados. Así empieza con el segundo elemento y lo ordena con respecto al primero. Luego sigue con el tercero y lo coloca en su posición ordenada con respecto a los dos anteriores, así sucesivamente hasta recorrer todas las posiciones del arreglo. Este es el algoritmo:

Procedimiento Insertion Sort
Este procedimiento recibe el arreglo de datos a ordenar a[] y altera las posiciones de sus elementos hasta dejarlos ordenados de menor a mayor. N representa el número de elementos que contiene a[].


![image](https://user-images.githubusercontent.com/47611671/67399516-99aaf580-f569-11e9-98dd-627992ffe200.png)

 
#Código 

// Java program for implementation of Insertion Sort 
class InsertionSort { 
    /*Function to sort array using insertion sort*/
    void sort(int arr[]) 
    { 
        int n = arr.length; 
        for (int i = 1; i < n; ++i) { 
            int key = arr[i]; 
            int j = i - 1; 
  
            /* Move elements of arr[0..i-1], that are 
               greater than key, to one position ahead 
               of their current position */
            while (j >= 0 && arr[j] > key) { 
                arr[j + 1] = arr[j]; 
                j = j - 1; 
            } 
            arr[j + 1] = key; 
        } 
    } 
  
    /* A utility function to print array of size n*/
    static void printArray(int arr[]) 
    { 
        int n = arr.length; 
        for (int i = 0; i < n; ++i) 
            System.out.print(arr[i] + " "); 
  
        System.out.println(); 
    } 
  
    // Driver method 
    public static void main(String args[]) 
    { 
        int arr[] = { 12, 11, 13, 5, 6 }; 
  
        InsertionSort ob = new InsertionSort(); 
        ob.sort(arr); 
  
        printArray(arr); 
    } 
}

#Selection Sort

El método de ordenamiento por selección consiste en encontrar el menor de todos los elementos del arreglo e intercambiarlo con el que está en la primera posición. Luego el segundo más pequeño, y así sucesivamente hasta ordenar todo el arreglo.


arr [] = 64 25 12 22 11

// Encuentra el elemento mínimo en arr [0 ... 4]
// y colocarlo al principio
11 25 12 22 64

// Encuentra el elemento mínimo en arr [1 ... 4]
// y colocarlo al comienzo de arr [1 ... 4]
11 12 25 22 64

// Encuentra el elemento mínimo en arr [2 ... 4]
// y colocarlo al comienzo de arr [2 ... 4]
11 12 22 25 64

// Encuentra el elemento mínimo en arr [3 ... 4]
// y colocarlo al comienzo de arr [3 ... 4]
11 12 22 25 64

#Código

// Java program for implementation of Selection Sort 
class SelectionSort 
{ 
    void sort(int arr[]) 
    { 
        int n = arr.length; 
  
        // One by one move boundary of unsorted subarray 
        for (int i = 0; i < n-1; i++) 
        { 
            // Find the minimum element in unsorted array 
            int min_idx = i; 
            for (int j = i+1; j < n; j++) 
                if (arr[j] < arr[min_idx]) 
                    min_idx = j; 
  
            // Swap the found minimum element with the first 
            // element 
            int temp = arr[min_idx]; 
            arr[min_idx] = arr[i]; 
            arr[i] = temp; 
        } 
    } 
  
    // Prints the array 
    void printArray(int arr[]) 
    { 
        int n = arr.length; 
        for (int i=0; i<n; ++i) 
            System.out.print(arr[i]+" "); 
        System.out.println(); 
    } 
  
    // Driver code to test above 
    public static void main(String args[]) 
    { 
        SelectionSort ob = new SelectionSort(); 
        int arr[] = {64,25,12,22,11}; 
        ob.sort(arr); 
        System.out.println("Sorted array"); 
        ob.printArray(arr); 
    } 
}

#ShellSort 

Es principalmente una variación de Insertion Sort . En el orden de inserción, movemos los elementos solo una posición adelante. Cuando un elemento tiene que moverse mucho más adelante, intervienen muchos movimientos. La idea de shellSort es permitir el intercambio de elementos lejanos. En shellSort, hacemos que la matriz se clasifique h para un gran valor de h. Seguimos reduciendo el valor de h hasta que se convierte en 1. Se dice que una matriz está ordenada en h si se ordenan todas las sublistas de cada elemento h.
 
![image](https://user-images.githubusercontent.com/47611671/67399662-c828d080-f569-11e9-825c-03a91778ab5e.png)

#Código 

// Java implementation of ShellSort 
class ShellSort 
{ 
    /* An utility function to print array of size n*/
    static void printArray(int arr[]) 
    { 
        int n = arr.length; 
        for (int i=0; i<n; ++i) 
            System.out.print(arr[i] + " "); 
        System.out.println(); 
    } 
  
    /* function to sort arr using shellSort */
    int sort(int arr[]) 
    { 
        int n = arr.length; 
  
        // Start with a big gap, then reduce the gap 
        for (int gap = n/2; gap > 0; gap /= 2) 
        { 
            // Do a gapped insertion sort for this gap size. 
            // The first gap elements a[0..gap-1] are already 
            // in gapped order keep adding one more element 
            // until the entire array is gap sorted 
            for (int i = gap; i < n; i += 1) 
            { 
                // add a[i] to the elements that have been gap 
                // sorted save a[i] in temp and make a hole at 
                // position i 
                int temp = arr[i]; 
  
                // shift earlier gap-sorted elements up until 
                // the correct location for a[i] is found 
                int j; 
                for (j = i; j >= gap && arr[j - gap] > temp; j -= gap) 
                    arr[j] = arr[j - gap]; 
  
                // put temp (the original a[i]) in its correct 
                // location 
                arr[j] = temp; 
            } 
        } 
        return 0; 
    } 
  
    // Driver method 
    public static void main(String args[]) 
    { 
        int arr[] = {12, 34, 54, 2, 3}; 
        System.out.println("Array before sorting"); 
        printArray(arr); 
  
        ShellSort ob = new ShellSort(); 
        ob.sort(arr); 
  
        System.out.println("Array after sorting"); 
        printArray(arr); 
    } 
}  



#Bubble Sort

El bubble sort, también conocido como ordenamiento burbuja, funciona de la siguiente manera: Se recorre el arreglo intercambiando los elementos adjacentes que estén desordenados. Se recorre el arreglo tantas veces hasta que ya no haya cambios. Prácticamente lo que hace es tomar el elemento mayor y lo va recorriendo de posición en posición hasta ponerlo en su lugar.

Ejemplo:

primer paso:
( 5 1 4 2 8) -> ( 1 5 4 2 8), aquí, el algoritmo compara los dos primeros elementos y cambia desde 5> 1.
(1 5 4 2 8) -> (1 4 5 2 8), Cambiar desde 5> 4
(1 4 5 2 8) -> (1 4 2 5 8), Cambiar desde 5> 2
(1 4 2 5 8 ) -> (1 4 2 5 8 ), Ahora , dado que estos elementos ya están en orden (8> 5), el algoritmo no los intercambia.

Segundo pase:
( 1 4 2 5 8) -> ( 1 4 2 5 8)
(1 4 2 5 8) -> (1 2 4 5 8), Swap since 4> 2
(1 2 4 5 8) -> (1 2 4 5 8)
(1 2 4 5 8 ) -> (1 2 4 5 8 )

Ahora, la matriz ya está ordenada, pero nuestro algoritmo no sabe si está completa. El algoritmo necesita un pase completo sin ningún intercambio para saber que está ordenado.

Tercer Pase:

( 1 2 4 5 8) -> ( 1 2 4 5 8)
(1 2 4 5 8) -> (1 2 4 5 8)
(1 2 4 5 8) -> (1 2 4 5 8 )
(1 2 4 5 8 ) -> (1 2 4 5 8 )

#Código 

// Java program for implementation of Bubble Sort 
class BubbleSort 
{ 
    void bubbleSort(int arr[]) 
    { 
        int n = arr.length; 
        for (int i = 0; i < n-1; i++) 
            for (int j = 0; j < n-i-1; j++) 
                if (arr[j] > arr[j+1]) 
                { 
                    // swap arr[j+1] and arr[i] 
                    int temp = arr[j]; 
                    arr[j] = arr[j+1]; 
                    arr[j+1] = temp; 
                } 
    } 
  
    /* Prints the array */
    void printArray(int arr[]) 
    { 
        int n = arr.length; 
        for (int i=0; i<n; ++i) 
            System.out.print(arr[i] + " "); 
        System.out.println(); 
    } 
  
    // Driver method to test above 
    public static void main(String args[]) 
    { 
        BubbleSort ob = new BubbleSort(); 
        int arr[] = {64, 34, 25, 12, 22, 11, 90}; 
        ob.bubbleSort(arr); 
        System.out.println("Sorted array"); 
        ob.printArray(arr); 
    } 
} 

#Merge Sort

El método Quicksort divide la estructura en dos y ordena cada mitad recursivamente. El caso del MergeSort es el opuesto, es decir, en éste método de unen dos estructuras ordenadas para formar una sola ordenada correctamente.
Tiene la ventaja de que utiliza un tiempo proporcional a: n log (n), su desventaja radica en que se requiere de un espacio extra para el procedimiento.
Este tipo de ordenamiento es útil cuando se tiene una estructura ordenada y los nuevos datos a añadir se almacenan en una estructura temporal para después agregarlos a la estructura original de manera que vuelva a quedar ordenada.

![image](https://user-images.githubusercontent.com/47611671/67399891-1ccc4b80-f56a-11e9-99a2-53813440f713.png)

#Código

//* Java program for Merge Sort */
class MergeSort 
{ 
    // Merges two subarrays of arr[]. 
    // First subarray is arr[l..m] 
    // Second subarray is arr[m+1..r] 
    void merge(int arr[], int l, int m, int r) 
    { 
        // Find sizes of two subarrays to be merged 
        int n1 = m - l + 1; 
        int n2 = r - m; 
  
        /* Create temp arrays */
        int L[] = new int [n1]; 
        int R[] = new int [n2]; 
  
        /*Copy data to temp arrays*/
        for (int i=0; i<n1; ++i) 
            L[i] = arr[l + i]; 
        for (int j=0; j<n2; ++j) 
            R[j] = arr[m + 1+ j]; 
  
  
        /* Merge the temp arrays */
  
        // Initial indexes of first and second subarrays 
        int i = 0, j = 0; 
  
        // Initial index of merged subarry array 
        int k = l; 
        while (i < n1 && j < n2) 
        { 
            if (L[i] <= R[j]) 
            { 
                arr[k] = L[i]; 
                i++; 
            } 
            else
            { 
                arr[k] = R[j]; 
                j++; 
            } 
            k++; 
        } 
  
        /* Copy remaining elements of L[] if any */
        while (i < n1) 
        { 
            arr[k] = L[i]; 
            i++; 
            k++; 
        } 
  
        /* Copy remaining elements of R[] if any */
        while (j < n2) 
        { 
            arr[k] = R[j]; 
            j++; 
            k++; 
        } 
    } 
  
    // Main function that sorts arr[l..r] using 
    // merge() 
    void sort(int arr[], int l, int r) 
    { 
        if (l < r) 
        { 
            // Find the middle point 
            int m = (l+r)/2; 
  
            // Sort first and second halves 
            sort(arr, l, m); 
            sort(arr , m+1, r); 
  
            // Merge the sorted halves 
            merge(arr, l, m, r); 
        } 
    } 
  
    /* A utility function to print array of size n */
    static void printArray(int arr[]) 
    { 
        int n = arr.length; 
        for (int i=0; i<n; ++i) 
            System.out.print(arr[i] + " "); 
        System.out.println(); 
    } 
  
    // Driver method 
    public static void main(String args[]) 
    { 
        int arr[] = {12, 11, 13, 5, 6, 7}; 
  
        System.out.println("Given Array"); 
        printArray(arr); 
  
        MergeSort ob = new MergeSort(); 
        ob.sort(arr, 0, arr.length-1); 
  
        System.out.println("\nSorted array"); 
        printArray(arr); 
    } 
}

#QuickSort

Al igual que Merge Sort , QuickSort es un algoritmo Divide and Conquer. Elige un elemento como pivote y divide la matriz dada alrededor del pivote seleccionado. Hay muchas versiones diferentes de quickSort que seleccionan pivote de diferentes maneras.

*1.	Elija siempre el primer elemento como pivote.
*2.	Elija siempre el último elemento como pivote (implementado a continuación)
*3.	Elija un elemento aleatorio como pivote.
*4.	Elija la mediana como pivote.

El proceso clave en quickSort es la partición (). El objetivo de las particiones es, dada una matriz y un elemento x de la matriz como pivote, colocar x en su posición correcta en una matriz ordenada y colocar todos los elementos más pequeños (más pequeños que x) antes de x, y poner todos los elementos mayores (más grandes que x) después X. Todo esto debe hacerse en tiempo lineal.
![image](https://user-images.githubusercontent.com/47611671/67399948-32417580-f56a-11e9-8630-8178c960ccc7.png)

#Código

// Java program for implementation of QuickSort 
class QuickSort 
{ 
    /* This function takes last element as pivot, 
       places the pivot element at its correct 
       position in sorted array, and places all 
       smaller (smaller than pivot) to left of 
       pivot and all greater elements to right 
       of pivot */
    int partition(int arr[], int low, int high) 
    { 
        int pivot = arr[high];  
        int i = (low-1); // index of smaller element 
        for (int j=low; j<high; j++) 
        { 
            // If current element is smaller than the pivot 
            if (arr[j] < pivot) 
            { 
                i++; 
  
                // swap arr[i] and arr[j] 
                int temp = arr[i]; 
                arr[i] = arr[j]; 
                arr[j] = temp; 
            } 
        } 
  
        // swap arr[i+1] and arr[high] (or pivot) 
        int temp = arr[i+1]; 
        arr[i+1] = arr[high]; 
        arr[high] = temp; 
  
        return i+1; 
    } 
  
  
    /* The main function that implements QuickSort() 
      arr[] --> Array to be sorted, 
      low  --> Starting index, 
      high  --> Ending index */
    void sort(int arr[], int low, int high) 
    { 
        if (low < high) 
        { 
            /* pi is partitioning index, arr[pi] is  
              now at right place */
            int pi = partition(arr, low, high); 
  
            // Recursively sort elements before 
            // partition and after partition 
            sort(arr, low, pi-1); 
            sort(arr, pi+1, high); 
        } 
    } 
  
    /* A utility function to print array of size n */
    static void printArray(int arr[]) 
    { 
        int n = arr.length; 
        for (int i=0; i<n; ++i) 
            System.out.print(arr[i]+" "); 
        System.out.println(); 
    } 
  
    // Driver program 
    public static void main(String args[]) 
    { 
        int arr[] = {10, 7, 8, 9, 1, 5}; 
        int n = arr.length; 
  
        QuickSort ob = new QuickSort(); 
        ob.sort(arr, 0, n-1); 
  
        System.out.println("sorted array"); 
        printArray(arr); 
    } 
} 

#Radix sort

El límite inferior para el algoritmo de clasificación basado en comparación (clasificación de combinación, clasificación de montón, clasificación rápida, etc.) es Ω (nLogn), es decir, no pueden funcionar mejor que nLogn.
El ordenamiento de conteo es un algoritmo de ordenamiento de tiempo lineal que ordena en tiempo O (n + k) cuando los elementos están en el rango de 1 a k.

¿Qué pasa si los elementos están en el rango de 1 a n 2 ?

No podemos usar la ordenación de conteo porque la ordenación de conteo tomará O (n 2 ), lo cual es peor que los algoritmos de ordenación basados en comparación. ¿Podemos ordenar tal matriz en tiempo lineal?
Radix Sort es la respuesta. La idea de Radix Sort es hacer una ordenación dígito por dígito comenzando desde el dígito menos significativo hasta el dígito más significativo. La ordenación por radix usa la ordenación por conteo como una subrutina para ordenar.

El algoritmo de clasificación de radix

1) Haga lo siguiente para cada dígito i donde i varía del dígito menos significativo al dígito más significativo.
…………. a) Ordene la matriz de entrada usando el orden de conteo (o cualquier orden estable) de acuerdo con el i-ésimo dígito.

Ejemplo:

lista original sin clasificar:

170, 45, 75, 90, 802, 24, 2, 66

La clasificación por el dígito menos significativo (lugar 1) da: 
[* Observe que mantenemos 802 antes de 2, porque 802 ocurrió antes de 2 en la lista original, y de manera similar para los pares 170 y 90 y 45 y 75.]

17 0 , 9 0 , 80 2 ,  2 , 2 4 , 4 5 , 7 5 , 6 6



Al ordenar por el siguiente dígito (lugar de 10) se obtiene: [* Observe que 802 vuelve a aparecer antes que 2 como 802 antes que 2 en la lista anterior.]
8 0 2, 2,  2 4,  4 5,  6 6, 1 7 0,  7 5,  9 0

La clasificación por el dígito más significativo (lugar de los 100) da:

2, 24, 45, 66, 75, 90,  1 70,  8 02

#Código 

// Radix sort Java implementation 
import java.io.*; 
import java.util.*; 
  
class Radix { 
  
    // A utility function to get maximum value in arr[] 
    static int getMax(int arr[], int n) 
    { 
        int mx = arr[0]; 
        for (int i = 1; i < n; i++) 
            if (arr[i] > mx) 
                mx = arr[i]; 
        return mx; 
    } 
  
    // A function to do counting sort of arr[] according to 
    // the digit represented by exp. 
    static void countSort(int arr[], int n, int exp) 
    { 
        int output[] = new int[n]; // output array 
        int i; 
        int count[] = new int[10]; 
        Arrays.fill(count,0); 
  
        // Store count of occurrences in count[] 
        for (i = 0; i < n; i++) 
            count[ (arr[i]/exp)%10 ]++; 
  
        // Change count[i] so that count[i] now contains 
        // actual position of this digit in output[] 
        for (i = 1; i < 10; i++) 
            count[i] += count[i - 1]; 
  
        // Build the output array 
        for (i = n - 1; i >= 0; i--) 
        { 
            output[count[ (arr[i]/exp)%10 ] - 1] = arr[i]; 
            count[ (arr[i]/exp)%10 ]--; 
        } 
  
        // Copy the output array to arr[], so that arr[] now 
        // contains sorted numbers according to curent digit 
        for (i = 0; i < n; i++) 
            arr[i] = output[i]; 
    } 
  
    // The main function to that sorts arr[] of size n using 
    // Radix Sort 
    static void radixsort(int arr[], int n) 
    { 
        // Find the maximum number to know number of digits 
        int m = getMax(arr, n); 
  
        // Do counting sort for every digit. Note that instead 
        // of passing digit number, exp is passed. exp is 10^i 
        // where i is current digit number 
        for (int exp = 1; m/exp > 0; exp *= 10) 
            countSort(arr, n, exp); 
    } 
  
    // A utility function to print an array 
    static void print(int arr[], int n) 
    { 
        for (int i=0; i<n; i++) 
            System.out.print(arr[i]+" "); 
    } 
  
  
    /*Driver function to check for above function*/
    public static void main (String[] args) 
    { 
        int arr[] = {170, 45, 75, 90, 802, 24, 2, 66}; 
        int n = arr.length; 
        radixsort(arr, n); 
        print(arr, n); 
    } 
} 

#Arboles y Grafos 

Se representan con matrices y listas, es una estructura  de una árbol invertido, tiene combinaciones ventajosas para ordenar listas y enlazar listas, se obtienen búsquedas más rápidas y es más rápido insertar y eliminar también nos permite ver relaciones entre elementos con arrays de busca mas rápido que con listas enlazadas.
Un árbol consiste de nodos y aristas que conectan los nodos representados con círculos conectados por estas aristas.
 Los nodos están compuestos por datos y referencias (conexiones) , los árboles son identidades matemáticas y existen mucho conocimiento sobre los arboles.

Tipos de arboles 
*	Binary trees
*	Heap trees
*	AVL
*	Splay
*	B ,B+, B*
*	Expression tres
*	N-ary tres

Aplicaciones 
*	Implementado en carpetas 
*	Búsqueda organizadas son necesarios 
*	Bases de datos como B trees o cualquiera de estas variaciones 
*	Algoritmos de compresión 
*	Los compiladores usan arboles para representar expresiones sintácticas 

Para hacer un recorrido, lo que se hace es caminar por los nodos para encontrar el que se busca, solo puede haber una raíz, cada nodo solo puede tener solo un padre (una arista para arriba ) excepto la raíz , pero si pueden tener varias aristas para abajo y las terminales se les llama Hojas, los nodos se pueden considerar como padres de un sub árbol
La longitud del camino es la cantidad de aristas por las que pasa  y el camino hacia si mismo es de 0 y una ruta única para llegar a cada nodo y su profundidad es la cantidad de aristas o su camino a la raíz , la altura es el camino más largo del nodo a una hoja , se visitan los nodos para poder recorrerlo y atravesar un árbol es pasar por los nodos con un orden especifico 

#AVL tree

Adelson-Velskii y Landis

Es una búsqueda con un árbol balanceado, en el contexto AVL el tamaño máximo es de más uno
un árbol nulo es de tamaño cero,cada conexión tiene de diferencia uno no se puede más.
Insertar Operacion 
siguen el mismo proceso como el árbol de búsqueda anterior binario, todas las hojas tienen un factor de balance 0 , al insertar nuevo valor hay que hacer BackTrack y volver a hacer el factor de balance 

![image](https://user-images.githubusercontent.com/47611671/67406211-024aa000-f573-11e9-8332-4937369919b3.png)

#Rotación Simple 

Se puede re balancear derecho-Izquierda o viceversa lo que hace es que cambia da forma del árbol de forma recata a tener una raíz y sus hijos ordenados 

![image](https://user-images.githubusercontent.com/47611671/67406121-e6df9500-f572-11e9-9209-73020b64de80.png)


#Doble Rotación 

![image](https://user-images.githubusercontent.com/47611671/67406596-7f761500-f573-11e9-870f-e5dfa932df79.png)

#Splay Tree
Un árbol splay es una implementación eficiente de un árbol de búsqueda binaria equilibrado que aprovecha la localidad en las claves utilizadas en las solicitudes de búsqueda entrantes. Para muchas aplicaciones, existe una excelente localidad clave. Un buen ejemplo es un enrutador de red. Un enrutador de red recibe paquetes de red a una velocidad alta de las conexiones entrantes y debe decidir rápidamente qué cable de salida enviar cada paquete, en función de la dirección IP en el paquete. El enrutador necesita una tabla grande (un mapa) que se pueda usar para buscar una dirección IP y averiguar qué conexión saliente usar. Si una dirección IP se ha usado una vez, es probable que se vuelva a usar, quizás muchas veces. Los árboles de separación pueden proporcionar un buen rendimiento en esta situación.
Un árbol que se ordena por orden de frecuencia, además tiene varios tipos de rotación como Zig Zag ,Zig Zig, Zag Zag
En el Zig hijo Izquierdo y Zag hijo derecho se va siguiendo la secuencia según el tipo
Es importante destacar que los árboles de separación ofrecen un rendimiento amortiguado de O (lg n ) ; una secuencia de operaciones M en un árbol de visualización de n- nodos toma tiempo O ( M lg n ) .

Un árbol splay es un árbol de búsqueda binario. Sin embargo, tiene una diferencia interesante: cada vez que se busca un elemento en el árbol, el árbol de separación se reorganiza para mover ese elemento a la raíz del árbol, sin romper el árbol de búsqueda binario invariante. Si la siguiente solicitud de búsqueda es para el mismo elemento, se puede devolver de inmediato. En general, si se usa mucho un pequeño número de elementos, tenderán a encontrarse cerca de la parte superior del árbol y, por lo tanto, se encontrarán rápidamente.

#Rotación 1: rotación simple

La rotación de árbol simple utilizada en árboles AVL y treaps también se aplica en la raíz del árbol de despliegue, moviendo el nodo desplegado x hacia arriba para convertirse en la nueva raíz del árbol. Aquí tenemos A < x < B < y < C, y el nodo abocinada es ya sea x o y dependiendo de la dirección de la rotación es. Se resalta en rojo.


#Rotación 2: Zig-Zig y Zag-Zag

Más abajo en el árbol, las rotaciones se realizan en pares para que los nodos en el camino desde el nodo extendido a la raíz se acerquen más a la raíz en promedio. En el caso "zig-zig", el nodo desplegado es el hijo izquierdo de un hijo izquierdo o el hijo derecho de un hijo derecho ("zag-zag").


#Rotación 3: Zig-Zag

En el caso de "zig-zag", el nodo desplegado es el hijo izquierdo de un hijo derecho o viceversa. Las rotaciones producen un subárbol cuya altura es menor que la del árbol original. Por lo tanto, esta rotación mejora el equilibrio del árbol. En cada uno de los dos casos mostrados, es el nodo desplegado.

![image](https://user-images.githubusercontent.com/47611671/67576605-1c63ba00-f6fc-11e9-9e97-a6ebe2d7c8a0.png)

#Inserción

Es igual que en el árbol binario de búsqueda con la salvedad de que se realiza una biselación sobre el nodo insertado. Además, si el valor de clave a insertar ya existe en el árbol, se bisela el nodo que lo contiene

#Buscar

La búsqueda de un valor de clave en un árbol biselado tiene la característica particular de que modifica la estructura del árbol. El descenso se efectúa de la misma manera que un árbol binario de búsqueda, pero si se encuentra un nodo cuyo valor de clave coincide con el buscado, se realiza una biselación de ese nodo. Si no se encuentra, el nodo biselado será aquel que visitamos por último antes de descartar la búsqueda. Así, la raíz contendrá un sucesor o predecesor del nodo buscado.

#Extracción

Esta operación requiere dos biselaciones. Primero se busca el nodo que contiene el valor de clave que se debe extraer. Si no se encuentra, el árbol es biselado en el último nodo examinado y no se realiza ninguna acción adicional. Si se encuentra, el nodo se bisela y se elimina. Con esto el árbol se queda separado en dos mitades, por lo que hay que seleccionar un nodo que haga las veces de raíz. Al ser un árbol binario de búsqueda y estar todos los valores de clave ordenados, podemos elegir como raíz el mayor valor del subárbol izquierdo o el menor valor de clave del derecho.


#Heap

Un Heap es una estructura de datos especial basada en un árbol en la que el árbol es un árbol binario completo. En general, los montones pueden ser de dos tipos:

-Max-Heap : en un Max-Heap, la clave presente en el nodo raíz debe ser la mejor entre las claves presentes en todos sus elementos secundarios. La misma propiedad debe ser recursivamente verdadera para todos los subárboles en ese árbol binario.

-Min-Heap : en un Min-Heap, la clave presente en el nodo raíz debe ser mínima entre las claves presentes en todos sus elementos secundarios. La misma propiedad debe ser recursivamente verdadera para todos los subárboles en ese árbol binario.

Montón Binario
Un montón binario es un árbol binario con las siguientes propiedades.
1) Es un árbol completo (todos los niveles están completamente llenos, excepto posiblemente el último nivel y el último nivel tiene todas las teclas lo más a la izquierda posible). Esta propiedad de Binary Heap los hace adecuados para ser almacenados en una matriz.

2) Un montón binario es Min Heap o Max Heap. En un Min Binary Heap, la clave en la raíz debe ser mínima entre todas las claves presentes en Binary Heap. La misma propiedad debe ser recursivamente verdadera para todos los nodos en Binary Tree. Max Binary Heap es similar a MinHeap.

Ejemplos de Min Heap:



 

            10 10
         / \ / \
       20 100 15 30
      / / \ / \
    30 40 50 100 40
¿Cómo se representa el montón binario?
Un montón binario es un árbol binario completo. Un montón binario generalmente se representa como una matriz.

El elemento raíz estará en Arr [0].
La siguiente tabla muestra los índices de otros nodos para el i-ésimo nodo, es decir, Arr [i]:
Arr [(i-1) / 2] Devuelve el nodo padre
Arr [(2 * i) +1] Devuelve el nodo secundario izquierdo
Arr [(2 * i) +2] Devuelve el nodo secundario derecho
El método transversal utilizado para lograr la representación de matriz es el orden de nivel

![image](https://user-images.githubusercontent.com/47611671/68305436-4a86b980-006d-11ea-8589-ea47e4e7bbd5.png)

Aplicaciones de montones:
1) Heap Sort: Heap Sort usa Binary Heap para ordenar una matriz en tiempo O (nLogn).

2) Cola de prioridad: Las colas de prioridad se pueden implementar de manera eficiente utilizando Binary Heap porque admite operaciones de inserción (), eliminación () y extracción máxima (), disminución de clave () en tiempo O (logn). Binomoial Heap y Fibonacci Heap son variaciones de Binary Heap. Estas variaciones realizan la unión también de manera eficiente.

3) Algoritmos de gráficos: las colas de prioridad se usan especialmente en Algoritmos de gráficos como la ruta más corta de Dijkstra y el árbol de expansión mínima de Prim.

4) Muchos problemas se pueden resolver de manera eficiente utilizando montones. Ver a continuación, por ejemplo.
a) K.º elemento más grande en una matriz.
b) Ordenar una matriz casi ordenada /
c) Combinar K matrices ordenadas.

Operaciones en Min Heap:
1) getMini (): devuelve el elemento raíz de Min Heap. La complejidad temporal de esta operación es O (1).

2) extractMin (): elimina el elemento mínimo de MinHeap. La complejidad temporal de esta operación es O (inicio de sesión) ya que esta operación necesita mantener la propiedad de almacenamiento dinámico (llamando a heapify ()) después de eliminar la raíz.

3) decrecienteTecla (): disminuye el valor de la clave. La complejidad temporal de esta operación es O (Logn). Si el valor clave de disminución de un nodo es mayor que el padre del nodo, entonces no necesitamos hacer nada. De lo contrario, debemos recorrer hacia arriba para corregir la propiedad de montón violada.

4) insert (): insertar una nueva clave lleva tiempo O (Logn). Agregamos una nueva clave al final del árbol. SI la nueva clave es mayor que su padre, entonces no necesitamos hacer nada. De lo contrario, debemos recorrer hacia arriba para corregir la propiedad de montón violada.

5) eliminar (): eliminar una clave también lleva tiempo O (Iniciar sesión). Reemplazamos la clave que se eliminará con minum infinite llamando a disminuirKey (). Después de disminuirKey (), el valor menos infinito debe alcanzar la raíz, por lo que llamamos a extractMin () para eliminar la clave.

#N-Ary tree

Dado un árbol N-Ary, encuentra la profundidad del árbol. Un árbol N-Ary es un árbol en el que los nodos pueden tener como máximo N hijos.

![image](https://user-images.githubusercontent.com/47611671/68305885-119b1480-006e-11ea-9e59-84973785f6e3.png)

![image](https://user-images.githubusercontent.com/47611671/68305899-1cee4000-006e-11ea-9258-f6c558b8511a.png)

#The tree
El árbol representa los nodos conectados por bordes. Discutiremos el árbol binario o el árbol de búsqueda binario específicamente.

Binary Tree es una estructura de datos especial que se utiliza para el almacenamiento de datos. Un árbol binario tiene una condición especial de que cada nodo puede tener un máximo de dos hijos. Un árbol binario tiene los beneficios de una matriz ordenada y una lista vinculada, ya que la búsqueda es tan rápida como en una matriz ordenada y la operación de inserción o eliminación es tan rápida como en una lista vinculada.

![image](https://user-images.githubusercontent.com/47611671/68306001-4e670b80-006e-11ea-8b76-3f8317ce72e3.png)



#B-trees
Son estructuras de datos de árbol que se encuentran comúnmente en las implementaciones de bases de datos y sistemas de archivos. Al igual que los árboles binarios de búsqueda, son árboles balanceados de búsqueda, pero cada nodo puede poseer más de dos hijos.1​ Los árboles B mantienen los datos ordenados y las inserciones y eliminaciones se realizan en tiempo logarítmico amortizado.

Utiliza disco para almacenar

*Búsqueda

La búsqueda es similar a la de los árboles binarios. Se empieza en la raíz, y se recorre el árbol hacia abajo, escogiendo el sub-nodo de acuerdo a la posición relativa del valor buscado respecto a los valores de cada nodo. Típicamente se utiliza la búsqueda binaria para determinar esta posición relativa.

#Procedimiento

Ejemplo2 inserción en árbol B.

Situarse en el nodo raíz.

(*) Comprobar si contiene la clave a buscar.
Encontrada fin de procedimiento.
No encontrada:

Si es hoja no existe la clave.

En otro caso el nodo actual es el hijo que corresponde:

La clave a buscar k < k1: hijo izquierdo.

La clave a buscar k > ki y k < ki+1 hijo iésimo.

Volver a paso 2(*).

*Inserción

Las inserciones se hacen en los nodos hoja.

Realizando una búsqueda en el árbol, se halla el nodo hoja en el cual debería ubicarse el nuevo elemento.

Si el nodo hoja tiene menos elementos que el máximo número de elementos legales, entonces hay lugar para uno más. Inserte el nuevo elemento en el nodo, respetando el orden de los elementos.

De otra forma, el nodo debe ser dividido en dos nodos. La división se realiza de la siguiente manera:

Se escoge el valor medio entre los elementos del nodo y el nuevo elemento.

Los valores menores que el valor medio se colocan en el nuevo nodo izquierdo, y los valores mayores que el valor medio se 
colocan en el nuevo nodo derecho; el valor medio actúa como valor separador.

El valor separador se debe colocar en el nodo padre, lo que puede provocar que el padre sea dividido en dos, y así sucesivamente.

Si las divisiones de nodos suben hasta la raíz, se crea una nueva raíz con un único elemento como valor separador, y dos hijos. Es por esto por lo que la cota inferior del tamaño de los nodos no se aplica a la raíz. El máximo número de elementos por nodo es U-1. 
Así que debe ser posible dividir el número máximo de elementos U-1 en dos nodos legales. Si este número fuera impar, entonces U=2L, y cada uno de los nuevos nodos tendrían (U-2)/2 = L-1 elementos, y por lo tanto serían nodos legales. Si U-1 fuera par, U=2L-1, así que habría 2L-2 elementos en el nodo. La mitad de este número es L-1, que es el número mínimo de elementos permitidos por nodo.

Un algoritmo mejorado admite una sola pasada por el árbol desde la raíz, hasta el nodo donde la inserción tenga lugar, dividiendo todos los nodos que estén llenos encontrados a su paso. Esto evita el costo de volver a cargar en memoria los nodos padres (lo que puede llegar a ser caro si los nodos se encuentran en una memoria secundaria). Sin embargo, para usar este algoritmo mejorado, debemos ser capaces de enviar un elemento al nodo padre y dividir el resto U-2 elementos en 2 nodos legales, sin añadir un nuevo elemento. Esto requiere que U=2L en lugar de U=L-1, lo que explica por qué algunos libros de texto imponen este requisito en la definición de árboles-B.

![image](https://user-images.githubusercontent.com/47611671/68304939-63db3600-006c-11ea-80ce-ca155211859a.png)

*Eliminación

La eliminación de un elemento es directa si no se requiere corrección para garantizar sus propiedades. Hay dos estrategias populares para eliminar un nodo de un árbol B.

localizar y eliminar el elemento, y luego corregir, o
hacer una única pasada de arriba a abajo por el árbol, pero cada vez que se visita un nodo, reestructurar el árbol para que cuando se encuentre el elemento a ser borrado, pueda eliminarse sin necesidad de continuar reestructurando
Se pueden dar dos problemas al eliminar elementos. Primero, el elemento puede ser un separador de un nodo interno. Segundo, puede suceder que al borrar el elemento número de elementos del nodo quede debajo de la cota mínima. Estos problemas se tratan a continuación en orden.

Eliminación en un nodo hoja
Busque el valor a eliminar.
Si el valor se encuentra en un nodo hoja, se elimina directamente la clave, posiblemente dejándolo con muy pocos elementos; por lo que se requerirán cambios adicionales en el árbol.

eliminar clave 20 de un nodo interno.
Eliminación en un nodo interno
(recursivamente) del nuevo nodillo.

En el segundo caso, uno de los dos nodos hijos tienen un número de elementos mayor que el mínimo. Entonces izquierdo o el menor elemento del nuevo separador.

Como se ha eliminado un elemento de un nodo hoja, se trata este caso de manera equivalente.
Rebalanceo después de la eliminación
Si al eliminar un elemento de un nodo hoja el nodo se ha quedado con menos elementos que el mínimo permitido, algunos elementos se deben redistribuir. En algunos casos el cambio lleva la deficiencia al nodo padre, y la redistribución se debe aplicar iterativamente hacia arriba del árbol, quizá incluso hasta a la raíz. Dado que la cota mínima en el número de elementos no se aplica a la raíz, el problema desaparece cuando llega a ésta.

![image](https://user-images.githubusercontent.com/47611671/68304984-7b1a2380-006c-11ea-800d-7b99ca66bfb2.png)


#Propiedades


Propiedad #1 Si la raiz es un nodo, este tiene como maximo m Brechas pero no menos de dos hijos  

Propiedad #2 Todos los nodos excepto la raiz y tienen almenos m/2 y 2 hijos

Propiedad #3 Todos los nodos con n-1 llaves teniendo n hijos 

Propiedad #4 Todos los nodos excepto la raiz tienen almenos [m/2]-1 llaves y como maximo m-1 llaves 

Propiedad #5 Todas las llaves sin en un nodo deben estar acendentemente 

Propiedad #6 Todas las hojas de los nodos deben estar a un mismo nivel 


Los arboles b trees siempre están perfectamente balanceados, los nodos usualmente se llaman paginas en memoria , el propósito es reducir la búsqueda, reduciendo el acceso al disco.

![image](https://user-images.githubusercontent.com/47611671/68304886-50c86600-006c-11ea-8f53-4ab7f109ba92.png)

El número de los nodos es solo la llave para poder ingresar a la información del nodo 
  
#Variaciones del B trees

*B+ trees

Un árbol B + es un árbol N-ario con un número variable pero a menudo grande de hijos por nodo. Un árbol B + consiste en una raíz, nodos internos y hojas. La raíz puede ser una hoja o un nodo con dos o más hijos.

Un árbol B + puede verse como un árbol B en el que cada nodo contiene solo claves (no pares de clave-valor), y al que se agrega un nivel adicional en la parte inferior con hojas vinculadas.

El valor principal de un árbol B + es almacenar datos para una recuperación eficiente en un contexto de almacenamiento orientado a bloques, en particular, sistemas de archivos. Esto se debe principalmente a que, a diferencia de los árboles de búsqueda binarios, los árboles B + tienen un despliegue muy alto (número de punteros a nodos secundarios en un nodo, generalmente del orden de 100 o más), lo que reduce el número de operaciones de E / S necesarias para encontrar un elemento en el árbol.

![image](https://user-images.githubusercontent.com/47611671/68308315-45783900-0072-11ea-8fc6-890fef1a54ab.png)

#Expression tree

Un árbol de expresiones es una representación de expresiones dispuestas en una estructura de datos tipo árbol. En otras palabras, es un árbol con hojas como operandos de la expresión y los nodos contienen los operadores. Similar a otras estructuras de datos, la interacción de datos también es posible en un árbol de expresión. Los árboles de expresión se utilizan principalmente para analizar, evaluar y modificar expresiones, especialmente expresiones complejas.
Cada operador es un token en el lenguaje de programación 

Los árboles de expresión son una de las mejores técnicas para representar el código a nivel de lenguaje en forma de datos, que se almacena en una estructura en forma de árbol. Un árbol de expresión se considera una representación en memoria de una expresión lambda. El árbol hace que la estructura que contiene la expresión lambda sea más explícita y transparente. El árbol de expresión se creó para convertir el código en una cadena que puede pasar a otros procesos como entradas. Contiene los elementos reales involucrados en la consulta, y no el resultado real de la consulta.

Una de las propiedades importantes de los árboles de expresión es que son inmutables, lo que significa que para modificar un árbol de expresión existente, es necesario construir un nuevo árbol de expresión copiando y modificando la expresión del árbol existente. Cuando se trata de programación, un árbol de expresiones generalmente se construye con expresiones postfix, en las que se lee un símbolo a la vez. Si el símbolo es un operando, se crea un árbol de un nodo y un puntero se inserta en una pila. 

![image](https://user-images.githubusercontent.com/47611671/68309787-925d0f00-0074-11ea-8ddd-e1a3da26bb23.png)

#Grafos

En matemáticas y ciencias de la computación, un grafo​ es un conjunto de objetos llamados vértices o nodos unidos por enlaces llamados aristas o arcos, que permiten representar relaciones binarias entre elementos de un conjunto.2​Son objeto de estudio de la teoría de grafos.

Típicamente, un grafo se representa gráficamente como un conjunto de puntos (vértices o nodos) unidos por líneas (aristas).

Desde un punto de vista práctico, los grafos permiten estudiar las interrelaciones entre unidades que interactúan unas con otras. Por ejemplo, una red de computadoras puede representarse y estudiarse mediante un grafo, en el cual los vértices representan terminales y las aristas representan conexiones (las cuales, a su vez, pueden ser cables o conexiones inalámbricas).

![image](https://user-images.githubusercontent.com/47611671/68482231-b2203e80-01fe-11ea-996d-af3caf3c244e.png)

Un grafo {G}G es un par ordenado {G=(V,E)} {G=(V,E)}, donde:

{V}V es un conjunto de vértices o nodos, y
{E}E es un conjunto de aristas o arcos, que relacionan estos nodos.

*Grafo no dirigido

Un grafo no dirigido o grafo propiamente dicho es un grafo G=(V,E) donde:

V no esta vacio

Un par no ordenado es un conjunto de la forma {a,b}, de manera que {a,b}={b,a}. Para los grafos, estos conjuntos pertenecen al conjunto potencia de V, denotado P(V), y son de cardinalidad 2.

![image](https://user-images.githubusercontent.com/47611671/68482766-de888a80-01ff-11ea-8fa4-da855c83004f.png)

*Grafo dirigido

Un grafo dirigido o digrafo es un grafo G=(V,E)

Un grafo mixto es aquel que se define con la capacidad de poder contener aristas dirigidas y no dirigidas. Tanto los grafos dirigidos como los no dirigidos son casos particulares de este.

![image](https://user-images.githubusercontent.com/47611671/68482794-ecd6a680-01ff-11ea-82f7-63598de6950f.png)

*Camino en Grafo

Se llama Camino a una secuencia de vértices dentro de un grafo tal que exista una arista entre cada vértice y el siguiente. Se dice que dos vértices están conectados si existe un camino que vaya de uno a otro, de lo contrario estarán desconectados. Dos vértices pueden estar conectados por varios caminos. El número de aristas dentro de un camino es su longitud. Así, los vértices adyacentes están conectados por un camino de longitud 1, y los segundos vecinos por un camino de longitud 2.

*Camino Simple

Un camino es una sucesión de vértices tal que de cada uno de sus vértices existe una arista hacia el vértice sucesor. Un camino simple es aquel que no repite vértices en su recorrido. Dos caminos son ajenos o independientes si no tienen ningún vértice en común excepto el primero y el último.

*Grafo Ciclico

un Grafo ciclo o simplemente ciclo es un grafo que se asemeja a un poligono de n lados. Consiste en un camino cerrado en el que no se repite ningún vértice a excepción del primero que aparece dos veces como principio y fin del camino. Un Grafo ciclo de n vértices se denota Cn. El número de vértices en un grafo Cn es igual al número de aristas, y cada vértice tiene grado par, por lo tanto cada vértice tiene dos aristas incidentes.

![image](https://user-images.githubusercontent.com/47611671/68483669-9b2f1b80-0201-11ea-9e25-09bd97f05e4b.png)

*Grafo Aciclico

Es un grafo dirigido que no tiene ciclos; esto significa que para cada vértice v, no hay un camino directo que empiece y termine en v. Los DAG aparecen en modelos donde no tiene sentido que un vértice tenga un camino directo a él mismo

![image](https://user-images.githubusercontent.com/47611671/68483840-df222080-0201-11ea-81e5-8e73e30278e1.png)

*Matriz de Grafo

![image](https://user-images.githubusercontent.com/47611671/68484024-2a3c3380-0202-11ea-92db-859297e65795.png)

![image](https://user-images.githubusercontent.com/47611671/68484050-3922e600-0202-11ea-8c44-b013538e5875.png)

*Lista de Grafos

![image](https://user-images.githubusercontent.com/47611671/68484112-4dff7980-0202-11ea-91d2-f2bf6014651d.png)


![image](https://user-images.githubusercontent.com/47611671/68484132-53f55a80-0202-11ea-9bb9-0b24975f9e40.png)


*Recorrido De Profundidad

Un Recorrido en profundidad (en inglés DFS o Depth First Search) es un algoritmo que permite recorrer todos los nodos de un grafo. Es una generalización del recorrido preorden de un árbol.

La estrategia consiste en partir de un vértice determinado v y a partir de alli, cuando se visita un nuevo vértice, explorar cada camino que salga de él. Hasta que no se haya ﬁnalizado de explorar uno de los caminos no se comienza con el siguiente. Un camino deja de explorarse cuando se llega a un vértice ya visitado.

Si existían vértices no alcanzables desde v el recorrido queda incompleto; entonces, se debe seleccionar algún vértice como nuevo vértice de partida, y repetir el proceso.


*Recorrido de Amplitud

Recorrido en amplitud es otra forma sistemática de visitar los vértices. Este enfoque se denomina en amplitud porque desde cada vértice v que se visita se busca en forma  tan amplia como sea posible, visitando todos los vértices adyacentes a v. Es una generalización del recorrido por niveles de un árbol.

La estrategia seria partir de algún vértice u, visitar u y, después, visitar cada uno de los vértices adyacentes a u. Hay que repetir el proceso para cada nodo adyacente a u, siguiendo el orden en que fueron visitados.

*El algoritmo de Dijkstra

El algoritmo de Dijkstra, también llamado algoritmo de caminos mínimos, es un algoritmo para la determinación del camino más corto, dado un vértice origen, hacia el resto de los vértices en un grafo que tiene pesos en cada arista.
La idea subyacente en este algoritmo consiste en ir explorando todos los caminos más cortos que parten del vértice origen y que llevan a todos los demás vértices; cuando se obtiene el camino más corto desde el vértice origen hasta el resto de los vértices que componen el grafo, el algoritmo se detiene. Se trata de una especialización de la búsqueda de costo uniforme y, como tal, no funciona en grafos con aristas de coste negativo (al elegir siempre el nodo con distancia menor, pueden quedar excluidos de la búsqueda nodos que en próximas iteraciones bajarían el costo general del camino al pasar por una arista con costo negativo).

![image](https://user-images.githubusercontent.com/47611671/68485983-d4698a80-0205-11ea-9cdb-07a718040bce.png)

*Algoritmo de Floyd Warshall

Inicializamos la matriz de solución igual que la matriz de gráfico de entrada como primer paso. Luego, actualizamos la matriz de la solución al considerar todos los vértices como un vértice intermedio. La idea es elegir uno por uno todos los vértices y actualizar todos los caminos más cortos que incluyen el vértice elegido como vértice intermedio en el camino más corto. Cuando elegimos el número de vértice k como vértice intermedio, ya hemos considerado los vértices {0, 1, 2, .. k-1} como vértices intermedios. Para cada par (i, j) de los vértices de origen y destino respectivamente, hay dos casos posibles.
1) k no es un vértice intermedio en la ruta más corta de i a j. Mantenemos el valor de dist [i] [j] tal como está.
2) k es un vértice intermedio en la ruta más corta de i a j. Actualizamos el valor de dist [i] [j] como dist [i] [k] + dist [k] [j] si dist [i] [j]> dist [i] [k] + dist [k] [ j]

La siguiente figura muestra la propiedad de subestructura óptima anterior en el problema de ruta más corta de todos los pares.

![image](https://user-images.githubusercontent.com/47611671/68770590-0c991080-05ec-11ea-921c-1bbea5e38e35.png)

*Algoritmo de Floyd

El algoritmo de Floyd es muy similar, pero trabaja con grafos ponderados. Es decir, el valor de la “flecha” que representamos en la matriz puede ser cualquier entero o infinito. Infinito marca que no existe unión entre los nodos. Esta vez, el resultado será una matriz donde estarán representadas las distancias mínimas entre nodos, seleccionando los caminos más convenientes según su ponderación (“peso”). Por ejemplo, si de “A” a “B” hay 36 (km), pero de “A” a “C” hay 2(km) y de “C” a “B” hay 10 (km), el algoritmo nos devolverá finalmente que de “A” a “B” hay 12 (km).


Ejemplo
Hallar el camino mínimo desde el vértice 3 hasta 4 en el grafo con la siguiente matriz de distancias:
![image](https://user-images.githubusercontent.com/47611671/68771402-909fc800-05ed-11ea-9055-cdd4903907fb.png)

Aplicamos el algoritmo de Floyd-Warshall, y para ello en cada iteración fijamos un vértice intermedio.

1ª Iteración: nodo intermedio = 1

La matriz es simétrica, por lo que solamente hará falta calcular el triángulo superior de las distancias.

d23 = min(d23, d21 + d13) = 8

d24 = min(d24, d21 + d14) = 4

d25 = min(d25, d21 + d15) = 9

d26 = min(d26, d21 + d16) = {\displaystyle \infty }\infty 

d32 = min(d32, d31 + d12) = 8

d34 = min(d34, d31 + d14) = 6

d35 = min(d35, d31 + d15) = 7

d36 = min(d36, d31 + d16) = 1

d45 = min(d45, d41 + d15) = {\displaystyle \infty }\infty 

d46 = min(d46, d41 + d16) = 4

d56 = min(d56, d51 + d16) = {\displaystyle \infty }\infty 

La matriz de distancia después de esta iteración es:

![image](https://user-images.githubusercontent.com/47611671/68771495-be850c80-05ed-11ea-9419-43d14af97f5d.png)

2ª Iteración: nodo intermedio = 2

d13 = min(d13, d12 + d23) = 5

d14 = min(d14, d12 + d24) = 1

d15 = min(d15, d12 + d25) = 12

d16 = min(d16, d12 + d26) = {\displaystyle \infty }\infty 

d34 = min(d34, d32 + d24) = 6

d35 = min(d35, d32 + d25) = 7

d36 = min(d36, d32 + d26) = 1

d45 = min(d45, d42 + d25) = 13

d46 = min(d46, d42 + d26) = 4

d56 = min(d56, d52 + d26) = {\displaystyle \infty }\infty 

La matriz de distancia después de esta iteración es:
![image](https://user-images.githubusercontent.com/47611671/68771517-ca70ce80-05ed-11ea-867b-4b149339a4b6.png)

3ª Iteración: nodo intermedio = 3

d12 = min(d12, d13 + d32) = 3

d14 = min(d14, d13 + d34) = 1

d15 = min(d15, d13 + d35) = 12

d16 = min(d16, d13 + d36) = 6

d24 = min(d24, d23 + d34) = 4

d25 = min(d25, d23 + d35) = 9

d26 = min(d26, d23 + d36) = 9

d45 = min(d45, d43 + d35) = 13

d46 = min(d46, d43 + d36) = 4

d56 = min(d56, d53 + d36) = 8

La matriz de distancia después de esta iteración es:

![image](https://user-images.githubusercontent.com/47611671/68771619-f7bd7c80-05ed-11ea-87e0-4b074cfff0e8.png)

4ª Iteración: nodo intermedio = 4

d12 = min(d12, d14 + d42) = 3

d13 = min(d13, d14 + d43) = 5

d15 = min(d15, d14 + d45) = 12

d16 = min(d16, d14 + d46) = 5

d23 = min(d23, d24 + d43) = 8

d25 = min(d25, d24 + d45) = 9

d26 = min(d26, d24 + d46) = 8

d35 = min(d35, d34 + d45) = 7

d36 = min(d36, d34 + d46) = 1

d56 = min(d56, d54 + d46) = 8

La matriz de distancia después de esta iteración es:


![image](https://user-images.githubusercontent.com/47611671/68771650-06a42f00-05ee-11ea-8066-b388f81fe19e.png)

5ª Iteración: nodo intermedio = 5

d12 = min(d12, d15 + d52) = 3

d13 = min(d13, d15 + d53) = 5

d14 = min(d14, d15 + d54) = 1

d16 = min(d16, d15 + d56) = 5

d23 = min(d23, d25 + d53) = 8

d24 = min(d24, d25 + d54) = 4

d26 = min(d26, d25 + d56) = 8

d34 = min(d34, d35 + d54) = 6

d36 = min(d36, d35 + d56) = 1

d46 = min(d46, d45 + d56) = 4

La matriz de distancia después de esta iteración es:

![image](https://user-images.githubusercontent.com/47611671/68771684-1459b480-05ee-11ea-9475-21ad132f8592.png)

6ª Iteración: nodo intermedio = 6

d12 = min(d12, d16 + d62) = 3

d13 = min(d13, d16 + d63) = 5

d14 = min(d14, d16 + d64) = 1

d15 = min(d15, d16 + d65) = 12

d23 = min(d23, d26 + d63) = 8

d24 = min(d24, d26 + d64) = 4

d25 = min(d25, d26 + d65) = 9

d34 = min(d34, d36 + d64) = 5

d35 = min(d35, d36 + d65) = 7

d45 = min(d45, d46 + d65) = 12

La matriz de distancia después de esta iteración es:

![image](https://user-images.githubusercontent.com/47611671/68771709-20457680-05ee-11ea-8e25-bd859f934187.png)

Ya se han hecho todas las iteraciones posibles. Por tanto, el camino mínimo entre 2 vértices cualesquiera del grafo será el obtenido en la matriz final. En este caso, el camino mínimo entre 3 y 4 vale 5.

*Minimum spanning tree

Un árbol de expansión mínima (MST) o árbol de expansión de peso mínimo es un subconjunto de los bordes de un gráfico conectado, ponderado de borde no dirigido que conecta todos los vértices, sin ningún ciclo y con el mínimo peso total posible. Es decir, es un árbol de expansión cuya suma de pesos de borde es lo más pequeña posible. En términos más generales, cualquier gráfico no dirigido ponderado por el borde (no necesariamente conectado) tiene un bosque de expansión mínima, que es una unión de los árboles de expansión mínima para sus componentes conectados.

Hay bastantes casos de uso para árboles de expansión mínima. Un ejemplo sería una compañía de telecomunicaciones que intenta tender el cable en un nuevo vecindario. Si está obligado a enterrar el cable solo a lo largo de ciertos caminos (por ejemplo, carreteras), entonces habría un gráfico que contiene los puntos (por ejemplo, casas) conectados por esos caminos. Algunos de los caminos pueden ser más caros porque son más largos o requieren que el cable esté enterrado más profundo; estos caminos estarían representados por aristas con pesos mayores. La moneda es una unidad aceptable para el peso del borde: no es necesario que las longitudes del borde obedezcan las reglas normales de la geometría, como la desigualdad del triángulo. Un árbol de expansión para ese gráfico sería un subconjunto de esos caminos que no tienen ciclos pero que aún conectan todas las casas; Puede haber varios árboles de expansión posibles. Un árbol de expansión mínimo sería uno con el costo total más bajo, que representa la ruta menos costosa para tender el cable.


![image](https://user-images.githubusercontent.com/47611671/68775742-a2389e00-05f4-11ea-8c04-1b778094cd74.png)

*Prim's algorithm

Un árbol de expansión mínima (MST) o árbol de expansión de peso mínimo es un subconjunto de los bordes de un gráfico conectado, ponderado de borde no dirigido que conecta todos los vértices, sin ningún ciclo y con el mínimo peso total posible. Es decir, es un árbol de expansión cuya suma de pesos de borde es lo más pequeña posible. En términos más generales, cualquier gráfico no dirigido ponderado por el borde (no necesariamente conectado) tiene un bosque de expansión mínima, que es una unión de los árboles de expansión mínima para sus componentes conectados.

En informática, el algoritmo de Prim (también conocido como Jarník) es un algoritmo codicioso que encuentra un árbol de expansión mínimo para un gráfico ponderado no dirigido. Esto significa que encuentra un subconjunto de los bordes que forma un árbol que incluye todos los vértices, donde se minimiza el peso total de todos los bordes del árbol. El algoritmo funciona construyendo este árbol un vértice a la vez, a partir de un vértice inicial arbitrario, en cada paso agregando la conexión más barata posible del árbol a otro vértice.

El algoritmo puede describirse informalmente como realizando los siguientes pasos:

Inicialice un árbol con un solo vértice, elegido arbitrariamente del gráfico.
Haga crecer el árbol por un borde: de los bordes que conectan el árbol a los vértices que aún no están en el árbol, encuentre el borde de peso mínimo y transfiéralo al árbol.
Repita el paso 2 (hasta que todos los vértices estén en el árbol).
Con más detalle, puede implementarse siguiendo el pseudocódigo siguiente.

Asociar con cada vértice v del gráfico un número C [v] (el costo más barato de una conexión a v) y un borde E [v] (el borde que proporciona esa conexión más barata). Para inicializar estos valores, establezca todos los valores de C [v] en + ∞ (o en cualquier número mayor que el peso máximo del borde) y establezca cada E [v] en un valor de indicador especial que indique que no hay un borde que conecte v con anterioridad vértices
Inicialice un bosque vacío F y un conjunto Q de vértices que aún no se han incluido en F (inicialmente, todos los vértices).
Repita los siguientes pasos hasta que Q esté vacío:
Encuentre y elimine un vértice v de Q que tenga el valor mínimo posible de C [v]
Agregue v a F y, si E [v] no es el valor especial del indicador, también agregue E [v] a F
Pase sobre los bordes vw conectando v a otros vértices w. Para cada borde, si w todavía pertenece a Q y vw tiene un peso menor que C [w], realice los siguientes pasos:
Establezca C [w] al costo de edge vw
Ajuste E [w] para apuntar al borde vw.
Devolver F
Como se describió anteriormente, el vértice inicial para el algoritmo se elegirá arbitrariamente, porque la primera iteración del bucle principal del algoritmo tendrá un conjunto de vértices en Q que tienen pesos iguales, y el algoritmo automáticamente iniciará un nuevo árbol en F cuando completa un árbol de expansión de cada componente conectado del gráfico de entrada. El algoritmo puede modificarse para comenzar con cualquier vértice en particular configurando C [s] para que sea un número menor que los otros valores de C (por ejemplo, cero), y puede modificarse para encontrar un solo árbol de expansión en lugar de un bosque completo (que coincide más estrechamente con la descripción informal) deteniéndose cada vez que se encuentra con otro vértice marcado como que no tiene borde asociado.

Las diferentes variaciones del algoritmo difieren entre sí en la forma en que se implementa el conjunto Q: como una simple lista vinculada o matriz de vértices, o como una estructura de datos de cola de prioridad más complicada. Esta elección conduce a diferencias en la complejidad temporal del algoritmo. En general, una cola prioritaria será más rápida para encontrar el vértice v con un costo mínimo, pero conllevará actualizaciones más costosas cuando cambie el valor de C [w].

![image](https://user-images.githubusercontent.com/47611671/68777669-a9ad7680-05f7-11ea-85a3-0370ab67eafb.png)

