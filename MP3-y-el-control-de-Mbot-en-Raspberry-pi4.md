***
### Introducción
Para empezar con esta parte del proyecto, primero ya debemos contar con el archivo de la interfaz que en nuestro caso se llamaba mp32.py este archivo fue generado utilizando pyuic5, esto nos permitió convertir el archivo mp32.ui que fue generando utilizando QT Designer todo lo relacionado a esto lo puede encontrar en la sección "[Diseño de reproductor de música](https://github.com/ferestradaa/SistemasenChip/wiki/Dise%C3%B1o-de-reproductor-de-m%C3%BAsica)" dentro de esta wiki.

Una vez con nuestro archivo MP32.py creado podemos empezar a darle funcionalidad a cada uno de los elementos de nuestra interfaz.

Primero empezamos importando todas las librerías que se utilizaran, siendo las mas importantes PyQt5, Pygame, Eyed3 y Pyrebase:

```py

    #Imiportamos todas las librearias que utilizaremos
    #pyuic5.exe -x p1.ui -o p1.py
    import os
    from PyQt5 import QtGui, QtCore
    #from PyQt5.QtCore import *
    #from PyQt5.QtGui import *
    from board import SCL, SDA
    import busio
    from PIL import Image, ImageDraw, ImageFont
    import adafruit_ssd1306
    import time as t
    import serial
    from MP32 import *
    import pygame
    import eyed3
    import pyrebase

```
Posteriormente configuramos los parámetros para la conexión con nuestra base de datos en fiebrase.
La firebase será la responsable de guardar los datos de la dirección del Mbot, número de la canción actual, el número que es escrito por el teclado matricial , y el estado de los sensores collision y barrier.
```py
    #seteamos la configuracion para la base de datos
    config = {
        "apiKey": "AIzaSyAYHUhONVse4aLsBPpbSN1URs8KxTNdNgQ",
        "authDomain": "pryecto1-b58cc.firebaseapp.com",
        "projectId": "pryecto1-b58cc",
        "storageBucket": "pryecto1-b58cc.appspot.com",
        "messagingSenderId": "122195239233",
        "appId": "1:122195239233:web:e1c9df21ca906a405801c0",
        "measurementId": "G-5ZYYV4L122",
        "databaseURL": "https://pryecto1-b58cc-default-rtdb.firebaseio.com",
        }
    firebase = pyrebase.initialize_app(config)
    db = firebase.database()`
```


Ahora podemos empezar con la configuración de nuestra interfaz. Primero debemos crear el ambiente en el cual la interfaz se ejecutara.
```py
    #seteamos los parametros para el ambiente de nuestra interfaz
    i2c = busio.I2C(SCL, SDA)
    disp = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c)
    disp.fill(0)
    disp.show()
    j = 1
```

Después creamos la clase que contendrá todas las funciones que le darán funcionalidad a los botones.
```py
    #creamos la clase que contendra todo nuestro codigo principal
    class Ui_MainWindow(QtWidgets.QMainWindow,Ui_MainWindow):
```
La primera función dentro de nuestra clase es la que hara las conexiones entre los botones de la interfaz y las funciones de cada uno de estos, por ejemlo, el "PlayButton" esta conectado con la función "P", esto hará que cada que presionemos el botón de play la función "P" tomará efecto.
```py
        #conectamos lo botones de la interfaz con las funciones que cada uno va a realizar
        def __init__(self, *args, **kwargs):
            QtWidgets.QMainWindow.__init__(self, *args, **kwargs)
            self.setupUi(self)
            self.PlayButton.clicked.connect(self.P)
            self.PauseButton.clicked.connect(self.Pa)
            self.StopButton_3.clicked.connect(self.S)
            self.arriba_button.clicked.connect(self.adelante)
            self.abajo_button.clicked.connect(self.atras)
            self.izquierda_button.clicked.connect(self.izquierda)
            self.derecha_button.clicked.connect(self.derecha)
            self.detener_button.clicked.connect(self.detener)
