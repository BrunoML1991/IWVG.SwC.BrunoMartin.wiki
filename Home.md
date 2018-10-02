# Home  
Bienvenidos a la ampliación Forja que se ha completado en clase. Este proyecto será una ampliación para las clases que ya había con su respectivo aumento de los tests de cada clase. Se ha de seguir un formato preestablecido para no crear confusión en el desarrollo del proyecto. Por cada issue los programadores disponen de dos dias naturales para resolver la mejora y subirla como se nos ha explicado en clase.  
  
## Formato  
El formato que se va a emplear es el proporcionado por el IDE, ya que todos usamos el mismo. Para aplicar este formato se puede hacer pulsando simultáneamente las teclas ctrl+alt+L o en el menú Code/Reformat Code. Para los saltos de línea se seguirá el siguiente formato:  

* El paquete tiene que ser la primera línea  
* Dos saltos de línea y todos los imports juntos  
* Dos saltos y todos los import static juntos  
* Dos saltos y la clase con su apertura de llave  
* Dos saltos y todos los atributos de la clase juntos  
* Dos saltos y todos los constructores, métodos, etc separados por un salto de línea sin que haya ningun salto de línea extra en su interior. Si requieren un @algo irá junto al constructor, método, etc.  
*  Dos saltos y se cierra la llave de la clase  
  
A continuación hay un ejemplo para poder verlo:  
```java
package IWVG.SwC.BrunoMartin;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;

class FractionTest {

    private Fraction fraction;

    @BeforeEach
    void before() {
        this.fraction = new Fraction();
    }

    @Test
    void testFractionIntInt() {
        this.fraction = new Fraction(2, 2);
        assertEquals(2, fraction.getNumerator());
        assertEquals(2, fraction.getDenominator());
    }

    @Test
    void testFraction() {
        assertEquals(1, fraction.getNumerator());
        assertEquals(1, fraction.getDenominator());
    }

    @Test
    void testDecimal() {
        assertEquals(1, this.fraction.decimal(), 10e-5);
    }

}
```  
Encantado de trabajar con todos vosotros y ánimo con las issues.