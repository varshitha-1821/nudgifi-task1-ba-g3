# Does the Gyroscope Help?

**NudgiFi Next Builders | Task 1 | Behaviour AI, Group 3**

## About the project

Smartphones have motion sensors that record how the phone moves. This project uses that data to teach a computer to recognise what a person is doing: **walking, sitting or standing**.

It uses two sensors:

- **Accelerometer:** measures acceleration, including gravity, so it captures movement and the phone's tilt.
- **Gyroscope:** measures how fast the phone is rotating.

## The question

**Does adding the gyroscope improve activity recognition compared with using the accelerometer alone?**

This matters because using fewer sensors saves battery. The gyroscope is worth using only if it gives a useful improvement.

## Dataset

We use the public **MotionSense** dataset: 24 people, an iPhone in the front trouser pocket, 50 readings per second. We use only the walking, sitting and standing recordings.

## What we do

1. **Explore:** record the three activities on our own phones and plot both sensors.
2. **Prepare:** load the MotionSense data and calculate total acceleration (gravity + user acceleration).
3. **Make windows:** cut the data into 3-second windows (150 readings), starting a new one every 1.5 seconds.
4. **Extract features:** for each window, calculate the average, standard deviation, minimum, maximum and range of each axis, plus the average and standard deviation of each sensor's overall size.
5. **Train:** train a random forest (100 trees) and compare it with a decision tree.
6. **Test fairly:** keep 6 of the 24 people out of training and test only on them. We also show why mixing rows at random gives a misleadingly high score.
7. **Compare:** Model A (accelerometer only) against Model B (accelerometer + gyroscope), using the same windows and test people.
8. **Try it on ourselves:** run both models on our phone recordings and explain the mistakes.



## Privacy

Personal phone recordings are shared only within the group, are never uploaded to this repository, and are deleted after the review.
