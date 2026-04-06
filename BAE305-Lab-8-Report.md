# Lab 8 – Take Control: The PID Feedback Controller

**Group Members:** Bailey DiOrio, Eva Collins  
**Date Submitted:** April 6th, 2026

---

# Introduction

The goal of this laboratory experiment was to implement a feedback control system that maintains the robot at a specified distance from an object. In this lab we used the ultrasonic distance sensor as the measurement device and the robot motors as the actuators. A proportional–integral–derivative (PID) controller was implemented on the Arduino using the PID_v2 library. The objective of the controller was to keep the robot at a constant distance from a wall by automatically adjusting the motor speed.

During the lab, the PID library was added to the robot code and variables for the setpoint, measurement, and output were created. The proportional, integral, and derivative gains were tuned so that the robot could maintain a stable distance without excessive oscillation. The output of the PID controller was then used to control the speed and direction of the motors so the robot could move forward or backward depending on the measured distance. Finally, the system was tuned to improve stability and response time.

The results demonstrated how feedback control systems can be implemented using sensors, actuators, and microcontroller programming to maintain a desired process value automatically.

---

# Methods / Tests

## Equipment

- Arduino RedBoard  
- Computer with Arduino IDE  
- SparkFun Inventor’s Kit  
- Ultrasonic sensor  
- Two DC motors  
- TB6612FNG Motor Driver  
- Battery pack  
- Jumper wires  
- PID_v2 Arduino Library  

---

# Part 1 – PID Implementation

In this section, the Arduino sketch from the previous lab was modified to implement a PID controller using the ultrasonic sensor as the measurement input. The PID_v2 library was installed using the Arduino Library Manager. Variables for the setpoint, measurement, output, and the tuning constants Kp, Ki, and Kd were declared as type double.

A PID instance was created before the setup function using pointers to the measurement, output, and setpoint variables. Inside the setup function, the PID controller was initialized and set to automatic mode. In the loop function, the distance was measured using the ultrasonic sensor and the PID Compute function was called to generate an output value. The setpoint, measured distance, and output were printed to the serial monitor to verify correct operation.

The provided robot code from the previous lab was used as the starting point for this experiment.