```

Dentro de esta misma función, escribimos un ciclo for el cual leerá la metadata de las 100. La metadata contiene en nombre de la canción, el artista que la compuso y el álbum en el que salió. Estos datos son escritos en el textBrowser de la interfaz para que el usuario pueda ver las canciones disponibles y que número le corresponde a cada una. 
```py
            #leemos las 100 canciones guardadas
            for i in range (1,101):
                audiofile = eyed3.load("100 canciones/track"+ str(i) +".mp3")
                title = str(audiofile.tag.title)
                artist = str(audiofile.tag.artist)
                album = str(audiofile.tag.album)
                numi = str(i)
                tex = numi +" | "+ title +" | "+ artist +" | "+ album  
                self.textBrowser.append(tex)
  ```              
Antes de empezar a escribir las funciones de cada uno de nuestros botones primero debemos inicializar la mixer de pyGame.
```py
        #inisializamos pygame mixer para la musica
        pygame.mixer.init() 
```
Las siguientes dos funciones son las encargadas de cambiar la canción cuando uno de los sensores Barrier y/o Collicion son activados.

La funcion stream_handler1 es la encargada de verificar si el sensor de Collision se activa, en este caso primero llama el dato "Collicion" de la firebase y con la ayuda de un if verifica si el dato es un 3, si el dato es un 3 esto significa que el sensor ah sido activado, por lo que llama el dato "Cancion" de la base de datos y le resta 1 para posterior mente actualizar "Cancion" con el numero resultante, posteriormente cargamos la cancion al mixer y le damos play para empezar la reproducción. Y por ultimo obtenemos los datos de la canción actual por medio de la metadata y los mandamos al display.
```py
        #funcion si el sensor de colider es acctivado
        def stream_handler1(message):
            #mandamos a llamar el dato collicion de la firebase
            firebase = pyrebase.initialize_app(config)
            db = firebase.database()
            c = db.child("Collision").get()
            co = c.val()
        
            #verificamos que el sensor fue activado, en estecaso nos debe de dar una lectura de 3
            if co == 3:
                #llamamos el dato de cancion de firebase
                firebase = pyrebase.initialize_app(config)
                db = firebase.database()
                m = db.child("Cancion").get()
                NC = m.val()
                #le restamos uno al numero de canción actual
                NC = NC - 1
                #actualizamos la firabase con el numero de canción actualizado
                firebase = pyrebase.initialize_app(config)
                db = firebase.database()
                upload= db.child("Cancion").set(NC)
                #cargamos la canción deseada en el pygame mixer
                pygame.mixer.music.load("100 canciones/track"+ str(NC) +".mp3")
                audiofile = eyed3.load("100 canciones/track"+ str(NC) +".mp3")
                pygame.mixer.init()
                #y le damo play
                pygame.mixer.music.play()
            
                # obtenemos los datos de la cancion actual de la metadata
                title = str(audiofile.tag.title)
                artist = str(audiofile.tag.artist)
                album = str(audiofile.tag.album)
            
                #creamos una nueva imagen para el display
                image = Image.new('1', (128, 64))
                width = disp.width
                height = disp.height
                image = Image.new('1', (width, height))
                draw = ImageDraw.Draw(image)
                font = ImageFont.load_default()
                draw.rectangle((100,100,width,height), outline=100, fill=255)
                # Mandamos los datos de la cancion
                draw.text((15, 16), "Suena "+ title + "\nPor " + artist + "\nDel album " + album, font=font, fill=255)
                # Muestra Texto
                disp.image(image)
                disp.show()
                t.sleep(2)
