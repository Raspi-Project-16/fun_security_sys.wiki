#  1. Event-driven Programming
Event-driven programming is a paradigm that involves building applications by sending and receiving events. When the program triggers an event, it can respond by running any callback functions registered in the event manager. At the same time, it can also pass relevant data to the responding function. In this mode, if the program does not subscribe to any functions when the event is triggered, it will not throw an error because the event is sent to the event manager.

<img align="center" width= "800px" src="https://user-images.githubusercontent.com/85005419/163728576-be80027b-e93d-4d8a-bb73-ff068ca75578.jpg" />


As shown in the Figure 1, when a registered event happens, it will be transmitted to the event manager. Then the event manager will disseminate this message to inform a consumer or multiple consumers that have registered for this event. Consumers would assess if it was needed to respond to this event.

Emitters have the function to detect all the events, any happened events would be noticed and gathered by emitters. Then emitters will transmit events to the event manager. So far, an Event emitter’s job is finished for one circulation. An event emitter does not have the information of the consumers of any events. Its job is to convey the information of all those happened events to the event manager.

Event handlers are responsible to respond events, which is applying some specific actions that were registered by consumers. From a programming perspective, it refers to functions. Event handles are required to respond to events as soon as possible to ensure real-time performance.

Event channels are data pipes that connect event emitters and the event manager as well as event consumers and the event manager. They are responsible to transmit the data of events from event emitters to the event manager and then eventually to event consumers. In addition, event channels have the data of the correct distribution of events, which ensures all the consumers respond to the events they have registered.

## 1.1  Observer pattern

The observer pattern is a software design pattern. In this pattern, a target object manages all observer objects that depend on it and actively notifies the observers when its state changes. This is usually achieved by calling the methods provided by each observer. This pattern is usually used to implement an event processing system, which makes one method to implement event-driven programming.

<img align="center" width= "800px" src="https://user-images.githubusercontent.com/85005419/163728774-63c2793f-5f43-4635-bc4b-662102f7fb18.jpg" />

As we can see from Figure 2, when an event happens, the object would notify observers that have registered on the object for this event. Then observers would apply actions to respond to the event. This is a one-to-many pattern. You may be wondering why this pattern does not correspond to the architecture in the previous section. It is not true. The Object has combined event producers and the event manager. It can detect events when they happen, also, it maintains a queue of all these events that will be transmitted to related observers.

## 1.2	Publish-Subscribe pattern

The Publish-Subscribe model has two participants: publisher and subscriber. The publisher publishes a message to a channel, and the subscriber binds to the channel. When a message is published to the channel, it will receive a notification. The most important point is that publishers and subscribers are completely decoupled and do not know the existence of each other. It can be seen from the definition that the two sides are completely decoupled in the Publish-Subscribe mode, while in the observer mode, the target object manages the observer, and the two sides are coupled, which is the main difference. In addition, there is an intermediate layer channel in the Publish-Subscribe mode.

<img align="center" width= "800px" src="https://user-images.githubusercontent.com/85005419/163728865-dcfe96a3-4214-48df-9d59-e92741122b55.jpg" />

As we can see from Figure 3, when an event happens, the publisher would publish this event on the event bus. Then messages would be sent to the subscribers that have subscribed to this message. After that, subscribers would respond to this message.

# 2. Implementation

In this project, we applied the Publish-Subscriber pattern. As you can see from the directory tree, we built a class named “dispatchEventService.h” which acts as the event bus as mentioned in the previous section. 

<img align="center" width= "800px" src="https://user-images.githubusercontent.com/85005419/163728935-520652c0-c3de-4557-99e0-ed53fb33312e.jpg" />

The mechanism of the event-driven architecture we applied is shown above. The event service maintains a message queue and a table. The message queue stores messages from publishers. Every message has a type name which we use to distinguish different types of events. When an event happens, a message will be added to the queue. The table stores the information of subscribers that have subscribed to a certain type of message or event. In the meanwhile, the event service would handle all the messages in the queue in a loop. Also, the process is in a thread. 

From the programming perspective, we have a class named “EventCallback” which is an abstract class, it has only one function which is the “callback()” function. Every event handler inherits from this class and actualizes this function.

In our project, we have five events which are led event, sound detection event, face recognition event, motor event and led strip event. So that we have five event handlers:

* ledEventHandler.h
* soundEventHandler.h
* cameraEventHandler.h
* sg90EventHandler.h
* ws2811EventHandler.h

They actualize the "callback()" function of the abstract class, “EventCallback”.


# 3. Computer Vision
The computer vision (CV) part mainly concentrates on the face detection and face recognition, which is the core module of the whole system. The former determines whether a face is present and returns its pixel position, while the latter validates the input face against known information to determine whether there is a matched face in the database. Detection is an a priori condition for recognition. Therefore, OpenCV built-in function are used to detect the face first, and then performing face recognition. The face detection code is shown below.

```c++
CascadeClassifier classifier;
classifier.load("/home/pi/raspi_project_16/cascades/haarcascade_frontalface_alt.xml");  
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