**Motivation**: The Smart Trash Bin(STB) project utilizes advanced sensors and software to identify and separate recyclable and non-recyclable waste. By using the STB, our classmates will be able to easily and efficiently dispose of their waste in an environmentally friendly manner. Additionally, the STB is designed to reduce the occurrence of fly infestations by using special lids and compartments to keep waste properly contained.

We believe that the STB project has the potential to make a significant impact on our school community and beyond. Not only will it encourage proper waste management practices, but it will also help create a cleaner and healthier environment for everyone. By successfully deploying the STB in our own classrooms, we hope to serve as an example for other schools to follow and help spread awareness about the importance of waste management.

We are confident that our hard work and dedication will pay off in the end and that the STB project will be a success. We look forward to continuing to work on the project and to see it being used in real-world scenarios. 

**Design**: We have designed a controller for two smart trash bins using a single Arduino. The green basket is designated for recyclable waste, while the grey/white basket is for non-recyclable waste. While our ultimate goal is to implement a vision-based system using a camera to automatically detect the type of trash and open the appropriate bin, for now, the user is responsible for reading the labels and depositing their waste in the correct bin. Our current system uses proximity to the bin to determine which one to open. This is achieved by using ultrasound sensors, with each bin having its own dedicated sensor. Our software includes conditions that use the distance readings from the ultrasound sensors to determine which bin to open.

To go directly to the short YouTube demo video click below

