## Objetivo 
chimp.zip
La actividad consiste en Realizar un programa en python, para que en su raspberry pueda jugar en una animación de 800x600 pixeles, donde el objeto a animar se desplaza a lo largo y ancho de la pantalla de juego. Deberá cambiar el objeto de animación, es decir, no usar la imagen chimp y sustituirla por otra de 54x79 pixeles. Además debe cambiar los efectos sonoros del juego. Deberá agregar un icono en el escritorio para su acceso usando un script.

## Introducción 
Durante la clase de sistemas en chips nos tocó realizar una actividad la cual en el desarrollo de un video juego para mostrar las alternativas que existen en cuanto al desarrollo de una GUI intuitiva. Esto lo haremos mediante un código base proporcionado por el profesor donde realizaremos una serie de modificaciones a este. Una vez hecho esto se cargará dentro de la tarjeta raspberry para probar su funcionamiento.

## Desarrollo 
Lo primero es analizar las modificaciones que se nos pide, hagamos dentro del código original. Donde no solo se busca ampliar el tipo de movimiento que uno de los personajes tendrá, sino que también, cambiar los elementos las dimensiones, así como añadir nuevos sonidos tanto dentro de las mecánicas, como sonidos de fondo para el juego. Una vez hecho esto realizamos los cambios dentro del código fuente de Python para que se cumplan las condiciones que ya establecimos anteriormente.
 
A continuación se muestra la primera sección de código en donde se importan las librerías a utilizar. Particularmente para este caso, destaca el uso de la librería Pygame. 

```py 

import os, pygame
from pygame.locals import *
#from pygame.compat import geterror

from pygame import mixer

pygame.mixer.init()
if not pygame.font: print ('Warning, fonts disabled')
if not pygame.mixer: print ('Warning, sound disabled')

main_dir = os.path.split(os.path.abspath(__file__))[0]
data_dir = os.path.join(main_dir, 'C:/Users/ferna/python/chimp')
```

Posteriormente, se crea una función especial para validar la carga de una imagen o color a un objeto

```py 
#functions to create our resources

def load_image(name, colorkey=None):
    fullname = os.path.join(data_dir, name)
    try:
        image = pygame.image.load(fullname)
    except pygame.error:
        print ('Cannot load image:', fullname)
        raise SystemExit(str(geterror()))
    image = image.convert()
    
    if colorkey is not None:
        if colorkey == -1:
            colorkey = image.get_at((0,0))
        image.set_colorkey(colorkey, RLEACCEL)
    return image, image.get_rect()
```
Se crea la clase Fist, la cual se encarga de la mecanica de la imagen del jugador

```py
#classes for our game objects
class Fist(pygame.sprite.Sprite):
    """moves a clenched fist on the screen, following the mouse"""
    def __init__(self):
        pygame.sprite.Sprite.__init__(self) #call Sprite initializer
        self.image, self.rect = load_image('shooter2.png', 0)
        self.punching = 0

    def update(self):
        "move the fist based on the mouse position"
        pos = pygame.mouse.get_pos()
        self.rect.midtop = pos
        if self.punching:
            self.rect.move_ip(1, 1)

    def punch(self, target):
        "returns true if the fist collides with the target"
        if not self.punching:
            self.punching = 1
            hitbox = self.rect.inflate(-5, -5)
            return hitbox.colliderect(target.rect)

    def unpunch(self):
        "called to pull the fist back"
        self.punching = 0
```
Además, se crea la clase chimp, haciendo referencia al programa de ejemplo. En este caso ha sido sustituido para tomar una forma propia. Se ha agregado una nueva imagen, sonido al disparar y lo más importante es que ahora el objeto se mueve al rededor de toda la pantalla. Incluso se establecieron unos limites dentro del _bottom_ de forma que pareciera que no se acerca demasiado al jugador dentro de la imagen de fondo. 

