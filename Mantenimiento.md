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
        if (mes == 4 || mes == 6 || mes == 9 || mes == 11 && this.dia == 31) {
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