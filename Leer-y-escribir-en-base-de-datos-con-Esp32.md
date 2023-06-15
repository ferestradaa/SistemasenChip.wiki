
*** 
### Introducción 
***
En esta página se documenta la creación de la base de datos como método intermediario para leer distintos estados entre varios dispositivos. La base de datos se encarga tanto de leer como escribir información dependiendo de la disponibilidad de uso. Generalmente, una vez que se los datos del Mbot han sido transmitidos mediante el RT Y TX del ESP32, este mismo se encarga de leerlos ordenadamente y subirlos a la sección correspondiente de la base de datos en firebase. 

Para más información acerca de como crear y configurar una base de datos usando Firebase, utilice la documentación de esta [wiki](https://github.com/ferestradaa/RetoIOT/wiki/Crear-una-base-de-datos-en-Firebase)


*** 
### 1. Importar librerías

Como en casos anteriores, con el fin de lograr que el Esp32 se conecte a una red inalambrica, es necesario incluir las siguientes librerías. Nótese que se incluye _<Keypad.h>_ . Esta destinada al uso del teclado matricial de una manera más sencilla. Puede acceder a este [enlace](https://playground.arduino.cc/Code/Keypad/) para descargar el zip e incluirlo en el IDE de manera manual. 

```ino
#include <WiFi.h>
#include <PubSubClient.h>
#include <Firebase_ESP_Client.h>
#include <addons/TokenHelper.h>
#include <Keypad.h>
```
A continuación se muestra la sección de código donde se declaran variables globales que se utilizarán a lo largo del programa. Entre ellas se encuentran variables para almacenar datos de red inalámbrica, variables que se subiran a la base de datos, definición de pines para el teclado matricial, entre otras. 

```ino
// Replace the next variables with your SSID/Password combination
const char* ssid = "estrada";
const char* password = "ferestrada213";

// Insert Firebase project API Key
#define API_KEY "AIzaSyAYHUhONVse4aLsBPpbSN1URs8KxTNdNgQ"//AIzaSyAjjTHMIV0y394tayvijhU-aVVcKdkIZxU//AIzaSyAjjTHMIV0y394tayvijhU-aVVcKdkIZxU

// Insert RTDB URLefine the RTDB URL */
#define DATABASE_URL "https://pryecto1-b58cc-default-rtdb.firebaseio.com/"

//Define Firebase Data object
FirebaseData fbdo;

FirebaseAuth auth;
FirebaseConfig config;

unsigned long sendDataPrevMillis = 0;

bool signupOK = false;
int count = 0;

#define ROW_NUM     4 // four rows
#define COLUMN_NUM  4 // four columns

int barr; //variable a subir para sensor barrier
String direc; //variable a subir para direccion
int coll; //variable a subir para sensor collison

char inputNumber[4] = {0};       // arreglo para alamacenar inputs
int currentIndex = 0;   //contador de digitos
int number;         //numero a subir

char keys[ROW_NUM][COLUMN_NUM] = { //arreglo de teclas dispoinibles en el keypad
  {'1', '2', '3', 'A'},
  {'4', '5', '6', 'B'},
  {'7', '8', '9', 'C'},
  {'*', '0', '#', 'D'}
};

byte pin_rows[ROW_NUM]      = {21, 19, 18, 5}; // GIOP21, GIOP18, GIOP18, GIOP5 pines de filas
byte pin_column[COLUMN_NUM] = {12, 26, 14, 15};   // GIOP12, GIOP26, GIOP14, GIOP15 pines de columnas

Keypad keypad = Keypad( makeKeymap(keys), pin_rows, pin_column, ROW_NUM, COLUMN_NUM ); //almacenar datos para construir matriz

```
***
### 2. Setup 
Para este programa lo único que se requiere es establecer la velocidad del serial a 9600 baudios y posteriormente mandar a llamar a la función que conecta a internet al microcontrolador.  
```ino

void setup() {
  Serial.begin(9600);
  delay(10);
  setup_wifi();

}
```
***
### 3. Setup Wifi

Como ya se ha visto esta función conecta al esp32 a la red inalambrica colocada en lineas anteriores. Con el fin de verificar que la placa se ha conectado a internet exitosamente, mientras esto no suceda, el programa imprimirá "." hasta que se complete la acción. 


```ino
void setup_wifi() {
  //WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");

  config.api_key = API_KEY;

  /* Assign the RTDB URL (required) */
  config.database_url = DATABASE_URL;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    //Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  /* Assign the callback function for the long running token generation task */
  config.token_status_callback = tokenStatusCallback; //see addons/TokenHelper.h

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
}
```
***
### 4. Funciones generales

Esta primera función se encarga de leer de la base de datos el child que pertenece al string de la dirección que seguirá el Mbot. Con el fin de comprobar su conexión al momento de cargar código a la placa, se manda a imprimir a través del monitor esta lectura de la base de datos hasta que se intercambie la conexión serial con el UART2. En la sección del loop es de mucha importancia el orden en que son llamadas las funciones generales ya que de esta manera se organizan para mandarse a la base de datos o escribirse, además de que se evitan lecturas erróneas o dispersas. 

```ino
void direccion(){ //lectura de dirreccion para mbot
    if (Firebase.RTDB.getString(&fbdo, "Direction")){
      direc = fbdo.stringData(); 
      Serial.print(direc);      
    }  
}
```
```ino
void matrix (){ //funcion para leer numero de 2 digitos del teclado matricial 
  char key = keypad.getKey();

  if (key != NO_KEY) {
    // revisa si hay un digito
    if (key >= '0' && key <= '9') {
      // se almacena el digito en el arreglo
      inputNumber[currentIndex] = key;
      
      // se incrementa el contador de indice
      currentIndex++;
      
      // revisa si los 2 digitos han sido ingresados
      if (currentIndex >= 2) {
        // convierte el carcter a int
         number = atoi(inputNumber);
       
        // se reinicia el contador
        currentIndex = 0;
        memset(inputNumber, 0, sizeof(inputNumber));
      }
    }
  }

  Firebase.RTDB.setInt(&fbdo, "Cancion", number); //se sube a la base de datos el numero leido 
}

void barrier(){ //se lee del puerto serial el valor que arrojan los sensores
    barr = Serial.read(); 
    Firebase.RTDB.setInt(&fbdo, "Barrier", barr); 
}

void collision(){
    coll = Serial.read(); 
    Firebase.RTDB.setInt(&fbdo, "Collision", coll);
}
```
***
### 4. Loop
El loop se encarga de verificar si la conexión a la base de datos es correcta y posteriormente manda a llamar a las funciones de lectura y escritura en un determinado orden, esto con el fin de recibir los datos de manera adecuada. 

```ino
void loop() {
  if (Firebase.ready() && signupOK && (millis() - sendDataPrevMillis >100 || sendDataPrevMillis == 0)) { //verifica si la cominicación con la base es correcta
      sendDataPrevMillis = millis();
      direccion(); //llamado de funciones en orden correspondiente
      collision(); 
      barrier(); 
      matrix(); 
  }
}
```
***
### 5. Diseño de base datos
Se presentan las variables que se leen y escriben por parte del Mbot, esp32 y python. 

![image](https://github.com/ferestradaa/SistemasenChip/assets/101828467/2b0ec6bc-5f66-4903-a316-8a80459f5e8e)
