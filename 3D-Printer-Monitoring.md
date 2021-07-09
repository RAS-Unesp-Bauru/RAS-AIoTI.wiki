# A brief explanation about the 3D Printer Monitoring project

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