```
La función stream_handler2 es prácticamente lo mismo que la función stream_handler1, solo que esta es la responsable de corroborar que el sensor barrier es activado, esto es llamando el dato "Barrier" y verificando si el dato obtenido es un 1, si esto es correcto sucede lo mismo que la funcion anterior solo que aquí envés de restarle 1, se le suma 1 al numero de canción actual.
```py    
        # funcion si el sensor de barrier es activado
        def stream_handler2(message):
            # llamamos el dato de barrier de la firebase
            firebase = pyrebase.initialize_app(config)
            db = firebase.database()
            b = db.child("Barrier").get()
            ba = b.val()
        
            #coroboramos que el sensor ha sido activado, en este caso es un 1
            if ba == 1:
                #llamams el dato del numero de cancion de la firebase
                firebase = pyrebase.initialize_app(config)
                db = firebase.database()
                m = db.child("Cancion").get()
                NC = m.val()
                #le sumamos 1
                NC = NC + 1
                #actualizamos el dato en la firebase
                firebase = pyrebase.initialize_app(config)
                db = firebase.database()
                upload= db.child("Cancion").set(NC)
            
                #cargamos la cancion en el mixer
                pygame.mixer.music.load("100 canciones/track"+ str(NC) +".mp3")
                audiofile = eyed3.load("100 canciones/track"+ str(NC) +".mp3")
                pygame.mixer.init()
                #y le damos play
                pygame.mixer.music.play()
            
                #obtenemos los datos de la cancion actual
                title = str(audiofile.tag.title)
                artist = str(audiofile.tag.artist)
                album = str(audiofile.tag.album)
            
                #creamos una nueva imagen para el display
                image = Image.new('1', (128, 64))
                width = disp.width
                height = disp.height
                image = Image.new('1', (width, height))
                draw = ImageDraw.Draw(image)
                font = ImageFont.load_default()
                draw.rectangle((100,100,width,height), outline=100, fill=255)
                #mandamos la cancion
                draw.text((15, 16), "Suena "+ title + "\nPor " + artist + "\nDel album " + album, font=font, fill=255)
                # Muestra Texto
                disp.image(image)
                disp.show()
                t.sleep(2)
```    
Ahora estas líneas de código son las que están checando constantemente por cambios en las variables de "Barrier" y "Collision" de la firebase, y cuando detecta un cambio en el valor se manda a su respectivo stream_handeler.
```py
        #estas son las encargadas de checar constante mente por cambios de los detos de los sensores de barrier y collision
        my_stream1 = db.child("Collision").stream(stream_handler1)
        my_stream2 = db.child("Barrier").stream(stream_handler2)
 ```  
Esta función es para el playButton, esta primero verifica que numero ha sido ingresado en la casilla de NumC de la interfaz, si el numero es mayor a 0 esta cargara la canción que le corresponda el numero y actualizara el dato "Cancion" de la firebase con el nuevo numero de canción. Pero si el numero es 0, se llamara al dato que este almacenado en "Matrix" de la base de dato este será el dato que es ingresado por el teclado matricial en el mbot, y después se actualiza el dato en la variable "Cancion" y se carga al mixer.
Posterior a esto se pone play y se obtienen los datos de la canción que este cargada en el momento y se mandan tanto al display y al lineEdit de la interfaz.
```py
        #funcion para el boton de play    
        def P(self):
            #obtenemos el numero de nuestra casilla de numero de cancion de la interfaz
            NC = int (self.NumC.text())
            #si el dato en nuestra casilla de la interfaz es mayor a cero cargamos la cancion con el numero ingresado
            if NC > 0:
                #caragamos la cancion al mixer
                pygame.mixer.music.load("100 canciones/track"+ str(NC) +".mp3")
                audiofile = eyed3.load("100 canciones/track"+ str(NC) +".mp3")
               #actualizamo el numero de cancion en la firebase
                firebase = pyrebase.initialize_app(config)
                db = firebase.database()
                upload= db.child("Cancion").set(NC)
            #si el numero de nuestra casilla de la interfas es 0 descargamos el numero que tengamos en la firebase
            else:
                #llamamos el dato canion de la firebase
                firebase = pyrebase.initialize_app(config)
                db = firebase.database()
                m= db.child("Matrix").get()
                mc= m.val()
                #acualizamos el dato en la interfaz
                self.NumC.setText(str(mc))
                #cargamos la cancion en la mixer
                pygame.mixer.music.load("100 canciones/track"+ str(mc) +".mp3")
                audiofile = eyed3.load("100 canciones/track"+ str(mc) +".mp3")
        
            #le damos play
            pygame.mixer.music.play()
        
            #obtenemos los datos de la cancion por su metadata
            title = str(audiofile.tag.title)
            artist = str(audiofile.tag.artist)
            album = str(audiofile.tag.album)
        
            #creamos una nueva imagen para el display
            image = Image.new('1', (128, 64))
            width = disp.width
            height = disp.height
            image = Image.new('1', (width, height))
            draw = ImageDraw.Draw(image)
            font = ImageFont.load_default()
            draw.rectangle((100,100,width,height), outline=100, fill=255)
            #mandamos los datos de la cancion
            draw.text((15, 16), "Suena "+ title + "\nPor " + artist + "\nDel album " + album, font=font, fill=255)
            # Muestra Texto
            disp.image(image)
            disp.show()
            t.sleep(2)
        
            #tambien mandamos las datos de la cancion a la interfaz
            self.lineEdit.setText("Suena "+ title + " por " + artist + " del album " + album)
