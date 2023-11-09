// Include Libraries
#include "Arduino.h"
#include "DCMotor.h"
#include "SoftwareSerial.h"
#include "Adafruit_GPS.h"
#include "NewPing.h"
#include "LED.h"
#include "Servo.h"


// Pin Definitions
#define DCMOTOR_PIN_COIL1	2
#define GPSADAFUIT_PIN_RX	11
#define GPSADAFUIT_PIN_TX	10
#define HCSR04_PIN_TRIG	7
#define HCSR04_PIN_ECHO	6
#define IROBJAVOID_PIN_OUT	8
#define LEDG_PIN_VIN	3
#define LEDR_PIN_VIN	4
#define LEDY_PIN_VIN	5
#define RELAYMODULE4CH_1_PIN_IN1	9
#define RELAYMODULE4CH_1_PIN_IN2	12
#define RELAYMODULE4CH_1_PIN_IN4	14
#define RELAYMODULE4CH_1_PIN_IN3	13
#define RELAYMODULE4CH_2_PIN_IN1	15
#define RELAYMODULE4CH_2_PIN_IN2	16
#define RELAYMODULE4CH_2_PIN_IN4	20
#define RELAYMODULE4CH_2_PIN_IN3	17
#define SERVOMD_PIN_SIG	21
#define SERVOSM1_1_PIN_SIG	22
#define SERVOSM2_2_PIN_SIG	23
#define SERVOSM3_3_PIN_SIG	24



// Global variables and defines
#define GPSECHO  true
uint32_t timer = millis(); //timer to read & print out the current stats
boolean usingInterrupt = false; // off by default! this keeps track of whether we're using the interrupt
//define an array for the 4ch relay module pins
int RelayModule4ch_1Pins[] = { RELAYMODULE4CH_1_PIN_IN1, RELAYMODULE4CH_1_PIN_IN2, RELAYMODULE4CH_1_PIN_IN3, RELAYMODULE4CH_1_PIN_IN4 };
//define an array for the 4ch relay module pins
int RelayModule4ch_2Pins[] = { RELAYMODULE4CH_2_PIN_IN1, RELAYMODULE4CH_2_PIN_IN2, RELAYMODULE4CH_2_PIN_IN3, RELAYMODULE4CH_2_PIN_IN4 };
const int servoMDRestPosition   = 20;  //Starting position
const int servoMDTargetPosition = 150; //Position when event is detected
const int servoSM1_1RestPosition   = 20;  //Starting position
const int servoSM1_1TargetPosition = 150; //Position when event is detected
const int servoSM2_2RestPosition   = 20;  //Starting position
const int servoSM2_2TargetPosition = 150; //Position when event is detected
const int servoSM3_3RestPosition   = 20;  //Starting position
const int servoSM3_3TargetPosition = 150; //Position when event is detected
// object initialization
HardwareSerial& bthc05(Serial1);
DCMotor dcMotor(DCMOTOR_PIN_COIL1);
SoftwareSerial gpsSerial(GPSADAFUIT_PIN_TX,GPSADAFUIT_PIN_RX);
Adafruit_GPS gpsAdafuit(&gpsSerial);
NewPing hcsr04(HCSR04_PIN_TRIG,HCSR04_PIN_ECHO);
LED ledG(LEDG_PIN_VIN);
LED ledR(LEDR_PIN_VIN);
LED ledY(LEDY_PIN_VIN);
Servo servoMD;
Servo servoSM1_1;
Servo servoSM2_2;
Servo servoSM3_3;


// define vars for testing menu
const int timeout = 10000;       //define timeout of 10 sec
char menuOption = 0;
long time0;