```cpp
//*
  Serial Controlled Robot WITH Obstacle Detection
  Motors stop automatically if object is closer than 10 cm
*/

// ---------------- Motor Pins ----------------

// Right Motor (Motor A)
const int AIN1 = 13;   // Control pin 1 for the right motor (sets direction)
const int AIN2 = 12;   // Control pin 2 for the right motor (sets direction)
const int PWMA = 11;   // PWM pin controlling speed of the right motor

// Left Motor (Motor B)
const int BIN1 = 8;    // Control pin 1 for the left motor (sets direction)
const int BIN2 = 9;    // Control pin 2 for the left motor (sets direction)
const int PWMB = 10;   // PWM pin controlling speed of the left motor

// ---------------- Ultrasonic Pins ----------------
const int trigPin = 6; // Pin used to trigger the ultrasonic sensor pulse
const int echoPin = 7; // Pin used to receive the echo signal from the sensor

// ---------------- Speed Levels ----------------
const int slowSpeed   = 80;   // PWM value representing slow motor speed
const int mediumSpeed = 150;  // PWM value representing medium motor speed
const int fastSpeed   = 255;  // PWM value representing maximum motor speed

String direction;   // Variable to store direction command received from serial
String speedLevel;  // Variable to store speed level command received from serial

float duration, distance; // Variables used to store echo time and calculated distance

void setup()
{
  // Motor pins
  pinMode(AIN1, OUTPUT); // Set right motor direction pin 1 as an output
  pinMode(AIN2, OUTPUT); // Set right motor direction pin 2 as an output
  pinMode(PWMA, OUTPUT); // Set right motor PWM speed pin as an output
  pinMode(BIN1, OUTPUT); // Set left motor direction pin 1 as an output
  pinMode(BIN2, OUTPUT); // Set left motor direction pin 2 as an output
  pinMode(PWMB, OUTPUT); // Set left motor PWM speed pin as an output

  // Ultrasonic pins
  pinMode(trigPin, OUTPUT); // Set trigger pin of ultrasonic sensor as output
  pinMode(echoPin, INPUT);  // Set echo pin of ultrasonic sensor as input

  Serial.begin(9600); // Start serial communication with the computer at 9600 baud

  Serial.println("Robot Ready"); // Print startup message to serial monitor
  Serial.println("Stops automatically if object < 10 cm"); // Inform user of safety feature
}

void loop()
{
  digitalWrite(trigPin, LOW);        // Ensure trigger pin starts LOW
  delayMicroseconds(2);              // Short delay for sensor stabilization
  digitalWrite(trigPin, HIGH);       // Send ultrasonic pulse by setting trigger HIGH
  delayMicroseconds(10);             // Keep trigger HIGH for 10 microseconds
  digitalWrite(trigPin, LOW);        // Set trigger LOW to finish pulse

  duration = pulseIn(echoPin, HIGH); // Measure how long the echo pin stays HIGH
  distance = (duration*.0343)/2;     // Convert time measurement into distance in centimeters
  Serial.print("Distance: ");        // Print label for distance reading
  Serial.println(distance);          // Print calculated distance value
  delay(100);                        // Short delay before next reading

  // ----------- Safety Stop -----------
if (duration, distance > 0 && duration, distance < 10) // Check if detected distance is between 0 and 10 cm
  {
    stopMotors(); // Stop both motors immediately
    Serial.println("Obstacle detected! Motors stopped."); // Print warning message
    delay(100); // Small delay after stopping
    return;   // Skip rest of the loop and restart loop cycle
  }

  // ----------- Serial Motor Control -----------
if (Serial.available() > 0) // Check if a serial command has been received
  {
    direction = Serial.readStringUntil(' '); // Read direction command until space character
    speedLevel = Serial.readStringUntil('\n'); // Read speed command until newline character

    int motorSpeed = 0; // Variable to store final PWM motor speed value

    if (speedLevel == "s") motorSpeed = slowSpeed;   // If speed command is "s", use slow speed
    else if (speedLevel == "m") motorSpeed = mediumSpeed; // If speed command is "m", use medium speed
    else if (speedLevel == "f") motorSpeed = fastSpeed;   // If speed command is "f", use fast speed

    if (direction == "f") // If direction command is forward
    {
      rightMotor(motorSpeed); // Run right motor forward
      leftMotor(motorSpeed);  // Run left motor forward
    }
    else if (direction == "b") // If direction command is backward
    {
      rightMotor(-motorSpeed); // Run right motor backward
      leftMotor(-motorSpeed);  // Run left motor backward
    }
    else if (direction == "r") // If direction command is turn right
    {
      rightMotor(-motorSpeed); // Run right motor backward
      leftMotor(motorSpeed);   // Run left motor forward
    }
    else if (direction == "l") // If direction command is turn left
    {
      rightMotor(motorSpeed);  // Run right motor forward
      leftMotor(-motorSpeed);  // Run left motor backward
    }
  }

delay(100); // Delay before restarting loop
}

// ---------------- Motor Functions ----------------

void rightMotor(int motorSpeed) // Function controlling right motor behavior
{
  if (motorSpeed > 0) // If speed value is positive (forward motion)
  {
    digitalWrite(AIN1, HIGH); // Set motor direction forward
    digitalWrite(AIN2, LOW);  // Set motor direction forward
  }
  else if (motorSpeed < 0) // If speed value is negative (reverse motion)
  {
    digitalWrite(AIN1, LOW);  // Set motor direction reverse
    digitalWrite(AIN2, HIGH); // Set motor direction reverse
  }
  else // If speed value is zero
  {
    digitalWrite(AIN1, LOW); // Disable motor direction pins
    digitalWrite(AIN2, LOW); // Stop the motor
  }

  analogWrite(PWMA, abs(motorSpeed)); // Set motor speed using PWM (absolute value)
}

void leftMotor(int motorSpeed) // Function controlling left motor behavior
{
  if (motorSpeed > 0) // If speed value is positive (forward motion)
  {
    digitalWrite(BIN1, HIGH); // Set motor direction forward
    digitalWrite(BIN2, LOW);  // Set motor direction forward
  }
  else if (motorSpeed < 0) // If speed value is negative (reverse motion)
  {
    digitalWrite(BIN1, LOW);  // Set motor direction reverse
    digitalWrite(BIN2, HIGH); // Set motor direction reverse
  }
  else // If speed value is zero
  {
    digitalWrite(BIN1, LOW); // Disable motor direction pins
    digitalWrite(BIN2, LOW); // Stop the motor
  }

  analogWrite(PWMB, abs(motorSpeed)); // Set motor speed using PWM (absolute value)
}

void stopMotors() // Function used to immediately stop both motors
{
  rightMotor(0); // Stop the right motor
  leftMotor(0);  // Stop the left motor
}

```


