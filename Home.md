//Jautājumi un komentāri: karlis.berkolds@gmail.com
#include <Servo.h> //Pievieno servo bibliotēku
//Izveido servomotora objektus katram servo motoram
Servo servoLeft;
Servo servoMid;
Servo servoRight;
#define MidServoPin 6//6
#define LeftServoPin 5//5
#define RightServoPin 9//9
#define Led1Pin 12
#define Led2Pin 11
#define buttonPin A1//A1
#define irLedPin A0

#define senPin A5


void setup ()
{
  //Pasaka, kur pievienoti servo motori
  servoLeft.attach(LeftServoPin);
  servoRight.attach(RightServoPin);
  servoMid.attach(MidServoPin);

  //Uzstāda servo motoru sākotnējo stāvokli
  servoLeft.write(90);
  servoRight.write(90);
  servoMid.write(90);

  //Pasaka, kur pievienotas diodes un izveido makro definīcijas
  pinMode(Led1Pin, OUTPUT);
#define led1ON digitalWrite(Led1Pin,HIGH)
#define led1OFF digitalWrite(Led1Pin,LOW)

  pinMode(Led2Pin, OUTPUT);
#define led2ON digitalWrite(Led2Pin,HIGH)
#define led2OFF digitalWrite(Led2Pin,LOW)

 pinMode(irLedPin, OUTPUT);
#define irLedON digitalWrite(irLedPin,HIGH)
#define irLedOFF digitalWrite(irLedPin,LOW)

pinMode (buttonPin,INPUT);
digitalWrite (buttonPin,HIGH);
#define button !digitalRead(buttonPin)

pinMode(senPin,INPUT);
#define sen analogRead(senPin)
Serial.begin(9600);
}
void Forward() { //Funkcija kustībai uz priekšu
  //Pagroza vidējo kāju
  servoMid.write(101); //Norāda servo pagriešanās leņķi
  delay(75); //Dod laiku, lai motors var pagriezties
  //Pagroza sānu kājas
  servoLeft.write(110);
  servoRight.write(110);
  delay(200);
  //Atkārto, bet uz pretējo pusi
  servoMid.write(79);
  delay(75);

  servoLeft.write(70);
  servoRight.write(70);
  delay(200);

}
void Left() {//Funkcija kustībai griezties

  servoMid.write(101);
  delay(75);

  servoLeft.write(70);
  servoRight.write(110);
  delay(200);

  servoMid.write(79);
  delay(75);

  servoLeft.write(110);
  servoRight.write(70);
  delay(200);

}


void loop ()
{




  
led1ON;
led2ON;
irLedON;
Serial.println(sen);
delay(100);
led1OFF;
led2OFF;

delay(100);  

if(button){
 while(button){}
 while(!button){
  irLedOFF;
  Forward();
  }

  
while(button){}   
  }

}