
# The Brain: Microcontrollers
Group Members: Grace Benton and Daniel Day
February 23, 2026

## Introduction

   The purpose of this laboratory exercise was to learn how to use microcontrollers using the Arduino UNO platform and Arduino IDE. The lab focused on understanding digital outputs, analog inputs, and pulse width modulation (PWM) by building and programming circuits that control an LED using timing, a potentiometer, and a photoresistor. Through these exercises, we explored how microcontrollers convert analog signals into digital values and how PWM can simulate analog output. In this lab, we first uploaded and modified a blinking LED program. We then used a potentiometer to control LED blinking time and analyzed serial data output. Next, we replaced the potentiometer with a photoresistor to create a light-sensitive system. Finally, we implemented PWM to build an LED dimmer and observed the waveform using an oscilloscope. The measured values and observed behavior confirmed our understanding of analog-to-digital conversion and PWM signal generation.

## Methods
### Part 1 – Blinking an LED
1. After opening the linked website with more information on the Arduino program we followed the schematic on the website and a 330 Ω resistor and LED were connected in series to digital pin 13 and ground, shown in Figure 1 below.
<p align="center">
  <img src="https://raw.githubusercontent.com/GraceBenton04/BAE305_Lab4/main/IMG_7647.jpeg" width="50%">
</p>
<p align="center">Figure 1: Part 1 Circuit</p>
2. The Arduino board was connected to a computer.<br>
3. The Blink example program was pulled by going to File > Examples > Basics > Blink and then the board type was set to Arduino UNO. The correct COM port was selected after checking in the computer setting which port it was. <br>
4. The program, Code Block 1, was uploaded to the board.<br>

------------------------------------------------------------------------------------------------------------------------------------------------------
Code Block 1

```c++

/*
  Blink

  Turns an LED on for one second, then off for one second, repeatedly.

  Most Arduinos have an on-board LED you can control. On the UNO, MEGA and ZERO
  it is attached to digital pin 13, on MKR1000 on pin 6. LED_BUILTIN is set to
  the correct LED pin independent of which board is used.
  If you want to know what pin the on-board LED is connected to on your Arduino
  model, check the Technical Specs of your board at:
  https://docs.arduino.cc/hardware/

  modified 8 May 2014
  by Scott Fitzgerald
  modified 2 Sep 2016
  by Arturo Guadalupi
  modified 8 Sep 2016
  by Colby Newman

  This example code is in the public domain.

  https://docs.arduino.cc/built-in-examples/basics/Blink/
*/

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(10);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(10);                      // wait for a second
}

```
------------------------------------------------------------------------------------------------------------------------------------------------------
<br>
5. We modified the delay time in the loop to determine when the LED appeared constantly illuminated and changed the observed delay value to 10 ms. It is necessary to reupload the updated program each time the value is changed.<br>
6. When both delay values were reduced to 10 ms, the LED appeared continuously on due to persistence of vision.

### Part 2 – Controlling an LED with a Potentiometer

1. Following the new linked website the circuit from part 1 was changed to add in the potentiometer. 
2. The AnalogReadSerial example was uploaded, as show in Code Block 2. The potentiometer was wired as follows: 5V → one outer pin, GND → other outer pin, A0 → center wiper.

------------------------------------------------------------------------------------------------------------------------------------------------------
Code Block 2

```c++

/*
  AnalogReadSerial

  Reads an analog input on pin 0, prints the result to the Serial Monitor.
  Graphical representation is available using Serial Plotter (Tools > Serial Plotter menu).
  Attach the center pin of a potentiometer to pin A0, and the outside pins to +5V and ground.

  This example code is in the public domain.

  https://docs.arduino.cc/built-in-examples/basics/AnalogReadSerial/
*/

// the setup routine runs once when you press reset:
void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability
}



```
------------------------------------------------------------------------------------------------------------------------------------------------------
<br>
3. The Serial Monitor was opened at a 9600 baud rate to observe analog readings 0–1023.<br>
4. We modified the code, to that shown in Code Block 4, so the LED blinking delay was controlled by the potentiometer value.<br>
5. As the potentiometer was turned, the delay increased or decreased, which also changed how frequently values printed to the Serial Monitor. Increasing the delay slowed the refresh rate, as shown in Figure 2 below. <br>
<p align="center">
  <img src="https://raw.githubusercontent.com/GraceBenton04/BAE305_Lab4/main/IMG_7777.jpeg" width="50%">
