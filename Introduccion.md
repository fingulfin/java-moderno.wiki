# Well grounded Java
## Beneficios de Java 8
A partir de Java 8 Java se tratod e hacer mucho menos verboso, para ello se incorporo la **Inferencia de tipos**, 
```
// Type inference
        var nombres=new ArrayList<String>();

```
Aqui el uso de la palabra var es para evitar verbosidad.

En **Java 8** se agrego el uso de **metodos estaticos** en interfaces, siempre y cuando **tengan implementacion concreta**.
````
public interface Implementable {

    void saludar();
    static void implementar(){
        System.out.println("Que pedo con estoooooo");
    }
}
````