// Setup the essentials for your circuit to work. It runs first every time your circuit is powered with electricity.
void setup() 
{
    // Setup Serial which is useful for debugging
    // Use the Serial Monitor to view printed messages
    Serial.begin(9600);
    while (!Serial) ; // wait for serial port to connect. Needed for native USB
    Serial.println("start");
    
    bthc05.begin(9600);
    //This example uses HC-05 Bluetooth to communicate with an Android device.
    //Download bluetooth terminal from google play store, https://play.google.com/store/apps/details?id=Qwerty.BluetoothTerminal&hl=en
    //Pair and connect to 'HC-05', the default password for connection is '1234'.
    //You should see this message from your arduino on your android device
    bthc05.println("Bluetooth On....");
    gpsAdafuit.init();
    pinMode(IROBJAVOID_PIN_OUT, INPUT);
    pinMode(RELAYMODULE4CH_1_PIN_IN1, OUTPUT);
    pinMode(RELAYMODULE4CH_1_PIN_IN2, OUTPUT);
    pinMode(RELAYMODULE4CH_1_PIN_IN3, OUTPUT);
    pinMode(RELAYMODULE4CH_1_PIN_IN4, OUTPUT);
    pinMode(RELAYMODULE4CH_2_PIN_IN1, OUTPUT);
    pinMode(RELAYMODULE4CH_2_PIN_IN2, OUTPUT);
    pinMode(RELAYMODULE4CH_2_PIN_IN3, OUTPUT);
    pinMode(RELAYMODULE4CH_2_PIN_IN4, OUTPUT);
    servoMD.attach(SERVOMD_PIN_SIG);
    servoMD.write(servoMDRestPosition);
    delay(100);
    servoMD.detach();
    servoSM1_1.attach(SERVOSM1_1_PIN_SIG);
    servoSM1_1.write(servoSM1_1RestPosition);
    delay(100);
    servoSM1_1.detach();
    servoSM2_2.attach(SERVOSM2_2_PIN_SIG);
    servoSM2_2.write(servoSM2_2RestPosition);
    delay(100);
    servoSM2_2.detach();
    servoSM3_3.attach(SERVOSM3_3_PIN_SIG);
    servoSM3_3.write(servoSM3_3RestPosition);
    delay(100);
    servoSM3_3.detach();
    menuOption = menu();
    
}

