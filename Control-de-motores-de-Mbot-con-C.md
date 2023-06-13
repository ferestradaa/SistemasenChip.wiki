*** 
### Introducción 
 A continuación se presenta el código implementado para obtener el control de motores del Mbot utilizando lenguaje C y el IDE de Arduino a través del uso de sistemas operativos en tiempo real usando FreeRtos. Cabe recalcar que a pesar de que se esta recurriendo al IDE de Arduino, el programa no depende del uso de funciones genéricas de Arduino, si no de C completamente. Es decir, se utilizan registros y puertos del microcontrolador protagonista, siendo el ATMEGA 2650. 

***
### 1. Incluir librerías
En primera instancia, se deben incluir las librerías necesarias para adaptar un código en C usando el microcontrolador, a un archivo de lenguaje Arduino. Además de la librería para comenzar un proyecto en freeRtos. 

```ino
#include <avr/io.h>
#include <Arduino.h>
#include <Wire.h>
#include <SoftwareSerial.h>
#include <MeMegaPi.h>
#include <Arduino_FreeRTOS.h>
```

 