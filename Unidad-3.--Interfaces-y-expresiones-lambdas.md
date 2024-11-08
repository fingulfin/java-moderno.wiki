# Interfaces
Una interface es una estructura muy parecida a una clase.  Las interfaces son una especie de contrato: Entre la interface que proporciona el **servicio**, y la clase que lo **implementa**. La clase puede implementar el **servicio** (metodo sin cuerpo), siempre y cuando este sea **implementando** en ella.La principal diferencia a una clase es que los metodos no contienen implementacion concreta. Puede tener atributos pero deben ser inicializados  ya que las interfaces no tienen constructores.

# Expresiones Lambda

Las expresiones **lambda** son **objetos** y se ejecutan al ejecutar su unico metodo abstracto, recordemos que una expresion es un conjunto de operaiones, metodos que son evalaudos y producen un valor. **Una expresion lambda implementa una Interface Funcional**. Esto significa que una expresion lambda esta referenciada. Si deseas que tu metodo reciba una expresion lambda debe de tener un parametro que sea una interface funcional. La interface funcional debe ser la parte derecha de la lambda.
Un punto muy importante es que **Las Intefaces Funcionales tienen un Unico Metodo Abstracto(Single Abstract Method, SAM)**, es este metodo sin importar el nombre que le des, el que se invoca cuando ejectutas la lambda.




, la cual esta teniendo mucha importancia desde que se ha  puesto de moda en el derrollo de apps la programacion reactiva.  Java contiene las  herramientas para que se tenga un puente de union entre el paradigma **Orientado a Objetos** y el paradigma **Funcional**.
## Reglas de las **interfaces**
* Una interface contiene metodos implicitamente abstractos que deben ser implementados por las clases que las implementan.
* Una interface puede contene metodos estaticos
* Los atributos de una interface son automaticamente public, static y final.
````
package cap1;

public interface EjemploIterface1 {

    int edad=20;
    
    public  static int CalcularEdadDias(){
        return 20*365;
    }
  public void  calcular();
    void calcular2();
    
    //el siguiente es incorrecto, no puede ser private un metodo abstarcto de la interface.
    //private calcular3();
  
    // El siguiente es correcto, una interfae puede contener metodos privados siempre y cuando tengan cuerpo
    //o implementacion.
    private void calcularr4(){
        
    }
}

````
* Una **Interface Funcional** es aquella en la que solo existe un metodo abstracto.
* Una **Expresion lambda** denota un bloque de codigo que puede ser ejecutado en el futuro
* Las **Expresiones lambda** pueden ser convertidas a **Interfaces Funcionales**.

# Tareas:
1.  Investigar en que consiste la programacion reactiva.


# Usando Interfaces

Una interafce es un contrato entre la interface y la clase que la implementa, **este contrato establece que la clase que implementa DEBE implementar los metodos abstractos de esta**.
