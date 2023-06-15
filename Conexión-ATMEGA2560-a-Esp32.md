***
### 1. Conexión RT TX
Para realizar la conexión del Arduino Mega al Esp32 se estará usando un protocolo de comunicación serial UART2. A diferencia del protocolo convencional, que implica la conexión por cable de datos y la configuración de un COM, este protocolo se encarga de transmitir y recibir datos a través de los puertos RX y TX de ambos microcontroladores. 

Para realizar la conexión al Mbot: 
1. Con ayuda de una llave Allen, retire los tornillos que sujetan la tapa superior del robot mBot
Mega (desconecte previamente el sensor óptico).

2. Una vez retirada la tapa y con la tarjeta de control descubierta, con el robot apagado, realice las
conexiones mostradas en la siguiente figura (requiere jumpers hembra-hembra [TX & RX] y
hembra-macho [+5V & GND])

![image](https://github.com/ferestradaa/SistemasenChip/assets/101828467/9a37795e-ecef-47e7-a5d8-3808e954afcf)

### 2. Conexión conjunta
![image](https://github.com/ferestradaa/SistemasenChip/assets/101828467/58a78176-a7fd-4263-beaa-57df8b28fb23)
