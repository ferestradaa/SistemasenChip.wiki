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

Se incluyen también las cabeceras para incluir métodos y controlar los sensores del Mbot. Para hacerlos funcionar es necesario también crear una carpeta con los recursos necesarios dentro de la misma carpeta del proyecto de Arduino. Se adjunta esta 

```ino 
#include "src/MeSingleLineFollower.h"
#include "src/MeCollisionSensor.h"
#include "src/MeBarrierSensor.h"
#include "src/MeNewRGBLed.h"
MeBarrierSensor barrier_60(60);
MeBarrierSensor barrier_61(61);
MeBarrierSensor barrier_62(62);
MeCollisionSensor collision_65(65); 
MeCollisionSensor collision_66(66); 

```
Posteriormente, se da inicio al setup. Dada la estructura de un programa de FreeRtos, se incluye la creación de las tareas así como la declaración de registros y puertos a utilizar. 
 