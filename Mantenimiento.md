## 1.Resumen inicial
Para tener algo en lo que basarnos a la hora de hacer un resumen sobre el estado actual del proyecto, nos iremos al pom, en concreto al site generado por los plugin PMD y BugFinder, adjuntamos las capturas de los siguientes plugins:

**PMD:**
 
![screencapture-file-C-Mis-Documentos-Uni-Segundo-Metodologia-EspacioJava-Practica-4-ISO2-2022-BC02-Testing-P1-ejercicio1-V-0-0-3-target-site-pmd-html-2022-12-22-03_13_41](https://user-images.githubusercontent.com/92685068/209040202-5beec4e6-c08b-49c0-ada9-cf9f6874bb6f.png)

Empezaremos pues por los defectos que nos ha encontrado este plugin, tenemos únicamente dos que corresponderían a un fallo de escritura de código, paréntesis innecesarios encontrados en cuatro sitios diferentes y un if que podríamos combinar.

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
    * Useless parentheses Line 56
    * CollapsibleIfStatements Line 39-41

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

Detectados por PMD:
 * En la clase com.mohacarlos.ejercicio1.Fecha.java
    * Useless parentheses Line 56

**Original:**

    public boolean determinarAñoBisiesto() {
        boolean visiesto;
        if ((this.getAño() % 4 == 0 && this.getAño() % 100 != 0) || this.getAño() % 400 == 0) {
            visiesto = true;
        } else {
            visiesto = false;
        }
        return visiesto;
    }
}

**Corrección:**

    public boolean determinarAñoBisiesto() {
        boolean visiesto;
        if (this.getAño() % 4 == 0 && this.getAño() % 100 != 0 || this.getAño() % 400 == 0) {
            visiesto = true;
        } else {
            visiesto = false;
        }
        return visiesto;
      }
    }

Eliminados paréntesis innecesarios en el método determinarAñoBisiesto de la clase com.mohacarlos.ejercicio1.Fecha.java

    * CollapsibleIfStatements Line 39-41

**Original:**

    public void setMes(int mes) throws ExcepcionFecha {
        if (mes == 4 || mes == 6 || mes == 9 || mes == 11) {
            if (this.dia == 31) {
                throw new ExcepcionFecha(3);
            }
        }
        this.mes = mes;
    }

**Corrección:**

    public void setMes(int mes) throws ExcepcionFecha {
        if ((mes == 4 || mes == 6 || mes == 9 || mes == 11) && this.dia == 31) {
                throw new ExcepcionFecha(3);           
        }
        this.mes = mes;
    }

Hemos conseguido ahora que en vez de dos sentencias if andidadas solo haya una.

Pasamos ahora al segundo cambio:

**Detectados por FindBugs:**
* En la clase com.mohacarlos.ejercicio1.ExcepcionFecha.java:
  * Switch statement found in com.mohacarlos.ejercicio1.ExcepcionFecha.getMessage() where default case is missing Line 15-35

