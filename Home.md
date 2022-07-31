# 1. Version Description

FSS v1.0: (in the main branch)
* Have gotten rid of the code that has issues
* Setters, callbacks and thread are implemented
* Has the same functions as the previous system does

FSS v2.0 (in the master branch)
* Added GUI 
* Individually control of the firmware
* provide automatic mode and manual mode

Update record: https://github.com/Raspi-Project-16/fun_security_sys/network

# 2. System Flow Chart.

## 2.1 Automatic Mode

<img width="1677" alt="automatic_mode" src="https://user-images.githubusercontent.com/85005419/180668757-88ac6729-a8d2-465b-8938-959848a41ce9.png">

## 2.2 Manual Mode

<img width="2029" alt="manual_mode" src="https://user-images.githubusercontent.com/85005419/180668765-21e57327-e672-4c29-b8b5-027a21a7866f.png">


# 3. GUI Design
For better experience of using this system, a graphic operation interface is provided. So that, users can control the firmware individually by clicking some buttons when it's in the manual mode, which offers more interactions between users and the system. There are mainly four parts of operations provided: face entering/training, led control, motor control, led strip control. In addition, users are free to turn on the automatic mode and also stop it, which is more interactive compared with the version 1.0 in which the system is in automatic mode by default after the system is started. A picture of the interface is shown below:

<img width="750" alt="fss_interface" src="https://user-images.githubusercontent.com/85005419/180086545-332db30c-4cf5-4c02-b8db-e342f7759b38.png">


## 3.1 Face Entering/Training
In the first part, there are three operations provided, input a name, take pictures and train the pictures. The interface is shown as follows:

<img width="261" alt="image_control" src="https://user-images.githubusercontent.com/85005419/180087934-a52af8c0-6fb0-4966-95b3-2f2bc8340036.png">

One thing should be noted when operating this interface: a name has to be input before clicking the take pictures button. Because a folder with its name offered by users will be created to store the pictures. After that, users should be able to do training with the new pictures. Here is a picture showing the path of the folder saved at:

<img width="584" alt="folder" src="https://user-images.githubusercontent.com/85005419/180170938-e44331a3-741a-49af-8125-b13432c80f22.png">

## 3.2 LED Control
This interface allows users to turn on/off the LED bulb when the the system is in the manual mode. Users can not control the led bulb when it's in the automatic mode as it should be turned on/off based on the signal received from the sound sensor. This function gives users multiple choices when using this system, they can choose to keep the light on/off instead of letting it be a voice-controlled light. Here is a picture showing this interface: 

<img width="692" alt="led_control" src="https://user-images.githubusercontent.com/85005419/180175894-19a46a67-a3b4-450a-ae9b-9c4b7b418ed4.png">

## 3.3 Motor Control
In this interface, users can rotate the motor by choosing a degree of rotation meaning that users can open the door or lock the door remotely by a simple click, which is very convenient. Here is a picture showing this interface:

<img width="733" alt="motor_control" src="https://user-images.githubusercontent.com/85005419/180178246-6533b2ee-a4ee-474b-b7c9-483802680a2d.png">

In this project, we use a type "SG90" servo motor. The position of this motor is controlled by the PWM signal. According to data sheet of this servo motor. One standard PWM period is 20ms(50Hz), and its signal amplitude on operation is 4.8v~6v. 