```        
La siguiente función es para el botón de pausa, esta primero verifica si hay una canción tocando con la función del mixer `get_busy`, si esta es true se pone pause, pero si es false se pone unpause, por que se entiende que la canción ya esta en pausa
```py
        #funcion para el botón de pausa
        def Pa(self):
            #si hay una canción tocando ponemos pause
            if pygame.mixer.music.get_busy() == True:
                pygame.mixer.music.pause()
            #pero si no hay una canción tocando ponemos unpause
            else:
                pygame.mixer.music.unpause()
```    
La función "S" es la encarga de detener la canción cuando el botón de stop sea presionado
```py
        #funcion para el boton de stop
        def S(self):
            #paramos la cancion
            pygame.mixer.music.stop()
```    
Las ultimas 5 funciones (adelante, atrás, derecha, izquierda, detener) son muy parecidas ya que estas son las encargadas de actualizar el dato de la firebase "Direccion", dependiendo del boton que sea preciando se manda una "f" (forward) para avanzar, una "b" (backwards) para retroceder, una "l" (left) para ir a la izquierda, una "r" (right) para ir a la derecha, y una "s" (stop) para detenerse.
 ```py
        #funcion para el bonton de adlante del mbot
        def adelante(self):
            #actualizamos el dato direccion de la firebase con una f
            firebase = pyrebase.initialize_app(config)
            db = firebase.database()
            upload= db.child("Direction").set("f")

        #funcion para el bonton de atras del mbot
        def atras(self):
           #actualizamos el dato direccion de la firebase con una b
            firebase = pyrebase.initialize_app(config)
            db = firebase.database()
           upload= db.child("Direction").set("b")
    
        #funcion para el bonton de izquierda del mbot
        def izquierda(self):
            #actualizamos el dato direccion de la firebase con una l
            firebase = pyrebase.initialize_app(config)
            db = firebase.database()
            upload= db.child("Direction").set("l")

        #funcion para el bonton de derecha del mbot
        def derecha(self):
            #actualizamos el dato direccion de la firebase con una r
            firebase = pyrebase.initialize_app(config)
            db = firebase.database()
            upload= db.child("Direction").set("r")

        #funcion para el bonton de detener del mbot
        def detener(self):
            #actualizamos el dato direccion de la firebase con una s
            firebase = pyrebase.initialize_app(config)
            db = firebase.database()
            upload= db.child("Direction").set("s")
```
Y por ultimo este if inicializa la interfaz cuando el código es ejecutado.

```py
    if __name__ == "__main__":
        app = QtWidgets.QApplication([])
        window = Ui_MainWindow()
        window.show()
        app.exec_()
```

Para obtener el acceso directo en el raspberry para nuestro proyecto se crearon dos archivos:
El primero el cual lo llamamos Proyecto.desktop, se el acceso directo en si, en este simplemente escribimos el nombre que tendrá el acceso directo, una descripción breve, la url de la imagen para el icono, la url del donde se encuentra nuestro archivo ejecuta del cual vamos a hablar mas adelante, el tipo de archivo, el tico de codificación, si es que queremos que la terminal se abra junto a nuestro programa.
```
    [Desktop Entry]
    Name=Mp3&Mbot
    Coment=Proyecto disenio en chips
    Icon=/home/equipo/Documents/mp32/mp3_imagen/mbotmega.png
    Exec=/home/equipo/Documents/mp32/Control.sh
    Type=Application
    Encoding=UTF-8
    Terminal=false
```
El segundo archivo es el Control.sh este simplemente contiene lo que se escribirá en la terminal para que nuestro Python pueda ser ejecutado.
```
    cd "/home/equipo/Documents/mp32"
    python3 Main.py
```
y por último en una terminal del sistema debeos escribir el siguiente comando para darle la autorización necesaria al Linux para crear el acceso directo.
```
    chmod 777 Proyecto.desktop
    chmod 777 Control.sh
```