**Original:**

    public String getMessage(){
         
        String mensaje="";
        switch(codigoError){
            case 1:
                mensaje="Error, el valor del dia debe estar entre 1 y 31";
                break;
            case 2:
                mensaje="Error, los dias de este mes deben ser 31";
                break;
            case 3:
                mensaje="Error, los dias de este mes deben ser 30";
                break;
            case 4:
                mensaje="Error, los dias de este mes deben ser 28";
                break;
            case 5:
                mensaje="Error, los dias de este mes deben ser 29";
                break;
            case 6:
                mensaje="Error, el valor del mes debe estar entre 1 y 12";
                break;
            case 7:
                mensaje="Error, el valor del año debe ser un numero positivo";
                break;
        }
         
        return mensaje; 

**Corrección:**
 
    public String getMessage(){
         
        String mensaje="";
        switch(codigoError){
            case 1:
                mensaje="Error, el valor del dia debe estar entre 1 y 31";
                break;
            case 2:
                mensaje="Error, los dias de este mes deben ser 31";
                break;
            case 3:
                mensaje="Error, los dias de este mes deben ser 30";
                break;
            case 4:
                mensaje="Error, los dias de este mes deben ser 28";
                break;
            case 5:
                mensaje="Error, los dias de este mes deben ser 29";
                break;
            case 6:
                mensaje="Error, el valor del mes debe estar entre 1 y 12";
                break;
            case 7:
                mensaje="Error, el valor del año debe ser un numero positivo";
                break;
            default:
            	mensaje="Error, fecha mal introducida";
            	break;
        }
         
        return mensaje;
         
    }
Con esto habríamos terminado el cambio 2 también. Una vez pasemos de nuevo el testing antes realizado para comprobar que nada ha salido mal y seguimos con el mismo nivel de cobertura, tendremos lista la versión 0.0.4.

### 2.5-Prioridad asignada 
En un principio, como son pocos cambios y todos de poca relevancia a nivel de cambios sustanciales dentro del código, todos tendrán asignada la misma prioridad, que llamaremos 1. Así pues se puede proceder a asignar Cargos

### 2.6-Asignación responsabilidades

Abrimos los issues correspondientes a Diego Cordero para cambiar el código, Alejandro Medina para hacer el pull request correspondiente.
Además dentro de los issues, abriremos los correspondientes para aprobar los cambios realizados.

* [Issue](https://github.com/Mohamed11302/ISO2-2022-BC02-Testing-P1/issues/1) Aprobación cambios
* [Issue](https://github.com/Mohamed11302/ISO2-2022-BC02-Testing-P1/issues/2) realización cambio 1
* [Issue](https://github.com/Mohamed11302/ISO2-2022-BC02-Testing-P1/issues/4) realización cambio 2


El día 22 de Diciembre se comienza con el Mantenimiento, y se espera no tardar más de un día laboral, con lo que este mantenimiento debería **finalizar el día 22 de Diciembre también**

### 2.7-Explicación cambios realizados
De los cambios realizados poco más hay que explicar al margen de lo que ya nos dice el propio informe. En el caso de los cambios propuestos por PMD nos encontramos con un mantenimiento correctivo corrigiendo el uso de paréntesis en varias decisiones que potencialmente podría haber causado fallos en un futuro. También realizamos un cambio a la hora de quitar un if anidado y convertirlo en parte de la condición anterior, esto sería correctivo también y nos ayuda a optimizar el código.

En el caso de cambios propuestos por FindBug nos encontramos ante el mismo tipo de mantenimiento entre correctivo y preventivo, pues es algo que se debería haber hecho pero como no se ha hecho nos podría afectar en un futuro cercano y lo corregimos para evitarlo. En este caso se trata de una cláusula switch que no tiene su parte de default, con lo que al estar esta parte dentro de las normas de programación limpias, lo consideraremos un mantenimiento correctivo al haber tenido que estar hecho desde un principio.

## 3-Informe de la ejecución
A continuación, adjuntamos un resumen de la ejecución del plan de mantenimiento realizado en el punto anterior
### 3.1-Resumen de la ejecución del plan de mantenimiento
El plan de mantenimiento se ha ejecutado según lo previsto, cada persona encargada se ha hecho cargo de su trabajo en el tiempo estimado o menos. En el caso de los cambios en el código no fue necesaria ni una hora por esto la ejecución de este plan no ha durado más de un día laboral, con lo que se sigue con el plan de acabar el día 22 de Diciembre.

Hemos realizado un grupo para agrupar los cambios en una sola rama, en este caso los cambios 1 y 2 iban de la mano porque los realizaba un único desarrollador ya que no resultaba en un trabajo muy costoso. Con esto, como habíamos inidicado en el plan, los cambios 1 y 2 constituirán una única versión del código, la 0.0.4.

### 3.2-Análisis según PMD y BugFinder
El informe que nos ha generado el código con las nuevas correcciones se encuentra subido en github, sustituyendo al anterior, algunas cosas a destacar es que ya no tendríamos ningún error a resolver:

Duplicados: 

![image](https://user-images.githubusercontent.com/92685068/209046951-f0bd7715-dee7-451b-880d-3c474e3ce460.png)

PMD:
  
![image](https://user-images.githubusercontent.com/92685068/209046863-21851ebb-ff4b-4769-a7ee-74c56d3b1fde.png)

FindBugs:
 
![image](https://user-images.githubusercontent.com/92685068/209046904-c814f774-71fc-4c4d-b9a1-a0f9baf3d553.png)


Este vacío en esas páginas nos indica que todo el mantenimiento correctivo ha sido llevado a cabo correctamente, pues ya no hay bugs a corregir. Pasamos pues de la rama de cambios a la rama de mantenimiento.

### 3.3-Comparativa con la versión original o primer release
Como ya tenemos adjutnadas capturas de los dos estados del proyecto, ahora adjuntaremos el site para que se pueda ver una comparativa en profundidad:

* Site inicial (Actualmente en rama main):

  * [Site original](https://github.com/Mohamed11302/ISO2-2022-BC02-Testing-P1/blob/main/ejercicio1%20V.0.0.3/target/site/index.html)

* Site posterior al mantenimiento (Actualmente en rama mantenimiento):

  * [Site post-mantenimiento](https://github.com/Mohamed11302/ISO2-2022-BC02-Testing-P1/blob/Mantenimiento/ejercicio1%20V.0.0.4/target/site/index.html)

Comprobamos eso sí que tanto las pruebas con jacoco y suefire no han fallado al volverlas a realizar en el mantenimiento, y en este caso podemos ver que siguen igual cerca de un 100% de cobertura y de éxito:

Jacoco:
[Original](https://htmlpreview.github.io/?https://github.com/Mohamed11302/ISO2-2022-BC02-Testing-P1/blob/main/ejercicio1%20V.0.0.3/target/site/jacoco/index.html)

![image](https://user-images.githubusercontent.com/92685068/209048163-a097f18b-39e3-4ba5-8757-dbf74e759b27.png)


[Mantenimiento](https://htmlpreview.github.io/?https://github.com/Mohamed11302/ISO2-2022-BC02-Testing-P1/blob/Mantenimiento/ejercicio1%20V.0.0.4/target/site/jacoco/index.html)
![image](https://user-images.githubusercontent.com/92685068/209047955-a1f4a914-6c82-493d-82d2-668c0a02c1b6.png)

Surefire:

[Original](https://htmlpreview.github.io/?https://github.com/Mohamed11302/ISO2-2022-BC02-Testing-P1/blob/main/ejercicio1%20V.0.0.3/target/site/surefire-report.html)

![image](https://user-images.githubusercontent.com/92685068/209048261-a2c7bfc8-f868-4896-9f60-422b42c8fabc.png)

[Mantenimiento](https://htmlpreview.github.io/?https://github.com/Mohamed11302/ISO2-2022-BC02-Testing-P1/blob/Mantenimiento/ejercicio1%20V.0.0.4/target/site/surefire-report.html)
![image](https://user-images.githubusercontent.com/92685068/209048068-7bf35423-bab4-4c7a-941e-d7f97e2f0d75.png)

### 3.4-Estudio resolución de cambios

Finalmente, tras comprobar que todo sigue igual, el testing sigue correcto y se ha llegado al nievel esperado con la mantenibilidad, decidimos hacer un pull request hacia la rama main con la nueva versión y sacaremos otra release asegurándonos de haber cambiado el número del patch a 0.0.4

Esta release será la [siguiente](https://github.com/Mohamed11302/ISO2-2022-BC02-Testing-P1/releases/tag/Release-ejercicio1V.0.0.4)

### 3.4-Informe de calidad
En cuanto a estándares de calidad de lo que más podremos hablar será de mantenibilidad del código y de reducción de bugs. 
Empezando por el segundo aspecto, hemos visto que en teoría ya no quedaría ningún bug según los plugins que hemos elegido de Maven, con lo que habríamos pasado de tener 3 bugs a 0.

En términos de mantenibilidad nos hemos encontrado con un códigoq ue tal vez fuera más fácilde mantener escrito de distinta manera. SOlo había una clase con muchas líneas de código y muchos métodos, esto útlimo sería unpoco lo único que ayudaría a l mantenimiento. PAra ayudar a este estándar hemos creado un par de métodos dos que simplifican las cosas. Cierto es que hay ceitas variables globales qeu ayudan a la hora de tener que hacer un cambio para todo el código. En resumen, tenemos un código que, no siendo el código más mantenible del mundo, es aceptable.

## 3.5 Confirmación planificación

El resultado temporal final ha sido el siguiente que se nos detalla en los [insigths](https://github.com/Mohamed11302/ISO2-2022-BC02-Testing-P1/network) de github:

![image](https://user-images.githubusercontent.com/92685068/209048691-616a9fe2-c4dc-408c-8892-8b8da55b7dcf.png)

Como se puede comprobar, empeszamos el día 22 con el mantenimiento y lo acabamos el mismo día, todo conforme a la planificación. Con todo esto, damos por finalizado el mantenimiento.