// Main logic of your circuit. It defines the interaction between the components you selected. After setup, it runs over and over again, in an eternal loop.
void loop() 
{
    
    
    if(menuOption == '1') {
    // HC - 05 Bluetooth Serial Module - Test Code
    String bthc05Str = "";
    //Receive String from bluetooth device
    if (bthc05.available())
    {
    //Read a complete line from bluetooth terminal
    bthc05Str = bthc05.readStringUntil('\n');
    // Print raw data to serial monitor
    Serial.print("BT Raw Data: ");
    Serial.println(bthc05Str);
    }
    //Send sensor data to Bluetooth device  
    bthc05.println("PUT YOUR SENSOR DATA HERE");
    }
    else if(menuOption == '2') {
    // Micro DC Motor (Geared) - 90 RPM (6-12V) - Test Code
    // The DC motor will turn on and off for 4000ms (4 sec)
    dcMotor.on(200);                        // 1. turns on
    delay(4000);                             // 2. waits 4000 milliseconds (4 sec). change the value in the brackets (4000) for a longer or shorter delay.
    dcMotor.off();                       // 3. turns off
    delay(4000);                             // 4. waits 4000 milliseconds (4 sec). change the value in the brackets (4000) for a longer or shorter delay.

    }
    else if(menuOption == '3') {
    // Adafruit Ultimate GPS Breakout - 66 channel w/10 Hz updates - Version 3 - Test Code
    if (! usingInterrupt) {
    // read data from the GPS in the 'main loop'
    char c = gpsAdafuit.read();
    // if you want to debug, this is a good time to do it!
    if (GPSECHO)
    if (c) Serial.print(c);
    }
    // if a sentence is received, we can check the checksum, parse it...
    if (gpsAdafuit.newNMEAreceived()) {
    // a tricky thing here is if we print the NMEA sentence, or data
    // we end up not listening and catching other sentences!
    // so be very wary if using OUTPUT_ALLDATA and trytng to print out data
    //Serial.println(gpsAdafuit.lastNMEA());   // this also sets the newNMEAreceived() flag to false
    if (!gpsAdafuit.parse(gpsAdafuit.lastNMEA()))   // this also sets the newNMEAreceived() flag to false
    return;  // we can fail to parse a sentence in which case we should just wait for another
    }
    // if millis() or timer wraps around, we'll just reset it
    if (timer > millis())  timer = millis();
    // approximately every 2 seconds or so, print out the current stats
    if (millis() - timer > 2000) {
    timer = millis(); // reset the timer
    Serial.print("\nTime: ");
    Serial.print(gpsAdafuit.hour, DEC); Serial.print(':');
    Serial.print(gpsAdafuit.minute, DEC); Serial.print(':');
    Serial.print(gpsAdafuit.seconds, DEC); Serial.print('.');
    Serial.println(gpsAdafuit.milliseconds);
    Serial.print("Date: ");
    Serial.print(gpsAdafuit.day, DEC); Serial.print('/');
    Serial.print(gpsAdafuit.month, DEC); Serial.print("/20");
    Serial.println(gpsAdafuit.year, DEC);
    Serial.print("Fix: "); Serial.print((int)gpsAdafuit.fix);
    Serial.print(" quality: "); Serial.println((int)gpsAdafuit.fixquality);
    if (gpsAdafuit.fix) {
    Serial.print("Location: ");
    Serial.print(gpsAdafuit.latitude, 4); Serial.print(gpsAdafuit.lat);
    Serial.print(", ");
    Serial.print(gpsAdafuit.longitude, 4); Serial.println(gpsAdafuit.lon);
    Serial.print("Location (in degrees, works with Google Maps): ");
    Serial.print(gpsAdafuit.latitudeDegrees, 4);
    Serial.print(", ");
    Serial.println(gpsAdafuit.longitudeDegrees, 4);
    Serial.print("Speed (knots): "); Serial.println(gpsAdafuit.speed);
    Serial.print("Angle: "); Serial.println(gpsAdafuit.angle);
    Serial.print("Altitude: "); Serial.println(gpsAdafuit.altitude);
    Serial.print("Satellites: "); Serial.println((int)gpsAdafuit.satellites);
    }
    }
    }
    else if(menuOption == '4') {
    // Ultrasonic Sensor - HC-SR04 - Test Code
    // Read distance measurment from UltraSonic sensor           
    int hcsr04Dist = hcsr04.ping_cm();
    delay(10);
    Serial.print(F("Distance: ")); Serial.print(hcsr04Dist); Serial.println(F("[cm]"));

    }
    else if(menuOption == '5') {
    // IR Obstacle Avoidance Sensor - Test Code
    //Read IR obstacle Sensor. irObjAvoidVar will be '1' if an Obstacle was detected
    //Use the onboard trimmer to set the distance of alert
    bool irObjAvoidVar = !digitalRead(IROBJAVOID_PIN_OUT);
    Serial.print(F("ObjAvoid: ")); Serial.println(irObjAvoidVar);

    }
    else if(menuOption == '6') {
    // LED - Basic Green 5mm - Test Code
    // The LED will turn on and fade till it is off
    for(int i=255 ; i> 0 ; i -= 5)
    {
    ledG.dim(i);                      // 1. Dim Led 
    delay(15);                               // 2. waits 5 milliseconds (0.5 sec). Change the value in the brackets (500) for a longer or shorter delay in milliseconds.
    }                                          
    ledG.off();                        // 3. turns off
    }
    else if(menuOption == '7') {
    // LED - Basic Red 5mm - Test Code
    // The LED will turn on and fade till it is off
    for(int i=255 ; i> 0 ; i -= 5)
    {
    ledR.dim(i);                      // 1. Dim Led 
    delay(15);                               // 2. waits 5 milliseconds (0.5 sec). Change the value in the brackets (500) for a longer or shorter delay in milliseconds.
    }                                          
    ledR.off();                        // 3. turns off
    }
    else if(menuOption == '8') {
    // LED - Basic Yellow 5mm - Test Code
    // The LED will turn on and fade till it is off
    for(int i=255 ; i> 0 ; i -= 5)
    {
    ledY.dim(i);                      // 1. Dim Led 
    delay(15);                               // 2. waits 5 milliseconds (0.5 sec). Change the value in the brackets (500) for a longer or shorter delay in milliseconds.
    }                                          
    ledY.off();                        // 3. turns off
    }
    else if(menuOption == '9') {
    // Relay Module 4-Ch #1 - Test Code
    //This loop will turn on and off each relay in the array for 0.5 sec
    for (int i = 0; i < 4; i++) { 
    digitalWrite(RelayModule4ch_1Pins[i],HIGH);
    delay(500);
    digitalWrite(RelayModule4ch_1Pins[i],LOW);
    delay(500);
    }
    }
    else if(menuOption == '10') {
    // Relay Module 4-Ch #2 - Test Code
    //This loop will turn on and off each relay in the array for 0.5 sec
    for (int i = 0; i < 4; i++) { 
    digitalWrite(RelayModule4ch_2Pins[i],HIGH);
    delay(500);
    digitalWrite(RelayModule4ch_2Pins[i],LOW);
    delay(500);
    }
    }
    else if(menuOption == '11') {
    // Standard Size - High Torque - Metal Gear Servo - MG995 - Test Code
    // The servo will rotate to target position and back to resting position with an interval of 500 milliseconds (0.5 seconds) 
    servoMD.attach(SERVOMD_PIN_SIG);         // 1. attach the servo to correct pin to control it.
    servoMD.write(servoMDTargetPosition);  // 2. turns servo to target position. Modify target position by modifying the 'ServoTargetPosition' definition above.
    delay(500);                              // 3. waits 500 milliseconds (0.5 sec). change the value in the brackets (500) for a longer or shorter delay in milliseconds.
    servoMD.write(servoMDRestPosition);    // 4. turns servo back to rest position. Modify initial position by modifying the 'ServoRestPosition' definition above.
    delay(500);                              // 5. waits 500 milliseconds (0.5 sec). change the value in the brackets (500) for a longer or shorter delay in milliseconds.
    servoMD.detach();                    // 6. release the servo to conserve power. When detached the servo will NOT hold it's position under stress.
    }
    else if(menuOption == '12') {
    // Servo - Generic Metal Gear (Micro Size) #1 - Test Code
    // The servo will rotate to target position and back to resting position with an interval of 500 milliseconds (0.5 seconds) 
    servoSM1_1.attach(SERVOSM1_1_PIN_SIG);         // 1. attach the servo to correct pin to control it.
    servoSM1_1.write(servoSM1_1TargetPosition);  // 2. turns servo to target position. Modify target position by modifying the 'ServoTargetPosition' definition above.
    delay(500);                              // 3. waits 500 milliseconds (0.5 sec). change the value in the brackets (500) for a longer or shorter delay in milliseconds.
    servoSM1_1.write(servoSM1_1RestPosition);    // 4. turns servo back to rest position. Modify initial position by modifying the 'ServoRestPosition' definition above.
    delay(500);                              // 5. waits 500 milliseconds (0.5 sec). change the value in the brackets (500) for a longer or shorter delay in milliseconds.
    servoSM1_1.detach();                    // 6. release the servo to conserve power. When detached the servo will NOT hold it's position under stress.
    }
    else if(menuOption == '13') {
    // Servo - Generic Metal Gear (Micro Size) #2 - Test Code
    // The servo will rotate to target position and back to resting position with an interval of 500 milliseconds (0.5 seconds) 
    servoSM2_2.attach(SERVOSM2_2_PIN_SIG);         // 1. attach the servo to correct pin to control it.
    servoSM2_2.write(servoSM2_2TargetPosition);  // 2. turns servo to target position. Modify target position by modifying the 'ServoTargetPosition' definition above.
    delay(500);                              // 3. waits 500 milliseconds (0.5 sec). change the value in the brackets (500) for a longer or shorter delay in milliseconds.
    servoSM2_2.write(servoSM2_2RestPosition);    // 4. turns servo back to rest position. Modify initial position by modifying the 'ServoRestPosition' definition above.
    delay(500);                              // 5. waits 500 milliseconds (0.5 sec). change the value in the brackets (500) for a longer or shorter delay in milliseconds.
    servoSM2_2.detach();                    // 6. release the servo to conserve power. When detached the servo will NOT hold it's position under stress.
    }
    else if(menuOption == '14') {
    // Servo - Generic Metal Gear (Micro Size) #3 - Test Code
    // The servo will rotate to target position and back to resting position with an interval of 500 milliseconds (0.5 seconds) 
    servoSM3_3.attach(SERVOSM3_3_PIN_SIG);         // 1. attach the servo to correct pin to control it.
    servoSM3_3.write(servoSM3_3TargetPosition);  // 2. turns servo to target position. Modify target position by modifying the 'ServoTargetPosition' definition above.
    delay(500);                              // 3. waits 500 milliseconds (0.5 sec). change the value in the brackets (500) for a longer or shorter delay in milliseconds.
    servoSM3_3.write(servoSM3_3RestPosition);    // 4. turns servo back to rest position. Modify initial position by modifying the 'ServoRestPosition' definition above.
    delay(500);                              // 5. waits 500 milliseconds (0.5 sec). change the value in the brackets (500) for a longer or shorter delay in milliseconds.
    servoSM3_3.detach();                    // 6. release the servo to conserve power. When detached the servo will NOT hold it's position under stress.
    }
    
    if (millis() - time0 > timeout)
    {
        menuOption = menu();
    }
    
}