</p>
<p align="center">Figure 2: Part 2 Circuit</p>

### Part 3 – Controlling an LED with a Photoresistor

1. In the Circuit the potentiometer was replaced with a photoresistor in series with a 10 kΩ resistor forming a voltage divider. The wiring was as follows:5V → photoresistor, A0 → junction between photoresistor and resistor, Resistor → ground, As Shown in Figure 3.
<p align="center">
  <img src="https://raw.githubusercontent.com/GraceBenton04/BAE305_Lab4/main/IMG_7655.jpeg" width="50%">
</p>
<p align="center">Figure 3: Part 3 Circuit</p>
2. The Photoresistor was tested, while running Code Block 4, by covering it with our finger and sleeve for no light and holding our phone flashlight up for a bright light.
3. We modified the code, to the program in Code Block 5, to turn the LED on only when light intensity was low. This created a basic night-light system.

### Part 4 – LED Dimmer Using PWM

1. First, we readjusted the circuit, so the LED was moved to a PWM-capable pin, pin 9). The potentiometer circuit from Part 2 was reused.
2. The analog value was mapped to PWM range 0–255 and 0-1023
3. The oscilloscope was connected to the LED pin to observe the PWM waveform by placing the ground led on the short leg of the LED and the other lead onto the long leg of the LED, as shown in Figure 4.
<p align="center">
  <img src="https://raw.githubusercontent.com/GraceBenton04/BAE305_Lab4/main/IMG_7666.jpeg" width="50%">
</p>
<p align="center">Figure 4: Part 4 Circuit and Oscope</p>

## Results

### Part 1
 
In Part 1 the LED blinked, but the LED stopped visibly blinking at a delay of 10 ms. Below this value, the human eye could no longer detect individual flashes. The program below is modified from that which is shown in Code Block 1, the only modification being the length of time in the delay function. This code will blink the Led by turning it on for 10 ms and off for 10 ms. The major parts to this program are the Setup and Loop. The setup portion is where functions are initialized. The loop is where the code for the blinking is nested, and because it is in a loop it will run over and over without stopping.

------------------------------------------------------------------------------------------------------------------------------------------------------
Code Block 3

```c++

/*
  Blink

  Turns an LED on for one second, then off for one second, repeatedly.

  Most Arduinos have an on-board LED you can control. On the UNO, MEGA and ZERO
  it is attached to digital pin 13, on MKR1000 on pin 6. LED_BUILTIN is set to
  the correct LED pin independent of which board is used.
  If you want to know what pin the on-board LED is connected to on your Arduino
  model, check the Technical Specs of your board at:
  https://docs.arduino.cc/hardware/

  modified 8 May 2014
  by Scott Fitzgerald
  modified 2 Sep 2016
  by Arturo Guadalupi
  modified 8 Sep 2016
  by Colby Newman
  modified 11 Feb 2026
  by Daniel Day & Grace Benton


  https://docs.arduino.cc/built-in-examples/basics/Blink/
*/

// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(10);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(10);                      // wait for a second
}

```
------------------------------------------------------------------------------------------------------------------------------------------------------


### Part 2

In Part 2 the potentiometer produced analog readings between 0 and 1023. Increasing the potentiometer resistance increased LED delay time. As the LED delay time increased the total time it took to run the loop increased. The Serial Monitor printed one value per loop iteration; increasing the delay slowed the print frequency. Code Block 4 is the modified code used to make the LED blink according to the reading from the potentiometer. The change necessary to implement the reading is declaring sensorValue and

------------------------------------------------------------------------------------------------------------------------------------------------------
Code Block 4

```c++

void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {

   // read the input on analog pin 0:
  int sensorValue = analogRead(A0);

  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
   delay(sensorValue);                      // wait for a second
    digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
    delay(sensorValue); 
}

```
------------------------------------------------------------------------------------------------------------------------------------------------------
<br>