---

# Part 2 – Keep Your Distance

In this section, the PID controller was implemented into the robot movement so that the robot could maintain a constant distance from an object. The PID output value was used to determine the motor speed and direction. The map() function was used to convert the PID output into motor speed values between −255 and 255.

The proportional, integral, and derivative gains were adjusted during testing until the robot could maintain the desired distance with minimal oscillation.

---

# Results

## Part 1 – PID Code Modifications

The original robot control program was modified to include the PID_v2 library and variables for the setpoint, measurement, and output. Additional variables for Kp, Ki, and Kd were declared and a PID instance was created before the setup function. The PID controller was initialized in the setup function and the Compute() function was called inside the loop after measuring the distance.

```cpp
/* 
  Serial Controlled Robot WITH Obstacle Detection
  Motors stop automatically if object is closer than 10 cm
*/

#include <PID_v2.h>   // Include the PID control library

// ---------------- PID Controls --------------

double setpoint = 15;     // Desired distance from object in cm (target value)
double measurement = 0;   // Variable to store measured distance
double output = 0;        // PID output value that will control motor speed

double Kp = 2.0;   // Proportional gain (controls response strength)
double Ki = 0.0;   // Integral gain (removes steady state error)
double Kd = 0.0;   // Derivative gain (reduces oscillation)

PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT); // Create PID controller object

// ---------------- Motor Pins ----------------

// Right Motor (Motor A)
const int AIN1 = 13; // Direction pin 1 for right motor
const int AIN2 = 12; // Direction pin 2 for right motor
const int PWMA = 11; // PWM speed pin for right motor

// Left Motor (Motor B)
const int BIN1 = 8;  // Direction pin 1 for left motor
const int BIN2 = 9;  // Direction pin 2 for left motor
const int PWMB = 10; // PWM speed pin for left motor

// ---------------- Ultrasonic Pins ----------------
const int trigPin = 6; // Trigger pin for ultrasonic sensor
const int echoPin = 7; // Echo pin for ultrasonic sensor

// ---------------- Speed Levels ----------------
const int slowSpeed   = 80;   // Slow motor speed
const int mediumSpeed = 150;  // Medium motor speed
const int fastSpeed   = 255;  // Maximum motor speed

String direction;   // Stores direction command from serial
String speedLevel;  // Stores speed command from serial

float duration, distance; // Variables for ultrasonic timing and distance

void setup()
{
  // Motor pins
  pinMode(AIN1, OUTPUT); // Set right motor control pin as output
  pinMode(AIN2, OUTPUT); // Set right motor control pin as output
  pinMode(PWMA, OUTPUT); // Set right motor speed pin as output

  pinMode(BIN1, OUTPUT); // Set left motor control pin as output
  pinMode(BIN2, OUTPUT); // Set left motor control pin as output
  pinMode(PWMB, OUTPUT); // Set left motor speed pin as output

  // Ultrasonic pins
  pinMode(trigPin, OUTPUT); // Trigger pin sends signal
  pinMode(echoPin, INPUT);  // Echo pin receives signal

  Serial.begin(9600); // Start serial communication

  myPID.SetTunings(Kp, Ki, Kd); // Set PID constants
  myPID.SetMode(AUTOMATIC);     // Enable PID controller

  Serial.println("Robot Ready"); // Print startup message
  Serial.println("Stops automatically if object < 10 cm"); // Print safety message
}

void loop()
{
  digitalWrite(trigPin, LOW); // Ensure trigger is low
  delayMicroseconds(2);       // Small delay

  digitalWrite(trigPin, HIGH); // Send ultrasonic pulse
  delayMicroseconds(10);       // Keep pulse for 10 µs
  digitalWrite(trigPin, LOW);  // Stop pulse

  duration = pulseIn(echoPin, HIGH); // Measure echo time
  distance = (duration*.0343)/2;     // Convert time to distance in cm

  Serial.print("Distance: "); // Print label
  Serial.println(distance);   // Print distance value

  delay(100); // Small delay

 // ----------- PID Compute ----------- (e)
  myPID.Compute(); // Calculate PID output

  // ----------- Print Values ----------- (f)
  Serial.print("Setpoint: "); // Print setpoint label
  Serial.print(setpoint);     // Print desired distance

  Serial.print(" | Distance: "); // Print label
  Serial.print(measurement);     // Print measured distance

  Serial.print(" | Output: "); // Print label
  Serial.println(output);     // Print PID output

  // ----------- Motor Control Using PID -----------
  int motorSpeed = constrain(abs(output), 0, fastSpeed); // Limit speed between 0 and max

  // ----------- Safety Stop -----------

if (duration, distance > 0 && duration, distance < 10) // Check if object too close
  {
    stopMotors(); // Stop both motors

    Serial.println("Obstacle detected! Motors stopped."); // Print warning

    delay(100); // Small delay

    return;   // Skip rest of loop
  }

  // ----------- Serial Motor Control -----------

if (Serial.available() > 0) // Check if command received
  {
    direction = Serial.readStringUntil(' '); // Read direction
    speedLevel = Serial.readStringUntil('\n'); // Read speed

    int motorSpeed = 0; // Local speed variable

    if (speedLevel == "s") motorSpeed = slowSpeed;   // Slow speed
    else if (speedLevel == "m") motorSpeed = mediumSpeed; // Medium speed
    else if (speedLevel == "f") motorSpeed = fastSpeed;   // Fast speed

    if (direction == "f") // Forward
    {
      rightMotor(motorSpeed); // Right motor forward
      leftMotor(motorSpeed);  // Left motor forward
    }
    else if (direction == "b") // Backward
    {
      rightMotor(-motorSpeed); // Right motor backward
      leftMotor(-motorSpeed);  // Left motor backward
    }
    else if (direction == "r") // Turn right
    {
      rightMotor(-motorSpeed); // Right backward
      leftMotor(motorSpeed);   // Left forward
    }
    else if (direction == "l") // Turn left
    {
      rightMotor(motorSpeed);  // Right forward
      leftMotor(-motorSpeed);  // Left backward
    }
  }

delay(100); // Delay before next loop
}

// ---------------- Motor Functions ----------------

void rightMotor(int motorSpeed) // Function to control right motor
{
  if (motorSpeed > 0) // Forward
  {
    digitalWrite(AIN1, HIGH);
    digitalWrite(AIN2, LOW);
  }
  else if (motorSpeed < 0) // Backward
  {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, HIGH);
  }
  else // Stop
  {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, LOW);
  }

  analogWrite(PWMA, abs(motorSpeed)); // Set speed with PWM
}

void leftMotor(int motorSpeed) // Function to control left motor
{
  if (motorSpeed > 0) // Forward
  {
    digitalWrite(BIN1, HIGH);
    digitalWrite(BIN2, LOW);
  }
  else if (motorSpeed < 0) // Backward
  {
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, HIGH);
  }
  else // Stop
  {
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, LOW);
  }

  analogWrite(PWMB, abs(motorSpeed)); // Set speed with PWM
}

void stopMotors() // Stop both motors
{
  rightMotor(0); // Stop right motor
  leftMotor(0);  // Stop left motor
}
```

