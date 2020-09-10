# Covid Safe Employee Screening

A machine learning based algorithm face detector and user's image and RFID card log.

**Status : WIP**

The idea behind this project is so filter an employee is at a work place to make sure they are wearing face mask at workplace and they did not have a sign of fever by scanning their body temperature.

Processing Unit : Raspberry Pi
Temperature Sensor : MLX90614 Infrared Temperature Sensor
RFID Reader : RC522


## Deployment Method

A 'kiosk' can be setup by mounting 3D printed jig to a monitor and then installed on wall.

## Face Mask Detection

The face mask detection feature were used in this project by implementing Tensorflow machine learning algorithm to detect the feature of the user and compare it with a pre trained data set to make sure whether face mask is detected

References : 

https://www.pyimagesearch.com/2020/05/04/covid-19-face-mask-detector-with-opencv-keras-tensorflow-and-deep-learning/
https://www.linkedin.com/feed/update/urn%3Ali%3Aactivity%3A6655711815361761280/

## Body Temperature Reading

To measure the user's body temperature, an Infrared temperature sensor MLX90614 was used and mounted into a jig to enable ease of use. The reading was then compared with threshold set in the code whether to allow the user to enter the premise or not.

## RFID Card Reading

The user will need to scan their ID before entering the premise and then the data was then recorded.

## Data Log

The card's unique ID number and body temperature was then saved to be used as a timestamp. Images that was captured was named with the timestamp.


 