// Menu function for selecting the components to be tested
// Follow serial monitor for instrcutions
char menu()
{

    Serial.println(F("\nWhich component would you like to test?"));
    Serial.println(F("(1) HC - 05 Bluetooth Serial Module"));
    Serial.println(F("(2) Micro DC Motor (Geared) - 90 RPM (6-12V)"));
    Serial.println(F("(3) Adafruit Ultimate GPS Breakout - 66 channel w/10 Hz updates - Version 3"));
    Serial.println(F("(4) Ultrasonic Sensor - HC-SR04"));
    Serial.println(F("(5) IR Obstacle Avoidance Sensor"));
    Serial.println(F("(6) LED - Basic Green 5mm"));
    Serial.println(F("(7) LED - Basic Red 5mm"));
    Serial.println(F("(8) LED - Basic Yellow 5mm"));
    Serial.println(F("(9) Relay Module 4-Ch #1"));
    Serial.println(F("(10) Relay Module 4-Ch #2"));
    Serial.println(F("(11) Standard Size - High Torque - Metal Gear Servo - MG995"));
    Serial.println(F("(12) Servo - Generic Metal Gear (Micro Size) #1"));
    Serial.println(F("(13) Servo - Generic Metal Gear (Micro Size) #2"));
    Serial.println(F("(14) Servo - Generic Metal Gear (Micro Size) #3"));
    Serial.println(F("(menu) send anything else or press on board reset button\n"));
    while (!Serial.available());

    // Read data from serial monitor if received
    while (Serial.available()) 
    {
        char c = Serial.read();
        if (isAlphaNumeric(c)) 
        {   
            
            if(c == '1') 
    			Serial.println(F("Now Testing HC - 05 Bluetooth Serial Module"));
    		else if(c == '2') 
    			Serial.println(F("Now Testing Micro DC Motor (Geared) - 90 RPM (6-12V)"));
    		else if(c == '3') 
    			Serial.println(F("Now Testing Adafruit Ultimate GPS Breakout - 66 channel w/10 Hz updates - Version 3"));
    		else if(c == '4') 
    			Serial.println(F("Now Testing Ultrasonic Sensor - HC-SR04"));
    		else if(c == '5') 
    			Serial.println(F("Now Testing IR Obstacle Avoidance Sensor"));
    		else if(c == '6') 
    			Serial.println(F("Now Testing LED - Basic Green 5mm"));
    		else if(c == '7') 
    			Serial.println(F("Now Testing LED - Basic Red 5mm"));
    		else if(c == '8') 
    			Serial.println(F("Now Testing LED - Basic Yellow 5mm"));
    		else if(c == '9') 
    			Serial.println(F("Now Testing Relay Module 4-Ch #1"));
    		else if(c == '10') 
    			Serial.println(F("Now Testing Relay Module 4-Ch #2"));
    		else if(c == '11') 
    			Serial.println(F("Now Testing Standard Size - High Torque - Metal Gear Servo - MG995"));
    		else if(c == '12') 
    			Serial.println(F("Now Testing Servo - Generic Metal Gear (Micro Size) #1"));
    		else if(c == '13') 
    			Serial.println(F("Now Testing Servo - Generic Metal Gear (Micro Size) #2"));
    		else if(c == '14') 
    			Serial.println(F("Now Testing Servo - Generic Metal Gear (Micro Size) #3"));
            else
            {
                Serial.println(F("illegal input!"));
                return 0;
            }
            time0 = millis();
            return c;
        }
    }
}