---

## Part 2 – Motor Control with PID Output

The PID output value was used to control the speed and direction of the motors. The output was mapped to a range between −255 and 255 so the robot could move forward or backward depending on the measured distance. This allowed the robot to automatically maintain the desired distance from the object.

```cpp
/*

/*

  Serial Controlled Robot WITH Obstacle Detection
  Motors stop automatically if object is closer than 10 cm

*/

#include <PID_v2.h>   // Include PID control library

// ---------------- PID Controls --------------

double setpoint = 20;     // Desired distance from object (target = 20 cm)
double measurement = 0;   // Actual measured distance from ultrasonic sensor
double output = 0;        // PID output (used to control motor speed)

double Kp = 15;   // Proportional gain (controls response strength)
double Ki = 1;    // Integral gain (eliminates steady-state error)
double Kd = 0;    // Derivative gain (reduces overshoot)

PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, REVERSE); 
// Create PID object (REVERSE because output decreases as distance increases)

// ---------------- Motor Pins ----------------

// Right Motor (Motor A)
const int AIN1 = 13;   // Direction control pin 1
const int AIN2 = 12;   // Direction control pin 2
const int PWMA = 11;   // PWM speed control pin

// Left Motor (Motor B)
const int BIN1 = 8;    // Direction control pin 1
const int BIN2 = 9;    // Direction control pin 2
const int PWMB = 10;   // PWM speed control pin

// ---------------- Ultrasonic Pins ----------------

const int trigPin = 6;   // Trigger pin for ultrasonic sensor
const int echoPin = 7;   // Echo pin for ultrasonic sensor

// ---------------- Speed Levels ----------------

const int slowSpeed   = 80;   // Low motor speed
const int mediumSpeed = 150;  // Medium motor speed
const int fastSpeed   = 255;  // Maximum motor speed

String direction;     // Stores direction command from Serial
String speedLevel;    // Stores speed command from Serial

double motorSpeed;    // Final motor speed after PID

float duration, distance;  // Ultrasonic timing and calculated distance

void setup()
{
  // Motor pins set as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  // Ultrasonic pins
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  Serial.begin(9600);  // Start serial communication

  myPID.SetTunings(Kp, Ki, Kd);   // Apply PID constants
  myPID.SetMode(AUTOMATIC);       // Enable PID controller
}

void loop()
{
  // ----------- Ultrasonic Measurement -----------

  digitalWrite(trigPin, LOW);         // Clear trigger
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);        // Send 10 µs pulse
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);  // Measure echo return time

  distance = (duration * .0343) / 2;  // Convert time to distance (cm)

  delay(100);  // Small delay for stability

  measurement = distance;  // Feed distance into PID

  // ----------- PID Compute ----------- (e)

  myPID.Compute();   // Calculate PID output

  // ----------- Print Values ----------- (f)

  Serial.print("Setpoint: ");
  Serial.print(setpoint);

  Serial.print(" | Measurement: ");
  Serial.print(measurement);

  Serial.print(" | Output: ");
  Serial.println(output);

  // ----------- Motor Control Using PID -----------

  motorSpeed = output;   // Assign PID output to motor speed

  moveWithPID();         // Apply movement

  // ----------- Safety Stop -----------

  if (duration, distance > 0 && duration, distance < 10)
  {
    // stopMotors();   // (currently commented out)
    Serial.println("Obstacle detected! Motors stopped.");
    delay(100);
    return;   // Skip rest of loop if obstacle detected
  }

  // ----------- Serial Motor Control -----------

  if (Serial.available() > 0)
  {
    direction = Serial.readStringUntil(' ');   // Read direction input
    speedLevel = Serial.readStringUntil('\n'); // Read speed input

    int motorSpeed = 0;  // Local motor speed variable

    // Assign speed based on input
    if (speedLevel == "s") motorSpeed = slowSpeed;
    else if (speedLevel == "m") motorSpeed = mediumSpeed;
    else if (speedLevel == "f") motorSpeed = fastSpeed;

    // Direction control logic
    if (direction == "f")   // Forward
    {
      rightMotor(motorSpeed);
      leftMotor(motorSpeed);
    }
    else if (direction == "b")  // Backward
    {
      rightMotor(-motorSpeed);
      leftMotor(-motorSpeed);
    }
    else if (direction == "r")  // Turn right
    {
      rightMotor(-motorSpeed);
      leftMotor(motorSpeed);
    }
    else if (direction == "l")  // Turn left
    {
      rightMotor(motorSpeed);
      leftMotor(-motorSpeed);
    }
  }
  delay(100);  // Loop delay
}

// ---------------- PID Movement ------------------

void moveWithPID()
{
  // Map PID output (0–255) → motor speed range (-255 to 255)
  motorSpeed = map(output, 0, 255, -255, 255);

  // Previously intended logic (commented out):
  // if (setpoint < measurement)
  // {
  //   rightMotor(motorSpeed);
  //   leftMotor(motorSpeed);
  // }
  // else

  // Current behavior: always drive using PID output
  rightMotor(motorSpeed);
  leftMotor(motorSpeed);
}

// ---------------- Motor Functions ----------------

void rightMotor(int motorSpeed)
{
  if (motorSpeed > 0)  // Forward
  {
    digitalWrite(AIN1, HIGH);
    digitalWrite(AIN2, LOW);
  }
  else if (motorSpeed < 0)  // Reverse
  {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, HIGH);
  }
  else  // Stop
  {
    digitalWrite(AIN1, LOW);
    digitalWrite(AIN2, LOW);
  }
  analogWrite(PWMA, abs(motorSpeed));  // Set speed using PWM
}
void leftMotor(int motorSpeed)
{
  if (motorSpeed > 0)  // Forward
  {
    digitalWrite(BIN1, HIGH);
    digitalWrite(BIN2, LOW);
  }
  else if (motorSpeed < 0)  // Reverse
  {
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, HIGH);
  }
  else  // Stop
  {
    digitalWrite(BIN1, LOW);
    digitalWrite(BIN2, LOW);
  }
  analogWrite(PWMB, abs(motorSpeed));  // Set speed using PWM
}
void stopMotors()
{
  rightMotor(0);  // Stop right motor
  leftMotor(0);   // Stop left motor
}
 
```
---

