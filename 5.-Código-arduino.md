El código de arduino lee el código de 4 push buttons y lo envía a través de UART
En primer lugar se definen los botones como input. 
```ino
  int pinBtn1 = 3; //w
  int pinBtn2 = 4; //a
  int pinBtn3 = 5; //s
  int pinBtn4 = 6; //d
```

Se empieza la transmisión serial y se activan los pull-ups de los botones
```ino
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);//Iniciamos la comunicación serial
  pinMode(pinBtn1, INPUT_PULLUP);
  pinMode(pinBtn2, INPUT_PULLUP);
  pinMode(pinBtn3, INPUT_PULLUP);
  pinMode(pinBtn4, INPUT_PULLUP);
}
```

Dentro del loop se leen las entradas de todos los botones. Si alguna de las entredas se hace 0 se envía la letra correspondiente a través de UART.
```ino
void loop() {
  // put your main code here, to run repeatedly:
  if(digitalRead(pinBtn1)==0){
    Serial.println("w");
    delay(300);
  }
  if(digitalRead(pinBtn2)==0){
    Serial.println("a");
    delay(300);
  }
  if(digitalRead(pinBtn3)==0){
    Serial.println("s");
    delay(300);
  }
  if(digitalRead(pinBtn4)==0){
    Serial.println("d");
    delay(300);
  }
}
```