Welcome to the batchingplant-app-control wiki!

this is the program arduino to running in the php

char c;
char k;
char m;
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
  pinMode(3, OUTPUT);
  pinMode(4, OUTPUT);
  pinMode(5, OUTPUT);
}

void loop() {
  // Program c:
  if(Serial.available()>0){
    c = Serial.read();
    Serial.println(c);
  }else{
    delay(100);
  }
  if(c=='a'){
    Serial.println("on");
    digitalWrite(3,HIGH);
  }
  if(c=='b'){
    Serial.println("off");
    digitalWrite(3,LOW);
  }
  c='\0';
  // Program k:
  if(Serial.available()>0){
    k = Serial.read();
    Serial.println(k);
  }else{
    delay(100);
  }
  if(k=='c'){
    Serial.println("on");
    digitalWrite(4,HIGH);
  }
  if(k=='d'){
    Serial.println("off");
    digitalWrite(4,LOW);
  }
  k='\0';
  // Program m:
  if(Serial.available()>0){
    m = Serial.read();
    Serial.println(m);
  }else{
    delay(100);
  }
  if(m=='e'){
    Serial.println("on");
    digitalWrite(5,HIGH);
  }
  if(m=='f'){
    Serial.println("off");
    digitalWrite(5,LOW);
  }
  m='\0';
}
