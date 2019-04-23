<pre>
<code>


#include <SoftwareSerial.h>
#define rxPin 11
#define txPin 10

SoftwareSerial swSerial(rxPin, txPin); // RX, TX

int human = 7;
int magnetic = 3;

int LED_RED = 13;
int BUZZER = 12;

int val_1 = 0;
int val_2 = 0;

bool PriMagnatic = false;
bool isMagnatic = false;


bool HumunExist = false;
bool BeltCheck = false;
bool HumunCheck = false;
unsigned int priviousTime;
unsigned int currentTime;
float delayTime = 7000;
float count = 0;
void setup() 
{
  delay(5000);
  pinMode(human, INPUT); 
  pinMode(magnetic, INPUT);
  Serial.begin(9600);
  pinMode(BUZZER, OUTPUT);
  pinMode(LED_RED, OUTPUT);  
  swSerial.begin(9600);
  currentTime = millis();
  priviousTime = currentTime;
}
 
void loop() 
{ 
  priviousTime = currentTime;
  currentTime = millis();
  val_1 = digitalRead(human);
  isMagnatic = digitalRead(magnetic);

  if(HumunExist == false&& val_1 == true)
  {
    HumunCheck = true;
    BeltCheck = true;
  }
  if(HumunExist == true&& val_1 == false)
  {
    HumunCheck = false;
  }

  if(BeltCheck)
  {
    count += currentTime- priviousTime;

    
       if(count > delayTime&& isMagnatic == false)
       {
        //count = 0;
        digitalWrite(BUZZER, HIGH); 
       }
       if(PriMagnatic== false&&  PriMagnatic!= isMagnatic)
       {
        count = 0;
        BeltCheck = false;
        digitalWrite(BUZZER, LOW); 
       }
  }
  Human_body();
  
  if(HumunCheck|| BeltCheck == true)
  {
    swSerial.write('1');
    MagneticAttetchCheck();
  }
  MagneticDetetchCheck();
  //delay(100);
 
}

void Human_body()
{
  
  if(val_1 == HIGH)
  { 
    digitalWrite(LED_RED, HIGH);
    HumunExist = true;    
    Serial.print("LED_RED : ");
    Serial.println(val_1);
  }
  
  else
  {
    digitalWrite(LED_RED, LOW);
    HumunExist = false;
    Serial.print("LED_RED : ");
    Serial.println(val_1); 
  }
  delay(300);
}

void MagneticAttetchCheck()
{
if(PriMagnatic== false&&  PriMagnatic!= isMagnatic)//자석이 맞다을 떄
{
  PriMagnatic = isMagnatic;
  Serial.print("자석이 맞다을 떄");
//    Serial.println(val_zero1);    
   swSerial.write('2');
   Buzzer1();
   
}

}

void MagneticDetetchCheck()
{
  if(PriMagnatic== true&&  PriMagnatic!= isMagnatic)//자석이 떨어질 떄
{
  PriMagnatic = isMagnatic;
   Serial.print("자석이 떨어질 떄");
//    Serial.println(val_zero1);    
    swSerial.write('3');
    Buzzer2();
    
}
}
void Buzzer1()
{
  digitalWrite(BUZZER, HIGH); 
  delay(300);
  digitalWrite(BUZZER, LOW); 
  delay(100);
  digitalWrite(BUZZER, HIGH); 
  delay(300);
  digitalWrite(BUZZER, LOW); 
  delay(100);
  digitalWrite(BUZZER, HIGH); 
  delay(300);
  digitalWrite(BUZZER, LOW); 
  delay(100);
}

void Buzzer2()
{
  digitalWrite(BUZZER, HIGH); 
  delay(1000);
  digitalWrite(BUZZER, LOW); 
}  
</code>
</pre>