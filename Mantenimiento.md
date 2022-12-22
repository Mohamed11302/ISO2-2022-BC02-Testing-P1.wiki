## 1.Resumen inicial
Para tener algo en lo que basarnos a la hora de hacer un resumen sobre el estado actual del proyecto, nos iremos al pom, en concreto al site generado por los plugin PMD y BugFinder, adjuntamos las capturas de los siguientes plugins:

**PMD:**
 
![screencapture-file-C-Mis-Documentos-Uni-Segundo-Metodologia-EspacioJava-Practica-4-ISO2-2022-BC02-Testing-P1-ejercicio1-V-0-0-3-target-site-pmd-html-2022-12-22-03_13_41](https://user-images.githubusercontent.com/92685068/209040202-5beec4e6-c08b-49c0-ada9-cf9f6874bb6f.png)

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
 * En la clase com.mohacarlos.ejercicio1.Fecha.java
    * Useless parentheses Line 47
    * Useless parentheses Line 47
    * Useless parentheses Line 69

Detectados por FindBugs:

* En la clase com.mohacarlos.ejercicio1.ExcepcionFecha.java:
  * Switch statement found in com.mohacarlos.ejercicio1.ExcepcionFecha.getMessage() where default case is missing Line 15-35

### 2.2-Análisis viabilidad

Entendemos que este tipo de cambio es un cambio menor dentro del proyecto, pues consiste en modificar únicamente unas pocas líneas de código, en algunas de hecho solo hay que borrar paréntesis. Pensamos que como mucho este cambio nos llevaría como pareja, una hora trabajando, es por ello por lo que vemos viable realizar todos los cambios que nos han sido propuestos en los informes. 
Procedemos ahora a la aprobación de los cambios.

### 2.3-Registro de aprobación de cambios

En este caso los encargados del mantenimiento aprobamos todos los cambios propuestos en el informe mencionados en el punto 2.1 de resumen inicial.

Para poder hacerlos todos y teniendo en cuenta que el mismo desarrollador se va a encargar de los mismos cambios, vamos a separar todos los bugs en dos cambios, los bugs de la calse fecha se corregiránen el **cambio 1** y los bugs de la ExcecpcionFecha.java se corregirán en el **cambio 2**

No obstante estos dos cambios correpsodnerána la msima versión del código igualmente, que correspondería a Ejercicio 1.v.0.0.3
Esta aprobación, qeudará registrada en el siguiente [issue](https://github.com/Mohamed11302/ISO2-2022-BC02-Testing-P1/issues/1)

### 2.4-Correcciones
Aportamos capturas de los cambios propuestos. Como en este caso concreto los cambios a realizar son todos los mismos, pero en distintas clases, pondremos capturas de un ejemplo de cambio en una única clase:

**Detectados por PMD:**
* En la clase ControlCuentaCorriente.java
  * Useless parentheses Line 20
**Original:**
 
![image](https://user-images.githubusercontent.com/115668275/208986155-61a4eef0-ed7e-4925-b7c1-135d2bbbd110.png)

**Corrección:**

![image](https://user-images.githubusercontent.com/115668275/208986165-2bcf39ca-f109-452b-a938-d27dfda52039.png)

Paréntesis innecesarios eliminados en líneas 20, 22 y 24 de la clase ControlCuentaCorriente.java.


**Detectados por FindBugs:**
* En la clase Ahorra_Ahora_que_Puedes.java:
  * Unreadfield: should this field be static? Line 5

**Original:**

![image](https://user-images.githubusercontent.com/115668275/208986435-08c792a6-463c-43bc-bb1f-606640dcfc58.png) 

**Corrección:**
 
![image](https://user-images.githubusercontent.com/115668275/208986455-511bdef7-bb8c-4a0d-a74f-82ec71d5fcfe.png)