### Part 3

In Part 3 the minimum detected value, with light, was 9 while the maximum detected value, with no light, was 738. The LED turned on when brightness decreased below the threshold. The threshold being the logic statement in the if path of the if else statement. There was a very slight delay due to loop execution time and ADC sampling. Code Block 5 is the code we modified to be able to use the circuit as a night light. The difference from Code Block 4 is that there is an if else statement inside the loop that is always asking if the room is dark. When the brightness changes it will turn the LED on or off.

------------------------------------------------------------------------------------------------------------------------------------------------------
Code Block 5

```c++

void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {

    // read the input on analog pin 0:
   int sensorValue = analogRead(A0);

   if(sensorValue > 200) {
    digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
     }                    // wait for a second
   else{
    digitalWrite(LED_BUILTIN, LOW);}
}

```
------------------------------------------------------------------------------------------------------------------------------------------------------
<br>


### Part 4

In Part 4, the oscilloscope displayed a square wave PWM signal. As potentiometer position increased so did the Duty cycle, pulse width, and the LED brightness. When the potentiometer knob was turned fully left and light was off, the oscilloscope showed a flat line, 0% duty cycle. As the knob turned right, the pulse width increased. The step length of the waveform increased, increasing LED brightness. Code Block 6 shows the code we used to map the value and adjust the brightness using Pulse Width Modulation.

------------------------------------------------------------------------------------------------------------------------------------------------------
Code Block 6

```c++

void setup() {
  // initialize serial communication at 9600 bits per second:
  Serial.begin(9600);
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(6, OUTPUT);
  
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  int mappedValue = map(sensorValue, 0, 1023, 0, 255);
  analogWrite(6, mappedValue) ;
   // print out the value you read:
  Serial.println(sensorValue);
  delay(1);  // delay in between reads for stability
  }

```
------------------------------------------------------------------------------------------------------------------------------------------------------
<br>

## Discussion

### Part 1

In Part 1 when the delay was reduced to 10 ms, as shown in Code Block 3, the LED appeared continuously illuminated. This is due to persistence of vision, where the human eye cannot distinguish rapid changes in light intensity. This phenomenon plays an important role in television screens and movies, where rapidly changing frames appear as continuous motion. Industry is chasing ever faster framerates for this reason. Consumers prefer the smoothest experience, especially in gaming where there is a lot of rapid movement.

### Part 2

In part 2 an analog signal varies continuously over time and can take any value within a range. Examples an analog signal include temperature, sound waves, and light intensity. A digital signal has only two discrete states: HIGH (1) and LOW (0) or on and off. As the potentiometer increased the delay, the loop execution time increased, slowing the Serial Monitor refresh rate significantly, because values print only once per loop cycle. 

### Part 3

In part 3 the LED did not turn on or off perfectly instantaneously. A small delay occurred due to program loop timing and ADC conversion speed. The system responds based on how quickly the loop executes and checks the light condition. Although, this loop was functioning faster than we could detect with our eyes. So, it appeared to immediately change when the potentiometer was put into light or darkness. The minimum detected value, with light, was 9 while the maximum detected value, with no light, was 738. This suggests that in even in darkness there was still some light getting through since the maximum value is 1023.


### Part 4

In part 4 the oscilloscope showed that PWM does not change voltage amplitude; instead, it changes duty cycle. As the knob turned right, the on time of the signal increased, increasing average voltage and perceived LED brightness. When fully left, duty cycle approached 0%, producing a flat line. These results demonstrate that PWM simulates analog output by varying duty cycle rather than voltage magnitude.

## Conclusion

   This laboratory exercise successfully introduced the fundamentals of microcontrollers using the Arduino platform. Through constructing and modifying circuits, we gained experience with digital outputs, analog inputs, serial communication, and PWM control. The measured analog values and observed PWM waveforms confirmed how microcontrollers interpret sensor inputs and generate controlled outputs. The lab demonstrated the practical relationship between code and physical systems. Understanding how loop timing affects output behavior and how PWM produces variable brightness is essential for real-world embedded system design. This lab provided foundational knowledge that will support more advanced microcontroller and automation applications in engineering systems.