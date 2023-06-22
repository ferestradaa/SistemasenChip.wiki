# Diseño de sistemas en chip

***
¿De qué se trata el proyecto? 

El reto para esta unidad de formación consiste en desarrollar un entorno de entretenimiento acompañado del control por internet de un robot modelo Mbot. Se involucra el uso de 3 distintos microcontroladores para enlazarlos entre sí y crear el producto final: esp32, arduino Mega, raspberry pi4. El esp332 se conectará a una red inalámbrica de forma en que servirá como intermediario entre los otros 2 microcontroladores. 

Por un lado, se desarrollará una interfaz gráfica en Python con la cual se controlará el movimiento del robot y el reproductor de musica (entorno de entretenimiento). Una vez que se presione un botón de la interfaz, este dato será subido a una base de datos utilizando firebase. Para el control de motores del Mbot, se utilizará la comunicación serial del UART2 con el fin de que el este mismo pueda recibir los datos que lee el esp32. Lo mismo sucederá con la reproducción de musica, solo que esta vez la transferencia de datos será de forma viceversa entre microcontroladores. 

***
## Índice
* [Control de motores de Mbot con C](https://github.com/ferestradaa/SistemasenChip/wiki/Control-de-motores-de-Mbot-con-C)
* [Leer y escribir en base de datos](https://github.com/ferestradaa/SistemasenChip/wiki/Leer-y-escribir-en-base-de-datos-con-Esp32)
* [Diseño de reproductor de música](https://github.com/ferestradaa/SistemasenChip/wiki/Dise%C3%B1o-de-reproductor-de-m%C3%BAsica)
* [MP3 y el control de Mbot en raspberry pi](https://github.com/ferestradaa/SistemasenChip/wiki/MP3-y-el-control-de-Mbot-en-Raspberry-pi4)
* [Conexión ATMEGA2560 a Esp32](https://github.com/ferestradaa/SistemasenChip/wiki/Conexi%C3%B3n-ATMEGA2560-a-Esp32)

***
## Actividades previas
* [Raspberry y UART](https://github.com/ferestradaa/SistemasenChip/wiki/Raspberry-y-UART)
* [Raspberry y i2C](https://github.com/ferestradaa/SistemasenChip/wiki/Raspberry-y-i2C)