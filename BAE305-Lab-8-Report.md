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
// INSERT ORIGINAL ROBOT CODE HERE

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

In this section, the PID controller was implemented into the robot movement so that the robot could maintain a constant distance from an object. The PID output value was used to determine the motor speed and direction. The map() function was used to convert the PID output into motor speed values between −255 and 255.

The proportional, integral, and derivative gains were adjusted during testing until the robot could maintain the desired distance with minimal oscillation.

---

# Part 3 – Wall Follower (Optional)

In this section, the PID controller was modified so that the robot could maintain a constant distance from a wall while moving forward. The left and right motors were controlled independently so that the robot could correct its position while driving.

The ultrasonic sensor was mounted on the side of the robot and the PID output was used to change the speed of each motor. The controller was tuned while the robot was on the bench and then tested while moving to verify that it could follow the wall.

---

# Results

## Part 1 – PID Code Modifications

The original robot control program was modified to include the PID_v2 library and variables for the setpoint, measurement, and output. Additional variables for Kp, Ki, and Kd were declared and a PID instance was created before the setup function. The PID controller was initialized in the setup function and the Compute() function was called inside the loop after measuring the distance.

```cpp
// INSERT MODIFIED PID CODE HERE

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

## Part 2 – Motor Control with PID Output

The PID output value was used to control the speed and direction of the motors. The output was mapped to a range between −255 and 255 so the robot could move forward or backward depending on the measured distance. This allowed the robot to automatically maintain the desired distance from the object.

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

## Part 3 – Wall Follower Code (Optional)

The code was further modified so that the left and right motors could run at different speeds. The PID output was used to increase the speed of one motor and decrease the speed of the other so that the robot could maintain a constant distance from the wall while moving.

```cpp
// INSERT WALL FOLLOWER CODE HERE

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