# 4° PRINCIPIO DE SOLID (Interface Segretation Principal - ISP)

> “Make fine grained interfaces that are client specific.” - tío Bob

>  “Haz interfaces que sean específicas para un tipo de cliente”

## USO E IMPLEMENTACIÓN DEL PRINCIPIO DE SEGREGACIÓN INTERFACES  EN JAVA

**¿Qué es una interfaz en JAVA?**

Una interfaz es un conjunto de clases similares a las clases abstractas donde se definen métodos que definen comportamientos para realizar acciones pero no como realizarlas.

Para implementar estas clase se utilizarán dos palabras reservadas:

* `interface`: se utiliza para declarar una interfaz.
  * Ejemplo general:
    ```
    modificadorAcceso interface NombreInterfaz{
        ...
    }
    ```
  * Ejemplo genérico:
    ```
    public interface Persona{
        public void caminar();
        public void hablar();
        public void dormir();
    }
    ```
* `implements`: se utiliza para declarar una clase.
  * Ejemplo general:

    ```
    modificadorAcceso class NombreClass implements NombreInterfaz{
        ...
    }
    ```
  * Ejemplo genérico:

    ```
    modificadorAcceso class NombreClass implements NombreInterfaz{
        public void caminar(
            posicionInicial = posicionNueva;
        );
        public void hablar(
            
        );
        public void dormir(
            
        );
    }
    ```

Aunque también se puede utilizar herencia para extender las interfaces con la palabra reservada:
* `extends`: para extender una clase o interfaz.
  * Ejemplo general:
    ```
    modificadorAcceso interface SubInterfaz extends NombreInterfaz{
        ...
    }
    ```
  * Ejemplo genérico:
    ```
    public interface Niño extends Persona{
        public void estudiar();
    }
    ```

### DESVENTAJAS

* `fat interfaces`: se refiere a que cuando una interfaz intenta definir mas cosas de las que debería, entonces lo que pasa es que se lanza una excepción y no se utilizarían métodos lo que provocaría que el programa llegue a fallar.
* La implementaciones por defecto pueden generarnos acciones que no esperamos debido a que no conocemos el código fuente.

### VENTAJAS

* Nos permite ahorrar dódigo, esto sucede porque no es necesario que se implementen métodos que no van a utilizar dentro de cualquier clase.
* Nos da facilidad de reutilización de código

### RECOMENDACONES

* Cuando una interfaz capte excepciones o no tenga sentido, es posible que este infringiendo este principio.
* Cuando trabajamos en interfaces complejas, es recomendable dividirla en subinterfaces específicas.
* Cuando necesitamos extender, aumentar, cambiar, modificar las funcionalidades al código existente va a resultar mas fácil

### Bibliografía:

* https://es.wikipedia.org/wiki/Principio_de_segregaci%C3%B3n_de_la_interfaz
* https://profile.es/blog/principios-solid-desarrollo-software-calidad/
* https://javadesdecero.es/intermedio/interfaces-ejemplos/
* https://es.wikipedia.org/wiki/Interfaz_(Java)
* https://alexandrefreire.com/principios-solid/segregacion-interfaces/
* https://formiik.com/publicacion/principios-solid-en-programacion
* https://devexperto.com/principios-solid/
* https://devexperto.com/principio-de-segregacion-de-interfaces/