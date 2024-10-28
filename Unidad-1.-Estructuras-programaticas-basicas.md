
# Primer programa **Hola mundo**.
Ejercicio: Codifica una clase basica de Java tipo "Hola Mundo con el metodo main que imprima un mensaje que diga "Hola mundo". Genera la clase en un paquete que se llame unidad1

````
package unidad1;

public class Bienvenido {

    public static void main(String[] args) {
        System.out.println("Hola mundo");
    }
}


````
En Java todo esta basado en objetos. En el compilador que se denomina JDK ya existen muchas clases disponibles que pueden usarse directamente para trabajarlas y usarlas. Estan divididas y organizadas en **modulos** para su facil acceso.
**Ejercicios**:
1. Buscar la documentacion de Java 17. Haz un resumen general de lo siguiente:
a. Cuantos modulos son.
b.  Que contiene el modulo **java.sql**, escribe de manera general que contiene.
c.  En que modulo se encuentra  la clase Random y que hace esta clase
d.  En que modulo se encuentra la clase String. Describe 3  metodos de esta clase.

2.  En la clase de Hola Mundo genera dos numero aleatorios con ayuda de la clase Random e imprimelos en pantalla
3. En la clase Hola Mundo usa la clase String para imprimir el numero de caracteres que contiene la frase "Hola mundo".

# Input Output

La clase System se usar para iteraccionar de forma simple con Java , sirve para leer o introducir valores a un programa de Java por medio de sus metodos **System.in** y su metodo **System.out**.

## Leer datos