```py
class Chimp(pygame.sprite.Sprite):
    """moves a monkey critter across the screen. it can spin the
       monkey when it is punched."""
    def __init__(self):
        pygame.sprite.Sprite.__init__(self) #call Sprite intializer
        self.image, self.rect = load_image('zombie.png', 0)
        screen = pygame.display.get_surface()
        self.area = screen.get_rect()
        self.rect.topleft = 10, 10
        self.move = 11
        self.y = 9
        self.dizzy = 0

    def update(self):
        "walk or spin, depending on the monkeys state"
        if self.dizzy:
            self._spin()
        else:
            self._walk()
            

    def _walk(self):
        "move the monkey across the screen, and turn at the ends"

        newpos = self.rect.move((self.move, self.y))
        if self.rect.left < self.area.left or \
            self.rect.right > self.area.right:
            self.move = -self.move
            newpos = self.rect.move((self.move, self.y))
            self.image = pygame.transform.flip(self.image, 1, 0)
        self.rect = newpos

        if self.rect.top < self.area.top or \
            self.rect.bottom +100 > self.area.bottom -100:
            self.y = -self.y
            newpos = self.rect.move((self.move, self.y))
            self.image = pygame.transform.flip(self.image, 1, 0)
        self.rect = newpos        
        

    def _spin(self):
        "spin the monkey image"
        center = self.rect.center
        self.dizzy = self.dizzy + 12
        if self.dizzy >= 360:
            self.dizzy = 0
            self.image = self.original
        else:
            rotate = pygame.transform.rotate
            self.image = rotate(self.original, self.dizzy)
        self.rect = self.image.get_rect(center=center)

    def punched(self):
        "this will cause the monkey to start spinning"
        if not self.dizzy:
            self.dizzy = 1
            self.original = self.image

```
Finalmente, se encuentra un menú principal que manda a llamar todo lo que se necesita, posteriormente ejecuta un loop hasta que la función regrese. 
```py

def main():
    """this function is called when the program starts.
       it initializes everything it needs, then runs in
       a loop until the function returns."""
#Initialize Everything
    pygame.init()
    width = 800
    heigh = 600
    screen = pygame.display.set_mode((width, heigh))
    pygame.display.set_caption('My Call of Duty')
    pygame.mouse.set_visible(0)

#Create The Backgound+
    imageBackgdround = pygame.image.load('map.png')
    background = pygame.transform.scale(imageBackgdround,(width,heigh))
    #background = background.convert(imageBackgdround)
    #background.fill((imageBackgdround))

#Put Text On The Background, Centered
    if pygame.font:
        font = pygame.font.Font(None, 36)
        text = font.render("Shoot the zombie!", 1, (10, 10, 10))
        textpos = text.get_rect(centerx=background.get_width()/2)
        background.blit(text, textpos)

#Display The Background
    screen.blit(background, (0, 0))
    pygame.display.flip()

#Prepare Game Objects
    clock = pygame.time.Clock()
    whiff_sound = pygame.mixer.Sound('whiff.wav')
    punch_sound = pygame.mixer.Sound('shoot2.mp3')
    shot_sound = pygame.mixer.Sound('death.mp3')
    # whiff_sound = pygame.mixer.music.play((r'C:\Users\L03038590\Documents\TE2003\mod4_linux_embebido\whiff.wav'))
    # punch_sound = pygame.mixer.music.play((r'C:\Users\L03038590\Documents\TE2003\mod4_linux_embebido\punch.wav'))
    chimp = Chimp()
    fist = Fist()
    allsprites = pygame.sprite.RenderPlain((fist, chimp))


#Main Loop
    going = True
    while going:
        clock.tick(60)

        #Handle Input Events
        for event in pygame.event.get():
            if event.type == QUIT:
                going = False
            elif event.type == KEYDOWN and event.key == K_ESCAPE:
                going = False
            elif event.type == MOUSEBUTTONDOWN:
                punch_sound.play()
                if fist.punch(chimp):
                    shot_sound.play() #punch
                    chimp.punched()
                else:
                    whiff_sound.play() #miss
            elif event.type == MOUSEBUTTONUP:
                fist.unpunch()

        allsprites.update()

        #Draw Everything
        screen.blit(background, (0, 0))
        allsprites.draw(screen)
        pygame.display.flip()

    pygame.quit()

#Game Over
#this calls the 'main' function when this script is executed
if __name__ == '__main__':
    main()

```
## Resultados 

A continuación se muestra la galeria de imagenes del juego: 

![image](https://github.com/ferestradaa/SistemasenChip/assets/101828467/d8c7758c-21fb-43be-8ef2-4a391c8a60f0)
![image](https://github.com/ferestradaa/SistemasenChip/assets/101828467/bab126b3-395d-4c2e-82cf-e1eaf9dffd1f)


## Conclusiones
Como resultado se ha obtenido un juego con mecánicas y gráficos diferentes al que inicialmente se propuso por el profesor. Se ha modificado completamente el entorno gráfico y parcialmente el de jugabilidad. Ahora que el objeto objetivo del juego se muevo por toda la pantalla, es posible modificar sus parámetros de forma en que la dificultad también vaya variando conforme sea deseado. 
Esta fue una practica importante para introducirnos a la librería de Pygame y así poder recurrir a ella en el futuro. Con ella nos dimos cuenta que no siempre es necesario programar movimientos de juego mecánicamente, sino que ya existen herramientas que facilitan la creación de este tipo de entornos. 