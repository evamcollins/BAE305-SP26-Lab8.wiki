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

---

## PID Code

```cpp
// INSERT CODE WITH PID LIBRARY HERE

// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
```

---

# Part 2 – Keep Your Distance

In this section, the output of the PID controller was used to control the robot motors so that the robot could maintain a constant distance from an object. A function was written to move the robot forward or backward depending on the difference between the measured distance and the setpoint.

The PID output ranged from 0 to 255, so the map() function was used to convert the output into motor speed values between −255 and 255. If the robot was too close to the object, the motors moved backward, and if the robot was too far away, the motors moved forward. The tuning parameters Kp, Ki, and Kd were adjusted until the robot could maintain the desired distance with minimal oscillation.

---

## Modified Code with Motor Control

```cpp
// INSERT FINAL PID MOTOR CONTROL CODE

// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
```

---

## PID Tuning Values

Setpoint (cm):  
**__________**

Kp:  
**__________**

Ki:  
**__________**

Kd:  
**__________**

Notes during tuning:

```
____________________________________
____________________________________
____________________________________
____________________________________
```

---

# Part 3 – Wall Follower (Optional)

In this section, the PID controller was modified so that the robot could maintain a constant distance from a wall while moving forward. Instead of running both motors at the same speed, the left and right motors were controlled independently. The PID output was used to increase the speed of one motor and decrease the speed of the other motor so that the robot would correct its position relative to the wall.

The ultrasonic sensor was mounted on the side of the robot so that it could measure the distance to the wall. The PID gains were tuned while the robot was on the bench, and then the robot was tested while moving to verify that it could follow the wall while maintaining a constant distance.

---

## Wall Follower Code

```cpp
// INSERT WALL FOLLOWER CODE HERE (IF USED)

// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
// ______________________________________________
```

---

# Results

## PID Controller Testing

The PID controller was tested by placing an object in front of the robot and adjusting the setpoint distance. The robot moved forward or backward automatically to maintain the desired distance. Different values of Kp, Ki, and Kd were tested to improve stability.

When the proportional gain was too high, the robot oscillated around the setpoint. When the gain was too low, the robot responded slowly. Adding integral and derivative terms helped reduce steady-state error and overshoot.

Final tuning values:

Setpoint = **__________**

Kp = **__________**

Ki = **__________**

Kd = **__________**

The final controller was able to maintain the desired distance with minimal oscillation.

---

# Discussion

### Question 1: What effect does Kp have on the system?

The proportional gain affects how strongly the system reacts to the error between the measured distance and the setpoint. Increasing Kp makes the robot respond faster, but if it is too large the robot will oscillate around the desired distance. If Kp is too small, the robot responds slowly and may not reach the setpoint.

---

### Question 2: What effect does Ki have on the system?

The integral gain helps remove steady-state error by accumulating the error over time. This allows the robot to reach the exact setpoint distance. However, if Ki is too large, the system can become unstable and overshoot the setpoint.

---

### Question 3: What effect does Kd have on the system?

The derivative gain reduces oscillation by reacting to how fast the error is changing. This helps damp the motion of the robot and makes the response smoother. Too much derivative gain can make the system slow or noisy.

---

# Conclusion

This laboratory experiment demonstrated how a PID feedback controller can be implemented using an Arduino, an ultrasonic sensor, and motor actuators. The PID_v2 library was used to compute the control output based on the difference between the desired distance and the measured distance.

By tuning the proportional, integral, and derivative gains, the robot was able to automatically move forward or backward to maintain a constant distance from an object. The experiment showed how feedback control improves system stability and accuracy compared to manual control.

This lab reinforced important concepts related to feedback control, PID tuning, sensor measurement, and actuator control. These concepts are widely used in engineering applications such as robotics, automation, and vehicle control systems.