# Day 1 - How Feedback Stabilizes a Drone

## What I Learned

A drone constantly measures its orientation using sensors such as the gyroscope and accelerometer.

The flight controller compares the desired orientation with the current orientation.

The difference between them is called the error.

The controller continuously adjusts motor speeds to reduce this error.

This process is called feedback control.

---

## Simple Example

If a drone tilts to the right:

1. The IMU detects the tilt.
2. The flight controller calculates the error.
3. The controller increases thrust on one side and decreases thrust on the other.
4. The drone returns to level position.

---

## Understanding the Feedback Loop

Desired Angle

↓

Compare with Actual Angle

↓

Calculate Error

↓

Controller Action

↓

Motor Speed Change

↓

Drone Movement

↓

Sensors Measure New Angle

↓

Repeat

---

## Drone Connection

Without feedback:
- Drone becomes unstable
- Cannot self-correct
- Crashes easily

With feedback:
- Drone stays balanced
- Disturbances are corrected automatically
- Stable flight becomes possible

---

## My Key Takeaway

Feedback is the foundation of drone stabilization because it continuously measures errors and corrects them in real time.

---

## Questions I Still Have

1. How does PID use feedback?
2. How fast does a drone perform corrections?
3. What sensors are involved in stabilization?

---

## My Understanding

I understood that a drone cannot know it is tilting unless sensors provide feedback.

The flight controller continuously compares the desired orientation with the actual orientation and makes corrections through motor speed adjustments.

Without feedback, the drone would not be able to stabilize itself after disturbances such as wind or sudden movements.