[<img width="1019" alt="image" src="https://user-images.githubusercontent.com/123342332/218293324-5c667df6-1a29-4984-a621-2c0d0e12a706.png">](https://youtu.be/9UsAyot8G78)

The video for the single trash bin demo is here 

[<img width="428" alt="image" src="https://user-images.githubusercontent.com/123342332/218293411-e832049f-8cea-481f-b788-c067e5669d60.png">](https://www.youtube.com/shorts/rRR_Xoz0pNM)

***
**Materials**: The following is a list of materials required to construct this project, including links and datasheets for parts that can be found online. 
1. **Ultrasound sensor** The ultrasound sensor in this project serves the purpose of determining the range or distance of objects. It is composed of two transducers: the transmitter (**Trig**), which generates sound pulses, and the receiver (**Echo**), which listens for the reflected sound waves. The Trig pins trigger the transmission of the ultrasound waveform from the transmitter, while the Echo pin listens for the reflected signal. The transmitter produces sound at a frequency of 40KHz and, if an obstacle or object is present in its path, the sound will bounce back to the receiver. The distance of the object can be calculated by dividing the speed of sound in air by the round-trip time of the sound waves. The trigger distance for opening and closing the trash cover can be programmed and adjusted as needed. The sensor can be purchased from [Sparkfun](https://www.sparkfun.com/products/15569), and its specifications and details can be found in the [datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf). The ultrasound sensor only requires four pins to be connected for operation. These are the **VCC** (power) pin, **Trig** (trigger) pin, **Echo** (receive) pin, and **GND** (ground) pin. The VCC pin is connected to the 5V power source on the Arduino, and the GND pin is connected to the ground pin on the Arduino. The Trig and Echo pins can be connected to any available digital pins on the Arduino.

<img width="437" alt="image" src="https://user-images.githubusercontent.com/123342332/215288546-e41082a7-1ac2-4666-a031-47813dea2ba0.png"> 

Below are the specs for the ultrasound sensor:
* Operating voltage = 5V DC
* Operating current = 15mA
* Operating frequency = 40KHz
* Min range = 2 cm/1 in
* Max range = 400 cm / 13 ft
* Angle Span = < 15°
* Resolution/Accuracy = 3 mm

**How does it actually work?**

To measure the distance to an object using the ultrasonic module, you will need to send a short 10 microsecond (uS) pulse to the trigger input. This will activate the module, which will then emit an 8-cycle burst of ultrasound at a frequency of 40 kHz. The time between the emission of the trigger signal and the reception of the echoed from the object will determine the distance.

The distance can be calculated using the following formula: distance in centimeters = time interval (in microseconds) divided by 58, or distance in inches = time interval (in microseconds) divided by 148.

Alternatively, the distance can be calculated using the high level time and the speed of sound (which is approximately 340 meters per second) using the formula: distance = (high level time) * (velocity) / 2.

It is recommended to use a measurement cycle of over 60 milliseconds to prevent interference between the trigger signal and the echo signal.
<img width="1015" alt="image" src="https://user-images.githubusercontent.com/123342332/218291733-9ff2346e-8c20-467b-a92a-f9d359a4cd5c.png">

2. **Servo Motor:The SG90 Micro-servo motor** is used in our project to control the opening and closing of the top cover based on the distance calculated from the ultrasound sensor. You can find the specifications of the servo motor in the attached [datasheet](https://www.amazon.com/Micro-Servos-Helicopter-Airplane-Controls/dp/B07MLR1498?crid=GE0AQEOIKH0G&keywords=SG90&qid=1668339645&sprefix=9g%2Bservo%2Bmotor%2Caps%2C539&sr=8-8&th=1&linkCode=sl1&tag=howto045-20&linkId=6fdd2d64320cbe9133dc62e4ee9e75d5&language=en_US&ref_=as_li_ss_tl). The connection between the servo motor and the Arduino is straightforward and requires only three wires. The brown wire is connected to the ground of the Arduino, the red wire is connected to the 5V of the Arduino, and the orange wire is the control signal that needs to be a pulse-width modulation (PWM) signal with a frequency of 50 Hertz and a duty cycle between 5% to 10%. The duty cycle determines the position of the motor shaft, with 1ms representing a -90° position, 1.5ms representing a 0° position, and 2ms representing a +90° position. This allows for a full 180° rotation of the motor shaft. <img width="1138" alt="image" src="https://user-images.githubusercontent.com/123342332/215369268-cc2d4e36-4ae1-418c-9346-ed5f888ade95.png">

3. **Trash Box Assembly** The trash box assembly flow diagram below 

<img width="906" alt="image" src="https://user-images.githubusercontent.com/123342332/218289937-9df51d2d-c0f7-4751-bda3-4380309a1de3.png">


4. **Arduino Uno** [Arduino Uno](https://store-usa.arduino.cc/products/arduino-uno-rev3?gclid=CjwKCAiAlp2fBhBPEiwA2Q10Dycw2DeWnCg22XBfi3LHlH75epSNcwp81LxzpwxYF7LP0TNLkGHWexoCgU4QAvD_BwE) or [Arduino Mega](https://store-usa.arduino.cc/products/arduino-mega-2560-rev3?gclid=CjwKCAiAlp2fBhBPEiwA2Q10D5xOt_CWKJLjFSv6C6a_r67u4jrcQTVSTgf3rVKrCBOZYbGLwuglTBoC-0kQAvD_BwE) can be used for this project but we used Arduino Uno for our dual smart trash bin project 

![image](https://user-images.githubusercontent.com/123342332/218274345-dab761c4-abb1-4e5d-92ce-3802f9aa1f66.png)


5. **Electrical Wires**- In Ethiopia, there are only two stores that specialize in selling hobby electronics. Our team was lucky enough to reside close to one of them, allowing us to easily access the necessary components for our project. At the store, we were able to find a wide variety of male-to-male (M2M), male-to-female (M2F), and female-to-female (F2F) terminated wires. This gave us the flexibility to choose the correct length of wires needed for our project, ensuring a seamless integration of all components. The availability of different wire combinations allowed us to avoid any potential issues that might have arisen from having to use wires that were too long or too short for our specific requirements. Overall, the store played a crucial role in the successful completion of our project by providing us with the essential components that we needed. 


6. **Base Platform** The wooden platform that we used in our project was designed to securely attach the two trash bins and the electronics box. The choice of using a single platform was made as we only had one Arduino to control both of the trash cans. However, for practical applications, the same type of platform can be used, but with a few modifications. The wiring for the sensors and the servo motor should be located on the bottom side of the platform, so that it can be easily removed and swapped out. Additionally, to further improve ease of use and enable the ability to swap the bins, we can also integrate a magnetic contact-based interface to connect the Arduino pins. This will make it easier to unsnap the wiring and remove the bins for emptying, and snap them back in place to connect the necessary contacts and keep them stable.

***

**Electrical wiring**

<img width="941" alt="image" src="https://user-images.githubusercontent.com/123342332/214195310-bdb3f693-d215-4289-b02c-71dafc8c1b69.png">

***

**Assembly**- Below is the diagram of the final assembly which includes both the mechanical and electrical connectivity 
![64F9EF52-8B63-4888-A2F9-11070D548A20 2](https://user-images.githubusercontent.com/123342332/218289705-c2d65a8f-4807-4031-955c-b1daeacda845.jpg)

***

**Demo/Results**

Full video is located here

[<img width="353" alt="image" src="https://user-images.githubusercontent.com/123342332/218293481-4b17756c-32a9-4950-b22f-86949e4bb5e8.png">](https://youtu.be/L-KriGNh9iw)

***

**Arduino Code**

Below is the code we wrote to control the dual trash bin and can also be used for single trash bin. 
Download the single trash bin code [here](https://abel-dawit-stunning-space-enigma-qrgvgx5wqprcq6p.github.dev)

> #include <Servo.h>
const int trigPin = 5;
const int echoPin = 6;
const int arduinoLed = 13;

Servo myservo;  // create servo object to control a servo

float duration, distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(arduinoLed, OUTPUT);
  myservo.attach(9);
  Serial.begin(9600);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distance);
  
  if(distance<20){
    digitalWrite(arduinoLed, HIGH);
    myservo.write(0);
    delay(5000);
  }
  else{
    digitalWrite(arduinoLed, LOW);
    myservo.write(180);
  }
  
  delay(100);
}
***

**Limitations** The ultrasound sensor calculates the distance to an obstacle by measuring the time it takes for the emitted sound waves to be reflected back to the receiver, or Echo channel. However, the sensor may not work effectively on certain materials that fully absorb or fully transmit the sound without reflection, such as soft materials and sponges. To overcome this limitation, we plan to integrate an IR sensor to enhance the detectability through sensor fusion with ultrasound. Additionally, the speed of sound is influenced by temperature and humidity, and for this project, we assumed a fixed value of 343m/s for the speed of sound at room temperature. In the future, we aim to add a temperature and humidity sensor to accurately measure the ambient air conditions and compensate for any errors in the distance calculation.

***

**Future plans** 

1. Integrate a Passive Infrared Sensor (PIR sensor): The PIR sensor is an electronic device that detects the presence of objects by measuring the light radiating from them. Integrating this technology can address the limitations of the ultrasonic sensor previously mentioned.

2. Enhance Base Platform Connections: The wiring harness and connections of the base platform will be improved to make it easier to remove individual trash bins. The sensors and servo motor will be placed on the bottom side of the platform for easy removal and swapping. A magnetic contact-based interface will be added to connect with the Arduino pins, enabling a snap-and-unsnap mechanism for easy removal and insertion of the bins.

3. Implement Temperature Compensation for Speed of Sound: The speed of sound in air changes with temperature and humidity. By incorporating RH and temperature sensors, a more accurate measurement of the distance from the transducer to the object can be achieved through the use of a compensated sound speed.

4. Incorporate AQI Monitoring: The platform will be equipped with air quality monitoring capabilities to provide real-time updates on air quality. This feature can be particularly useful in crowded environments, such as classrooms.