## PID Tuning Values

Setpoint (cm):  
**20**

Kp:  
**15**

Ki:  
**1**

Kd:  
**0**

Notes during tuning:

```
When tuning, we came into some issues with the Sparkfun Inventor’s kit. The motors didn’t always work like they should have so it took longer than expected to find our Kp, Ki, and Kd values. Eventually we settled on the above values due to time constraints. It wasn’t perfect but it worked well enough and gave us a solid understanding of PID controls.
```
---

# Discussion

### Question 1: What effect does Kp have on the system?

The proportional gain affects how strongly the system reacts to the error between the measured distance and the setpoint. Increasing Kp makes the robot respond faster, but if it is too large the robot will oscillate around the desired distance. If Kp is too small, the robot responds slowly.

---

### Question 2: What effect does Ki have on the system?

The integral gain removes steady-state error by accumulating the error over time. This allows the robot to reach the exact setpoint distance. If Ki is too large, the system may become unstable.

---

### Question 3: What effect does Kd have on the system?

The derivative gain reduces oscillation by reacting to how quickly the error changes. This makes the system smoother and prevents overshoot. Too much derivative gain can make the system slow.

---

# Conclusion

This laboratory experiment demonstrated how a PID feedback controller can be implemented using an Arduino, an ultrasonic sensor, and motor actuators. The PID_v2 library was used to compute the control output based on the difference between the desired distance and the measured distance.

By tuning the proportional, integral, and derivative gains, the robot was able to automatically move forward or backward to maintain a constant distance from an object. The experiment showed how feedback control improves system stability and accuracy compared to manual control.

This lab reinforced concepts related to feedback control, PID tuning, sensor measurement, and actuator control, which are widely used in robotics and automation.