/*******************************************************

*    Circuito.io is an automatic generator of schematics and code for off
*    the shelf hardware combinations.

*    Copyright (C) 2016 Roboplan Technologies Ltd.

*    This program is free software: you can redistribute it and/or modify
*    it under the terms of the GNU General Public License as published by
*    the Free Software Foundation, either version 3 of the License, or
*    (at your option) any later version.

*    This program is distributed in the hope that it will be useful,
*    but WITHOUT ANY WARRANTY; without even the implied warranty of
*    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
*    GNU General Public License for more details.

*    You should have received a copy of the GNU General Public License
*    along with this program.  If not, see <http://www.gnu.org/licenses/>.

*    In addition, and without limitation, to the disclaimers of warranties 
*    stated above and in the GNU General Public License version 3 (or any 
*    later version), Roboplan Technologies Ltd. ("Roboplan") offers this 
*    program subject to the following warranty disclaimers and by using 
*    this program you acknowledge and agree to the following:
*    THIS PROGRAM IS PROVIDED ON AN "AS IS" AND "AS AVAILABLE" BASIS, AND 
*    WITHOUT WARRANTIES OF ANY KIND EITHER EXPRESS OR IMPLIED.  ROBOPLAN 
*    HEREBY DISCLAIMS ALL WARRANTIES, EXPRESS OR IMPLIED, INCLUDING BUT 
*    NOT LIMITED TO IMPLIED WARRANTIES OF MERCHANTABILITY, TITLE, FITNESS 
*    FOR A PARTICULAR PURPOSE, NON-INFRINGEMENT, AND THOSE ARISING BY 
*    STATUTE OR FROM A COURSE OF DEALING OR USAGE OF TRADE. 
*    YOUR RELIANCE ON, OR USE OF THIS PROGRAM IS AT YOUR SOLE RISK.
*    ROBOPLAN DOES NOT GUARANTEE THAT THE PROGRAM WILL BE FREE OF, OR NOT 
*    SUSCEPTIBLE TO, BUGS, SECURITY BREACHES, OR VIRUSES. ROBOPLAN DOES 
*    NOT WARRANT THAT YOUR USE OF THE PROGRAM, INCLUDING PURSUANT TO 
*    SCHEMATICS, INSTRUCTIONS OR RECOMMENDATIONS OF ROBOPLAN, WILL BE SAFE
