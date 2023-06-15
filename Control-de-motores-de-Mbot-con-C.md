*** 
### Introducción 
 A continuación se presenta el código implementado para obtener el control de motores del Mbot utilizando lenguaje C y el IDE de Arduino a través del uso de sistemas operativos en tiempo real usando FreeRtos. Cabe recalcar que a pesar de que se esta recurriendo al IDE de Arduino, el programa no depende del uso de funciones genéricas de Arduino, si no de C completamente. Es decir, se utilizan registros y puertos del microcontrolador protagonista, siendo el ATMEGA 2650. 

***
### 1. Incluir librerías y headers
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

#include <avr/io.h>
#include <Arduino.h>
#include <Wire.h>
#include <SoftwareSerial.h>
//Carga los archivos .h y .cpp para los sensores
#include "src/MeSingleLineFollower.h"
#include "src/MeCollisionSensor.h"
#include "src/MeBarrierSensor.h"
#include "src/MeNewRGBLed.h"
#include <MeMegaPi.h>
#include <Arduino_FreeRTOS.h>
```
Se realiza la declaración de métodos así como la asignación de sensores Barrier y Collision. 

```ino
MeBarrierSensor barrier_60(60);
MeBarrierSensor barrier_61(61);
MeBarrierSensor barrier_62(62);
MeCollisionSensor collision_65(65); 
MeCollisionSensor collision_66(66); 

```
***
### 2. Setup 


Se declaran los puertos a utilizar para inicializar USART, accionar los motores del Mbot y controlar el PWM. Además, dado el esquema que debe seguir un programa basado en FreeRtos, es sumamente importante indicar la creación de tareas. Para este caso, se han creado 2 tareas, una para leer constantemente los valores ingresados por el puerto serial en relación a los motores del Mbot y otra para leer el estado de los sensores. 

```ino
void setup() {

  //DDRB = 0XFF;
  UCSR2B = (1<<TXEN2) | (1<<RXEN2);   //INITIALIZE USART0
  UCSR2C = (1<<UCSZ21) | (1<<UCSZ20);
  
  UBRR2L = 103; 
  
   xTaskCreate(vTaskMbot,"Mbot TASK",100,NULL,2,NULL); // tarea para Mbot con prioridad mas alta
   xTaskCreate(vTaskSensores,"Sensor TASK",100,NULL,1,NULL); //tarea para controlar lecturas de sensores

  
  unsigned char ch;
  
  DDRB = 0xFF; //declarar puertos como output para todos los motores
  DDRC = 0xFF;
  DDRH = 0xFF;
  DDRG = 0xFF;
  
  TCCR1A = 0b10100001;
  TCCR4A = 0b00101001;
  TCCR1B = 0b00001100;
  TCCR4B = 0b00001100;
  
  int n = 51; //se setea la velocidad de los motores al 20%
  
  OCR1A = n;
  OCR1B = n;
  OCR4C = n;
  OCR4B = n;
  
  //PORTB = 0b01100000; // pines de enable para motores (5,6)
  PORTC = 0b00010101; // pines para motores (0, 2,4)
  //PORTH = 0b00110000;  //pines para enable de motores (4, 5)
  PORTG = 0b00000001; // pin para motor 3

}
```
***
### 3. Funciones generales
Se agregan las funciones para activar motores en función de la dirección del movimiento. Se activan distintos pines dentro del puerto correspondiente para realizar el movimiento deseado de las llantas. 

```ino
void forward(){ // adelante 
  PORTC = 0b00101010; // pines para motores (0, 2,4)
  PORTG = 0b00000010; // pin para motor 3
}

void backward(){ // atrás
  PORTC = 0b00010101;
  PORTG = 0b00000001;
}
void left(){ //izquierda
  PORTC = 0b00010110; // pines para motores (0, 2,4)
  PORTG = 0b00000010; // pin para motor 3
}

void right(){ //derecha
  PORTC = 0b00101001; // pines para motores (0, 2,4)
  PORTG = 0b00000001; // pin para motor 3
}

void stopp(){ //detenerse
  PORTC = 0b00000000; // pines para motores (0, 2,4)
  PORTG = 0b00000000; // pin para motor 3
  
}
```
Se agregan las funciones para leer el estado de los sensores de barrier y collision. En caso de que los sensores de barrier detected un obstaculo, se mandará el valor de 1 a través del serial UART2, caso contrario se manda un 2. Para los de collisión, si se detecta la misma se despliega un 3, caso contrario 3

```ino
void barrierB(){ //Sensor barrier
  int barrier;  
  if(barrier_60.isBarried() || barrier_61.isBarried()){ //Condicional para parar los motores si el sensor detecta un obstaculo
     barrier = 1; 
     while (!(UCSR2A &(1<< UDRE2)));
     UDR2 = barrier;   
  }
  else{
    barrier = 2; 
     while (!(UCSR2A &(1<< UDRE2)));
     UDR2 = barrier;   
  }
}

void collision(){ // Sensor collision
  int coll; 
  if (collision_65.isCollision() || collision_66.isCollision()){
    coll = 3; 
    while (!(UCSR2A &(1<< UDRE2)));
    UDR2 = coll;   
  }
  else{
    coll = 4; 
    while (!(UCSR2A &(1<< UDRE2)));
    UDR2 = coll;   
  } 
}
```
Se construye el contenido de las tareas. Como se mencionó, la tarea se encarga únicamente de leer el UART para posteriormente mandar a llamar a la función de movimiento correspondiente (estando fuera de la tarea). Es importante mantener un delay corto con el fin de que la transición de tareas pueda alternase de manera correcta y eficientemente. 
```ino

void vTaskMbot (void * pvParameters){
  while (1){

  while (!(UCSR2A&(1<<RXC2)));// WAIT UNTIL NEW DATA
  char ch = UDR2;
  //UDR0 = ch;

    if (ch == 'f') //elementos enviados al serial 
    {
      forward(); 
    }
    if (ch == 's') //parar
    {
      stopp();
    }
    if (ch == 'b') //atras
    {
      backward();
    }
    if (ch == 'r') //derecha
    {
      right();
    }
    if (ch == 'l') //izquierda
    {
      left();
    }
    vTaskDelay(100/portTICK_PERIOD_MS); 
  }
}

void vTaskSensores (void * pvParameters){
  while(1){
    barrierB(); 
    collision(); 
    vTaskDelay(100/portTICK_PERIOD_MS); 
  }
}


void loop() {
  }
```