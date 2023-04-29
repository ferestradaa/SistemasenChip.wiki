## Objetivo

Siguiendo el análisis de los puertos de comunicación, vamos a estudiar la funcionalidad y configuración
del puerto I2C. Para ello se requiere de una pantalla OLED de 128x64 caracteres con comunicación I2C.
Requiere de instalar las siguientes librerías dentro de la raspberry:

- pip3 install adafruit-circuitpython-ssd1306
- sudo apt-get install python3-pil

Deberá enviar desde la Raspberry el nombre completo de los integrantes de su equipo de trabajo a la
pantalla y habilitar una opción en la que el usuario, através del teclado de la computadora conectado a
la Raspberry, pueda enviar un mensaje a imprimirse en la pantalla OLED (no mayor a 50 caracteres).  

## Desarrollo 

Lo primero es hacer la instalación del programa Arduino IDE en una de las laptops de nuestro equipo. Luego dentro del software programamos los mensajes que queremos que se escriban en la terminal por medio de la tarjeta Arduino. Lo siguiente fue hacer la conexión de la tarjeta con nuestro monitor para poder visualizar su contenido. A la tarjeta raspberry, conectamos una fuente de alimentación de un cable tipo usb C. 

Además, después de haber instalado nuestro programa dentro de la tarjeta hay que conectar nuestro tarjeta Arduino UNO a uno de los puertos UART de la tarjeta Raspberry. Utilizando una protoboard conectamos a la raspberry nuestra pantalla oled. Finalmente desarrollamos el programa en Python que se encargará de llamar al programa dentro de la Arduino y desplegar la información en la terminal.

A continuación se muestra el código en Python que se encarga de realizar la comunicación con la pantalla OLED y posteriormente desplegar los mensajes que se solicitan para esta actividad. 

## Código en Python

```py
import time as t
import serial
i2c = busio.I2C(SCL, SDA)
disp = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c)
disp.fill(0)
disp.show()

def names():
    image = Image.new('1', (128, 64))
    width = disp.width
    height = disp.height
    image = Image.new('1', (width, height))
    draw = ImageDraw.Draw(image)
    font = ImageFont.load_default()
    draw.rectangle((100,100,width,height), outline=100, fill=255)
    draw.text((15, 16), 'Fernando Estrada', font=font, fill=255)
    draw.text((15, 26), 'Arick Morelos', font=font, fill=255)
    draw.text((15, 36), 'Guillermo Ramos', font=font, fill=255)
    # Muestra Textofrom board import SCL, SDA
import busio
from PIL import Image, ImageDraw, ImageFont
import adafruit_ssd1306

    disp.image(image)
    disp.show()
    t.sleep(2)
def entrada():

    image1 = Image.new('1', (128, 64))
    width = disp.width
    height = disp.height
    image1 = Image.new('1', (width, height))
    #draw.rectangle((0,0,width,height), outline=0, fill=0)
    draw = ImageDraw.Draw(image1)
    font = ImageFont.load_default()
    #raw.text((30, 16), 'Oskar Villa', font=font, fill=255)
    draw.line((5,15, 100, 15), fill=255)
    draw.line((5,50, 100, 50), fill=255)
    
    draw.text((15, 16), 'Inserte su mensaje', font=font, fill=255)
    message = string(input("Inserte su mensaje : "))
    
    if (len(message) >= 50):
        draw.text((15, 16), 'Mensaje mayor a 50 caracteres', font=font, fill=255)
        t.sleep(3)
    else:
        draw.text((15, 26), message, font=font, fill=255)
    
    # Muestra Texto
    disp.image(image1)
    disp.show()
    t.sleep(3)

def uart():
    image2 = Image.new('1', (128, 64))
    width = disp.width
    height = disp.height
    #image = Image.new('1', (width, height))
    draw2 = ImageDraw.Draw(image2)
    font = ImageFont.load_default()
    #$draw2.rectangle((100,100,width,height), outline=100, fill=255)
    s= serial.Serial("/dev/ttyACM0",9600)
    print(s.name)
    for i in range (7):
        x = s.readline()
        print (x)
    s.close()
  
    # Muestra Texto
    disp.image(image2)
    disp.show()
    t.sleep(2)

names()
entrada()
uart()

```

## Codigo de arduino 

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

Nuevamente, este código de arduino se encarga únicamente de desplegar mensajes en la terminal

## Funcionamiento desde la terminal 

![image](https://user-images.githubusercontent.com/101828467/235279168-a2fd018b-e062-45d5-984d-8ffba9f2702f.jpeg)

_Verificación de conexión correcta de pantalla OLED a Raspberry_

Por otro lado, en la vista desde la terminal podemos ver cómo al iniciar el programa después de desplegar el primer mensaje, nos pide como usuario que escribamos el input que queremos que se proyecte en la pantalla oled. Para posteriormente imprimir los mensajes que designamos en el programa de la actividad anterior.

![image](https://user-images.githubusercontent.com/101828467/235279267-decf55b4-6178-40f2-9e83-78c928b54493.jpeg)

Antes de proyectar el mensaje establecido por el usuario. Primero proyecta dentro de la pantalla el nombre de todos los integrantes del equipo. Tal y como lo establecimos dentro del programa en Python con el fin de verificar el correcto funcionamiento de la pantalla oled.

![image](https://user-images.githubusercontent.com/101828467/235279292-2651752a-e931-4a16-9ddf-6a8d9b620eb1.jpeg)

Una vez que el programa realiza el paso anterior dentro de la terminal nos arroja el texto de que quiere que nosotros escribamos un mensaje para que se proyecte en la pantalla. Después de que el usuario escribe su mensaje el programa automáticamente lo mando a la pantalla oled, para que así esta lo proyecte. Esto dura unos cuantos segundos ya que después el mensaje desaparece mostrando así el fin de nuestro programa.

## Conclusiones 

Esta si bien era una actividad con una complejidad mayor a la anterior. Era relativamente sencilla de hacer. Debido a que la problemática más grande que se nos presento fue el entender como hacer funcionar la pantalla oled estableciendo la conexión entre esta y la tarjeta raspberry. Sin embargo fue algo interesante ya que a pesar de su diminuto tamaño la calidad de la imagen de la pantalla era mayor a la que pensábamos en un inicio que esta iba a alcanzar.





