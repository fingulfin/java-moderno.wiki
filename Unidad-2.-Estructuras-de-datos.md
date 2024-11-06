# Arreglos mutables y Streams


# Arreglos mutables
Los arreglos mutables son aquellos en lo que no es necesario indicar el tama@o del arreglo al crearlo. Existen varias clases en Java para generar este tipo de arreglos. A coninuacion veremos esas clases y ejemplo de arreglos creados  partir de ellas.

## Clase ArrayList

Para poder entender esta clase y sus metodos, asi como las operaciones que podemos hacer con los arreglos no mutables,  primero hay que entender lo que es un **Predicado** en Java.

El concepto de **Predicado** en Java proviene de la definicion matematica de lo que es un  predicado.
En matematicas un **predicado** es un tipo de funcion especial, en la que se porporciona a la funcion de predicado como argumento un objeto y el metodo ejecuta una condicion. Si la condicion se cumple el metodo regresa **true** y si la condicion no se cumple el metodo regresa **false**.

En Java existe precisamente esa interface que se llama **Predicate** que contine el metodo **test(Object o)** que recibe como argumento un objeto y ya en la  implementacion se debe de definir la condicion sobre la cual se va a probar el objeto. Su tipo de retorno es un **boolean**, que depender suvalor de si el objeto pasa o no la prueba.
Aqui puedes veificar la informacion  de dica interface. [en la documentacion oficial](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/function/Predicate.html)



## Streams y la API de Stream


Stream es una API que nos va a ayudar para hacer una serie de operaciones sobre los arreglos mutables [puedes ver su documentacion aqui](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/stream/Stream.html)

Esta aAPI nos va a ayudar para realizar acciones las siguientes aciones:
* filter
* skip
* limit
* distinct
* sorted
* map
* dropWhile
* takeWhile

Ejemplo 1: Crear un ArrayList de **frutas**. Luego vamos a invocar el metodo **stream()** sobre el, el cual lo tienen por defecto los ArrayList, e invocamos el  metodo **count()**.

Ejemplo 2: Crear un Arreglo mutable de los planetas. Luego invocamos el metodo **stream()** sobbre el y contamos los elementtos que este tiene usando el metodo **count()**. 
Puedes observar que en ambos tipos de arreglos existe el mismo metodo **stream()** para aplicar metodos intermedios

```
 
      //Generamos 3 arreglos: dos no mutables y uno mutable
        int[] numeros = {8,2,6,3,-4,5,0};
       String[]nombres={"Juan", "Pedro", "Zacarias", "Armando", "Gerardo", "Roberto"};
       List<String> planetas= Arrays.asList("mercurio", "venus", "tierra", "marte","jupiter", "saturno","urano", "neptuno", "pluton");

       //incovamos sobre los 3 un stream
        System.out.println("-----"+ Arrays.stream(numeros).count());
        System.out.println("-----"+Arrays.stream(nombres).count());
        System.out.println("-----"+planetas.stream().count());

      

```
En los dos primeros casos que son con arreglos **no mutables** accedemos al **stream** mediante la clase **Arrays**, mientras que en el tercer caso nos apoyamos directamente del arreglo mutable para invocar el metodo **stream()**
 Al ejecutar vemos que el metodo **count()** nos devuelve el numero de elementos. Sin embargo al invocar el metodo **stream()** sobre otros metodos vemos que no nos devuelven un valor que esperariamos, sino que nos devuelve otro **Stream**, a estos metodos les llamamos **metodos intermedios** y paara poder tener un valor concreto a lo que esperamos tendremos que invocar el metodo **collect()**, el cual nos dara ya una salida, tal  como se muestra en la siguiente figura y ejemplo.

![image](https://github.com/user-attachments/assets/8c7b08c7-b6b6-4067-a303-f3b9fa31be9c)

```

     //Algunos metodos de Stream son intermedios, es decir nos devuelen otro Stream
         List<String> frutas2=frutas.stream().limit(2).collect(Collectors.toList());
         


```

Estos metodos intermedios pueden irse acumulando e invocarse uno a uno,  hasta invocar el metodo terminal **collect(Collectors.toList())**. Lo anterior se ilistra en el siguiente ejemplo.
```
 //Los metodos intermedios son acumulables o stackeables, hasta que se invoca el metodo teminal
        frutas.stream().limit(4)
                        .sorted()
                        .collect(Collectors.toList());


```

Algunos metodos como el **sort()** estan sobrecargados para su personalizacion. En este metodo podemos indicar por ejemplo, un atributo por el cual se vaya a establecer el ordenamiento como en el siguiente ejemplo.

## Ejercicio
 Crea un arreglo de tipo ArrayList de los meses del año de forma desordenada. Usa los metodos disponibles para:
* Ordenarlos de forma ascendente
* Ordenarlos de forma descendente








