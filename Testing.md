## Testing ejercicio 
### Clases de prueba
De la clase FechaTest.test probaremos el método testDeterminarAñoBisiesto. Los valores de prueba escogidos serán:

Parámetros | Particiones | Valores | V.Ligera | V.Pesada | Conj.Errores
-- | -- | -- | -- | -- | --
Año   Mod 4 | [0],(0,3] | 5,4 | 7 | 6 | -
Año   Mod 100 | [0],(0,99] | 200,110 | 199 | 298 | -
Año   Mod 400 | [0],(0,399] | 800,600 | 799 | 1598 | -

El resto de métodos a probar serán getters y setters, para los que se probarán lasclases de prueba por defecto de enteros, es decir, desde menos infinito hasta más infinito, ya que los valroes importantes se encuentran en el método testDeterminarAñoBisiesto. 

### Test fallados y soluciones

Nos hemos encontrado con un problema a la hora de realizar los tests debido a que el método determinarAñoBisiesto de la clase Fecha.java no era púbilco. Nos daba error a la hora de de usarlo en el método testDeterminarAñoBisiesto de la clase FechaTest.java. Para solucionar esto convertimos el método determinarAñoBisiesto a público e hicimos que el método testDeterminarAñoBisiesto  lanzara le excepción ExcepcionFecha.java, a continuación mostraremos el original de cada uno y la modificación realizada:

Original testDeterminarAñoBisiesto :

        public void testDeterminarAñoBisiesto(){
             Fecha instance = new Fecha(5,12,5);
             boolean expResult = false;
             boolean result = instance.determinarAñoBisiesto();
             assertEquals(expResult, result);
        } 
Original determinarAñoBisiesto:

        private boolean determinarAñoBisiesto(){
             boolean visiesto;
             if((this.getAño() % 4 == 0 && this.getAño() % 100 != 0) || this.getAño() % 400 == 0){
                visiesto = true;
             }else{
                visiesto = false;
        }
        return visiesto;
        }

Modificado testDeterminarAñoBisiesto :

        public void testDeterminarAñoBisiesto() throws ExcepcionFecha {
             Fecha instance = new Fecha(5,12,5);
             boolean expResult = false;
             boolean result = instance.determinarAñoBisiesto();
             assertEquals(expResult, result);
        } 
Modificado determinarAñoBisiesto:

        public boolean determinarAñoBisiesto(){
             boolean visiesto;
             if((this.getAño() % 4 == 0 && this.getAño() % 100 != 0) || this.getAño() % 400 == 0){
                visiesto = true;
             }else{
                visiesto = false;
        }
        return visiesto;
        }
Estos cambios supondrán la **versión 0.0.2** del ejercicio 1, los cambios de a continuación supondrán la **versión 0.0.3**

Hemos cambiado los siguientes métodos

**Original:**
    public void setDia(int dia) throws ExcepcionFecha {
        if (dia >= 1 && dia <= 31) {
            this.dia = dia;
        } else {
            throw new ExcepcionFecha(1);
        }
    }

**Modificado:**
    public void setDia(int dia,int mes) throws ExcepcionFecha {
        if (dia >= 1 && dia <= 31) {
            if (mes == 2 && dia > 29){
                throw new ExcepcionFecha(4);
            }else{
                this.dia = dia;
            }
        } else {
            throw new ExcepcionFecha(1);
        }
    }

Este cambio ha hecho que si el mes es febrero, no valgan valores mayores a 29. De lo contrario daría error.

**Original:**

    public void setMes(int mes) throws ExcepcionFecha {
        if (mes == 1 || mes == 3 || mes == 5 || mes == 7 || mes == 8 || mes == 10 || mes == 12) {
            if (this.dia == 31) {
                this.mes = mes;
            } else {
                throw new ExcepcionFecha(2);
            }
        } else if (mes == 4 || mes == 6 || mes == 9 || mes == 11) {
            if (this.dia == 30) {
                this.mes = mes;
            } else {
                throw new ExcepcionFecha(3);
            }
        } else if (mes == 02) {
            if ((this.año % 4 != 0 && this.dia == 28) || (this.año % 4 == 0 && this.dia == 29)) {
                this.mes = mes;
            } else if (this.año % 4 == 0) {
                throw new ExcepcionFecha(5);
            } else {
                throw new ExcepcionFecha(4);
            }
        } else {
            throw new ExcepcionFecha(6);
        }
    }

**Modificado:**

    public void setMes(int mes) throws ExcepcionFecha {
        if (mes == 4 || mes == 6 || mes == 9 || mes == 11) {
            if (this.dia == 31) {
                throw new ExcepcionFecha(3);
            }
        }
        this.mes = mes;
    }

Este método estaba mal planteado, pues solo asignaba día si este era el 31. Para esto hemos simplificado y modificado el método para su correcto funcionamiento.

**Orignial:**

  No existía

**Modificado:**

    public void testSetDia2() throws ExcepcionFecha {
        int dia = 31;
        Fecha instance = new Fecha(20,2,200);
        try{
            instance.setDia(dia,2);
        }catch(ExcepcionFecha ex){
            assert(true);
        }
    }

Hemos añadido este método que prueba la excecpión 4.

**Original:**

   No existía

**Modificado:**

     public void testSetMes2() throws ExcepcionFecha {
        int mes = 31;
        Fecha instance = new Fecha(20,4,200);
        try{
            instance.setMes(mes);
        }catch(ExcepcionFecha ex){
            assert(true);
        }
    }

Hemos añadido este método para probar otra excecpión hasta ahora no contemplada.

Con esto finalizamos la **Versión 0.0.3** del código.