![image](https://user-images.githubusercontent.com/98353758/181765205-ceaa3d8d-44da-4ad4-bbd1-0640dced9f56.png)

The functions of three ports in different color on the servo are:

PWM —— Orange port

Vcc —— Red port (+)

Ground —— Brown port (-)

Relationship beween position and PWM duty cycle:

0.5ms (2.5%) —— 0 degree

1.0ms (5.0%) —— 45 degrees

1.5ms (7.5%) —— 90 degrees

2.0ms (10.0%) —— 135 degrees

2.5ms (12.5%) —— 180 degrees

## 3.4 LED strip Control
Users can also choose the color of the LED strip, there are multiple choices provided. This allows users to select a color they would like to see in the manual mode, and in the automatic mode when no faces are detected. Noted that the LED strip will turn to green when a person is recognized and red when the person is not recognized by the system. The interface is shown as follows:

<img width="692" alt="color_choices" src="https://user-images.githubusercontent.com/85005419/180182098-c4d53494-aefa-47d8-ac71-4a99f47422c7.png">

## 3.5 Start/Stop 

As introduced above, users are free to switch the working mode in the system, the automatic mode and the manual mode. The system is in the manual mode by default. After the system is started, users can control each part of the firmware. Also, users can switch to the automatic mode by clicking the start button and switch back to the manual mode by clicking the stop button. Note that once the automatic mode is on, no operations are allowed to control the firmware, so all the buttons will be disable until the stop button is clicked. A picture of this interface is shown below:

<img width="733" alt="start:stop_control" src="https://user-images.githubusercontent.com/85005419/180185537-675b0ddb-c476-425f-ae79-6e3d7ef84986.png">


# 4. Computer Vision
The computer vision (CV) part mainly concentrates on the face detection and face recognition, which is the core module of the whole system. The former determines whether a face is present and returns its pixel position, while the latter validates the input face against known information to determine whether there is a matched face in the database. Detection is an a priori condition for recognition. Therefore, OpenCV built-in function are used to detect the face first, and then performing face recognition. The face detection code is shown below.

```c++
CascadeClassifier classifier;
classifier.load("/home/pi/fss_T16/cascades/haarcascade_frontalface_alt.xml");  
classifier.detectMultiScale(frame, faces, 1.2, 5);
```

There are three methods given by OpenCV regards face recognition, which are Eigen Faces, Fisher Faces and Local Binary Patterns Histogram (LBPH), respectively. The project needs of CV are:
1. Superior accuracy;
1. High robustness and versatility;
1. Low hardware performance requirements;
1. Easy to update models;
1. Low cost.

Thus, the LBPH is used here. The advantage of this algorithm is that it is not affected by lighting, scaling, rotation and panning, and can also run on the not very high-performance platforms smoothly, making it feasible on Raspberry Pi.

The LBPH algorithm is to compare the grey value of the pixels ![equation](https://latex.codecogs.com/svg.image?(x_{p},&space;y_{p})) on a circle of radius ![equation](https://latex.codecogs.com/svg.image?R) with that of the current pixel ![equation](https://latex.codecogs.com/svg.image?(x_{c},&space;y_{c})), and if the surrounding pixel has a greater grey value, the position of the pixel is marked as 1, otherwise it is 0. By arranging the value of each point, the current pixel is given a binary LBP value. The relationship between and is:


<center>
<img src="https://latex.codecogs.com/svg.image?\left\{\begin{matrix}&space;x_{p}=x_{c}&plus;R\cos(\frac{2\pi&space;i}{P})\\&space;&&space;,i&space;\in&space;P\\&space;y_{p}=y_{c}-R\sin(\frac{2\pi&space;i}{P})\\\end{matrix}\right." title="https://latex.codecogs.com/svg.image?\left\{\begin{matrix} x_{p}=x_{c}+R\cos(\frac{2\pi i}{P})\\ & ,i \in P\\ y_{p}=y_{c}-R\sin(\frac{2\pi i}{P})\\\end{matrix}\right." />
</center>


where ![equation](https://latex.codecogs.com/svg.image?P) is the number of sampling points. However, as the number of sampling points grows, the number of LBP patterns increases exponentially, to ![equation](https://latex.codecogs.com/svg.image?2^{P}) in total, which is not conducive to expressing graphic information. The LBP patterns, therefore, are integrated through a certain rule called Equivalent Model, reducing the dimensionality of LBP patterns, so that the information of the image can be best represented with a reduced amount of data. The content about means of reducing pattern is not represented here.


With the method mentioned above, each pixel is given an LBP value based on surround information. The next step is LBP feature matching and the process is as follows:
1. Dividing images into non-overlapping areas;
1. Construct a grey scale histogram within each area;
1. Stitching the grey-scale histogram features of the whole image in a certain order to construct the overall features;
1. The similarity between the face to be recognized and the features from the database is calculated, and the highest similarity which is greater than the threshold is considered as the same person.


To train the model, the folders are named after the registrants’ names and the photos corresponding to the registrants are put under the folders. During training, the folder name is used as the label and the vector obtained from the training is stored in .xml extension files, which is the model for face recognition. When validation, the confidence level returned by the function is compared to a set threshold to determine if it is a known individual.

# 5. Reference

* Event-driven methodology: https://berndporr.github.io/realtime_cpp_coding/
* GUI development: https://www.qt.io
* WS2811 led strip: https://github.com/jgarff/rpi_ws281x
* OpenCV official docs: https://docs.opencv.org/3.4/da/d60/tutorial_face_main.html
                        https://docs.opencv.org/3.4/db/d28/tutorial_cascade_classifier.html
                        https://github.com/Macrosrider/rpi_face_recognition_cpp
