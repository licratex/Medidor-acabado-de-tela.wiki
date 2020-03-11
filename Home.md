Welcome to the TECLADOVIRTUAL wiki!

## Objetivo

Diseñar una función que pueda correr sobre una placa arduino (uno y mega cambiando los pines de ser necesario), la cual recibe un valor decimal y lo aproxima según la configuración de la función y en un PC se digita donde esté el cursor del teclado, es decir, para efectos del PC lo que tiene conectado por usb es un teclado y no una placa arduino.


## Requerimientos

La función se puede configurar cambiando valores en las siguientes etiquetas en la cabecera del programa.

1. T_DECIMALES: VALOR ENTRE 0 Y 3 que determina la cantidad de posiciones decimales al que se aproxima el numero, por ejemplo si la función recibe 8,299 y se solicita 1 solo decimal enviará por teclado "8,3" **(se debe hacer la aproximación correcta).**

2. T_SEPARADOR: El separador decimal puede ser coma (,) o punto(.), el "0" indica coma y el "1" indica punto.

3. T_MODO DE ENVÍO: Modo de envío: **0=ON REQUEST**(mediante un pulsador conectado al arduino el tag que se utiliza para este pin es **T_PRINT **se envía el dato al pc), **1=ALLWAYS**(la función envía continuamente el dato al pc), **2=DISABLE** (no envía dato al pc solo hace la aproximación), **3=STABLE** envía cuando el dato es estable (este modo de envío se explica a detalle al final de esta página).

4. T_TIEMPO: Periodo de muestreo (generalmente entre 1 y 10 segundos): Es el tiempo que se utiliza para determinar si la lectura es estable .

5. T_MINIMO: Valor mínimo para envío de dato, si se setea esta etiqueta en 20 , aunque se esté en condición estable no se hará el envío si el numero aproximado está por debajo de este valor.

_**STABLE**_ Se introducirán valores a la función desde el loop principal, si después de la aproximación, son iguales todos estos valores durante el tiempo T_TIEMPO se hace el envío al PC. Ejemplo: si el tiempo son 5 segundos y se configura para aproximar a 2 decimales y se obtienen durante 2 segundos seguidos valores como los siguientes: 

18,7777
18,7776
18,7779
18,7778
18,7777
.
.
.
.
.
18,7777

se aproximarán a los valores siguientes:

18,78
18,78
18,78
18,78
18,78
.
.
.
.
.
18,78

Debido a que los valores son iguales, se determina que hay estabilidad y se envía el dato. 