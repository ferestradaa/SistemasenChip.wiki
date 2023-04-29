
***
## Objetivo
En esta actividad se empleará un arduino como emisor de 7 diferentes mensajes a través de UART. Los
mensajes se recibirán en una Raspberry y se imprimirán en pantalla al momento de finalizar la transmisión.

## Desarrollo 

Lo primero hacer la instalación del programa Arduino IDE en un equipo. Luego dentro del software se programaron los mensajes deseados que se escriban en la terminal por medio de la tarjeta Arduino. Lo siguiente fue hacer la conexión de la tarjeta con nuestro monitor para poder visualizar su contenido. A la tarjeta raspberry, conectamos una fuente de alimentación de un cable tipo usb C. Además, después de haber instalado nuestro programa dentro de la tarjeta hay que conectar nuestro tarjeta Arduino UNO a uno de los puertos UART de la tarjeta Raspberry. 
Finalmente se desarrolló el programa en Python que se encargará de llamar al programa dentro de la Arduino y desplegar la información en la terminal.

##

```py
import serial //importa la librería serial dentro del codigo

s=serial.Serial("/dev/ttyACM0",9600)  //se establece el puerto UART de donde se tomaran los datos desde la Arduino hacia la Raspeberry
print (s.name) 

for i in range (7):  //imprime los siete mensajes que escribimos
    x=s.read(s)
    print (x)
s.close()
```

Del otro lado, se agrega el código en Arduino el cual se encarga únicamente de desplegar los mensajes requeridos. 

```ino

void setup() {
  Serial.begin(9600);
}
void loop() {
  Serial.println("mexicanos"); //imprime el mensaje
  Serial.println("al grito"); //imprime el mensaje
  Serial.println("de guerra");  //imprime el mensaje
  Serial.println(" El acero aprestad"); //imprime el mensaje
  Serial.println("y el bridon");  //imprime el mensaje
  Serial.println("y retiemble en su centro la tierra"); //imprime el mensaje
  Serial.println("al sonoro rugir del cannion");  //imprime el mensaje
  delay (4000);  //crea un delay de 4000 milisegundos
```

Al ejecutar el código desde la terminal, se obtiene el siguiente resultado: 

![image](https://user-images.githubusercontent.com/101828467/235278260-4231c0cc-87a7-4913-af16-46d46d7a98d6.jpeg)

Como podemos ver una vez que mandamos a llamar al programa de Python este automáticamente revisa el puerto de la raspberry que declaramos. Toma la información dentro de la tarjeta y la imprime dentro de la terminal.

## Conclusiones

Gracias a esta actividad se logró retomar el funcionamiento de la comunicación serial entre dos dispositivos. Además, pudimos percatarnos que este tipo de ejercicios pueden completarse con un sinfín de lenguajes de programación, incluyendo en este caso a Python. Dada la sencillez de su sintaxis, verdaderamente leer la comunicación es muy eficiente a diferencia de otros lenguajes, tal como lo fue en VHDL en el bloque anterior _Diseño con lógica programable _

