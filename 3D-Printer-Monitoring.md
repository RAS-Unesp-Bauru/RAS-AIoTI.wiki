# A brief explanation about the 3D Printer Monitoring project

<p align="center">
<img width="200" alt="impressora" src="https://user-images.githubusercontent.com/72429343/125361628-ed640080-e343-11eb-8b68-920304e59f3b.png">
</p>

The **3D Printer Monitoring** project has the purpose of verify the 
status of the print. It means that you can know the state which the 
printer is (stopped or moving), as well as the status of the print
(in progress or over). What makes it possible to verify these
informations is the real-time image capture that is analized by the
project code.

## What composes the code?

The project code uses some common python libraries to do it work:
OpenCV, Numpy, Datetime and Paho-MQTT.

### OpenCV

<img src="https://github.com/opencv/opencv/wiki/logo/OpenCV_logo_white.png" alt="OpenCV Logo" width="100px"/>

**OpenCV** is the most famous computer vision library, that enables you
to create applications with a infrastructure focused on the machine 
perception use in commercial products. The library has more than 2500
optmized algorithms, making it possible to detect people, recognize
visual patterns of interest, classify things, and a lot of other 
actions that need informations based in the machine vision (like cameras). 
Learn more about OpenCV [here](https://opencv.org/). 

### Numpy

<img src="https://raw.githubusercontent.com/numpy/numpy/3300c03992d963f9c571975c17ed93f17b090672/branding/logo/primary/numpylogo.svg" alt="Numpy Logo" width="200px"/>

**Numpy** is a scientific library that provides a multidimensional array object
implementation, and lets you use operations like mathematical, logical, shape
manipulation, basic linear algebra, basic statistical operations, and much more.
Learn more about Numpy [here](https://numpy.org/).

### Datetime

**Datetime** is a library that allows you to manipulate dates and time. With it,
you can obtain data like the system time, and so on.

### Paho-MQTT

<img src="https://www.eclipse.org/paho/images/paho_logo_400.png" alt="Paho-MQTT Logo" width="200px">

**Paho** is a Eclipse Foundation library that implements the MQTT protocol to use with 
Python. With it, you can create a connection to some broker, send messages through 
topics with publishing methods and receive messages with subscription methods. For more
information about MQTT, click [here](https://mqtt.org/). And for more information
about Paho, click [here](https://www.eclipse.org/paho/).

## What does the code do?

First, the Paho library is used to create a connection with our broker.

~~~python
clientMQTT = mqtt.Client()
clientMQTT.connect(ip, port)
~~~

After, the OpenCV library is used to create a real-time image caption from the 
printer camera.

~~~python
capture = cv2.VideoCapture(0)
~~~

From the image caption, we use a MOG2 background subtractor to obtain a frame 
with just black and white pixels. These pixels represent the movement variation 
based on a subtraction between the actual plane and a static plane. This image 
information is the basis for what goes next.

~~~python
fgbg = cv2.createBackgroundSubtractorMOG2(300, 400, True)
~~~

In the sequence, to determine the state of the printer, it's necessary to verify
the counting of white pixels and check if this value is bigger than the defined 
threshold. If yes, the code starts a wait and check cycle, since the printer 
usually does some pauses to move the printhead. In the case that the printer stays
with no movement for 10 seconds (depends on your printer model), the code considers 
the printer is paused. If more 10 seconds pass with no movement, the code considers 
the print is done. Else, the code exits the verification cycle and keeps watching 
the impression.

~~~python
if count <= 500:
        
        if flag == 0:
            
            time = datetime.datetime.now()
        
            i = int(time.second) + int(time.minute) * 60
            
            flag = 1
        
        time = datetime.datetime.now()
        
        n = int(time.second) + int(time.minute) * 60
        
        if (n - i) >= 10:
            
            if (n - i) >= 20:
                s = "Over"
                clientMQTT.publish(topic, "Over")
                print(s)
                break
            
            elif s != "Stopped":
                s = "Stopped"
                clientMQTT.publish(topic, "Stopped")
                print(s)
        
    else:
    
        flag = 0   
        
        if s != "Moving":
            clientMQTT.publish(topic, "Moving")
            s = "Moving"
            print(s)
~~~

For each status of the impression, the code sends via MQTT a message with the
detected status (Moving, Stopped or Over).