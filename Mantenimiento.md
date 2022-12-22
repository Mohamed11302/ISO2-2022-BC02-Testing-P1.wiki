## 1.Resumen inicial
Para tener algo en lo que basarnos a la hora de hacer un resumen sobre el estado actual del proyecto, nos iremos al pom, en concreto al site generado por los plugin PMD y BugFinder, adjuntamos las capturas de los siguientes plugins:

**PMD:**
 
![image](https://user-images.githubusercontent.com/92685068/209033085-acfbcd12-d84c-45b6-8d27-42425494014f.png)

Empezaremos pues por los defectos que nos ha encontrado este plugin, tenemos únicamente tres que corresponderían a un fallo de escritura de código, paréntesis innecesarios encontrados en tres sitios diferentes.

Procedemos ahora con los fallos encontrados por el FindBug

**FindBug:**
  
![image](https://user-images.githubusercontent.com/92685068/209032969-cbb41497-4dd1-452e-94e0-c5b4495dcc0f.png)


Basándonos en lo que el plugin “BugFinder” nos dice tenemos otro defecto, se trata de una cláusula switch a la que le falta la parte default. En este caso, como está controlado por el testing, nunca se llegaría hasta esa parte inexistente del código, pero igualmente valoraremos si este cambio es necesario y nos ahorra problemas futuros.

## 2.Definición plan de mantenimiento
Ahora que ya tenemos un informe en el que basarnos y posibles errores que corregir, pasamos a la elaboración del plan de mantenimiento.
### 2.1-Cambios posibles
Basándonos en el informe anterior, podemos definir unos cuantos cambiso a llevar cabo, esots los divideremos en dos categorías según el plugin que los ha detectado.


Detectados por PMD:
 * En la clase ControlCuentaCorriente.java
    * Useless parentheses Line 47
    * Useless parentheses Line 47
    * Useless parentheses Line 69

Detectados por FindBugs:

* En la clase [com.mohacarlos.ejercicio1.ExcepcionFecha](https://github.com/Mohamed11302/ISO2-2022-BC02-Testing-P1/wiki/Mantenimiento/_edit#com.mohacarlos.ejercicio1.ExcepcionFecha).java:
  * Unreadfield: should this field be static? Line 5