Para leer los datos nos ayudamos de la clase [Scanner](https://docs.oracle.com/en/java/javase/17/docs/api///java.base/java/util/Scanner.html), de la siguiente manera, en donde la palabra reservada **var** se usa para definir una variable en la nueva version de Java y al momento de asignar se genera un objeto del tipo que indique el constructor, en este caso de tipo **Scanner**.
````
public static void main(String[] args) {
        System.out.println("Homa mundo");
        System.out.println("Introduce una palabra seguida de enter:");
        var in=new Scanner(System.in);
        var palabra=in.next();
        System.out.println("La palabra que escribiste es:"+palabra);

    }
````
**Ejercicios**
1.  Agrega al programa anterior el codigo para leer un entero, un flotante y un booleano
2. Investiga que diferencia hay entre el metodo **next()** y **nextLine()** de la clase **Scanner**.

## Operadores
Un operarador como su nombre lo indica produce un resultado a partir de operandos que pueden ser uno, dos o tres.
Por lo tanto hay operadores de tipo:
* Unario
* Binario
* Ternario

Si un operador toma un operando se denomina **unario**, si toma dos, se denomina **binario** y tres **ternario**

Ejemplo de operador Unario y Binario

````

        var x=0;
        //Ejemplo de operador unario ++ y el operando es la variable x.
        x++;
       //Ejemplo de operador binario es la + donde los operandos son el 5 y el 10
       var y=+5+10;

````

## Operador Ternario

Java tiene este operador condicional, cuya estructura es la siguiente:


*expresion boolena* **?** *expresion true* **:**  *expresion false*

Ejemplo:

````
   //Ejemplo de operador Ternario condicional, el resultado final se asigna a lo que desees.
       var a=5;
       var b=6;
       var c=10;

     c=  a<b? a:c;
     
     //Otro ejemplo de Ternario
        int num1 = 50;
        int num2 = 25;
    // Asignamos  num2 a minNum, porque num2 es menor que num1
        int minNum = (num1 < num2 ? num1 : num2);
````

## Sentencias

En Java una **sentencia** es una accion realizada en un programa, por ejemplo la asignacion de una variable,  la suma de dos numeros, la impresion de un mensaje tipo "Hola mundo",  son ejemplos de sentencias. En Java las sentencias son de 3 tipos:
* Sentencias de declaracion
* Expresiones
* Control de flujo

### Sentencias de declaracion
Como su nombre lo indica se utilizan para declarar vaiables, en la nueva version 17 de Java se acepta la declaracion con la palabra reservada **var**, a continuacion se muestran algunos ejemplos.
````
 var a=5;
       int b=6;
       var c=10;
       var d=new Random();
````

### Sentencias de tipo Expresiones
Las sentencias de tipo expresiones en Java consisten en literales, operadores, variables e invocacion de metodos Son los bloques constructores de un programa en Java. Una sentencia de tipo expresion se **evalua** y la evaluacion puede generar un valor. Una expresion siempre tiene un tipo y este puede ser **void**, incluso si es la invocacion de un metodo cuyo tipo de retorno es void. Los siguientes son algunos ejemplos.

* y=19+6;
* num++;
* System.out.println("Hello")
* new String("Hello")

No todas las expresiones son sentencia de tipo expresion, para que estas sean asi deben ser evaluadas a algo, si no e asi simplemente so expresiones como por ejemplo la siguiente es solo una expresion'
* x+y;


### Sentencias de Control de  Flujo
 Este tipo de sentencias son aquellas en donde interviene un **if**, un **for** o la combinacion de ellos y que pueden modificar el control de fluj de un programa.

##  Arreglos

En Java existen diferentes tipos de arreglos: Los **no mutables** y los **mutables**.

Los **no mutables** se declaran de la siguiente manera:
 
```
     
        //Arreglos
int[] empId = new int[5]; // Un arreglo de 5 elementos
//Tambien puede generar arreglos con datos de inicio:
        String[] authors = {
                "James Gosling",
                "Bill Joy",
                "Guy Steele",
// agregar mas..
        };
```
Un arreglo es tratado como objeto, incluidos los de datos primitivos, por ello cualquier  dato que tu accedas de el ya tendra una valor inicial  de defecto

### Ejercicio
 Crea una clase main que se llame **ArreglosUno**, genera deno del metodo main 3 arreglos de tamaño 3, uno de enteros, uno  de flotantes y uno de Strings y verifica que valor tienen en su elemento 0 cada uno de los arreglos.

## Propiedad **length** e iteracion de arreglos
Por medio de esta propiedad **length** podemos saber el tamaño de los arreglos. Los arreglos tambien los podemos iterar o recorrer usando el ciclo for estandar y el ciclo for mejorado.

### Ejercicio. 
Iterar los tres arreglos de la clase ArreglosUno , haz que en cada iteracion se imprima el valor de elemento iterado recorrido.
* Usando el ciclo for estandar
* Usando el ciclo for mejorado

## La Clase Arrays y los arreglos no mutables
La clase **Arrays** tiene muchos metodos y propiedades que nos van a ayudar a realizar muchas funcionalidades importantes en los areglos.
El metodo **sort** que esta sobrecargado sirve para el **ordenamiento** de los elementos de un arrglo. A continuacion veremos uno ejemplos. 
El metodo comparing de la interface Comparator nos ayuda a ordenar por un atributo, si el arreglo contien objetos referenciados por ejemplo, de una clase **Trabajador** pordemos comparar por  el sueldo. [aqui puedes ver la documentacion del metodo comparing](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Comparator.html#comparing(java.util.function.Function)).

# Arreglos mutables
Los arreglos mutables son aquellos en lo que no es necesario indicar el tama@o del arreglo al crearlo. Existen varias clases en Java para generar este tipo de arreglos. A coninuacion veremos esas clases y ejemplo de arreglos creados  partir de ellas.

## Clase ArrayList

Para poder intender esta clase y sus metodos primero hay que entender lo que es un **Predicado** en Java.

El concepto de **Predicado** en Java proviene de la definicio matematica de lo que es un  predicado.
En matematicas un **predicado** es un tipo de funcion especial, en la que se porporciona a la funcion de predicado como argumento un objeto y el metodo ejecuta una condicion. Si la condicion se cumple el metodo regresa **true** y si la condicion no se cumple el metodo regresa **false**.

En Java existe precisamente esa interface que se llama **Predicate** que contine el metodo **test(Object o)** que recibe como argumento un objeto y ya en la  implementacion se debe de definir la condicion sobre la cual se va a probar el objeto. Su tipo de retorno es un **boolean**, que depender suvalor de si el objeto pasa o no la prueba.
Aqui puedes veificar la informacion  de dica interface. [en la documentacion oficial](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/function/Predicate.html)

La clase **Arrays**, sirve, como mencionamos, para trabajar con los arreglos, puedes ver esta clase en [la documentacion oficial](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Arrays.html). A continuacion veremos los principales metodos de esta clase y ejemplificaremos su uso.








