const int pingPin = 7;
int Red = 4;
int GRE = 2;
unsigned int duration, cm;
void setup() {
  Serial.begin(9600);
  pinMode(GRE, OUTPUT);  
  pinMode(Red, OUTPUT);  
}

void loop() {

  pinMode(pingPin, OUTPUT);          // Set pin to OUTPUT
  digitalWrite(pingPin, LOW);        // Ensure pin is low
  delayMicroseconds(2);
  digitalWrite(pingPin, HIGH);       // Start ranging
  delayMicroseconds(5);              // with 5 microsecond burst
  digitalWrite(pingPin, LOW);        // End ranging
  pinMode(pingPin, INPUT);           // Set pin to INPUT
  duration = pulseIn(pingPin, HIGH); // Read echo pulse
  cm = duration / 29 / 2;            // Convert to cm
  Serial.println(cm);                // Display result
  delay(20);		             // Short delay
  if (cm<20){
       digitalWrite(Red, HIGH);	
              delay(400);
                     digitalWrite(Red, LOW);
              delay(400);
                    digitalWrite(GRE, LOW);
}

  if (cm<10){
       digitalWrite(Red, HIGH);	
              delay(2);
                     digitalWrite(Red, LOW);
              delay(2);
                    digitalWrite(GRE, LOW);
}
    else {

   digitalWrite(Red, LOW);
  }
    if (cm<30){
       digitalWrite(GRE, HIGH);	
}
if (cm<10){
       digitalWrite(GRE, LOW);	
}
if (cm<20){
       digitalWrite(GRE, LOW);	
}
}
