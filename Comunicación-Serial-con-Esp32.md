[Comunicación Serial con Esp32](https://github.com/ferestradaa/SistemasenChip/wiki/Raspberry-y-i2C)

```ino
#include <WiFi.h>
#include <PubSubClient.h>
#include <Firebase_ESP_Client.h>
#include <addons/TokenHelper.h>
#include <Keypad.h>
```

```ino
// Replace the next variables with your SSID/Password combination
const char* ssid = "estrada";
const char* password = "ferestrada213";

#define ROW_NUM     4 // four rows
#define COLUMN_NUM  4 // four columns

int barr; 
String direc; 
int coll; 

char inputNumber[4] = {0};       // Array to store the input number
int currentIndex = 0;   
int number;         

char keys[ROW_NUM][COLUMN_NUM] = {
  {'1', '2', '3', 'A'},
  {'4', '5', '6', 'B'},
  {'7', '8', '9', 'C'},
  {'*', '0', '#', 'D'}
};
```