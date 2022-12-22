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
Estos cambios supondrán la **versión 0.0.2** del ejercicio 1, los cambios de a continuación supodnrán la **versión 0.0.3**