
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
     +	          <	     &&	        +	   &	            =     	? :
     -	          <=	     ||	        -	   |	            +=	                    
      *	          >	     !	        ++	   ^	            -=	
      /	          >=		        --	   <<	            *=	
      %	          !=		        ~	   >>	            /=	
 	          ==		        !	   >>>	            %=	
 					                            <<=	
 					                            >>=	
 					                            >>>=	
 		__> __			                            &=	
 					                            |=	
					                            ^=	

Modificadores de acceso
    La misma clase/Otra clase del mismo paquete/Subclase de otro paquete/Otra clase de otro paquete
public	    X	        X	                      X	                   X
protected   X	        X	                      X	         
default	    X	        X		
private	    X			


Lista de tipos de datos primitivos del lenguaje Java
Tipo	Tamaño	Valor mínimo	         Valor máximo
byte	8 bits	-128	                 127
short	16 bits	-32768	                 32767
int	32 bits	-2147483648	         2147483647
long	64 bits	-9223372036854775808	 9223372036854775807
float	32 bits	-3.402823e38	         3.402823e38
double	64 bits	-1.79769313486232e308	 1.79769313486232e308
char	16 bits	'\u0000'	         '\uffff'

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



